# Snapshots, tempo and the looper

- **Covers:** snapshot storage and recall, Preset Spillover, reading, setting, tapping and following the tempo, the
  looper's entry points.
- **Read when:** changing snapshots or the tempo, or driving the looper.
- **Related:** [midi.md](midi.md), [controllers.md](controllers.md), [footswitches.md](footswitches.md),
  [preset_format.md](preset_format.md).

How firmware 3.80.0 stores and recalls snapshots, how the tempo (BPM) is read, set, tapped and followed from MIDI
clock, and where the looper can be driven from. It is written for a feature that wants to change snapshots or the
tempo itself. All addresses are in Entry 0; code is Thumb, so add 1 to call. Several results below were
**emulated**: the model's constructor, the record layout, select, copy, swap, rename, the preset serializer and
parser, and tap tempo were run on the firmware's own code with test inputs.

## At a glance

Recalling snapshot n:

```mermaid
flowchart TD
    callers["footswitch, MIDI CC 69, Command Center 0x280a1d00,<br/>HX Edit, a feature"] --> sel["snapshot_select 0x280db1ec(model, n)"]
    sel --> chk{"n > 7?"}
    chk -->|yes| err["returns -0x2e"]
    chk -->|no| cur["current snapshot byte 0x2818f2b3 = n<br/>(the old one is kept as previous)"]
    cur --> val{"record n used before?<br/>(+0x2bb)"}
    val -->|no| cp["copies the previous snapshot into n<br/>nothing is sent to the DSP"]
    val -->|yes| app["block on/off per position<br/>parameter and setting entries<br/>tempo when Tempo Select = Per Snapshot<br/>Command Center entries that changed<br/>EXP toe state"]
    cp --> rep["the caller repaints:<br/>0x28092998, 0x280929f8, 0x28092a60"]
    app --> rep
```

## Key facts

- **The model.** [verified offline, emulated] Snapshots live in an app-side object, not in HelixCore:
  `0x2818dbdc` (0x1a48 bytes, getter `0x280928c4`, built at boot by `0x280dc178`). +0 its HelixCore listener
  (`0x280d9fa4`), +4 its mutex (lock `0x281567e0`, unlock `0x281569f8`), +0xc **8 records of 0x2d4 bytes**
  (record n at `0x2818dbe8 + n*0x2d4`). The model keeps all 8 and pushes one into the core when it is recalled.
- **Model fields.** [verified offline, emulated] +0x16ac `u8[40]` "block bypass follows snapshots" per position
  (default 1), +0x16d5 parameter-entry count, +0x16d6 Command Center entry count, **+0x16d7 the current snapshot =
  `0x2818f2b3`**, +0x16d8 the previous one (Snapshot Reselect toggles back to it), +0x16dc a spare record used as the
  clipboard, +0x19b0 recall in progress (edits are not recorded), +0x19b1 preset load in progress (select returns 0
  at once). [verified offline] +0x19b2 / +0x19b3 the snapshot asked for by a CC 69 right after a Program Change
  (used by the pending load, midi.md), +0x19b4 the Spillover shift flag (below), +0x19b6 / +0x19fe scratch buffers
  for footswitch swaps.
- **Record layout** (offsets from the record). [verified offline, emulated]
  - +0x000 `u8[40]` block state per position (**1 = bypassed, 0 = on**); +0x028 a second copy used by Preset Spillover (below). A
    position is `dsp*20 + p`; p 0, 9 and 19 (inputs and outputs) are not used; p 10 is handled per DSP
    (`0x2813a0c8` / `0x2814849c`).
  - +0x050 64 parameter entries of 7 bytes {controller index (0x40 = empty), tag, u32 value, footswitch LED state}.
    The same controller index sits in the same slot in all 8 records.
  - +0x210 19 Command Center entries of 9 bytes {slot id (0x18 = empty), 7 message bytes, state}. One entry per
    Command Center slot 0..18 (Instant 1-6, FS1-12, the EXP toe).
  - +0x2bb used flag (0 until the snapshot is first used or edited), +0x2bc custom-name flag, **+0x2c0 f32 tempo**
    (default 120.0), **+0x2c4 the LED colour index**, +0x2c5 the EXP toe state (default 2), **+0x2c6 the name**
    ("SNAPSHOT n" by default, 10 visible characters).
- **Polarity.** [verified offline] A record byte of 1 means the block is bypassed. Recall reads the live state with
  `0x2813a7ec` (through `0x2813d660`, which returns 1 when the element is bypassed) and, for a position that
  differs, passes the record byte as the "bypassed" argument of `0x281483d0` / `0x2814849c` (footswitches.md). In the
  DSP element itself bit 0 of +0x20 = 1 means on: `appDsp_setElementEnabled 0x2811f078` sets it from its "on"
  argument and sends the DSP's bypass parameter as the inverse, and `0x2811f20c` returns the bit as it is (1 = on).
  The serializer writes the inverse of the record byte, so the preset file holds each position as [false, on]
  (normal form).
- **LED colour (+0x2c4).** [verified offline] Index 0..11 with the footswitch colour names (0 Auto, 1 White, 2 Red
  ... 11 Off; footswitches.md); for record n it sits at model +0x2d0 + n*0x2d4. In snapshot footswitch mode the
  painters (`0x280b544c`, `0x280b32f0`) light the selected snapshot's
  ring in its colour (`0x280bdef0(fsModel, idx, 1)`; Auto gives the stock default ring colour); an unselected
  snapshot's ring is lit dim only when its index is not 0 and Global Setting 25 LED Ring Brightness is Dim/Bright
  (perform view +0xb7), else off. The strip title is the snapshot name. Set by HX Edit command 0x62 and by a knob on
  the unit (`0x280ceea4` item kind 2: stepped by the turn and kept to 0..11; paint `0x280ce8c8` shows the colour
  name). `0x280db1b0(model, n, idx)` writes it and posts 0x44119 {n}; `0x280db1dc(model, n)` reads it.
