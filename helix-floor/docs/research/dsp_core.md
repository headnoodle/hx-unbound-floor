# DSP core: code, host messages, rendering, heaps and memory map

- **Covers:** Entry 2 on both SHARCs: message handlers, the host link, the link between the two DSPs, threads and the
  frame loop, rendering and kernel calls, class hooks, the idle word, heaps, the class registry, the SDRAM map, and
  what custom ISA code meets on the chip (offsets, the cache flush, code in data memory, external-port DMA).
- **Read when:** changing DSP code or a kernel, or looking for DSP memory for feature data.
- **Related:** [dsp_messages.md](dsp_messages.md), [model_db.md](model_db.md), [peripherals.md](peripherals.md),
  [dsp_flow.md](dsp_flow.md).

The DSP side of the Floor's firmware 3.80.0: the code both SHARCs run (Entry 2), how they take messages from the ARM,
what each message handler does, how the graph is rendered and how a block's kernel is called, and how DSP memory is
laid out. Terms: VISA is the SHARC's variable-length instruction encoding and a parcel is one 16-bit unit of it; ISA
is the classic fixed 48-bit encoding; IOP registers are the chip's memory-mapped peripheral registers; a TCB is a
thread control block; INIT_L16 / INIT_EXT16 are block types of the boot-loader (`.ldr`) image. DSP code addresses are
short-word (`sw:`) addresses of the VISA code; data addresses (`DM`) are normal-word (32-bit) data-memory addresses;
SDRAM starts at `DM 0x200000`. An ISA code address P is `sw:` 0x100000 + 3 x (P - 0x80000). The ARM's side of the
messages is in [dsp_messages.md](dsp_messages.md), the graph and model data in [model_db.md](model_db.md), the
Variax and L6 Link devices in [peripherals.md](peripherals.md). Everything here is from reading the code
[verified offline] unless marked; the function names are ours.

## At a glance

The host message loop (one per DSP):

```mermaid
flowchart TD
    A["accept the host link sw:006093a8, write the hello word"] --> B["read the header: type and length, then w1"]
    B --> C{"type in 1..40 and listed in DM 0xC7EB6?"}
    C -- no --> E["status -43"]
    C -- yes --> D["handler reads its payload and checks the slot"]
    D --> F["lock DM 0xC7FE3, write the reply w1, status, data into the outgoing ring, flush, unlock"]
    E --> F
    F --> B
```

## Key facts

- **Two code areas.** [verified offline] Besides the on-chip code (ISA kernels and the interrupt vector table at
  `sw:00124000`, plus VISA code), Entry 2 has VISA code that runs in place from SDRAM: normal-word
  `0x300000..0x30DABF` (the INIT_EXT16 blocks), short-word `sw:00600000..sw:0061b57f`. It is about 112,000 parcels and
  730 functions, about half of all DSP code, holding among others the host link, the listener code, the
  deferred-queue set-up and the graph loader. A read of it from a running unit matches the image, and its C prologues
  line up only in the parcel order below. [verified on a unit: a
  read through the audio path] With it loaded, 215,587 of 215,629 code parcels decode (99.98%, the rest is zero
  padding), in 1,649 functions, with no decode errors left. [verified offline]
- **Tooling note: loading Entry 2 in ghidra-sharc.** The `.ldr` loader puts the boot VISA (INIT_L16) parcels
  pair-swapped (the chip takes the high 16 bits of each stream word first) and does not load the external code: add
  it as its own block at `sw:00600000` (short-word = 2 x normal-word address), where the **low** 16 bits of each word
  are the first parcel. Without it, calls into it show as flow into non-existing memory.
- **Host message loop** `sw:001780a8` (switch at `sw:0017814c`). [verified offline] It accepts the host link
  (`sw:006093a8`), reads a 2-word header `{type << 24 | length, w1}` and dispatches types 1..40 through the table at
  `DM 0xC7EB6` (index type - 1); unlisted types go to `sw:0017814e`. Every message gets a reply
  `{w1, status, data...}`. The payload reader `sw:00177f42` reads the handler's fixed header words, then the rest into
  the handler's buffer. The loop handles one message at a time (see "The host link" below).
- **Status codes.** [verified offline] -43 unknown type, -33 slot id of 1024 or more, -4 slot not ready, -42 payload
  too long, -41 short read, -46 out of range (IR slot, cache range), -3 unsupported sub-command or query.
- **Slot tables.** [verified offline] `slot_obj[1024]` at `DM 0x12E64FC` (object pointer) and `slot_ready[1024]` at
  `DM 0x12E68FC`, indexed by the ARM's slot id. Every slot handler checks the id is below 1024, the object is set and
  the slot is ready.
- **Threads.** [verified offline] Apart from the background loop at the end of `dsp_main` (`sw:0017461e`), everything
  runs in one of ten threads created at start-up and woken by semaphores; a higher priority number runs first (see
  "Threads and the audio frame loop").
- **Which DSP is which.** At start `sw:00609daf` (called from `dsp_main`) copies bit 13 of IOP register `0x1C31`
  into `DM 0xC7360` as 0 or 1 [verified offline]; that the register reads a strap pin is [inferred]. Both DSPs run the
  same image and this word picks the role [verified offline]:
  - 0: the Variax side: the Variax link (port `0x13`), its two threads and the UART (`sw:00608df6` returns at once
    when the word is 1);
  - 1: the digital-output side: the 6-pointer frame loop, the test pattern of sub `0x82`, the transmitter rate setter
    and the user-bit (L6 Link) feed;
  - it also picks some buffer sizes (`0x100` / `0x200` in `sw:0060821c`).
  The ARM sends the Variax port `0x113` to DSP 0 and the digital-output port `0x212` to DSP 1
  ([dsp_messages.md](dsp_messages.md)), and DSP 0 reads 0 and DSP 1 reads 1 [verified on a unit, read-only: the DSP
  running path 1 read 0 and own message address `0x100`, the DSP running path 2 read 1 and `0x200`]. With two
  Powercabs on L6 Link, DSP 1 held `DM 0xC736C..0xC736E` = 1 (feed on), 1 (AES professional), 96,000 (rate), and
  DSP 0 held 0, 0, 48,000 [verified on a unit, read-only].

## Handlers for the types the ARM sends

[verified offline unless marked]

- **`0x03`** `sw:001782de` / **`0x13`** `sw:00178912`: the class blob comes in the message (`0x03`) or is copied
  from the resource cache (`0x13`) into the staging buffer `DM 0xED9000`. The loader `sw:0017bb1a` checks the blob's
  first word is 3, relocates it to the staging address, registers the class, binds the composite's members by index
  paths, sets the object's class, builds the class's parameter map (below) and applies the initial values. The slot
  object must already exist; ready is cleared during the load and set after.
- **`0x04`** `sw:0017835c`: `{parent slot, member index (1-based), new slot}`: puts the parent's existing member
  object (from its member table) into `slot_obj[new slot]` and marks it ready. Nothing is created. Refused if the
  parent is not ready or not a composite.
- **`0x05`** `sw:001783ed`: `{slot, param}` + value. Values up to `0x40` words are read directly, longer ones into
  the value buffer `DM 0x12E6CFC` (`0x1000` words). An object with a class hands the value to its class setter
  `sw:0017a762` (the parameter map, see "Class registry and the parameter map"); an object without one takes the
  `0x06` path below.
- **`0x08`** `sw:00178544`: `{slot, param}`: the class getter `sw:0017a8f6` writes up to `0x40` words; the reply
  carries them.
- **`0x0E`** `sw:0017878b`: `{slot, output id, key}`: adds a listener with the notify callback `sw:00177fdb` and the
  ARM's key. The callback writes `{DM 0xC7EB2, n + 2, key, output id, values...}` to the host stream when the
  outgoing ring has n + 4 free words; otherwise the update is dropped (see "The host link"). Word 0 is always 0:
  `DM 0xC7EB2` sits in a zero-filled block, the callback's read at `sw:00178006` is the only code that names it, and
  no code or data word points at it (the host thread's TCB just below ends at `DM 0xC7EB0`).
- **`0x0F`** `sw:00178807`: `{slot}`: removes every listener of the object that uses that callback (`sw:006099fd`).
- **Cache types.** `0x10` `sw:00178867` replies `{-1, 0x400000}` (the cache size in words); `0x11` `sw:00178875`
  writes the payload to `DM 0xEE64FC + offset` (the key is not used); `0x12` `sw:001788ef` only replies 0; `0x27`
  `sw:00178c48` moves min(sizes) words inside the cache, overlap-safe. The bookkeeping is all on the ARM.
- **`0x18`** `sw:001789bd`: `{sel, slot}` + graph stream into `DM 0x21CD06` (up to `0x7A612` words, exactly the stock
  Blob 0). The chain:
  - `sw:0017b3fe` takes the API lock `DM 0xE3C9E` and drains the deferred queue, then calls `sw:0060b1a9`;
  - `sw:0060b1a9` clears the root pointer `DM 0xC74C4`, runs `mem_init` (every heap is reset, below), parses the
    description (`sw:00178e9e` checks every table against the stream's size and turns offsets into pointers, -42
    otherwise) into `DM 0x96753`, clears a `0x4E0`-word block at `DM 0xC74E0`, builds the root with `sw:0017a2bc`
    and stores it;
  - `sw:0017a2bc(sel)`: sel n builds composite n - 1 of Blob 0's composite table (n - 1 must be below the table's
    count); sel 0 builds Blob 0's default top composite, whose two members are both roots
    ([model_db.md](model_db.md)). The ARM sends sel = dsp + 1, so DSP 0 builds `0x600000` and DSP 1 `0x600001`;
    the default top composite is never built on the unit.
  - `slot_obj[slot]` = the root, ready.
- **`0x21`** `sw:00178adb`: sub-commands ([dsp_messages.md](dsp_messages.md)); subs `0x10`, `0x11` and `0x84` post
  deferred events `{4, 0, 2}`, `{4, 0, 4}` and `{4, 0, 1}`. Subs `0x80..0x82` drive the digital output (below).
- **`0x22`** `sw:00178ba3`: a ping. Replies 3 words: the audio block counter `DM 0xC7EA1` (incremented by the frame
  loop), a word that is never written, and the word sent.
