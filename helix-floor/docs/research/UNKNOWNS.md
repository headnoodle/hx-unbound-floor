# Floor research: open questions and inferred claims

Every open question of the research notes in one place, and an index of the claims the notes tag [inferred]. It is for
anyone about to build on a fact (check here first whether it is settled) and for picking checks to run on a unit. The
notes keep the facts; [MAP.md](MAP.md) says which questions matter for which kind of feature.

## How to use this list

- **Tier 1, open questions:** one entry per question, `U-<AREA>-n`. Each says what it blocks, how it can be checked, and
  which note section it belongs to, then gives the question in full. The numbers match the notes' own references ("open
  question 4" in ui.md is U-UI-4).
- **Tier 2, believed, not confirmed:** one line per [inferred] tag in the notes, with a link to its section. The claim
  itself stays in the note; a related open question is named in brackets.
- **Check types:** *unit, read-only*: a memory read or a read-only query on a running unit, nothing written; *unit,
  needs a build*: a test build or a write test on a unit; *unit, watch or listen*: use the unit or HX Edit and look,
  listen, film, time, or capture USB traffic; *offline*: code reading, emulation, documents, datasheets or schematics.
- Reset combinations, demo mode and the factory modes erase user data and are never checks
  ([memory.md](memory.md#key-facts)).

| Area | Note | Tier 1 | Tier 2 |
|---|---|---|---|
| MEM | [memory.md](memory.md) | [U-MEM-1](#memory) | 0 |
| GS | [global_settings.md](global_settings.md) | [U-GS-1](#global_settings) | 0 |
| ED | [editor_protocol.md](editor_protocol.md) | [U-ED-1..3](#editor_protocol) | [4](#editor_protocol-inferred) |
| STO | [storage.md](storage.md) | [U-STO-1..6](#storage) | [4](#storage-inferred) |
| MSG | [dsp_messages.md](dsp_messages.md) | [U-MSG-1..2](#dsp_messages) | [2](#dsp_messages-inferred) |
| FLOW | [dsp_flow.md](dsp_flow.md) | [U-FLOW-1..2](#dsp_flow) | [7](#dsp_flow-inferred) |
| DSP | [dsp_core.md](dsp_core.md) | [U-DSP-1..10](#dsp_core) | [13](#dsp_core-inferred) |
| UI | [ui.md](ui.md) | [U-UI-1..7](#ui) | [9](#ui-inferred) |
| FS | [footswitches.md](footswitches.md) | [U-FS-1..2](#footswitches) | [1](#footswitches-inferred) |
| CTL | [controllers.md](controllers.md) | [U-CTL-1](#controllers) | 0 |
| MIDI | [midi.md](midi.md) | [U-MIDI-1](#midi) | 0 |
| SNAP | [snapshots.md](snapshots.md) | [U-SNAP-1](#snapshots) | 0 |
| TUN | [tuner_meters.md](tuner_meters.md) | [U-TUN-1](#tuner_meters) | [3](#tuner_meters-inferred) |
| PNL | [panel.md](panel.md) | [U-PNL-1..6](#panel) | [10](#panel-inferred) |
| PIC | [pictures.md](pictures.md) | [U-PIC-1..3](#pictures) | [3](#pictures-inferred) |
| FONT | [fonts.md](fonts.md) | [U-FONT-1..2](#fonts) | [2](#fonts-inferred) |
| PF | [preset_format.md](preset_format.md) | [none](#preset_format) | 0 |
| MDB | [model_db.md](model_db.md) | [U-MDB-1..3](#model_db) | [3](#model_db-inferred) |
| PER | [peripherals.md](peripherals.md) | [U-PER-1..2, 4..7](#peripherals) | [8](#peripherals-inferred) |
| CORE | [helixcore.md](helixcore.md) | [U-CORE-1..2](#helixcore) | [3](#helixcore-inferred) |
| PLS | [preset_load_save.md](preset_load_save.md) | [U-PLS-1..3](#preset_load_save) | 0 |
| SCR | [screens.md](screens.md) | [U-SCR-1..6](#screens) | [4](#screens-inferred) |
| KER | [kernel.md](kernel.md) | [U-KER-1..2](#kernel) | [2](#kernel-inferred) |
| M0 | [m0_usb.md](m0_usb.md) | [U-M0-1..7](#m0_usb) | [6](#m0_usb-inferred) |
| BOOT | [update_and_boot.md](update_and_boot.md) | [U-BOOT-1..4](#update_and_boot) | [4](#update_and_boot-inferred) |

## Summary by check type

### Unit, read-only (18)

- [U-STO-1](#u-sto-1) What are the extra preset files 1024 and 1025 for?
- [U-FLOW-1](#u-flow-1) Are records 14 and 15 and the looper record used as the allocator says, and what is a split preset's flow state on a unit?
- [U-DSP-1](#u-dsp-1) Is `DM 0x2F4202..0x2FFFFF` unused on both DSPs under a heavy preset, after a power cycle and across preset changes?
- [U-DSP-2](#u-dsp-2) How large is the DSP SDRAM, and is `0x135DF30..0x21FFFFF` free?
- [U-DSP-3](#u-dsp-3) Does DSP 1, and not DSP 0, read `DM 0xC7360` = 1?
- [U-DSP-4](#u-dsp-4) Does the sound keep going while the host link is stalled?
- [U-DSP-10](#u-dsp-10) Is DSP 1's link port 1 wired to DSP 0's link port 0 (a return path for audio)?
- [U-UI-1](#u-ui-1) Which jack are detect codes 0 and 1?
- [U-UI-2](#u-ui-2) Do FS1..FS12 give touch codes 0x14..0x1f in order? (same check as U-PNL-1)
- [U-UI-6](#u-ui-6) Which MIDI clock port is DIN and which USB?
- [U-MIDI-1](#u-midi-1) Does the unit answer a Universal Identity Request over USB?
- [U-PNL-1](#u-pnl-1) Do FS1..FS12 give touch codes 0x14..0x1f, and the preset knob press code 18? (as U-UI-2)
- [U-PLS-3](#u-pls-3) Does an editor 0x15 write with no change set the "edited" byte, as the code reading says?
- [U-KER-1](#u-ker-1) How often are ticks lost?
- [U-M0-2](#u-m0-2) Do USB audio stream restarts cause the short glitches?
- [U-M0-3](#u-m0-3) What is the M0's start address?
- [U-M0-4](#u-m0-4) Is the M0 tick 10 us?
- [U-M0-7](#u-m0-7) How deep does the M0's interrupt stack go?

### Unit, needs a build (8)

- [U-MEM-1](#u-mem-1) Can a loader inside our own firmware copy a whole new main program into RAM and jump to it?
- [U-STO-5](#u-sto-5) Do the repair fix and a store in the unused range work on real hardware?
- [U-UI-4](#u-ui-4) Do the untested recipes (browser hiding, new editing screen, the grid wrapper, the knob-step advice) work in a build?
- [U-PIC-1](#u-pic-1) Can partition 9's size word be raised to 0x8000 (16 MiB)?
- [U-PIC-3](#u-pic-3) Is growing Entry 8's record table in place all a stock widget needs?
- [U-SCR-6](#u-scr-6) Does the new-editing-screen hook point work in a build?
- [U-KER-2](#u-ker-2) What is the tick's real CPU share?
- [U-M0-6](#u-m0-6) How much CPU does the M0 have to spare?

### Unit, watch or listen (22)

- [U-GS-1](#u-gs-1) Does HX Edit's own Globals backup file keep the spare IDs' values?
- [U-ED-1](#u-ed-1) What does HX Edit send for split / merge drags, a setlist import, a connect, favourites and user-model defaults, and is the 31-character IR name cut its own?
- [U-MSG-1](#u-msg-1) What do subs 0x0F and 0x12 sound like during a preset change?
- [U-UI-3](#u-ui-3) Is a ring's blink period in modes 6 and 10 about 0.9 x or 1.0 x its word? (as U-FS-1, U-PNL-3)
- [U-UI-5](#u-ui-5) Does Preset Spillover keep the old preset's tails?
- [U-FS-1](#u-fs-1) Is a blinking ring's period about 0.9 x or 1.0 x its word? (as U-PNL-3, U-UI-3)
- [U-CTL-1](#u-ctl-1) How long does an Instant's wait of 1 (shown "50 ms") take after a snapshot change and after a preset load?
- [U-SNAP-1](#u-snap-1) Does the tempo leave "External" 0.5 to 1 s after MIDI clock stops without FC?
- [U-PNL-2](#u-pnl-2) How bright does each PWM value look?
- [U-PNL-3](#u-pnl-3) Is the blink pass time 0.9 ms? (as U-FS-1, U-UI-3)
- [U-PNL-5](#u-pnl-5) Is the touch controller an AT42QT2120?
- [U-PNL-6](#u-pnl-6) What is the panel MCU's exact part number?
- [U-FONT-1](#u-font-1) Does the LCD show `0xffff` (bit 15 set) differently from `0x7fff`?
- [U-PER-2](#u-per-2) How does a Powercab apply its role (does the second of two cabs play only the right channel)?
- [U-PER-4](#u-per-4) Does a Powercab drop a remotely written master volume at a link change?
- [U-PER-5](#u-per-5) Why does a Powercab drop off the L6 Link?
- [U-PER-6](#u-per-6) What does the trailing 0 of a Flat-mode push mean to the cab?
- [U-PLS-1](#u-pls-1) What does HX Edit do on undo, and does it reload or reselect after librarian 0x07?
- [U-PLS-2](#u-pls-2) What does HX Edit mean by the marketplace record's two words (keys 0x7C / 0x7D)?
- [U-SCR-1](#u-scr-1) What does the unit show on the IR inspector, the Menu, a Multi-source Input block and a delay's Time knob?
- [U-BOOT-2](#u-boot-2) In which order does the Line 6 Updater write the entries?
- [U-BOOT-4](#u-boot-4) Why did an install that stopped before its progress bar leave the unit failing its boot check?

### Offline (34)

- [U-ED-2](#u-ed-2) How do the user-model-default ids (0..0x340) map to the model database's 863 table positions?
- [U-ED-3](#u-ed-3) How many streams does a port take at once?
- [U-STO-2](#u-sto-2) Where did FOCUS11's oversized write end?
- [U-STO-3](#u-sto-3) Is an eMMC sector write atomic on power loss?
- [U-STO-4](#u-sto-4) Will a future official firmware use the unused range?
- [U-STO-6](#u-sto-6) Does the writer's stack ever hold bytes that read as a valid empty header record?
- [U-MSG-2](#u-msg-2) What does DM 0xC74A1 (sub 0x10) do to the glide of primitives 0x2397 / 0x23A8?
- [U-FLOW-2](#u-flow-2) What do splitToLower and joinToLower do inside the DSP?
- [U-DSP-5](#u-dsp-5) What are the idle word's scale and update rate (cost of a spin pass, core clock)?
- [U-DSP-6](#u-dsp-6) Does the NAM kernel tolerate the `0x822` hooks' effects (init writes, PM reset while bypassed, stale DM words after a model swap)?
- [U-DSP-7](#u-dsp-7) Which code calls a node type's teardown hook (record +6), and when?
- [U-DSP-8](#u-dsp-8) Does anything write channel B's user bits after start-up?
- [U-DSP-9](#u-dsp-9) What are the class-level entries that types 0x07 / 0x09 / 0x0A / 0x0B reach for?
- [U-UI-7](#u-ui-7) What is the UI block family id that `0x2808ad58` takes? (as U-FS-2)
- [U-FS-2](#u-fs-2) Which block field is the colour-family id that `0x280be2b0` passes to `0x2808ad58`? (as U-UI-7)
- [U-TUN-1](#u-tun-1) Is the meter unit dBFS?
- [U-PNL-4](#u-pnl-4) Is the board wired as the code implies (reset line, the two handshake pairings)?
- [U-PIC-2](#u-pic-2) What stopped FOCUS11 and FOCUS13 before the update-mode screen?
- [U-FONT-2](#u-font-2) Is the sixth-font recipe complete?
- [U-MDB-1](#u-mdb-1) Does kind bit 0 mean a wire or an empty position?
- [U-MDB-2](#u-mdb-2) What does the class loader's relocation pass (`sw:0017bb1a`) cover?
- [U-MDB-3](#u-mdb-3) What are the shared blocks (member word 19) for?
- [U-PER-1](#u-per-1) What is L6 product 0x18?
- [U-PER-7](#u-per-7) What does the Powercab push `0x280c44fc` do with the source of a write?
- [U-CORE-1](#u-core-1) Which task runs the Variax callbacks `0x2809d358` / `0x2809d884`?
- [U-CORE-2](#u-core-2) What do the four fixed meter-record pairs of `0x2814d634` measure?
- [U-SCR-2](#u-scr-2) Does `0x280a5ee4` read the block descriptor's byte 0 as "has a second model"?
- [U-SCR-3](#u-scr-3) What do the Command Center Action panel's slot bytes +6 / +7 / +8 mean?
- [U-SCR-4](#u-scr-4) Is the gain-reduction meter in dB?
- [U-SCR-5](#u-scr-5) What is in overlay 0's data `0x281854a0` and app init `0x280933bc` beyond their registrations?
- [U-M0-1](#u-m0-1) Which device drives the I2S0 clocks?
- [U-M0-5](#u-m0-5) Which part answers on the ECOM bus at 0x58..0x5F?
- [U-BOOT-1](#u-boot-1) What does the bootloader itself check, and in what order?
- [U-BOOT-3](#u-boot-3) What do the information reply's three flags and the select reply's key 4 mean?

## Tier 1: open questions

### memory

#### U-MEM-1

**Can a loader inside our own firmware copy a whole new main program into RAM and jump to it?** **Blocks:** running
whole test builds without an install. **Check:** unit, needs a build. **Note:** [memory.md, Running a build from
RAM](memory.md#running-a-build-from-ram).

The text stays in the note: [memory.md, Running a build from RAM ("Not tried")](memory.md#running-a-build-from-ram).

### global_settings

#### U-GS-1

**Does HX Edit's own Globals backup file keep the spare IDs' values?** **Blocks:** features that keep their options in
spare IDs and expect an HX Edit backup to carry them. **Check:** unit, watch or listen. **Note:** [global_settings.md,
Key facts](global_settings.md#key-facts).

- Whether HX Edit's own Globals backup file keeps the spare IDs' values (the firmware sends and restores them): an
  HX Edit backup and restore with a spare ID set.

### editor_protocol

#### U-ED-1

**What does HX Edit send for split / merge drags, a setlist import, a connect, favourites and user-model defaults, and
is the 31-character IR name cut its own?** **Blocks:** host tools that act like HX Edit, and features that must work
next to it. **Check:** unit, watch or listen. **Note:** [editor_protocol.md, Command
groups](editor_protocol.md#command-groups).

- An HX Edit USB capture would settle what the firmware cannot show: when HX Edit sends 0x2E / 0x2F (drag a split
  and a merge), 0x66, 0x67 / 0x68 and 0x0E (a setlist import, a connect); whether it sends 0x22, 0x1B, 0x4B, 0x53 /
  0x54 and 0x79, and with what; which favourite commands it uses and what it puts in 0x72's key 0x44; whether
  0x6D-0x6F are its user-model-default commands; and whether the 31-character IR name cut is its own (rename an IR
  with a long name).

#### U-ED-2

**How do the user-model-default ids (0..0x340) map to the model database's 863 table positions?** **Blocks:** tools that
read or write user model defaults; adding models. **Check:** offline. **Note:** [editor_protocol.md, Command
groups](editor_protocol.md#command-groups).

- How the user-model-default ids (0..0x340) map to the model database's 863 table positions (model_db.md, ui.md):
  reading the id lookups the store set-up uses (`0x2813e7ac`, `0x281380f4`) would settle it.

#### U-ED-3

**How many streams does a port take at once?** **Blocks:** host tools that keep the editor, notify and identity streams
open together. **Check:** offline. **Note:** [editor_protocol.md, Key facts](editor_protocol.md#key-facts).

**How many streams a port takes at once.** [verified on a unit] A SYN selecting service 5 (identity) on port 0xEF, sent
while two other streams were open on that port, got no reply within 4 s. Where the stream layer keeps its streams, and
whether it limits them per port, was not read. Offline: read how port 0xEF's stream layer (`0x2810b24c`) accepts a SYN;
then, on a unit, open streams one at a time and note the first SYN that goes unanswered.

### storage

#### U-STO-1

**What are the extra preset files 1024 and 1025 for?** **Blocks:** using those files for feature data; setlist tools.
**Check:** unit, read-only. **Note:** [storage.md, What the stores hold](storage.md#what-the-stores-hold).

- What the two extra preset files (1024 and 1025) are for. No stock code computes these indexes, and both read
  back empty on one unit [verified on a unit: read-only query, FINDINGS 2026-12-01]. Unit check: select each
  setlist in turn on the unit and read `0x281e9128`, 0x1200 bytes (128 entries of 0x24 bytes); the u32 at +0 of
  each entry is that slot's file index. A value 0x400 or 0x401 shows a slot using file 1024 or 1025; none in all 8
  setlists means they are unused spares.

#### U-STO-2

**Where did FOCUS11's oversized write end?** **Blocks:** nothing current: it explains the loss of slot 119. **Check:**
offline. **Note:** [storage.md, What the stores hold](storage.md#what-the-stores-hold).

- Where FOCUS11's write ended: the arithmetic puts the end inside slot 118 (1-based), but the loss reached slot
  119. The exact end sector of that install's Entry 9 write (a record of the install, not in the firmware) would
  settle it.

#### U-STO-3

**Is an eMMC sector write atomic on power loss?** **Blocks:** the power-cut safety of every store, the repair fix
included. **Check:** offline. **Note:** [storage.md, The power-cut fault in the repair
path](storage.md#the-power-cut-fault-in-the-repair-path).

- Whether an eMMC sector write is atomic on power loss (a slot's first sector holds both headers and copy 0's
  start): the eMMC's datasheet. The emulation cut only between whole sectors.

#### U-STO-4

**Will a future official firmware use the unused range?** **Blocks:** a feature store in sectors 0x3b7607..0x3fffff.
**Check:** offline. **Note:** [storage.md, Key facts](storage.md#key-facts).

- Whether a future official firmware uses the unused range: only that firmware's store set-up calls can tell.

#### U-STO-5

**Do the repair fix and a store in the unused range work on real hardware?** **Blocks:** the repair fix; a NAM store or
any feature store in the unused range. **Check:** unit, needs a build. **Note:** [storage.md, The power-cut fault in the
repair path](storage.md#the-power-cut-fault-in-the-repair-path).

- The repair fix, and a store added in the unused range, on real hardware: a scratch store there (write file 3
  into copy 0, cut the power before close, reopen) would show the stock fault and then the fix without touching
  user data. This needs a write test, outside read-only checks.

#### U-STO-6

**Does the writer's stack ever hold bytes that read as a valid empty header record?** **Blocks:** how often the
power-cut fault can empty a file. **Check:** offline. **Note:** [storage.md, The power-cut fault in the repair
path](storage.md#the-power-cut-fault-in-the-repair-path).

The text stays in the note: [storage.md, The power-cut fault in the repair path ("A smaller
case")](storage.md#the-power-cut-fault-in-the-repair-path).

### dsp_messages

#### U-MSG-1

**What do subs 0x0F and 0x12 sound like during a preset change?** **Blocks:** click-free preset and model changes;
features that raise sub 0x0F. **Check:** unit, watch or listen. **Note:** [dsp_messages.md, Type 0x21
sub-commands](dsp_messages.md#type-0x21-sub-commands).

1. The audible effect of subs `0x0F` and `0x12` (`DM 0xC74A0` / `0xC74A2`) during a preset change: a listening test
   with an audio capture across a preset change; not a memory read.

#### U-MSG-2

**What does DM 0xC74A1 (sub 0x10) do to the glide of primitives 0x2397 / 0x23A8?** **Blocks:** tempo-change features
with Tap Tempo Pitch. **Check:** offline. **Note:** [dsp_messages.md, Type 0x21
sub-commands](dsp_messages.md#type-0x21-sub-commands).

2. What `DM 0xC74A1` (sub `0x10`) does to the glide of primitives `0x2397` / `0x23A8` beyond keeping the step's sign:
   a decode of the rest of the ramp kernel around `sw:00127699` (only `sw:0012764e..sw:001276c0` is read), then a
   listening test of a tempo change with Tap Tempo Pitch set to Transparent and to its other value.

### dsp_flow

#### U-FLOW-1

**Are records 14 and 15 and the looper record used as the allocator says, and what is a split preset's flow state on a
unit?** **Blocks:** features that place amps or dual cabs, or rely on the record allocator and the routing state.
**Check:** unit, read-only. **Note:** [dsp_flow.md, Key facts](dsp_flow.md#key-facts).

1. Records 14 and 15 and the looper record in use, and a split preset's state on a unit (read-only). Select a stock
   preset with blocks on path 1B, a looper, two amps and a legacy dual cab (type `0x10`) on path 1, so that all three
   big records are needed. Read SDRAM `0x284c0000`, `0xB8000` bytes, as for the live cross-check, and decode DSP 0's
   flow (appDsp's first word, appDsp = core+`0x505C`):
   - state byte flow+`0x001` (expect 1) and the sizes +`0xAB8` / +`0xAC0` / +`0xABC` (pre = the split column);
   - lower-row entries +`0x9E4` + 4 + i x `0x14`; records 13..15 at +`0x8C54` / +`0x9648` / +`0xA03C` (+`0x24`
     bit 0 set, +`0x28` the types `0x11`, `0x11`, `0x10` in some order); the looper record +`0xAA30` (+`0x24` bit 0,
     +`0x28` = `0x16`);
   - splitToLower +`0x69C` and joinToLower +`0x7F4` (expect 1 / 1); inputSelect.1 +`0x17D` and outputSelect.1
     +`0x41D` (expect 0 in state 1);
   - the amp-type list +`0x16848..` and its count +`0x1685C` (expect 2).
   State 1 with 1 / 1 confirms the routing-state section; the three big records used confirm the allocator; an
   amp-type block in a record 0..12 would contradict it.

#### U-FLOW-2

**What do splitToLower and joinToLower do inside the DSP?** **Blocks:** features that change split / join routing.
**Check:** offline. **Note:** [dsp_flow.md, Routing state, split and join](dsp_flow.md#routing-state-split-and-join).

2. What splitToLower and joinToLower do on the DSP (read from their names). Root parameters reach the graph through
   the root's parameter map, either as a condition bit that switches members on and off or as a member's own
   parameter ([dsp_core.md](dsp_core.md)). Which of the two these use, and which members they switch, settles it: a
   read of the root class's parameter map and member conditions in Entry 2.

### dsp_core

#### U-DSP-1

**Is `DM 0x2F4202..0x2FFFFF` unused on both DSPs under a heavy preset, after a power cycle and across preset changes?**
**Blocks:** a dedicated DSP region for NAM captures or other feature data. **Check:** unit, read-only. **Note:**
[dsp_core.md, DSP SDRAM map](dsp_core.md#dsp-sdram-map).

1. **Is `0x2F4202..0x2FFFFF` free?** On the unit, read-only, on both DSPs on stock 3.80: read `DM 0x2F4202` for
   `0xBDFE` words (a) right after a power cycle, (b) with a heavy preset loaded and audio running, (c) again a minute
   later, and once more after a preset change. Same contents in (b), (c) and after the change = free (power-on
   contents may be non-zero, that is fine); any words that change = in use: note their addresses.

#### U-DSP-2

**How large is the DSP SDRAM, and is `0x135DF30..0x21FFFFF` free?** **Blocks:** more DSP memory for feature data.
**Check:** unit, read-only. **Note:** [dsp_core.md, DSP SDRAM map](dsp_core.md#dsp-sdram-map).

2. **SDRAM above `0x135DF30`.** On the unit, read-only: read 16 words at `DM 0x200000` (the registry, known) and 16 at
   `DM 0x2200000`. Equal = a 128 MB part whose addresses wrap at `0x2200000`: the top is `0x21FFFFF` and
   `0x135DF30..0x21FFFFF` is a candidate; then read `0x135DF30` and `0x2000000` for `0x100` words each, twice across a
   preset change (unchanged = unused). Different = a larger part. On the host instead: decode DDR2CTL0's row / column
   / bank fields with the ADSP-2146x hardware reference, or read the memory chip's part number.

#### U-DSP-3

**Does DSP 1, and not DSP 0, read `DM 0xC7360` = 1?** **Blocks:** features aimed at the Variax DSP or at the
digital-output / L6 Link DSP. **Check:** unit, read-only. **Note:** [dsp_core.md, Key facts](dsp_core.md#key-facts).

3. **Confirm which DSP has `DM 0xC7360` = 1.** On the unit, read-only: read `DM 0xC7360` (1 word) on each DSP.
   Expected: DSP 0 reads 0, DSP 1 reads 1. The other way round = the reading from the ARM's port routing is wrong and
   the roles under "Which DSP is which" swap. On the DSP that reads 1 also read `DM 0xC736D` and `DM 0xC736E` and
   compare them with the digital-output format and rate in Global Settings (0 = S/PDIF consumer, 1 = AES
   professional).

#### U-DSP-4

**Does the sound keep going while the host link is stalled?** **Blocks:** understanding and fixing the editor-write
stall; features that send large DSP messages. **Check:** unit, read-only. **Note:** [dsp_core.md, The host
link](dsp_core.md#the-host-link).

4. **Does a host-link stall keep the sound going?** On the unit, read-only, during a stall: read `DM 0xC7EA1` twice
   about a second apart (rising by about 3,000 = blocks are being processed) and `DM 0xC74A2` and `DM 0xC74C4` (both
   non-zero = the renderer is being called); listening at the same time tells whether it is heard.

#### U-DSP-5

**What are the idle word's scale and update rate (cost of a spin pass, core clock)?** **Blocks:** a DSP load meter built
on `DM 0xC3B9B`. **Check:** offline. **Note:** [dsp_core.md, The idle word DM
0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b).

5. **Idle word scale and update rate:** the cost of one spin pass (6 cycles inferred) and the core clock (450 MHz
   inferred) need the ADSP-2146x programming reference (branch costs, PLL and DDR2 refresh fields) and the board's
   CLKIN frequency.

#### U-DSP-6

**Does the NAM kernel tolerate the `0x822` hooks' effects (init writes, PM reset while bypassed, stale DM words after a
model swap)?** **Blocks:** NAM block correctness. **Check:** offline. **Note:** [dsp_core.md, Class hook
functions](dsp_core.md#class-hook-functions).

6. **NAM kernel and the `0x822` hooks:** whether the kernel tolerates its init's DM[3] / DM[4] writes, the PM[3..12]
   reset while bypassed and stale words above DM `0x90` after a model swap (reading says yes): the repo's kernel test
   (KernelCheck) with those three effects added.

#### U-DSP-7

**Which code calls a node type's teardown hook (record +6), and when?** **Blocks:** features that add parameter-map node
types or rely on teardown at a class reload. **Check:** offline. **Note:** [dsp_core.md, Class registry and the
parameter map](dsp_core.md#class-registry-and-the-parameter-map).

7. **Node-type teardown (record +6):** which code calls it and when (class reload, slot rebuild); only the hook of
   types `0x16` / `0x17` (`sw:0061b312`) was read. A read of the callers of the 23 hooks settles it.

#### U-DSP-8

**Does anything write channel B's user bits after start-up?** **Blocks:** using channel B of the L6 Link user bits for
more link data. **Check:** offline. **Note:** [dsp_core.md, Digital output (S/PDIF /
AES3)](dsp_core.md#digital-output-spdif--aes3).

8. **Channel B's user bits:** whether anything writes the second user-bit ring (`DM 0xC738B`, buffer `DM 0x21CD00`)
   after start-up. One reading has it as a ring with its own writer semaphore (`DM 0xC7390`); another found it filled
   once at start-up by `sw:0060a1f2` with a fixed 6-word pattern and no later writer. A search for writes through the
   `DM 0xC738B` descriptor settles it; on the unit, read-only, read `DM 0x21CD00` (6 words) twice across an L6 Link
   session (unchanged = fixed pattern).

#### U-DSP-9

**What are the class-level entries that types 0x07 / 0x09 / 0x0A / 0x0B reach for?** **Blocks:** passing data to a
kernel through these types instead of a new sub-command. **Check:** offline. **Note:** [dsp_core.md, Types the ARM never
sends](dsp_core.md#types-the-arm-never-sends).

The text stays in the note: [dsp_core.md, Types the ARM never sends](dsp_core.md#types-the-arm-never-sends).

#### U-DSP-10

**Is DSP 1's link port 1 wired to DSP 0's link port 0, so audio could go from DSP 1 back to DSP 0?** **Blocks:** any
feature that runs work on DSP 1 for a block in path 1 (for example a heavy NAM block on path 1 computed on DSP 1).
**Check:** unit, read-only. **Note:** [dsp_core.md](dsp_core.md).

10. Both DSPs run the same link driver: link port 1 transmits and link port 0 receives, whatever the role
    [verified offline]. DSP 0 sends one 0x404-word audio frame per block on its link port 1 (64 mono channels of 16
    samples; DSP 0 uses channels 0..43) and DSP 1 renders from it [verified offline]. On DSP 0 the link port 0 receive
    is armed, and its receive buffer (`DM 0xC549E`) held a message frame (type 2) in a live read [verified on a unit,
    read-only]. That DSP 1's link port 1 is the sender, i.e. that the two DSPs form a ring, is [inferred]: nothing else
    fills that buffer. Stock sends only messages in that direction, never audio, and DSP 0 has no audio receive ring
    (`DM 0xC508C` = 0), so a stock DSP 0 must never be sent an audio (type 1) frame. Read-only check: on DSP 1, read
    `DM 0xC7493..0xC7498` (link callbacks, expected `0x177AAC`, `0x177A68`, ...), `DM 0xC508C` and `DM 0xC508E` (expected
    `0xC4884` and 0) and `DM 0xC4651..0xC4652` (expected own address `0x200`); on DSP 0, read `DM 0xC549E..0xC54AE`
    twice a moment apart while messages flow (a change confirms traffic arriving).

### ui

#### U-UI-1

**Which jack are detect codes 0 and 1?** **Blocks:** features that react to the mic input jack. **Check:** unit,
read-only. **Note:** [ui.md, Input](ui.md#input).

1. **Detect codes 0 and 1** (unit). Read the u32 at `0x28175a90` (4 bytes, read-only) with and without an XLR cable
   in the mic input: a bit that flips names it. If neither does, codes 0 and 1 are not wired to a jack.

#### U-UI-2

**Do FS1..FS12 give touch codes 0x14..0x1f in order? (same check as U-PNL-1)** **Blocks:** features that react to
touching a switch cap. **Check:** unit, read-only. **Note:** [ui.md, Input](ui.md#input).

2. **The touch codes** (unit; needs a read of bank-1 RAM). Read the panel receive state at `0x100805a0` (`0x18`
   bytes: buffer, size, write index at `+0x10`) and the ring at `0x10080330` (`0x200` bytes) right after lightly
   touching each footswitch cap: each panel message is 16 bytes ending in `{class, code, 0, 0, s32 value}`, the
   newest just before the write index; FS1..FS12 should give `0x14..0x1f` in order.

#### U-UI-3

**Is a ring's blink period in modes 6 and 10 about 0.9 x or 1.0 x its word? (as U-FS-1, U-PNL-3)** **Blocks:**
tempo-locked LED blinking. **Check:** unit, watch or listen. **Note:** [ui.md, Panel MCU: LED rings and scribble
strips](ui.md#panel-mcu-led-rings-and-scribble-strips).

3. **The blink period in modes 6 and 10** (unit, camera): film a blinking ring and compare the period with its word
   (about 0.9 x word or 1.0 x word); the check is in [panel.md](panel.md).

#### U-UI-4

**Do the untested recipes (browser hiding, new editing screen, the grid wrapper, the knob-step advice) work in a
build?** **Blocks:** model-browser filters, new editing screens, home-grid features, knob-step changes. **Check:** unit,
needs a build. **Note:** [ui.md, Repaints and recipes](ui.md#repaints-and-recipes).

4. **The untested recipes** (build): the browser hiding in the hook at `0x2814baea` and the new editing screen are
   [inferred] design advice; the wrapping of `0x280d1e7c` and the knob-step advice rest on code reads but have not
   been built either. A build on a unit settles each.

#### U-UI-5

**Does Preset Spillover keep the old preset's tails?** **Blocks:** features that rely on the spillover path flip.
**Check:** unit, watch or listen. **Note:** [ui.md, The signal-flow (home) screen](ui.md#the-signal-flow-home-screen).

5. **Whether Preset Spillover keeps the old preset's tails** (unit, listen only): turn Preset Spillover on, play
   through a preset with a long delay or reverb tail, change preset while it rings. The tail still sounding confirms
   the [inferred] purpose of the path flip.

#### U-UI-6

**Which MIDI clock port is DIN and which USB?** **Blocks:** MIDI clock features that pick a port. **Check:** unit,
read-only. **Note:** [ui.md, Other screens](ui.md#other-screens).

6. **Which clock port is DIN and which USB** (unit + host, read-only): while a computer sends MIDI clock over USB
   only, read the two tracker state words (4 bytes each) at `0x28195678` (port 0) and `0x281958a0` (port 1). The
   one reading `0x28111565` (running) is the USB port; port 0 running confirms port 0 = USB.

#### U-UI-7

**What is the UI block family id that `0x2808ad58` takes? (as U-FS-2)** **Blocks:** colouring rings or icons by block
family. **Check:** offline. **Note:** [ui.md, Panel MCU: LED rings and scribble
strips](ui.md#panel-mcu-led-rings-and-scribble-strips).

7. **What the UI block family id of `0x2808ad58` is** (open): find the core or record field its callers pass (the
   stomp footswitch code and the performance view) and how it maps to the browser category.

### footswitches

#### U-FS-1

**Is a blinking ring's period about 0.9 x or 1.0 x its word? (as U-PNL-3, U-UI-3)** **Blocks:** tempo-locked LED
blinking. **Check:** unit, watch or listen. **Note:** [footswitches.md, Painting](footswitches.md#painting).

- **Ring blink period** (code 6 / 10: nominally word ms, about 0.9 x word ms by the panel firmware's 900 us pass plus
  the work for 12 rings, [inferred]). Unit check, read-only: assign a looper block to a stomp switch and put the
  looper into overdub (looper state 3) so `0x280b41cc` blinks its ring. Read 12 bytes at `0x281751c0 + 0xc*fs`:
  expect +1 = 0x06 and the u32 at +4 = 0x14d (333). Film the ring for 10 s and count the blinks. A period of about
  300 ms means the 0.9 factor holds; about 333 ms means one pass takes about 1 ms and the period equals the word;
  anything else gives the factor directly (period / 333).

#### U-FS-2

**Which block field is the colour-family id that `0x280be2b0` passes to `0x2808ad58`? (as U-UI-7)** **Blocks:**
colouring rings or icons by block family. **Check:** offline. **Note:** [footswitches.md,
Painting](footswitches.md#painting).

- **Which block field is the colour-family id** that `0x280be2b0` passes to `0x2808ad58`. Offline: follow that
  argument back to the block record or model field it is read from, and list the value per block type.

### controllers

#### U-CTL-1

**How long does an Instant's wait of 1 (shown "50 ms") take after a snapshot change and after a preset load?**
**Blocks:** Command Center features that time their messages. **Check:** unit, watch or listen. **Note:**
[controllers.md, Command Center](controllers.md#command-center).

- **Instant wait after a snapshot change** (host): fire an Instant with wait 1 (shown "50 ms") after a snapshot
  change and after a preset load, and time the MIDI out on a PC: about 5 ms and 50 ms confirm the read.

### midi

#### U-MIDI-1

**Does the unit answer a Universal Identity Request over USB?** **Blocks:** host tools that find the Floor by its MIDI
identity. **Check:** unit, read-only. **Note:** [midi.md, Input](midi.md#input).

- **Identity reply on a unit.** The code always answers on USB, but a 2026-11-06 automated test saw no reply over
  USB. Settle from a PC: with HX Edit closed (no editor session), send exactly F0 7E 7F 06 01 F7 over USB and
  expect the 17-byte reply on USB.

### snapshots

#### U-SNAP-1

**Does the tempo leave "External" 0.5 to 1 s after MIDI clock stops without FC?** **Blocks:** features that follow MIDI
clock or react to its loss. **Check:** unit, watch or listen. **Note:** [snapshots.md, Tempo](snapshots.md#tempo).

- The clock-lost path on a unit: with Receive MIDI Clock on and a clock running from a PC, stop sending F8 without
  sending FC; the tempo inspector should leave "External" after about 0.5 to 1 s (list 2). Sending FC instead
  should do the same at once (list 1). A different timing means the tracker's 500 ms check works otherwise than
  the code reading.

### tuner_meters

#### U-TUN-1

**Is the meter unit dBFS?** **Blocks:** meter displays with labelled scales. **Check:** offline. **Note:**
[tuner_meters.md, I/O level meters](tuner_meters.md#io-level-meters).

- **The meter unit** (host): the levels look like dBFS ([inferred], above). Settle with Line 6 documentation, or in
  HX Edit by comparing a known test tone's level with the value read at +0x5c.

### panel

Applies to every check in this area:

Before any unit check, read `0x10080530` (4 bytes): `0x03150161` is the panel image this note describes; any other
value is a different panel image and the panel-side facts need re-checking. [verified on a unit: the unit these
notes were checked on reads `0x03150161`]

#### U-PNL-1

**Do FS1..FS12 give touch codes 0x14..0x1f, and the preset knob press code 18? (as U-UI-2)** **Blocks:** features that
react to touching a switch cap. **Check:** unit, read-only. **Note:** [panel.md, Inputs](panel.md#inputs).

- **Touch codes on the Floor.** Read the main's UART0 receive state `0x100805a0` (0x18 bytes: +0 buffer, +4 size,
  +0x10 write index, +0x14 read index), then the ring `0x10080330` (0x200 bytes), right after lightly touching one
  footswitch cap without pressing. Each panel message is 16 bytes: the header {8, 1}, then {class, code, 0, 0, s32
  value}; the newest ends just before the write index (wrapping at 0x200). FS1..FS12 should give codes 0x14..0x1f,
  and pressing the preset knob code 18.

#### U-PNL-2

**How bright does each PWM value look?** **Blocks:** dim or graded LED looks. **Check:** unit, watch or listen.
**Note:** [panel.md, LED rings (type 3)](panel.md#led-rings-type-3).

- **LED brightness curve.** How bright each PWM value looks (one pulse of 0..3.97 us per 2.16 ms phase). A scope on
  a PWM1 output, or a camera on rings whose colour is read from `0x281751c0 + 0xc*ring` (bytes +8..+0xa), settles it.

#### U-PNL-3

**Is the blink pass time 0.9 ms? (as U-FS-1, U-UI-3)** **Blocks:** tempo-locked LED blinking. **Check:** unit, watch or
listen. **Note:** [panel.md, LED rings (type 3)](panel.md#led-rings-type-3).

- **Blink pass time.** The 0.9 ms per pass is an estimate from the code. Film a ring in mode 6 with word 333 (record
  byte +1 = 6, word +4 = `0x14d`) and count the flashes: about 3.3 Hz confirms the estimate, 3.0 Hz means a pass of
  1 ms.

#### U-PNL-4

**Is the board wired as the code implies (reset line, the two handshake pairings)?** **Blocks:** resetting or reflashing
the panel from the main program. **Check:** offline. **Note:** [panel.md, Chip and image](panel.md#chip-and-image).

- **Board wiring.** The reset line and the two handshake pairings above are inferred from code on both sides; the
  board schematic or a continuity check settles them.

#### U-PNL-5

**Is the touch controller an AT42QT2120?** **Blocks:** changing touch settings. **Check:** unit, watch or listen.
**Note:** [panel.md, Inputs](panel.md#inputs).

- **Touch controller part.** Read the chip marking to confirm the AT42QT2120.

#### U-PNL-6

**What is the panel MCU's exact part number?** **Blocks:** changes to the panel image. **Check:** unit, watch or listen.
**Note:** [panel.md, Chip and image](panel.md#chip-and-image).

- **Exact part number.** Read the part ID through ISP, or the PCB marking.

### pictures

#### U-PIC-1

**Can partition 9's size word be raised to 0x8000 (16 MiB)?** **Blocks:** picture sets larger than 12 MiB; a larger
Entry 8. **Check:** unit, needs a build. **Note:** [pictures.md, Capacity](pictures.md#capacity).

1. Raising partition 9's size word (`0x28116198`, `0x6000`) to `0x8000` (16 MiB, still inside the pixel window and
   before partition 6's header `0x1cfbc`). The program supports it [verified offline]: the updater set-up and the boot
   check are the only users of the size found, and the boot check would pass. Settle with a unit build carrying the
   raised size and an Entry 9 between 12 and 16 MiB whose last item is drawn: it should boot without the update-mode
   screen and draw that item. What the bootloader's own updater does with the bigger entry is outside the program
   (host). Past 16 MiB, each draw of an item beyond the window would re-read a 16 MiB window from the eMMC, so the
   window would have to move too (it cannot grow in place: the font tables follow it). Partition 8 could grow up to
   `0x192` sectors (to partition 9's header); no constant in the code points into that range; the same kind of unit
   build settles it.

#### U-PIC-2

**What stopped FOCUS11 and FOCUS13 before the update-mode screen?** **Blocks:** oversized Entry 9 builds; knowing the
bootloader's entry checks. **Check:** offline. **Note:** [pictures.md, Capacity](pictures.md#capacity).

2. What stopped FOCUS11 and FOCUS13 before the main program reached the update-mode screen (host). No main-program
   step that depends on Entry 9's length was found, so the answer is most likely in the bootloader's checks of the
   entries. The
   bootloader is not in the update file ([update_and_boot.md](update_and_boot.md)): a copy of its image settles it;
   the unit build of open question 1 (raised size word, Entry 9 between 12 and 16 MiB) shows whether those checks
   follow the partition size.

#### U-PIC-3

**Is growing Entry 8's record table in place all a stock widget needs?** **Blocks:** new pictures shown by stock
widgets. **Check:** unit, needs a build. **Note:** [pictures.md, Adding pictures](pictures.md#adding-pictures).

3. Whether growing Entry 8's record table in place (Adding pictures) is all a stock widget needs. A unit build that
   adds a few records after record 722, moves the font tables and shows one new record through `0x2808e604` (for
   example by repointing a stock call's index) settles it: the picture should draw and the fonts stay intact.

### fonts

#### U-FONT-1

**Does the LCD show `0xffff` (bit 15 set) differently from `0x7fff`?** **Blocks:** exact text colours only (at most 1/64
of full brightness). **Check:** unit, watch or listen. **Note:** [fonts.md, Glyph format](fonts.md#glyph-format).

1. Whether the LCD shows `0xffff` (bit 15 set) differently from `0x7fff`. The difference is at most 1/64 of full
   brightness and exists only if the intensity data lines are wired (see Glyph format). The board schematic, or a
   photo of white text in font 4 next to white text in font 3 on a unit, settles it.

#### U-FONT-2

**Is the sixth-font recipe complete?** **Blocks:** adding a sixth font. **Check:** offline. **Note:** [fonts.md, Adding
glyphs](fonts.md#adding-glyphs).

2. Whether the sixth-font recipe is complete. Emulate graphics init and a draw in font 5 with the four changes, or
   build it for a unit and draw a test string in font 5 from a feature: the text should appear and fonts 0..4 stay
   as before.

### preset_format

No open questions. The section [Unknown keys, unknown models and over-budget
paths](preset_format.md#unknown-keys-unknown-models-and-over-budget-paths-stock-380) describes verified stock behaviour
for content the firmware does not know; it is a set of rules, not an open question.

### model_db

#### U-MDB-1

**Does kind bit 0 mean a wire or an empty position?** **Blocks:** Blob 0 edits when adding models. **Check:** offline.
**Note:** [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library).

1. **Kind bit 0 and the empty positions.** One reading of the member build names kind bit 0 "empty position"; the
   reading used above has bit 0 = wire (3,145 class-0 records with as many inputs as outputs) and the empty
   positions as kind 0, class 0. Offline check: read word 4 of root `0x600000`'s member records 28..35 in Blob 0
   (0 = the reading above; 1 = empty positions carry bit 0, and the wire routine then also serves them until bound).

#### U-MDB-2

**What does the class loader's relocation pass (`sw:0017bb1a`) cover?** **Blocks:** model blobs that need relocations.
**Check:** offline. **Note:** [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library).

2. **The class loader past the format check:** what `sw:0017bb1a`'s relocation pass covers (the model blob's
   relocation list and extra path pairs); only its initial-value loop is read. A full read of `sw:0017bb1a`.

#### U-MDB-3

**What are the shared blocks (member word 19) for?** **Blocks:** models that use shared feedback or delay memory.
**Check:** offline. **Note:** [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library).

3. **What the shared blocks are for** (member word 19): the layout is read; that the paired classes use them as
   shared feedback and delay memory is inferred from one user (the init of class `0x2715`, `sw:0060d59b`). A read of
   the other users' init and process routines settles it.

### peripherals

#### U-PER-1

**What is L6 product 0x18?** **Blocks:** support for that product. **Check:** offline. **Note:** [peripherals.md,
Product 0x18 over L6 Link](peripherals.md#product-0x18-over-l6-link).

1. What L6 product `0x18` is. The firmware never names it; a Line 6 product-id list or such a unit would settle it.

#### U-PER-2

**How does a Powercab apply its role (does the second of two cabs play only the right channel)?** **Blocks:** stereo
Powercab features. **Check:** unit, watch or listen. **Note:** [peripherals.md, Powercab Plus over L6
Link](peripherals.md#powercab-plus-over-l6-link).

2. How a Powercab applies its role (host). The Floor's side is above and seen on a unit (role 2 to the second of
   two 112 Plus); whether that cab then plays only the right channel is a listening test, or needs the Powercab
   firmware.

#### U-PER-4

**Does a Powercab drop a remotely written master volume at a link change?** **Blocks:** the Powercab master-volume
feature (whether to write levels again after every link change). **Check:** unit, watch or listen. **Note:**
[peripherals.md, Powercab Plus over L6 Link](peripherals.md#powercab-plus-over-l6-link).

**A Powercab's volume after a link change.** [verified on a unit, two 112 Plus] At every link change (a unit leaving or
joining) each linked Powercab sends two master-volume reports (class `01` idx `09`): 0, then its knob position; a cab
that stayed linked sends them too. Heard on a unit, tentative: after one cab was unplugged and plugged back, in one
session the cab that stayed linked was back at its own knob level, and in another the rejoined cab played at its own
knob level (0); in both, a remote write had set a different level before. Listening test: write a level to both cabs
with their knobs elsewhere, unplug and replug one cab, and listen to both.

#### U-PER-5

**Why does a Powercab drop off the L6 Link?** **Blocks:** the reliability of L6 Link features that write to cabs often.
**Check:** unit, watch or listen. **Note:** [peripherals.md, L6 Link](peripherals.md#l6-link).

**A cab dropping off the link.** [verified on a unit, two 112 Plus chained] The second cab of the chain sometimes leaves
the link: the unit count `0x280825b8` falls to 1 and only chain position 1 stays present. Seen a few minutes after that
cab's power cycle, and when its Volume knob was turned quickly back and forth or to an end stop, also while the Floor
sent nothing to either cab. Power cycling the first cab brings the second back without restarting the Floor; the owner
has seen such drops with stock firmware too. The cause (the cabs' own link handling, the second cab's traffic passing
through the first, or cab firmware) is not in the Floor's firmware. Unit check: on a stock image with both cabs linked,
turn the second cab's knob quickly to its end stops and watch whether the unit count drops.

#### U-PER-6

**What does the trailing 0 of a Flat-mode push mean to the cab?** **Blocks:** nothing current; Powercab features that
push Flat mode. **Check:** unit, watch or listen. **Note:** [peripherals.md, Powercab Plus over L6
Link](peripherals.md#powercab-plus-over-l6-link).

**The trailing 0 of the Flat push.** In Flat mode a Mode push writes Flat Voicing (class `02` idx `01`) twice: the
voicing, then 0. [verified on a unit] The cab keeps the voicing: the 0 does not select FRFR on it. What the 0 does on
the cab is not in the Floor's firmware; the Powercab firmware, or the cab's screen after a push with each Flat Voicing
value, settles it.

#### U-PER-7

**What does the Powercab push `0x280c44fc` do with the source of a write?** **Blocks:** features that write Powercab
settings with a chosen source. **Check:** offline. **Note:** [peripherals.md, L6 Link](peripherals.md#l6-link).

The text stays in the note: [peripherals.md, L6 Link ("The source-0x10 rule")](peripherals.md#l6-link).

### helixcore

#### U-CORE-1

**Which task runs the Variax callbacks `0x2809d358` / `0x2809d884`?** **Blocks:** Variax features (their task and the
locks they may take). **Check:** offline. **Note:** [helixcore.md, Which task calls
what](helixcore.md#which-task-calls-what).

- The task that runs the Variax callbacks `0x2809d358` / `0x2809d884` (a MIDI channel of kind 6 on `0x28196dd4`,
  registered at `0x2809e196`): settle by following `0x28110eb0` / `0x28110eec` after `0x2809e1a4` and the MIDI hub's
  +`0x14` list walker to the hub input that feeds that channel.

#### U-CORE-2

**What do the four fixed meter-record pairs of `0x2814d634` measure?** **Blocks:** send and return meter features.
**Check:** offline. **Note:** [helixcore.md, Notices](helixcore.md#notices).

- What the four fixed meter-record pairs of `0x2814d634` measure (category 14 above is [inferred]): settle as
  [tuner_meters.md](tuner_meters.md) says.

### preset_load_save

#### U-PLS-1

**What does HX Edit do on undo, and does it reload or reselect after librarian 0x07?** **Blocks:** host tools that must
avoid stock issue (c). **Check:** unit, watch or listen. **Note:** [preset_load_save.md, Stock issues a feature or
editor should not trigger](preset_load_save.md#stock-issues-a-feature-or-editor-should-not-trigger).

- What HX Edit does on undo, and whether it reloads or reselects after librarian 0x07: a USB capture of HX Edit.

#### U-PLS-2

**What does HX Edit mean by the marketplace record's two words (keys 0x7C / 0x7D)?** **Blocks:** host tools that import
marketplace presets. **Check:** unit, watch or listen. **Note:** [preset_load_save.md,
Saving](preset_load_save.md#saving).

- What HX Edit means by the marketplace record's two words (editor keys 0x7C / 0x7D): a USB capture of HX Edit
  handling a marketplace preset.

#### U-PLS-3

**Does an editor 0x15 write with no change set the "edited" byte, as the code reading says?** **Blocks:** features and
tools that rely on the "edited" flag. **Check:** unit, read-only. **Note:** [preset_load_save.md, The "edited"
flag](preset_load_save.md#the-edited-flag).

- On a unit, the editor 0x15 rule above: with no MIDI clock, save a preset (byte `0x2818da89` reads 0), let HX Edit
  write the edit buffer without changing anything, then read 1 byte at `0x2818da89`: 1 confirms it, 0 means
  something on the path differs from the code reading.

### screens

#### U-SCR-1

**What does the unit show on the IR inspector, the Menu, a Multi-source Input block and a delay's Time knob?**
**Blocks:** screen hooks that change those texts. **Check:** unit, watch or listen. **Note:** [screens.md, Block
inspector (layer 1)](screens.md#block-inspector-layer-1).

1. **What the unit shows** (unit, look only). On an IR block's inspector: the value above the name, the IR name in
   title 2 and the slot knob's value text; on the Menu, an empty knob 4. On an Input block with source Multi:
   Guitar In-Z on knob 4, Guitar Pad on knob 5 and four pages. On a delay, pressing and releasing the Time knob
   switches between a time value and a note value.

#### U-SCR-2

**Does `0x280a5ee4` read the block descriptor's byte 0 as "has a second model"?** **Blocks:** Controller Assign features
on dual blocks. **Check:** offline. **Note:** [screens.md, Controller Assign (layer
11)](screens.md#controller-assign-layer-11).

2. **Controller Assign's dual-block test** (open): that `0x280a5ee4` reads the block descriptor's byte 0 as "has a
   second model". A read of who writes that byte (or a dual block's descriptor in an emulated build) settles it.

#### U-SCR-3

**What do the Command Center Action panel's slot bytes +6 / +7 / +8 mean?** **Blocks:** Command Center screen changes.
**Check:** offline. **Note:** [screens.md, Save, setlist, Command Center and tuner
inspectors](screens.md#save-setlist-command-center-and-tuner-inspectors).

3. **What the Command Center Action panel's slot bytes `+6` / `+7` / `+8` mean** (open): a read of the command
   model's writers of those bytes and of the tests `0x280a16f4` / `0x280a19b0`.

#### U-SCR-4

**Is the gain-reduction meter in dB?** **Blocks:** labelled meter scales. **Check:** offline. **Note:** [screens.md, The
shared 6-knob panel](screens.md#the-shared-6-knob-panel).

4. **The unit of the gain-reduction meter** (host): neither the firmware nor its pictures name it; Line 6's
   documentation or HX Edit's meter shows whether the -18 .. 0 style scales are dB.

#### U-SCR-5

**What is in overlay 0's data `0x281854a0` and app init `0x280933bc` beyond their registrations?** **Blocks:** nothing
known. **Check:** offline. **Note:** [screens.md, Node map](screens.md#node-map).

5. **Not read in full** (open): overlay 0's data `0x281854a0` and app init `0x280933bc` (known here from their
   registrations). Static reads; no other question depends on them.

#### U-SCR-6

**Does the new-editing-screen hook point work in a build?** **Blocks:** new editing screens (feature layers). **Check:**
unit, needs a build. **Note:** [screens.md, Hook points](screens.md#hook-points).

6. **A new editing screen** (build): the hook point above is untested design advice; a build on a unit settles it.

### kernel

#### U-KER-1

**How often are ticks lost?** **Blocks:** features that time with ticks or sleeps; interrupt budgets. **Check:** unit,
read-only. **Note:** [kernel.md, The tick: 10 microseconds](kernel.md#the-tick-10-microseconds).

1. **How often ticks are lost.** Unit, read-only: read the tick `0x10086200` (8 bytes) and TIMER1's count
   `0x40085008` (4 bytes) back to back, wait 60 s, read both again. Lost ticks = (TIMER1 difference, modulo 2^32) /
   10 minus the tick difference. Zero to a few means no loss; a steady shortfall means ticks are lost, at that
   fraction. Repeat with HX Edit connected and while switching presets.

#### U-KER-2

**What is the tick's real CPU share?** **Blocks:** the CPU budget left for features (modelled at 20-24%). **Check:**
unit, needs a build. **Note:** [kernel.md, The tick: 10 microseconds](kernel.md#the-tick-10-microseconds).

2. **The tick's real CPU share.** No read-only measure exists (CYCCNT is stopped, and its sum counts elapsed cycles
   anyway). A test build with time stamps in the idle task or the context switch would settle it against the
   modelled 20-24%.

### m0_usb

#### U-M0-1

**Which device drives the I2S0 clocks?** **Blocks:** more audio channels or other sample rates. **Check:** offline.
**Note:** [m0_usb.md, The USB audio path](m0_usb.md#the-usb-audio-path).

1. **Which device drives the I2S0 clocks** (the DSP's serial port or the codec / FPGA side). The firmware side is
   settled (the LPC is a slave and makes no audio clock); the schematic, a probe on P6_0 / P3_1, or the SHARC's
   serial-port set-up would settle the partner.

#### U-M0-2

**Do USB audio stream restarts cause the short glitches?** **Blocks:** finding the cause of audio clicks. **Check:**
unit, read-only. **Note:** [m0_usb.md, The USB audio path](m0_usb.md#the-usb-audio-path).

2. **Do stream restarts cause the short glitches?** The 2026-11-09 click test (FINDINGS) found two 32-48-sample
   events in two minutes without NAM. Unit, read-only: while audio plays and records over USB, read `0x20006b48`
   (16 bytes: words received u64, words sent u64) and `0x20006b78` (2 bytes: restart pending, streaming) every
   0.5 s for 2-3 minutes. The received count should grow by about 384,000 a second; a fall to a small value is a
   restart. Restarts at the click times mean they cause them; clicks with no restart mean another cause.

#### U-M0-3

**What is the M0's start address?** **Blocks:** M0 code changes (where its vector table must be). **Check:** unit,
read-only. **Note:** [m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos).

3. **The M0's start address.** Unit, read-only: read `0x40043404` (4 bytes). `0x20000000` confirms the default
   map; any other value means the bootloader remaps the M0.

#### U-M0-4

**Is the M0 tick 10 us?** **Blocks:** M0 timing (sleep units, the CPU model). **Check:** unit, read-only. **Note:**
[m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos).

4. **The M0 tick rate.** Unit, read-only: read the M0 tick `0x20006800` (8 bytes) and TIMER1 `0x40085008`
   (4 bytes) back to back, again 60 s later. Tick difference x 10 = TIMER1 difference confirms the 10 us tick and
   the microsecond sleep; a constant factor k between them means the M0's RIT clock differs by k.

#### U-M0-5

**Which part answers on the ECOM bus at 0x58..0x5F?** **Blocks:** features that use the ECOM bus. **Check:** offline.
**Note:** [m0_usb.md, The ECOM bus](m0_usb.md#the-ecom-bus).

5. **The ECOM device.** Which part answers at `0x58..0x5F` on the P2_3 / P2_4 lines needs the board or its
   datasheet.

#### U-M0-6

**How much CPU does the M0 have to spare?** **Blocks:** M0-side features (modelled at 41-44% spare). **Check:** unit,
needs a build. **Note:** [m0_usb.md, What a feature could use](m0_usb.md#what-a-feature-could-use).

6. **The M0's spare CPU.** No read-only measure exists (the M0 has no cycle counter). A test build that counts idle
   loops or toggles a pin around the I2S interrupt would check the modelled 41-44% spare at 8 channels.

#### U-M0-7

**How deep does the M0's interrupt stack go?** **Blocks:** interrupt work a feature adds on the M0. **Check:** unit,
read-only. **Note:** [m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos).

7. **The M0's interrupt-stack (MSP) peak.** Unit, read-only: read `0x2000be00..0x2000c000` (0x200 bytes) during USB
   audio; the first byte from the bottom that is not `0xff` marks the deepest use.

### update_and_boot

#### U-BOOT-1

**What does the bootloader itself check, and in what order?** **Blocks:** knowing exactly what makes a build boot or
fall back; large entries. **Check:** offline. **Note:** [update_and_boot.md, Which copy
runs](update_and_boot.md#which-copy-runs).

1. **The bootloader's own checks and order** (host: needs the bootloader image). The state it starts from is read
   [verified on a unit: read-only eMMC reads of sectors `0x0`, `0x1`, `0x4003`, `0x4004`]: both 16-byte headers carry
   magic `0x56112603` and version `0x03800000`, Entry 1 the stock CRC `0xc2103472` and length `0x171cc0`, Entry 0 the
   installed build's own CRC and length; both `0x34`-byte image headers carry magic `0x230b0c5e`, type 2, their copy's
   size and CRC, the entry point `0x100000e5` and the argument block `0x1008025c` (size `0x20`). That is the starting
   point of the inferred rule, not the rule.

#### U-BOOT-2

**In which order does the Line 6 Updater write the entries?** **Blocks:** recovery after an interrupted install.
**Check:** unit, watch or listen. **Note:** [update_and_boot.md, How an install writes a
partition](update_and_boot.md#how-an-install-writes-a-partition).

2. **The order in which the Line 6 Updater writes the entries** (host side; a USB capture of an install would show
   it).

#### U-BOOT-3

**What do the information reply's three flags and the select reply's key 4 mean?** **Blocks:** host tools that install
builds themselves. **Check:** offline. **Note:** [update_and_boot.md, How an install writes a
partition](update_and_boot.md#how-an-install-writes-a-partition).

3. **What the information reply's three flags and the select reply's key 4 mean** (host: no host program on hand
   reads them; a newer Line 6 host program would be needed). Whether keys 1..3 are timeouts would show in the host
   code that reads the stored values, or in a USB capture of a slow install.

#### U-BOOT-4

**Why did an install that stopped before its progress bar leave the unit failing its boot check?** **Blocks:**
installing test builds safely; recovery. **Check:** unit, watch or listen. **Note:** [update_and_boot.md, A boot
failure](update_and_boot.md#a-boot-failure).

**An install that stopped before writing.** [verified on a unit] One install stopped at its first step: the unit showed
the updater's information-gathering message for about 55 minutes and no progress bar appeared; the Line 6 Updater was
idle and had passed only about 1.3 MB to the unit. After the updater was closed and the unit power-cycled, the unit
reported Boot Failure and entered update mode by itself; an install from that mode ran normally. The same image
installed normally later, after a PC restart and a normal power cycle, and each of its entries passes its checksums. The
step runs in the firmware already installed, so the image's own code did not run. What had been written or blanked by
then, and which header failed the boot check, is not known; a USB capture of an install (U-BOOT-2) would show the
commands sent before the progress bar.

## Tier 2: believed, not confirmed

One line per [inferred] tag in a note's text, grouped by note. The tag and its reasoning stay in the note.

### editor_protocol: inferred

- [editor_protocol.md, Key facts](editor_protocol.md#key-facts): a host that dies without FIN leaves its stream open;
  set HBREQ in the SYN.
- [editor_protocol.md, Key facts](editor_protocol.md#key-facts): the host must keep the notify stream open and read it.
- [editor_protocol.md, Key facts](editor_protocol.md#key-facts): no command handler checks the 0xFF session mode.
- [editor_protocol.md, Command groups](editor_protocol.md#command-groups): user-model-default ids are the ids preset
  files use, not table positions (U-ED-2).

### storage: inferred

- [storage.md, Key facts](storage.md#key-facts): an official update with a new layout could take the unused range over
  (U-STO-4).
- [storage.md, What the stores hold](storage.md#what-the-stores-hold): FOCUS11's write ended inside slot index 117
  (U-STO-2).
- [storage.md, What the stores hold](storage.md#what-the-stores-hold): how user-model-default ids map to the model
  database is open (U-ED-2).
- [storage.md, Boot resets](storage.md#boot-resets): a store in the unused range needs only the set-up call, loaded
  after the reset handler.

### dsp_messages: inferred

- [dsp_messages.md, Type 0x21 sub-commands](dsp_messages.md#type-0x21-sub-commands): `DM 0xC74A0` (sub 0x0F) makes
  kernels cut smoothing and decay; it does not mute (U-MSG-1).
- [dsp_messages.md, The IR path](dsp_messages.md#the-ir-path): what a NAM-load message would need (a new 0x21 sub, a
  destination region, chunking).

### dsp_flow: inferred

- [dsp_flow.md, Key facts](dsp_flow.md#key-facts): clearing a DSP re-sends the root elements' parameters through
  `0x2811829c` (not read in full).
- [dsp_flow.md, Key facts](dsp_flow.md#key-facts): `0x281250d4` removes an amp-type list entry and closes the gap (not
  read in full).
- [dsp_flow.md, Routing state, split and join](dsp_flow.md#routing-state-split-and-join): what splitToLower and
  joinToLower do inside the DSP, from their names (U-FLOW-2).
- [dsp_flow.md, Routing state, split and join](dsp_flow.md#routing-state-split-and-join): removing the last lower block
  on DSP 1 also calls `0x28118eb8` (not read).
- [dsp_flow.md, Moving blocks](dsp_flow.md#moving-blocks): a full row borrows a column from its neighbour (read, not
  emulated).
- [dsp_flow.md, Moving blocks](dsp_flow.md#moving-blocks): re-creating a block on the other DSP runs the normal type and
  cost checks there.
- [dsp_flow.md, Type limits and the cost cap](dsp_flow.md#type-limits-and-the-cost-cap): Table 1's sort `0x28134c84`
  runs at boot.

### dsp_core: inferred

- [dsp_core.md, Key facts](dsp_core.md#key-facts): bit 13 of IOP register `0x1C31`, which picks each DSP's role, reads a
  strap pin.
- [dsp_core.md, Key facts](dsp_core.md#key-facts): DSP 0 reads role 0 and DSP 1 reads 1 (rests on the ARM's port
  routing; U-DSP-3).
- [dsp_core.md, The host link](dsp_core.md#the-host-link): during a host-link stall the frame thread keeps rendering, so
  the sound goes on (U-DSP-4).
- [dsp_core.md, Class hook functions](dsp_core.md#class-hook-functions): the `0x822` hooks' effects on the NAM kernel
  are harmless (U-DSP-6).
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): `DM 0xC3B9B` is the DSP's idle share.
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): the idle word reads 100 with nothing
  else running if a spin pass takes 6 cycles (U-DSP-5).
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): the core clock is 450 MHz from a 25 MHz
  CLKIN (U-DSP-5).
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): the DDR2 clock is 225 MHz, half the
  core clock.
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): the idle word's update rate: one value
  per about 30 million idle cycles.
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): at 450 MHz a 2^31-cycle window is about
  4.8 s.
- [dsp_core.md, The idle word DM 0xC3B9B](dsp_core.md#the-idle-word-dm-0xc3b9b): the -225 reading seen before frames
  broke was a window near the wrap.
- [dsp_core.md, Class registry and the parameter map](dsp_core.md#class-registry-and-the-parameter-map): record +6 is a
  teardown hook in every node-type record (U-DSP-7).
- [dsp_core.md, DSP SDRAM map](dsp_core.md#dsp-sdram-map): the SDRAM part is 128 MB, top `0x21FFFFF` (U-DSP-2).

### ui: inferred

- [ui.md, Panel MCU: LED rings and scribble strips](ui.md#panel-mcu-led-rings-and-scribble-strips): one blink cycle is
  about 0.9 x the word in ms (U-UI-3).
- [ui.md, Panel MCU: LED rings and scribble strips](ui.md#panel-mcu-led-rings-and-scribble-strips): the colour families
  by block category (U-UI-7).
- [ui.md, The signal-flow (home) screen](ui.md#the-signal-flow-home-screen): the spillover path flip keeps the old
  preset's tails sounding (U-UI-5).
- [ui.md, Other screens](ui.md#other-screens): clock port 1 is DIN and port 0 USB (U-UI-6).
- [ui.md, Other screens](ui.md#other-screens): power-on mode 6 is a factory LED-colour test screen.
- [ui.md, Other screens](ui.md#other-screens): the key scan already sees a held switch this early in the boot.
- [ui.md, Other screens](ui.md#other-screens): the model-browser hiding recipe (untested; U-UI-4).
- [ui.md, Repaints and recipes](ui.md#repaints-and-recipes): one record of what was drawn over a view is enough.
- [ui.md, Repaints and recipes](ui.md#repaints-and-recipes): a feature layer's node stored in `0x2818523c` is hidden by
  stock navigation (U-UI-4).

### footswitches: inferred

- [footswitches.md, Painting](footswitches.md#painting): one blink period is about 0.9 x the word in ms (U-FS-1).

### tuner_meters: inferred

- [tuner_meters.md, I/O level meters](tuner_meters.md#io-level-meters): the meter store threshold is 1e-5.
- [tuner_meters.md, I/O level meters](tuner_meters.md#io-level-meters): the above -1.0 flag is a clip indication.
- [tuner_meters.md, I/O level meters](tuner_meters.md#io-level-meters): the meter unit is dB(FS) (U-TUN-1).

### panel: inferred

- [panel.md, Chip and image](panel.md#chip-and-image): the exact part (flash of at least 128 KB, from the updater's
  erase range; U-PNL-6).
- [panel.md, Chip and image](panel.md#chip-and-image): the main program's reset pin reaches the panel's reset (U-PNL-4).
- [panel.md, Chip and image](panel.md#chip-and-image): GPIO7 pin 15 is wired to the panel's ISP-entry pin P2.10
  (U-PNL-4).
- [panel.md, The link](panel.md#the-link): the handshake pairings GPIO7 pin 15 = P2.10 and P3.0 = GPIO6 pin 24
  (U-PNL-4).
- [panel.md, Inputs](panel.md#inputs): code 18 is the preset knob press (U-PNL-1).
- [panel.md, Inputs](panel.md#inputs): the touch controller is an AT42QT2120 (U-PNL-5).
- [panel.md, Inputs](panel.md#inputs): a TAP press gives touch code 31 before contact code 0x2B.
- [panel.md, LED rings (type 3)](panel.md#led-rings-type-3): a blink period is about 0.9 x the word in ms (U-PNL-3).
- [panel.md, Hook points](panel.md#hook-points): the unused panel capacity worth using (suggestions).
- [panel.md, Hook points](panel.md#hook-points): the next performance-view refresh turns the TAP ring back on (advice,
  not tried).

### pictures: inferred

- [pictures.md, Format](pictures.md#format): nothing reads back the stored font-table offset and font count.
- [pictures.md, Capacity](pictures.md#capacity): nothing in the main program depends on Entry 9's length (U-PIC-2).
- [pictures.md, Adding pictures](pictures.md#adding-pictures): the steps that let stock widgets use new records (not
  built; U-PIC-3).

### fonts: inferred

- [fonts.md, Glyph format](fonts.md#glyph-format): bit 15 drives the lowest data bit of each colour, at most 1/64
  brighter (U-FONT-1).
- [fonts.md, Adding glyphs](fonts.md#adding-glyphs): the sixth-font changes are enough (U-FONT-2).

### model_db: inferred

- [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library): member enable conditions other than
  stock's form are not used.
- [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library): the always-enabled empty members
  keep a buffer defined while its source is off.
- [model_db.md, Entry 5: the graph library](model_db.md#entry-5-the-graph-library): shared blocks are shared feedback
  and delay memory (U-MDB-3).

### peripherals: inferred

- [peripherals.md, L6 Link](peripherals.md#l6-link): DSP 1's AES3 stream leaves on the L6 Link XLR.
- [peripherals.md, L6 Link](peripherals.md#l6-link): channel B of the user bits carries a fixed start-up pattern
  (U-DSP-8).
- [peripherals.md, Powercab Plus over L6 Link](peripherals.md#powercab-plus-over-l6-link): Powercab subtypes 1 / 2 match
  Powercab Edit's device ids.
- [peripherals.md, Powercab Plus over L6 Link](peripherals.md#powercab-plus-over-l6-link): the role bytes are
  per-channel masks of the cab's speaker paths.
- [peripherals.md, Product 0x18 over L6 Link](peripherals.md#product-0x18-over-l6-link): neither editor's files name
  product 0x18 (U-PER-1).
- [peripherals.md, Variax](peripherals.md#variax): setting 0x38 is HX Edit's Model Mag Mode.
- [peripherals.md, Variax on DSP 0](peripherals.md#variax-on-dsp-0): DSP 0 is the Variax DSP (U-DSP-3).
- [peripherals.md, Digital audio I/O](peripherals.md#digital-audio-io): which jack carries the digital output is not in
  the firmware.

### helixcore: inferred

- [helixcore.md, Notices](helixcore.md#notices): category 14 notices are the root models' send / return meters
  (U-CORE-2).
- [helixcore.md, The event bus subscriber](helixcore.md#the-event-bus-subscriber): a feature touching the bus-updated UI
  models from a listener should take their mutexes.
- [helixcore.md, Hook points](helixcore.md#hook-points): a change-notice listener slot set with `0x28137ec0` works for a
  feature (not tried).

### screens: inferred

- [screens.md, The shared 6-knob panel](screens.md#the-shared-6-knob-panel): the gain-reduction meter scale is in dB
  (U-SCR-4).
- [screens.md, Controller Assign (layer 11)](screens.md#controller-assign-layer-11): descriptor byte 0 is the "has a
  second model" test (U-SCR-2).
- [screens.md, Save, setlist, Command Center and tuner
  inspectors](screens.md#save-setlist-command-center-and-tuner-inspectors): what the Action panel's three slot bytes
  mean (U-SCR-3).
- [screens.md, Hook points](screens.md#hook-points): a feature node stored in `0x2818523c` is hidden by the next stock
  navigation (U-SCR-6).

### kernel: inferred

- [kernel.md, The tick: 10 microseconds](kernel.md#the-tick-10-microseconds): the tick costs 405-487 cycles, 20-24% of a
  tick (cycle model; U-KER-2).
- [kernel.md, The tick: 10 microseconds](kernel.md#the-tick-10-microseconds): the SPIComm frame handlers are the
  likeliest source of lost ticks (U-KER-1).

### m0_usb: inferred

- [m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos): the M0 starts at `0x20000000` (U-M0-3).
- [m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos): the M0 tick is 10 us and its sleep counts microseconds
  (U-M0-4).
- [m0_usb.md, Start-up and RTOS](m0_usb.md#start-up-and-rtos): the I2S interrupt waits up to about 820 cycles behind a
  USB interrupt (cycle model).
- [m0_usb.md, The USB audio path](m0_usb.md#the-usb-audio-path): the roles of pins P6_0, P3_1, P6_2 and P3_2 (U-M0-1).
- [m0_usb.md, What a feature could use](m0_usb.md#what-a-feature-could-use): 16 channels would make the M0 about 95%
  busy (cycle model).
- [m0_usb.md, What a feature could use](m0_usb.md#what-a-feature-could-use): the M0 has about 41-44% CPU to spare at 8
  channels (cycle model; U-M0-6).

### update_and_boot: inferred

- [update_and_boot.md, Updates and boot: how an install writes a copy, the boot check, Entry 0 and Entry
  1](update_and_boot.md#updates-and-boot-how-an-install-writes-a-copy-the-boot-check-entry-0-and-entry-1): the
  bootloader's own rule (the bootloader is not in the `.hxf`; U-BOOT-1).
- [update_and_boot.md, How an install writes a partition](update_and_boot.md#how-an-install-writes-a-partition): the
  select reply's keys 1-3 are reply timeouts in ms (U-BOOT-3).
- [update_and_boot.md, Which copy runs](update_and_boot.md#which-copy-runs): the likely bootloader rule: Entry 0 when
  valid, otherwise Entry 1 (U-BOOT-1).
- [update_and_boot.md, For builds and recovery](update_and_boot.md#for-builds-and-recovery): after a failed Entry 0
  read-back the next start runs Entry 1 and its update service.