- **EXP toe state (+0x2c5).** [verified offline] 1 = EXP 1, 2 = EXP 2. `0x280b4e44` stores it through `0x280dc07c`
  whenever the toe state changes (unless Snapshot Edits = Discard); recall ends by passing it back to `0x280b4e44`
  when it is not 0.
- **Seen on a unit.** [verified on a unit, 2026-12-01, read-only memory reads] The model read back with eight
  records named "SNAPSHOT 1".."SNAPSHOT 8", tempo 120.0, EXP toggle 2, colour 0, current snapshot 0 at
  `0x2818f2b3`, and a parameter-entry count of 2: the same as the number of controller assignments in use
  (controllers.md); both of those entries had Snapshot Control On. `0x2818f624` read 0 (a normal preset).
- **What a snapshot holds.** [verified offline] The parameter list holds **every parameter that has a controller
  assignment** (controllers.md, model `0x28180750`). A new assignment adds an entry to all 8 records
  (`0x280d9c34`, at most 64); clearing it removes the entry from all 8 (`0x280da8d4`). On recall a parameter or
  setting entry is applied when its controller is Snapshots (19) or None; an EXP 1-3 entry only when that pedal's
  position setting (66, 71, 72) is 0 = Per Snapshot; a Variax, footswitch or MIDI CC entry (sources 4..18) unless
  its **Snapshot Control** is Off.
- **Snapshot Control.** [verified offline] The flag is in the controller-assignment entry, not in the snapshot
  record: +0x40 for a parameter entry (kind 0), +0x32 for a setting entry (kind 1), 1 = Off. It is the Controller
  Assign page's "Snapshot Control" knob (paint `0x2807d45c`: 0 shows On, 1 Off; turn `0x2807e770`: left sets Off,
  right On, then marks the preset edited and notifies HX Edit through `0x280a8c10`). The knob is shown only for
  sources 4..18.
- **Command Center entries.** [verified offline] `0x280daafc(model, slot 0..18, state)`: if the current record
  already has an entry for the slot, it copies the slot's 7 parameters from the Command Center model (+0x8c +
  7*slot) and the state (for types 2, 7, 11, 12, and 5 on footswitch slots) and marks the record used, unless
  Snapshot Edits = Discard; otherwise it appends the entry to all 8 records with the same bytes and state (count
  +1). `0x280dbbcc(model, slot)` returns the state byte of the slot's entry in the current record under the model
  mutex (0 when absent).
- **Recording edits.** [verified offline] The listener `0x280d9fa4` (run on the event-bus task 30) stores block
  bypass changes, parameter changes and setting changes (including the Preset BPM when Tempo Select is Per
  Snapshot) into the current record, except while a recall is in progress, for changes made by recall itself, or
  when **Snapshot Edits** (setting 73) is 1 = Discard. On preset load it suspends, then resumes and takes a backup.
  Before a preset is saved, stock code calls `0x280dbd18(model)`, which copies the live state into the current
  record.
- **Parameter notices.** [verified offline] For a parameter-changed notice (0x1406) the listener finds the
  parameter's kind-0 controller entry (`0x280a80fc`: any source, same position, model A / B and parameter) and
  calls `0x280d9c34`: it stores the posted value as that entry's value in the current record and marks the record
  used, or, when the record set has no entry for that controller yet, appends one to all 8 records. Discard skips
  only the update of an existing entry. The notice that the Controller Assign knob posts while its min / max is
  dialled (core_stepGivenValue, [helixcore.md](helixcore.md)) is recorded the same way.
- **Recall.** [verified offline, emulated] `0x280db1ec(model, n)`, n 0..7, returns 0 or a negative error. It takes
  the model mutex, and each HelixCore call takes the core lock, so it can run from the UI, MIDI or USB task; do not
  call it while holding the model mutex. Order: notice 0x44113; block on/off per position through `0x281483d0` /
  `0x2814849c` (a block whose bypass is driven by a Variax knob, or by an EXP pedal whose position setting is not 0,
  is left alone); parameter and setting entries through `0x2813abdc` or the settings setter; the tempo (through
  setting 16, inside the tempo bracket) only when Tempo Select is Per Snapshot and external MIDI clock is not
  driving the tempo; Command Center entries; the EXP toe state. It posts 0x44118 on an error and 0x44115 when an
  unused target was filled by copying.
- **Command Center entries on recall.** [verified offline] A footswitch-slot entry fires only when its bytes differ
  from the previous snapshot's, by type: 2 CC toggle `0x280a1a90`, 5 Note On `0x280a2020`, 7 Ext Amp `0x280a1b9c`,
  11 CV toggle `0x280a1b28`, 12 Hotkey `0x280a1c4c`. Instant 1-6 entries fire through `0x280a25c4(cc, slot, 1)` when
  they changed; with setting 79 Duplicate PC Send on, an Instant Bank/Prog entry (type 0x13) is sent on every
  snapshot change even when unchanged. HX Preset (14) entries are skipped. The Instant wait is armed at a tenth of
  the shown time here (controllers.md).
- **Snapshot CC Send** (setting 135). [verified offline] When it is 1, a snapshot change sends CC 69 = the snapshot
  number on the base channel and marks the preset edited (unless a preset load is busy; preset_load_save.md).
- **Re-selecting the current snapshot** [verified offline] with Send MIDI Clock (setting 76) on restarts the
  outgoing clock (FC, then FA; midi.md) before Snapshot Reselect (setting 103) is checked.
- **After recall.** [verified offline] **It does not repaint**: HX Edit's paste path calls `0x28092998` (view),
  `0x280929f8` (layer) and `0x28092a60` afterwards, and a feature should too. HX Edit hears of it through events
  0xc02 (start) and 0xd02 (end); app notices go through `0x280ea058`. Reading the current snapshot: the byte
  `0x2818f2b3` or `0x280dbbc0(model)` (no lock).
