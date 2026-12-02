# Footswitches: assignments, labels, LED rings, scribble strips

How firmware 3.80.0 keeps the current preset's footswitch setup, what happens when a switch is pressed, touched or
held, how the footswitch modes fill the switches, and how the LED rings and scribble strips are painted. It is
written for a feature that wants to change what a switch shows or does. All addresses are in Entry 0 (the ARM main
program); code is Thumb, so add 1 to call. Switch numbers `fs` are 0..11 for FS1..FS12 and 12 for the EXP toe
switch. Controller assignments driven by a switch and the Command Center have their own note (controllers.md);
snapshot and looper switches are in snapshots.md. What the front-panel MCU does with the ring and strip records is
in [panel.md](panel.md).

## At a glance

A footswitch press in stomp mode:

```mermaid
flowchart TD
    scan["GPIO scan 0x2808b7e0 (10 ms task)"] --> post["ui_postEvent 0x2808b668<br/>class 1, code 0x20+fs, 1 press / 2 release / 5 hold"]
    touch["touch pads (panel MCU)<br/>class 1, codes 0x14..0x1f"] --> post
    midi["MIDI CC 49-59 (key ring, see midi.md)"] --> post
    post --> lis["listener perfV-sw 0x280b7fd8<br/>(context 0x281854a0)"]
    lis --> sw["0x280b7a04(view, fs)<br/>first commits a pending assignment 0x280bfc8c"]
    sw --> tab{"function type of the switch<br/>table 0x28185324"}
    tab -->|"2 stomp"| st["0x280b6320(view, fs)<br/>walks the switch's nodes"]
    tab -->|"other types"| other["tap/tuner, bank, preset, snapshot,<br/>mode, looper"]
    st -->|"node type 1, block"| core["0x281483d0(preset, block, bypassed, 1)"]
    st -->|"node types 2 and 4"| ctl["ctrl_apply 0x280a7950<br/>source fs+6"]
    st -->|"node type 3"| cc["Command Center 0x280b52bc"]
    st --> paint["repaint 0x280b6238, per switch 0x280b41cc"]
    paint --> recs["ring records 0x281751c0<br/>strip records 0x28174a38"]
    recs --> task["panel task 0x28089844<br/>sends dirty records to the panel MCU"]
    task --> mcu["front-panel MCU (panel.md)<br/>message type 3 rings, type 2 strips"]
```

## Key facts

### The model

- **The model.** [verified offline] `fsStompModel` is one global object at `0x281855bc` (0x1880 bytes, getter
  `0x280928d4`). +0 is its core-notice handler (`0x280bfe2c`), +4 a mutex that every accessor takes, +0xc/+0x10 a
  pending-assign callback and context, +0x14 the pending flag, +0x18 the pending block position. It holds the
  **current preset's** setup: it is written into the preset under key 3 by `0x280c145c` (called from the preset
  writer `0x280fba40`) and read back by `0x280c1704`. A preset without that section gets the defaults from
  `0x280bd14c`.
- **Section 3 on load.** [verified offline] `0x280c1704` first clears all 13 switches (posting 0xc10d for each node
  in use), then reads the top-level keys: 7 the EXP toe byte (applied through `0x280b4e44` only when it is not 0), 8
  an array of up to 13 switch arrays, 5 a list of strings. Other keys up to 0x11 are skipped; larger keys fail with
  -3. Each node map: 8 the legacy layout (shifts the keys that follow), 10 the node index `j`, 11 the node itself
  (`0x280c11b8`: key 0 the type, keys 1..9 through its own table, key 0x5e a u16 stored at node +0x10), 12
  momentary (slot +8), 13 label flag (+9), 14 label (17 bytes, +0xa), 15 colour flag (+0x1b), 16 colour index
  (+0x1c); key 9 is an error (-3). Afterwards it removes the looper block's node from any switch that also holds
  other nodes. This matches the writer `0x280c145c` key for key.
- **Switch slots.** [verified offline] Slot `fs` is at `0x281855dc + 0x20*fs` (13 slots): +0 the head of its node
  list, +8 momentary, +9 custom-label flag, +0xa the label (16 characters and a NUL), +0x1b custom-colour flag,
  +0x1c colour index.
- **Assignment nodes.** [verified offline] Each switch has **at most 8** nodes, node `j` at
  `0x2818577c + 0x1c0*fs + 0x38*j`: +0/+4 list links, +8 `j` (8 = free), +9 type, +0xc block position or target,
  +0x10..+0x1c type-specific, +0x20 on, +0x21 R,G,B auto colour, +0x24 name (16 characters and a NUL), +0x35 a
  path-hidden flag. Types:
  - 1 block bypass (filled by `0x280be2b0`).
  - 2 a controller on a block parameter, created when a footswitch source (FS1..FS12) is assigned through
    `ctrl_assignParam 0x280a8d68`, which calls `0x280be96c`: +0xc block position, +0x10 u32 model half (0/1 of a
    dual block), +0x14 i32 selector, +0x18 u32 parameter index, +0x1c u8 flag (the same selector / index / flag as
    the controller entry, controllers.md), +0x21 the category-0 colour, +0x24 the parameter's name (`0x2814a834`).
    `0x280be96c` first removes the same target from other switches.
  - 3 a Command Center item.
  - 4 a controller on a global setting shown on the Input or Output block (`0x280bef60`, from
    `ctrl_assignSetting 0x280a83dc`): +0xc the Input / Output block position, +0x10 the u16 setting id (key 0x5e in
    the preset; 0x17e after a clear).
  - For types 2 and 4, +0x20 "on" is shared by the switch: a new controller node copies it from the switch's other
    type-2 / type-4 node so they stay in step.
- **Colours.** [verified offline] Index 0..11 = Auto, White, Red, Dark Orange, Light Orange, Yellow, Green,
  Turquoise, Blue, Violet, Pink, Off (names at `0x280c1da0`). `0x280bdef0(model, idx, on)` gives the LED colour as
  `0x00BBGGRR`, bright when on and dim when off; `0x280bdfd0(model, fs)` does the same from the slot and the first
  node's state. The dim look is a lit ring (code 2) in the dim RGB, not code 1; whether an off switch shows the dim
  colour or goes dark is decided at each paint by perform view +0xb7 (setting 25). **Auto** uses the block
  category's colour: `0x2808ad58(category, on)` returns a pointer to three
  bytes R, G, B (table `0x2808ae40`).
- **Labels.** [verified offline] With no custom label, `0x280bdd20` builds one: the node's name (or the favourite's
  name) for one visible node, "MULTIPLE (n)" for two or more. `0x280be2b0` fills a block node: type 1, on = the
  block's enable, the model name (or Input / Output / Split / Join / Impulse Response), the category colour.

