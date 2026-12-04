# Peripherals: L6 Link, Variax, Global EQ, digital audio I/O, favorites, tempo

- **Covers:** L6 Link (Powercab, DT, product 0x18), the Variax, Global EQ, digital audio I/O, favorites, the tempo
  inspector.
- **Read when:** controlling linked amps and cabs or a Variax, or touching Global EQ, the digital output or favorites.
- **Related:** [global_settings.md](global_settings.md), [dsp_core.md](dsp_core.md), [midi.md](midi.md),
  [helixcore.md](helixcore.md).

How firmware 3.80.0 drives the devices and side features around the signal chain: Line 6 amps and speakers on the
L6 Link jack, a Variax guitar on the VDI jack, the Global EQ, the S/PDIF and AES/EBU output, the favorites store and
the tempo inspector. All of it comes from offline static reads and emulation of Entry 0 (the ARM main program) and
Entry 2 (the DSP program), names from Entry 4 (the model database) and parameter names from Line 6's PC editors;
nothing here has been tried on a unit yet. Settings IDs, the setter `0x2814f448` and the write call `0x28150914` are
described in [global_settings.md](global_settings.md); the screens and layers in [ui.md](ui.md); the MIDI ports and
channel objects in [midi.md](midi.md). DSP-side addresses are written `sw:` (code) and `DM` (data), as in
[dsp_core.md](dsp_core.md).

Terms used throughout:
- **Source**: every setting write carries a source number; several features decide what to do from it, so this
  note names the ones each feature uses.
- **Message port**: a numbered stream between the ARM and a DSP over the kernel's DSP link
  ([dsp_messages.md](dsp_messages.md)). Boot routing sends ports `0x1xx` to DSP 0 and `0x2xx` to DSP 1; on the DSP
  the port number is seen without that prefix (`0x113` arrives as port `0x13`).
- **digitalAudioIo**: our name for the ARM driver of the digital output and its port `0x212`.
- **Role**: the per-unit value the Floor sends to each linked amp or cab when the link comes up (L6 Link below).

## At a glance

A knob turned on a Powercab, and a Powercab setting changed on the Floor:

```mermaid
flowchart TD
    unit["Powercab or DT unit"] -->|"UART 3, 230400 baud"| rx["l6LinkBC rx 0x10006b44<br/>MIDI byte parser, 4-slot ring"]
    rx --> task["l6Link task 0x100073a4"]
    task -->|"unit SysEx or CC handler, then event 1"| app["app handler 0x280c59a0"]
    app -->|"write with source 0x10"| set["setter 0x2814f448"]
    app -->|"forward to the other linked units"| push
    ui["Floor UI or editor"] -->|"other sources"| set
    set -->|"source 0x10, not Powercab Mode"| stop["no echo to the sender"]
    set -->|"other sources, or Powercab Mode"| push["push 0x280c44fc Powercab<br/>or 0x280c5480 DT"]
    push --> sx["each parameter's send function<br/>Line 6 SysEx, packer 0x1000777c"]
    sx --> port["digitalAudioIo 0x1000967c<br/>command 5 on port 0x212, DSP 1 link"]
    port --> dsp["DSP 1: AES3 user bits of the digital output"]
    dsp --> unit
```

What happens when a Powercab is plugged in (order as the handlers run it):

```mermaid
sequenceDiagram
    participant Cab as Powercab Plus
    participant Drv as L6 Link driver
    participant App as appL6Link
    Cab->>Drv: any bytes (link alive)
    Drv->>Drv: watchdog cb 1, count 0, 96 kHz override on
    Cab->>Drv: discovery sub 1 or 2
    Drv->>Cab: discovery reply (sub 2, own position)
    Cab->>Drv: discovery sub 3 (position, product 0x23, subtype)
    Note over Drv: each discovery message restarts the 2 s timer
    Drv->>App: event 0 (topology), 2 s after the last discovery message
    App->>Cab: identity request
    App->>Cab: role (class 00 idx 00)
    App->>Cab: full push from Mode (unless Remote is Off)
    Cab->>Drv: identity reply, version kept in the device record
```

## Key facts

### L6 Link

- **What it does.** [verified offline] Remote control of Powercab Plus (product byte `0x23`) and DT25 / DT50
  (`0x15`) units on the L6 Link jack: the Floor holds their settings, pushes them out, and takes in changes made on
  the units. A third product, `0x18`, is enumerated and handled (below), but no setting drives it and the firmware
  never names it.
- **The three settings per family.** [verified offline] All in the store `0x284e6bf8` (IDs `0xfa..0x17d`, labels
  `0x28096080 + (id - 0xfa) * 27`):
  - **Remote**: `0xfa` Powercab Remote and `0x144` DT Remote, each Off / Per Preset / Global.
  - **Select** (which unit a change goes to: unit 1, unit 2 or both linked): Powercab `0xfb` (Global) / `0x17c`
    (Per Preset); DT `0x145` / `0x17d`.
  - **Parameters**, in 3 groups (unit 1, unit 2, 1+2 linked): Powercab 12 per group, per preset `0xfc..0x11f`,
    global `0x120..0x143` (per preset + `0x24`); DT 9 per group, per preset `0x146..0x160`, global `0x161..0x17b`
    (+ `0x1b`). The per-group lists are in the Powercab and DT sections below.
  - `0x280c4490` returns the Powercab Mode of the active set (`0xfc` for Per Preset, `0x120` for Global), 0 when
    Remote is Off. The per-preset IDs are saved in the preset: the preset-scope list `0x280fef58`, read by the preset
    serializer, holds them (and the Variax per-preset IDs).
- **Receive path.** [verified offline]
  - `0x10006ca4` opens UART 3 at 230,400 baud (same config layout as the MIDI DIN port's 31,250), with a `0x200`-byte
    rx buffer at `0x285a3550`. The rx task `0x10006b44` stamps the time of every byte into the u64 `0x10084340` and
    passes the bytes through the shared MIDI byte parser `0x10006f28` into a 4-slot ring `0x285a3410` (read with
    `0x10006c04`).
  - Parser slot (emulated): `+0` kind (3 CC, 5 Program Change, 7 SysEx), `+8` channel (0-based) or SysEx length,
    `+9` / `+0xa` data bytes, `+0x10` the SysEx bytes from `F0` to `F7`; running status is kept, and it returns 1
    when a message is complete.
  - The link task `0x100073a4` reads the current message into `0x28082604` (header, `+0` kind, `+8` channel) and
    `0x280825c4` (SysEx payload, 64 bytes). Channel messages go to the unit whose address equals the channel and
    to its channel-message handler; Line 6 SysEx goes to the unit matched by address, product and subtype and to its
    SysEx handler; either way the app then gets event 1. It also handles the identity reply and discovery (below).
  - Each ring slot is `0x50` bytes: a 16-byte header (`+0` kind, `+8` u16 length) and 64 bytes of message. The task
    copies only `length` bytes into `0x280825c4`, and neither buffer is cleared, so the bytes past the current
    message are the tail of an older, longer one [verified on a unit]. Reads of the receive buffer must use the
    length.
- **Liveness and the 96 kHz override.** [verified offline] The watchdog `0x10006ac0` runs every 100 ms and compares
  now with `0x10084340`. Flag `0x10084348` (0 at boot, 1 = silent): when 0 and more than 650 ms have passed it sets
  1 and calls `0x10007378` with 0; when 1 and bytes have come within 650 ms it sets 0 and calls it with 1.
  `0x10007378(1)` sets the unit count to 0 and turns the digital I/O override `0x10009850` on; `(0)` cuts the unit
  list to the count in byte `0x28082550` (`0x100072e8`, which also restarts the 2 s topology timer `0x28082654`) and
  turns the override off. So the override is on exactly while link bytes keep arriving within 650 ms; any byte
  counts, so a linked unit must send something at least that often. Linked Powercabs do [verified on a unit: the
  override byte `0x28082a7c` read 0 with no cab and 1 with two 112 Plus linked; `0x28082684` kept the Sample Rate
  setting code in both].
- **Discovery and identity.** [verified offline] Discovery messages are Line 6 SysEx of the form
  `F0 00 01 0C 7F 7F 20 <sub> ...`, handled in `0x100073a4`: sub 1 and sub 2 are answered with
  `F0 00 01 0C 7F 7F 20 02 01 <n> F7` (template `0x100890f0`; n = own position for sub 1, echoed for sub 2); sub 3
  is unit n announcing its product and subtype (fills record n-1 and restarts the 2 s timer); sub 4 cuts the list to
  n. Other subs are ignored. A linked Powercab sends sub 5 (`F0 00 01 0C 7F 7F 20 05 01 23 01 00 F7`) all the time
  [verified on a unit: every ring slot held it at idle; the Floor does nothing with it]. When the timer `0x28082654` fires (`0x100072bc`) the app gets event 0. Each unit record built then sends a
  Universal Identity Request (`0x10007800`: `F0 7E <addr> 06 01 F7`); the reply (`F0 7E <addr> 06 02 00 01 0C
  <product> 00 <subtype> 00` plus four version bytes) is stored as a big-endian u32 at device record `+0xc`.
- **Send path.** [verified offline] Line 6 SysEx (`F0 00 01 0C ...`) is packed into big-endian words at
  `0x28082614` by `0x1000777c` and written by digitalAudioIo `0x1000967c` as a command-5 data block on message
  port `0x212`. Boot routing sends that port to DSP 1's link (routes `{0x100, mask 0xff}` to DSP 0 and
  `{0x200, mask 0xff}` to DSP 1, set at `0x281157e6` / `0x281157f4` through `0x2810bf34`). DSP 1 sends the words in
  the user bits of its AES3 output (next bullet). Senders: Powercab and product `0x18` use one 16-byte format
  (`0x10008c38` for `0x18`), DT a 14-byte one (`0x10007a30`).