- **`0x23`** `sw:00178bd2` (`sw:00179dd8`): `{parent slot, a, b}`: if member b is an empty placeholder (class 0)
  with the same input and output counts as member a, b's render entry first gets the zero-outputs routine, then b's
  entry takes a's object and every render entry of that object is refreshed (`sw:00179393`). So the routing position
  b runs block a's object with b's own buffers. The handler does not change a's own entry or its enable condition;
  in the stock root, a's own condition is never true, so the block runs only through its position
  ([dsp_messages.md](dsp_messages.md)).
- **`0x28`** `sw:00178cc7`: `{n}` + n x `{slot, param, value}`: under the API lock, each entry with a ready slot goes
  to the same setter as `0x05` (one-word value); entries with a bad slot are skipped. Replies n.

## Types the ARM never sends

- **`0x01`** `sw:001781f3`: `{slot}` + graph stream into `DM 0x21CD06`: the same graph load as `0x18` with sel 0, so
  it builds Blob 0's default top composite (both roots in one object); `slot_obj[slot]` = that root, ready.
  [verified offline]
- **`0x19`** `sw:00178a36`: `{slot}` + graph stream: `mem_init` and the parse only, no root is built. [verified
  offline]
- **`0x02`** `sw:0017825f`: `{slot, x}` rebuilds an existing slot object. [verified offline] The slot must be below
  1024 and set (else -33); ready is cleared, `api_reinstantiate` (`sw:0017b608`) runs under the API lock
  `DM 0xE3C9E`, and ready is set again on success.
  - Root object (the one at `DM 0x9DA4A`, test `sw:001792b3`): x - `0x600000` must not be negative (else -`0xC56E`)
    and x - `0x600000` + 1 is the sel, so x is the composite id to build. The deferred queue is drained
    (`sw:00176fe8`), then `sw:0060b11c` clears the frame thread's root pointer `DM 0xC74C4` under the graph lock,
    clears the `0x4E0`-word block at `DM 0xC74E0`, sets bits 0 and 1 of `DM 0xC487D`, rebuilds the root
    (`sw:0017a2bc`: mem_init, parse, build) and stores the new root in `DM 0xC74C4`.
  - Any other object: the rebuild walk `sw:00179eac`, which calls each primitive's +2 hook.
  - `slot_obj` is not rewritten. For the root that holds because mem_init always places the root at the H5 base
    `DM 0x297318`.
- **`0x06`** `sw:00178468`: `{slot, id}` + value, straight to `sw:00179cb1`, past the class setter. [verified
  offline] A primitive object: the value goes to the primitive's own set hook (object +`0x22`) with (id, value,
  object). A composite: id (below 128) names one of its condition bits (see "Rendering"): a non-zero value sets it,
  zero clears it, and the render list is rebuilt.
- **`0x07`, `0x09`, `0x0A`, `0x0B`** (`sw:001784d6`, `sw:001785b9`, `sw:00178630`, `sw:001786a5`): `{slot, id}`
  (+ data). `0x07` and `0x09` pass data to entry points of the slot's class; `0x0A` and `0x0B` read from it with a
  reply (up to `0x40` words / one word). [verified offline: the call targets] What the class-level entries are for
  is not known.
- **`0x20`** `sw:00178aa1`: an info query `{id}`: 1 a fixed 32-bit constant, 2 100 minus the idle percentage at
  `DM 0xC3B9B` (below), 3 the sample rate (48000), 11 the checksum-mismatch count at `DM 0xC4882` (below), 12 the
  deferred queue's capacity and peak fill (the peak is cleared by the read), 13 a short string; 4..10 get -3.
  [verified offline]

## Digital output (S/PDIF / AES3)

[verified offline unless marked]

- **The transmitter.** IOP registers `0x24A0..0x24A2`, with `0x24D8` and `0x24DE`, are the ADSP-2146x S/PDIF
  transmitter: control (DITCTL, bit 0 = transmitter enable) and the left / right channel-status words. The register
  names come from the 2146x register map; the code proves the identity by writing IEC 60958 channel-status codes into
  them.
- **Consumer format** `sw:00609e0a`: channel-status byte 0 = `0x04` (consumer, copying permitted) for both channels,
  and the sample-frequency code in byte 3 from the rate word `DM 0xC736E` (initial 48000): 44.1 kHz 0, 48 kHz 2,
  88.2 kHz 8, 96 kHz `0xA`, 192 kHz `0xE`. Sets the format word `DM 0xC736D` = 0.
- **Professional format** `sw:00609f27`: channel-status byte 0 = `0x05` (professional / AES3, no emphasis) and fixed
  values for the other status bytes. Sets `DM 0xC736D` = 1.
- **Subs of type `0x21`.** `0x80` sets the enable bit (`sw:00609dfa`), `0x81` clears it (`sw:00609dea`). `0x82` sets
  it and then (`sw:0060b0aa`), only on the DSP whose `DM 0xC7360` is 1, writes a walking-one test pattern (bit 31 down
  to bit 8, repeating, the same value to both channels) into `0x60` stereo pairs of the buffer at `*DM 0xC74DE`.
  Sub `0x82` only tests `DM 0xC7360`; it does not write it.
- **The digital-I/O command thread** `sw:001755b4` (priority `0x54`) serves a second link, port `0x12` (link object
  `DM 0xE15BC`, built on both DSPs by `sw:00608672`); the ARM's port `0x212` reaches it on DSP 1. A message is one
  header word `{type << 24 | length}` plus payload, with no reply token. Types 1..5 go through the table
  `DM 0xC64EF`; the mode word `DM 0xC64EE` (initial 2) keeps the last mode. Send only types 1..5.
  - 1 `{on}` (`sw:00175633`): transmitter off; if on: rate 96 kHz (code 3), professional format, user-data feed on
    (`DM 0xC736C` = 1), mode 1; transmitter on. This is the mode the ARM's L6 Link setting selects.
  - 2 `{on}` (`sw:0017568d`): consumer format, feed off, mode 2. 3 `{on}` (`sw:001756e4`): professional format, feed
    off, mode 3. With on = 0, types 1..3 only switch the transmitter off and on again.
  - 4 `{code}`: sample-rate code 0..4 = 44.1 / 48 / 88.2 / 96 / 192 kHz (`sw:00609f54`, table `DM 0xC737C`; 5 or more
    gives 48 kHz); the setter acts only on the DSP whose `DM 0xC7360` is 1.
  - 5 + n words: one link data block, copied into the ring `DM 0xC7381` (`sw:0017763d`, which waits while the ring is
    full). Keep each block at or below `0x100` words, the ring's size: a longer block is skipped.
- **L6 Link data travel in the user bits.** [verified offline; the register names from the 2146x map are
  inferred] At each transmitter block the DAI interrupt `sw:00125fc8` (IOP `0x2488` bit 26) runs `sw:0012608e`: up to
  6 words from the ring go to IOP `0x24E0..0x24E5` and 6 from a second ring (`DM 0xC738B`) to `0x24E8..0x24ED`, then 1
  to `0x24EF`; these are the channel A and B user-bit buffers of the transmitter and their update register. Empty ring
  words, and all words while `DM 0xC736C` = 0, go out as 0; then the ring writers are woken (`DM 0xC7386` /
  `DM 0xC7390`). So L6 Link messages ride in the user bits of the AES3 stream, 6 words (192 bits) per channel per
  192-frame block, 500 blocks a second at 96 kHz. The buffers are set up by `sw:0060a1f2`: channel A's ring at
  `DM 0x21CC00` (`0x100` words), channel B's words at `DM 0x21CD00` (6 words). What feeds channel B after start-up is
  an open question. The device side is in [peripherals.md](peripherals.md).

## The host link

[verified offline unless marked]

- **The link object** `DM 0xC7F62` runs the same stream-port code as the ARM's side of the link. `sw:0060b534`
  builds it (`sw:00609578`), starts the host thread and sets up the reply mutex `DM 0xC7FE3`. It has two rings of
  `0x1000` words, incoming at `DM 0xED7000` and outgoing at `DM 0xED8000`, and four calls: read `sw:00176c88`,
  write `sw:00176dd5`, skip `sw:00176db5` and flush `sw:00176ef4`.
- **Flow control.** Each side sends only as far as the other side's reader has read plus the size of its incoming
  ring. The DSP widens the ARM's window as the host loop reads (4 bytes per word read) and sends only inside the
  window the ARM grants as the ARM's receive task reads. Outgoing ring space comes back only after the data has gone
  out on the link.
- **The host loop is strictly sequential.** It accepts the ARM's connect, writes the one-word hello `0x7D65EAE5`,
  then per message: read the 2-word header (waiting while the incoming ring is empty); run the handler, which reads
  its own payload; lock `DM 0xC7FE3`; write the reply into the outgoing ring; flush (this only queues the send and
  never waits); unlock; read the next header. So the next message is read only after the previous reply is in the
  ring (not yet on the wire). Any negative link result resets the link (`sw:00609687`) and the loop accepts again.
- **The reply write waits while the outgoing ring is full.** It waits for free space with no time-out, holding
  `DM 0xC7FE3`, and nothing more is read meanwhile. While the ring has room the loop never waits.
- **Notifications are dropped when the ring is full.** The subscription callback `sw:00177fdb` runs on the event
  thread, takes `DM 0xC7FE3` and drops the update, with no retry, when the outgoing ring has fewer than n + 4 free
  words. With live meters and an ARM that is not reading, the meters keep the ring nearly full. If the host loop is
  waiting in a reply write, the next notification waits for the mutex, so the event thread stops handling deferred
  events; the audio frame thread takes only the graph lock `DM 0x9DA73` and keeps rendering the current graph. That
  this keeps the sound going is [inferred] (a memory check is under "Open questions").
- **No time-outs or heartbeat on either side.** The ARM connects with both time-outs off (`0x1000e1c8`), so its
  connect request carries no time-out flag, and the DSP then turns its own receive time-out and heartbeat off. A
  waiting reply write ends only when the link is reset: a close from the ARM or an error from the lower link.
- **For a feature.** [verified offline: each step read on both sides] The DSP answers only as fast as the ARM's
  receive task reads. If that task stops reading while the ARM keeps sending, the DSP's outgoing ring fills, the host
  loop stops reading, its incoming ring fills, and then the ARM's sender waits as well; keep the receive path free of
  waits on locks that a sender holds.