- **Copy, swap, rename.** [verified offline, emulated] `0x280d9570(model, dst, src, 1)` copies a whole record (name
  and colour included), `0x280d9680(model, a, b)` swaps two (the current index follows), `0x280dbc54(model, n, str)`
  renames (10 characters, sets the custom flag), `0x280dbc44(model, n)` returns the name. [verified offline]
  `0x280dbc94` restores the default name; `0x280d95d0` / `0x280d9624` copy to / paste from the clipboard. Re-select
  the current snapshot afterwards, as the UI does, to apply the result. Notices: 0x44114 rename, 0x44115 copy,
  0x44116 swap, 0x4411b default name.
- **The confirm layer.** [verified offline] The layer-9 inspector `0x280d8594` performs its kind (+0x1c) on knob 6
  and cancels on knob 1: 0 copy snapshot (+0xc to +0xd) then select the target, 1 swap then select, 2 swap all
  assignments of two footswitches (`0x280bcb90`: slots, nodes, controller links, and the two switches' snapshot
  Command Center entries through `0x280daf0c` save / `0x280db018` restore), 3 toggle setting 117 (swap up / down
  switches), 4 clear all favourites, 5 setting 128 Preset Spillover = 1, 6 setting 128 = 0 and reload the preset.
- **Other calls.** [verified offline] `0x280db14c(model, pos, flag)` sets "follows snapshots" for a position (copies
  the live on/off into all 8 records); `0x280db13c` reads it. The edit page's "Snapshot Bypass" knob and editor
  command 0x66 set this flag. `0x280d9a68` resets all records (preset load paths);
  `0x280d8efc(model, rec, name)` resets one (tempo 120, colour 0, toe 2, empty lists, the split states read from the
  core).
