# Tuner and I/O level meters

- **Covers:** the tuner's note and cents, the I/O level meters, the send and return meters, switching them on and
  reading them.
- **Read when:** showing tuner or level readings somewhere else.
- **Related:** [helixcore.md](helixcore.md), [ui.md](ui.md), [screens.md](screens.md).

How firmware 3.80.0 runs the tuner and the level meters on the ARM side: where the readings live, how they are
switched on and off, and what a feature can read. Both are fed by DSP outputs the main program subscribes to. All
addresses are in Entry 0; code is Thumb, so add 1 to call. The DSP load meter (Focus View,
[FINDINGS.md](../FINDINGS.md)) is a different thing and is not covered here.

Terms from [helixcore.md](helixcore.md): HelixCore is the engine object between the UI and the DSPs ("core" below);
`dsp_model_lock` is its lock (the recursive mutex at core+8, also called the core lock); a **notice** is the
0xa8-byte record HelixCore hands to one of its **listener slots** (core+0x42a0 + 4 x slot) when something changes,
code = event x 256 + category ([helixcore.md](helixcore.md), Notices).

## At a glance

```mermaid
flowchart LR
    dt["DSP tuner output"] --> tp["tuner_onValue 0x28126180"]
    tp --> to["tuner object core+0x42e0<br/>+0x14 note, +0x18 deviation"]
    tp -->|"on change"| cb["0x2813c10c<br/>notice 0x1b0a, callback core+0x44f8"]
    ov["tuner overlay tick 0x2807f104<br/>every 5th tick"] -->|"0x2813b048"| to
    dm["DSP meter outputs"] --> mv["meter_onValue 0x2814bd60"]
    mv --> mr["meter records<br/>core+0x44fc inputs, core+0x47bc outputs"]
    mv -->|"notice 0x280c"| ui["core listener core+0x42cc<br/>(the UI)"]
    ds["DSP send / return meters"] --> fx["fixed records core+0x4b7c..<br/>notices 0x2a0e / 0x2b0e"]
```

## Key facts

### Tuner

- **The object.** [verified offline] 0x218 bytes at HelixCore core+0x42e0; a pointer to it is kept at `0x282c69b4`.
  `0x281266ec` builds it at init: it finds the DSP tuner element (child 0xfe3), subscribes to its output with the
  callback `0x28126180`, looks up its DSP parameters (ids kept at +0x20 / +0x48 / +0x70 / +0x98) and seeds defaults.
- **Reading it.** [verified offline, emulated] **+0x14 the nearest MIDI note** (0x80 = no pitch); **+0x18 the
  deviation in 0.1 cent**, signed. The callback `0x28126180` gets a float MIDI note number x (E2 = 40):
  - x below 0: note 0x80, deviation 0;
  - otherwise note = trunc(x + 0.5) and deviation = trunc((x - note) x 1000), rounded toward zero (44.9 gives note
    45, deviation -99); x of 127.5 or more gives 128 = 0x80.
  - With the per-string offsets on, x is first lowered by the string's offset / 100 (below).
  - It calls the change callback at +0x210 (context +0x214) only when the note or the deviation changed.
  The whole callback was emulated with the firmware's own soft-double helpers (`0x10001558` multiply, `0x100011ec`
  add, `0x100014a8` float to double, `0x10001a8c` double to int).