### Functions and footswitch modes

- **The function table.** [verified offline, emulated] `0x28185324` (getter `0x280928cc`) holds each switch's
  function: type at +4+2*fs, argument at +5+2*fs. Types: 0 none, 1 tap/tuner, 2 stomp, 3/4 bank up/down, 5/6 preset
  +/-, 7/8 snapshot +/-, 9/10 mode change, 0xd direct preset and 0xe direct snapshot (the argument is the number),
  0xf..0x14 looper actions. 0xb, 0xc and anything past 0x14 do nothing. The dispatch is a jump on `type-1` at
  `0x280b7a70` through the 20-entry table `0x280b7a7c`; a type above 0x14 takes the `bhi` at `0x280b7a74` to the
  return at `0x280b7a60`.
- **Table setters.** [verified offline] `0x280b3050(table, fs, type)` writes a type; getter `0x280b3048`. When the
  type is 2 and the switch's Command Center slot (`fs+6`) is HX Preset (Command Center type 14), it stores 5, 6 or
  0xd instead (param 1 = 0, 1 or other; the argument is param 1 - 2). It also keeps the byte `0x28185320` = "some
  switch holds type 0xc" (set when 0xc is written, cleared when the last 0xc is overwritten; getter `0x28093024`,
  setter `0x28093048`); it accepts 0xc on any number of switches, and no stock caller writes 0xc.
  `0x280b317c(table, fs, n)` sets the argument only for type 0xe (snapshot 0..7; otherwise it returns -0x1e);
  `0x280b3150` sets the 0xd argument when the switches are painted.
- **Who fills the table.** [verified offline, emulated for every mode and layout] `0x280b5b38(view, mode)` writes the
  switches of the footswitch mode, mode = setting 21 at view +0x40: 0 stomp, 1 preset, 2 snapshot, 3 looper. It
  always sets fs 12 (the toe) to 2.
  - Stomp: FS2-5 and FS8-11 = 2, stomp count +0xb0 = 8; with setting 19 (Stomp Mode Switches) = 10 switches, FS1
    and FS7 too (+0xb0 = 10).
  - Preset: the layout is setting 18 Preset Mode Switches (view +0xba): 0 8 Presets (FS2-5 and FS8-11 = 0xd),
    1 Preset/Stomp (FS2-5 presets, FS8-11 stomps), 2 Stomp/Preset, 3 Preset/Snap (FS8-11 = 0xe 0..3), 4 Snap/Preset,
    5 Snap/Stomp, 6 Stomp/Snap, 7 8 Snapshots (FS2-5 = 0xe 4..7, FS8-11 = 0xe 0..3). It sets +0xac (presets per bank
    shown: 8, 4 or 0) and +0xb0 to match.
  - Snapshot: FS2-5 = 0xe 4..7, FS8-11 = 0xe 0..3.
  - Looper: FS2 = 0x13, FS3 = 0x14, FS4/FS5 = 0, FS8..FS11 = 0xf..0x12; the strips are cleared first.
  - On every repaint `0x280b3f48` sets FS6 = 9 (mode) and FS12 = 1 (tap/tuner), and `0x280b5858` sets FS1 / FS7
    from setting 20 Up/Down Switches (view +0xbb: 0 bank 3/4, 1 preset 5/6, 2 snapshot 7/8), swapped when setting
    117 Swap Up/Down (+0xb4) is on; it leaves them alone in 10-switch stomp mode.
  - `0x280b5b38` runs on overlay show (through `0x280b6a3c`), on settings notices (`0x280b712c`) and on mode changes
    (`0x280b7a04`, `0x280b7fd8` and others).
- **The perform view.** [verified offline] The footswitch overlay's data is at `0x281854a0` (0x118 bytes): +0x3c
  shown, +0x40 footswitch mode (setting 21), +0x41 EXP toe state (+0x42 the last nonzero one), +0x44 current preset
  (read at show), +0x48 selected switch, +0x4c first preset of the bank shown, +0x65 TAP BPM countdown, +0x6b
  `pressed[12]`, +0x77 `touched[12]`, +0x83 press latch `[12]`, +0x90 a special-ring switch (0xff none) with its RGB
  at +0x91, +0xac presets per bank shown, +0xb0 stomp switch count, +0xc0 the work signal, +0xd4 flags (bit 30 =
  footswitch-mode change requested). `0x280b6a3c` loads the setting bytes on overlay show: +0xb4 setting 117 Swap
  Up/Down, +0xb5 17 Stomp Select (0 Off, 1 Touch, 2 Press, 3 Touch+Press), +0xb6 19 Stomp Mode Switches, +0xb7 25
  LED Ring Brightness (0 Off/Bright, 1 Dim/Bright), +0xb8 27 Preset Numbering, +0xb9 102 Pedal Position Display,
  +0xba 18 Preset Mode Switches, +0xbb 20 Up/Down Switches, +0xbc 14 Tempo Select, +0xbd 26 Tap Tempo LED, +0xbe 126
  Tempo BPM Display.

### Pressing, touching, holding

- **The press chain.** [verified offline] The GPIO scan `0x2808b7e0` posts class-1 events with code `0x20+k` for
  scan index k ([verified on a unit] codes 0x20..0x2C, ui.md) and keeps the switch bits in the word `0x28175ad4`.
  The notes number scan index k as FS(k+1); keys 0x25 + 0x2b held at power-on request update mode, which fits the
  documented FS6 + FS12 [inferred: which physical switch each index is was not read on a unit]. The overlay handler `0x280b90d0` registers the listener
  `perfV-sw` (`0x280b7fd8`) when the footswitch overlay is shown, repaints every switch, and on hide unregisters it
  and turns all rings off. The listener marks `pressed[fs]` (view +0x6b) and calls `0x280b7a04(view, fs)` on a press
  and again on a release. Code 0x2C (toe) flips the EXP state at view +0x41 between 1 and 2 and calls it with fs 12.
  Value 3 (release before hold) is ignored.