- **In the preset.** [verified offline, emulated] `0x280dc214` writes the model under preset key 10 (from the preset
  writer `0x280fba40`): {6 current, 7 Command Center count, 8 parameter count, 9 positions (40), 10 the 8 records
  (0 used, 1 Command Center list, 2 parameter list, 3 block states, 4 name, 14 custom flag, 5 tempo, 11 toe state,
  12 colour), 13 the follow flags}. In the compact form (the raw-cache file) record keys 1, 2 and 3 and key 13 are
  raw bins: the Command Center list (19 x 9 bytes), the parameter list (64 x 7 bytes, some int values remapped for
  controller targets the core flags), the block states as a 16-byte bit mask and the 40 follow flags. In the mask,
  bytes 0..7 are zero (and ignored on load), the little-endian word at byte 8 holds positions 0..19 in bits 0..19
  and the word at byte 12 positions 20..39, a set bit meaning on (emulated on the stock serializer's output). An
  8-byte mask loads as all off. `0x280dc8e4(model, pointer to key byte 10, length, 0)` reads either form back: it
  first resets all 8 records (`0x280d8efc`), ignores key 9 and returns 0 or more on success. Emulated on the
  serializer's own output, every record field, the follow flags, the counts and the current index come back
  identical in both forms; a preset stored by a unit (normal form) parses with no error.
- **Rules for a tool that writes key 10.** [verified offline: `0x280dc8e4` read in full and emulated on a unit's
  preset and 40 altered copies] Records or keys that are left out keep the reset defaults (tempo 120, colour 0,
  toe 2, empty lists, the default name, block states from the core's split state).
  - Top-level keys: only 6 (current, 0..7), 7 (Command Center entry count, at most 19), 8 (parameter entry count,
    at most 64), 9 (read and ignored), 10 and 13. Any other key ends the parse with -3.
  - Key 10: an array of at most 8 record maps; record n goes to record n. Record keys: only 0, 1, 2, 3, 4, 5, 11,
    12 and 14. Any other key ends the parse with -3, and the records after it keep their defaults.
  - Key 1, Command Center list: an array of at most 19 entries, each exactly `[slot, state, payload]`, where the
    payload is an array of up to 7 bytes (entry bytes 1..7) or, in older files, one number that the parser puts at
    a byte chosen by the slot's Command Center type (table `0x280dd560`). The raw form is the record's 19 x 9-byte
    list.
  - Key 2, parameter list: entries `[value]`, `[index, value]` or `[flag, index, value]`, at most 64; a value is a
    float32, an int, a bool or nil (no strings, and floats as float32 only). The raw form is the record's 64 x
    7-byte list. Both forms end with `0x280d8dac(record, 1)`, which converts back the int values of entries whose
    controller targets a parameter the core flags (`0x281380d4`), the inverse of the conversion on save.
  - Key 3, block states: an array16 of exactly 40 entries is read by position, each `[x, on]` (or `[on]`), the last
    element true = on; the record stores the inverse (1 = bypassed). An array of any other length is read as
    `[address, on]` pairs, each address looked up to a position (older files; nil or bool addresses are skipped).
    The raw form is the 16-byte mask above.
  - Key 4, name: a string of at most 10 characters followed by a zero byte; the parser copies the first 11 bytes
    raw, so a name written without its zero byte only overwrites the start of the default name.
  - Key 5, tempo: a float (float32 or float64); any other type stores 0.0.
  - Key 13, follow flags: an array of bools (the first n flags; the rest stay 1) or a 40-byte raw string.

### Preset Spillover

- [verified offline] `0x2818f624` is the RAM mirror of setting 128 **Preset Spillover**, copied by `0x2809308c`
  (with the other mirrored settings) and written 1 / 0 by the confirm layer kinds 5 / 6. `0x28093ed0` is the DSP
  (0 / 1) the preset is live on in Spillover, flipped by `preset_load` through `0x28091e94` (read by `0x28091e88`).
- [verified offline] With Spillover on, recall walks only the live DSP's positions (live*20 .. live*20+19); with it
  off, all 40.
- [verified offline] After a load, at boot and after a save, `0x280dc0d8` copies each record's 40 on/off bytes to
  +0x28 and, when the live DSP is 1, copies positions 0..19 onto 20..39 (model +0x19b4 = 1). Before serializing,
  the preset writers call `0x280dc134`, which moves 20..39 back to 0..19 and restores 20..39 from +0x28. So the
  preset file always holds the preset as if it ran on DSP 0.

### Tempo

- **Settings.** [verified offline] 14 Tempo Select (0 Per Snapshot, 1 Per Preset, 2 Global), 15 Global BPM, 16 Preset
  BPM, 13 Receive MIDI Clock, 76 Send MIDI Clock, 73 Snapshot Edits, 103 Snapshot Reselect.
- **Read the BPM.** [verified offline] `0x2813aefc(handle, out)`, with the HelixCore handle (0, returned by
  `0x28114a1c`, [helixcore.md](helixcore.md)), copies the effective tempo `{u8 3, f32 BPM}` under the core lock. In
  the core, +0x1268 is 1 for Global, +0x1269 holds the Global BPM and +0x126e the Preset BPM, each `{u8 3, f32}`
  (`0x2813c784` picks one). `0x28150828(15 or 16, out)` returns the setting (float at out+4).
- **Set the BPM.** [verified offline, emulated] `0x28150914(*(u32*)0x282c69b0, id, &{u8 3, pad[3], f32 bpm}, source)`
  with id 16 when Tempo Select is 0 or 1, or 15 when it is Global. It updates the store, sends the tempo to both DSPs
  and notifies listeners: `setting_set 0x2814f448` passes ids 15 / 16 to `0x2813ae68` (core value and DSP), which
  posts through `0x2813bb54` (slot 9, code 0x1909) on every write, changed or not; other ids notify through
  `0x2813b360` only when the value changed. So with Per Snapshot the
  snapshot listener stores the BPM into the current record's +0x2c0. Stock sources: 3 tap, 7 the tempo inspector
  knob, 0xc snapshot recall.
- **External MIDI clock.** [verified offline] `0x2818a32c` is 1 while incoming MIDI clock drives the tempo (shown as
  "External" by the tempo inspector, and the editor's 0x63 status). While it is set, a write of id 15 / 16 from any
  source other than 0xe only updates the store: no DSP send and no notice, so the snapshot listener does not record
  it.
- **The MIDI clock chain.** [verified offline: read from the MIDI handlers to the listeners] The two MIDI receive
  handlers queue the real-time bytes on a ring: FA / FB (start, continue), FC (stop) and every F8 (clock tick, with
  its time in microseconds), tagged with the port (0 USB, 1 DIN). A task (`0x2809c660`) feeds them into one clock
  tracker per port, which turns F8 timing into a BPM (kept only between 18 and 300) and also notices when the F8
  bytes stop: a check every 500 ms (task `0x2809c730`) reports "clock lost" when no F8 came in since the previous
  check, so about 0.5 to 1 s after the clock stops. A third task (`0x2809c788`) hands the tracker's events to four
  listener lists of the clock receiver `0x28195624`, which app init fills through `0x2809cc18(list, cb, node)`. The
  list numbers are not the kinds the handlers tag ring entries with (FC is ring kind 2, and nothing posts ring kind
  1):
  - list 0, start / continue (FA / FB): `0x2809086c` sets the flag;
  - list 1, stop (FC): `0x28090b08` clears it and resends the stored tempo;
  - list 2, clock lost: `0x28090970`, the same body as list 1;
  - list 3, tempo from the clock: `0x28090ca0` sets the flag if it is clear and writes the BPM inside the tempo
    bracket.
  Each acts only when the port is allowed by Receive MIDI Clock (mirror `0x28188e98`: 1 DIN, 2 USB, 3 both) and
  posts 0x411b when the flag changes. A change of setting 13 also clears it.
- **Wrap tempo changes in the bracket.** [verified offline] `0x28148154(handle, 1)` before and `(handle, 0)` after,
  as tap, recall and the clock tempo listener do. [verified on a unit] A tempo send without it shifts the delay
  pitch with Tap Tempo Pitch = Transparent (FINDINGS 2026-11-15, the clock-stop bug).
- **Tap.** [verified offline, emulated] `0x280dd7c8()` takes no arguments. While external MIDI clock drives the
  tempo (`0x2818a32c`), it only sends the tap event (DSP message sub 0x11, `0x281481d0`) to the DSPs and changes no
  setting.
  Otherwise it averages the last 8 intervals at most, BPM = 60,000,000 / average microseconds, clamped to 40..240;
  a gap over about 1.71 s starts over; the result goes to setting 16 (15 when Global) with source 3, inside the
  bracket. Emulated: four taps 500 ms apart give **120.0**. State: count `0x281b9f44`, intervals `0x281b9f48`, last
  tap time `0x281b9f70`. The tempo inspector is `0x280ddaf0` (paint) / `0x280ddd74` (knobs).
- **The TAP ring.** [verified offline] Task 29 (`0x280dd590`, a 1 ms loop) blinks footswitch 11's ring (the TAP
  switch) every half beat while the flash flag `0x281b9b40` is set; the full conditions are in
  [kernel.md](kernel.md).

### Looper

- [verified offline] Looper blocks are kept in the list `0x281b8770` (mutex `0x281b8778`). `looper_command
  0x280c7604(cmd)` acts on every looper block. Commands: 0 stop (`0x280c6d3c`), 1 play (`0x280c6c80`), 2 record
  (`0x280c67a8`), 3 overdub (`0x280c6b40`), 4 play once (`0x280c6dec`), 5 / 6 set looper +0x62 to 0 / 1, 7 / 8 set
  looper +0x61 to 1 / 0, 9 undo (`0x280c6e90`), 10 show the looper footswitch mode, 11 leave it. Commands 5 / 6 are
  reverse off / on and 7 / 8 half speed on / off (below).
- [verified offline] `looper_sendParam 0x280c622c(code)` turns an operation into a write of one looper model
  parameter through helixCore_setParam (tables `0x280c78dc` parameter index / `0x280c78ec` value; parameter names
  from the model database): PendingState (9) = 1 stop, 2 play once, 3 play, 4 record (0 is the default, no
  request); OverdubEnable (6) 1 / 0; Slow (4) 1 / 0; Reverse (5) 1 / 0; Once (7) 1 / 0; Undo (8) 1. The four
  shuffling looper models 0x23a, 0x23b, 0x268 and 0x269 use one parameter of their own and handle only send codes
  0, 2, 3, 13 and 14; for them reverse and half speed only change the stored bytes.
- [verified offline] Looper state (+0x56): 0 stopped, 1 playing, 2 recording, 3 overdubbing, 5 play once, 6 play
  once with overdub. State listeners are in `0x281b8768` (mutex `0x281b8760`), called by `0x280c61f4(state, ctx)`.
- [verified offline] MIDI in: CC 60 value 64 or more record, below 64 overdub; CC 61 64+ play, below stop; CC 62 64+
  play once; CC 63 64+ undo; CC 65 reverse: below 64 command 5 (+0x62 = 0, Reverse = 0, forward), 64+ command 6
  (+0x62 = 1, Reverse = 1); CC 66 half speed: below 64 command 8 (+0x61 = 0, Slow = 0, full speed), 64+ command 7
  (+0x61 = 1, Slow = 1); CC 67 (deferred to the app task) 64+ command 10, below 64 command 11.
- [verified offline] MIDI out: the six operations echo stop CC 61 = 0, play CC 61 = 127, record CC 60 = 127,
  overdub CC 60 = 0, play once CC 62 = 127, undo CC 63 = 127 (through `midiIO_send`). Commands 5-8 send nothing, so
  only CC 60-63 are echoed.
- [verified offline] Entry points from outside: MIDI CC 60-63, 65-67, the footswitch function types 0xf..0x14, and
  Command Center types 16/17.

## Hook points

- **Recall a snapshot**: `0x280db1ec(0x2818dbdc, n)`, then repaint with `0x28092998`, `0x280929f8`, `0x28092a60`.
  Do not hold the model mutex. [verified offline]
- **Set a snapshot's LED colour**: `0x280db1b0(0x2818dbdc, n, idx 0..11)`, then re-show as editor command 0x62 does
  (`0x28092998`, `0x28092a60`). It is saved with the preset (record key 12). [verified offline]
- **Set the tempo**: `0x28150914` with the bracket `0x28148154` around it (Tempo, above). [verified offline]

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#snapshots) (U-SNAP-1).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2807d45c` | ctrlAssignInsp_paintSnapshotControl | H | Snapshot\nControl knob: On when the controller entry's flag (+0x40 kind 0, +0x32 kind 1) is 0, Off when 1; only for sources 4..18 |
| `0x2807e770` | ctrlAssignInsp_turnSnapshotControl | H | (view, dir): dir < 0 sets the entry flag 1 (Off), dir > 0 clears it (On); marks the preset edited, notifies 0x280a8c10 |
| `0x2809086c` | app_onClockStart | H | clock list 0 listener: MIDI Start / Continue (FA / FB) on a port allowed by Receive MIDI Clock (mirror 0x28188e98: 1 port 1, 2 port 0, 3 both): 0x2818a32c = 1, posts 0x411b on change |
| `0x28090970` | app_onClockLost | H | clock list 2 listener: clock lost (no F8 for 0.5..1 s while running): same body as 0x28090b08 |
| `0x28090b08` | app_onClockStop | H | clock list 1 listener: Stop (FC): 0x2818a32c = 0, posts 0x411b on change, sends the stored preset or global tempo again |
| `0x28090ca0` | app_onClockTempo | H | list 3 listener: BPM float from F8 timing, clamped to 20..max; sets 0x2818a32c if clear; sends tempo bracketed by 0x28148154 |
| `0x28092998` | app_reshowView | H | mask bit 0 |
| `0x280929f8` | app_reshowLayer | H | mask bit 1 |
| `0x2809308c` | app_mirrorSettings | H | copies settings into RAM mirrors: 128 -> 0x2818f624, 14 -> 0x2818f6a8, 13 -> 0x28188e98, 77 -> 0x28188eb4, 9 -> 0x28188e7c, 76 -> 0x2809ce84, 11 -> 0x28110674, 66/71/72 -> 0x2818a2e8\[0..2\] |
| `0x28093ed0` | g_spilloverLiveDsp | H | DSP (0/1) the Spillover preset is live on; read by 0x28091e88, flipped by 0x28091e94 from preset_load |
| `0x2809c660` | midiClkIn_drain | H | task 32: 8-byte events {port, kind 0..3, -, -, u32 time} -> 0x2811193c / 0x281119b4 / 0x281119f0(time) / 0x28111978 on clock-in instance +0x24 (port 0) or +0x24c (port 1) |
| `0x2809c730` | midiClk_timeoutTask | H | every 500 ms sends event 9 (uptime us) to every tracker (0x281118e8) |
| `0x2809c788` | midiClk_notifyTask | H | ring 0x28196a18 (12-B {port, -, event{kind, -, value}}): tracker kind 0/2 -> list 0, 1 -> list 1, 3 -> list 2, 4 -> list 3 with tenths/10 as float |
| `0x2809cc18` | midiClk_addListener | H | (list 0..3, cb, node): links a listener into the clock receiver's list (0 start, 1 stop, 2 clock lost, 3 tempo); app init registers 0x2809086d, 0x28090b09, 0x28090971, 0x28090ca1 |
| `0x280a1c4c` | cc_fireHotkey | H | (cc, slot, pressed): key +0x90, three modifier picks +0x8d..+0x8f -> 0x2809c4d8; release 0x2809c580 (EXP toe slot releases at once) |
| `0x280a1d00` | cc_snapshotCommand | H | command-center action byte: 1 next, 2 previous, >=3 select (byte-3) |
| `0x280a2020` | cc_fireSwitch | H | (cc, slot, pressed, ?): runs a footswitch or toe command on press / release (CC, CC toggle, Bank/Prog, Note, MMC, Ext Amp, CV out, Hotkey, HX snapshot / looper); callers found 0x280b52bc, 0x280db1ec |
| `0x280a25c4` | cc_fireInstant | H | (cc, slot, useWait): arms timer = wait param x 5 ms (UI shows x 50 ms); only caller snapshot_select |
| `0x280a80fc` | ctrl_findParamEntry | H | (ctrlModel, position, modelB, -, paramWord, paramByte, *index): first used kind-0 entry matching; returns entry (model+0x14C+0x48*i) or 0 |
| `0x280b4e44` | expToe_setState | H | (view, 0/1/2, 3 refresh): +0x41 (+0x42 last nonzero), EXP strip labels, 0x410a on change, 0x280dc07c when nonzero |
| `0x280b544c` | fsPerf_paintSnapshotLayout | H | snapshot footswitch mode: per snapshot ring = selected: lit in its colour (default colour when 0), unselected: dim colour if colour != 0 and view +0xb7, else off; strip title = snapshot name, camera icon 2n / 2n+1 |
| `0x280bcb90` | fsStomp_swapSwitches | H | (fsModel, a, b): swaps two switches' slots and node arrays, re-links their controller entries, swaps their snapshot CC entries, posts 0xc10c; confirm panel kind 2 |
| `0x280bdef0` | fsStompModel_ledColour | H | (model, colour index, on) -> colour as 0x00BBGGRR (the form 0x2808a17c takes): bright or dim variant |
| `0x280c61f4` | looper_onDspState | H | DSP subscription callback (set via HelixCore_2813a450): calls each list 0x281b8768 node's cb (0x280c68bc) under mutex 0x281b8760; DSP receive task |
| `0x280c622c` | looper_sendParam | H | (code): standard loopers: parameter and value from tables 0x280c78dc / 0x280c78ec through helixCore_setParam (PendingState 1 stop / 2 play once / 3 play / 4 record, OverdubEnable, Slow, Reverse, Once, Undo); shuffling loopers: codes 0, 2, 3, 13, 14 only |
| `0x280c67a8` | looper_record | H | command 2: record (state 2); echoes CC 60 = 127 |
| `0x280c6b40` | looper_overdub | H | command 3: overdub toggle (1 <-> 3, 5 <-> 6, record -> overdub); echoes CC 60 = 0 |
| `0x280c6c80` | looper_play | H | command 1: play (from record / overdub / play once -> state 1); echoes CC 61 = 127 |
| `0x280c6d3c` | looper_stop | H | command 0: stop; state +0x56 = 0; echoes CC 61 = 0 |
| `0x280c6dec` | looper_playOnce | H | command 4: play once (state 5, or 6 with overdub); echoes CC 62 = 127 |
| `0x280c6e90` | looper_undo | H | command 9: undo; echoes CC 63 = 127 |
| `0x280c7604` | looper_command | H | commands: 0 stop, 1 play, 2 record, 3 overdub, 4 play once, 5/6 reverse off / on (CC 65), 7/8 half speed on / off (CC 66), 9 undo, 10 show the looper footswitch mode, 11 leave it (CC 67) |
| `0x280c78dc` | looper_cmdParamTable | H | 13 bytes {9,9,9,9,6,6,4,4,5,5,7,7,8}: PendingState, OverdubEnable, Slow, Reverse, Once, Undo |
| `0x280c78ec` | looper_cmdValueTable | H | 13 words {1,2,3,4,1,0,1,0,1,0,1,0,1}: PendingState 1 stop, 2 play once, 3 play, 4 record |
| `0x280ce8c8` | insp_colourKnobPaint | H | shows the footswitch (kind 1) or snapshot (kind 2) colour on knob 5: bar = index / 11, text = colour name (0x280bdee4) |
| `0x280ceea4` | insp_colourKnobTurn | H | knob handler: item kind 1 footswitch colour, kind 2 snapshot colour (0x280db1b0, clamped 0..11), then repaints the footswitches |
| `0x280d8594` | confirm_onKey | H | layer 9: knob 6 performs kind +0x1c: 0 copy snapshot + select, 1 swap + select, 2 swap footswitches, 3 toggle setting 117, 4 clear favourites, 5 setting 128 = 1, 6 setting 128 = 0 + reload preset; knob 1 cancel |
| `0x280d8dac` | snapshot_convertParamValues | H | (record, dir): for entries whose controller targets a parameter the core flags (0x281380d4), converts tag-2 int values (dir 1 load: inverse of dir 0 save, 0x28138164) |
| `0x280d8efc` | snapshot_initRecord | H | (model, rec, name): tempo 120, used / custom 0, colour 0, toe 2, on/off 0 except the split positions (read from the core), empty param (0x40) and CC (0x18) lists, name |
| `0x280d9570` | snapshot_copy | H | (model, dst, src, full) dst,src<8 -> copyRecord, notify 0x44115 {src,dst}; used by 'Copy Snapshot' (0x280d8594 case 0, full=1) and select |
| `0x280d95d0` | snapshot_copyToClipboard | H | current record -> clipboard model+0x16dc (editor cmd 0x5a 'Z') |
| `0x280d9624` | snapshot_pasteClipboard | H | clipboard -> current record (editor cmd 0x5a '\['; the caller then re-selects the current snapshot) |
| `0x280d9680` | snapshot_swap | H | (model, a, b): swap two whole records (blocks, entries, tempo, LED, pedal, name, custom flag), both marked valid, current index follows, notify 0x44116 |
| `0x280d9a68` | snapshot_resetAll | H | clear both entry counts, all positions follow snapshot, re-init all 8 records with default names (preset load paths) |
| `0x280d9c34` | snapshot_recordCtrlValue | H | (model, ctrlIndex, value5): Snapshot Edits Recall: overwrite the current record's entry and mark used; Discard: no change; no entry: append to all 8 records (+ LED state for footswitch sources) |
| `0x280d9fa4` | snapshot_coreListener | H | model+0 listener: preset load 1/5 suspend, 1/6 resume + backup; 2/0xd clears recall flag; kind 5 bypass events store block on/off (ignored while recalling or source 4); kind 6 param events and kind 9 setting events -> recordParam; ... |
| `0x280da8d4` | snapshot_removeParam | H | (model, ctlIdx): delete that param entry from all 8 records, shift the rest, count-1 (called when a controller assignment is cleared) |
| `0x280daafc` | snapshot_addCc | H | (model, slot 0..18, state): known slot -> copy the slot's 7 params and state into the current record (not when Snapshot Edits = Discard); new slot -> append to all 8 records, count +1 |
| `0x280daf0c` | snapshot_fsSwapSave | H | (model, fsA, fsB): saves both switches' CC entries (slot fs+6) of all 8 records into +0x19b6 / +0x19fe |
| `0x280db018` | snapshot_fsSwapRestore | H | writes the saved entries back crosswise (A gets B's, B gets A's) |
| `0x280db13c` | snapshot_getBlockFollows | H | (model, pos) -> model+0x16ac\[pos\] (pos>=40 -> 1) |
| `0x280db14c` | snapshot_setBlockFollows | H | (model, pos, flag): model+0x16ac\[pos\]=flag, copies live block on/off into all 8 records, hdi event 0xe02, notify 0x4411a if changed (editor cmd 0x66, edit inspector) |
| `0x280db1b0` | snapshot_setLedColor | H | (model, n, idx 0..11) writes record +0x2c4 (model +0x2d0+n*0x2d4), posts 0x44119 {n}; editor 0x62 and the colour knob 0x280ceea4 |
| `0x280db1dc` | snapshot_getLedColor | H | (model, n) -> colour index; read by the snapshot-mode ring painter 0x280b544c and the colour knob paint 0x280ce8c8 |
| `0x280db1ec` | snapshot_select | H | select / recall snapshot (model, n < 8) -> 0 or -0x2e; per position sets block bypass, parameter entries, tempo (Tempo Select = Per Snapshot) and Command Center entries; own mutex model+4 |
| `0x280dbbc0` | snapshot_getCurrent | H | returns model+0x16d7 (no lock); 17 callers |
| `0x280dbbcc` | snapshot_getCcState | H | (model, slot) -> state byte of that slot's entry in the current record, 0 if absent; takes the model mutex |
| `0x280dbc44` | snapshot_getName | H | (model, n) -> &name (model+n*0x2d4+0x2d2), NUL-terminated <=10 chars |
| `0x280dbc54` | snapshot_rename | H | (model, n, name): copies the first 10 characters into snapshot n's name |
| `0x280dbc94` | snapshot_resetName | H | custom flag=0, name back to 'SNAPSHOT n+1', notify 0x4411b |
| `0x280dbd18` | snapshot_captureLive | H | before preset save (editor 0x45-0x47, save view): copy live block on/off, param values, CC states, Preset BPM (if Per Snapshot) and EXP toggle into the current record |
| `0x280dc07c` | snapshot_setPedalState | H | stores the EXP toe state 1 / 2 into the current record +0x2c5 unless Snapshot Edits = Discard; called by 0x280b4e44; recalled at the end of select |
| `0x280dc0d8` | snapshot_spilloverShift | H | backup each record's 40 on/off bytes to +0x28; if the live DSP is 1 copy 0..19 onto 20..39; +0x19b4 = 1 |
| `0x280dc134` | snapshot_spilloverUnshift | H | if the live DSP is 1: 20..39 -> 0..19 and 20..39 restored from the backup; +0x19b4 = 0 (preset writers, before serializing) |
| `0x280dc178` | snapshotModel_init | H | boot constructor (app init 0x280933bc): clear 0x1a48 B, mutexes, listener ptr, all positions follow snapshot, names 'SNAPSHOT n', tempo 120, empty lists |
| `0x280dc214` | snapshot_serialize | H | msgpack map {6 current, 7 CC count, 8 parameter count, 9 40, 10 \[8 x {0 used, 1 CC list, 2 parameter list, 3 \[40 x \[false, on\]\], 4 name, 14 custom flag, 5 f32 tempo, 11 EXP toe state, 12 LED colour}\], 13 follow flags}; ... |
| `0x280dc8e4` | snapshot_deserialize | H | (model, ptr to key byte 10, len, 0): resets all records (0x280d8efc), parses normal and compact forms; exact round trip with 0x280dc214 in both forms; returns >= 0 on success |
| `0x280dd560` | snap_ccScalarOffsetTable | H | 11 words: byte offset (after byte 1) where an old-form scalar CC payload goes, by Command Center type 1..11 |
| `0x280dd590` | tempoLed_task | H | task 29: every 1 ms, while the app is ready, flash flag 0x281b9b40 is set and FS12's function type is 1, switches ring 11 lit / off every half beat (period in ms at 0x281b9b3c); ring off while overlay 1 or 2 shows |
| `0x280dd7c8` | tapTempo_onTap | H | tap: with external MIDI clock (0x2818a32c) only sends sub 0x11 (0x281481d0); else BPM from the average of up to the last 8 intervals, clamped 40..240, written to setting 16 (Tempo Select < 2) or 15 inside the tempo bracket |
| `0x280ddaf0` | tempoInsp_paintKnob | H | draws one tempo knob; shows "External" when mode flag 0x2818a32c set |
| `0x280ddd74` | tempoInsp_onKnob | H | steps the knob's setting and writes it through 0x28150914 source 7; locked for Tempo/BPM when mode flag set |
| `0x280ea058` | editor_postNotice | H | (id, 64-byte payload): job on pool 0x281c3b08 -> 0x280e9e9c calls subscribers whose mask & id != 0; dropped while 0x281c3b6c is set |
| `0x280fba40` | preset_serializeRest | H | key 3 (0x280c145c), key 4 (0x280aa63c), key 2 (0x280a35c4), key 5 (map16 of 86 settings ids from u16 table 0x280fef58, id 16 from the core), key 6 {0x62 selected block, 0x1a}, key 10 (0x280dc214), key 12 (128 IR MD5 cstrings) when an IR block exists; ... |
| `0x28114a1c` | current_preset | H | returns the HelixCore handle (0) stored at 0x284e66f8; thunk 0x281474c0 |
| `0x2811f078` | appDsp_setElementEnabled | H | (appDsp, element, on): element +0x20 bit 0 = on; sends the DSP bypass parameter as !on |
| `0x2811f20c` | appDsp_getElementEnabled | H | (appDsp, element, out): element +0x20 bit 0 as it is (1 = on) |
| `0x281380d4` | core_posIsIrBlock | H | (h, pos): true when the position is a block slot, the block is not empty (record+0 != -1) and its block type (record+0x44) is 0x13..0x15 (IR blocks); no lock; callers ctrl_apply, ctrl_savePreset, ctrl_loadPreset, midiIO_globalCC, snapshot_select |
| `0x2813a0c8` | core_getSplitBypass | H | (handle, dsp, &out): 1 when the split element is bypassed (its on bit clear), through core+0x10ac |
| `0x2813a7ec` | helixCore_getBlockBypassed | H | (h, pos, out): 1 when bypassed (bit 0 == 0) |
| `0x2813abdc` | helixCore_setParam | H | (h, pos, query {sel, paramIdx, kind}, packed5): sel -2 at a split / join position sets split / join parameters (notices 0x1506 / 0x1606); otherwise helixCoreInt_setBlockParam 0x2813f3f4 and notice 0x1406 when the value changed |
| `0x2813ae68` | helixCore_setGlobalDspSetting | H | (h, id, packed5): ready check, dsp_model_lock, coreInt_setGlobalSetting 0x2813c5e0, notice 0x1909 {id, value} through 0x2813bb54 on every call (no change test) |
| `0x2813aefc` | helixCore_getTempo | H | (core, out5) copies the effective tempo {u8 3, f32 BPM} under the core lock |
| `0x2813b360` | setting_postChange | H | (h, id, value8): dsp_model_lock, coreInt_valueToPacked 0x28143960, notice 0x1909 through 0x2813bb54; callers setting_set (only when the value changed), globalEQ_setOn |
| `0x2813bb54` | core_notifySetting | H | (core, id, value5): listener slot 9 code 0x1909 {+8 id, +0xA value}; no change test |
| `0x2813c784` | helixCore_tempoPtr | H | core+0x1268 u8 source (1=Global): returns core+0x1269 Global BPM else core+0x126e Preset BPM (each {u8 tag 3, f32}); written by 0x2813c5e0 for ids 14/15/16 |
| `0x2813d660` | coreInt_getBlockBypassed | H | (core, decoded pos, out): out = 1 when element +0x20 bit 0 is clear (block bypassed) |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, sub 0x10 to DSP 0 then DSP 1 via appDsp_sendTempoBracket |
| `0x281481d0` | core_sendTapEvent | H | (handle): ready check, core lock, sub 0x11 to DSP 0 then DSP 1; caller tapTempo_onTap 0x280dd7c8 |
| `0x281483d0` | core_setBlockBypassed | H | (h, pos, bypassed, source): same sense as 0x2813a894 |
| `0x2814849c` | core_setSplitBypassed | H | (handle, dsp < 2, bypassed, source): core lock, sets the split element core+0x10AC+dsp*0x54 on = !bypassed through appDsp_setBlockBypass, notice 0x1205 (0x2813b5a4) |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag 0x2818a32c is 0 or source is 0xe |
| `0x281567e0` | veneer_mutex_lock | H | veneer to 0x10089149; paired with unlock around store critical sections |
| `0x281569f8` | veneer_mutex_unlock | H | veneer to 0x10089169 |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list (bypass-threshold), +0x14c 64 entries x 0x48, +0x134c copy buffer (8 entries), +0x254c copy count ... |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x2818dbdc` | g_snapshotModel | H | snapshot model object, 0x1a48 B, returned by app_280928c4; +0 listener fn 0x280d9fa5, +4 mutex, +0xc 8 snapshot records of 0x2d4, +0x16ac u8\[40\] per-position 'bypass follows snapshot', +0x16d5 param-entry count, +0x16d6 CC-entry count, +0x16d7 current ... |
| `0x2818dbe8` | snapshotRecord[8] | H | record n at 0x2818dbe8+n*0x2d4 (model+0xc): +0 u8\[40\] block on/off per position, +0x28 u8\[40\] backup, +0x50 64x7 param entries {ctlIdx(0x40 free), tag, u32 value, u8 fs-state}, +0x210 19x9 CC entries {ccId(0x18 free), u8\[7\] msg, u8 state}, +0x2bb valid ... |
| `0x2818f2b3` | g_currentSnapshot | H | current snapshot index (snapshot model +0x16d7) |
| `0x2818f624` | g_presetSpillover | H | setting 128 Preset Spillover mirror; limits snapshot recall to the live DSP's 20 positions; written by 0x2809308c and 0x28091eb8 (confirm panel kind 6) |
| `0x28195624` | g_midiClockRx | H | clock receiver: +0 init, +1 started, +4+8k listener list k (0 start, 1 stop, 2 lost, 3 tempo), +0x24 / +0x24c tracker for port 0 / 1, +0x4ec / +0x4f4 their mutexes, +0x700 / +0xb08 task run flags |
| `0x281b9b40` | g_tapFlashOn | H | u8 TAP flash flag: set by 0x280dd6dc, cleared by 0x280dd73c; task 29 blinks ring 11 while it is set |
| `0x281b9f44` | g_tapState | H | tap state: 0x281b9f70 last tap us, 0x281b9f44 count, 0x281b9f48 u32\[8\] intervals, 0x281b9b42 armed, 0x281b9b43 ring full, 0x281b9b40 LED ring flashing |
