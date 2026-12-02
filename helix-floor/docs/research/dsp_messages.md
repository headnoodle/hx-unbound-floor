# ARM->DSP messages and the IR path

This note covers how the Floor's ARM main program sends messages to the two SHARC DSPs, what each message type that
stock code sends does, and how a User IR travels from the ARM into DSP memory. It applies to firmware 3.80.0 only.
ARM addresses are in Entry 0 (the ARM main program): the kernel and DSP link driver sit in local SRAM (`0x1000xxxx`)
and the app sits in SDRAM (`0x28xxxxxx`). ARM code is Thumb, so the addresses here are even; add 1 to call one. DSP
addresses are SHARC addresses in Entry 2, which both SHARCs boot. DSP code addresses are short-word (`sw:`) addresses
of the VISA code (the SHARC's variable-length instruction encoding); DSP data addresses (`DM`) are normal-word
(32-bit) data-memory addresses. The DSP's side of the
messages (message loop, slot tables, heaps, memory map) is in [dsp_core.md](dsp_core.md); the ARM's block and routing
layer that produces most of the messages is in [dsp_flow.md](dsp_flow.md); the model database and graph library the
class blobs come from are in [model_db.md](model_db.md). Every message type below was checked on both sides on
2026-12-01, and the context and cache layouts were read on a unit the same day ([verified on a unit] below).

## At a glance

How the ARM loads a model or harness class into a DSP slot (the resource cache on the DSP is managed by the ARM):

```mermaid
sequenceDiagram
    participant APP as appDsp (ARM)
    participant K as DSP manager (ARM kernel)
    participant D as DSP
    Note over APP,D: once per boot a background sweep fills the cache ahead of use
    APP->>K: load class into slot 0x1000caf8
    K->>K: cache lookup 0x10011428
    alt cache hit
        K->>D: type 0x13 {slot, key, offset, size}
    else miss, room in the cache
        K->>D: type 0x11 {key, offset, size} + blob, port corked
        K->>D: type 0x13 {slot, key, offset, size}
    else no room
        K->>D: type 0x03 {slot} + blob, port corked
    end
    K->>D: type 0x04, one per composite member
    D-->>K: a reply to every message
```

## Key facts

- **Layers.** [verified offline] App code calls thin wrappers at `0x28116710..0x2811684c`. These go through
  the veneer table at `0x281566e0..` into the kernel's DSP manager (`0x1000ca1c..0x1000e200`); `0x281167a4` and
  `0x2811684c` are veneers that drop their first argument (to `0x1000d81c` and `0x10010da8`). The manager has one
  control client per DSP; its vtable at `0x1000f1c8` has 28 slots, one send method per message type plus receive and
  cork. Each client writes to a link channel: `0x110` for DSP 0, `0x210` for DSP 1. At boot `0x2810bf34` adds the
  message routes `{0x100, mask 0xff}` -> DSP 0's link and `{0x200, mask 0xff}` -> DSP 1's link (at `0x281157e6` /
  `0x281157f4`), so other ports reach the DSPs the same way: port `0x212` (L6 Link sends, the digital-output path
  and rate) goes to DSP 1, the Variax port `0x113` to DSP 0 ([peripherals.md](peripherals.md)). Per-DSP contexts are at
  `0x28156d28` (DSP 0) and `0x281611d0` (DSP 1), `0xA4A8` bytes each: +8 the DSP index, +`0x228` a pool of reply
  listener nodes, +`0x24C` the reply listener list, +`0x250` the root slot node, +`0x478` the waiters, +`0x47C` the
  token counter, +`0x480` the slot node pool, +`0x5480` its free list, +`0x5484` the resource cache, +`0xA4A0` the
  cork flag, +`0xA4A4` a count of class loads since boot. On an idle unit both contexts read: not corked, no waiters,
  no listeners. [verified on a unit]
- **Load counter** ctx+`0xA4A4`. [verified offline; the values read on a unit] Set to 0 by `0x100105a4`, raised by
  one for every root-graph load (`0x1000e0c0`) and every slot class load (`0x1000caf8`); no reader was found. The unit
  read `0x1D` on DSP 0 and `0x11` on DSP 1: the root graph, the root class, the init harness loads and the current
  preset's classes.
- **Message framing.** [verified offline] Every ARM->DSP message starts with two header words. Word 0 is
  `type << 24 | length in words`. Word 1 (w1) is a reply token, or -1 / -2 (see "Replies"). The payload follows.
  Stock code sends 16 types: `03 04 05 08 0E 0F 10 11 12 13 18 21 22 23 27 28`. The other client methods have no
  stock caller; what the DSP does with the unused types `01 02 06 07 09 0A 0B 19 20` is in [dsp_core.md](dsp_core.md).
- **What each type does** [verified offline, both sides, unless marked]:

  | Type | Payload after the header | What it does |
  |---|---|---|
  | `0x03` | `{slot}` + class blob | load a model or harness class into an existing slot, blob in the message |
  | `0x04` | `{parent slot, member index (1-based), new slot}` | give one member of a loaded composite its own slot id; one message per member |
  | `0x05` | `{slot, param}` + value | set one parameter; every blob value (tag 6) goes this way |
  | `0x08` | `{slot, param}` | read one parameter (sync, the reply carries the value) |
  | `0x0E` | `{slot, output id, key}` | subscribe to a slot output (meters, looper state and so on) |
  | `0x0F` | `{slot}` | drop every subscription of that slot |
  | `0x10` | none | resource-cache size query (sync) |
  | `0x11` | `{key, offset, size}` + blob | write a blob into the resource cache |
  | `0x12` | `{key, offset, size}` | cache entry freed (the DSP only acknowledges) |
  | `0x13` | `{slot, key, offset, size}` | as `0x03`, with the blob taken from the cache |
  | `0x18` | `{dsp + 1, root slot}` + graph stream | load the root graph at bring-up |
  | `0x21` | `{sub}` + value | sub-command (see below) |
  | `0x22` | `{0}` | handshake at bring-up (sync; the DSP replies 3 words, the ARM keeps none of them) |
  | `0x23` | `{parent, source member, routing member}` | bind an empty routing position (pre / upper / lower / post) to a block's fx harness object; the position then runs that object with its own buffers |
  | `0x27` | `{old key, offset, size, new key, offset, size}` | move a cache entry inside the cache (compaction) |
  | `0x28` | `{n}` + n x `{slot, param, value}` | batched parameter set |

- **Parameters.** [verified offline] The multi-set `0x1000dc08` takes a list of 12-byte `{slot, param, value}`
  items:
  - outside a batch (batch depth `0x28171f84` at 0) it corks both DSP ports, sends each item as its own `0x05` and
    uncorks (which flushes);
  - inside a batch (batch begin `0x1000cf24`, batch end `0x1000cf34`) it appends each item, under the DSP-manager
    mutex `0x28156d20`, to that DSP's batch (`0x2816ce78` + dsp x `0x2880`, count at `0x28171f78` + 4 x dsp), up to
    `0x360` per DSP; at `0x360` both batches go out at once, and batch end sends the rest, one `0x28` per DSP;
  - a blob value (tag 6) first flushes both batches and then goes out alone as `0x05` (`0x1000ce28`);
  - an item whose slot belongs to neither DSP is skipped.
  `0x08` (`0x1000defc`) is the only parameter read; the ARM's own read-back uses its cached records, not the DSP.
- **Slots and members.** [verified offline] The ARM keeps one 0x28-byte node per DSP slot (a pool of `0x200` per
  DSP; details in [dsp_flow.md](dsp_flow.md)). A slot's key in subscriptions and notifications is `id | gen << 16`,
  where gen counts loads. After a class load, `0x1000ca1c` / `0x10010430` send one `0x04` (w1 = -2) per member of
  the new composite, skipping members with a single "no asset" option; the member index is word 4 of the member's
  Entry 4 group record. The DSP creates nothing for `0x04`: it registers an already-built member object under the new
  slot id. `0x0F` is sent by `0x1000fcb8` before a reload and on meter teardown; removing a single subscription
  (`0x1000d788`) sends nothing.
- **Binding a position** (`0x23`). [verified offline] Sent by `0x1000d904` (wrapper `0x281167b4`); both slots must
  share a parent. On the DSP (`sw:00179dd8`) it takes effect only when the routing member is an empty placeholder
  with the same input and output counts as the source: the position's render entry is pointed at the source's
  object, and the position runs it with the position's own buffers ([dsp_core.md](dsp_core.md)). The source
  member's own render entry and its enable condition are left as they are. The ARM writes nothing for `fx.i` when it
  binds (only the position's `disable*.n`, [dsp_flow.md](dsp_flow.md)).
- **A bound block is rendered once.** [verified offline] In root `0x600000` the members `fx.0..fx.15` (166..181),
  the looper (182) and the two class-0 members around them (163, 183) all carry the one enable condition "root
  condition bit 38 clear"; the silence members 164 / 165 carry "bit 38 set". A root build sets all condition bits.
  The root class's parameter map drives only bits 0..37, its initial values set no root condition bit, and stock
  never sends type `0x06`, so bit 38 stays set: `fx.i`'s own entry is never in the root's render list, before or
  after `0x23`, and a block's object runs only through the position bound to it. (With bit 38 clear the 16 fx
  members and the looper would run in series on buffers 0 / 1, a chain stock never switches on.)
- **What `disable*.n` does on the DSP.** [verified offline] The root parameter goes through the root class's
  parameter map to a type-1 node, which sets (value 1) or clears (0) one root condition bit and rebuilds the render
  list ([dsp_core.md](dsp_core.md)). Position members are enabled while their bit is clear, so they start inactive
  and run after `disable*.n` = 0.
- **Replies.** [verified offline] The DSP answers every message with `{w1 of the message, status, data...}`; a
  negative status is an error (codes in [dsp_core.md](dsp_core.md)). On the ARM, each DSP has a receive thread
  (`0x1000cc74`); every frame starts with `{kind, n_words}`:
  - kind = a token: the reply to a sync request (`0x08`, `0x10`, `0x22`); `0x1001071c` wakes the waiter, copies the
    data and returns the status. Tokens come from `0x100106d0` and never take 0, -1 or -2. A `0x22` waiter
    (`0x1000e034`) has no buffer, so its reply data is dropped.
  - kind -2: the reply to a message sent with w1 = -2 (`0x03`, `0x04`, `0x11`, `0x12`, `0x13`, `0x18`, `0x23`,
    `0x27`); a negative status is logged.
  - kind -1: the reply to a message sent with w1 = -1 (`0x05`, `0x0E`, `0x0F`, `0x21`, `0x28`); dropped.
  - kind 0: a notification (meter or watched-output values), routed by the slot key to the subscriptions. The DSP
    always sends 0 in this word (`DM 0xC7EB2`).
  So nothing the ARM sends is unanswered, but only sync requests wait for their answer.
- **Reply listeners** (ctx+`0x24C`). [verified offline] The receive loop also hands token replies to listener nodes
  `{token, callback, argument, one-shot flag, next}` taken from the pool at ctx+`0x228`, and unlinks one-shot nodes.
  No code that adds one was found: the only writes to the list head found are the init (0) and that unlink. The list
  was empty when read on the unit.
- **The `0x22` reply.** [verified offline] Its first word is `DM 0xC7EA1`, the DSP's audio block counter. The ARM
  keeps nothing of the reply and sends `0x22` only at bring-up; inside the DSP the counter is used by the frame
  loop, the deferred-event queue and the event thread.
- **The send-port "cork" (hold).** [verified offline] `0x1001068c` corks or uncorks one DSP's send port: through
  the client's vtable (`0x1000e324`) and the callback `0x1000f238` it clears or sets the port's send-enable bit
  (`0x2810bca0`) and stores the state at ctx+`0xA4A0` (read by `0x100106b8`). While corked, messages wait in the ARM's
  send queue; uncorking flushes them. It holds the ARM's port, not the DSP. `0x100106c4` is a non-blocking flush,
  run after every un-batched send unless corked; a sync wait (`0x10010910`) uncorks and flushes first.
  `0x1000ceec` (veneer `0x28156c88`) corks both ports. Used around `0x03` and `0x11` blob uploads and around bulk
  preset updates (`0x28125fa4`).
- **Bring-up.** [verified offline] After the links are attached, `0x1000e298` (called at `0x28115890`) starts each
  DSP's receive thread and resets its resource cache; then each DSP gets the `0x22` handshake (`0x1000e034`), the
  `0x18` root graph (`0x1000e0c0`, Blob 0 with sel = DSP + 1) and its root class (`0x1000d9c8`, model 0 or 1). The
  cache preload sweep starts later, after the boot preset load (below).

## The resource cache

- **ARM side.** [verified offline] Each DSP context holds a cache record at ctx+`0x5484` (set up by `0x100112d8`):
  the context, capacity in words (+4), maximum entries (+8), 16-byte entries `{key, key, offset, size in words}` from
  +0xC, a sorted index (+0x400C), the count (+0x500C), a valid flag (+0x5010) and a mutex (+0x5014). The DSP holds only
  the memory; all bookkeeping is on the ARM.
- **Reset and size.** [verified offline] `0x1001130c` sends `0x12` for every entry, sets the count to 0 and asks
  `0x10`; the DSP replies `{-1, 0x400000}`, so the ARM caps the entries at `0x400` and the capacity at `0x400000`
  words. Run at bring-up from `0x1000e298`.
- **Keys.** [verified offline] The key is the model's Entry 5 blob index (model record word 13), which equals the
  model index for every model except 0..3 ([model_db.md](model_db.md)). Blob 0, the root graph, is sent with `0x18`
  and never cached.
- **Class load** (`0x1000caf8`). [verified offline] Lookup `0x10011428` (takes the cache mutex, binary search; 0
  invalid, 1 miss, 2 hit; unlock `0x100114d8`):
  - hit: `0x13` from `0x100103a4`;
  - miss with room: `0x100114e4` frees the old entry with the same key (`0x12`), compacts the entries after it with
    `0x27` moves, appends, sends `0x11` with the port corked, then `0x13`;
  - no room: `0x03` from `0x100102fc`, the blob sent in the message, the port corked around it.
  Then the slot's generation goes up and the members get their slots (`0x04`). Before a reload, `0x100102fc` and
  `0x100103a4` free the slot's child nodes and send `0x0F` for any that were subscribed.
- **Nothing is evicted.** [verified offline] An upload frees only an entry with its own key; it never removes other
  keys to make room. When the cache is full (entries or words), the class is not cached and the load sends `0x03`.
- **Preload sweep.** [verified offline; that it ran over nearly every model verified on a unit]
  - `app_init` (`0x280933bc` -> `0x28093f9c`) registers the UI tick listener `0x28093f08` (class 3, named
    "appBackgroundModelCache"; index `0x2818f858`, done byte `0x2818f838`, paused byte `0x2818f839`).
  - Every 5th tick (every 50 ms: the UI tick is 10 ms), once the app-started byte `0x28185321` is set (after the boot
    preset load) and the sweep is not paused, it calls `0x2813b398`, which takes `dsp_model_lock` and runs `0x281470a8(core, index)`: entry `index` of
    each of the three model tables (`0x28134dc8`, `0x28134ddc`, `0x28134d78`) is preloaded into every DSP through
    `0x281167a4` -> `0x1000d81c` (lookup, and on a miss an upload with `0x100114e4` (`0x11`), without loading a slot).
  - On any negative result (-0x29 once the index is past all three tables) it sets the done byte and removes itself:
    the sweep runs once per boot. `0x28093f70` returns the done byte.
  - The editor's Globals command `0x56` (`0x280f337c`) pauses the sweep (`0x28093fdc`) and is refused with -0x74
    until the sweep is done, so a Globals write right after boot fails ([editor_protocol.md](editor_protocol.md)).
- **The cache on a unit.** [verified on a unit] Capacity `0x400000` words, at most `0x400` entries, valid flag set,
  mutex free. DSP 0 held 849 entries and DSP 1 848, about 63% of the words; both key words of each entry are equal,
  the sorted index orders the entries by key, and the entries are packed back to back from offset 0 (each offset is the
  previous offset + size), as the compaction in `0x100114e4` implies. Entry 0 on each DSP is its root class (key 1 =
  `HD2_AppDSP0`'s blob, `0x5F56` words, on DSP 0; key 2 = `HD2_AppDSP1`'s, `0x71BE` words, on DSP 1: the sizes
  match the Entry 5 directory) [verified offline]. Next come the init harness and looper classes, then the boot
  preset's classes in path order, then the sweep: this is also the order the code runs them in [verified offline].
  Not cached: Blob 0, the other DSP's root class, the null models, a few modulator and sub-models and one harness (on
  DSP 1 also the dual cab / IR harness).