## The link between the two DSPs

[verified offline unless marked]

- **Wiring: a ring.** On both DSPs link port 1 only transmits and link port 0 only receives, whatever the role
  (`LCTL1` = `0x44B` / `0x40B`, `LCTL0` = `0x403`; the link clock is the core clock / 3). DSP 0's port 1 feeds DSP 1's
  port 0, and DSP 1's port 1 feeds DSP 0's port 0 [verified on a unit, read-only: DSP 1's port 0 receive buffer held
  audio frames that changed between two reads, and only DSP 0 sends them; a 3-word message sat in DSP 1's link object
  (`DM 0xC5097..0xC509B`) and, framed as type 2, in DSP 0's port 0 receive buffer `DM 0xC549E`, while DSP 0's own
  link object held nothing]. This ring is the only data path found between the two chips: their serial ports share no
  data line.
- **Link state** [verified on a unit, read-only, both DSPs]: `DM 0xC7493..0xC7498` = port 0 re-arm `sw:00177aac`,
  port 1 `sw:00177a68`, receive callback `sw:00174bf6`, `sw:00174b26`, then the link object `DM 0xC5090` twice. The
  link object is {router `DM 0xC4666`, frame size `0x404`, send `sw:00174ad2`, receive arm `sw:00174d41`, 1, queue
  `DM 0xC5095`, `DM 0xC5095`, 2}; messages queued for the peer follow it. Checksum errors are counted in
  `DM 0xC4882` (query 11 of type `0x20`): 0 on both.
- **Message addresses.** Own address `DM 0xC4652` (DSP 0 `0x100`, DSP 1 `0x200`), peer address `DM 0xC4651`
  [verified on a unit, read-only]. Messages for the peer go to the link object; everything else goes to the host link.
- **Audio frames (type 1), DSP 0 to DSP 1.** `0x404` words: a 4-word header {1, DMA half, `0x400`, checksum} and 64
  mono channels of 16 samples. DSP 0 builds and sends one per block at the end of its frame loop (`sw:00174dbc`) and
  uses channels 0..43; 44..63 are free. Its send buffers are the table `DM 0xC508E`. DSP 1 copies each frame into its
  receive ring `DM 0xC508C` (buffers `DM 0xC4884` and `DM 0xC4C88`), takes its I/O DMA half from the header, and skips
  a block, counting it in `DM 0xC74C6`, when no frame has arrived. DSP 1 therefore runs one block per DSP 0 block
  [verified on a unit, read-only: the header changed between reads, 0 skipped blocks].
- **DSP 1 to DSP 0 carries only messages.** DSP 0 has no audio receive ring (`DM 0xC508C` = 0) and DSP 1 no audio send
  buffers (`DM 0xC508E` = 0) [verified on a unit, read-only]. DSP 0's receive callback would copy a type-1 frame
  through that null pointer, so sending audio back to DSP 0 needs a new frame type with its own handler on DSP 0.
  Traffic in that direction is rare: DSP 0's receive buffer was unchanged between two reads a minute apart [verified
  on a unit, read-only].

## Threads and the audio frame loop

[verified offline unless marked]

- **Creating a thread.** `sw:0012c679` takes (TCB, entry, priority, argument): TCB word 0 = priority, word 1 =
  argument, word 8 = entry; `sw:0012c5ec` fills the rest of the 12-word TCB and the first stack frame.
- **Scheduling.** The pick `sw:0012c469` walks the ready list `DM 0xE4159` and takes the thread with the largest
  priority word; among equals, the one queued first (new entries go to the tail, `sw:0012c502`). `sem_post`
  (`sw:0012c40c`) raises the reschedule interrupt (IRPTL bit 31) when the woken thread's priority is at least the
  running one's. So a higher number runs first, and a woken thread of higher priority takes over at once.
- **The ten threads**, highest priority first (priority, entry, TCB):
  - `0x5A` `sw:00177d2d` audio frame loop (TCB `DM 0xC74A3`), waits on `DM 0xC74D4`, which the audio DMA callback
    `sw:00177d1d` posts. The audio set-up `sw:0060b27e` registers that callback (at two sites), creates this thread
    and the control thread, runs the primitive registry set-up and registers the two boot listeners of
    [dsp_messages.md](dsp_messages.md);
  - `0x58` `sw:00179205` control thread (TCB `DM 0xC74AF`), waits on `DM 0xC74C7`;
  - `0x57` `sw:00608838` Variax MIDI receive (TCB `DM 0xC66FB`): reads the UART one byte at a time (`sw:00174ef9`,
    set to 31,250 baud at start), assembles MIDI messages (SysEx up to `0x40` bytes) in 8 slots of `0x11` words at
    `DM 0xE1F4A` and sends each to the ARM on the Variax link as `{3 << 24 | words, byte count, data}`;
  - `0x56` `sw:001757ae` timer tick (TCB `DM 0xC65E2`): waits on `DM 0xC65EE`, which the periodic timer callback
    `sw:0017579e` posts; each tick adds 100 to the 64-bit time of the timer list `DM 0xC65F3` (`sw:001774ef`) and runs
    the timers that are due;
  - `0x55` `sw:001780a8` host messages (TCB `DM 0xC7EA5`);
  - `0x54` `sw:001755b4` digital-I/O commands (TCB `DM 0xC64E2`), port `0x12` (see "Digital output");
  - `0x52` `sw:00608aad` Variax link (TCB `DM 0xC66EF`): accept loop on port `0x13`, link object `DM 0xE1EC8`; its
    commands are in [peripherals.md](peripherals.md);
  - `0x32` `sw:00177607` digital-receiver status (TCB `DM 0xC736F`): waits on `DM 0xC7395`, which the DAI interrupt
    `sw:00125fc8` posts (IOP `0x2488` bit 1); runs the callbacks registered with `sw:00609dc8` (count `DM 0xC737B`,
    table `DM 0xE205E`, at most 2). The Variax connection check `sw:00175861` is one of them;
  - `0x08` `sw:0017be25` event thread (TCB `DM 0xC7FF3`): waits on `DM 0xE3CBF`, takes the API lock `DM 0xE3C9E`,
    runs the deferred-queue dispatcher `sw:0017719d` and a second queue `DM 0xE3CB2`;
  - `0x01` `sw:00174895` link worker (TCB `DM 0xC3B9D`): starts a 200-tick timer on the lower link `DM 0xC4687` and
    serves the work queue `DM 0xC4653` [role inferred].
  - Threads `0x57` and `0x52` exist only on the DSP whose `DM 0xC7360` is 0 (`sw:00608df6`).
- **The audio frame loop** `sw:00177d2d`, per block: wait on `DM 0xC74D4`, take the graph lock `DM 0x9DA73`, set up
  the block's buffer pointers, call `graph_render` `sw:0012632e` only when both `DM 0xC74A2` (sub `0x12`, boot
  default 1) and the root pointer `DM 0xC74C4` are non-zero, run the output stage, count the block in
  `DM 0xC7EA1` / `0xC7EA2`, and post the semaphore held in `DM 0xC74C2` every `DM 0xC74C3` blocks (30 at start,
  recomputed from the block period). With either word at 0 everything but the render call still happens.
- **Two variants.** `DM 0xC7360` picks between two versions of the loop: one sets 5 buffer pointers and ends in
  `sw:00174dbc`, the other 6 (the extra one is `DM 0xC74DE`, the digital-output buffer used by sub `0x82`) and ends
  in `sw:00174bc9`. They read `DM 0xC74A2` at `sw:00177dc5` and `sw:00177edf`.
- **Whether a DSP is rendering** can be read from memory: `DM 0xC7EA1` rising by about 3,000 a second, and
  `DM 0xC74A2` and `DM 0xC74C4` both non-zero.

## Rendering and the block calling convention

[verified offline unless marked]

- **Render path.** The frame thread runs `graph_render` `sw:0012632e`, which saves the caller's whole register file
  (`sw:001254eb`, restored by `sw:001255e1`) and walks the root's active render list (root member table +7 = list
  base, +8 = count, a list of pointers to 8-word render entries in heap H4). The loop `sw:00126373` is a hardware DO
  loop with the list cursor in I7 (circular); per entry E it loads I15 = E[3], I0 = E[4], I8 = E[5], I1 = E[6],
  I2 = E[7], I3 = E and calls through I15 (M15 = 0).
- **Render entry** (built by `sw:001796f2`, refreshed by `sw:00179393`): [0] the member record (Blob 0), [1] bit 0 =
  in the active list, [2] the object (37-word record), [3] process routine (object +`0x23`), [4] the instance's DM
  base (heap H0) or 0, [5] its PM base (heap H1, on-chip block 3) or 0, [6] input buffer, [7] output buffer.
- **Condition bits and enable conditions.** Each composite instance has 128 condition bits (member table +12..+15),
  all set when it is built. Each member record carries an enable condition over those bits (layout in
  [model_db.md](model_db.md)); `sw:001790c7` evaluates it, and a member with no condition is always enabled. The
  bits change through `sw:00179cb1` (type `0x06`, a classless object's `0x05`, the parameter map's type-1 nodes and
  the initial values of a class blob); each change rebuilds the list.
- **Active and next lists.** Each composite has two render-pointer lists, one word per member: the active list
  (member table +7 / +8) and the next list (+9 / +10). The list rebuild `sw:001794d2` fills the next list from the
  members whose condition holds and then, under the graph lock `DM 0x9DA73`, swaps the two pairs, so after each
  rebuild the active list lives in the other heap (H7 / H8). Code that walks a composite's active list must read
  +7 / +8 under the graph lock each time, never keep the base.
- **Buffers.** One buffer is 16 words, one 16-sample block. E[6] / E[7] are the pool base of the member's nesting
  depth + 16 x the first index of its input / output list. An n-channel port is n consecutive buffers: channel k is
  at I1 + 16k (input) and I2 + 16k (output).
  - Mono: I1 -> 16 input samples, I2 -> 16 output samples (the same address when the member runs in place).
  - Stereo: I1 -> 32 words, left at I1[0..15], right at I1[16..31]; I2 likewise. The stock stereo effect host
    `0x600096` uses lists [0, 1] for both, so it runs in place (I1 = I2).
  - Neither the channel count nor the sample count is passed: a kernel knows its own width, and the block is always
    16 samples.