- **Stomp toggle.** [verified offline] `0x280b6320(view, fs)` runs on press, and on release too only when the slot
  is momentary. For each node: type 1 flips +0x20 (the node's on), refreshes the colour and calls `0x281483d0(preset,
  blockPos, !on, 1)`; looper blocks go to the looper code instead. Types 2/4 flip and drive controller source `fs+6` through
  `ctrl_apply 0x280a7950` (for footswitch sources it takes min or max from the node's on byte, controllers.md). Type
  3 fires the Command Center (`0x280b52bc`). The press also selects the first node's block and opens its edit page
  **only when Stomp Select (setting 17) is 2 Press or 3 Touch+Press**; with Off or Touch it only toggles.
- **Bypassing a block.** [verified offline] `0x281483d0(preset, position, bypassed, source)` (third argument 1 =
  bypass, 0 = on) checks the core is ready, decodes the position (input B / output B become the split / join when a
  split feeds the row), takes the core lock, sets the element through `0x2813d720` (element +0x20 bit 0 = 1 means
  the block is on; the DSP's bypass parameter gets the inverse), and posts the core notice 0x1105 {position,
  bypassed, source} through `0x2813ba30`.
- **HX Edit is told.** [verified offline] `0x280ea058(id, 64-byte payload)` queues a job on the pool `0x281c3b08`
  (dropped while the byte `0x281c3b6c` is set); its callback `0x280e9e9c` calls every subscriber in the list
  `0x281c3b5c` whose mask shares a bit with the id. The editor's notify service subscribes with mask 0x100, so the
  footswitch notices reach HX Edit: 0xc10b assigned, 0xc10d node removed, 0xc10e label / colour / momentary
  changed, 0xc10f switch toggled.
- **Touch.** [verified offline] Touch code `0x14+k` is FS(k+1)'s touch pad (0x1f = FS12 / TAP). Touching a pad sets
  `touched[k]` (view +0x77+k) unless the switch is pressed; a real press clears it. Releasing a pad while it is the
  only one touched, with Stomp Select 1 Touch or 3 Touch+Press, selects the first node's target: type 1 its block
  (edit page), type 2 the block with the Controller Assign page at the parameter, type 3 the Command Center page,
  type 4 the Input (`0x280a6a58`) or Output (`0x280a6aa8`) block page at the setting. Touching again cycles through
  the switch's nodes (`0x280bcb5c`). Releasing the TAP pad sets the countdown +0x65 = 150 and repaints FS12
  (`0x280b3e58`), whose line 0 then shows the BPM while +0x65 runs (always, when setting 126 Tempo BPM Display is 1).
- **Pad holds** (value 5). [verified offline] One stomp pad held (Stomp Select 1 or 3, a block selected) opens the
  "Assign footswitch to bypass" panel (edit inspector mode 3). Two pads held ask for a confirmation (layer 9,
  snapshots.md): two stomp pads swap all their assignments, two up/down pads swap the up and down switches, two
  snapshot pads swap the snapshots. Releasing one snapshot pad while another is touched asks to copy the snapshot.
  The hold path skips the FS6 (MODE) and FS12 (TAP) pads.
- **Switch holds.** [verified offline] A type-1 switch held opens the tuner (view 6, layer 7). Types 3..8 with FS1 and
  FS7 both held request the footswitch-mode change (+0xd4 bit 30, work signal +0xc0); otherwise they start bank or
  preset scrolling (+0x99/+0x9a, +0xa0/+0xa1). Type 9/10 requests overlay 1. A stomp switch whose Command Center slot
  is HX Snapshot or HX Looper with param 1 = 1 fires it on hold.

### Painting

- **Repaint.** [verified offline] `0x280b6238` repaints all switches for the current mode: mode 0 the stomp painter;
  mode 1 per layout (0 presets, 1/2 presets and stomps, 3/4 presets and snapshots, 5/6 stomps and snapshots, 7
  snapshots); mode 2 the snapshot painter `0x280b544c` (snapshots.md); mode 3 the looper painter `0x280b6148`. Then
  the EXP labels (`0x280b4e44`), FS6 / FS12 (`0x280b3f48`), FS1 / FS7 (`0x280b5858`) and the TAP ring (below).
- **TAP ring.** [verified offline] The refresh `0x280b6238`, `0x280b6668` and the notice handler `0x280b712c` (cases
  0x1a / 0x15) set it. When setting 26 Tap Tempo LED (view +0xbd) is 0 they turn it off with `0x280dd73c` (code 1);
  otherwise `0x280dd6a8` sets code 6 with word +4 = 60000 / BPM (skipped when unchanged) and `0x280dd6dc` then sets
  it lit, code 2, in the colour `0x280ddac0` or `0x280ddabc` by mode. No other code writes ring 11, so by the
  firmware the TAP ring is lit steadily while Tap Tempo LED is on.
- **Stomp painter.** [verified offline] `0x280b510c` paints +0xb0 stomp switches, starting at FS1 (at FS7 in preset
  layouts 1 and 5): a switch whose first node is a block bypass through `0x280b509c` (only while the overlay is
  shown, +0x3c), node types 2..4 through `0x280b41cc(view, fs, 1)`, an empty switch through `(view, fs, 0)`; then
  fs 12. It turns types 3..8 back into 2 when the slot has no Command Center type. It walks on until it has painted
  +0xb0 switches and does not count switches of other types.
- **One switch.** [verified offline] `0x280b41cc(view, fs, hasNodes)` writes the strip title (custom or auto label)
  centred (x 0x40, y 0x10, align 4) in font 3 when on and font 4 when off. The ring is lit in the node colour (or the
  slot's custom colour) when on; when off it is dark if setting 25 LED Ring Brightness is 0 (Off/Bright) and lit in
  the dim colour if it is 1 (Dim/Bright). The selected switch gets icon set 2 index 5 in slot 0. A looper block in
  looper state 3 or 6 blinks (ring mode 6, word 0x14d).
- **Preset painter.** [verified offline] `0x280b3970` gives every preset ring the fixed colour at `0x280b927c`
  (`0x000300ff`: R ff, G 00, B 03), lights only the selected preset's ring (code 2, strip inverted with
  `0x2808a3bc`) and sets the others off (code 1) with a normal strip. Ring order of the presets: table `0x280b9250`.
  So the unselected preset rings are dark; their stored colour is never shown.
- **LED ring records.** [verified offline] 12 records of 0xc bytes at `0x281751c0` (FS1..FS12): +0 index (filled on
  send), +1 mode code, +4 a u32 blink period, +8/+9/+0xa R, G, B. Dirty bytes `0x28174a2c`.
  `0x2808a1d8(fs, m)` maps m 0/1/2/3 to codes 1 (off), 2 (lit), 6, 10. `0x2808a17c(fs, 0x00BBGGRR)` sets the
  colour. Both take the lock `0x28173a08`, mark the record dirty and wake the panel task.
- **What the panel does with a ring record.** [verified offline, panel firmware; panel.md] Code 1 turns the ring off
  and leaves its stored colour; code 2 lights it steadily in the record's colour and ignores word +4; code 6 blinks
  it with half-period word/2, and re-phases every code-6 ring so they blink in step; code 10 blinks it the same way
  without re-phasing the others. Other codes are ignored. One blink period is about 0.9 x word ms [inferred: timing
  from the code, not measured]. Each colour byte is halved (7-bit); brightness is only the RGB values. Send ring
  numbers 0..11.
- **Scribble strip records.** [verified offline] 13 records of 0x4a bytes at `0x28174a38` (12 = the EXP indicator):
  +2 changed-field bits, +4..+7 style bytes, +8 title (21 characters), text lines of 12 characters at +0x21 and
  +0x31, two 6-byte slots at +0x3d. Dirty bytes `0x28174a1c`. `0x2808a420(strip, str)` sets the title;
  `0x2808a524(strip, line, str)` sets a line.
- **What the panel does with a strip record.** [verified offline, panel firmware; panel.md] The style bytes are the
  title's x, y, alignment and font; each text line has its own four at +0x1d and +0x2d (just before its text); the
  6-byte slots at +0x3d and +0x43 are two icons {x, y, align, draw mode, icon set, index}. Flags: 0x002 title,
  0x004 / 0x008 line 0 / 1, 0x010 / 0x020 icon A / B, 0x040 clear the strip to black first, 0x080 fill it white,
  0x100 / 0x200 inverted display on / off. Field bits without 0x040 draw over the old pixels, so `0x2808a264`
  (0x040, dropping the field bits when it was already pending) blanks the strip. Each strip is a 128 x 32 mono LCD,
  redrawn within about 60 ms of the record arriving.
- **Strip style setters.** [verified offline] All take the lock `0x28173a08` and a strip 0..12. Title: position
  `0x2808a4c0(strip, x, y)`, alignment `0x2808a4f4`, font `0x2808a490`. Lines: position `0x2808a640(strip, line, x,
  y)`, alignment `0x2808a67c`, font `0x2808a608`. Icons: position `0x2808a798(strip, slot, x, y)`, alignment
  `0x2808a7dc`, draw mode `0x2808a818`, set and index `0x2808a6b4(strip, slot, set, index)` (sets flag 0x10 / 0x20
  and wakes the task) or `0x2808a72c` (the same without waking). Inverted look `0x2808a3bc(strip, on)` (flag 0x100 /
  0x200). Clear `0x2808a320` (field bits = 0x040, wakes); `0x2808a2cc` is `0x2808a264` without the wake. The
  position, alignment, font and draw-mode setters set no flag bit: follow them with a text or icon setter for the
  same strip so the record is flagged and sent. Stock examples: bank arrows icon set 2 index 8 / 9, snapshot arrows
  set 3 index 0x10 / 0x11, the mode switch set 2 index 0xa / 0xb, the selected-switch marker set 2 index 5.
- **Seen on a unit.** [verified on a unit, 2026-12-01, read-only memory reads] In preset mode the strip records held
  what the strips show: the preset names as titles with "01A".."02D" on line 0, "HOLD FOR TUNER" / "TAP", "HOLD TO
  EDIT", "BANK", "EXP 1" / "EXP 2"; byte +0 was 0 in every record. The preset rings held colour `ff0003` with code 1,
  except the selected preset's ring with **code 2**; the TAP ring was code 2 with **word +4 = 500, the blink period
  in ms at 120 BPM** (60000 / 120). This matches the painters above: the unselected preset rings are off, and the
  TAP record holds code 2 after `0x280dd6a8` / `0x280dd6dc`.
- **Panel task.** [verified offline] `0x28089844` waits on `0x281752fc`, copies dirty ring records and sends each
  with `0x28156a40(3, record, 0xc)`, then dirty strip records with `0x28156a40(2, record, 0x4a)` to the front-panel
  MCU. The other buttons' LEDs (codes 0-5, 8, TAP) use `0x2808c0a4`, not these records. The footswitch contacts are
  scanned by the main CPU; the panel MCU sends only the panel buttons, encoders and the 12 touch channels (codes
  0x14..0x1f) [verified offline, panel.md].

### Assigning and syncing

- **Assigning.** [verified offline] `0x280bf734(model, fs, blockPos, 1)` moves the block from any other switch and
  adds a type-1 node in the first free slot; 0 clears the switch. It returns a negative code when the switch is full
  (-0x1f) or for a looper on fs 12, notifies HX Edit and tells preset management. `0x280bc9dc(model, fs, j)` removes
  one node (an empty switch also loses its momentary, label and colour flags). "Press a switch to assign" is armed by
  `0x280be60c(model, cb, ctx, blockPos)` and committed by `0x280bfc8c` on the next press (-0x1e and -0x22 refuse
  looper moves).
- **The Bypass Assign page.** [verified offline] Knob 6 on that page (`0x2809ed38`) arms two things for the selected
  block (not an input, output, unused split or empty slot): controller learn for bypass (`0x280a80cc`) and the
  footswitch pending assign (`0x280be60c`). The next footswitch press, pedal move or MIDI CC assigns. Pressed again
  while learn is armed it cancels both (`0x280a80e8`, `0x280be604`).
- **Editor commands.** [verified offline, emulated validator] The handlers `0x280f2e48..0x280f2ff8` are HX Edit
  commands 0x38..0x3E, all synchronous, sharing the validator `0x280f6ad0`. Key 0x66 is the switch **0-based**
  (0..11 FS1..FS12, 12 the EXP toe switch): send 0..12. Unknown keys give -3. All reply nil unless noted.

| Id | Handler | Keys | Action |
|---|---|---|---|
| 0x38 | `0x280f2e48` | 0x66 fs, 0x62 (or 0x18) block position | assign the block's bypass: `0x280bf734(.., 1)`, moving it from any other switch; -31 when full or a looper to fs 12; refresh |
| 0x39 | `0x280f2eac` | 0x66 fs, 0x62 / 0x18 position | remove the block's node, only if the block is on that switch |
| 0x3A | `0x280f2f08` | 0x66 fs, 0x41 0/1 | momentary (`0x280be1c8`), also tells Command Center switch fs+6 |
| 0x3B | `0x280f2f48` | 0x66 fs, 0x6D string | custom label (send 16 characters or fewer) and label flag 1 |
| 0x3C | `0x280f2f88` | 0x66 fs | label flag 0 (auto label again) |
| 0x3D | `0x280f2fb8` | 0x66 fs, 0x42 colour 0..11 | custom colour and colour flag 1 |
| 0x3E | `0x280f2ff8` | 0x66 fs | colour flag 0 (auto colour) |

  Reading a switch is 0x21 (`0x280f2b50`): the request numbers it 1..13, the reply 0-based, with momentary,
  label, colour and the nodes `{0x3B on, 0x44 type, 0x42 RGB, 0x45 target}` (built by `0x280f9260`). 0x22 expects a
  different layout from the one 0x21 returns, so it is not a way to write a switch back; whether HX Edit sends it
  is unknown. Details in editor_protocol.md.
- **Core sync.** [verified offline] `0x280bfe2c`, called from the app's notice fan-out `0x2809016c`, keeps the nodes
  in step. Preset-management events: snapshot changed {2, 0xd} and preset loaded {1, 6} resync every node
  (`0x280bf358`; a load also clears the path-hidden flags when `0x28091eac()` is 0); {3, 0x11} re-assigns every
  assigned block position 0..31; {3, 0x13} clears the pending assign. Core notices of kind 5: model changed (10 /
  0xf: refill or drop the node, favourites updated), split model (0xb), block moved (0xd: retargets type 1, 2 and 4
  nodes), block removed (0xe: drops the node), bypass of a block or split (0x11 / 0x12: node on and colour); kind 4
  sub 7 at positions 10 / 0x1e drops the node; kind 9 id 0x80 value 1 calls `0x280bf430`.
- **Toe auto-assign.** [verified offline] In the fan-out `0x2809016c`, a newly added wah (category 10), volume
  (category 0x10) or whammy model (category 8, model ids 0xb6, 0xb8, 0x23f, 0x241) is assigned to fs 12 and enabled
  according to the toe state.

## Hook points

All calls take `model = 0x281855bc` and `fs` 0..12 unless noted. [verified offline] unless tagged.

- **Assign a block** to a switch: `0x280bf734(model, fs, blockPos, 1)`. Saved with the preset, HX Edit notified.
- **Set a saved label**: `0x280bde54(model, fs, str)` (16 characters) then `0x280bdea0(model, fs, 1)`, then
  `0x28092a60()` to re-show the overlay, the same order as the editor's handlers `0x280f2f48` / `0x280f2f88`
  (commands 0x3B / 0x3C). It marks the preset changed.
- **Set a saved colour**: `0x280be100(model, fs, idx)` then `0x280be144(model, fs, 1)`, then re-show (handlers
  `0x280f2fb8` / `0x280f2ff8`, commands 0x3D / 0x3E). **Momentary**: `0x280be1c8(model, fs, 1)` (handler
  `0x280f2f08`, command 0x3A); it also tells the Command Center switch `fs+6`.
- **From a host tool**: the same edits go over USB as editor commands 0x38..0x3E (table above), with no firmware
  change.
- **Temporary text or colour (not saved)**: `0x2808a420(fs, str)` (21 characters), `0x2808a524(fs, line, str)`
  (12 characters), `0x2808a17c(fs, 0x00BBGGRR)` with `0x2808a1d8(fs, 1)`. The setters lock and wake the task
  themselves. Stock code repaints on every refresh, so re-apply after `0x280b41cc` returns (one switch) or after
  `0x280b6238` returns (all switches).
- **More than text**: position, font, alignment, the built-in icons (note values, arrows, snapshot cameras) and the
  inverted look have stock setters (Strip style setters, above). Call the style setters first, then a text or icon
  setter for the same strip so the record is flagged and sent. `0x2808a1d8(fs, 3)` gives a free-running blink (code
  10), `(fs, 2)` a blink kept in step with the other code-6 rings; set the period in word +4 first (`0x2808a130`,
  ui.md).
- **A new switch action.** Write an unused type (for example 0x15) to `0x28185324 + 4 + 2*fs` and patch the `bhi` at
  `0x280b7a74` to a trampoline (at that point r4 = fs, r5 = view, r3 = type-1), or point the do-nothing entries for
  0xb / 0xc (`0x280b7aa4` / `0x280b7aa8`) at the handler. The feature paints its own strip and ring. Rules:
  - Stock code rewrites the table: `0x280b5b38` on mode changes, overlay show and settings notices, and FS1, FS6, FS7
    and FS12 on every repaint. Re-apply the type after those return.
  - The stomp painter `0x280b510c` keeps walking until it has painted +0xb0 stomp switches and skips other types
    without counting them. When a stomp-layout switch is taken over, lower view +0xb0 by one per switch after every
    `0x280b5b38`, or patch the painter.
- **Watch every switch event without patching**: register another class-1 listener (ui.md). It runs next to
  `perfV-sw` but cannot stop the stock action. Codes 0x20..0x2c are the switches (1 press, 2 release, 5 hold); codes
  0x14..0x1f with values 1 / 2 / 5 are the touch pads' touch, release and hold.

## Open questions

- **Ring blink period** (code 6 / 10: about 0.9 x word ms, [inferred] from the panel firmware's 900 us pass plus
  the work for 12 rings). Unit check, read-only: assign a looper block to a stomp switch and put the looper into
  overdub (looper state 3) so `0x280b41cc` blinks its ring. Read 12 bytes at `0x281751c0 + 0xc*fs`: expect +1 = 0x06
  and the u32 at +4 = 0x14d (333). Film the ring for 10 s and count the blinks. A period of about 300 ms means the
  0.9 factor holds; about 333 ms means one pass takes about 1 ms and the period equals the word; anything else gives
  the factor directly (period / 333).
- **Does the TAP ring flash on the unit?** By the firmware it is lit steadily while Tap Tempo LED is on (TAP ring,
  above). Unit check, read-only: set a tempo with Tap Tempo LED on, read 12 bytes at `0x28175244` (ring 11) twice,
  a second apart, while watching FS12. Expected: +1 = 0x02 both times and the u32 at +4 = 60000 / BPM, with a steady
  ring. A ring that flashes at the tempo while the record stays the same means the flash comes from code not found
  offline.
- **Which physical switch is each scan index.** Unit check, read-only: hold one footswitch and read 4 bytes at
  `0x28175ad4`; bit k set means that switch is scan index k (key code 0x20+k). Repeat for a few switches; FS1..FS12
  should give bits 0..11 in order if the FS(k+1) numbering holds.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x28089844` | uiDisplay_stripTask | H | task: waits sem 0x281752fc; copies dirty ring records to 0x28175250 and sends each with uiComm 0x28156a40(3, rec, 0xc); copies dirty strip records to 0x28174dfc, clears ... |