- **Hits.** [verified offline] Once the sweep has finished, every class of the three model tables is on both DSPs
  and a block load of one of them is a `0x13` hit. Before that, and for classes outside the tables (the null models
  and the others listed above), a load can miss.
- **DSP side.** [verified offline] `0x03` and `0x13` end in the same loader: the blob is staged at `DM 0xED9000`
  (at most `0xD4FB` words; `0x13` copies it there from the cache), applied to the slot's existing object, and the
  slot's ready flag is cleared during the load and set after. The cache memory is `DM 0xEE64FC`, `0x400000` words:
  `0x11` writes into it (its key is not used by the DSP), `0x27` moves a range inside it (overlap-safe), `0x12` is
  read and acknowledged with status 0.

## Type 0x21 sub-commands

- **Send API.** [verified offline] The call is `0x281567b0(dsp, sub, value*)`, a veneer to the kernel at
  `0x1000dfa0`; the app-level wrapper is `0x281167dc`. `dsp` is 0 or 1 (anything above 1 returns -4). `value` is a
  tagged value `{u8 tag, ...}`: tags 1 (bool), 2 (int), 3 (float), 5, 7, 8 and 9 are 4-byte scalars held inline; tag
  4 is a string (sent with its terminating zero) and tag 6 a blob, both by pointer: `{u8 6, ptr buf}`, where
  `buf[0]` is the payload length in words minus 1, and the kernel sends `(buf[0]+1)*4` bytes. On the wire:
  `{0x21000000 | len_words, 0xFFFFFFFF}`, one word `sub`, the payload. The kernel takes no lock, so callers must:
  the IR sender takes `0x2818f8b8`, then `0x2818f8b0`; the app-level senders below take the appDsp lock.
