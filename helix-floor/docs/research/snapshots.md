# Snapshots, tempo and the looper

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
    chk -->|no| val{"record n used before?<br/>(+0x2bb)"}
    val -->|no| cp["copies the current snapshot into n<br/>nothing is sent to the DSP"]
    val -->|yes| app["block on/off per position<br/>parameter and setting entries<br/>tempo when Tempo Select = Per Snapshot<br/>Command Center entries that changed<br/>EXP toe state"]
    app --> cur["current snapshot byte 0x2818f2b3 = n"]
    cur --> rep["the caller repaints:<br/>0x28092998, 0x280929f8, 0x28092a60"]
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
  DSP element itself bit 0 of +0x20 = 1 means on: `appDsp_setBlockBypass 0x2811f078` sets it from its "on" argument
  and sends the DSP's bypass parameter as the inverse, and `0x2811f20c` returns it. The serializer writes the inverse
  of the record byte, so the preset file holds each position as [false, on] (normal form).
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
- **Recording edits.** [verified offline] The listener `0x280d9fa4` stores block bypass changes, parameter changes
  and setting changes (including the Preset BPM when Tempo Select is Per Snapshot) into the current record, except
  while a recall is in progress, for changes made by recall itself, or when **Snapshot Edits** (setting 73) is 1 =
  Discard. On preset load it suspends, then resumes and takes a backup. Before a preset is saved, stock code calls
  `0x280dbd18(model)`, which copies the live state into the current record.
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
  12 colour), 13 the follow flags}. In the compact form record keys 1, 2 and 3 and key 13 are raw bins: the Command
  Center list (19 x 9 bytes), the parameter list (64 x 7 bytes, some int values remapped for controller targets the
  core flags), the block states as a bit mask (positions 0..19 in bits 0..19 of one 32-bit word, 20..39 in the
  next) and the 40 follow flags. `0x280dc8e4(model, pointer to key byte 10, length, 0)` reads either form back:
  it first resets all 8 records (`0x280d8efc`), ignores key 9 and returns 0 or more on success. Emulated on the
  serializer's own output, every record field, the follow flags, the counts and the current index come back
  identical in both forms; a preset stored by a unit (normal form) parses with no error.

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
- **Read the BPM.** [verified offline] `0x2813aefc(core, out)` with core = `0x28114a1c()` (the current preset's core)
  copies the effective tempo `{u8 3, f32 BPM}` under the core lock. In the core, +0x1268 is 1 for Global, +0x1269
  holds the Global BPM and +0x126e the Preset BPM, each `{u8 3, f32}` (`0x2813c784` picks one). `0x28150828(15 or
  16, out)` returns the setting (float at out+4).
- **Set the BPM.** [verified offline, emulated] `0x28150914(*(u32*)0x282c69b0, id, &{u8 3, pad[3], f32 bpm}, source)`
  with id 16 when Tempo Select is 0 or 1, or 15 when it is Global. It updates the store, sends the tempo to both DSPs
  and notifies listeners: `setting_set 0x2814f448` passes ids 15 / 16 to `0x2813ae68` (core value and DSP), which
  posts through `0x2813bb54` (slot 9, code 0x1909); other ids notify through `0x2813b360`. So with Per Snapshot the
  snapshot listener stores the BPM into the current record's +0x2c0. Stock sources: 3 tap, 7 the tempo inspector
  knob, 0xc snapshot recall.
- **External MIDI clock.** [verified offline] `0x2818a32c` is 1 while incoming MIDI clock drives the tempo (shown as
  "External" by the tempo inspector, and the editor's 0x63 status). While it is set, a write of id 15 / 16 from any
  source other than 0xe only updates the store: no DSP send and no notice, so the snapshot listener does not record
  it. The listeners are registered in app init through `0x2809cc18(kind, cb, node)`: kind 0 start / continue (FA /
  FB, `0x2809086c`) sets it; kind 3 the tempo from the clock (`0x28090ca0`) sets it if needed and writes the BPM
  inside the tempo bracket; kind 2 stop (FC, `0x28090970`) and kind 1 (`0x28090b08`, raised by the clock receiver's
  sync code) clear it. Each acts only when the port is allowed by Receive MIDI Clock (mirror `0x28188e98`: 1 DIN, 2
  USB, 3 both) and posts 0x411b when the flag changes. A change of setting 13 also clears it.
- **Wrap tempo changes in the bracket.** `0x28148154(core, 1)` before and `(core, 0)` after, as tap and recall do.
  [verified on a unit] A tempo send without it shifts the delay pitch with Tap Tempo Pitch = Transparent (FINDINGS
  2026-11-15, the clock-stop bug).
- **Tap.** [verified offline, emulated] `0x280dd7c8()` takes no arguments: it averages the last 8 intervals at most,
  BPM = 60,000,000 / average microseconds, clamped to 40..240; a gap over about 1.71 s starts over. Emulated: four
  taps 500 ms apart give **120.0** to setting 16 (15 when Global). State: count `0x281b9f44`, intervals `0x281b9f48`,
  last tap time `0x281b9f70`. The tempo inspector is `0x280ddaf0` (paint) / `0x280ddd74` (knobs).

### Looper

- [verified offline] Looper blocks are kept in the list `0x281b8770` (mutex `0x281b8778`). `looper_command
  0x280c7604(cmd)` acts on every looper block. Commands: 0 stop (`0x280c6d3c`), 1 play (`0x280c6c80`), 2 record
  (`0x280c67a8`), 3 overdub (`0x280c6b40`), 4 play once (`0x280c6dec`), 5 / 6 set looper +0x62 to 0 / 1, 7 / 8 set
  looper +0x61 to 1 / 0, 9 undo (`0x280c6e90`), 10 show the looper footswitch mode, 11 leave it. `0x280c622c` turns
  a command into a parameter write (tables `0x280c78dc` index / `0x280c78ec` value); the four looper models
  0x23a, 0x23b, 0x268 and 0x269 take only commands 0-3, through a different parameter.
- [verified offline] Looper state (+0x56): 0 stopped, 1 playing, 2 recording, 3 overdubbing, 5 play once, 6 play
  once with overdub. State listeners are in `0x281b8768` (mutex `0x281b8760`), called by `0x280c61f4(state, ctx)`.
- [verified offline] MIDI in: CC 60 value 64 or more record, below 64 overdub; CC 61 64+ play, below stop; CC 62 64+
  play once; CC 63 64+ undo; CC 65 below 64 command 5, 64+ command 6; CC 66 below 64 command 8, 64+ command 7; CC 67
  (deferred to the app task) 64+ command 10, below 64 command 11. [inferred, from the published Helix CC list] CC 65
  is forward / reverse and CC 66 full / half speed.
- [verified offline] MIDI out: the six operations echo stop CC 61 = 0, play CC 61 = 127, record CC 60 = 127,
  overdub CC 60 = 0, play once CC 62 = 127, undo CC 63 = 127 (through `midiIO_send`). Commands 5-8 send nothing, so
  only CC 60-63 are echoed.
- Entry points from outside: MIDI CC 60-63, 65-67, the footswitch function types 0xf..0x14, and Command Center types
  16/17.

## Hook points

- **Recall a snapshot**: `0x280db1ec(0x2818dbdc, n)`, then repaint with `0x28092998`, `0x280929f8`, `0x28092a60`.
  Do not hold the model mutex. [verified offline]
- **Set a snapshot's LED colour**: `0x280db1b0(0x2818dbdc, n, idx 0..11)`, then re-show as editor command 0x62 does
  (`0x28092998`, `0x28092a60`). It is saved with the preset (record key 12). [verified offline]
- **Set the tempo**: `0x28150914` with the bracket `0x28148154` around it (Tempo, above). [verified offline]

## Open questions

- **Looper commands 5-8** (looper +0x61 / +0x62, CC 65 / 66): which is reverse and which is half speed is [inferred]
  from the published Helix CC list. Settle by sending CC 65 and CC 66 from a PC to a unit with a looper block and
  watching the looper's display.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2807d45c` | ctrlAssignInsp_paintSnapshotControl | H | Snapshot\nControl knob: On when the controller entry's flag (+0x40 kind 0, +0x32 kind 1) is 0, Off when 1; only for sources 4..18 |
| `0x2807e770` | ctrlAssignInsp_turnSnapshotControl | H | (view, dir): dir < 0 sets the entry flag 1 (Off), dir > 0 clears it (On); marks the preset edited, notifies 0x280a8c10 |
| `0x2809086c` | app_onClockStart | H | clock kind 0 (FA/FB) on a port allowed by Receive MIDI Clock (mirror 0x28188e98: 1 DIN, 2 USB, 3 both): flag 0x2818a32c = 1, posts 0x411b when it changed, refreshes the ... |
| `0x28090970` | app_onClockStop | H | clock kind 2 (FC): flag 0x2818a32c = 0, posts 0x411b when it changed, refreshes |
| `0x28090b08` | app_onClockKind1 | M | clock kind 1: flag 0x2818a32c = 0 like stop; producer of kind 1 (clock-sync task) not traced |
| `0x28090ca0` | app_onClockTempo | H | clock kind 3 (tempo from clock): sets the flag if 0 (0x411b, TAP ring on 0x280dd6dc), then writes the BPM inside the tempo bracket 0x28148154 |
| `0x28092998` | app_reshowView | H | mask bit 0 |
| `0x280929f8` | app_reshowLayer | H | mask bit 1 |
| `0x2809308c` | app_mirrorSettings | H | copies settings into RAM mirrors: 128 -> 0x2818f624, 14 -> 0x2818f6a8, 13 -> 0x28188e98, 77 -> 0x28188eb4, 9 -> 0x28188e7c, 76 -> 0x2809ce84, 11 -> 0x28110674, 66/71/72 ... |
| `0x28093ed0` | g_spilloverLiveDsp | H | DSP (0/1) the Spillover preset is live on; read by 0x28091e88, flipped by 0x28091e94 from preset_load |
| `0x2809cc18` | midiClk_addListener | H | (kind 0..3, cb, node) links a listener into the clock receiver's list +4+8*kind; app_init registers 3 -> 0x28090ca1, 0 -> 0x2809086d, 1 -> 0x28090b09, 2 -> 0x28090971 |
| `0x280a1c4c` | cc_fireHotkey | H | (cc, slot, pressed): key +0x90, three modifier picks +0x8d..+0x8f -> 0x2809c4d8; release 0x2809c580 (EXP toe slot releases at once) |
| `0x280a1d00` | cc_snapshotCommand | H | command-center action byte: 1 next, 2 previous, >=3 select (byte-3) |
| `0x280a2020` | cc_fireSwitch | H | (cc, slot, pressed, ?) footswitch/toe command on press/release: CC, CC toggle, Bank/Prog, Note on/off, MMC, Ext Amp outputs 0x36/0x37, CV out, Hotkey, HX ... |
| `0x280a25c4` | cc_fireInstant | H | (cc, slot, useWait): arms timer = wait param x 5 ms (UI shows x 50 ms); only caller snapshot_select |
| `0x280b4e44` | expToe_setState | H | (view, 0/1/2, 3 refresh): +0x41 (+0x42 last nonzero), EXP strip labels, 0x410a on change, 0x280dc07c when nonzero |
| `0x280b544c` | fsPerf_paintSnapshotLayout | H | snapshot footswitch mode: per snapshot ring = selected: lit in its colour (default colour when 0), unselected: dim colour if colour != 0 and view +0xb7, else off; strip ... |
| `0x280bcb90` | fsStomp_swapSwitches | H | (fsModel, a, b): swaps two switches' slots and node arrays, re-links their controller entries, swaps their snapshot CC entries, posts 0xc10c; confirm panel kind 2 |
| `0x280bdef0` | fsStompModel_ledColour | H | (model, colour index, on) -> RGB: bright or dim variant (e.g. ce,ff,6b / 0c,10,07) |
| `0x280c61f4` | looper_notifyListeners | H | Calls every looper-state listener in list 0x281b8768 (mutex 0x281b8760) with (state, ctx) |
| `0x280c622c` | looper_sendParam | H | Sets a looper block parameter through HelixCore_2813abdc: normal loopers use tables 0x280c78dc (param index) / 0x280c78ec (value) for 13 commands; models ... |
| `0x280c67a8` | looper_record | H | command 2: record (state 2); echoes CC 60 = 127 |
| `0x280c6b40` | looper_overdub | H | command 3: overdub toggle (1 <-> 3, 5 <-> 6, record -> overdub); echoes CC 60 = 0 |
| `0x280c6c80` | looper_play | H | command 1: play (from record / overdub / play once -> state 1); echoes CC 61 = 127 |
| `0x280c6d3c` | looper_stop | H | command 0: stop; state +0x56 = 0; echoes CC 61 = 0 |
| `0x280c6dec` | looper_playOnce | H | command 4: play once (state 5, or 6 with overdub); echoes CC 62 = 127 |
| `0x280c6e90` | looper_undo | H | command 9: undo; echoes CC 63 = 127 |
| `0x280c7604` | looper_command | H | commands: 0 stop, 1 play, 2 record, 3 overdub, 4 play once, 5/6 +0x62 = 0/1 (CC 65), 7/8 +0x61 = 1/0 (CC 66), 9 undo, 10 show the looper footswitch mode, 11 leave it (CC ... |
| `0x280ce8c8` | insp_colourKnobPaint | H | shows the footswitch (kind 1) or snapshot (kind 2) colour on knob 4: position idx/11, text 0x280bdee4 (colour name) |
| `0x280ceea4` | insp_colourKnobTurn | H | knob handler: item kind 1 footswitch colour, kind 2 snapshot colour (0x280db1b0, clamped 0..11), then repaints the footswitches |
| `0x280d8594` | confirm_onKey | H | layer 9: knob 6 performs kind +0x1c: 0 copy snapshot + select, 1 swap + select, 2 swap footswitches, 3 toggle setting 117, 4 clear favourites, 5 setting 128 = 1, 6 ... |
| `0x280d8efc` | snapshot_initRecord | H | (model, rec, name): tempo 120, used / custom 0, colour 0, toe 2, on/off 0 except the split positions (read from the core), empty param (0x40) and CC (0x18) lists, name |
| `0x280d9570` | snapshot_copy | H | (model, dst, src, full) dst,src<8 -> copyRecord, notify 0x44115 {src,dst}; used by 'Copy Snapshot' (0x280d8594 case 0, full=1) and select |
| `0x280d95d0` | snapshot_copyToClipboard | H | current record -> clipboard model+0x16dc (editor cmd 0x5a 'Z') |
| `0x280d9624` | snapshot_pasteClipboard | H | clipboard -> current record (editor cmd 0x5a '\['; the caller then re-selects the current snapshot) |
| `0x280d9680` | snapshot_swap | H | (model, a, b): swap two whole records (blocks, entries, tempo, LED, pedal, name, custom flag), both marked valid, current index follows, notify 0x44116 |
| `0x280d9a68` | snapshot_resetAll | H | clear both entry counts, all positions follow snapshot, re-init all 8 records with default names (preset load paths) |
| `0x280d9c34` | snapshot_recordParam | H | (model, ctlIdx, value5): update the current record's entry for controller-assignment ctlIdx (unless Discard) or append a new entry to all 8 records; count model+0x16d5 ... |
| `0x280d9fa4` | snapshot_coreListener | H | model+0 listener: preset load 1/5 suspend, 1/6 resume + backup; 2/0xd clears recall flag; kind 5 bypass events store block on/off (ignored while recalling or source 4) ... |
| `0x280da8d4` | snapshot_removeParam | H | (model, ctlIdx): delete that param entry from all 8 records, shift the rest, count-1 (called when a controller assignment is cleared) |
| `0x280daafc` | snapshot_addCc | H | (model, slot 0..18, state): known slot -> copy the slot's 7 params and state into the current record (not when Snapshot Edits = Discard); new slot -> append to all 8 ... |
| `0x280daf0c` | snapshot_fsSwapSave | H | (model, fsA, fsB): saves both switches' CC entries (slot fs+6) of all 8 records into +0x19b6 / +0x19fe |
| `0x280db018` | snapshot_fsSwapRestore | H | writes the saved entries back crosswise (A gets B's, B gets A's) |
| `0x280db13c` | snapshot_getBlockFollows | H | (model, pos) -> model+0x16ac\[pos\] (pos>=40 -> 1) |
| `0x280db14c` | snapshot_setBlockFollows | H | (model, pos, flag): model+0x16ac\[pos\]=flag, copies live block on/off into all 8 records, hdi event 0xe02, notify 0x4411a if changed (editor cmd 0x66, edit inspector) |
| `0x280db1b0` | snapshot_setLedColor | H | (model, n, idx 0..11) writes record +0x2c4 (model +0x2d0+n*0x2d4), posts 0x44119 {n}; editor 0x62 and the colour knob 0x280ceea4 |
| `0x280db1dc` | snapshot_getLedColor | H | (model, n) -> colour index; read by the snapshot-mode ring painter 0x280b544c and the colour knob paint 0x280ce8c8 |
| `0x280db1ec` | snapshot_select | H | select/recall snapshot (model, n<8) -> 0 or -0x2e; reselect toggles back if setting 103; invalid target gets a copy of current without core calls; else per position ... |
| `0x280dbbc0` | snapshot_getCurrent | H | returns model+0x16d7 (no lock); 17 callers |
| `0x280dbbcc` | snapshot_getCcState | H | (model, slot) -> state byte of that slot's entry in the current record, 0 if absent; takes the model mutex |
| `0x280dbc44` | snapshot_getName | H | (model, n) -> &name (model+n*0x2d4+0x2d2), NUL-terminated <=10 chars |
| `0x280dbc54` | snapshot_rename | H | (model, n, name): custom flag=1, strncpy 10 into +0x2d2, notify 0x44114 (editor cmd 0x59) |
| `0x280dbc94` | snapshot_resetName | H | custom flag=0, name back to 'SNAPSHOT n+1', notify 0x4411b |
| `0x280dbd18` | snapshot_captureLive | H | before preset save (editor 0x45-0x47, save view): copy live block on/off, param values, CC states, Preset BPM (if Per Snapshot) and EXP toggle into the current record |
| `0x280dc07c` | snapshot_setPedalState | H | stores EXP toggle state 1/2 into current record +0x2d1 unless Snapshot Edits=Discard; called by EXP toggle 0x280b4e44; recalled at the end of select |
| `0x280dc0d8` | snapshot_spilloverShift | H | backup each record's 40 on/off bytes to +0x28; if the live DSP is 1 copy 0..19 onto 20..39; +0x19b4 = 1 |
| `0x280dc134` | snapshot_spilloverUnshift | H | if the live DSP is 1: 20..39 -> 0..19 and 20..39 restored from the backup; +0x19b4 = 0 (preset writers, before serializing) |
| `0x280dc178` | snapshotModel_init | H | boot constructor (app init 0x280933bc): clear 0x1a48 B, mutexes, listener ptr, all positions follow snapshot, names 'SNAPSHOT n', tempo 120, empty lists |
| `0x280dc214` | snapshot_serialize | H | msgpack map {6 cur, 7 nCC, 8 nParam, 9 40, 10 \[8 x {0 valid, 1 CC list, 2 param list, 3 \[40 x \[false, not-on\]\], 4 name, 14 custom, 5 f32 tempo, 11 pedal, 12 LED}\] ... |
| `0x280dc8e4` | snapshot_deserialize | H | (model, ptr to key byte 10, len, 0): resets all records (0x280d8efc), parses normal and compact forms; exact round trip with 0x280dc214 in both forms; returns >= 0 on ... |
| `0x280dd7c8` | tapTempo_onTap | H | tap: interval from micros, >1714286 us restarts; average of up to the last 8; BPM=60e6/avg clamped 40..240; setting 16 (Tempo Select<2) or 15 (Global) via 0x28150914(src ... |
| `0x280ddaf0` | tempoInsp_paintKnob | H | draws one tempo knob; shows "External" when mode flag 0x2818a32c set |
| `0x280ddd74` | tempoInsp_onKnob | H | steps the knob's setting and writes it through 0x28150914 source 7; locked for Tempo/BPM when mode flag set |
| `0x280ea058` | editor_postNotice | H | (id, 64-byte payload): job on pool 0x281c3b08 -> 0x280e9e9c calls subscribers whose mask & id != 0; dropped while 0x281c3b6c is set |
| `0x280fba40` | preset_serializeRest | H | key 3 (0x280c145c), key 4 (0x280aa63c), key 2 (0x280a35c4), key 5 (map16 of 86 settings ids from u16 table 0x280fef58, id 16 from the core), key 6 {0x62 selected block ... |
| `0x28114a1c` | core_ctx | H | ir_title CTX_FN (thunk 0x281474c0) |
| `0x2811f078` | appDsp_setElementEnabled | H | (appDsp, element, on): element +0x20 bit 0 = on; sends the DSP bypass parameter as !on |
| `0x2811f20c` | appDsp_getBlockBypass | H | (appDsp, element, out) -> node +0x20 bit 0 (1 = bypassed) |
| `0x2813a0c8` | core_getSplitBypass | H | (preset, path, &out) -> split element bypass via core+0x10ac (true = active) |
| `0x2813a7ec` | helixCore_getBlockBypassed | H | (h, pos, out): 1 when bypassed (bit 0 == 0) |
| `0x2813abdc` | helixCore_setParam | H | RE-CHECK: (h, pos, query{sel, paramIdx, ...}, packed5). sel -2 on pos dsp*20+10 / +19 = split / merge model params (setSplitParam / setMergeParam, notices 0x1506 / ... |
| `0x2813ae68` | helixCore_setGlobalDspSetting | H | (h, id, packed5): known as dsp_param_send; ready check, dsp_model_lock, helixCoreInt_setGlobalDspSetting 0x2813c5e0, notice 0x1909 {id, value} (0x2813bb54); callers ... |
| `0x2813aefc` | helixCore_getTempo | H | (core, out5) copies the effective tempo {u8 3, f32 BPM} under the core lock |
| `0x2813b360` | setting_postChange | H | (h, id, value8): dsp_model_lock, coreInt_valueToPacked 0x28143960, 0x2813bb54 notice 0x1909; callers setting_set, globalEQ_setOn (confirms the M entry) |
| `0x2813bb54` | helixCore_notifySetting | H | (core, u16 id, packed5): slot 9 (core+0x42c4) code 0x1909 {+8 id, +0xa value}; the stock slot-9 callback posts event type 2, all others type 1 |
| `0x2813c784` | helixCore_tempoPtr | H | core+0x1268 u8 source (1=Global): returns core+0x1269 Global BPM else core+0x126e Preset BPM (each {u8 tag 3, f32}); written by 0x2813c5e0 for ids 14/15/16 |
| `0x2813d660` | coreInt_getBlockBypassed | H | (core, decoded pos, out): out = 1 when element +0x20 bit 0 is clear (block bypassed) |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, appDsp_sendTempoBracket (sub 0x10) to DSP 0 then 1. Existing name tap_tempo_pitch_bracket; callers snapshot recall, ctrl_apply ... |
| `0x281483d0` | core_setBlockBypassed | H | (h, pos, bypassed, source): same sense as 0x2813a894 |
| `0x2814849c` | core_setSplitBypassed | H | (handle, dsp < 2, bypassed, source): core lock, sets the split element core+0x10AC+dsp*0x54 on = !bypassed through appDsp_setBlockBypass, notice 0x1205 (0x2813b5a4) |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag ... |
| `0x281567e0` | veneer_mutex_lock | H | veneer to 0x10089149; paired with unlock around store critical sections |
| `0x281569f8` | veneer_mutex_unlock | H | veneer to 0x10089169 |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list ... |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo (set by the clock start / tempo listeners, cleared by stop and clock event kind 1); read by mode_flag_get 0x2809305c, editor ... |
| `0x2818dbdc` | g_snapshotModel | H | snapshot model object, 0x1a48 B, returned by app_280928c4; +0 listener fn 0x280d9fa5, +4 mutex, +0xc 8 snapshot records of 0x2d4, +0x16ac u8\[40\] per-position 'bypass ... |
| `0x2818dbe8` | snapshotRecord[8] | H | record n at 0x2818dbe8+n*0x2d4 (model+0xc): +0 u8\[40\] block on/off per position, +0x28 u8\[40\] backup, +0x50 64x7 param entries {ctlIdx(0x40 free), tag, u32 value, u8 ... |
| `0x2818f2b3` | g_currentSnapshot | H | current snapshot index (snapshot model +0x16d7) |
| `0x2818f624` | g_presetSpillover | H | setting 128 Preset Spillover mirror; limits snapshot recall to the live DSP's 20 positions; written by 0x2809308c and 0x28091eb8 (confirm panel kind 6) |
| `0x281b9f44` | g_tapState | H | tap state: 0x281b9f70 last tap us, 0x281b9f44 count, 0x281b9f48 u32\[8\] intervals, 0x281b9b42 armed, 0x281b9b43 ring full, 0x281b9b40 LED ring flashing |