- **On the cable: AES3 user bits.** [verified offline in Entry 2; the register names are inferred from the
  ADSP-2146x register map] The Floor's L6 Link sends travel inside DSP 1's AES3 output stream (that this stream
  leaves on the L6 Link XLR is [inferred]: the jack is board wiring); what the units send back arrives on the ARM's
  UART 3:
  - DSP 1's digital-I/O command thread `sw:001755b4` (port `0x212`) copies each command-5 block into a ring of
    `0x100` words (ring object `DM 0xC7381`, filled by `sw:0017763d`, which waits while the ring is full).
  - Once per transmitter block (192 frames) the DAI interrupt (`sw:00125fc8` -> `sw:0012608e`) copies 6 ring words
    into the channel-A user-bit registers of the S/PDIF / AES transmitter (IOP `0x24E0..0x24E5`), 6 words from a
    second buffer into channel B's (`0x24E8..0x24ED`), and then sets the update register `0x24EF`. Empty ring words
    go out as 0. Channel B carries a fixed pattern that start-up writes into that buffer [inferred: no other writer
    of it was traced].
  - Data go out only while the user-data feed is on (`DM 0xC736C` = 1), which only output path 1 (the ARM's L6 Link
    override, Digital audio I/O below) turns on; otherwise the user bits are zeros.
  - So the link carries 24 bytes per block: at 96 kHz, 500 blocks a second, about 12,000 bytes a second.
  - Rule for a sender: keep each command-5 block within `0x100` words (the ring's size).
- **Driver table.** [verified offline] `0x1000792c(app callback)` brings up digitalAudioIo and the receiver and
  starts the task. State `0x28082540`: 4 unit records of `0x18` bytes from `+0x18` (`+0` the unit's SysEx handler,
  `+4` its channel-message handler, `+8` app record, `+0xc` unit firmware version, `+0x10` address = chain
  position 1..4 from discovery, `+0x11` product, `+0x12` subtype, `+0x14` present), count at `+0x78`, app callback
  at `+0x140` (`0x28082680`). Handlers: Powercab `0x100080bc` / none; DT `0x100079d8` (accepts nothing) /
  `0x10007ad4`; product `0x18` `0x10008e34` / none. Getters: count `0x10007858`, by index `0x100078a4`, by address
  `0x100078c8`. [verified on a unit: two 112 Plus gave count 2 and records {`0x100080bd`, 0, app record, version,
  address 1 / 2, `0x23`, subtype 1, present 1}; the second cab's version word still read 0. With no cab the records
  and the Powercab app records are all zero: they are filled when a cab attaches.]
- **App object.** [verified offline] `0x280836dc` (`0x1630` bytes, getter `0x280c44f4`): DT records 4 x `0x1bc` at
  `+0`, product-`0x18` records 4 x `0x88` at `+0x6f0`, Powercab records 4 x `0x348` at `+0x910`. Each record starts
  with the driver unit pointer, then `0x2c`-byte parameter objects from `+4` in the order of the tables below
  `{+0 type, +4 value, +0xc min, +0x14 max, +0x20 send, +0x24 set, +0x28 wire code}`. Init `0x280c61d8`, called
  from the boot sequence at `0x28115a42`.
  - The event handler `0x280c59a0`: event 0 builds a record per unit, sends each its **role** (object 0) from the
    role table `0x280836cc` (u8[4][4], row by the number of units of that family: `{3}`, `{1,2}`, `{1,3,2}`,
    `{1,1,2,2}`) and pushes every DT and Powercab setting; event 1 (a report from a unit) writes the matching setting
    with `0x28150914`, source `0x10`.
  - The setter sends changes of `0xfa..0x143` through `0x280c44fc` and of `0x144..0x17d` through `0x280c5480`; both
    read the value from the store, pick the units (Select, unit subtype) and call each parameter's send function.
- **The source-0x10 rule.** [verified offline] Source `0x10` marks a change that came from a unit; the setter does
  not send it back to the link, with one exception: a Powercab Mode write (`0xfc` or `0x120`) goes to the Powercab
  push `0x280c44fc` whatever its source (the branch in the setter around `0x2814f928`). The DT push is skipped for
  every source-`0x10` write. What `0x280c44fc` itself does with the source was not read. A feature that writes an L6
  setting must use another source, or the units never see the change.

### Powercab Plus over L6 Link

- **Message.** [verified offline, emulated] Every parameter write is 16 bytes: `F0 00 01 0C 23 <subtype> 73 <addr>
  <class> <idx> v0 v1 v2 v3 v4 F7`. Subtype 1 = Powercab 112 Plus, 2 = 212 Plus (Powercab Edit's own presets carry
  device ids `0x230001` / `0x230002` [inferred: from Powercab Edit's preset files]); addr = chain position (1 for a
  single cab). Integers: v0 = value, v1..v4 = 0. Floats: the IEEE-754 single's 32 bits, most significant first, split
  4 + 7 + 7 + 7 + 7 over v0..v4. Example, Level -10 dB to a 112 at address 1: `F0 00 01 0C 23 01 73 01 02 0E 0C 09 00
  00 00 F7`. [verified on a unit: Level -42.5 to address 2 went out as `F0 00 01 0C 23 01 73 02 02 0E 0C 11 28 00 00
  F7`, and both app records' Level objects held -42.5.]
- **Parameters.** [verified offline, emulated] Setting IDs are group 1 per preset; group 2 is + `0xc`, 1+2 linked
  + `0x18`, Global + `0x24`. A/B = even / odd idx: the odd (channel B) index carries group 2 to a 212's second
  speaker, and to a second 112 when it sits at an odd unit record.

| class / idx | Parameter | Range, wire coding | Floor setting, when it is sent |
|---|---|---|---|
| `00 / 00` | Role | 0..3, two bytes v0 v1 | Topology event only. 112: 0 = `00 00`, 1 = `03 00`, 2 = `00 03`, 3 = `03 03`. 212: 1 = `03 00`, 2 = `00 03`, 3 = `01 02`. A single cab gets 3 |
| `02 / 00` | Mode | int: 0 Flat, 1 Speaker, 2 User IR (a 212 gets 3 / 4 for Speaker / IR) | `0xfc`; a Mode change re-pushes the whole set for that mode |
| `02 / 01` | Flat Voicing | int 0..2 (FRFR, LF Flat, LF Raw) | `0xfd`, Flat mode only. A Mode push also writes idx 01: 1 in Speaker mode, 0 in IR mode, and in Flat mode the voicing followed by 0 |
| `02 / 02`, `03` | Speaker Type A / B | int 0..12 | `0xfe`, Speaker mode only |
| `02 / 04`, `05` | Mic A / B | int 0..15 | `0xff`, Speaker mode only, followed by a resend of Mic Dist from its cached object value |
| `02 / 06`, `07` | Mic Dist A / B | float 1..12 (inches) | `0x100`, Speaker mode only |
| `02 / 08`, `09` | User IR A / B | int 0..127 | `0x101`, IR mode only |
| `02 / 0a`, `0b` | Low Cut A / B | float 19.9..500 Hz (below 20 = Off) | `0x102`, any mode |
| `02 / 0c`, `0d` | Hi Cut A / B | float 500..20100 Hz (above 20000 = Off) | `0x103`, any mode |
| `02 / 0e`, `0f` | Level A / B | float -60..+6 dB | `0x104` Flat Level while the unit's cached wire Mode is 0, `0x105` Level while the Mode setting is Speaker, `0x106` IR Level while it is IR |
| `02 / 10`, `11` | Color A / B | setting 0..8 remapped to `7F 01 13 25 37 49 5B 6D 00` (Auto, seven colours, Off) | `0x107`, any mode |

- **Role.** [verified offline] `0x10008304` sends the two role bytes from the tables `0x1000c3cc` / `0x1000c3d0`
  (112) and `0x1000c3d4` / `0x1000c3d8` (212): the values in the table above. [inferred: from the byte tables and
  the speaker paths in Powercab Edit's files, where the 212 has two and the 112 one] v0 belongs to the link's left
  channel and v1 to its right, each byte a mask of the cab's speaker paths (bit 0 speaker 1, bit 1 speaker 2). So
  the role says which link channel the cab plays: 1 the left, 2 the right, 3 both (a 112 sums them; a 212 plays
  left on speaker 1 and right on speaker 2). With the role table, two cabs of a family get left and right, three
  get left, both and right, four left, left, right, right [verified on a unit: with two 112 Plus the last message
  after hot-plug was role 2, `00 03`, to address 2]. How the cab treats the role is not in the Floor's
  firmware (open question).
- **Master volume (the cab's Volume knob).** [verified on a unit, two 112 Plus] A Powercab parameter the Floor
  firmware never uses: **class `01`, idx `09`**, a float from 0.0 to 1.0 in the same 4 + 7 + 7 + 7 + 7 coding as
  Level.
  - The cab reports its knob with command `0x72` on every knob move: `F0 00 01 0C 23 01 72 <addr> 01 09 v0..v4 F7`,
    value = knob position / 255 (0.0 fully down, 254/255 fully up). Example: about a third = 88/255 =
    `03 75 42 61 31`. The Floor drops it: the Powercab handler accepts class `02` only.
  - The cab accepts a write with command `0x73`: `F0 00 01 0C 23 01 73 <addr> 01 09 v0..v4 F7` sets the master
    volume at once, also with the knob fully down; each cab takes its own address. A write is not answered with a
    `0x72` report.
  - The knob does not move, so after a write the knob's position and the volume differ until the knob is turned.
    Turning it takes control back at once: the cab follows its knob again from the first move [verified on a unit,
    two 112 Plus].
  - Level (class `02` idx `0e` / `0f`, -60..+6 dB, filled from Flat Level, Level or IR Level by the active Mode) is
    the only loudness the stock Floor sends.
- **MIDI channel messages on the link.** [verified on a unit] The Powercab ignores them: CC 29 (the manual's LED
  colour CC) on MIDI channels 1, 2 and 3, and CC 7 on channel 1, sent through the same link sender, changed nothing
  (cab MIDI settings at their defaults), while a Line 6 Color message sent the same way did. Remote control of a
  Powercab over the link is Line 6 SysEx only.
- **Reading the link while it runs.** [verified on a unit] Back-to-back screen-frame reads over USB (the SDRAM reader)
  stop the cab's reports from arriving for as long as they run; single reads with pauses in between see them.
- **When messages go out.** [verified offline, emulated]
  - At hot-plug (event 0): identity request, role, then, unless Remote is Off, a full push driven by the Mode
    setting (`0xfc` Per Preset, `0x120` Global). Flat: idx 00, 01, 01, 0a, 0c, 0e, 10 (6 or 7 messages, Level is
    left out in some group cases). Speaker: 00, 01, 02, 04, 06, 06, 0a, 0c, 0e, 10. IR: 00, 01, 08, 0a, 0c, 0e, 10.
    A 212 gets the odd indexes as well.
  - After that: one message per setting write from any source except `0x10` (Mode writes from any source), gated
    by mode as in the table. With Remote Off nothing is sent.
  - Seen on a unit [verified on a unit, two 112 Plus]: after hot-plug the last message sent was the role, so no
    push followed it; after a Mode change the last message was Color (idx 10), the end of the push; a Voicing change
    in Flat mode sent the single idx 01 message. The cab keeps its Flat Voicing through the Flat push: after Speaker -> Flat with Voicing
    LF Flat it showed LF Flat, so the trailing 0 does not select FRFR on the cab.
- **What the Floor accepts from a Powercab.** [verified offline]
  1. Reports with command byte `0x72` instead of `0x73`, class 02, idx 00..11, same layout and value coding (Color
     mapped back, Mode 3 / 4 read as 1 / 2). The object value is updated, then the matching setting is written with
     source `0x10` (Level goes to Flat Level, Level or IR Level by the active Mode; with Speaker Select = 1+2 linked
     all three groups are written) and the value goes out to the other linked units, not back to the sender.
     Ignored while Remote is Off.
  2. The identity reply (version to device record `+0xc`).
  3. Discovery sub 1..4 (above).
  4. Any byte at all, which keeps the link alive. Powercab MIDI channel messages are ignored (no handler).

### DT25 / DT50 over L6 Link

- **Message.** [verified offline, emulated] 14 bytes: `F0 00 01 0C 15 <subtype> 63 <addr> <c0> <c1>` then the value
  in three 7-bit groups (bits 14-20, 7-13, 0-6) and `F7` (`0x10007a30`). Integers and booleans go through
  `0x10007c74` (a boolean "on" is sent as `7F`); floats through `0x10007bc8`, which sends
  u = (value - min) / (max - min) x 127 in all three value bytes (Rev Mix 0.5 goes out as `3F 3F 3F`).
- **Parameters** (record builder `0x10007da8`; setting IDs for group 1 per preset, + 9 per group, + `0x1b` Global):
  role `02 09` (0..15, from `0x280836cc`), Channel `00 05` (0..1, `0x146`), Topology `76 02` (0..3, `0x147`), Power
  Amp `76 00` (`0x148`), Tube Config `76 01` (`0x149`), Reverb `77 40` (on/off, `0x14a`), Rev Mix `77 05` (float
  0..1, `0x14b`), 12AX7 Boost `76 03` (`0x14c`), Feedbk Cap `76 05` (`0x14d`), B+ Voltage `76 04` (`0x14e`); the
  ones without a range are 0..1. At build it also sends `01 03`, `01 00` and `01 01` with the address as value,
  `00 0C` with 0, and the identity request.
- **From the amp.** [verified offline] The DT's SysEx handler `0x100079d8` takes nothing; its CC handler
  `0x10007ad4` reads, on the MIDI channel equal to the unit's address, CC 19 Channel, 77 Topology, 73 Power Amp,
  75 Tube Config and 18 Rev Mix (/ 127), clamped to each range. Reverb, 12AX7 Boost, Feedbk Cap and B+ Voltage are
  never reported back.

### Product 0x18 over L6 Link

- [verified offline, emulated] Same 16-byte format as the Powercab with product `0x18` (`0x10008c38`). The record
  (`0x10008ea8`, `0x88` bytes) has three objects: role (class 00 idx 00, 0..127, the byte repeated in three 7-bit
  groups by `0x10008e04`) and two parameters that both use class 00 idx 01 (0..5 and 0..3, `0x10008cf0`). At build
  it sends class 01 idx 05 with the ASCII digit of its address ('0' + address) and the identity request.
- [verified offline] Its SysEx handler `0x10008e34` stores a class 00 idx 01 report in the 0..3 object (record
  `+0x60`) for subtype 1 or 4, else in the 0..5 object (`+0x34`); the app does nothing with event 1 for this
  product. So it is a family with subtypes up to at least 4, one selectable parameter and a one-digit ID. Neither
  HX Edit's nor Powercab Edit's files name it [inferred: from a search of the editors' files].

### Variax

- **Port.** [verified offline] The VDI jack is MIDI port-mask value 4 (bit 2; see midi.md). The driver
  (`0x10009528`) opens message-stream port `0x113` (routed to DSP 0's link) with an rx task `0x100091ec`: packet
  type 1 is the connection status (on connect it sends a short Line 6 message and calls the status callback),
  type 3 MIDI bytes, which go through the shared parser to midiManager's Variax receive `0x28110188`. Sends: raw
  `0x10009068`, Line 6 SysEx `0x100090c4`. Connected flag: `0x100094f4`. What DSP 0 does on the other end is in
  "Variax on DSP 0" below.
- **Channels.** [verified offline] App init `0x2809e180` sets up an input channel `0x28196dd4` on USB + Variax (USB
  receive `+0x1c` = `0x2809d884`, Variax receive `+0x28` = `0x2809d358`), an output `0x28196e0c` to the guitar and
  an output `0x28196e48` to USB. If a guitar is up it sends identity and status queries.
- **Bridge for Workbench.** [verified offline] The guitar's CC and PC are copied to USB on MIDI channel 16, and USB
  channel 16 goes to the guitar on channel 1. The Floor answers a USB identity request on the guitar's behalf, and
  Line 6 SysEx of family `07` passes both ways.
- **From the guitar.** [verified offline] CC 7 / CC 79 set the Volume / Tone knob settings unless Lock Control locks
  that knob; PC n below 60 sets Model to n + 1; replies fill the state block (model name, device info, identity)
  and setting `0x4e`.
- **Settings and how they are sent.** [verified offline] `0x21` Variax Settings picks Per Preset or Global for the
  pairs below. A change whose source is 4 (it came from the guitar) is not sent back. Every CC and PC sent is also
  mirrored to USB.

| Setting (global / per preset) | Sent to the guitar as |
|---|---|
| Model `0x22` / `0x2d` | Program Change (`0x2809dae0`) |
| Volume Knob `0x23` / `0x2e` | CC 7 (`0x2809dc0c`) |
| Tone Knob `0x24` / `0x2f` | CC 79 (`0x2809db90`) |
| Lock Control `0x25` / `0x30` | Line 6 SysEx 'R' lock commands for volume, tone, pickup select (`0x2809dc88`) |
| Tuning `0x26` / `0x31`, strings 1-6 `0x27..0x2c` / `0x32..0x37` | 'R' sub 4 (`0x2809dd20`) |
| String Level 1-6 `0x69..0x6e` / `0x6f..0x74` | `7F 05` (`0x2809de7c`) |
| Model Mag Mode `0x38` (per preset only) | 'R' sub 5 (`0x2809da6c`) |
| `0x4e` | not sent: set from the guitar's reply (Variax present and type) |

- **Model Mag Mode.** [verified offline] Setting `0x38` has no label in the firmware, no global twin, and a
  firmware default of 0. [inferred: from HX Edit's files] HX Edit calls it Model Mag Mode (an on/off value), lists
  on as its default, and reads the per-preset Variax block in the order Model, Volume, Tone, Lock, Tuning, strings
  1..6, Model Mag Mode, which matches the firmware IDs `0x2d..0x38`.
- The 'R' commands (locks, tuning, Model Mag Mode) are sent only to a newer guitar: identity model id 5 and version
  `"0180"` or later [verified offline].
- **State.** [verified offline] `0x28196e84`: `+0` connected, `+1` name, `+0x14` model name (shown as the value
  text of Model), `+0x60..` identity (`+0x65` model, `+0x67` version). Cleared by `0x2809d740`; `0x2809da44` syncs
  the connected flag and returns it. Listeners on `0x28196dc4` hear `0x4e` changes. The editor reads `0x4e` and the
  model name through commands `0x64` / `0x65` ([editor_protocol.md](editor_protocol.md)).
- **Driver commands to DSP 0.** [verified offline] Two one-word commands on port `0x113`, both skipped while the
  port is closed. What DSP 0 does with them is in the next section.
  - `0x10009388` (header 4; stock sends 0 or 1): the input-source setter `0x28118c88` sends 1 for Multi, Variax and
    Variax Magnetics and 0 for S/PDIF, nothing for other sources; the factory test (`0x2807fb90`) sends 1.
  - `0x10009418` (header 6; stock sends 0 or 1): boot sends 1 (`0x280932a8`, after Variax app init); the input-source
    setter sends 0 together with `0x10009388`; the factory test sends 0; hidden test menu item 6 (`0x2810e780`,
    menu handler `0x2810d07c`) sends 0, forces the Variax connected flag (`0x10009500`) and sends a short message on
    the Variax MIDI channel. Test menu item 7 checks that the L6 Link unit count is above 0.
- **The hidden test menu is a factory function.** [verified offline for the code path] `0x2810d07c` is the key
  listener of the factory final-test program, which the boot runs instead of the normal app when its boot mode is 4
  (`0x28114c64`). The boot sets that mode when FS4 is held at power-on (boot mode word `0x282c574c`); other held
  footswitches select other factory modes, and FS7 with FS8 the reset modes ([ui.md](ui.md)). These are factory
  functions that may reset or overwrite user data: not for users, and not a way to check anything in this note.

### Variax on DSP 0

[verified offline in Entry 2 for what the code writes; the register names and bit meanings are inferred from the
ADSP-2146x register map]

- **Which DSP.** The ARM routes port `0x113` to DSP 0. On the DSP side, the start-up `sw:0017461e` builds the
  port-`0x13` link, its two threads and the guitar's UART only on the DSP whose `DM 0xC7360` is 0 (`sw:00608df6`
  returns at once on the other), and DSP 0 is that DSP [verified on a unit, read-only:
  [dsp_core.md, Key facts](dsp_core.md#key-facts)].
- **Command thread** `sw:00608aad` (priority 0x52). After the link opens it sends the connection status packet
  `{0x01000001, status}` (status in `DM 0xC6710`); then it takes each header word's top byte as the type, through
  the table `DM 0xC6711`:
  - 2: MIDI bytes for the guitar, written to the UART in pieces of up to 64 bytes, only while connected;
  - 3: ignored (it is the DSP-to-ARM MIDI type);
  - 4 (`sw:00608c9f`) = `0x10009388`: argument 1 sets bits 24..29 of IOP register `0x2445` to 5, argument 0 to 4;
    other values are ignored. That register is a signal-routing register of the DSP's audio interface, and the field
    picks which input pin feeds the digital receiver: so 1 points the receiver at the Variax (VDI) input, 0 at the
    S/PDIF jack;
  - 5 (`sw:00608d2c`): sends the status packet again (no stock ARM sender);
  - 6 (`sw:00608da5`) = `0x10009418`: non-zero sets, 0 clears bit 6 of IOP `0x24A8`, the digital receiver's control
    register (start-up writes `0x4C` there, so the bit starts set). Bit 6 is the receiver's output mute: boot's 1
    keeps it muted, the input-source setter's 0 opens it.
- **Connected.** `sw:00608a76` reports connected when the receiver input field is 5 (VDI) and bit 4 of IOP `0x24A9`
  (receiver locked) is set. `sw:00175861` runs on every receiver status interrupt and, on a change, stores the new
  state and sends the type-1 packet. So "Variax connected" on the ARM means the digital receiver has locked onto
  the VDI input.
- **MIDI from the guitar.** Thread `sw:00608838` (priority 0x57) reads the UART (31,250 baud) a byte at a time,
  frames complete MIDI messages (running status, SysEx) and sends each to the ARM as a type-3 packet on the same
  link.

### Global EQ

- **Settings.** [verified offline] `0xbe..0xca` are the 13 knobs (Low Freq, Low Q, Low Gain, the same for Mid and
  High, Low Cut, High Cut, Level, Apply EQ; labels `0x28082b0c`); `0xcb` (no label) is on/off. Store `0x284e6990`:
  14 records of `0x2c` bytes, `{+0 DSP parameter id, +4 type, +8 value, +0xc..+0x2b the DSP's parameter info,
  +0x1c the handle used for writes}`; the on/off value is the word at `0x284e6990 + 0x244`.
- **DSP side.** [verified offline] At boot `0x28151070` looks up two members of the DSP 1 application graph
  (HD2_AppDSP1, root slot 1) by name symbol: `0x1069` = "GlobalEQ.unbal", the EQ on the 1/4" outputs (pointer
  `0x284e9620`), and `0x106a` = "GlobalEQ.XLR", the EQ on the XLR outputs (pointer `0x284e9624`). The band IDs in
  `0x281517cc` are parameter name symbols too (`0x1d` LowFreq .. `0x44` Level), as are `0x107b` enableGlobalEQ
  (on/off) and `0x107c` applyEQ. Band writes go to both EQs; applyEQ picks which is in circuit: 0 Off, 1 1/4",
  2 XLR, 3 both (the DSP gives 1 as its minimum and 3 as default).
- **Saving.** [verified offline] The setter marks the dirty byte `0x284e80a4`; the save worker `0x2814f14c` calls
  `0x280fa730`, which writes Globals file 0 through the shared writer `0x280fa4cc`: a leading byte 1 and a map of
  the 14 values for IDs `0xbe..0xcb`. The boot reads file 0 and re-reads the DSP if that fails.
- **API.** [verified offline] On/off read `0x281506ac(&byte)`; write `0x281506d4(on)` (sets the DSP parameter,
  marks dirty, posts change id `0xcb` through `0x2813b360`); reset all bands `0x28150b44(core, source)`; reset one
  setting `0x28150930(core, id, source)` (works for any store). The home title bar shows an icon while `0xcb` is 1.
- **BYPASS hold.** [verified offline] The app key listener `0x280919d8` toggles the Global EQ through the pair above
  when BYPASS (key 4) is held (value 5): a BYPASS press arms `0x2818030c`, a knob press (12..17) released during
  the hold sets `0x2818074c`, and the hold toggles only if armed, no knob was pressed and the navigation view index
  `0x28185241` is 0 (home). The BYPASS release clears both. So: hold BYPASS on the home screen without touching a
  knob.
- **Screens.** [verified offline] View 7 (data `0x28188710`, init `0x280c2c0c`) is a static picture, the title and
  an "on" icon; no curve is drawn. The knobs are layer 8 (handler `0x280c2a14`): turns write through `0x28150914`
  with source 1; 6 / 7 page; a knob press resets that knob; BYPASS (4) release toggles on/off; Action (5) leads to
  "Reset Global EQ?", which resets every band and turns the EQ off.
- **Free knob slots.** [verified offline] The page table `0x280835c4` is u16[3][6]: page 0 = `0xbe..0xc3`, page 1 =
  `0xc4..0xc9`, page 2 = `0xca` and five empty slots (`0x17e`). Any existing setting ID below `0xcb` placed in a
  free slot already shows and turns; it only misses the live repaint on changes from elsewhere (the change callback
  `0x280c2628` repaints for `0xbe..0xca` only). An ID of `0xcb` or above needs five compares changed: turn
  `0x280c2388` (ignores IDs above `0xca`), repaint `0x280c254c` and `0x280c25b4` (hide `0xcb` and above), knob-press
  reset `0x280c2934` (below `0xcb` only) and the change callback `0x280c2628`.

### Digital audio I/O

- **Driver.** [verified offline] State `0x28082684`: `+0` sample-rate code, `+1` output mode (2 or 3), `+0x3f8`
  (`0x28082a7c`) the L6 Link override flag. It talks to message port `0x212` (opened by `0x100098a4`), which boot
  routing sends to DSP 1's link, with one-word commands (`0x1000961c`): 1 / 2 / 3 enable or disable an output path,
  4 the rate code, 5 a data block (used only by L6 Link).
- **Paths.** [verified offline] Path n is the Digital Output setting value: S/PDIF (2) disables path 1, sends the
  rate and enables path 2; AES/EBU (3) disables path 2, sends the rate and enables path 3. Path 1 is used only by
  the L6 Link override.
- **What DSP 1 does with them.** [verified offline in Entry 2] Commands 1..3 with argument 0 turn the transmitter
  off; with a non-zero argument they set the transmitter's channel-status format and turn it on: 1 professional
  (AES3) at 96 kHz with the L6 Link user data on, 2 consumer (S/PDIF) with the user data off, 3 professional (AES3)
  with the user data off. Command 4 takes a rate code 0..4 (44.1, 48, 88.2, 96, 192 kHz; the ARM sends 0..3). So the
  three paths are three formats of one transmitter; which jack (the S/PDIF coax or the L6 Link XLR) carries its
  output is not in the firmware [inferred: from the setting's labels].
- **Settings.** [verified offline] 6 Digital Output: S/PDIF -> `0x100097a8(2)`, AES/EBU -> `(3)`. 7 Sample Rate:
  44.1 / 48 / 88.2 / 96 kHz -> `0x10009778(0..3)`, which disables the path, sets the rate and enables it again.
- **The 96 kHz rule.** [verified offline] `0x10009850(1)` disables path 2, sends rate code 3 (96 kHz) and enables
  path 1; `(0)` restores the stored rate and output. The override does not store the rate in `+0`. While the flag
  is set, the two settings above only store their value. The override is on exactly while L6 Link bytes arrive
  within 650 ms (see L6 Link).

### Favorites

- **Store.** [verified offline] 128 entries of `0x150` bytes (`0xa808` bytes in all, count at `+0xa800`) in the
  Favorites store, one of the firmware's fixed-slot file stores (`rJFS`, [storage.md](storage.md)); getter
  `0x280b2dd8` opens it if needed. Every change rewrites the whole file (`0x280b2e34`).
- **Entry.** [verified offline] `+1` name (17 characters), `+0x12` footswitch (`0xff` none), `+0x13` its colour,
  `+0x14` and `+0x20` two controller assignments (12 bytes each), `+0x2c` a `0x122`-byte copy of the block
  position record (kind 6 or 7 only), ending at `+0x14e` (`+0x14e..+0x14f` unused). Inside it: `+0x2c` kind, `+0x2d`
  entry id (replaced by the favorite index), `+0x31` dual flag, `+0x32` model, `+0x36` second model, `+0x3a` a
  second kind byte, `+0x3b` on, `+0x3c` / `+0x3d` value counts, `+0x3e` 27 first values of 5 bytes `{u8 type,
  u32}`, `+0xc5` / `+0xc6` second-model value counts, `+0xc7` 27 second values of 5 bytes.
- **API.** [verified offline] Apply a favorite to a block position: `0x280b2c54(model, idx, pos)`; it loads the
  block (a separate path for Looper) and then restores the favorite's footswitch, colour and controller assignments
  (`0x280b224c`). "Which favorite is this block": `0x280b2a38(model, pos, match)`; its matcher `0x280b2648`
  compares the model and first values (floats within 1e-6) and, for a dual block, the second model and second
  values the same way. The home view and model browser use it to preselect. Add from a block `0x280b1d30`, delete
  `0x280b1ed8`, swap `0x280b200c`, rename `0x280b1f94`, count `0x280b20f0`, entry `0x280b234c`. The editor and
  librarian commands that call these are in [editor_protocol.md](editor_protocol.md).

### Tempo inspector

- [verified offline] Layer 10 (data `0x2818f644`, handler `0x280ddf4c`, body `0x280ddf50`). Knobs 3..6 are
  setting 13 Receive MIDI Clock, 76 Send MIDI Clock, 14 Tempo Select and the BPM (16 Preset BPM, or 15 Global BPM
  when Tempo Select is Global). Turns write through `0x28150914` with source 7. While the mode flag `0x2818a32c` is
  set (incoming MIDI clock drives the tempo, [ui.md](ui.md)), Tempo Select and BPM show "External" and ignore turns.
  Setting the BPM from a feature is in [snapshots.md](snapshots.md).
- **Auto-close.** [verified offline] The tick listener `0x280ddac4` counts down the layer's `+0x5c` from 200 on the
  UI tick (event class 3, posted once per pass of the input task `0x2808b8c0`, which sleeps 10 ms a pass) and at 0
  calls `0x28092cfc`. That sets the app's request bit `0x20` and wakes the app task, which closes the popup when
  layer 10 is the current layer and shows the previous layer again. Each knob turn (`0x280ddedc`) resets the count
  to 200; keys 6 / 7 close it at once. So the inspector closes about 2 s after the last turn (200 ticks of a little
  over 10 ms) [verified on a unit: about 2 s].

## Hook points

- **L6 Link:** wrap the app callback slot `0x28082680` to see every report from a unit; push a setting with
  `0x280c44fc` / `0x280c5480`; send any Line 6 SysEx on the link with `0x1000777c`; list units from `0x28082540`
  (chain position at `+0x10`, unit firmware version at `+0xc`); the current received message is at `0x28082604`
  (payload `0x280825c4`). For a Powercab's master volume send class `01` idx `09` with `0x1000777c` (Master volume,
  above); its knob reports pass the unit's SysEx handler slot (device record `+0`), which the stock handler drops.
  For Level, write Flat Level / Level / IR Level for the active Mode with a source other than `0x10`. The link carries about 12,000 bytes a second at most (24 bytes per AES3 block).
- **Variax:** send to the guitar with `0x281111ac(0x28196e0c, ch, cc, value)`, `0x281111ec` (PC) or `0x28110ef0`
  (SysEx); wrap the receive pointers in `0x28196dd4` (`+0x28` guitar, `+0x1c` USB) to watch or filter.
- **Global EQ:** `0x281506d4` turns it on or off from any source (a footswitch, a MIDI CC); the setter is the path
  to the DSP for `0xbe..0xcb` (no other writer found); Apply EQ (`0xca`) picks the 1/4" EQ, the XLR EQ or both.
- **Favorites:** `0x280b2c54` is the one "drop favorite on position" call; `0x280b2648` matches a block against a
  favorite.

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#peripherals) (U-PER-1, 2, 4..7).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x10006ac0` | l6LinkBC_watchdog | H | every 100 ms: gap since last link byte (u64 0x10084340) > 650 ms while flag 0x10084348 = 0 -> flag 1, cb(0); gap <= 650 ms while flag 1 -> flag 0, cb(1); cb at 0x10083f0c |
| `0x10006b44` | l6LinkBC_rxTask | H | UART 3 bytes -> MIDI byte parser 0x10006f28 -> ring 0x285a3410 (4 x 0x50 B), signals semaphore 0x10084320 |
| `0x10006c04` | l6LinkBC_read | H | (msg, buf, size) next message from the ring; SysEx payload copied to buf |
| `0x10006ca4` | l6LinkBC_init | H | opens UART 3 at 230400 baud (config double 0x410c2000 at literal 0x10006d74; same layout as MIDI DIN's 31250.0), rx buffer 0x285a3550 0x200 B, starts rx and watchdog tasks |
| `0x10006f28` | midi_parseByte | H | (state, byte, slot) running-status MIDI parser; slot {+0 kind 3 CC/5 PC/7 SysEx, +8 channel 0-based or SysEx length, +9 data1, +0xa data2, +0x10 SysEx bytes F0..F7}; returns 1 when complete |
| `0x100072bc` | l6Link_onTopologyTimer | H | timer callback: calls the app callback (+0x140) with event 0 |
| `0x100072e8` | l6Link_truncateDevices | H | (n<=4) clears device records from n on, sets count n, restarts the 2 s topology timer 0x28082654 |
| `0x10007378` | l6Link_onLinkState | H | cb(1): device count = 0, 0x10009850(1) (override on); cb(0): 0x100072e8(byte 0x28082550) and 0x10009850(0) |
| `0x100073a4` | l6Link_rxTask | H | task 26: channel messages go to the unit whose address is the channel (its +4 handler), Line 6 SysEx to the unit matched by address, product and subtype (its +0 handler), then app event 1; also handles identity replies and discovery |
| `0x1000777c` | l6Link_sendSysex | H | (bytes, len) packs bytes big-endian into words at 0x28082614 and writes them with header 0x4084xxxx via digitalAudioIo 0x1000967c |
| `0x10007800` | l6Link_identityRequest | H | (dev) sends raw words F0 7E <addr> 06 / 01 F7 (header 0x40840002) = Universal Identity Request to that unit |
| `0x10007858` | l6Link_deviceCount | H | Returns connected unit count (0x28082540+0x78) |
| `0x100078a4` | l6Link_deviceByIndex | H | (i, &dev) device record 0x28082540+(i+1)*0x18 |
| `0x100078c8` | l6Link_deviceByAddress | H | (addr, &dev) device whose +0x10 equals addr |
| `0x1000792c` | l6Link_init | H | (app cb) brings up digitalAudioIo (0x100098a4) and l6LinkBC, starts task 0x100073a5, stores cb at 0x28082540+0x140 |
| `0x100079d8` | l6LinkDt_sysexHandler | H | DT +0 handler: returns 0, no object |
| `0x10007a30` | l6LinkDt_sendParam | H | (c0, c1, value, dev) 14 B F0 00 01 0C 15 sub 63 addr c0 c1 v>>14 v>>7 v F7 (7 bits each) |
| `0x10007ad4` | l6LinkDt_onCc | H | DT +4 handler: CC 19 Channel, 77 Topology, 73 Power Amp, 75 Tube Config, 18 Rev Mix (/127.0) on channel = address; clamps and returns the object |
| `0x10007bc8` | l6LinkDt_sendFloat | H | float object send: u = (v-min)/(max-min)*127, sent as u in all three value bytes |
| `0x10007c74` | l6LinkDt_sendInt | H | (see the note) |
| `0x10007da8` | l6LinkDt_buildRecord | H | DT record: role 02 09 (0..15), Channel 00 05, Topology 76 02 (0..3), Power Amp 76 00, Tube Config 76 01, Reverb 77 40 (bool), Rev Mix 77 05 (float 0..1), 12AX7 Boost 76 03, Feedbk Cap 76 05, B+ 76 04; ... |
| `0x10008304` | pcab_sendRole | H | role 0..3 -> two role bytes from tables 0x1000c3cc / 0x1000c3d0 (112) and 0x1000c3d4 / 0x1000c3d8 (212) |
| `0x10008c38` | l6LinkT18_sendParam | H | (class, idx, value, dev) 16 B F0 00 01 0C 18 sub 73 addr class idx v (4+7+7+7+7 bits) F7 |
| `0x10008cf0` | l6LinkT18_sendObj | H | (see the note) |
| `0x10008e04` | l6LinkT18_sendRole | H | role byte b sent as b / b<<8 / b<<16 through 0x10008c38 class 00 idx 00 |
| `0x10008e34` | l6LinkT18_onReport | H | +0 handler: class 00 idx 01 value -> record +0x60 (subtype 1 or 4) else +0x34; returns no object (app does nothing) |
| `0x10008ea8` | l6LinkT18_buildRecord | H | product 0x18 record (0x88 B): role 00 00 (0..127), two objects both class 00 idx 01 (0..5 and 0..3); sends class 01 idx 05 = '0'+address and identity request |
| `0x10009068` | variaxDrv_sendRaw | H | Encodes a message and sends it (header type 2) |
| `0x100090c4` | variaxDrv_sendSysex | H | Sends F0 00 01 0C + payload + F7 (header type 2) |
| `0x100091ec` | variaxDrv_rxTask | H | Packet type 1 = connection status (sends 07 00 2A 01 on connect, calls status cb); type 3 = MIDI bytes -> parser -> message cb |
| `0x10009388` | variaxDrv_selectReceiverInput | H | header-4 word to DSP 0 (port 0x113): 1 points DSP 0's digital receiver at the VDI input, 0 at the S/PDIF jack (register meaning inferred) |
| `0x10009418` | variaxDrv_setReceiverMute | H | header-6 word to DSP 0: sets (1) or clears (0) bit 6 of the digital receiver's control register, its output mute (meaning inferred) |
| `0x100094f4` | variaxDrv_isConnected | H | Returns connected byte 0x1008474c |
| `0x10009528` | variaxDrv_init | H | Opens message-stream port 0x113, starts rx task 0x100091ed (prio 0x3d) |
| `0x1000961c` | digitalAudioIo_sendCmd | H | sends {cmd<<24/1, value}: cmd 4 = rate code, cmd 1/2/3 = path enable 1 / disable 0 |
| `0x1000967c` | digitalAudioIo_sendBlock | H | sends cmd 5 data block (optional leading word); used by the L6 Link driver |
| `0x10009778` | digitalAudioIo_setRate | H | setting 7 Sample Rate (0 44.1, 1 48, 2 88.2, 3 96 kHz): disable path, set rate, enable path (skipped while L6 Link override) |
| `0x100097a8` | digitalAudioIo_setOutput | H | setting 6 Digital Output: 2 = S/PDIF, 3 = AES/EBU; re-sends path enables and rate |
| `0x10009850` | digitalAudioIo_l6LinkOverride | H | on: path 2 off, rate code 3, path 1 on; off: back to stored rate/path |
| `0x100098a4` | digitalAudioIo_open | H | opens message port 0x212 (routed to DSP 1); called by l6Link init 0x1000792c |
| `0x1000c3cc` | pcab_roleTab112 | H | Powercab 112 Plus role bytes: v0 {3,0,3}, v1 at 0x1000c3d0 {0,3,3} for roles 1..3 (v0 = link left channel's speaker mask, v1 = right's: M) |
| `0x1000c3d4` | pcab_roleTab212 | H | Powercab 212 Plus role bytes: v0 {3,0,1}, v1 at 0x1000c3d8 {0,3,2} for roles 1..3 (role 3 = left to speaker 1, right to speaker 2: M) |
| `0x10084340` | l6LinkBC_lastRxTime | H | u64 time of the last byte received on UART 3, written under mutex 0x10084314 by the rx task 0x10006b44 |
| `0x10084348` | l6LinkBC_silentFlag | H | u8: 1 = link silent (> 650 ms without bytes), 0 = alive; 0 at boot |
| `0x100890f0` | l6Link_discoveryReply | H | template F0 00 01 0C 7F 7F 20 02 01 <n> F7 sent on discovery sub 1 (n = own index + 1) and sub 2 (n echoed) |
| `0x28082540` | g_l6Link | H | device records 4 x 0x18 at +0x18: +0 SysEx handler, +4 channel-message handler, +8 app record, +0xc unit version (identity reply, big-endian u32), +0x10 address = chain position 1..4, +0x11 product, +0x12 subtype, +0x14 present; +0x78 count |
| `0x28082604` | g_l6LinkRxMsg | H | current rx message header (+0 kind, +8 channel); SysEx payload at 0x280825c4 (64 B) |
| `0x28082654` | l6Link_timeoutTimer | H | the only software timer found: 2000 ms, callback 0x100072bc (stops itself, calls the L6 Link client callback +0x140 with an empty message) |
| `0x28082684` | g_digitalAudioIo | H | driver state: +0 rate code, +1 output mode 2/3, +4 stream port, +0x1e4 port ptr, +0x3f8 L6 Link override, +0x3f9 open |
| `0x28082b0c` | globalEQ_labels | H | 13 x 27 B labels for 0xbe..0xca (Low Freq .. Apply EQ) |
| `0x280835c4` | globalEq_pageTable | H | u16\[18\] setting ids for 3 pages x 6 knobs: 0xbe..0xca then 0x17e |
| `0x280836cc` | l6app_roleTable | H | u8\[4\]\[4\] role per unit by the number of units of a family: {3}, {1,2}, {1,3,2}, {1,1,2,2} |
| `0x280836dc` | g_l6app | H | appL6Link object 0x1630 B: DT records 4x0x1bc at +0, product-0x18 records 4x0x88 at +0x6f0, Powercab records 4x0x348 at +0x910 |
| `0x2808b8c0` | ui_inputScanTick | H | 10 ms: footswitch scan 0x2808b7e0, detect inputs 0x2808b6c0, volume pot (0x100065f4 / 1023 -> class 4 code 0), expression pedals (class 6) |
| `0x280919d8` | app_keyListener | H | app key listener: press 1 Menu, 2 Home, 3 next amp-family block, 4 arms BYPASS (0x2818030c), 18 setlist, 19 joystick held; release 0 Save unless BYPASS armed; a key 4 hold toggles Global EQ on the home view when no knob was pressed |
| `0x28092cfc` | app_requestClosePopup | H | sets nav bit 0x20 and wakes the app task: closes the tempo popup when layer 10 (node 0x2818f6a4) is current and restores the previous layer |
| `0x28096080` | l6_settingLabels | H | Long labels for setting IDs 0xfa..0x17d, 27 B each (Powercab Remote .. DT Select) |
| `0x2809d358` | variax_onGuitarMsg | H | Rx from the Variax port: mirror CC/PC/Line 6 SysEx to USB ch 16, parse name/model/info/'R' replies, answer identity request |
| `0x2809d740` | variax_clearState | H | Resets the Variax state block 0x28196e84 |
| `0x2809d884` | variax_onUsbMsg | H | Rx from USB: CC/PC on ch 16 forwarded to the guitar on ch 1, identity request answered for the guitar, Line 6 family-07 SysEx forwarded |
| `0x2809da44` | variax_isConnected | H | Syncs state +0 with driver connected byte, clears state on drop; returns connected |
| `0x2809da6c` | variax_sendR5 | H | sends setting 0x38 = Model Mag Mode (HX Edit @variax_magmode) as 'R' sub 5 to newer guitars |
| `0x2809dae0` | variax_sendModel | H | PC to the guitar (and USB mirror) then two short queries |
| `0x2809db90` | variax_sendTone | H | CC 79 to the guitar and USB mirror |
| `0x2809dc0c` | variax_sendVolume | H | CC 7 to the guitar and USB mirror |
| `0x2809dc88` | variax_sendLocks | H | Lock Control value 1..7 -> three 'R' commands (sub 3 volume, 2 tone, 1 pickup select; 0 = locked) from tables 0x2809e3e8/3f0/3f8 |
| `0x2809dd20` | variax_sendTuning | H | Six custom string tunings as 'R' sub 4 SysEx (newer guitars only) |
| `0x2809de7c` | variax_sendStringLevels | H | Six string levels (float x 0x7ffffe, nibble split) as cmd 7F 05 SysEx |
| `0x2809e180` | variax_appInit | H | Sets up input channel 0x28196dd4 (USB+Variax rx), outputs 0x28196e0c (Variax) and 0x28196e48 (USB), sends start-up queries if a guitar is up |
| `0x280b1d30` | favorites_addFromBlock | H | copies a block (HelixCore_281384b0, 0x122 B) plus its footswitch and two controller assignments into entry idx, saves |
| `0x280b1ed8` | favorites_delete | H | removes an entry, shifts, saves, notifies |
| `0x280b1f94` | favorites_rename | H | writes name, saves, notifies the editor (0x28104ba0) |
| `0x280b200c` | favorites_swap | H | swaps two entries, saves, notifies |
| `0x280b20f0` | favorites_count | H | count at model+0xa800 (max 128) |
| `0x280b224c` | favorites_restoreAssigns | H | reapplies the favorite's footswitch, colour and controller assignments to a position |
| `0x280b234c` | favorites_entry | H | model + idx*0x150 |
| `0x280b2648` | favorites_matchBlock | H | compares a block's 0x122-B record with each favorite: model +0x32, values +0x3e, dual +0x31 -> second model +0x36, second values +0xc7; floats within 1e-6 |
| `0x280b2a38` | favorites_indexOfPosition | H | returns the favorite index linked to a block position, optionally re-matching via 0x280b2648 |
| `0x280b2c54` | favorites_applyToPosition | H | (model, idx, pos) loads the favorite into a block position (HelixCoreExtensions_28147dc8, Looper category via _28147e94) and restores its assignments |
| `0x280b2dd8` | favorites_get | H | opens the favourites store if needed, returns its buffer (0x28198530 + offset); records 0x150 bytes, count at +0xa800 |
| `0x280b2e34` | favorites_save | H | writes the whole 0xa808 B model to the store |
| `0x280c2388` | globalEQInsp_turnIdCheck | H | cmp id, #0xca: turns of ids above 0xca ignored |
| `0x280c254c` | globalEQInsp_repaintIdCheck | H | repaint hides slots with id >= 0xcb (also 0x280c25b4) |
| `0x280c2628` | globalEQInsp_changeIdCheck | H | change callback repaints only for ids 0xbe..0xca |
| `0x280c2934` | globalEQInsp_resetIdCheck | H | knob-press reset only for ids < 0xcb |
| `0x280c2a14` | globalEQInsp_handler | H | layer 8 show/hide: registers encoder (0x280c235c) and button (0x280c27b8) listeners, sets up panel, reads on/off |
| `0x280c2c0c` | globalEQView_init | H | view 7 (Global EQ): static image 0x1b0, title, on-icon 0x1af |
| `0x280c4490` | l6app_activePowercabMode | H | Reads setting 0xfa (Powercab Remote); returns setting 0xfc (Per Preset) or 0x120 (Global) Powercab Mode, 0 when Off |
| `0x280c44f4` | l6app_getObject | H | Returns the appL6Link object 0x280836dc |
| `0x280c44fc` | appL6Link_pushPowercab | H | (see the note) |
| `0x280c5480` | l6app_pushDtSetting | H | (obj, id, src, dev) DT setting 0x144..0x17d changed: honours DT Remote 0x144 and DT Select 0x145, sends to matching DT units |
| `0x280c59a0` | l6Link_clientCallback | H | app's L6 Link client callback (link +0x140, set by l6Link_1000792c via 0x280c61e8); task 26, and task 23 on the 2 s timeout |
| `0x280c61d8` | l6app_init | H | (obj) memset 0x1630 B and l6Link_init(0x280c59a1); called from boot sequence at 0x28115a42 |
| `0x280ddac4` | tempoInsp_onTick | H | class-3 tick: decrements +0x5c; at 0 calls 0x28092cfc (close) |
| `0x280ddedc` | tempoInsp_onKnob | H | knob codes 2..5: reset countdown to 200 and handle the turn; 6/7 close |
| `0x280ddf4c` | tempoInsp_handler | H | layer 10 handler entry: runs the body 0x280ddf50 when r0 is 0; show / hide registers buttons 0x280ddcdc, knobs 0x280ddedc, tick 0x280ddac4; knobs 3..6 = settings 13, 76, 14, 15/16 |
| `0x280ddf50` | tempoInsp_handler | H | layer 10 show/hide: listeners for buttons (0x280ddcdc), knobs (0x280ddedc), tick (0x280ddac4); knobs 3..6 = settings 13, 76, 14, 15/16 |
| `0x280fa4cc` | globals_writeFile | H | (n) shared Globals writer; n 0 = Global EQ (byte 01 + map of 14, ids 0xbe..0xcb), 2 = ids 0x96..0xa4, 5 = ids 0xfa..0x17d (byte 04 + map16 132), 3 nothing |
| `0x280fa730` | globals_writeFile0 | H | tail call 0x280fa4cc(0): saves the Global EQ store |
| `0x280fef58` | presetScopeSettingIds | H | u16 list of settings saved per preset: 0x10, 0x2d..0x38, 0x1e, 0x6f..0x74, 0xfc..0x11f, 0x146..0x160, 0x17c, 0x17d, 0x86 |
| `0x2810bf34` | dsp_msg_channels_init | H | (dsp, router, addr, mask) creates DSP dsp's link port and adds route {addr, mask}; boot 0x281157e6/0x281157f4: {0x100,0xff} -> DSP 0, {0x200,0xff} -> DSP 1 |
| `0x2810d07c` | finalTest_menuOnKey | H | key listener of the factory final test's first view (press only): keys 8 / 9 move over 9 items, 19 runs one |
| `0x2810e780` | testMenu_variaxTest | M | factory final-test menu item 6 (menu 0x2810d07c, boot mode 4): forces the Variax connected flag and talks to the Variax |
| `0x281111ac` | midiCh_sendCC | H | (chan, ch, cc, val) builds a CC message and sends it; 0x281111ec sends Program Change; 0x28111228 (chan, code) sends an MMC message |
| `0x28114c64` | boot_mode_get | H | word 0x282c574c: bit 0x2 -> 1, 0x4 -> 2, 0x8 -> 3, 0x10 -> 4, 0x40 -> 6, 0x8000 -> 7, else 0 (normal app) |
| `0x28118c88` | appDspFlow_setInputSelect | H | (appDsp, flow, i, v): caches v at flow+0x2D + i*0x150, sends root inputSelect.i on a change, then refreshes the DSP state |
| `0x2813b360` | setting_postChange | H | (h, id, value8): dsp_model_lock, coreInt_valueToPacked 0x28143960, notice 0x1909 through 0x2813bb54; callers setting_set (only when the value changed), globalEQ_setOn |
| `0x2814f14c` | globals_saveWorker | H | saves dirty settings stores: +4 (Global EQ) -> 0x280fa730, +5/+10 main store, +6 0x96 store, +9 another |
| `0x281506ac` | globalEQ_getOn | H | reads Global EQ on/off (store +0x244) under settings mutex into a byte |
| `0x281506d4` | globalEQ_setOn | H | sets Global EQ on/off: DSP param 0x107b on root slot 1, marks dirty 0x284e80a4, posts change id 0xcb via 0x2813b360 |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag 0x2818a32c is 0 or source is 0xe |
| `0x28150930` | setting_resetToDefault | H | (core,id,src) writes a setting's stored default (main, 0x96, 0xbe and 0xfa stores) |
| `0x28150b44` | globalEQ_resetAll | H | writes the stored default of every ID 0xbe..0xca through setting_set |
| `0x28151070` | globalEQ_initFromDsp | H | finds the two Global EQ blocks (models 0x1069/0x106a), fills each record's param info and reads current values from DSP |
| `0x281517cc` | globalEQ_dspParamIds | H | parameter NAME symbols: LowFreq 0x1d .. Level 0x44, applyEQ 0x107c (0 Off, 1 1/4", 2 XLR, 3 both), enableGlobalEQ 0x107b |
| `0x2818030c` | g_bypassHeldArmed | H | u8 set by a BYPASS press, cleared by its release or hold use |
| `0x2818074c` | g_bypassKnobUsed | H | u8 set when a knob was pressed during a BYPASS hold (blocks the Global EQ toggle) |
| `0x28185241` | g_navViewIndex | H | current navigation view index (0 = home), byte +1 of 0x28185240; tested by the BYPASS-hold Global EQ toggle |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x28196dd4` | variax_inChannel | H | MIDI input channel, port mask 6; +0x1c USB rx 0x2809d885, +0x28 Variax rx 0x2809d359, +0x34 status 0x2809d82d |
| `0x28196e0c` | variax_outChannel | H | MIDI output channel, port mask 4 (Variax VDI) |
| `0x28196e48` | variax_usbMirrorChannel | H | MIDI output channel, port mask 2 (USB) for the Workbench bridge |
| `0x28196e84` | g_variax | H | Variax state: +0 connected, +1 name, +0x14 model name, +0x27 list, +0x40 device info, +0x60 identity (+0x65 model u16, +0x67 version) |
| `0x282c574c` | g_bootStateWord | H | built at boot from footswitches held at power-on: low bits boot mode (FS1 /3, FS2 /0x40, FS4 /0x11, FS7 without FS8 /5), high bits reset requests (storage.md) |
| `0x284e6990` | g_globalEqStore | H | 14 records of 0x2c: +0 DSP param id, +4 {type,value}, +0x20 min, +0x24 max, +0x28 default (ids 0xbe..0xcb) |
| `0x284e9620` | g_globalEQ_unbal | H | pointer to HD2_AppDSP1 member "GlobalEQ.unbal" (name symbol 0x1069), the 1/4" output EQ |
| `0x284e9624` | g_globalEQ_xlr | H | pointer to HD2_AppDSP1 member "GlobalEQ.XLR" (name symbol 0x106a), the XLR output EQ |
| `sw:00125fc8` | dai_isr | H | Reads IOP 0x2488: bit 26 -> sw:12608e, bit 2 -> sw:12616f (pulse bit 7 of IOP 0x24A8), bit 1 -> post DM 0xC7395 |
| `sw:0012608e` | dit_userbits_isr | H | Per DIT block (DAI interrupt sw:00125fc8, status bit 26): 6 words ring A -> IOP 0x24E0..0x24E5, 6 words B -> 0x24E8..0x24ED (0 when DM 0xC736C = 0 or ring empty), 0x24EF = 1; wakes writers |
| `sw:0017461e` | dsp_main | H | Start-up calls (app init 60B846; last, sw:124405 clears FLAGS bit 6, a flag pin), then the background idle-measurement loop at sw:17470C |
| `sw:001755b4` | link12_thread | H | Port 0x12 loop: header type 1..5 via DM 0xC64EF: 1 AES3 96 kHz + link feed on, 2 S/PDIF consumer, 3 AES3 professional, 4 rate code, 5 link data into ring DM 0xC7381; mode word DM 0xC64EE |
| `sw:00175861` | variax_status_cb | H | On a change of sw:608a76 stores it in DM 0xC6710 and sends {0x01000001, status} |
| `sw:0017763d` | ring_write_from_link | H | (ring, link, n): reads n words from the link into the ring, waiting while it is full |
| `sw:00608838` | variax_rx_thread | H | Reads UART bytes, frames MIDI messages (running status, SysEx), sends them to the ARM as type-3 packets on port 0x13 while connected |
| `sw:00608a76` | variax_connected | H | 1 when IOP 0x2445 bits 24..29 == 5 and bit 4 of IOP 0x24A9 is set |
| `sw:00608aad` | variax_link_thread | H | Thread prio 0x52: accept loop on port 0x13 (link DM 0xE1EC8); header types 2..6 via DM 0xC6711 |
| `sw:00608c9f` | variax_cmd4_inputSelect | H | Arg 1 / 0: IOP 0x2445 bits 24..29 = 5 / 4 (SRU source field, M: SRU_DAT5) on the C7360 = 0 DSP |
| `sw:00608da5` | variax_cmd6_dirctlBit6 | H | Arg != 0 sets, 0 clears bit 6 of IOP 0x24A8 (DIRCTL, M) |
| `sw:00608df6` | variax_link_setup | H | Only on the DM 0xC7360 = 0 DSP: builds stream link DM 0xE1EC8 on port 0x13, mutex DM 0xE2052, threads 0x52 sw:00608aad and 0x57 sw:00608838, UART0 at 31,250 baud (sw:0060afc5); sets DM 0xC6707 = 1 |