- **DSP dispatch.** [verified offline] The type `0x21` handler `sw:00178adb` sends `0xF0` and `0xF1` to their own
  branches, subs `0x0F..0x12` through a table at `DM 0xC7EEB` (index sub - `0x0F`) and `0x80..0x84` through
  `DM 0xC7EEF`; any other sub gets status -3. Stock code sends seven: `0x0F 0x10 0x11 0x12 0x84 0xF0 0xF1`.

  | Sub | ARM side | DSP side | Tag |
  |---|---|---|---|
  | `0x0F` | `0x28125be4`, refcounted per DSP (flow +`0x1687A`), set for the length of a bulk preset update `0x28125fa4` | `sw:00178e39`: under the API lock, `DM 0xC74A0` = the value as sent (not reduced to 0 / 1) | verified offline |
  | `0x10` | `0x28125af4` via `0x28148154`, both DSPs: 0 is always sent, 1 only when Tap Tempo Pitch is Transparent (setting `0x41` reads 1): the tempo-change bracket the repo's clk_stop fix uses | `sw:00178e56`: non-zero sets `DM 0xC74A1` at once, under the API lock (read by a ramp kernel); zero posts event {4,0,2}, which clears it later | verified offline |
  | `0x11` | `0x28125b88` via `0x281481d0`, value 0, both DSPs, on every tap (both branches of `0x280dd7c8`) | `sw:00178e85`: posts the tap event {4,0,4} | verified offline |
  | `0x12` | `0x28125ea8` via `0x2814a620`, value (argument == 0), both DSPs, from the preset rebuild pass `0x28106fe8`: 0 before, 1 after | `sw:00178e8f`: `DM 0xC74A2` = value, without a lock (boot value 1, set at `sw:0060b4b4`) | verified offline |
  | `0x80` | not sent | `sw:00609dfa`: S/PDIF transmitter on (sets bit 0 of IOP `0x24A0`) | verified offline |
  | `0x81` | not sent | `sw:00609dea`: S/PDIF transmitter off (clears bit 0) | verified offline |
  | `0x82` | not sent | transmitter on, then (only when `DM 0xC7360` is 1) a walking-one test pattern into `0x60` stereo pairs of the buffer at `*DM 0xC74DE` (`sw:0060b0aa`) | verified offline |
  | `0x83` | not sent | unsupported (-3) | verified offline |
  | `0x84` | `0x2813c5e0` (global DSP setting ids `0x0E..0x10`), both DSPs | `sw:00178e2e`: tempo / BPM to `DM 0xC7FFF`, posts the tempo event {4,0,1} | verified offline |
  | `0xF0` / `0xF1` | the IR store (below) | IR load / IR clear | verified offline |