- **Built-in routines.** The kind bits of a member record (word 4) pick a copy routine (E[4] = input count, E[5] =
  output count): in-port `sw:00126418` (bit 2, parent input -> member output), out-port `sw:0012645d` (bit 3),
  wire `sw:001264a2` (bit 0, input -> output), zero outputs `sw:001264e1` (bit 1, a silence source). A class-0 member
  with no kind bits (an empty routing position) also gets the zero-outputs routine until type `0x23` binds it. Every
  composite runs `sw:001263a0`, which pushes the loop state and its own I1 / I2 on a PM stack (pointer `DM 0xE387F`)
  and runs the child's list; the port routines read the parent's buffers from there.
- **C kernels.** A C process routine goes through the veneer `sw:001265b0`: R4 = I1 (in), R8 = I2 (out), R12 = the
  object (from E[2]); it saves I7 / B7 / L7 / M15 and switches to the C stack `DM 0xE3884..0xE3923`; `sw:001265dd`
  restores them. Process routines may be ISA (from `0x8C000`) or VISA.
- **Example: the stock stereo primitive `0x9C51`.** Its init `sw:00616804` stages three config words through
  `sw:00600c78` (ids 0, 1, 2 go to `DM 0x212B10`, `0x212B11`, `0x212B12`) and builds the instance with
  `sw:00601093`, which clears instance DM[0..`0x80`], copies the staged words into DM[0] = 16 (samples per block,
  which is also the channel stride), DM[1] = 1/3000 s (the block period, 16 / 48000, as a float) and DM[2] = 2
  (channels), sets DM[`0x2C`] = `0x90`, and puts the staging words back to 16, 1/3000 and 1 (mono). Its process
  routine `sw:0012c088` is the veneer, which calls `sw:0017bfb7`; that stores the input and output pointers in
  instance DM[3] / DM[4] and calls the channel loop `sw:0013b65c`, which reads DM[0] and DM[2] and loops over the
  channels at in + 16c / out + 16c. A C primitive can take its per-instance config the same way.
- **What a kernel must preserve.** I7 / B7 / L7 (the list cursor), M15 (0, used by the call) and the hardware loop
  stack (the list is a DO loop). I3 is reloaded for each entry, and the renderer restores the caller's registers at
  the end, so all other registers are the kernel's. The renderer does not clear the L registers: set L0 / L1 / L2 /
  L8 before using I0 / I1 / I2 / I8 (stock kernels do).
- **Stereo NAM.** A stereo host's primitive member must take [0, 1] in and out (consecutive buffers, as
  `0x600096`'s); its kernel processes I1[0..15] -> I2[0..15] and I1[16..31] -> I2[16..31], as `0x9C51` does. The
  repo's NAM entry already takes in = I1 and out = I2, so only the second channel at +16 is new; a C kernel can keep
  the stride and channel count in its instance as `0x9C51` does.

## Class hook functions

[verified offline unless marked]

- **Binding.** `sw:001792c5` looks a primitive id up in the primitive trie (`DM 0x9DA51`, `sw:0017a3e1`), copies
  registry words +1..+4 into object +`0x1F..0x22` (0 means a no-op, `sw:001792bf`) and +5 into object +`0x23` (the
  process routine), then calls the init hook. Composite ids go to `sw:00179615`. The registry's DM / PM words (+6 /
  +7) are never read: an instance's sizes come only from its Blob 0 member record.
- **The hooks**, with primitive `0x822` (registry record `DM 0x2004B0`) as the example:
  - init (+1, `sw:0061343a`): clears instance DM[0..`0x90`] and PM[0..`0xC`] (fixed sizes, not the record's), sets
    DM[3] = 1 and DM[4] = 0, and clears two global scratch areas its kernel uses, `DM 0xE3FC8` (12 words) and
    `DM 0xE3FD4` (10 words);
  - +2 (0 for `0x822`): called by the walk `sw:00179ff2` after a slot rebuild;
  - reset (+3, `sw:0061349e`): clears PM[3..12]; the list rebuild `sw:001794d2` calls it for every primitive member
    that is not enabled, at every rebuild;
  - set-param (+4, `sw:00613387`, R4 = parameter id, R8 = value pointer, R12 = object): ids 5..`0x90` go to DM[id]
    and set DM[3] = 1; ids 2..4 go to DM[0..2], and also to PM[0..2] while `DM 0xC74A0` (sub `0x0F`) is set; id 9000
    goes to DM[4] and clears PM[3..12]. Called for each initial value at instantiation and through the class's
    parameter map for types `0x05` / `0x28`.
  - process (+5): `sw:0012a04e`. Instance DM[4] selects its routine from the mode table `DM 0xE3E18`; modes 12 and 13
    are VISA routines (`sw:0060ba63`, `sw:0060bab8`).
- **The `0x822` scratch areas.** `DM 0xE3FC8..0xE3FDD` is used only by `0x822`'s own code: its kernel, its init and
  its mode 12 / 13 routines. The words around it are jump tables. Stock firmware clears it every time any `0x822`
  instance is created.
- **What the framework does not clear.** Re-instantiating a slot resets each sub-heap cursor and clears only the
  37-word object records (`sw:00179615`): an instance's DM / PM / SDRAM keep the previous occupant's words. A
  kernel must initialise all of its own state past what its init hook clears.
- **For the repo's NAM build** (class `0x128`, record `DM 0x200088`, using `0x822`'s three hooks):
  - while the block is bypassed every list rebuild zeroes its PM[3..12];
  - creating a NAM instance zeroes `DM 0xE3FC8..0xE3FDD`, as creating any `0x822` does; this can only matter to a
    live `0x822` block running mode 12 or 13 at that moment;
  - init's DM[3] = 1 matches the Floor NAM kernel's own "a parameter was written" flag, so it only forces one model
    check; the kernel does not read DM[4]; its own state starts at DM[12] (cleared by init), its PM state above PM[12]
    and its rings above DM `0x90` are cleared by the model load. That these effects are harmless is [inferred] from
    reading the kernel (see "Open questions").

## The idle word DM 0xC3B9B

- **What writes it.** [verified offline] Only the background loop at the end of `dsp_main` (`sw:0017470c`, write at
  `sw:00174725`): it spins 5,000,000 passes of a count-down loop, measures them with the cycle counter (EMUCLK), stores
  3.0e9 divided by the elapsed cycles as a float (divide `sw:001267ae`) and starts again.
- **What it measures.** The spin is the only code that runs outside a thread [verified offline], so every thread and
  interrupt lengthens its window: graph rendering, host messages, parameter traffic, the control thread, deferred
  events and interrupts, not only the blocks. The scheduler always runs the highest-priority ready thread
  [verified offline], so the spin runs only while no thread is ready; that the word is therefore the DSP's idle share
  is [inferred] (how the start-up context ranks against the threads was not read).
- **Scale.** [inferred] It reads 100 when nothing else runs if one spin pass takes 6 cycles. The spin is two
  instructions, a decrement and a non-delayed conditional jump back [verified offline]; on the 2146x pipeline a taken
  non-delayed jump costs 3 aborted fetches and the condition set just before it 1 stall, so 2 + 3 + 1 = 6. A
  burn-loop test on a unit (FINDINGS, 2026-11-07) agrees: the word tracked added cycles linearly, and its base of
  about 21.7% matched the about 22% found by burning cycles until frames broke [verified on a unit: that test].
- **Core clock.** Start-up `sw:00124249` writes the PLL control register (IOP register `0x2000`) with multiplier 18,
  no divider [verified offline], so the core clock is 18 x CLKIN: 450 MHz with a 25 MHz CLKIN [inferred: CLKIN is a
  board fact]. The DDR2 set-up `sw:001242c4` programs a refresh divisor of 1,742, which fits a 225 MHz DDR2 clock
  (7.8 us refresh), i.e. half of 450 MHz [inferred].
- **Update rate.** [inferred] One value per 5,000,000 passes [verified offline], about 30 million idle cycles (about
  67 ms of idle time at 450 MHz). The wall-clock period is that divided by the idle fraction (about 86 ms at 22% load,
  155 ms at 57%), and each value is the average over its window.
- **Reading it.** [verified offline] The type `0x20` query id 2 returns 100 minus the word (a load percentage); the
  stock ARM never sends it. Nothing else reads the word.
- **Negative readings.** [verified offline: the arithmetic] The elapsed count is a 32-bit difference converted to a
  float as signed: a window of 2^31 to 2^32 cycles gives a negative value, and a window past 2^32 cycles wraps to a
  small count and reads as a large idle figure (a falsely low load). At 450 MHz [inferred] 2^31 cycles is about
  4.8 s (idle below about 0.6%), and a reading of -225 is a window of 2^32 minus 13.3 million cycles, about 9.5 s,
  just short of the wrap. The same burn-loop test saw the word read about -225 one step before frames broke
  [verified on a unit: FINDINGS, 2026-11-07]; that this was such a window is [inferred].
- **Neighbours.** `DM 0xC3B9C` is a read-and-clear word returned by `sw:0017484a`, not load-related. `DM 0xC3B9A`
  belongs to the fault stop (below).

## Fault stop

[verified offline]

- **`sw:00124204`** turns interrupts off, stores R15 at `DM 0xC3B9A`, clears the `0x4E0`-word block at
  `DM 0xC74E0`, writes the pair `{0xDEADBEEF, R15}` at `DM 0xC62E2` and at `DM 0xC63E2`, and loops forever.
- **`DM 0xC3B9A` is the address of the failed check.** Every caller loads R15 with its own code address before the
  jump. The callers: `sw:0017483f`, `sw:00174ce3` and `sw:00174d0e` (a word-sum mismatch), `sw:00178098` (a short
  notification write), `sw:0017be91` (the event thread) and the stub `sw:0012447a`.
- **Checksum mismatches** are counted in `DM 0xC4882` by `sw:00174bf6` just before the stop; type `0x20` query 11
  returns the count.
- After a DSP hang, `DM 0xC3B9A` and the two marker pairs say which check stopped it.

## Heaps