- **The change callback.** [verified offline] +0x210 is the core-internal `0x2813c10c`: it reads both fields with
  `0x28126a20(tuner, &note, &dev)` (under the tuner's mutex), calls the callback stored by `0x2813afbc` at
  core+0x44f8, and posts notice 0x1b0a {+8 note, +0xc deviation} to listener slot 10.
- **Seen on a unit.** [verified on a unit, 2026-12-01, read-only memory reads of the tuner object] With the tuner
  closed the object (pointer `0x282c69b4` = core + 0x42e0) held note 0x80 and deviation 0, as above. [verified on
  a unit, 2026-12-02] With the tuner open and a string ringing: open A read note 0x2d (45) and deviation -38 (the
  screen showed A slightly flat); low E read 0x28 (40) and -122, then +24 after retuning. So the note is the MIDI
  note number and the deviation is in tenths of a cent, sharp positive.
- **Per-string offsets.** [verified offline, emulated] When +0xc8 is set, six offsets (whole cents, at +0xf0 +
  0x28*s) are subtracted, the string chosen by note band: [38, 43) string 6, then 43, 48, 53, 57, up to [62, 67)
  string 1; outside 38..67 no offset. Setters: `0x2813b134` offsets on (+0xc4/+0xc8), `0x2813b1bc(preset, s, cents)`
  one string.
- **Enabling.** [verified offline] The fields update **only while the tuner is enabled**:
  `helixCore_tunerEnable 0x2813afbc(preset, on, cb)` takes `dsp_model_lock`, stores `cb` at core+0x44f8 (one
  callback only), sets the DSP's tuner-on parameter (`0x281263a8`) and posts notice 0x1a0a (`0x2813bb9c`).
- **The tuner overlay.** [verified offline] `0x280dfc70` shows and hides the tuner screen. On show it paints, reads
  setting 100, registers its listeners, **mutes each DSP's root** (`0x281474e0`) and, when setting 133 Trails is
  Off, each DSP's output as well (`0x28147590`), turns the I/O meters off (`0x2814e028`) and enables the tuner with
  its own callback `0x280dee98`, which does nothing (returns 0). The overlay reads the tuner by polling: its tick
  listener `0x2807f104` calls `helixCore_getTunerReading 0x2813b048(preset, &note, &dev)` (under `dsp_model_lock`)
  every 5th tick, shows notes below 15 as no pitch, and asks for a redraw. On hide it reverses this and turns the
  meters back on (`0x2814d634`, `0x2814ce3c`).
- **Tuner settings.** [verified offline] The tuner settings page `0x280dea64` loads them with `0x2807edb4` (values out
  of range reset to defaults) and pushes each to HelixCore with `0x2807f058`:
  - 85 Output (Mute, Multi, 1/4 inch, XLR, Send 1/2, Send 3/4, Digital, USB 1/2, 3/4, 5/6): `0x2813b2d8`, DSP
    parameter at +0x48, notice 0x1e0b.
  - 86 Reference, 425..455 Hz (default 440): `0x2813b0ac` with the value as a float, DSP parameter at +0x98
    (`0x28126400`), notice 0x200b.
  - 87 Offsets on / off: `0x2813b134`; 88..93 Offset String 1..6, -25..+25 cents: `0x2813b1bc` (String 1 is tuner
    string index 5).
  - 100 Type (Fine, Coarse, Strobe): display only, not sent to the DSP.
  - 101 Input (Multi, Guitar, Aux, Variax, Variax Mags, Mic, Return 1..4, Return 1/2, 3/4, S/PDIF, USB 3/4, 5/6,
    7/8): the value + 1 goes to `0x2813b250`, DSP parameter at +0x20 (the tuner's input select, 0x105a), notice
    0x1c0b.
  - 133 Trails: Off also mutes each DSP's output (`0x28147590`); On mutes only the root.
- **Other ways in.** [verified offline] MIDI CC 68 toggles the tuner ([midi.md](midi.md)); footswitch function type
  1 is tap/tuner, opened by holding the switch ([footswitches.md](footswitches.md)).
- **Seen on a unit.** [verified on a unit, FINDINGS 2026-11-07, the idle-meter test] That test read frames that a
  test DSP kernel writes into the USB audio output; none could be read while the tuner was open, which fits the
  root mute above.

### I/O level meters

- **Records.** [verified offline] In the HelixCore core, one 0xb0-byte record per decoded input position at
  core+0x44fc + i*0xb0 and per output position at core+0x47bc + i*0xb0: +8 on, +9 stereo, +0x4c / +0x98 the DSP
  subscriptions, **+0x5c the channel 1 level** and **+0xa8 the channel 2 level** (floats).
- **Updates.** [verified offline] `0x2814bd60` receives the DSP values (in the DSP receive task). Output id 1 goes
  to +0x5c and id 2 to +0xa8, each stored only when it moved by more than a small threshold (1e-5 [inferred: a data
  constant not decoded]); id 3 goes to +0x5c with no test. After a store it takes `dsp_model_lock` and posts a
  notice:
  - positions of kinds 0 and 2 (as decoded by `0x2813e2e4`): notice 0x280c through `0x2813bbd8`, with kind, output
    id, level and a flag set when the level is above -1.0, to the listener at core+0x42cc. That the flag marks a
    level near full scale (a clip indication) is [inferred];
  - other position kinds: notice 0x290c through `0x2813bc4c`, with the value, the threshold and a
    "value above threshold" flag ([helixcore.md](helixcore.md)).
- **Levels on a unit.** [verified on a unit, 2026-12-01, read-only memory reads of the meter records] Input 0 read
  -81.7 (an idle input), output 0 -89.6 / -90.0 at +0x5c / +0xa8, unused paths -120 (the floor); the word at +0xc
  read -60.0 in every record. That the unit is dB(FS) is [inferred]: the values only make sense on a log scale and
  the stock meter scales read -90..0, but neither the code nor the model data names the unit (open question).
- **Enabling.** [verified offline] `0x2814c1a8(preset, position, on)` subscribes or unsubscribes one position's
  meters (callback `0x2814bd60`). `0x2814ce3c(core, path, on)` does a whole path: its input and output positions
  (table `0x2814e854`: {0, 9, 10, 19} and {20, 29, 30, 39}) and its split/merge, per the path's topology
  (`0x28146fc4`). `0x2814da30` unsubscribes every I/O meter; `0x2814e028` is the same under `dsp_model_lock`.
- **Off and on around a preset load.** [verified offline] `preset_load 0x28104484` turns every meter off before it
  loads; the tuner overlay does too while it is shown. HelixCore turns them back on: `helixCore_loadDspFromPreset
  0x28137f30` ends with `0x2813b43c`, which calls `meter_enablePath(core, dsp, 1)` and `0x2814d634(core, 1)` and
  posts notice 0x0402 (listener slot 2). Clearing a DSP (`0x2813b3dc`) and DSP flow changes from a block move or
  delete (`0x2813b5f0`) do the same.

### Send and return meters

- **The fixed records.** [verified offline] `0x2814d24c` sets them up once, looking up each DSP root output by name
  (`0x28125f08`). Records are 0x60 bytes: +4 index, +5 subscribed, +6 pair flag, +8 / +0xc the output's min / max
  (-60 / +12), +0x20 output id, +0x58 last level.

  | Records | DSP | Meters |
  |---|---|---|
  | core+0x4b7c + 0x60*i, i 0..3 | DSP 1 root | Send 1..4 (`meter.send.0..3`) |
  | core+0x4cfc + 0x60*i, i 0..3 | DSP 0 root | Return 1..4 (`meter.return.0..3`) |
  | core+0x4e7c, 2 records | DSP 1 root | Send 1/2, 3/4 (`meter.send.12` / `.34`) |
  | core+0x4f3c, 2 records | DSP 0 root | Return 1/2, 3/4 (`meter.return.12` / `.34`) |

- **Switching.** [verified offline] `0x2814d634(core, on)` subscribes or unsubscribes the four Send i / Return i
  pairs and then, per DSP, the stereo ones (`0x2814d498` sends, `0x2814d564` returns).
- **Notices.** [verified offline] A send level posts 0x2a0e (callback `0x2814be90`, notice `0x2813bd20`) when it
  moved by more than the threshold, with a clip flag = level above the output's max. A return level posts 0x2b0e
  (`0x2814bf28`, `0x2813bd94`) on every value, with a flag = level above -1.0.
- **Who reads them.** [verified offline] The home view (`0x280d6064`) and the block inspector (`0x280aeda0`) use
  0x2a0e to switch a Send or FX Loop block to its clip picture. No reader of 0x2b0e was found.

## Hook points

- **A tuner readout elsewhere** (a scribble strip, a custom view): enable the tuner with `0x2813afbc(preset, 1, cb)`
  and either take the change callback (called through `0x2813c10c` on every change) or poll
  `0x2813b048(preset, &note, &dev)` from a tick listener as the overlay does. The core keeps one callback, so a
  feature callback replaces the overlay's (which does nothing); disable the tuner when done. While the stock overlay
  is shown, the fields are already live and can simply be read at +0x14 / +0x18 of `*(0x282c69b4)`. [verified
  offline]
- **An always-visible level meter**: read the floats at +0x5c / +0xa8 of the records. The stock path meters
  ({0, 9, 10, 19}, {20, 29, 30, 39}) come back on after every preset load by themselves; a feature only needs to
  re-enable meters it subscribed on other positions (`0x2814c1a8`), after each load. The tuner overlay turns all
  meters off while it is shown. [verified offline]
- **Send / return levels**: read +0x58 of the fixed records, or take notice 0x2a0e / 0x2b0e from the event bus.
  [verified offline]

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#tuner_meters) (U-TUN-1).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100011ec` | __aeabi_dadd | H | GCC ieee754-df add/sub entry (0x100011e8 is the drsub stub); range 0x100011e8..0x10001bba is libgcc soft-double |
| `0x100014a8` | __aeabi_f2d | H | float -> double |
| `0x10001558` | __aeabi_dmul | H | (see the note) |
| `0x10001a8c` | __aeabi_d2iz | H | double -> int, truncating |
| `0x2807edb4` | tunerInsp_loadSetting | H | (view, item 0..11): reads settings 85..93, 100, 101, 133 into view +0x40+4*item, resetting out-of-range values to defaults |
| `0x2807f058` | tunerInsp_pushItem | H | (view, item): pushes one tuner setting to HelixCore (Output, Reference, Offsets, string offsets, Input) |
| `0x2807f104` | tunerView_onTick | H | class-3 tick listener of the tuner overlay: every 5th tick reads 0x2813b048, note < 15 -> 0x80, sets redraw bit and posts app work |
| `0x280aeda0` | editInsp_onCoreChange | H | core/preset notifications: preset load, block/model changes (page 0, knobs hidden 20 ticks), kind 6 param change -> 0x280ad17c for that knob, kind 9 setting -> 0x280ab4ac |
| `0x280d6064` | homeView_onCoreChange | H | (see the note) |
| `0x280dea64` | tunerInspView_show | H | Tuner settings page: pushes mode, reference, offsets on and six string offsets to HelixCore (0x2813b2d8, 0x2813b0ac, 0x2813b134, 0x2813b1bc x6, 0x2813b250) |
| `0x280dee98` | tunerView_tunerCb | H | the overlay's tunerEnable callback: returns 0, does nothing |
| `0x280dfc70` | tunerView_showHide | H | on show: paints, reads setting 100, registers listeners, mutes each DSP root (0x281474e0) and with setting 133 Trails Off its output (0x28147590), meters off (0x2814e028), tuner on with cb 0x280dee98; hide reverses it and re-enables the meters |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501 (if that post fails: 0x0701 and no load), Spillover flip, 0x28106e50, event 0x0601, or 0x0701 when the Globals write fails |
| `0x28125f08` | appDsp_findOutputByName | H | (dsp, slot, name symbol, out info): scans the slot's outputs for that name; -0x15 if none |
| `0x28126180` | tuner_onValue | H | DSP tuner output callback (rec, tuner obj): x = float MIDI note at rec+0xc; x<0 -> note 0x80 / dev 0; else (offsets on: x -= cents/100 in string bands 38-43..62-67) note = trunc(x+0.5), dev = trunc((x-note)*1000) 0.1 cent; ... |
| `0x281266ec` | tuner_init | H | Tuner object (0x218 B, at HelixCore core+0x42e0, global 0x282c69b4): finds DSP child 0xfe3, subscribes its output with cb 0x28126180, looks up params 0x105a/0x105b/0x1056/4, seeds defaults |
| `0x28126a20` | tuner_getReading | H | (tuner, &note, &dev) under the tuner mutex; -3 when tuner is null |
| `0x28137f30` | helixCore_loadDspFromPreset | H | preset-load step between 0x280fe4e0 and 0x28146c14: applies a preset's DSP position records |
| `0x2813afbc` | helixCore_tunerEnable | H | (preset, on, cb): dsp_model_lock; stores cb at core+0x44f8 and sets the tuner-on parameter (0x281263a8); then notice 0x1a0a (0x2813bb9c) |
| `0x2813b048` | helixCore_getTunerReading | H | (preset, &note, &dev) under dsp_model_lock (0x2813de84 -> 0x28126a20); used by the tuner overlay tick 0x2807f104 |
| `0x2813b0ac` | helixCore_tunerSetReference | H | (h, float Hz 425..455 from setting 86) -> float DSP param at +0x98 (0x28126400), notice 0x200b |
| `0x2813b134` | helixCore_tunerSetOffsetsOn | H | -> 0x28126454 sets +0xc4/+0xc8 |
| `0x2813b1bc` | helixCore_tunerSetStringOffset | H | (preset, string 0..5, cents) -> 0x28126474 |
| `0x2813b250` | helixCore_tunerSetInput | H | (h, setting 101 + 1: 1 Multi .. 16 USB 7/8) -> tuner DSP param at +0x20, notice 0x1c0b |
| `0x2813b2d8` | helixCore_tunerSetOutput | H | (h, byte 0..9 = setting 85 Output: Mute, Multi, 1/4 inch, XLR, Send 1/2, Send 3/4, Digital, USB 1/2, 3/4, 5/6) -> tuner DSP param at +0x48, notice 0x1e0b |
| `0x2813b3dc` | core_notifyPresetReset | H | (core): meters off / on (0x2814e028, 0x2814d634, meter_enablePath both DSPs), listener slot 1 code 0x0301, and editor_postNotice(0x4102, record) |
| `0x2813b43c` | core_notifyDspLoaded | H | end of each DSP load: meter_enablePath(core, dsp, 1), 0x2814d634(core, 1), slot 2 code 0x0402 (re-enables meters after preset load) |
| `0x2813b5f0` | core_notifyDspFlowState | H | (core, dsp): 0x2814c450, meter_enablePath(dsp), slot 4 code 0x0904 {+8 u8 dsp} |
| `0x2813bb9c` | core_notifyTunerOn | H | (core, on): slot 10 code 0x1a0a {+0xc u8 on} |
| `0x2813bbd8` | core_notifyMeterLevel | H | notice 0x280c (category 12): kind, output id, level, flag = level above -1.0 |
| `0x2813bc4c` | core_notifyMeterOver | H | (core, kind, id, rec, value): listener slot 11 code 0x290C {+8 rec+4, +0xC kind, +0x10 f32 value, +0x14 rec+0xC, +0x18 threshold rec+0x10, +0x1C id, +0x21 value > threshold}; caller meter_onValue 0x2814bd60 |
| `0x2813bd20` | core_notifySendMeter | H | 0x2A0E {+8 level, +0xc min, +0x10 max, +0x14 output id, +0x18 clip = level above max, +0x19 pair, +0x1c index} |
| `0x2813bd94` | core_notifyReturnMeter | H | 0x2B0E, flag = level above -1.0 |
| `0x2813c10c` | coreInt_tunerChanged | H | tuner +0x210 callback (ctx core): reads note/dev (0x28126a20), calls core+0x44f8 (tunerEnable cb) and listener slot 10 with notice 0x1b0a {+8 note, +0xc dev} |
| `0x2813e2e4` | helixCore_posToElement | H | position -> {kind, index}: 0/20 input (0), 9/29 output (1), 10/30 split (2), 19/39 merge (3), others block (6, index) |
| `0x28146fc4` | coreInt_getDspRoutingState | H | (core, dsp): returns flow\[dsp\]+1 (routing state 0..4, see 0x28143fe4); 8 callers incl. HelixCore move/delete APIs |
| `0x281474e0` | core_setDspRootMute | H | (handle, dsp, on): ready checks, dsp_model_lock, waits 10 ms, sets the DSP root's mute parameter (root slot flow+0xac8, id flow+0xacc) to on |
| `0x28147590` | core_setDspRootMuteOutput | H | same as 0x281474e0 for the root's muteOutput parameter (flow+0xAD0) |
| `0x2814bd60` | meter_onValue | H | I/O meter callback (DSP receive task): ids 1 / 2 stored at +0x5c / +0xa8 when moved over the threshold, id 3 at +0x5c always; then dsp_model_lock and notice 0x280c (0x2813bbd8) or 0x290c (0x2813bc4c) |
| `0x2814be90` | meterSend_onValue | H | send meter callback: on a move over the threshold posts 0x2a0e (0x2813bd20) with clip flag = level above the output's max |
| `0x2814bf28` | meterReturn_onValue | H | (see the note) |
| `0x2814c1a8` | meter_enableAt | H | (preset, position, on): input positions use records core+0x44fc+i*0xb0 (on flag +8, sub +0x4c), output positions core+0x47bc+i*0xb0 (on +8, stereo +9, subs +0x4c/+0x98); subscribe with cb 0x2814bd60 |
| `0x2814ce3c` | meter_enablePath | H | (core, path, on): toggles the meters of the path's input/output positions (table 0x2814e854: {0,9,10,19},{20,29,30,39}) and of split/merge per topology 0x28146fc4 |
| `0x2814d24c` | meterFixed_setup | H | (see the note) |
| `0x2814d634` | meter_enableFixed | H | (see the note) |
| `0x2814da30` | meter_disableAll | H | Unsubscribes every I/O meter; wrapper 0x2814e028 takes the core lock; called by preset load 0x28104484 and the tuner |
| `0x2814e028` | meters_allOff | H | dsp_model_lock + 0x2814da30: unsubscribes the input/output level meters of both DSPs |
| `0x282c69b4` | tuner_obj | H | Pointer to the tuner object: +0x14 note (0x80 none), +0x18 deviation in 0.1 cent, +0x20/0x48/0x70/0x98 DSP param ids, +0xc8 offsets on, +0xf0 + 0x28*s string offset (s 0..5), +0x210/+0x214 change callback/ctx |