- **S/PDIF transmitter.** [verified offline; the register name from the ADSP-2146x register map] IOP `0x24A0` is the
  S/PDIF transmitter's control register (DITCTL) and bit 0 is its enable, so subs `0x80..0x82` switch the digital
  output's transmitter. `DM 0xC7360` is set once at start from bit 13 of IOP `0x1C31` and tells the two DSPs apart;
  `0x82` only tests it. The details are in [dsp_core.md](dsp_core.md).
- **The flags.** `DM 0xC74A2` (sub `0x12`) [verified offline]: while it is 0 the audio frame loop `sw:00177d2d` runs
  its normal path but skips the call to the graph renderer (rendering also needs the root pointer `DM 0xC74C4` to be
  non-zero); buffer set-up, the output stage, the block count (`DM 0xC7EA1` / `0xC7EA2`) and the periodic semaphore
  post still happen. `DM 0xC74A0` (sub `0x0F`) [inferred for the effect]: several DSP kernels read it to cut
  smoothing or decay while it is set (smoothing ramps jump to their target, feedback / decay coefficients are zeroed);
  it does not mute the output. A boot-registered handler for event {4,0,3} (`sw:00177ced`) would also set it from the
  event's value, but no code posts {4,0,3} [verified offline: every caller of the queue's two push routines was
  read], so that handler never runs on stock. What either flag changes audibly is not verified.
- **`DM 0xC74A1`** (sub `0x10`) [verified offline for the part read]: the ramp kernel `sw:00127699` belongs to the
  process routines of primitives `0x2397` (`sw:0012764e`) and `0x23A8` (`sw:00127645`). Their PM[4] is a glide
  position from 0 to 1 and PM[5] its step; when the position falls to 0 or below, the kernel snaps to the target and,
  only while `DM 0xC74A1` is 0, makes the step positive again. The rest of the kernel is not decoded.

## Deferred events

[verified offline] Subs `0x10`, `0x11` and `0x84` don't act at once: they post an event `{class, id, sub, value}`
to the queue at `DM 0xE3CA4`. The DSP's event thread `sw:0017be25` runs the dispatcher `sw:0017719d` (listener list
`DM 0xC7354`), which hands each event to the listeners registered for that `{class, id, sub}` (registration
`sw:006097c5`; every call site was read). Parameter-map operations are the node types of a class's parameter map
([dsp_core.md](dsp_core.md)).

| Event | Posted by | Listeners |
|---|---|---|
| {4,0,1} tempo | sub `0x84` (`sw:0017b4f0`) | the bind code of parameter-map operations `0x54` (in 73 models, delays) and `0x55` (83 models, modulation) |
| {4,0,2} tempo bracket off | sub `0x10` with 0 (`sw:0017b537`) | `sw:00177ccd`, registered at boot: `DM 0xC74A1` = (value != 0) |
| {4,0,3} | nothing (never posted on stock) | `sw:00177ced`, registered at boot: `DM 0xC74A0` = (value != 0) |
| {4,0,4} tap | sub `0x11` (`sw:0017b57d`) | the bind code of parameter-map operations `0x16` (7 models: modulation sources, a delay, flangers) and `0x17` (127 models, choruses and others), `sw:0061af4c`, callback `sw:0061af33` |