- **`mem_init`** `sw:0017a099` runs on every graph load (types `0x18`, `0x01` and `0x19`), not only once at
  start-up. The stock ARM sends `0x18` only at bring-up. [verified offline] It registers the 5 audio-buffer pools
  (below) at `DM 0x9DA20`, then 9 heaps as `{base, end, current}` at `DM 0x9DA2F..0x9DA49`, zero-fills every heap at
  its full size and every pool, aligns H2 to 1K words, and takes the root object (`0x25` words from H5, pointer at
  `DM 0x9DA4A`) and its member table (`0x10` words from H3, `DM 0x9DA4B`). So anything a feature keeps in a
  registered heap is lost on a graph load. [verified offline]
- **How members draw from the heaps.** [verified offline] The heap entries travel as a 27-word set, 3 words per
  heap; each object record's words 0..`0x1A` are its own copy (heap k at words 3k..3k+2). A composite member's copy
  starts at its parent's cursor and ends at its budget. `sw:001796f2` takes, per member record (Blob 0,
  [model_db.md](model_db.md)):

  | Member record word | Heap | Taken |
  |---|---|---|
  | +13 DM words | H0 | the instance's DM |
  | +14 PM words | H1 | the instance's PM |
  | +15 SDRAM words | H2 | the instance's SDRAM (a composite's base rounded up to 1K) |
  | +16 composites | H3 | 16 words each (member table) |
  | +17 objects | H4, H5, H7, H8 | 8 words each (render entry), 37 (object record), 1 (active list), 1 (next list) |
  | +18 shared blocks | H6 | 6 words each |

- **Member table** (16 words, H3): [0] parent argument, [1] the render entries (H4), [2] member count, [3] the object
  records (H5), [5] the shared-block records (H6), [6] their count, [7] / [8] active list and count, [9] / [10] next
  list and count, [11] class descriptor, [12..15] the 128 condition bits (all 1 at build). [verified offline]
- **Shared blocks.** [verified offline] A composite's class lists shared blocks (composite header words 4 / 5 in
  Blob 0, 4 words each). Each gets a 6-word record in H6, `{DM block, DM words, PM block, PM words, SDRAM block,
  SDRAM words}`, with its own DM block (H0) and PM block (H1), both zeroed, and an SDRAM block (H2, not zeroed). A
  member whose record word 19 names one (1-based, 0 = none) gets that record's address in object +`0x24`, so all
  members naming the same index share the same memory. A primitive's instance DM / PM / SDRAM blocks are not zeroed.

  | Heap | Range (base..end) | Size | Holds |
  |---|---|---|---|
  | H0 | `0x96BA4..0x9BA5F` | `0x4EBB` | instance DM, on-chip block 0 |
  | H1 | `0xE4466..0xE674A` | `0x22E4` | instance PM, on-chip block 3 |
  | H2 | `0x328000..0xED7000` | `0xBAF000` | instance SDRAM |
  | H3 | `0x9BB60..0x9C530` | `0x9D0` | member tables, 16 words per composite |
  | H4 | `0xB2000..0xB73B8` | `0x53B8` | 8-word render entries |
  | H5 | `0x297318..0x2AF64B` | `0x18333` | 37-word object records |
  | H6 | `0x2AF64C..0x2AF982` | `0x336` | 6-word shared-block records |
  | H7, H8 | `0x9C530..0x9CFA7`, `0x9CFA8..0x9DA1F` | `0xA77` each | the active and next render lists, one word per member, trading roles at every rebuild |

- **H4 on a running unit.** A read of `DM 0xB2000..0xB73B8` from a running unit showed it filled with 8-word entries
  whose routine words are ISA addresses (`0x8Cxxx`), as the render-entry layout says [verified on a unit: that read].
- **The heaps are sized to the root graphs.** [verified offline: sizes computed from the root graphs] H0 and H2 are
  DSP 0's root exactly, H1, H3 (157 x 16), H5 (2,679 x 37: DSP 1's 2,678 members plus the root) and H6 (137 x 6)
  DSP 1's. The root takes only its object record (H5) and member table (H3), no render entry or list word, so H4, H7
  and H8 keep exactly one object's worth spare (8, 1 and 1 words). Bigger or more blocks have to fit the per-slot
  budgets instead.
- **Per-slot budgets.** [verified offline] The amp placeholder (member 3 of the amp harness `0x60000D`, class
  `0x6000C9`) allows DM `0x596`, PM `0x1FA`, SDRAM `0x800`, 3 composites, 154 objects and 6 shared blocks. A class
  that needs more than any of these fails to bind. The fx slot budgets are in [model_db.md](model_db.md).
- **Audio buffer pools.** [verified offline] Bases at `DM 0x96748..` (`0x96754`, `0x96844`, `0x968E4`, `0x96AC4`,
  `0x96B84`, end `0x96BA4`), sizes at `DM 0x9674E..` (16 x the buffer count), descriptors `{base, end, current}` at
  `DM 0x9DA20`: one pool per nesting depth 0..4 (the root is depth 0), holding 15, 10, 30, 12 and 2 buffers of 16
  words. These are built into Entry 2; Blob 0's header carries the same five counts, but the DSP uses its own copy.
  A member's input and output lists must stay inside its depth's pool (else -`0x792B` / -`0x7941`), and graphs nest
  at most 5 deep (a deeper member is refused, -`0x7AC3`). A stereo port takes 2 consecutive buffers at its depth.
- **SDRAM pools.** [verified offline] `sw:0017b300` registers 6 more pools at `DM 0xE39FB` over
  `0x12E7CFC..0x135DF2F`, the highest SDRAM address the code uses statically.

## Class registry and the parameter map

- **Two tables, not one.** [verified offline] Entry 2's registry block at `DM 0x200000` is 290 8-word records, but
  only the first 202 (`0x200000..0x20064F`) are primitive classes: `sw:0060b6c1` inserts `0x650` / 8 = `0xCA` records
  (count at `sw:0060b6cf`) into the primitive trie `DM 0x9DA51` (nodes from `0x200910`, insert `sw:0060b7b4`). The
  other 88 (`0x200650..0x20090F`) are registered by app init into a second trie (`DM 0xE3A0D`, pointer
  `DM 0xC7FE9`) with low ids such as `0xA`, `0xB`, `0xD`. Ids such as `0x4A`, `0x4E` and `0x50` that FINDINGS says to
  avoid are in this second table, not primitives.
- **The second table holds the parameter map's node types.** [verified offline] The parameter map is a small
  dataflow network that each class instance builds when its class is applied (types `0x03` / `0x13`); model blobs
  name its node types by these ids, which [model_db.md](model_db.md) and [dsp_messages.md](dsp_messages.md) call
  parameter-map operations. A record is `{id, +1 set-input (node, input, value), +2 connect (called once per link
  at build, sw:0017a564), +3 get (node, input), +4 output read (sw:0017a82e), +5 init (node, argument count,
  arguments), +6 teardown, +7 state words (0..0x15)}`. 23 records have a +6 hook. The one read, of types `0x16` /
  `0x17` (`sw:0061b312`), cancels the node's timer and removes its listener; that +6 is a teardown hook in every
  record is [inferred] from that read.
- **Building the network.** [verified offline] `sw:0017b092` (class section, class instance): for each of the
  section's 10-word node entries (section word `0x12`; node index, type id, arguments, argument count, flags),
  `sw:0017a651` fills an 11-word node at instance +`0x23` + 11 x index (node +1 = instance +`0x1B`, +2 = flags,
  +3..+8 = record +1..+6) and calls init; then it connects the section's links (section word `0x13`); then it does
  the same for each child class (instance +`0x21`, `0x2E` words each).
- **Using it.** [verified offline] The class setter `sw:0017a762` looks the parameter id up (instance +4 ids, +6
  count) and calls set-input on every node linked to it. A node passes a value on with `sw:0017a6bf(node, output,
  value)`, which calls set-input on each `{node, input}` linked to that output. The getter `sw:0017a8f6` calls hook
  +3 of the first linked node.