| `0x2808a130` | uiDisplay_setLedRingValue | H | (see the note) |
| `0x2808a17c` | uiDisplay_setLedRingColor | H | (fs<12, 0x00BBGGRR): stores R,G at +8 and B at +0xa of the ring record, marks dirty, signals the strip task (sem 0x281752fc) |
| `0x2808a1d8` | uiDisplay_setLedRingMode | H | (fs<12, m): m 0->code 1 (off), 1->2 (lit), 2->6, 3->10 at record +1, marks dirty, signals |
| `0x2808a264` | uiDisplay_stripBlank (main) | H | sets strip flag 0x40 (panel: clear first); if already pending drops field bits 0xbe, i.e. blanks the strip (rename of uiDisplay_toggleStripFlag40) |
| `0x2808a2cc` | uiDisplay_toggleStripBlank | H | (strip) 0x40 set -> drop 0xbe, else set 0x40; dirty, no signal |
| `0x2808a320` | uiDisplay_setStripClearOnly | H | (strip) flags := 0x40 (clear, all field bits dropped), dirty, signal |
| `0x2808a3bc` | uiDisplay_setStripInvert | H | (strip, on) flag 0x100 (on) / 0x200 (off), dirty |
| `0x2808a420` | uiDisplay_setStripText | H | (strip<13, str) guard, worker 0x2808a426: copies up to 21 chars + NUL to record +8, sets bit 2, signals; line text 0x2808a524/0x2808a52a (12 chars at +0x21+0x10*line) |
| `0x2808a490` | uiDisplay_setStripTitleFont | H | (strip, font) +7, no flag/dirty |
| `0x2808a4c0` | uiDisplay_setStripTitlePos | H | (strip, x, y) record +4/+5, no flag/dirty |
| `0x2808a4f4` | uiDisplay_setStripTitleAlign | H | (strip, align) +6, no flag/dirty |
| `0x2808a524` | uiDisplay_setStripLine | H | checked entry (strip <= 12) of 0x2808a52a |
| `0x2808a608` | uiDisplay_setStripLineFont | H | (strip, line, font) +0x20 + 0x10*line, no flag/dirty |
| `0x2808a640` | uiDisplay_setStripLinePos | H | (strip, line, x, y) +0x1d/+0x1e + 0x10*line, no flag/dirty |
| `0x2808a67c` | uiDisplay_setStripLineAlign | H | (strip, line, align) +0x1f + 0x10*line, no flag/dirty |
| `0x2808a6b4` | uiDisplay_setStripIcon | H | (strip, slot, set, index) +0x41/+0x42 + 6*slot, flag 0x10 (slot 0) / 0x20 (slot 1), dirty, signal |
| `0x2808a72c` | uiDisplay_setIconNoWake | H | same as 0x2808a6b4 without waking the task |
| `0x2808a798` | uiDisplay_setStripIconPos | H | (strip, slot, x, y) +0x3d/+0x3e + 6*slot, no flag/dirty |
| `0x2808a7dc` | uiDisplay_setStripIconAlign | H | (strip, slot, align) +0x3f + 6*slot |
| `0x2808a818` | uiDisplay_setStripIconMode | H | (strip, slot, draw mode) +0x40 + 6*slot |
| `0x2808ad58` | ui_categoryLedColour | H | (category, on) -> pointer to 3-byte R,G,B LED colour in table 0x2808ae40..0x2808ae8f (4 light orange, 5/6 yellow, 7 blue, 8 green, 9 dark orange, 10-13 violet ... |
| `0x2808b668` | ui_postEvent | H | synchronous dispatch to listeners of event class; drops classes 1,2,6 while \[0x28177adc\] |
| `0x2808b7e0` | ui_scanFootswitches | H | 13 switches, posts class 1 codes 0x20+k (1 press,2 rel,3 rel-before-hold,5 hold) |
| `0x2808c0a4` | ui_setLed | H | key code -> LED id: 0->0, 1->1, 2->4, 3->2, 4->5, 5->3, 8->6, 0x1f->0xb; called from setting_set ids 0..5, 8, 0x1f |
| `0x2809016c` | app_coreNoticeFanout | H | per-code actions (tempo resend on 0x0301 with external clock, edited flag, auto bypass on 0x0A05, auto impedance on 0x0D05), then the six models, current view, layer ... |
| `0x2809ed38` | bypassAssign_onKey | H | knob 6 arms controller learn for bypass (0x280a80cc) and the footswitch pending assign (0x280be60c) together; again cancels both |
| `0x280a7950` | ctrl_apply | H | kind 2 (non-MIDI): threshold crossing per mode (0 toggle, 1 off-at-once / on-after-delay, 2 on-after-delay / off-at-once) with queue +0xac; MIDI kind 2 sets enabled = ... |
| `0x280a80cc` | ctrl_learnArmBypass | H | Arms learn for block bypass (kind 2; block +0x2560) |
| `0x280a83dc` | ctrl_assignSetting | H | (model, src, cc#, target, settingId u16) assign/replace a global-setting entry (kind 1); src 0 = unassign |
| `0x280a8d68` | ctrl_assignParam | H | (model, src, cc#, block, sel, param, flag u8, half) assign/replace a block-parameter entry (kind 0); min/max seeded from the param limits (0x2814a834); errors with "Too ... |
| `0x280b3050` | fsTable_setType | H | (table, fs, type): type 2 becomes 5 / 6 / 0xd (arg param1-2) when Command Center slot fs+6 is 14 HX Preset with param 1 = 0 / 1 / other; keeps flag 0x28185320 = some ... |
| `0x280b317c` | fsTable_setSnapshotArg | H | (table, fs, n): writes arg +5+2*fs only when the type is 0xe; else returns -0x1e |
| `0x280b3970` | fsPerf_paintPresetLayout | H | all preset rings colour 0x280b927c (0x000300ff), selected preset ring lit and strip inverted, others ring off (code 1) and strip normal; ring order table 0x280b9250 = ... |
| `0x280b3e58` | fsPerf_paintTapStrip | H | FS12 strip: line 0 shows the BPM while +0x65 counts or setting 126 = 1, else the default text; "External"-style text when the tempo mode flag is set |
| `0x280b3f48` | fsPerf_setupModeAndTap | H | FS6 = type 9 (mode) and FS12 = type 1 (tap/tuner) on every repaint; paints the FS6 strip per mode (icons set 2 index 0xb / 10) |
| `0x280b41cc` | fsPerf_paintStompSwitch | H | title centred (0x40,0x10, align 4), font 3 on / 4 off; ring lit with node RGB or custom colour when on; when off ring off (setting 25 = 0) or lit dim (1); selected ... |
| `0x280b4e44` | expToe_setState | H | (view, 0/1/2, 3 refresh): +0x41 (+0x42 last nonzero), EXP strip labels, 0x410a on change, 0x280dc07c when nonzero |
| `0x280b509c` | fsPerf_paintSwitchIfStomp | H | (view, fs): if the switch is type 2, paints it with 0x280b41cc (0 when empty, 1 per visible node of types 1..4) |
| `0x280b510c` | fsPerf_paintStompLayout | H | paints +0xb0 stomp switches from FS1 (FS7 for layouts 1/5); block nodes via 0x280b509c (overlay shown only), types 2..4 via 0x280b41cc(.., 1), empty via (.., 0) ... |
| `0x280b544c` | fsPerf_paintSnapshotLayout | H | snapshot footswitch mode: per snapshot ring = selected: lit in its colour (default colour when 0), unselected: dim colour if colour != 0 and view +0xb7, else off; strip ... |
| `0x280b5858` | fsPerf_setupUpDown | H | FS1/FS7 per setting 20 Up/Down Switches (+0xbb): 0 types 3/4, 1 types 5/6, 2 types 7/8; setting 117 Swap Up/Down (+0xb4) swaps them; skipped in 10-switch stomp mode ... |
| `0x280b5b38` | fsPerf_applyFootswitchMode | H | (view, mode 0..3 = setting 21): writes the function table for the mode: stomp FS2-5/FS8-11 = 2 (+FS1/FS7 with 10 switches), +0xb0 = 8/10; preset mode per layout +0xba ... |
| `0x280b6238` | fsPerf_refreshAll | H | per mode / layout painters, then 0x280b4e44, 0x280b3f48, 0x280b5858, TAP ring (off when setting 26 = 0, else 0x280dd6a8 + 0x280dd6dc with 60000/BPM) |
| `0x280b6320` | fsPerf_stompToggle | H | (view, fs): walks the switch's node list; type 1: toggle node+0x20, refresh colour, call HelixCoreExtensions_281483d0(preset, blockPos, on, 1) (looper blocks go to ... |
| `0x280b6a3c` | fsPerf_loadSettings | H | reads settings into the perform view: 18 -> +0xba, 21 -> +0x40 (then 0x280b5b38), 25 -> +0xb7, 20 -> +0xbb, 117 -> +0xb4, 19 -> +0xb6, 17 -> +0xb5, 27 -> +0xb8, 14 -> ... |
| `0x280b712c` | fsPerf_onPresetNotify | M | preset-management notifications: case 0x19 sets view +0xb7 (dim-vs-dark ring flag), 0x1a sets +0xbd (TAP ring on), 0x15/0x1a refresh the TAP ring |
| `0x280b7a04` | fsPerf_doSwitch | H | (view, fs): commits a pending assignment if armed, then dispatches on the switch function type (table 0x28185324): type-1 index jump at 0x280b7a70 'subs r3,#1; cmp ... |
| `0x280b7a7c` | fsPerf_typeJumpTable | H | 20 Thumb targets for types 1..0x14: 1 tap/tuner, 2 stomp 0x280b7c5b, 3/4 bank up/down, 5/6 preset +/-, 7/8 snapshot +/-, 9/10 mode change, 0xb/0xc no-op (0x280b7a61) ... |
| `0x280b7fd8` | fsPerf_onKey | H | footswitch view keys: 0x20+k contact, 0x14+k touch of FS k+1 (press flag +0x77+k), hold 0x14..0x18 / 0x1a..0x1e touch-select, 0x19/0x1f excluded |
| `0x280b90d0` | perfView_overlayHandler | H | overlay 0 (data 0x281854a0, 0x118 B): footswitch performance view; key listener "perfV-sw" |
| `0x280b927c` | fsPerf_presetRingColour | H | u32 0x000300ff: the preset-mode ring colour (R ff, G 00, B 03) |
| `0x280bc9dc` | fsStomp_unassignNode | H | (model, fs, j): unlinks node j; if the switch list becomes empty, clears all 8 nodes and the momentary/label/colour flags; posts 0xc10d and core notice (twin 0x280bc85c ... |
| `0x280bdd20` | fsStomp_autoLabel | H | (model, fs, out): auto label when no custom label: "MULTIPLE (n)" for n>=2 visible nodes, favourite name or node name for one node |
| `0x280bde54` | fsStomp_setLabel | H | (model, fs, str): copies up to 0x11 bytes (16 chars + NUL) into slot +0xa under the model mutex; editor cmd handler 0x280f2f48 calls it then setLabelFlag(1) |
| `0x280bdea0` | fsStomp_setLabelFlag | H | (model, fs, on): writes slot +9, posts editor notice 0xc10e {3, fs} and marks preset changed (0x281049f0); getter 0x280bde80, label pointer getter 0x280bde34 |
| `0x280bdef0` | fsStompModel_ledColour | H | (model, colour index, on) -> RGB: bright or dim variant (e.g. ce,ff,6b / 0c,10,07) |
| `0x280be100` | fsStomp_setColourIndex | H | (model, fs, idx 0..11 = Auto, White, Red, Dark Orange, Light Orange, Yellow, Green, Turquoise, Blue, Violet, Pink, Off; names at 0x280c1da0 stride 0x10): writes slot ... |
| `0x280be144` | fsStomp_setColourFlag | H | (model, fs, on): writes slot +0x1b (use the custom colour), posts 0xc10e, marks preset changed; getter 0x280be124 |
| `0x280be2b0` | fsStomp_fillBlockNode | H | (model, fs, j, blockPos): reads block type/state from the core, writes type 1, on = enabled, name (model name, or Input/Output/Split.../Join/Impulse Response), RGB from ... |
| `0x280be60c` | fsStomp_armPendingAssign | H | (model, cb, ctx, blockPos): arms 'press a switch to assign' (+0x14 = 1); 0x280be600 reads, 0x280be604 clears; armed by bypassAssignInspView 0x2809ed38 |
| `0x280be96c` | fsStomp_addControllerNode | H | (model, fs 0..11, block, half, sel, param, flag): type-2 node {+0xc block, +0x10 half, +0x14 sel, +0x18 param, +0x1c flag, +0x24 param name}; removes the same target ... |
| `0x280bef60` | fsStomp_addSettingNode | H | (model, fs, target, settingId): type-4 node {+0xc target block, +0x10 u16 setting id}; called by 0x280a83dc |
| `0x280bf734` | fsStomp_assignBlockBypass | H | (model, fs, blockPos, assign): assign=1 moves the block from any other switch and adds a type-1 node in the first free slot (-0x1f = full, or looper on fs 12); assign=0 ... |
| `0x280bfc8c` | fsStomp_commitPendingAssign | H | (model, fs): on the next switch press, assigns the pending block (0x280bf734) and calls cb(ctx); returns -0x1e looper switch, -0x22 looper to populated switch, -0x1f ... |
| `0x280bfe2c` | fsStomp_onCoreNotice | H | (upgrade from M) see status: snapshot / load resync 0x280bf358, block moved / removed / model changed / bypass sync, pending-assign clear |
| `0x280c11b8` | fsStomp_parseNode | H | preset node map: key 0 type, 1..9 by jump table 0x280c1246, 0x5e u16 -> +0x10; stores j at +8 |
| `0x280c145c` | fsStomp_serialize | H | writes the model as msgpack map {7: EXP mode byte (view+0x41), 8: array\[13\] of node maps}; each node map: 10 slot, 11 node (0x280c0d80: 5 name, 6 RGB, 7 on, 8 target ... |
| `0x280c1704` | fsStomp_loadPreset | H | key 3 loader: {7 EXP byte, 8 array 13 of node lists, 5 string list}; node-map jump table 0x280c1b3a keys 8..16 (8 = legacy layout shift); others -> -3 |
| `0x280dd6a8` | tap_setBlinkPeriod | H | (word) skipped if same word and ring-on flag 0x281b9b40; else ring 11 code 6 + word |
| `0x280dd6dc` | tap_ringOn | H | sets 0x281b9b40; ring 11 code 2, colour 0x280ddac0 or 0x280ddabc by 0x2809305c / view +0x1a |
| `0x280dd73c` | tap_ringOff | H | if 0x281b9b40: ring 11 code 1, clear flag; callers only when the TAP ring flag (view +0xbd) is 0, not per beat |
| `0x280e9e9c` | notice_dispatch | H | job callback: walks subscriber list 0x281c3b5c (mutex 0x281c3b64), calls handler(id, payload) for mask matches |
| `0x280ea058` | editor_postNotice | H | (id, 64-byte payload): job on pool 0x281c3b08 -> 0x280e9e9c calls subscribers whose mask & id != 0; dropped while 0x281c3b6c is set |
| `0x280f2b50` | edcmd21_getSwitchData | H | sync {0x66 n 1..13}: reply {0x66 n-1 (0-based), 0x41 momentary, 0x6d label or nil, 0x42 colour or nil, 0x43 nodes or nil} |
| `0x280f2e48` | edcmd38_assignBlockToSwitch | H | sync {0x66 fs 0-based, 0x62/0x18 pos}: fsStomp_assignBlockBypass(model, fs, pos, 1) (moves it from any other switch; -31 full / looper on FS12); refresh; nil |
| `0x280f2eac` | edcmd39_unassignBlockFromSwitch | H | sync {0x66 fs, 0x62/0x18 pos}: finds the switch holding the block (0x280bd8a8); removes the node only if it is that switch; nil always |
| `0x280f2f08` | edcmd3a_setSwitchMomentary | H | sync {0x66 fs, 0x41 0/1}: 0x280be1c8 sets slot+8, tells Command Center slot fs+6, marks preset changed; nil |
| `0x280f2f48` | edcmd3b_setSwitchLabel | H | sync {0x66 fs, 0x6d fixstr <=16 chars}: custom label text + label flag 1; nil |
| `0x280f2f88` | edcmd3c_clearSwitchLabel | H | sync {0x66 fs}: label flag 0 (auto label again); nil |
| `0x280f2fb8` | edcmd3d_setSwitchColour | H | sync {0x66 fs, 0x42 colour 0..11}: custom colour + colour flag 1; nil |
| `0x280f2ff8` | edcmd3e_clearSwitchColour | H | sync {0x66 fs}: colour flag 0 (auto colour); nil |
| `0x280f6ad0` | edval_footswitchOps | H | (see the note) |
| `0x280f9260` | stompSerializer_switch | H | 0x78 map {0x38 u8; kind 1 0x32{0x39 u8,0x76 u32}, 2 0x35, 3 0x36, 4 0x33, 5 0x34}; type-4 nodes 0x78 nil |
| `0x280fba40` | preset_serializeRest | H | key 3 (0x280c145c), key 4 (0x280aa63c), key 2 (0x280a35c4), key 5 (map16 of 86 settings ids from u16 table 0x280fef58, id 16 from the core), key 6 {0x62 selected block ... |
| `0x2813ba30` | core_notifyBlockBypassedFrom | H | (core, pos, bypassed, source): slot 5 code 0x1105 with the source byte; caller core_setBlockBypassed 0x281483d0 |
| `0x2813d720` | coreInt_setElementBypassed | H | (core, addr, bypassed): 1 = off; returns 1 when the state changed (then Auto Impedance rerun if setting 127 == 1) |
| `0x281483d0` | core_setBlockBypassed | H | (h, pos, bypassed, source): same sense as 0x2813a894 |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit ... |
| `0x28174a38` | g_stripRecords[13] | H | 13 scribble-strip records of 0x4a B (0..11 = FS1..FS12, 12 = EXP indicator): +2 u16 changed-field bits (2 title, 4/8 line 0/1, 0x10/0x20 slot 0/1, 0x40 blank, 0x80 ... |
| `0x281751c0` | g_ledRingRecords[12] | H | 12 LED-ring records of 0xc B (FS1..FS12): +0 index (filled on send), +1 mode code (1 off, 2 lit, 6, 10), +4 u32 value (blink/level, e.g. 0x14d, 500), +8 R, +9 G, +0xa B ... |
| `0x28185320` | g_fsHasType0c | H | byte: 1 while some switch holds function type 0xc (getter 0x28093024, setter 0x28093048, only writer 0x280b3050) |
| `0x28185324` | g_fsFunctionTable | M | per-switch function table (app_280928cc): +4+2*fs u8 type, +5+2*fs u8 arg (preset/snapshot number for 0xd/0xe); setter 0x280b3050(table, fs, type) (only one switch may ... |
| `0x281854a0` | g_fsPerformView | H | adds: +0x3c shown, +0x44 current preset, +0x4c first preset of the shown bank, +0x65 TAP BPM countdown, +0x69 skip next release, +0x77 touched\[12\], +0x83 press ... |
| `0x281855bc` | g_fsStompModel | H | fsStompModel object (0x1880 B, ends 0x28186e3c), returned by app_280928d4: +0 notify handler ptr (0x280bfe2d), +4 mutex, +0xc/+0x10 pending-assign callback/ctx, +0x14 ... |
| `0x281855dc` | fsStomp_switchSlot[13] | H | per-switch slot 0x20 B (fs 0..11 = FS1..FS12, 12 = EXP toe switch): +0 list head/sentinel (8 B), +8 u8 momentary flag, +9 u8 custom-label flag, +0xa char label\[17\] (16 ... |
| `0x2818577c` | fsStomp_assignNode[13][8] | H | assignment node 0x38 B: +0 next, +4 prev, +8 slot j (8 = free), +9 type (0 none, 1 block bypass, 2 controller/param, 3 Command Center item, 4 type-4 with u16 at +0x10 ... |