- **Operations `0x16` / `0x17`** sweep a value: their state holds [0] the current value, [1] the low end, [2] the
  high end, [3] the step, a timer at +6 and the {4,0,4} listener at +`0x11`. Binding sets [0] to the middle and
  starts the timer; the timer routines (`sw:00183a01` / `sw:00183a3c`) sweep it. On a tap the callback `sw:0061af33`
  sets [0] to the low end and pushes it out of output 0 (`sw:0017a6bf`): every tap restarts the sweep from its low
  end.
- So a tap reaches the tempo-synced modulation operations, and a tempo change reaches the delay and modulation
  operations. A NAM model with tempo-synced parameters would get the same events by using these operations in its
  parameter map ([model_db.md](model_db.md)).

## The IR path

```mermaid
sequenceDiagram
    participant PC as HX Edit (PC)
    participant ARM as Main program (ARM)
    participant D0 as DSP 0
    participant D1 as DSP 1
    PC->>ARM: editor command 0x09, IR import (in pieces)
    ARM->>ARM: IR store write 0x2809bf18 (the slot's file on the eMMC)
    ARM->>ARM: send 0x2809be54(slot): a slot past 127 is refused (-46)
    ARM->>D0: type 0x21, sub 0xF0 {6, buffer 0x2819323c} via 0x281567b0
    ARM->>D1: the same message
    D0->>D0: type 0x21 handler, IR load sw:0017a459 (slot >= 128 refused)
    D1->>D1: the same
    Note over ARM,D1: at every boot the loop 0x2809c0d0 sends every used slot this way, and a delete sends 0xF1 {2, slot}
```

- **IR load (sub 0xF0).** The payload is a 4-word header `{n*ch+3, slot, n, ch}`, then the `n*ch` sample
  words. `slot` counts from 0 and `n` is the sample count per channel. The ARM stages this header and the
  samples in its global buffer `0x2819323c`. The sample count is `0x200`, `0x400` or `0x800`, picked by the
  length class (size table `0x2809c2c0`). [verified on a unit: found from a marker IR and SDRAM dumps taken
  before and after an import]
- **IR clear (sub 0xF1).** The payload is one int, the slot (counting from 0). One slot is cleared by
  `0x2809bb74`; all 128 slots on both DSPs by `0x2809b824`. [verified offline]
- **Both DSPs.** [verified on a unit] The IR sender `0x2809be54` sends the same message to DSP 0 and then
  to DSP 1 (DSP 1 is skipped when the send to DSP 0 fails [verified offline]). It's called by the IR import
  (`0x2809bf18`) and by the boot loop `0x2809c0d0`, which walks all 128 slots and sends every used one (an empty
  slot only has its RAM record cleared) [verified offline]. A small RAM-only stub sent a NAM capture through the same veneer to both DSPs under the
  same locks, and a NAM block played it. The ARM's IR store was untouched.
- **ARM slot bound.** [verified offline] `0x2809be54` refuses any slot above 127 and returns -46 without
  sending. The name -> slot lookup `0x2809baa0`, the delete `0x2809bb74`, the clear-all `0x2809b824` and the boot
  load `0x2809c0d0` use the same 128 limit.
- **DSP slot bound.** [verified on a unit] The DSP's IR load refuses a slot of 128 or more with -46. It
  also refuses `n > 0x800` [verified offline]. On the unit, a capture sent as slot 128 could not be played. A test
  played slot 1 after the send and it stayed silent, so slot 128 doesn't wrap round to slot 0.
- **DSP IR functions.** [verified offline] Load `sw:0017a459` (called as `0x17a457`), slot pointer `sw:0017a4a9`,
  clear `sw:0017a4d8`, init `sw:0017a517` (run from the reset code).
  - Slot `s` uses `0x800` words at `DM 0x2AFA02 + s*0x800`. The samples are stored from the top of the slot
    downwards, and the unused words are zeroed.
  - A per-slot flag word at `DM 0x2AF982 + s` is set on load and cleared on clear.
  - A read-back of slot index 127 (`DM 0x2EF202`, `0x800` words) after a load matched bit for bit. [verified
    on a unit]
  - The IR area ends at `DM 0x2EFA02`; what follows it is in [dsp_core.md](dsp_core.md).
- **Names on screen.** [verified offline; that no other UI code treats code `0xC` specially is inferred] No code
  was found that fills a `dynamicList` parameter's value list. `0x281228b8` maps the parameter display type `dynamicList` (symbol
  `0x2C0`) to the UI code `0xC`, and the value formatter `0x28122d38` prints an int parameter as its number (it uses
  value labels only for code 9). The IR name appears only as the edit inspector's title: for block category `0x0F`,
  `0x280abe2c` reads the block's `Index` parameter and shows `ir_slotName` (`0x2809b92c`; no other caller found), or an
  empty title when `ir_slotUsed` is 0. A NAM select that shows its own names needs its own title or a formatter
  hook.
- **What a NAM-load message would need.** [inferred]
  - ARM side: reuse the send API with a new sub-command (for example `0xF2`) and a tag-6 blob. Send it to
    both DSPs under the same locks as the IR sender. No kernel change is needed.
  - DSP side: a new branch in the `0x21` handler (the unknown subs get -3 today), plus a destination region outside
    the IR slots.
  - Size: the stock IR path already sends messages of up to `0x804` words. Anything bigger than the `0x1000`-word
    value buffer has to be chunked, for example `{id, offset, n, data}` per message.
  - Alternative: a tag-6 blob parameter (type `0x05`) on the NAM block, as the cab-IR path `0x2813eff0` does with a
    `0x400`-sample IR. That gives delivery per block, but it has to fit in one message.
  - Not the resource cache: the ARM manages that memory and compacts it with `0x27` moves, so a feature can't keep
    data there without going through the ARM's cache code.
  - Keep the 128-slot IR machinery as it is. The NAM block's current capture select is the IR `Index`
    parameter (1..128), so it shares the User IR slots.

## Open questions

1. The audible effect of subs `0x0F` and `0x12` (`DM 0xC74A0` / `0xC74A2`) during a preset change: a listening test
   with an audio capture across a preset change; not a memory read.