- **Type 1 is the bridge to the graph.** [verified offline] (70 of the root class's 143 nodes.) Arguments `{object,
  index, kind}`: kind 0 -> `sw:00179cb1(object, index, value)`, which sets or clears condition bit `index` of that
  composite and rebuilds its render list; kind 1 -> `sw:00179d31`, a parameter of that object. The tempo and tap
  types are in [dsp_messages.md](dsp_messages.md).
- **A new primitive id** (instead of reusing `0x128`) needs a free record inside the first 202 and the count at
  `sw:0060b6cf` raised; the second table follows directly, so nothing can be appended. [verified offline]

## DSP SDRAM map

[verified offline unless marked]

| Range (DM) | Use |
|---|---|
| `0x200000..0x20064F` | primitive registry, 202 records |
| `0x200650..0x20090F` | parameter-map node types, 88 records |
| `0x200910..0x21CBFF` | registry trie nodes and C data (staged instance config at `0x212B10..0x212B12`) |
| `0x21CC00..0x21CCFF` | L6 Link user-bit ring, channel A (`0x100` words) |
| `0x21CD00..0x21CD05` | user-bit words, channel B |
| `0x21CD06..0x297317` | graph stream buffer for types `0x18` / `0x01` / `0x19` (exactly stock Blob 0) |
| `0x297318..0x2AF64B` | H5, object records |
| `0x2AF64C..0x2AF981` | H6 |
| `0x2AF982..0x2AFA01` | IR flags, one word per slot |
| `0x2AFA02..0x2EFA01` | IR data, 128 slots x `0x800` words |
| `0x2EFA02..0x2F4201` | ring of the deferred-event queue [verified on a unit: rewritten between reads] |
| `0x2F4202..0x2FFFFF` | not used by anything found (below) |
| `0x300000..0x30DABF` | external VISA code [verified on a unit: unchanged at run time] |
| `0x30DAC0..` | NAM builds only: the repo moves H5 here; unused on stock |
| `0x328000..0xED6FFF` | H2, instance SDRAM |
| `0xED7000..0xED8FFF` | host-link rings, 2 x `0x1000` words |
| `0xED9000..0xEE64FB` | class-blob staging for types `0x03` / `0x13` |
| `0xEE64FC..0x12E64FB` | resource cache, `0x400000` words |
| `0x12E64FC..0x12E6CFB` | `slot_obj[1024]`, `slot_ready[1024]` |
| `0x12E6CFC..0x12E7CFB` | value buffer (long `0x05` values, IR load) |
| `0x12E7CFC..0x135DF2F` | SDRAM pools |

- **The deferred-event queue.** [verified offline] Queue header at `DM 0xE3CA4` (capacity, count, peak, read,
  write, buffer), set up by `sw:00609787` from the DSP's app init `sw:0060b846`: `0x800` items of 9 words in the ring
  just past the IR slots. An item is `{three event words, argument, frame counter (2 words), flags, callback, callback
  argument}`. `sw:001770cf` pushes an item stamped with the block counter. Two routines empty the ring:
  - the dispatcher `sw:0017719d`, run by the event thread, calls the item's callback and every listener registered
    for its `{class, id, sub}`;
  - `sw:00176fe8` pops each item and calls only its own callback; the graph-load and rebuild paths (for example
    `sw:0017b3fe`, `sw:0017b608`) use it to empty the queue first.
  Output notifications are pushed by `sw:00179fa2` (`{1, object, output id}`); subs `0x10`, `0x11` and `0x84` post
  through `sw:00177187`. Type `0x20` query 12 reads the capacity and the peak fill.
- **Free-area status of `0x2F4202..0x2FFFFF`** (48,638 words). [verified offline] No registered heap or pool covers
  it, no INIT data or zero-fill block in Entry 2 initialises it, no code immediate or initialised data word points
  into it, and no host message writes there (each writes only into the fixed areas above). Two reads a minute apart
  with a light preset showed it unchanged [verified on a unit]. Whether it stays unchanged under load is open: it is
  a candidate until the check under "Open questions" has been run.
- **Above the external code.** The objects seen in live reads from `0x30DAC0` (up to `0x31260D`) were taken on a NAM
  build, which moves the DSP's 37-word object heap there (`stage_model.py`) [verified on a unit: those reads]. On
  stock firmware nothing is placed there [verified offline].
- **SDRAM size.** The DDR2 controller is set up in `sw:001242c4` (IOP registers `0x1812..0x1817`, refresh
  `0x181D`), with a dummy read of `DM 0x200000`. The code's highest static use (`0x135DF2F`) already needs more than
  64 MB, so a 128 MB part (top `0x21FFFFF`) is likely [inferred].

## Running custom ISA code on the DSP

What a feature kernel written in the 48-bit ISA (an amp-slot kernel, like the repo's NAM builds) meets on the chip.
The repo's simulator (`tools/sharc/ssim.py`) shows none of these, so each needs a rule in the build or its tests.

- **Large offsets in register-relative loads read 0.** [verified on a unit: a test kernel on DSP 1] A load
  `DM(<data32>, Ia)` (ISA Type 15) with offset `0x9B759` and `I4 = 0` read 0 on the chip, where the simulator reads
  the word. The same word read as `MODIFY(I4, 0x9B759)` then `DM(0, I4)` returned it. Across the whole stock
  listing, Type 15 offsets stay within -1038..`0x40B` [verified offline]. Rule: keep Type 15 offsets in that range,
  and put a larger address in the I register (`MODIFY` or `I = const`) first.
- **The instruction-cache flush.** The stock program has one `FLUSH CACHE`, at ISA `PM 0x8C23E` (`sw:001246ba`), in
  the start-up code, and it switches the cache off around it [verified offline]:
  `BIT SET MODE2 0x10` (CADIS), one instruction, `FLUSH CACHE`, `BIT CLR MODE2 0x10`. A test kernel that ran a bare
  `FLUSH CACHE` with the cache on froze the whole unit (USB and display) the first time that path ran. The same
  kernel's paths up to that point ran without fault [verified on a unit: DSP 1, a test kernel, power cycle needed].
  Rule: copy stock's bracket, and restore MODE2 as it was. That the bracket is enough is [inferred] from stock's use
  until a kernel with it has run.
- **ISA code as seen in data memory.** 48-bit instructions occupy three normal words per two instructions: the six
  bytes of each instruction in turn, little-endian, the same packing as the loader's INIT_L48 payload. In Block 0,
  `PM 0x8C000` is `DM 0x92000` (DM = `0x92000` + 3/2 (PM - `0x8C000`)). In Block 3 both views start at `0xE0000`
  (DM = `0xE0000` + 3/2 (PM - `0xE0000`)). So a kernel can write code with plain 32-bit data writes. [verified on a
  unit, read-only: stock code at `PM 0x8C100` read at `DM 0x92180`, and test code loaded at `PM 0xE4464` and
  `PM 0x925D6` read at `DM 0xE6696` and `DM 0x9B8C1`, each equal to the image's INIT_L48 payload]
- **External-port DMA chains.** The registers are DMAC0 / DMAC1 `0x180B` / `0x180C`. Channel 0 has EIEP0, EMEP0, ECEP0,
  IIEP0, IMEP0, ICEP0, CPEP0 at `0x1820..0x1826`, and channel 1 the same at `0x1830..0x1836`. A TCB is 6 words
  `{CP, EMEP, EIEP, ICEP, IMEP, IIEP}`. CP is the address of the next TCB's IIEP word & `0x7FFFF`, and 0 ends the
  chain. A chain starts with DMACx = `0x20` (flush), CPEPx = 0, DMACx = `0x5` (DEN | CHEN; `| 0x2`, TRAN, for internal
  to external), then CPEPx = the first TCB's IIEP address & `0x7FFFF`. It is done when DMACx & `0x1300000` (DMAS |
  CHS | EXTS) is 0. During a chain, CPEPx holds the next TCB's pointer and ECEPx the words left in the current one.
  [verified on a unit: a test kernel's chains on DSP 1, and live reads of these registers]
- **External-port DMA is slow next to the core.** [verified on a unit: DSP 1, a test kernel] A read chain (SDRAM to
  Block 1, channel 0) and a write chain (Block 1 to SDRAM, channel 1) running together while the core computed moved
  832 words in 22,445 cycles, about 27 cycles a word for both channels together. The remaining 1,600 words finished
  within 27,260 cycles with the core in a polling loop (17 cycles a word or less). How fast one channel alone is, and
  how much core activity slows it, is [U-DSP-10](UNKNOWNS.md#u-dsp-10). A design that moves thousands of words per
  16-sample block through the external port should budget from these numbers, not from a nominal bus rate.

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#dsp_core) (U-DSP-1..2, 4..10).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x1000e1c8` | dspMgr_connectDsp | H | dsp 0 -> link 0x110, dsp 1 -> 0x210, ctx client = 0x28156D38 + dsp*0xA4A8; flags 0, so the DSP links have no timeouts |
| `sw:00124204` | fault_stop | H | Interrupts off (MODE1 IRPTEN clear), DM 0xC3B9A = R15 (every caller loads R15 = its PC), zero DM 0xC74E0 (0x4E0), {0xDEADBEEF, R15} at DM 0xC62E2 and 0xC63E2, hang |
| `sw:00124249` | pll_setup | M | PMCTL (IOP 0x2000) sequence: PLLM = 18, PLLD 0, INDIV 0, DIVEN; CCLK = 18 x CLKIN (450 MHz at 25 MHz) |
| `sw:001242c4` | ddr2_setup | M | DDR2 controller set-up (IOP 0x1812..0x1817, refresh register 0x181D, refresh divisor 1742) |
| `sw:001246ba` | start_cache_flush | H | The stock program's only FLUSH CACHE (ISA PM 0x8C23E), inside BIT SET / CLR MODE2 0x10 (CADIS) |
| `sw:00125fc8` | dai_isr | H | Reads IOP 0x2488: bit 26 -> sw:12608e, bit 2 -> sw:12616f (pulse bit 7 of IOP 0x24A8), bit 1 -> post DM 0xC7395 |
| `sw:0012608e` | dit_userbits_isr | H | Per DIT block (DAI interrupt sw:00125fc8, status bit 26): 6 words ring A -> IOP 0x24E0..0x24E5, 6 words B -> 0x24E8..0x24ED (0 when DM 0xC736C = 0 or ring empty), 0x24EF = 1; wakes writers |
| `sw:0012632e` | graph_render | H | Saves the caller's whole register file (sw:1254EB/1255E1), walks the root member table's active render list (+7 base, +8 count) via sw:126373, restores |
| `sw:00126373` | render_list_run | H | DO loop over render-entry pointers (I7 circular, L7 = count): I15=E\[3\], I0=E\[4\], I8=E\[5\], I1=E\[6\], I2=E\[7\], I3=E; CALL (M15,I15) with M15=0 |
| `sw:001263a0` | render_composite (0x8CBE0) | H | Process routine of every composite: pushes loop state and its I1/I2 on the PM stack at DM 0xE387F, runs the child's active list, pops |
| `sw:00126418` | port_in_copy (0x8CC08) | H | In-port member (flag bit2): copies 16 x I8 words from the parent's input (stacked I1) to the member's output I2 |
| `sw:0012645d` | port_out_copy (0x8CC1F) | H | Out-port member (flag bit3): copies 16 x I0 words from the member's input I1 to the parent's output (stacked I2) |
| `sw:001264a2` | wire_copy (0x8CC36) | H | Wire member (flag bit0): copies 16 x I0 words I1 -> I2 |
| `sw:001264e1` | zero_outputs (0x8CC4B) | H | Silence member (flag bit1) and type-0x23 transition: zero-fills 16 x I8 words at I2 (I8 = n_out) |
| `sw:001265b0` | c_process_enter | H | ISA veneer prologue for C process routines: R4=I1 (in), R8=I2 (out), R12=DM(2,I3) (object); saves I7/B7/L7/M15 to DM 0xE3880..0xE3883; C stack DM 0xE3884..0xE3923 |
| `sw:001265dd` | c_process_leave | H | Restores L7/B7/I7/M15 saved by c_process_enter |
| `sw:001267ae` | fdiv | H | Float divide R0 / R1 (RECIPS + Newton steps) |
| `sw:0012a04e` | prim822_process | H | 0x822's ISA kernel (process 0x8E01A); uses DM 0xE3FC8 / 0xE3FD4 as scratch |
| `sw:0012c088` | prim9c51_process | H | Process routine of primitive 0x9C51 (registry 0x2005C8): C veneer -> sw:0017BFB7 -> channel loop sw:0013B65C |
| `sw:0012c40c` | sem_post | H | Count + 1 (capped), wakes waiters, raises the reschedule interrupt when the woken priority >= the running one |
| `sw:0012c469` | sched_pick_next | H | Walks ready list DM 0xE4159, returns the TCB with the largest priority word (first queued among equals) |
| `sw:0012c502` | sched_ready_insert | H | Moves a TCB node to the tail of a list |
| `sw:0012c5ec` | thread_init | H | Fills TCB words 2..0xB and the initial PM/DM stack frame for a new thread |
| `sw:0012c679` | thread_create | H | (tcb, entry, prio, arg on stack): tcb\[0\] = prio, tcb\[8\] = entry, tcb\[1\] = arg, then sw:12C5EC sets up the 12-word TCB and stack |
| `sw:0013b65c` | prim9c51_dsp | H | Channel loop c = 0..inst\[2\]-1 over in + c*inst\[0\] and out + c*inst\[0\] (channel k at +16k); init sets 16 and 2 (M) |
| `sw:0017461e` | dsp_main | H | Start-up calls (app init 60B846; last, sw:124405 clears FLAGS bit 6, a flag pin), then the background idle-measurement loop at sw:17470C |
| `sw:00174895` | link_worker_thread | M | Thread prio 1 (TCB DM 0xC3B9D): starts a 200-tick timer on lower link DM 0xC4687, then serves work queue DM 0xC4653 forever |
| `sw:001755b4` | link12_thread | H | Port 0x12 loop: header type 1..5 via DM 0xC64EF: 1 AES3 96 kHz + link feed on, 2 S/PDIF consumer, 3 AES3 professional, 4 rate code, 5 link data into ring DM 0xC7381; mode word DM 0xC64EE |
| `sw:0017579e` | timer_tick_cb | H | Posts DM 0xC65EE |
| `sw:001757ae` | timer_tick_thread | H | Prio 0x56: pend DM 0xC65EE, advance timer list DM 0xC65F3 by 100, run due timers |
| `sw:00175861` | variax_status_cb | H | On a change of sw:608a76 stores it in DM 0xC6710 and sends {0x01000001, status} |
| `sw:00176c88` | msp_read | H | vtbl\[0\]: waits on obj+1 while the rx ring is empty and state is 3; copies or skips; adds 4 x words read to obj+0x6F and queues the tx job to send the window update. |
| `sw:00176db5` | msp_skip | H | vtbl\[2\]: discard n received words (read with no destination); -43 on bad args. |
| `sw:00176dd5` | msp_write | H | vtbl\[1\]: while words remain: state != 3 -> -4; tx ring free 0 -> queue tx job, wait on obj+1 (no timeout); else copy. Returns n. Blocks the caller for as long as the ring stays full. |
| `sw:00176ef4` | msp_flush | H | vtbl\[3\]: arg 0: queue the tx job if data is pending, no wait (used by host loop and notify). Arg != 0: wait until nothing is pending. |
| `sw:00176fe8` | defq_drain_callbacks | H | Under the queue mutex pops each deferred item and calls only its own callback; used before graph loads and rebuilds |
| `sw:001770cf` | defq_push | H | Adds a deferred record with interrupts masked only (no mutex); returns -9 when full. Producers never wait. |
| `sw:0017719d` | defq_dispatch | H | Drains the deferred queue (9-word records) under the queue mutex and listener mutex DM 0xC7356; calls the record callback and every listener on {e0,e1,e2}. |
| `sw:00177607` | dir_status_thread | H | Prio 0x32: pend DM 0xC7395, call the DM 0xC737B callbacks in table DM 0xE205E |
| `sw:0017763d` | ring_write_from_link | H | (ring, link, n): reads n words from the link into the ring, waiting while it is full |
| `sw:00177d1d` | audio_dma_cb | H | Posts semaphore DM 0xC74D4 (sem_post sw:12C40C); registered twice in sw:60B27E |
| `sw:00177d2d` | audio_frame_loop | H | Pend DM 0xC74D4, lock DM 0x9DA73; variant by DM 0xC7360; graph_render only when DM 0xC74C4 and DM 0xC74A2 are non-zero; counts blocks in DM 0xC7EA1/2 |
| `sw:00177f42` | msg_read_payload | H | (stream, len, hdrbuf, nhdr, tailbuf, maxtail): reads nhdr words into hdrbuf and the remaining len-nhdr words into tailbuf; error -42 if len > nhdr+maxtail (rest discarded), -41 on short read |
| `sw:00177fdb` | notify_output_cb | H | Listener callback: lock 0xC7FE3; drop if tx ring free < n+4; else write {DM 0xC7EB2, n+2, key, outputId} + n values, flush(0); short write -> fault stop 124204. |
| `sw:001780a8` | host_msg_loop | H | Host thread (prio 0x55): accept, hello 0x7D65EAE5, then per message: header, handler, reply {w1, status, data} under DM 0xC7FE3, flush |
| `sw:001781f3` | msg01_load_graph | H | {slot} + graph stream: graph load with sel 0 (Blob 0's default top composite, both roots); slot_obj\[slot\] = root, ready |
| `sw:0017825f` | msg02_reinstantiate_slot | H | {slot, x}: ready = 0; api_reinstantiate; ready = 1. slot_obj is not rewritten (the root always sits at DM 0x297318) |
| `sw:001782de` | msg03_apply_class_blob | H | {slot} + blob into DM 0xED9000, applied to the existing slot object by sw:17BB1A; ready cleared during the load |
| `sw:0017835c` | msg04_bind_member_slot | H | {parent slot, member index (1-based), new slot}: slot_obj\[new slot\] = that member's object, ready; nothing is created |
| `sw:001783ed` | msg05_set_param | H | {slot, param} + value (up to 0x40 words inline, else via DM 0x12E6CFC): class setter sw:17A762, or sw:179CB1 for a classless object |
| `sw:00178468` | msg06_set_param_direct | H | {slot, id} + up to 0x40 words -> sw:179CB1 (no class setter): primitive set hook, or set / clear composite condition bit id and rebuild |
| `sw:00178544` | msg08_get_param | H | {slot, param}: slot must be ready; api_get_param -> class getter 17A8F6 writes <=0x40 words; reply {token, n, words} |
| `sw:0017878b` | msg0e_subscribe | H | {slot, output id, key}: adds a listener with callback sw:177FDB and the ARM's key; reply {w1, 1, handle} |
| `sw:00178807` | msg0f_unsubscribe_all | H | {slot}: slot must be ready; listener_remove_cb(obj, 0x177FDB) removes every host subscription of that object |
| `sw:00178867` | msg10_cache_info | H | No payload; replies {token, 2, -1 (M15), 0x400000} = the resource cache size in words. Nothing is freed on the DSP |
| `sw:00178875` | msg11_cache_upload | H | {id, offset, count} + count words -> DM 0xEE64FC+offset; needs offset+count <= 0x400000 and count == payload length (else payload discarded, -46); id is not used by the DSP |
| `sw:001788ef` | msg12_ack3 | H | Reads 3 words and replies status 0; no DSP-side action |
| `sw:00178912` | msg13_apply_class_from_cache | H | {slot, x, offset, count}: count <= 0xD4FB, offset+count <= 0x400000; ready=0; memcpy cache+offset -> 0xED9000, then the same api_apply_class_blob as 0x03; ready=1 |
| `sw:001789bd` | msg18_load_root_graph | H | {sel, slot} + stream into DM 0x21CD06 -> sw:17B3FE: heaps reset, Blob 0 parsed, root built (sel n: composite n-1; sel 0: default top composite) |
| `sw:00178a36` | msg19_load_description | H | {slot} + graph stream: mem_init and parse only, no root build |
| `sw:00178aa1` | msg20_query | H | {id}: 1 a constant, 2 100 - float DM 0xC3B9B (load %), 3 48000, 11 DM 0xC4882, 12 deferred-queue capacity and peak (peak cleared), 13 a string; 4..10 -3 |
| `sw:00178adb` | msg21_subcmd | H | {sub} + value (0xF0 uses a 0x1000-word buffer): subs 0x0F..0x12 via DM 0xC7EEB (index sub-0x0F), 0x80..0x84 via DM 0xC7EEF, 0xF0 IR load, 0xF1 IR clear, others -3 |
| `sw:00178ba3` | msg22_ping | H | {x}: reply {token, 3, DM 0xC7EA1, (word not written), x}. DM 0xC7EA1 is the audio block counter incremented by the frame loop (carry into 0xC7EA2) |
| `sw:00178bd2` | msg23_route_member | H | {parent slot, a, b}: if b is an empty class-0 member with a's in / out counts, b's entry runs a's object with b's buffers |
| `sw:00178c48` | msg27_cache_move | H | {?, srcOff, srcLen, ?, dstOff, dstLen}: memmove of min(srcLen,dstLen) words inside the cache (0xEE64FC), both ranges must end <= 0x400000; overlap-safe |
| `sw:00178cc7` | msg28_set_param_batch | H | {n} + n x {slot, param, value}: under the API lock each ready slot goes to the 0x05 setter (1-word value); replies n |
| `sw:00178e9e` | blob0_relocate | H | (see the note) |
| `sw:001790c7` | member_condition_eval | H | (member record +1, 128-bit set) -> 1 active / 0: groups of terms, term = 2 x bit + polarity, true when bit != polarity |
| `sw:00179205` | control_thread | H | Thread prio 0x58 (TCB DM 0xC74AF): pends DM 0xC74C7, runs sw:16F3F8 / sw:173930 work |
| `sw:001792b3` | is_root | H | Returns 1 when obj == DM 0x9DA4A |
| `sw:001792c5` | obj_bind_primitive | H | Looks the id up in trie DM 0x9DA51; obj\[0x1F..0x22\] = record +1..+4, obj\[0x23\] = +5; calls init; composites go to sw:179615 |
| `sw:00179393` | obj_refresh_entries | H | For every parent render entry holding this object: routine = obj\[0x23\], I0/I8 = obj DM/PM base (0 if empty); composites get 0x8CBE0 |
| `sw:001794d2` | composite_rebuild_list | H | Builds the next list in member table +9/+10, then under DM 0x9DA73 swaps it with the active list +7/+8 (H7/H8 alternate roles) |
| `sw:00179615` | obj_instantiate_composite | H | Marks the composite, resets each sub-heap cursor, clears the H5 record range, builds members (sw:1796F2) and the render list (sw:1794D2) |
| `sw:001796f2` | obj_instantiate_members | H | Per member record: +13 DM -> H0, +14 PM -> H1, +15 SDRAM -> H2 (1K-aligned), +16 -> H3, +17 -> H4/H5/H7/H8, +18 -> H6; kind bits pick the routine |
| `sw:00179cb1` | obj_set_condition_bit | H | Type 0x06 and node type 1: primitive -> its set hook; composite -> set / clear condition bit (member table +12..+15) and rebuild the list |
| `sw:00179dd8` | obj_route_member | H | with a's n_in/n_out, b's entry gets zero_outputs, then b's entry object = a's object and its entries are refreshed: position b runs a's object with b's buffers |
| `sw:00179fa2` | post_output_event | H | Pushes {1, object, output id} on the deferred queue (output notifications) |
| `sw:00179ff2` | obj_walk_f2 | M | Recursive walk calling obj\[0x20\] (registry +2) on primitives; called from sw:179EAC (from api_reinstantiate and sw:17B9D8) |
| `sw:0017a099` | mem_init | H | Zero-fills the 5 buffer pools and the 9 heaps on every graph load; root object = first H5 record (DM 0x297318), root member table from H3 |
| `sw:0017a2bc` | root_build | H | Root instance: index 0 -> the 7-word top record at Blob 0 header word 8 (both roots), index n -> composite n - 1; then sw:001796f2 / sw:001794d2 |
| `sw:0017a3e1` | id_trie_lookup | H | 16-way nibble trie lookup (table, id) -> record pointer; used for primitives (DM 0x9DA51) and ops (DM 0xC7FE9) |
| `sw:0017a564` | opnode_connect | H | Calls the node's connect hook (record +2) for one link |
| `sw:0017a651` | opnode_create | H | Changed: node +1 = instance +0x1B, +2 = entry flags, +3..+8 = record +1..+6; calls init (record +5) with (node, arg count, args) |
| `sw:0017a6bf` | opnode_emit | H | (node, output, value): calls set-input (node +3) of every {node, input} linked to that output |
| `sw:0017a762` | class_set_param | H | Parameter id -> index (instance +4 ids, +6 count) -> set-input on each linked node |
| `sw:0017a8f6` | class_get_param | H | Parameter id -> first linked node's hook +3 (node +5) |
| `sw:0017b092` | class_build_nodes | H | Builds a class instance's parameter-map nodes (11 words each at instance +0x23), links them, recurses into child classes |
| `sw:0017b300` | sdram_pools_init | H | Clears and registers 6 more SDRAM pools at DM 0xE39FB.. ({base,end,cur}): 0x12E7D2A..0x135DF30 (+0x2E words at 0x12E7CFC); highest statically used SDRAM address 0x135DF2F |
| `sw:0017b3fe` | api_load_graph | H | API lock, drain deferred queue, graph_load sw:60b1a9, unlock (wrapper only) |
| `sw:0017b608` | api_reinstantiate | H | Under API lock DM 0xE3C9E: root -> drain deferred queue, sw:60B11C(x - 0x600000 + 1) (x - 0x600000 < 0 -> -0xC56E); else sw:179EAC(obj, x) |
| `sw:0017bb1a` | api_apply_class_blob | H | Class apply: blob word 0 must be 3; relocates, registers the class, binds members, builds the parameter map (sw:17B092), applies initial values |
| `sw:0017be25` | event_thread | H | Thread prio 8 (created in dsp_app_init 60B892): pend sem DM 0xE3CBF, lock API lock DM 0xE3C9E, defq_dispatch(0xE3CA4), a second queue DM 0xE3CB2 (17753A), unlock, repeat. |
| `sw:0017bfb7` | prim9c51_wrap | H | Stores the in / out pointers in instance DM\[3\] / DM\[4\], then calls the channel loop sw:0013B65C |
| `sw:00600c78` | cfg_stage_set | H | (id, valueptr): id 0/1/2 -> DM 0x212B10/11/12 (staged samples-per-block, block period, channels); id 3 no-op; returns 0 |
| `sw:00601093` | inst_cfg_build | H | Zero-fills instance DM\[0..0x80\]; DM\[0..2\] = staged 16, 1/3000, channels; DM\[0x2C\] = 0x90; resets the staging to 16, 1/3000, 1 |
| `sw:00608672` | link12_setup | H | Both DSPs: thread 0x54 sw:001755b4, stream link DM 0xE15BC on port 0x12; user-bit buffers (sw:0060a1f2) and channel-B pattern |
| `sw:00608838` | variax_rx_thread | H | Reads UART bytes, frames MIDI messages (running status, SysEx), sends them to the ARM as type-3 packets on port 0x13 while connected |
| `sw:00608aad` | variax_link_thread | H | Thread prio 0x52: accept loop on port 0x13 (link DM 0xE1EC8); header types 2..6 via DM 0xC6711 |
| `sw:00608df6` | variax_link_setup | H | Only on the DM 0xC7360 = 0 DSP: builds stream link DM 0xE1EC8 on port 0x13, mutex DM 0xE2052, threads 0x52 sw:00608aad and 0x57 sw:00608838, UART0 at 31,250 baud (sw:0060afc5); sets DM 0xC6707 = 1 |
| `sw:006093a8` | hostlink_accept | H | Resets both rings, waits on the condition for a SYN (state 1), sets own receive limit obj+0x6F = 4 x rx free, state 3, queues SYN-ACK. |
| `sw:00609578` | hostlink_init | H | Stream-port init: rx ring obj+0x10, tx ring obj+0x18, condition obj+1, vtable DM 0xC6872, lower-link client obj+8 |
| `sw:00609687` | hostlink_reset | M | Closes the link after an error (state handling, wakes waiters); read in part. |
| `sw:00609daf` | dsp_strap_read | H | At start (from dsp_main): DM 0xC7360 = bit 13 of IOP 0x1C31 as 0 / 1; the word picks the DSP's role |
| `sw:00609dc8` | dir_status_register | H | Adds a callback to table DM 0xE205E (count DM 0xC737B; accepted only while the count is below 2) |
| `sw:00609dea` | dit_disable | H | Clears bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter off (sub 0x81) |
| `sw:00609dfa` | dit_enable | H | Sets bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter on (subs 0x80, 0x82) |
| `sw:00609e0a` | dit_set_consumer | H | Consumer format: status byte 0 = 0x04 on both channels, IEC 60958 rate code from DM 0xC736E in byte 3; DM 0xC736D = 0 |
| `sw:00609f27` | dit_set_professional | H | Professional (AES3) format: DITCTL top bytes 0x05/0x05, 0x2CC0 to 0x24A1/0x24A2, 0x9E0000 to 0x24D8/0x24DE; DM 0xC736D = 1 |
| `sw:00609f54` | dit_setRateCode | H | Only on the C7360 = 1 DSP: rate code 0..4 -> DM 0xC736E = 44100 / 48000 / 88200 / 96000 / 192000 (>= 5: 48000), reprograms the transmitter |
| `sw:0060a1f2` | dit_userbits_init | H | Ring A DM 0x21CC00 (0x100 words, ptrs DM 0xC7381..0xC7385), buffer B DM 0x21CD00 (6 words, DM 0xC738B..0xC738F), semaphores DM 0xC7386 / 0xC7390, DIRCTL = 0x4C, DIT set-up on the C7360 = 1 DSP |
| `sw:0060b0aa` | sub82_test_pattern | H | If DM 0xC7360 == 1: writes a walking-one pattern (bit 31 down to bit 8, repeating) to both channels of 0x60 stereo pairs at *DM 0xC74DE. Does not write DM 0xC7360 |
| `sw:0060b11c` | root_rebuild | H | (sel, &out): clears DM 0xC74C4 under the graph lock, zeroes DM 0xC74E0, sets bits 0, 1 of DM 0xC487D, builds the root (sw:17A2BC), stores it |
| `sw:0060b1a9` | graph_load | H | Clear root pointer DM 0xC74C4, graph_parse, zero DM 0xC74E0, graph_instantiate_root(sel), store the root |
| `sw:0060b27e` | audio_setup | H | Audio set-up: clears DM 0xC74E0, audio DMA with callback sw:177D1D, frame thread 0x5A, primitive registry, boot listeners {4,0,2} / {4,0,3}, control thread 0x58 |
| `sw:0060b534` | host_thread_setup | H | Clears the slot tables, creates the host thread (sw:1780A8, prio 0x55), inits mutex DM 0xC7FE3, builds link object DM 0xC7F62 (rings at DM 0xED7000) |
| `sw:0060b6c1` | prim_registry_init | H | Inits trie DM 0x9DA51 (nodes from 0x200910) and inserts the first 0xCA = 202 records at 0x200000 (count at sw:60B6CF: R2 = 0x650), then mem_init |
| `sw:0060b7b4` | id_trie_insert | H | Inserts (id, record) into a nibble trie, allocating 0x20-word nodes |
| `sw:0060ba63` | prim822_mode12 | H | 0x822 mode-12 routine (VISA); uses scratch DM 0xE3FC8 / 0xE3FD4 with helper sw:60B938 |
| `sw:0060bab8` | prim822_mode13 | H | 0x822 mode-13 routine (VISA); same scratch use |
| `sw:00613387` | prim822_set_param | H | Registry +4 (obj\[0x22\]): pid 5..0x90 -> DM\[pid\] and DM\[3\] = 1; 2..4 -> DM\[0..2\] (+PM\[0..2\] while DM 0xC74A0 set); 9000 -> DM\[4\], clears PM\[3..12\] |
| `sw:0061343a` | prim822_init | H | Registry +1: clears DM\[0..0x90\] and PM\[0..0xC\], DM\[3\] = 1, DM\[4\] = 0, clears scratch DM 0xE3FC8 (12) and 0xE3FD4 (10) |
| `sw:0061349e` | prim822_reset | H | Registry +3 (obj\[0x21\]): clears PM\[3..12\]; called for a disabled member at each list rebuild |
| `sw:00616804` | prim9c51_init | H | 0x9C51 init: stages 16, 1/3000, 2 and builds the instance via sw:601093 (DM block = obj\[0\]) |
| `sw:0061b312` | pmapOp16_17_teardown | M | Record +6 of types 0x16 / 0x17: cancels the node's timer and removes its listener |
