# Controllers, expression pedals and the Command Center

- **Covers:** controller assignments and `ctrl_apply`, the expression pedals and their calibration, the Command Center.
- **Read when:** driving a parameter, setting or bypass from a new source, or sending Command Center messages.
- **Related:** [ui.md](ui.md), [footswitches.md](footswitches.md), [midi.md](midi.md), [snapshots.md](snapshots.md),
  [screens.md](screens.md).

How firmware 3.80.0 ties a controller (an expression pedal, a footswitch, a MIDI CC, a Variax knob, snapshots) to a
target (a block parameter, a global setting, a block's bypass), how the expression pedals are read, and how the
Command Center sends MIDI and other commands. It is written for a feature that wants a new source to drive a target,
or wants to create assignments itself. All addresses are in Entry 0 (the ARM main program); code is Thumb, so add 1
to call. The code uses the softfp calling convention: the maths runs on the FPU, but float arguments and results are
passed as raw bits in core registers. Event classes and listeners (class 3 the UI tick, class 6 a pedal value) are
explained in [ui.md](ui.md).

## At a glance

```mermaid
flowchart LR
    exp["EXP pedals<br/>scan task 0x2808b8c0"] -->|"class 6 event"| onp["app_onPedal 0x280900d8<br/>source = pedal + 1"]
    fs["footswitch stomp 0x280b6320<br/>source = fs + 6"] --> apply
    midi["MIDI CC outside the global map<br/>0x280c8720, source 18"] --> apply
    onp --> apply["ctrl_apply 0x280a7950<br/>walks the source's list"]
    onp -.->|"learn armed"| learn["0x280a9110 learn"]
    midi -.->|"learn armed"| learn
    apply -->|"kind 0"| p["block parameter 0x2813abdc"]
    apply -->|"kind 1"| s["global setting 0x28150914"]
    apply -->|"kind 2"| b["block bypass 0x2813a894<br/>or the timed queue"]
    b -.-> tick["app_onTick 0x2808fe58<br/>fires queued bypass changes"]
    exp -->|"class 6 event"| ccl["Command Center 0x280a4f90<br/>EXP slots 19-21"]
```

## Key facts

- **The assignment model.** [verified offline] One global object at `0x28180750` (getter `0x280928ac`). +0 its
  preset-event handler (`0x280a9aa8`), +4 a mutex, +0xc + 8*src one list head per source (20 sources), +0xac + 8*src
  the **timed-bypass queue** of each source (`0x281807fc`, below), +0x14c **64 entries of 0x48 bytes**, +0x134c a
  copy buffer of 8 entries (count +0x254c), +0x2550..+0x2570 the learn state, +0x255a..+0x255c the "re-apply this
  pedal after the load" flags. `0x280a9f78` builds it at boot (called from app init `0x280933bc` at `0x28093438`):
  handler, mutex, empty lists, every entry freed (slot 0x40), learn state cleared.
- **Source ids.** [verified offline] 0 None, 1-3 EXP 1-3, 4 Variax Volume, 5 Variax Tone, 6-17 FS1-FS12,
  18 MIDI CC (the CC number is in the entry), 19 Snapshots. Names at `0x280aaff0`, lookup `0x280a7930(src)`.
- **Entry layout.** [verified offline] Entry `i` is at `0x28180750 + 0x14c + 0x48*i`: +0 / +8 the two list links
  (source list, timed queue), +0x10 source, +0x14 CC number, +0x18 min and +0x20 max as typed values {u8 type (1
  bool, 2 int, 3 float, 8/9 int), u32 value at +4}, +0x28 kind, +0x2c block id, +0x44 slot (0x40 = free), +0x46
  hidden flag.
  - Kind 0 = block parameter: +0x30 a selector, +0x34 parameter index, +0x38 a flag, +0x3c 0 / 1 (which model of a
    dual block), +0x40 Snapshot Control (1 = Off).
  - Kind 1 = global setting: +0x30 u16 setting id, +0x32 Snapshot Control (1 = Off).
  - Kind 2 = block bypass: +0x30 state (1 = the last value was above the threshold), +0x31 threshold in percent,
    +0x32 u16 delay (the page's "Wait", shown in ms), +0x34 u16 elapsed, +0x36 mode 0/1/2 (the page's "Behavior").
- **The kind-0 selector.** [verified offline] +0x3c = 0 gives selector -2 and 1 gives -3. On a dual block element
  (element type 6, e.g. an Amp+Cab) -3 addresses the block's **second model** (the cab) and -2 the first;
  `helixCoreInt_setBlockParam 0x2813f3f4` passes this on as the second-model flag. On a single block both mean the
  only model.
- **Snapshot Control.** [verified offline] The kind-0 +0x40 / kind-1 +0x32 flag is the Controller Assign page's
  "Snapshot Control" knob, shown for sources 4..18 only. With 1 = Off, snapshot recall does not apply the entry
  ([snapshots.md](snapshots.md)).
- **Response.** [verified offline] There is no curve field: kind 0 is linear from min to max (a bool target takes
  min below 0.5). Kind 2 compares the value with threshold/100.
- **`ctrl_apply`.** [verified offline] `0x280a7950(model, src, cc, valueBits)`, value 0..1, walks the source's list.
  For source 18 an entry must also match the CC number. Kind 0 sets the parameter through `0x2813abdc`, kind 1 calls
  `setting_setById 0x28150914`, kind 2 sets bypass through `0x2813a894(h, pos, bypassed)` (third argument 1 =
  bypass the block). It takes the DSP model lock inside. Stock callers are the pedal listener and the footswitch view
  (UI task) and the MIDI CC filter (MIDI receive task).
  - **Footswitch sources** (6..17) ignore the value passed: kinds 0 and 1 take min or max from the switch node's on
    byte (+0x20, found through `0x280bdc0c` / `0x280bd9bc`; [footswitches.md](footswitches.md)).
  - **MIDI CC kind 2** (source 18) is a plain switch with no delay: it calls `0x2813a894(pos, value < 0.5)`, so CC
    values 0-63 bypass the block and 64-127 turn it on.
- **Kind 2 with a pedal or Variax knob.** [verified offline, emulated] On a threshold crossing:
  - mode 0: rising above toggles the block at once; falling to or below queues a toggle;
  - mode 1: above turns it on at once; below queues "bypass";
  - mode 2: below turns it on at once; above queues "bypass".
  - The Bypass Assign page names the modes by indexing `0x2809f70c` with the byte: 0 Toggle, 1 Heel Down, 2 Toe
    Down ([screens.md](screens.md)). So Heel Down bypasses the block after the wait once the value falls below the
    threshold, the usual auto-engage wah, and Toe Down does the same above it. A low value is the heel
    [verified on a unit: with Heel Down the block came on with the toe down and went off after the wait when the
    pedal was rocked back].
  - A queued entry is linked into its source's queue at +0xac; crossing back before it fires just removes it.
    `app_onTick 0x2808fe58` walks the 20 queues on every class-3 tick, adds 20 to +0x34, and when +0x34 reaches
    +0x32 applies the change (mode 0 toggle, modes 1 and 2 bypass) and removes the entry.
  - **The wait runs at half speed.** The scan task `0x2808b8c0` posts one class-3 tick per pass and then sleeps
    10,000 us, so a tick is about 10 ms (10 ms plus the pass's run time) and +0x34 grows by about 2 per ms. A wait of
    N (shown as N ms) fires after about N/2 ms. [verified offline; verified on a unit: a Wait of 1000 ms, the knob's
    maximum, fired after about 500 ms]
- **Creating assignments.** [verified offline] `0x280a8d68(model, src, cc, block, sel, param, flag, half)` adds or
  replaces a kind-0 entry, seeds min/max from the parameter's limits (`0x2814a834`), and tells HX Edit and the
  snapshot model; with all 64 entries used it fails with a "too many assignments" message. A footswitch source also
  gets a type-2 node on the switch ([footswitches.md](footswitches.md)). `0x280a83dc(model, src, cc, target,
  settingId)` and `0x280a8730(model, src, cc, block, threshold, delay)` do the same for kinds 1 and 2 (source 0
  removes). Lookups: `0x280a80fc` (parameter), `0x280a8184` (setting), `0x280a81e8` / `0x280a8254` (bypass,
  non-MIDI / MIDI). `0x280a7168` frees an entry; `0x280a7314` also refreshes footswitch labels and removes the
  snapshot entry (`0x280da8d4`). Each change posts event 0x14110 to HX Edit (`0x280a73c0`).
- **From HX Edit.** [verified offline] Editor command 0x25 (= 0x3F) assigns: a bypass assignment first removes the
  block from any footswitch, then calls `0x280a8730`; when a CC number is given it also adds a MIDI CC bypass entry
  (source 18, threshold 5, delay 300), otherwise it removes that entry. Command 0x24 reports a parameter
  assignment's min / max as the parameter's full range, not the stored values
  ([editor_protocol.md](editor_protocol.md)).
- **Learn mode** ("move a controller to assign"). [verified offline] `0x280a8078` arms it for a block parameter,
  `0x280a80a8` for a global setting, `0x280a80cc` for bypass; each stores a callback, context and target in
  +0x2550..+0x2570 and sets +0x2558 (+0x2559 = the kind: 0 parameter, 2 bypass). `0x280a806c` reads the armed byte,
  `0x280a80e8` clears it. The next pedal move, Variax volume / tone knob (`0x280a98e0`, sources 4 / 5) or MIDI CC
  outside the global map calls `0x280a9110(model, src, cc)`, which assigns the armed target and calls the callback; a
  bypass learned this way gets threshold 5 and wait 300 (`0x280a8730`). Sources 11 and 17 (FS6, FS12) are
  refused, as is a switch the footswitch model already owns. A global CC (0-3, 32, 49-81) in learn mode only shows a
  "reserved for global functions" message. The Bypass Assign page arms bypass learn together with the footswitch
  pending assign ([footswitches.md](footswitches.md)).
- **Presets.** [verified offline] Entries are saved by `0x280aa158` and loaded by `0x280aa838`. Each element is a
  map (keys 0..13, read by `0x280a7524`) or a 0x40-byte bin record (`0x280e0114`; writer `0x280e0000`); the entry is
  linked into its source's list. Kind-0 records whose block allows it get their int value remapped (`0x281380d4`).
  An EXP source whose position setting is 2 Global raises its flag at +0x255a..c; after the load the loader calls
  `ctrl_apply(model, pedal+1, 0, ui_readPedal(pedal))` for each flagged pedal, so the physical position wins. Every
  assigned parameter also gets a slot in each snapshot ([snapshots.md](snapshots.md)).
- **Copy and paste.** [verified offline] `0x280a89ec` copies all entries of a block into the copy buffer.
  `0x280a91d4(model, block)` pastes them onto another block: kind 2 through `ctrl_assignBypass 0x280a8730` (source,
  CC, threshold, delay), kind 0 through `ctrl_assignParam 0x280a8d68` and then copies the typed min / max and +0x40;
  kind 1 is skipped; -4 when a footswitch source's switch is full. No static caller was found.
- **The Controller Assign page.** [verified offline] Layer 11 (data `0x281806d0`, fields +0x40..+0x4b) numbers the
  sources 0..19 through `0x280aaff0`; page 1 holds Snapshot Control. The full screen is in
  [screens.md](screens.md).

### Expression pedals

- **Raw read.** [verified offline] `0x10006644(p)` returns the 10-bit ADC0 value for pedal p (channels 2, 5, 3 for
  EXP 1, 2, 3; generic read `0x100062c4(adc, ch, &out)`). The volume pot is ADC0 channel 7 (`0x100065f4`).
- **Scan.** [verified offline] The 10 ms task `0x2808b8c0` does the pedal maths inline and posts class 6 events
  `{6, pedal 0..2, -, -, float at +4}`; it also posts the volume pot as class 4 with a 0.01 deadband. `0x2808bdc8(p,
  &f)` is the same maths for an on-demand read.
- **Calibration is never saved.** [verified offline] Per pedal 0x14 bytes at `0x28175a14`: +0 min raw, +4 max raw,
  +8 last posted value, +0xc deadband (0.01), +0x10 curve (1 = squared; nothing sets it), +0x11 polarity, +0x12 jack
  connected. Seeds: 450/750 onboard, 950/200 jacks. Once boot is done (flag `0x281802bc`), a 4-sample average
  (`0x28175a50`) widens min/max, and the value is `(clamp(raw, 1.1*min, 0.95*max) - lo) / (hi - lo)`; before that
  it is raw/1023. So the range is learned anew at every boot. The onboard treadle is inverted, and the polarity
  setting (68-70, `0x2808c280`) inverts again. A value is posted only when it moved by 0.01 or reached 0 or 1.
- **Seen on a unit.** [verified on a unit, 2026-12-01, read-only memory reads of the calibration records and the
  assignment entries] EXP 1 had auto-ranged to raw 242..750 since boot while EXP 2 and 3 still held the starting
  950 / 200; the deadband read 0.01 and the curve 0. The "last posted" word is a float. Two assignments were in use
  (EXP 2 to a float parameter 0..1; FS 9 to an integer parameter 1..2), laid out as above.
- **Position settings.** [verified offline] Settings 66, 71 and 72 (EXP 1, 2, 3 position): 0 Per Snapshot, 1 Per
  Preset, 2 Global, 3 Temporary (names `0x2809a8f4`). Snapshot recall applies an EXP entry only with 0; a preset load
  re-applies the physical position with 2 (Presets, above).
- **Jacks.** [verified offline] On EXP 2/3 a raw value of 1000 or more means unplugged (calibration reset, connected
  cleared); 30 ticks below 1000 (counters `0x28175a10`) mean plugged. `0x2808bdb0(p)` reads the connected flag.
  [verified on a unit: a plug in the EXP 2 jack set counter byte 1 to 30, pedal 1's connected byte and a learned
  minimum; moved to EXP 3 it did the same for pedal 2, and pedal 1 went back to 950 / 200 with its counter at 0.]
- **Toe switch.** [verified offline] The treadle posts as pedal 1 (EXP 2) when the toe state (perform view
  `0x281854a0` +0x41, getter `0x280b4078`) is 2, else as pedal 0. Plugging EXP 2 sets the state to 0; unplugging
  restores +0x42. `0x280b4e44(view, state)` takes 0, 1 or 2 (3 = refresh only): it stores +0x41 (+0x42 keeps the
  last nonzero state), redraws the EXP strip (12) labels unless the toe switch has nodes, posts 0x410a when the state
  changed, and stores a nonzero state into the current snapshot (`0x280dc07c`).
- **Listener.** [verified offline] `app_onPedal 0x280900d8` (class 6) maps pedal p to source p+1, fires learn if it
  is armed, else calls `ctrl_apply`, then shows the pedal-position popup. `ctrl_apply` is skipped while overlay 2,
  the footswitch parameter-edit overlay `fsPedalEditView 0x280bb4cc` (node `0x28185498`), is current; that overlay
  has its own class-6 listener. The popup (view +0x66 = 150, through `0x280b4e44`) is shown only while overlay 0 or
  1 is current. Class 6 is dropped while `0x28177adc` is set ([ui.md](ui.md)).
- **Virtual pedal.** [verified offline] `0x2808c140(p, value)` clamps the value to 127 and posts the same class 6
  event with value/127. The only caller found is MIDI CC 1-3 ([midi.md](midi.md)); the scan task does not use it.

### Command Center

- **Model.** [verified offline] `0x28180398` (getter `0x280928bc`, init `0x280a15f8`): +0x38 its MIDI out channel
  (DIN and USB), +0x74 `type[24]`, +0x8c `param[24][7]`, +0x1f8 six instant wait timers. Slots: 0-5 Instant 1-6, 6-17
  FS1-12, 18 EXP toe, 19-21 EXP 1-3, 22/23 Variax volume / tone knobs (names `0x280a4d54`).
- **Types.** [verified offline] 0 None, 1 MIDI CC, 2 CC toggle, 3 MIDI CC (EXP), 4 Bank/Prog, 5 Note On, 6 MMC,
  7/8 Ext Amp, 9/10 CV Out, 11 CV Toggle, 12/13 Hotkey, 14 HX Preset, 15 HX Snapshot, 16/17 HX Looper, 18-21 the
  instant MIDI CC, Bank/Prog, MMC and CV Out (names `0x280a3ae8`). Parameter 0 is the command and 1 the MIDI channel
  (0 = the base channel, setting 9); the rest follow the layout table `0x280a45f8` with limits at `0x280a3bdc`.
  Accessors: `0x280a2b6c(cc, slot)` type, `0x280a2c7c(cc, slot, k)` parameter, `0x280a2c8c(cc, slot, k, v)` set.
  The Command Center page (layer 6) shows a slot's fields 6 knobs per page for an Instant and 5 for a footswitch slot
  ([screens.md](screens.md)).
- **Firing.** [verified offline] `0x280a2020(cc, slot, pressed, 0)` runs a switch command on press or release (stock
  callers: the stomp toggle `0x280b52bc` and snapshot recall). `0x280a114c` sends a CC, `0x280a12d0` CC0 / CC32 /
  Program Change. HX Snapshot commands go through `0x280a1d00` (1 next, 2 previous, 3+ selects value-3). Snapshot
  recall fires the stored entries per type and only when they changed ([snapshots.md](snapshots.md)).
- **MMC.** [verified offline] The menu value 0..7 is Stop, Play, Forward, Rewind, Pause, Record, Punch In, Punch Out
  (paint `0x2809ffa0`). The table `0x280a3a80` turns it into the sender's code for `0x28111228`, which sends the MMC
  commands Stop, Play, Fast Forward, Rewind, Pause, Record Pause, Record Strobe (Punch In) and Record Exit (Punch
  Out) in that order.
- **Hotkey** (types 12 / 13). [verified offline] `0x280a1c4c(cc, slot, pressed)` takes the key from param 4 (+0x90)
  and up to three modifiers from params 1..3 (+0x8d..+0x8f, each 1..8 picks one of the eight HID modifier keys, 0
  none). On a press it calls `0x2809c4d8(key, flags)`, which queues a 10-byte record {0 press, key, 8 flags} into the
  ring `0x2819546c` (object `0x28195250`) and wakes task 21 `0x2809c2cc`; on a release `0x2809c580` queues "all keys
  up" (the EXP toe slot releases at once). Task 21 maps key k to HID usage k+3 (table `0x2809c5f0`) and the flags to
  the HID modifier byte, and sends the report through `0x28110a4c`. It is the only producer of USB keyboard reports
  found ([m0_usb.md](m0_usb.md)).
- **Instants on preset load.** [verified offline] The preset-event handler `0x280a257c` calls `0x280a2284`, which
  sends Instant 1-6 (or arms a wait) and re-sends the CC-toggle, CV-toggle and Ext Amp states. `0x280a25c4` fires one
  instant; the 1 ms task `0x280a1e58` fires expired waits.
- **Wait time.** [verified offline] The timers (+0x1f8 + 4*slot) count milliseconds, decremented by the elapsed time
  in the 1 ms task. The page shows the wait value 0..20 as value x 50 ms (`0x2809ffa0`, kind 30). A preset load arms
  value x 50 ms, as shown; `0x280a25c4`, whose only caller found is snapshot recall, arms value x 5 ms, a tenth of
  the shown wait.
- **Pedal slots.** [verified offline] Listener `0x280a4f90` sends pedal p to slot 19+p (skipped while overlay 2 is
  shown). `0x280a26b8` (class 6 only; `0x280a26c0` skips the class check): type 3 sends a CC on channel param 1 - 1
  (0 = the base channel), CC number param 2, value = min (param 3) + int((max (param 4) - min) * v); type 10 drives
  CV out at level = min + int((max - min) * v) of 0..100, written as `0x2808c18c(level / 100 * 1023)`. Variax knobs
  go through `0x280a4fbc` and `0x280a27f8`.

## Hook points

- **Drive any assigned target from a new source** (for example a NAM block parameter that follows EXP 1 or a CC):
  `ctrl_apply 0x280a7950(0x28180750, src, cc, valueBits)`. [verified offline]
- **Create the assignment** from a feature: `0x280a8d68` (parameter), `0x280a83dc` (setting), `0x280a8730` (bypass),
  or arm learn and let the user move a pedal. [verified offline]
- **See every pedal value**: a class 6 listener (register with `0x2808c1a4`, [ui.md](ui.md)), or the call at
  `0x28090116` inside `app_onPedal`. [verified offline]
- **A virtual pedal**: `0x2808c140(p, value 0..127)`. [verified offline]
- **Change the pedal response**: the calibration record `0x28175a14` (min/max, curve 1 = squared is honoured). RAM
  only; the next boot starts over. [verified offline]
- **A bypass wait in ms**: store twice the wanted ms at entry +0x32 (the tick adds about 2 per ms). [verified
  offline]
- **Fire a Command Center slot**: `0x280a2020(0x28180398, slot, 1, 0)` then `(.., 0, 0)` for the release. [verified
  offline]
- **Send a USB keyboard key**: `0x2809c4d8(key, flags)` then `0x2809c580()` for the release. [verified offline]

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#controllers) (U-CTL-1).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100062c4` | adc_read | H | (adc 0/1, ch, u32*) reads ADCn data register (0x400e3010/0x400e4010 + 4*ch), result bits 15:6 when DONE |
| `0x100065f4` | pot_readRaw | H | (0) -> ADC0 channel 7 (volume pot) 0..1023 |
| `0x10006644` | pedal_readRaw | H | (pedal 0..2) -> 10-bit ADC0 value via 0x100062c4; channels from bytes 0x1000c2dc = 2,5,3 |
| `0x2808b8c0` | ui_inputScanTick | H | 10 ms: footswitch scan 0x2808b7e0, detect inputs 0x2808b6c0, volume pot (0x100065f4 / 1023 -> class 4 code 0), expression pedals (class 6) |
| `0x2808bdb0` | pedal_isConnected | H | (pedal) -> cal +0x12 |
| `0x2808bdc8` | ui_readPedal | H | (pedal 0..2, float*) raw 10-bit ADC; before boot-ready raw/1023; after: 4-sample average, running min/max auto-range, v=(clamp(raw,1.1*min,0.95*max)-lo)/(hi-lo); invert for pedal 0 and for polarity flag; EXP2 without jack reads the onboard pedal |
| `0x2808c140` | ui_postPedalFromMidi | H | (pedal, value 0..127): class-6 event {6, pedal, value/127.0} via ui_event_post; tail-called by the MIDI CC map at 0x280c8262 |
| `0x2808c1a4` | ui_addListener | H | (listener): name "unknown", list 0x281759d0 + 8*class |
| `0x2808c280` | pedal_setPolarity | H | (pedal, inv) writes cal +0x11; called by setting_set/limits for settings 0x44..0x46 (EXP 1-3 polarity) |
| `0x2808fe58` | app_onTick | H | class-3 listener: walks the 20 timed-bypass queues at 0x281807fc (controller model +0xac), adds 20 to entry +0x34 per 10 ms tick; at +0x32: mode 0 toggles the block, modes 1 and 2 bypass it |
| `0x280900d8` | app_onPedal | H | Class 6 listener: pedal code 0..2 -> src code+1; learn armed -> ctrl_learnFire(model,src,4); else ctrl_apply(model,src,0,value); then pedal-position popup on perform view (code<2) |
| `0x280928ac` | ctrl_getModel | H | Returns 0x28180750 (controllers model) |
| `0x280933bc` | app_init | H | app init: registers the 8 views, 12 layers and 3 overlays and their listeners; calls presetMgmt_init through 0x28104274 at 0x280934cc |
| `0x2809c2cc` | hotkey_task | H | task 21: ring records -> HID reports {modifier byte, usage = table 0x2809c5f0\[key\] = key+3} via 0x281109fc / 0x28110a4c |
| `0x2809c4d8` | hotkey_queuePress | H | (key 0..99, 8 modifier flags; 0 = no key, above 99 returns 1): queues a 10-byte record {0, key, flags} into ring 0x2819546c (object 0x28195250) and wakes task 21; a full ring drops the key |
| `0x2809c580` | hotkey_queueRelease | H | queues {1, 0...} (all keys up) |
| `0x2809c5f0` | hidKbd_usageTable | H | 100 bytes: 0, then HID usages 0x04..0x66 for keys 1..99 |
| `0x2809f70c` | bypassAssign_behaviourNames | H | u32\[3\] string pointers indexed by kind-2 entry +0x36: 0 Toggle, 1 Heel Down, 2 Toe Down |
| `0x2809ffa0` | ccInsp_paintValue | H | Command Center value text; kind 30 = value x 50 + " ms"; MMC names order Stop, Play, Forward, Rewind, Pause, Record, Punch In, Punch Out |
| `0x280a114c` | cc_sendCC | H | (cc, slot) sends Control Change: channel = param1-1 or base channel (setting 9), CC# param2, value param3, via 0x28111190(cc+0x38, msg) |
| `0x280a12d0` | cc_sendBankProg | H | (cc, slot) sends CC0 (param2-1), CC32 (param3-1) and Program Change (param4-1), each only if nonzero |
| `0x280a15f8` | cc_init | H | Registers tick listener, creates MIDI out channel (route 3) and attaches it to the MIDI manager, starts cc_waitTask |
| `0x280a1c4c` | cc_fireHotkey | H | (cc, slot, pressed): key +0x90, three modifier picks +0x8d..+0x8f -> 0x2809c4d8; release 0x2809c580 (EXP toe slot releases at once) |
| `0x280a1d00` | cc_snapshotCommand | H | command-center action byte: 1 next, 2 previous, >=3 select (byte-3) |
| `0x280a1e58` | cc_waitTask | H | 1 ms task (prio 0x10): counts instant wait timers down and fires the expired instant command |
| `0x280a2020` | cc_fireSwitch | H | (cc, slot, pressed, ?): runs a footswitch or toe command on press / release (CC, CC toggle, Bank/Prog, Note, MMC, Ext Amp, CV out, Hotkey, HX snapshot / looper); callers found 0x280b52bc, 0x280db1ec |
| `0x280a2284` | cc_sendOnPresetLoad | H | instants 1-6: timer = wait param x 50 ms (matches the UI) |
| `0x280a257c` | cc_onPresetEvent | H | preset-management event handler: event {1, 6} -> cc_sendOnPresetLoad; {3, 0x11} -> hotkey release-all 0x2809c580 |
| `0x280a25c4` | cc_fireInstant | H | (cc, slot, useWait): arms timer = wait param x 5 ms (UI shows x 50 ms); only caller snapshot_select |
| `0x280a26b8` | cc_onExpPedal | H | class-6 only: type 3 CC = min + int((max-min)*v) on param channel (0 = base); type 10 CV level min..max of 0..100 -> 0x2808c18c(level/100*1023) |
| `0x280a2b6c` | cc_getType | H | (cc, slot) -> type byte +0x74+slot; 0x280a2c7c (cc,slot,k) -> param +0x8c+7*slot+k |
| `0x280a2c8c` | cc_setParam | H | (cc, slot, k, v) stores a param, syncs FS LED state for toggle kinds, snapshot copy, posts 0x24112 if changed |
| `0x280a3a80` | cc_mmcCodeTable | H | u8\[8\]: MMC menu value -> sender code for 0x28111228 (Stop, Play, Fast Forward, Rewind, Pause, Record Pause, Record Strobe, Record Exit) |
| `0x280a3ae8` | cc_typeNames | H | 22 Command Center type names, 10 bytes each |
| `0x280a45f8` | cc_typeLayout | H | u8\[22\]\[7\] param kind per type and param index (kind 1 MIDI Ch, 2 CC#, 3 value, 6/7 dim/lit, 8-10 bank/prog, 30 wait time...); limits per kind {min,max,?,default} at 0x280a3bdc |
| `0x280a4d54` | cc_slotNames | H | 24 slots, 0x13 B each: 0-5 Instant 1-6, 6-17 Footswitch 1-12, 18 EXP Toe Switch, 19-21 EXP 1-3, 22 Variax Volume Knob, 23 Variax Tone Knob |
| `0x280a4f90` | cc_expListener | H | Class 6 listener (registered by 0x280a55f0): pedal 0..2 -> cc_onExpPedal slot 19+pedal, skipped while overlay 2 is shown; 0x280a4fbc = Variax knob (route 4 MIDI CC) -> 0x280a27f8 |
| `0x280a7168` | ctrl_freeSlot | H | (model, i) frees entry i (slot=0x40, kind/src cleared, unlinked) and sends the editor change event 0x14110 |
| `0x280a7314` | ctrl_removeSlot | H | (model, i, refreshFs) frees entry i with footswitch label refresh and snapshot cleanup (0x280da8d4) |
| `0x280a73c0` | ctrl_notifyEditor | H | Builds the 0x3c-byte change record for an entry and posts event 0x14110 (0x280ea058); 0x280a8c10 is the same with a null check |
| `0x280a7524` | ctrl_unpackEntry | H | controller entry parser: keys 0-13 by kind; legacy layout (key 4 a map) keys 6-12 |
| `0x280a7930` | ctrl_sourceName | H | (src) -> name from 0x280aaff0: None, EXP Pedal 1-3, Variax Vol/Tone, Footswitch 1-12, MIDI CC, Snapshots |
| `0x280a7950` | ctrl_apply | H | (model, src, cc, value 0..1) walks the source's list under the DSP model lock; kind 0 parameter, 1 setting, 2 bypass: MIDI (src 18) bypassed = value < 0.5 at once; ... |
| `0x280a806c` | ctrl_learnActive | H | Returns learn-armed byte +0x2558; 0x280a80e8 clears it |
| `0x280a8078` | ctrl_learnArmParam | H | Arms learn for a block param: sets cb/ctx, block +0x2560, half +0x2564, sel +0x2568, param +0x256c, flag +0x2570, +0x2558=1 kind 0 |
| `0x280a80a8` | ctrl_learnArmSetting | H | Arms learn for a global setting (kind 1; target +0x2564, setting id +0x2560) |
| `0x280a80cc` | ctrlModel_startLearn | H | (model, cb, ctx, block): +0x2550 cb, +0x2554 ctx, +0x2558 = 1 active, +0x2559 = 2 (bypass assign), +0x2560 block |
| `0x280a80fc` | ctrl_findParamEntry | H | (ctrlModel, position, modelB, -, paramWord, paramByte, *index): first used kind-0 entry matching; returns entry (model+0x14C+0x48*i) or 0 |
| `0x280a8184` | ctlModel_findById | H | kind 1, u16 id at +0x30 |
| `0x280a81e8` | ctlModel_findBypass | H | kind 2, controller type != 0x12, pos |
| `0x280a8254` | ctlModel_findBypass12 | H | kind 2, controller type == 0x12, pos |
| `0x280a83dc` | ctrl_assignSetting | H | (model, src, cc#, target, settingId u16) assign/replace a global-setting entry (kind 1); src 0 = unassign |
| `0x280a8730` | ctrl_assignBypass | H | (model, src, cc#, block, threshold %, u16) assign a block-bypass entry (kind 2); src 0 = remove; seeds state from current pedal position |
| `0x280a89ec` | ctrl_copyBlock | H | Copies all entries that target a block into the buffer model+0x134c (count +0x254c); 0x280a91d4 pastes them onto another block (M) |
| `0x280a8d68` | ctrl_assignParam | H | (model, src, cc#, block, sel, param, flag u8, half) assign/replace a block-parameter entry (kind 0); min/max seeded from the param limits (0x2814a834); errors with "Too many controller assignments!"; notifies editor + snapshots |
| `0x280a9110` | ctrlModel_learnFrom | H | (model, source, value): if learning takes the source (footswitch 6..17 refused when the footswitch model owns it) by mode +0x2559: 0 controller assign, 1 snapshot, 2 bypass assign; then calls the callback |
| `0x280a91d4` | ctrl_pasteBlock | H | pastes the copy buffer onto a block: kind 2 via 0x280a8730, kind 0 via 0x280a8d68 + min/max copy, kind 1 skipped |
| `0x280a9f78` | ctrl_init | H | boot init from app init: handler 0x280a9aa9, mutex, empty lists, every entry freed, learn state cleared |
| `0x280aa158` | ctrl_serializeAssign | H | assignment -> msgpack map {0 src,1 cc,2 min,3 max,4 kind,5 pos; kind0 6 param ref,7 A/B,13 snapCtl; kind1 8 setting id,13; kind2 9 thr,10 wait,11 state,12 behaviour} |
| `0x280aa838` | ctrl_loadPreset | H | EXP 1-3 entries with position setting 2 flagged (+0x255A..C), then current pedal re-applied via ctrl_apply |
| `0x280aaff0` | ctrl_sourceNames | H | Controller source ids: 0 None, 1-3 EXP Pedal 1-3, 4 Variax Vol, 5 Variax Tone, 6-17 Footswitch 1-12, 18 MIDI CC, 19 Snapshots (u32 string ptrs) |
| `0x280b4078` | expToe_getState | H | Returns byte +0x41 of perform view 0x281854a0 = EXP toe state (1 EXP 1, 2 EXP 2, 0 external EXP 2 present); +0x42 previous |
| `0x280b4e44` | expToe_setState | H | (view, 0/1/2, 3 refresh): +0x41 (+0x42 last nonzero), EXP strip labels, 0x410a on change, 0x280dc07c when nonzero |
| `0x280b6320` | fsPerf_stompToggle | H | (view, fs): walks the switch's nodes; type 1 flips node +0x20, refreshes the colour and calls 0x281483d0(preset, blockPos, bypassed = !on, 1); looper blocks go to the looper code; types 2/4 ctrl_apply source fs+6; type 3 Command Center |
| `0x280bb4cc` | fsPedalEditView_handler | H | overlay 2 (node 0x28185498): registers its own class 1/6/3 listeners; while current, app_onPedal skips ctrl_apply |
| `0x280c8720` | midiIn_onCC | H | CC on the receive channel (setting 9, or 16 = omni): CC 4..31, 33..48, 82..127 -> controller value or learn; others -> global CC functions, or "This MIDI CC# is reserved..." while learning |
| `0x280da8d4` | snapshot_removeParam | H | (model, ctlIdx): delete that param entry from all 8 records, shift the rest, count-1 (called when a controller assignment is cleared) |
| `0x280dc07c` | snapshot_setPedalState | H | stores the EXP toe state 1 / 2 into the current record +0x2c5 unless Snapshot Edits = Discard; called by 0x280b4e44; recalled at the end of select |
| `0x280e0000` | ctrlSer_writeRecord | H | Packs one entry into the 0x40-byte record at 0x281b9f8c (inverse of 0x280e0114), adds the element index and writes it as msgpack bin16 |
| `0x280e0114` | ctrl_entryKindFields | H | Shows per-kind entry fields: kind0 +0x30 i32 selector (-2 / -3 from +0x3c==0/1), +0x34 u32 param index, +0x38 u8 flag, +0x3c u32, +0x40 u8; kind1 +0x30 u16 setting id, +0x32 u8; kind2 +0x30 u8 state, +0x31 u8 threshold %, +0x32 u16, +0x36 u8 mode. ... |
| `0x28110a4c` | hidKbd_send | H | M4: ipc_send(4, 0, 2*n, reports), n <= 4 |
| `0x28111228` | midiCh_sendMmc | H | (chan, 0..8) -> message types 8..0x10, sent on all channel ports |
| `0x281380d4` | core_posIsIrBlock | H | (h, pos): true when the position is a block slot, the block is not empty (record+0 != -1) and its block type (record+0x44) is 0x13..0x15 (IR blocks); no lock; callers ctrl_apply, ctrl_savePreset, ctrl_loadPreset, midiIO_globalCC, snapshot_select |
| `0x2813a894` | helixCore_setBlockBypassed | H | (h, pos, bypassed): 1 = off; notice 0x1105 {pos, bypassed} |
| `0x2813abdc` | helixCore_setParam | H | (h, pos, query {sel, paramIdx, kind}, packed5): sel -2 at a split / join position sets split / join parameters (notices 0x1506 / 0x1606); otherwise helixCoreInt_setBlockParam 0x2813f3f4 and notice 0x1406 when the value changed |
| `0x2813f3f4` | helixCoreInt_setBlockParam | H | query sel -3 on a dual-block element (type 6) = second model's parameter; -2 = first model |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit, fsStomp, ctrl assign, MIDI) |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag 0x2818a32c is 0 or source is 0xe |
| `0x28175a10` | g_pedalPlugCount[3] | H | Ticks with raw<1000 per jack pedal; >29 (~300 ms) marks connected; raw>=1000 resets cal and count |
| `0x28175a14` | g_pedalCal[3] | H | Per pedal 0x14 B: +0 min raw, +4 max raw (seeded 450/750 onboard, 950/200 jacks), +8 last posted value, +0xc deadband 0.01, +0x10 curve (1 = squared, never set), +0x11 polarity, +0x12 jack connected. Not persisted: auto-range every boot |
| `0x28175a50` | g_pedalAvg[3] | H | Per pedal 0x14 B: u32\[4\] last raw samples, +0x10 count, +0x11 ring index |
| `0x28177adc` | g_inputBlocked | H | drops classes 1,2,6 in ui_postEvent |
| `0x28180398` | g_commandCenter | H | Command Center model (getter 0x280928bc): +0 preset-event handler 0x280a257d, +4 tick listener (0x280a10e0 ext-amp pulse timers +0x20/+0x24), +0x38 MIDI out channel (DIN+USB), +0x74 u8 type\[24\], +0x8c u8 param\[24\]\[7\], +0x1f8 i32 instant wait timer\[6\] |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list (bypass-threshold), +0x14c 64 entries x 0x48, +0x134c copy buffer (8 entries), +0x254c copy count ... |
| `0x281807fc` | g_ctrlTimedBypassQueues | H | ctrl model +0xac: 20 list heads (8 B) of kind-2 entries waiting for their delay, linked by entry +8 |
| `0x281854a0` | g_fsPerformView | H | footswitch overlay data (0x118 B): +0x3c shown, +0x40 footswitch mode, +0x41 toe state, +0x44 current preset, +0x4c first preset of the bank, +0x65 TAP BPM countdown, +0x6b pressed\[12\], +0x77 touched\[12\], +0xb0 stomp count, +0xb4..+0xbe setting bytes |
| `0x28195250` | g_hidKbd | H | +0 init flag, +0x20c task id, +0x210 run flag, +0x214 sem, +0x21c record ring, +0x3cc mutex (0x2819561c) |