2. What `DM 0xC74A1` (sub `0x10`) does to the glide of primitives `0x2397` / `0x23A8` beyond keeping the step's sign:
   a decode of the rest of the ramp kernel around `sw:00127699` (only `sw:0012764e..sw:001276c0` is read), then a
   listening test of a tempo change with Tap Tempo Pitch set to Transparent and to its other value.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x1000ca1c` | dspSlot_createMembers | H | Walks the model's group records; skips a one-option group whose default model has flag m\[4\] != 0; collects (group index, member index, default model) and binds them 12 at a time (0x10010430, type 0x04) |
| `0x1000caf8` | dspSlot_instantiate | H | also ctx+0xA4A4 += 1 per class load (load counter; never read) |
| `0x1000cc74` | dspMgr_rxThread | H | token replies also go to listener nodes {token, cb, arg, oneShot, next} at ctx+0x24C (one-shot ones unlinked and freed to the pool ctx+0x228); stock code never adds one |
| `0x1000ce28` | dspMgr_setParamDirect | H | type 0x05 via slot client vtable +0x18 |
| `0x1000ceec` | dspMgr_setCork | H | dspCtx_setCork on both contexts (0x28156d28, 0x281611d0); veneer 28156c88; used by appDsp_bulkUpdate 28125fa4 |
| `0x1000cf24` | dspMgr_batchBegin | H | ++batch depth |
| `0x1000cf34` | dspMgr_batchEnd | H | depth-1; at 0 takes the DSP-manager mutex 0x28156D20 and sends the queued 0x28 batch per DSP (counts at 0x28171F78 DSP0 / 0x28171F7C DSP1), then flushes |
| `0x1000d788` | dspSlot_unsubscribeOne | H | tail-jump (b.w) to 1000fc7c: unlink one subscription node from its slot list under the ctx lock; sends NOTHING to the DSP |
| `0x1000d81c` | dspMgr_preloadClass | H | cache a model class on one DSP without a slot: lookup, on miss upload (0x100114e4); wrapper 0x281167a4 |
| `0x1000d904` | dspSlot_bindPosition | H | (dst position slot, src slot) must share a parent; sends 0x23 {parentId, src group w4, dst group w4} w1=-2; DSP binds the position member to the src object |
| `0x1000d9c8` | dspMgr_loadRootClass | H | Boot calls (0,0) and (1,1) (0x281158d8 / 0x281158e6): model 0 / 1 (HD2_AppDSP0 / 1) instantiated into the root slot |
| `0x1000dc08` | dspMgr_setParams | H | {slot, param, value} items: outside a batch corked direct 0x05 sends; in a batch appended per DSP (0x2816ce78) under 0x28156d20; tag-6 values sent alone |
| `0x1000defc` | dspMgr_getParamSync | H | token=allocToken; prepareWait(value*); client vt+0x20 = type 0x08 {slot,param} w1=token; tail-calls waitReply |
| `0x1000dfa0` | dspMgr_sendCmd | H | (dsp<=1 else -4, sub, tagged value): payload = value inline, or by pointer for tags 4/6; length 4 (tags 1,2,3,5,7,8,9), strlen+1 (4), (buf\[0\]+1)*4 (6), else 0; client vt+0x4C (type 0x21), then kick |
| `0x1000e034` | dspMgr_handshake | H | token, prepareWait(null), type 0x22 {0} w1=token, waitReply; DSP answers 3 words which the ARM discards |
| `0x1000e0c0` | dspMgr_loadRootGraph | H | also ctx+0xA4A4 += 1 |
| `0x1000e200` | dspMgr_init | H | dspRes_init (Entry 5), both contexts, rx tasks prio 0x41; veneer 28156a48 |
| `0x1000e298` | dspMgr_startRx | H | bring-up after link attach (0x28115890): task_start(rx task DSP0) + dspResCache_reset(DSP0 cache), same for DSP1; task handles at 0x1000e31c\[2\] (init -1) |
| `0x1000e324` | dspCtl_setCork | H | client vt+0x54: if client+8 callback set, tail-call it (cb 1000f238 -> port tx enable = !arg) |
| `0x1000f1c8` | dspCtl_vtable | H | data: 28-entry vtable |
| `0x1000f238` | dspCtl_corkCallback | H | r1=(arg==0); MsgStreamPort_2810bca0(client+0xc, r1) |
| `0x1000fcb8` | dspSlot_clearSubscriptions | H | if slot+0x18 list non-empty send 0x0F {slotId}; list=0 |
| `0x100102fc` | dspSlot_loadBlob | H | free all child nodes (0x0F for subscribed ones), 0x0F on the slot if subscribed, cork, type 0x03 {slot}+blob (w1=-2), uncork |
| `0x100103a4` | dspSlot_loadFromCache | H | same child teardown, then type 0x13 {slot,key,offset,size} w1=-2 |
| `0x10010430` | dspSlot_createChildren | H | per member: take a node from the 0x200 pool, node{ctx,id,parent,group,model,...}; type 0x04 {parentId, memberIdx(group w4), newId} w1=-2 |
| `0x100105a4` | dspCtx_init | H | sets node ids 0..0x1ff, free list at ctx+0x5480, cork 0, cache init at ctx+0x5484 |
| `0x1001068c` | dspCtx_setCork | H | Port cork: client vt+0x54(on) -> callback 0x1000f238 -> 0x2810bca0 clears / sets the send-enable bit; state stored at ctx+0xA4A0 |
| `0x100106b8` | dspCtx_isCorked | H | returns u8 ctx+0xa4a0 |
| `0x100106c4` | dspCtx_flush | H | port(ctx+0x1c) vt\[3\](port,0) = non-blocking flush (schedules tx task if data queued); called after every un-batched send unless corked |
| `0x100106d0` | dspCtx_allocToken | H | ctx+0x47c counter; skips 0,-1,-2 and tokens in use (listeners ctx+0x24c, waiters ctx+0x478) |
| `0x1001071c` | dspCtx_deliverReply | H | finds waiter by token; negative status logged; copies data by tag or into buffer; signals sem |
| `0x10010910` | dspCtx_waitReply | H | uncorks+flushes the port, waits on the waiter sem, unlinks, returns status |
| `0x10010da8` | dspMeta_getParamRecord | H | Parameter record m\[11\] + i*32, i < m\[7\] |
| `0x100112d8` | dspResCache_init | H | cache{+0 ctx, +4 capacity words, +8 max entries, +0xc.. 16-B entries {key,key,offset,sizeWords}, +0x400c sorted index, +0x500c count, +0x5010 valid, +0x5014 mutex} |
| `0x1001130c` | dspResCache_reset | H | under cache lock: if valid, type 0x12 for every entry; count=0; sync type 0x10 (token) -> reply {maxEntries, capacityWords}; cache+8=min(maxEntries,0x400), cache+4=capacity; valid=1 |
| `0x10011428` | dspResCache_lookupLocked | H | takes the cache mutex (left held) and bsearches key; status 0 invalid, 1 miss, 2 hit {key,offset,size} |
| `0x100114d8` | dspResCache_unlock | H | unlocks cache mutex (pairs with 10011428) |
| `0x100114e4` | dspResCache_upload | H | only an entry with the same key is freed (then later entries compacted with 0x27); never evicts other keys; full (count or words) -> not cached (caller sends 0x03) |
| `0x280933bc` | app_init | H | app init: registers the 8 views, 12 layers and 3 overlays and their listeners; calls presetMgmt_init through 0x28104274 at 0x280934cc |
| `0x28093f08` | appBgModelCache_tick | H | Class-3 tick listener: every 5th tick, when 0x28185321 is set and the sweep is not paused, preloads entry 0x2818f858++ (0x2813b398); a negative result ends the sweep |
| `0x28093f70` | appBgModelCache_isDone | H | returns done byte 0x2818f838 |
| `0x28093f9c` | appBgModelCache_start | H | from app_init: registers 0x28093f08 as a class-3 tick listener (object 0x2818f83c), index 0, done 0 |
| `0x28093fdc` | appBgModelCache_setPaused | H | byte 0x2818f839; set / cleared by editor 0x56 |
| `0x2809b824` | ir_clearAll | H | DSP msg 0xf1 per slot, reformat store |
| `0x2809b92c` | ir_slotName | H | (slot0, &ptr) -> 0x2818f8c8 + slot0*0x70 |
| `0x2809baa0` | ir_findSlotById | H | (idString) -> slot1 or -1 |
| `0x2809bb74` | ir_deleteSlot | H | (slot0) |
| `0x2809be54` | ir_sendSlotToDsps | H | DSP msg 0xf0 to both DSPs |
| `0x2809bf18` | irStore_write | H | emulated import: copy 1 first (seq 1), MD5 correct; wrong checksum -> raise -3, nothing written, returns 0 |
| `0x2809c0d0` | ir_loadAll | H | boot: fills RAM table 0x2818f8c0 (128 x 0x70) |
| `0x280abe2c` | editInsp_buildTitle | H | for block category 0x0F reads the Index parameter and shows ir_slotName (0x2809b92c, its only caller) as the title, or the empty text if ir_slotUsed is 0 |
| `0x280dd7c8` | tapTempo_onTap | H | tap: with external MIDI clock (0x2818a32c) only sends sub 0x11 (0x281481d0); else BPM from the average of up to the last 8 intervals, clamped 40..240, written to setting 16 (Tempo Select < 2) or 15 inside the tempo bracket |
| `0x280f337c` | edcmd56_setGlobals | H | pauses the sweep for the Globals write and returns -0x74 while the sweep is not done |
| `0x28106fe8` | rawPresets_rebuildMissing | H | boot: for all 8 x 128 slots with a preset but no raw file, load it (0x28106e50) to build the raw file; roots muted, helixCoreExt_setSub12(1) |
| `0x2810bca0` | msgStreamPort_setSendEnable | H | (port, on): on=0 clears +0x1C6 bit 1 (cork); on=1 sets it and schedules the tx job if data is queued |
| `0x2810bf34` | dsp_msg_channels_init | H | (dsp, router, addr, mask) creates DSP dsp's link port and adds route {addr, mask}; boot 0x281157e6/0x281157f4: {0x100,0xff} -> DSP 0, {0x200,0xff} -> DSP 1 |
| `0x28116710` | appDspIf_getRootSlot | H | -> 1000e1ac |
| `0x281167a4` | appDspIf_preloadClass | H | veneer 0x28156708 -> 0x1000d81c (drops the first argument) |
| `0x281167b4` | appDspIf_bindPosition | H | veneer -> 1000d904 |
| `0x281167dc` | appDspIf_sendCommand | H | -> 1000dfa0 (type 0x21) |
| `0x2811684c` | appDspIf_getParamRecord | H | veneer 0x28156740 -> 0x10010da8 (drops the first argument) |
| `0x281228b8` | param_displayTypeCode | H | parameter displayType symbol -> UI code (e.g. dynamicList 0x2C0 -> 0xC, 0x28 -> 1, 0x1F -> 2, 0xE3 -> 3) |
| `0x28122d38` | param_valueToString | M | int parameters: code 9 uses per-value labels, every other code prints the number (dynamicList included) |
| `0x28125af4` | appDsp_sendTempoBracket | H | (appDsp, dsp, on): sub 0x10 {int on}; on = 1 is sent only when setting 0x41 reads 1; on = 0 always; under the appDsp lock |
| `0x28125b88` | appDsp_sendSub11 | H | sub 0x11 {int 0} under the appDsp lock |
| `0x28125be4` | appDsp_sendKillTails | H | Sub 0x0F per DSP, refcounted (flow+0x1687A), sent under the appDsp lock; always returns 0 |
| `0x28125ea8` | appDsp_sendSub12 | H | sub 0x12 {int (arg == 0)} under the appDsp lock |
| `0x28125fa4` | appDsp_bulkUpdate | H | begin's early returns after setHold(1) leave both ports corked, roots muted and sub 0x0F raised; the caller 280fdeb4 ignores begin's result and always runs end, which uncorks |
| `0x2813b398` | helixCore_preloadSweepLocked | H | (h, arg): dsp_model_lock around helixCoreExt_preloadSweep 0x281470a8; caller the class-3 tick listener 0x28093f08 (task 6) |
| `0x2813c5e0` | coreInt_setGlobalSetting | H | (core, settingId, value5): id 14 Tempo Select -> +0x1268 (u8); 15 Global BPM -> +0x1269; 16 Preset BPM -> +0x126e; after any of the three sends DSP sub 0x84 with the selected BPM (+0x1269 when +0x1268!=0 else +0x126e) to DSP 0 and DSP 1; ... |
| `0x2813eff0` | coreInt_buildCabIr | H | (core, desc, modelSel, addr, muteRoots): reads the 4 cab params, synthesizes a 0x400-sample IR (0x281552dc) into core+0x3298 {n=0x400, samples}, sends it as a tag-6 (blob) value of the 5th param via appDsp_setParamLocked; ... |
| `0x281470a8` | helixCoreExt_preloadSweep | H | (core, index): preloads entry `index` of each of the three model tables (0x28134dc8 / 0x28134ddc / 0x28134d78) into every DSP; -0x29 once the index is past all three |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, sub 0x10 to DSP 0 then DSP 1 via appDsp_sendTempoBracket |
| `0x281481d0` | core_sendTapEvent | H | (handle): ready check, core lock, sub 0x11 to DSP 0 then DSP 1; caller tapTempo_onTap 0x280dd7c8 |
| `0x2814a620` | core_sendSub12BothDsps | H | (handle, v): sub 0x12 to DSP 0 then DSP 1, with no ready check and no core lock; caller the preset rebuild 0x28106fe8 (0 before, 1 after) |
| `0x281566e0` | veneer_block | H | 0x281566e0..0x28156d1c: 174 four-byte veneers (ldr pc) from the app segment into seg0 drivers and the seg1 RTOS; ignore when reading call graphs |
| `0x281567b0` | veneer_dspMgr_sendCmd | H |  |
| `0x28171f84` | dspMgr_batchDepth | H | dspMgr batch nesting (0 idle); stays 1 after a missed bulk end |
| `0x28185321` | g_appStarted | H | Byte: 1 once the app has started (after the boot preset load); getter 0x2809300c; gates the preload sweep |
| `0x2818f838` | appBgModelCache_done | H | 1 once the preload sweep has finished; gates editor 0x56 |
| `0x2818f8b8` | g_irMutex | H | IR table mutex |
| `sw:0017719d` | defq_dispatch | H | Drains the deferred queue (9-word records) under the queue mutex and listener mutex DM 0xC7356; calls the record callback and every listener on {e0,e1,e2}. |
| `sw:00177ccd` | dsp_evt_tempoBracket | H | listener for {4,0,2}: DM 0xC74A1 = (value != 0) |
| `sw:00177ced` | dsp_evt_killFlag | H | Listener for {4,0,3}: DM 0xC74A0 = (value != 0); nothing posts {4,0,3} on stock |
| `sw:00177d2d` | audio_frame_loop | H | Pend DM 0xC74D4, lock DM 0x9DA73; variant by DM 0xC7360; graph_render only when DM 0xC74C4 and DM 0xC74A2 are non-zero; counts blocks in DM 0xC7EA1/2 |
| `sw:00178adb` | msg21_subcmd | H | {sub} + value (0xF0 uses a 0x1000-word buffer): subs 0x0F..0x12 via DM 0xC7EEB (index sub-0x0F), 0x80..0x84 via DM 0xC7EEF, 0xF0 IR load, 0xF1 IR clear, others -3 |
| `sw:00178e2e` | sub84_set_tempo | H | DM 0xC7FFF = value; posts deferred event {4,0,1} on the queue at 0xE3CA4 |
| `sw:00178e39` | sub0f_set_kill_flag | H | Changed M -> H: API lock, DM 0xC74A0 = value as sent, unlock |
| `sw:00178e56` | sub10_tempo_bracket | H | Non-zero: DM 0xC74A1 = 1 under the API lock (read by the ramp kernel sw:127699); zero: posts deferred event {4,0,2} |
| `sw:00178e85` | sub11_post_tap | H | Posts deferred event {4,0,4} (tap) |
| `sw:00178e8f` | sub12_graph_run_enable | H | DM 0xC74A2 = value, no lock; while 0 the frame loop skips graph_render and everything else still runs; boot value 1 (sw:60B4B4) |
| `sw:00179dd8` | obj_route_member | H | with a's n_in/n_out, b's entry gets zero_outputs, then b's entry object = a's object and its entries are refreshed: position b runs a's object with b's buffers |
| `sw:0017a6bf` | opnode_emit | H | (node, output, value): calls set-input (node +3) of every {node, input} linked to that output |
| `sw:0017b4f0` | dsp_postTempo | H | Sub 0x84: posts deferred event {4,0,1} |
| `sw:0017b537` | dsp_postTempoBracketOff | H | sub 0x10 with 0: posts deferred event {4, 0, 2, value} to the queue DM 0xE3CA4 under the API lock |
| `sw:0017b57d` | dsp_postTap | H | sub 0x11: posts {4, 0, 4, 0} |
| `sw:0017be25` | event_thread | H | Thread prio 8 (created in dsp_app_init 60B892): pend sem DM 0xE3CBF, lock API lock DM 0xE3C9E, defq_dispatch(0xE3CA4), a second queue DM 0xE3CB2 (17753A), unlock, repeat. |
| `sw:00609dea` | dit_disable | H | Clears bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter off (sub 0x81) |
| `sw:00609dfa` | dit_enable | H | Sets bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter on (subs 0x80, 0x82) |
| `sw:0060b0aa` | sub82_test_pattern | H | If DM 0xC7360 == 1: writes a walking-one pattern (bit 31 down to bit 8, repeating) to both channels of 0x60 stereo pairs at *DM 0xC74DE. Does not write DM 0xC7360 |
| `sw:0061af33` | pmapOp16_17_onTap | H | Changed: current value = low end, pushed on output 0 (sweep restart) |
| `sw:0061af4c` | pmapOp16_17_bind | H | bind code of parameter-map ops 0x16 / 0x17 (registry fields 0x61b0ba / 0x61b0d0): registers callback sw:0061af33 for event {4,0,4} (tap) |
