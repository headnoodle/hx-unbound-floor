# MIDI in and out

- **Covers:** the MIDI ports and objects, the input path and its settings, the CC map, Program Change, sending, clock
  in.
- **Read when:** handling MIDI input or sending MIDI.
- **Related:** [controllers.md](controllers.md), [snapshots.md](snapshots.md), [m0_usb.md](m0_usb.md),
  [kernel.md](kernel.md).

How firmware 3.80.0 receives and sends MIDI: the ports, the objects that connect them, the input path and its Global
Settings, the fixed CC map, Program Change, MIDI clock, and the calls a feature can use to send. All addresses are
in Entry 0; the main program is in SDRAM (`0x28xxxxxx`) and the kernel drivers in local SRAM (`0x1000xxxx`). Code is
Thumb, so add 1 to call. Controller assignments that MIDI CCs drive are in [controllers.md](controllers.md); what
the app does with incoming clock and the tempo is in [snapshots.md](snapshots.md); task numbers are those of
[kernel.md](kernel.md).

## At a glance

Where an incoming CC or Program Change goes:

```mermaid
flowchart TD
    din["DIN in: UART 1, 31250 baud<br/>rx task 22, 0x100067ac"] --> mgr["midiManager 0x28110104 (DIN)<br/>0x2811007c (USB)"]
    usb["USB MIDI in<br/>IPC receive task 4"] --> mgr
    mgr -->|"only while 0x28110744 = 1"| rx["midiIO rx 0x280c87b8 (DIN)<br/>0x280c89e8 (USB)"]
    rx -->|"MIDI Thru, setting 10"| out["both outputs"]
    rx -->|"clock F8 FA FB FC"| clk["clock rx 0x2809cbb4"]
    rx -->|"CC on the base channel, setting 9"| cc["CC filter 0x280c8720"]
    rx -->|"PC, setting 12"| pc["0x280c7cc8 Program Change"]
    cc -->|"CC 0-3, 32, 49-81"| g["global map 0x280c7d98"]
    cc -->|"every other CC"| ctl["ctrl_apply 0x280a7950<br/>source 18 + CC number"]
    g -->|"CC 49-59, 71"| ring["key ring 0x281b8780"]
    g -->|"CC 69"| snap["snapshot_select 0x280db1ec"]
    g -->|"CC 75-80"| par["parameters 1-6 of the selected block"]
    ring --> work["app task 27, worker 0x280c7a98"]
    pc --> work
    work -->|"key codes, only under the performance view"| key["key_event 0x2808bca0"]
    work -->|"pending load"| load["preset_load 0x28104484"]
```

## Key facts

### Ports and objects

- **Ports.** [verified offline] Three ports, each a bit in a port mask: 1 DIN, 2 USB, 4 Variax VDI.
  - DIN: UART 1 at 31250 baud (`0x100069d0`), receive task 22 `0x100067ac` (priority 0x3d). Bytes are parsed by
    `0x10006f28` (below) and handed to the registered callback. A soft-thru flag (`0x10083f08`) echoes each byte.
    Send: `0x10006884` encodes and writes one message under the mutex `0x10083d00`; `0x100068e0` writes a Line 6
    SysEx (manufacturer id 00 01 0C).
  - USB: `midiUsb` (`0x2810fcf0..`), message send `0x2810fda0`, raw send `0x2810fe84`. Incoming USB MIDI arrives
    from the M0 core over IPC channel 1 (`0x2810fbf0`) in the IPC receive task 4 ([m0_usb.md](m0_usb.md)).
  - Variax VDI: raw send `0x10009068`, message send `0x100090c4` (variax.c; not mapped further).
- **The byte parser.** [verified offline, emulated] `0x10006f28(state, byte, slot)` is a running-status MIDI parser
  shared by the kernel's MIDI-style links; `0x10006f10(state, SysEx buffer, size)` resets it before each slot is
  filled. It returns 1 when a message is complete. The slot it fills: +0 kind (3 CC, 5 Program Change, 7 SysEx), +8
  the channel (0-based) or the SysEx length, +9 / +0xa the data bytes, +0x10 the SysEx bytes F0..F7. Running status
  is kept for channel messages; a SysEx is collected from F0 to F7, and any status byte ends an open SysEx (an F7 is
  appended). Real-time bytes (F8, FA, FB, FC, FE, FF) and F6 are emitted at once but also replace the running
  status, so data bytes that follow a clock byte without a new status byte are dropped. midiIO drops Active Sensing
  (FE) first.
- **Manager.** [verified offline] `0x282c579c` (getter `0x28114db8`, init `0x28110680`) hooks the three drivers'
  receive callbacks (`0x28110104` DIN, `0x2811007c` USB, `0x28110188` Variax), keeps one input list per port (+4
  DIN, +0xc USB, +0x14 Variax) and port-enabled bytes at +0x44 / +0x45 / +0x46. `0x28110248` links an input channel
  into the lists of its ports; `0x28110508` fills an output channel's send functions.
- **Channel object** (0x3c bytes). [verified offline] +0 manager, +4 port mask, receive callbacks +0x10 / +0x1c /
  +0x28, raw sends +0x14 / +0x18 / +0x1c, message sends +0x20 / +0x24 / +0x28, port enabled +0x38..+0x3a.
  `0x28110eb4(chan, route, handler)` initialises one.
- **Message struct.** [verified offline] As channel callbacks see it: +0 kind (1 message, 2 SysEx {pointer,
  length}), +4 type, +8 u32 time, +0xc channel, +0xd data 1, +0xe data 2. Types: 0 note off, 1 note on, 2 poly
  aftertouch, 3 CC, 4 pitch bend, 5 Program Change, 6 channel aftertouch, 8..0x10 MMC (stop, play, deferred play,
  fast forward, rewind, record strobe, record exit, record pause, pause), 0x11..0x17 F8, F9, FA, FB, FC, FE, FF. The
  encoder `0x10007094` turns it into bytes.
- **midiIO objects.** [verified offline] `0x280c8cf0` (from app init) creates the mutex `0x281b8844`, the deferred
  work signal `0x281b8854` (callback `0x280c7a98`), the outputs `0x281b87cc` (DIN) and `0x281b8860` (USB), the input
  channel `0x281b8808`, the Variax channels `0x281b88d4` / `0x281b889c`, and the MIDI clock receive and send parts.

### Input

- **Input path.** [verified offline] The manager copies each message (`0x282c4ac4` DIN, `0x282c4adc` USB) and calls
  every input channel of that port, but only while `0x28110744` is 1 (USB also needs `0x282c4ad8`). The midiIO
  callbacks `0x280c87b8` (DIN) and `0x280c89e8` (USB) then apply the settings, under the mutex `0x281b8844`:
  - **MIDI Thru** (setting 10) forwards the message to both outputs.
  - **Base channel** (setting 9; 16 = omni): CCs on other channels are ignored (the test is in `0x280c8720`). With
    omni, channel 16 is ignored while `0x281b8910` is set (the Variax mirror).
  - **PC Receive** (setting 12: 1 DIN, 2 USB, 3 both).
  - **MIDI Over USB** (setting 11) gates USB sending (below).
  - Clock and transport (F8, FA, FB, FC) go to the clock receiver with the port (1 DIN, 0 USB).
  - CC 32 stores a pending bank for the next Program Change; a CC 69 right after a Program Change (flag
    `0x281b8851`) is stored as the snapshot for the pending load (snapshot model +0x19b2 / +0x19b3).
  - A Universal Identity Request gets a reply (below).
- **Identity reply.** [verified offline] The request must be exactly the six bytes F0 7E 7F 06 01 F7 (device id
  7F) and arrive while MIDI input dispatch is on (no editor session). The answer is a standard 17-byte identity
  reply (F0 7E 7F 06 02, Line 6's id 00 01 0C, then family, model and version bytes, F7). It always goes out on the
  USB output `0x281b8860` as raw bytes (`0x28111040`, no MIDI Over USB check), never on DIN, whichever port the
  request came from.
- **MIDI input is off during an editor session.** [verified offline] `0x28110668(on)` writes `0x28110744`. The
  editor's session pseudo-command 0xFF passes 0 and 0xFE passes 1 ([editor_protocol.md](editor_protocol.md)), so the
  Floor ignores all incoming MIDI while HX Edit holds a session.
- **Busy.** [verified offline] `0x28093018` returns the busy byte `0x2818a325`. A Program Change, and the CCs that hand work
  to the app task (49-59, 67, 71, 72), are **dropped** when they arrive while it is set: the handlers return before
  storing anything. A load target already stored stays pending: the worker skips the load while the app is
  busy and leaves `0x281b8851` set ([preset_load_save.md](preset_load_save.md)).
- **CC filter.** [verified offline] `0x280c8720` sends CC 0-3, 32 and 49-81 to the global map `0x280c7d98`. Every
  other CC (4-31, 33-48, 82-127) goes to the controller layer as `ctrl_apply(0x28180750, 18, cc, value/127)`, or to
  learn (`0x280a9110`) when learn is armed ([controllers.md](controllers.md)). With learn armed, a global-map CC is
  not run: a 2-second "reserved for global functions" message is shown instead (`0x280cd194`). A CC assigned to a
  block's bypass bypasses the block for values 0-63 and turns it on for 64-127.
- **The global CC map** (`0x280c7d98`, a `tbh` switch at `0x280c7dac`, cases 1..0x51). [verified offline]
  - CC 1-3: EXP 1-3 as a class 6 pedal event (`0x2808c140`).
  - CC 49-53 and 54-58: FS1-5 and FS7-11 (key codes 0x20-0x24 and 0x26-0x2a), queued in the key ring and replayed
    by the app task **only while the performance view (overlay 0) is current**; the tuner view is closed first. A
    momentary switch gets a press for a value above 63 and a release for 63 or less; a latching switch gets a press
    and a release for any value. CC 59 (code 0x2c) toggles the EXP toe through `0x280b909c` for any value.
  - CC 60-63, 65 and 66: looper commands (`0x280c7604`; values and commands in [snapshots.md](snapshots.md)); CC 64:
    tap tempo (`0x280dd7c8`); CC 67 (deferred): 64 or more shows the looper footswitch mode, below 64 leaves it.
  - CC 68 tuner on/off; CC 69 snapshot (0-7 select, 8 next, 9 previous) through `0x280db1ec`; CC 72 preset up/down
    (deferred load).
  - **CC 71** footswitch mode: 0 and 1 write setting 21 (footswitch mode) = 0 stomp / 1 preset, leaving snapshot
    mode first (`0x280b792c`); 2 runs the mode change `0x280b78c8` at once when the performance view is shown, else
    shows it and sets the pending flag +0x12 for the worker; 3 opens overlay 1; **4 and above queue key code 0x25 (the
    MODE switch, FS6)** in the key ring.
  - **CC 75-80 set parameters 1-6 of the selected block**, following the knob page, scaled to each parameter's range.
  - CC 74 (any value) saves the current preset (`0x281043b4`, `0x28104618`). It runs in the MIDI receive task
    itself, taking the preset mutex and then the HelixCore lock under the MIDI mutex, and no path from it to the UI
    listener mutex was found ([kernel.md](kernel.md)).
  - **CC 81** (deferred to the app task) pages the block editor: while the block inspector (layer 1, data
    `0x28185254`, byte +0; [screens.md](screens.md)) is open, 64 or more goes to the next parameter page
    (`0x280afde4`) and 63 or less to the previous one (`0x280afcd0`); past the last (first) page of a dual block it
    selects the other model. With the inspector's flags +0x93 / +0x94 set on view 0 it steps the block's model
    instead (`0x280925e8` +1 / -1). No other caller of these two functions was found.
- **Key ring and deferred work.** [verified offline] The ring `0x281b8780` holds 32 entries of {key code, value}
  (read index `0x281b87c0`, write index `0x281b87c1`). The pending block `0x281b8840` holds the looper command (+0),
  the CC 32 bank (+0x0c, valid +0x0d), the CC 81 value (+0x0e) and pending flags (+0x0f looper, +0x10 CC 81, +0x11 PC,
  +0x12 footswitch mode). The worker `0x280c7a98` runs in the app task (task 27): it loads a pending preset, runs the
  looper command, the footswitch-mode change (`0x280b78c8` and a repaint) and the CC 81 page step, then drains the
  ring into `key_event 0x2808bca0` (CC 59 excepted, above).
- **Program Change.** [verified offline] `0x280c7cc8` takes the setlist from the pending CC 32 bank or the current
  one (`0x281043c0`) and ignores a Program Change for the setlist / preset that is already current (`0x281055c4`).
  Otherwise it stores the target (`0x281b87c8` setlist, `0x281b87c4` preset), sets `0x281b8851` and raises the
  worker, which calls `preset_load 0x28104484(setlist, preset)`. `preset_load` turns the meters off, loads, and sends
  the load notices. [verified on a unit] Program Change over USB loads presets (FINDINGS 2026-11-06: PC 21 / 22 gave
  06B / 06C in setlist USER 1).

### Output

- **Sending.** [verified offline]
  - `midiIO_send 0x280c8c18(msg)`: a Program Change goes where **MIDI PC Send** (setting 77: 0 none, 1 DIN, 2 USB,
    3 both) says; every other type goes to USB `0x281b8860` and DIN `0x281b87cc`.
  - `0x28111190(chan, msg)` checks that the channel is registered and calls `0x28110ce0`, which sends on all the
    channel's ports. It reads setting 11 (MIDI Over USB) and USB sending needs it on. It is forced on in boot modes
    1 and 2 (`0x28114c64`), factory modes started by footswitches held at power-on ([footswitches.md](footswitches.md)).
  - `0x28111040(chan, bytes, len)` sends raw bytes (SysEx).
  - `0x281111ac(chan, ch, cc, value)` sends a CC and `0x281111ec(chan, ch, program)` a Program Change;
    `0x28111228(chan, 0..8)` sends MMC as message types 8..0x10 (Stop, Play, Deferred Play, Fast Forward, Rewind,
    Record Strobe, Record Exit, Record Pause, Pause) through `0x28110ce0`.
  - The looper echoes CC 60-63 ([snapshots.md](snapshots.md)); the Command Center sends on its own channel
    (`0x28180398` + 0x38, DIN and USB).
- **Duplicate PC Send** (setting 79). [verified offline] On snapshot recall an Instant Command Center entry is
  re-sent only when its bytes changed; with setting 79 on, an Instant Bank/Prog entry (type 0x13) counts as changed,
  so it is sent on every snapshot change. The Program Change sent after a preset load (with MIDI PC Send on) is
  skipped when the setlist / preset pair equals the last one sent, unless setting 79 is on
  ([preset_load_save.md](preset_load_save.md)).
- **Snapshot CC Send** (setting 135). [verified offline] When it is 1, a snapshot change sends CC 69 = the snapshot
  number on the base channel ([preset_load_save.md](preset_load_save.md)).
- **Clock out.** [verified offline] `0x2809cd3c` sets up the sender: state `0x28196b28` (0x29c bytes) with its own
  DIN channel (+0x218, `0x28196d40`, route 1) and USB channel (+0x254, `0x28196d7c`, route 2), the task handle
  +0x204, a timer +0x20c {BPM x 10, period, due time}, the enable flags +0x290 USB and +0x291 DIN and the semaphore
  +0x294; it starts at 120.0 BPM. App init applies setting 76 Send MIDI Clock through `0x2809ce84(mode)` (0 off, 1
  DIN, 2 USB, 3 both), which sends FA on a port that turns on and FC on one that turns off. `0x2809ce54(bpm)` sets
  the period to 2.5e6 / BPM us (24 clocks per quarter note). The task `0x2809cc8c` (task 35) sends F8 to each
  enabled port, moves the due time on by one period, skips ticks it missed, and sleeps until the next one is due;
  with both ports off it waits on the semaphore `0x28196dbc`.
- **Clock restart on snapshot reselect.** [verified offline] Selecting the snapshot that is already current, with
  setting 76 on, calls `0x2809ce84(0)` (FC) and then `0x2809ce84(mode)` (FA), before Snapshot Reselect is checked.

### Clock in

- **Receive.** [verified offline] The midiIO callbacks queue 8-byte records {port, kind, -, u32 value} into the ring
  `0x28196948` (mutex `0x28196940`, semaphore `0x28196938`): FA / FB kind 0 (`0x2809caec`), FC kind 2
  (`0x2809cb50`), F8 kind 3 with the message time in us (`0x2809cbb4`). No code that queues kind 1 was found.
- **Tracking.** [verified offline] Task 32 (`0x2809c660`) feeds each record to one clock tracker per port (port 0 at
  `0x28195648`, port 1 at `0x28195870`), and task 33 sends each tracker the uptime every 500 ms. A tracker is idle
  or running: the first F8 starts it, later F8s give the tempo (tenths of a BPM = 25,000,000 / interval in us, kept
  for 18.0..300.0 BPM and smoothed), FC stops it, and no F8 for about 0.5 to 1 s counts as clock lost.
- **Listeners.** [verified offline] Task 34 (`0x2809c788`) passes the tracker events to four listener lists of the
  receiver `0x28195624`: 0 start / continue, 1 stop (FC), 2 clock lost, 3 tempo (float BPM). `0x2809cc18(list, cb,
  node)` adds a listener. Each stock listener accepts a port by setting 13 Receive MIDI Clock (mirror `0x28188e98`:
  1 port 1, 2 port 0, 3 both, 0 none). Port 1 is DIN and port 0 USB (the DIN and USB callbacks post them), which
  matches the setting's value names 1 MIDI and 2 USB. While incoming clock drives the tempo, `0x2818a32c` is 1 ([snapshots.md](snapshots.md), Tempo).

## Hook points

- **A new global CC**: patch an entry of the `tbh` table at `0x280c7dac`, or catch a CC in `0x280c8720` before it
  falls through to `ctrl_apply`. [verified offline]
- **Task context.** [verified offline] This code runs in the task that received the MIDI, with `0x281b8844` held:
  the DIN receive task 22, or for USB the IPC receive task 4, which also holds the IPC dispatch lock
  ([m0_usb.md](m0_usb.md)); keep work there short. Stock code defers preset loads, looper-block commands, mode
  changes, page steps and key presses to the app task (task 27). A feature should do the same for UI work: queue a
  signal with `app_postWork 0x28092fac(signal)` ({link, link, callback}; it wakes the app task; queuing a signal
  that is already queued does nothing). Snapshot select, tap tempo and `ctrl_apply` take their own locks and are
  called directly by stock code.
- **Send MIDI**: build the message struct and call `0x280c8c18`, or `0x281111ac` / `0x281111ec` on an existing
  channel, or `0x28111040(0x281b8860 or 0x281b87cc, bytes, len)` for SysEx. [verified offline]
- **Follow the incoming tempo**: add a list-3 listener with `0x2809cc18(3, cb, node)`, or read the clock BPM ring
  `0x28195684` (tenths of a BPM). [verified offline]

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#midi) (U-MIDI-1).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100067ac` | midiDin_rxTask | H | task 22: reads UART1 bytes, echoes each one when the soft-thru flag 0x10083f08 is 1, parses them with 0x10006f28 into 0x10082c68 and calls the registered receive callback (0x10082cf0, the MIDI manager's 0x28110104) |
| `0x10006884` | midiDin_sendMsg | H | Encode (0x10007094) and write one message to UART 1 under mutex 0x10083d00 |
| `0x100068e0` | midiDin_sendL6Sysex | H | Writes F0 00 01 0C + payload + F7 (Line 6 manufacturer id) to DIN |
| `0x100069d0` | midiDin_init | H | DIN MIDI on UART 1 at 31250 baud, rx task 0x100067ac (prio 0x3d), sets ready flag 0x10082cd8 |
| `0x10006f10` | midi_parserInit | H | (state, sysex buffer, size) resets the parser; called before each ring slot is filled |
| `0x10006f28` | midi_parseByte | H | (state, byte, slot) running-status MIDI parser; slot {+0 kind 3 CC/5 PC/7 SysEx, +8 channel 0-based or SysEx length, +9 data1, +0xa data2, +0x10 SysEx bytes F0..F7}; returns 1 when complete |
| `0x10007094` | midi_encode | H | Message struct -> bytes. Types: 0 note off, 1 note on, 2 poly AT, 3 CC, 4 pitch bend (u16 at +10), 5 PC, 6 channel AT, 8..0x10 MMC (F0 7F 7F 06 01..09 F7: stop, play, deferred play, FF, rewind, punch in, punch out, rec pause, pause), 0x11..0x17 = F8, F9, FA ... |
| `0x10009068` | variaxDrv_sendRaw | H | Encodes a message and sends it (header type 2) |
| `0x100090c4` | variaxDrv_sendSysex | H | Sends F0 00 01 0C + payload + F7 (header type 2) |
| `0x2808bca0` | ui_keyEvent | H | (code, down): press/hold/release state machine, posts class 1 |
| `0x2808c140` | ui_postPedalFromMidi | H | (pedal, value 0..127): class-6 event {6, pedal, value/127.0} via ui_event_post; tail-called by the MIDI CC map at 0x280c8262 |
| `0x280925e8` | app_stepBlockModel | H | (dir) page-key chord on home: next (0x28149acc) / previous (0x2814a1a0) model for the selected block; before the first clears it (0x281392f4) |
| `0x28092fac` | app_postWork | H | Queue a signal {link,link,callback} on the app work list 0x2817f2b4 and wake sem 0x2817f2a8 unless already queued |
| `0x28093018` | app_isBusy | H | returns byte 0x2818a325; a MIDI Program Change and the CCs that hand work to the app task are dropped on arrival while it is set |
| `0x2809c660` | midiClkIn_drain | H | task 32: 8-byte events {port, kind 0..3, -, -, u32 time} -> 0x2811193c / 0x281119b4 / 0x281119f0(time) / 0x28111978 on clock-in instance +0x24 (port 0) or +0x24c (port 1) |
| `0x2809c788` | midiClk_notifyTask | H | ring 0x28196a18 (12-B {port, -, event{kind, -, value}}): tracker kind 0/2 -> list 0, 1 -> list 1, 3 -> list 2, 4 -> list 3 with tenths/10 as float |
| `0x2809caec` | midiClk_postStart | H | (port 0/1): ring 0x28196948 record {port, kind 0}; called by the MIDI-in handlers for FA and FB |
| `0x2809cb50` | midiClk_postStop | H | (port): ring record kind 2; called for FC |
| `0x2809cbb4` | midiClk_postTick | H | (port, timestamp us): ring record kind 3; called for F8 |
| `0x2809cc18` | midiClk_addListener | H | (list 0..3, cb, node): links a listener into the clock receiver's list (0 start, 1 stop, 2 clock lost, 3 tempo); app init registers 0x2809086d, 0x28090b09, 0x28090971, 0x28090ca1 |
| `0x2809cc8c` | midiClkSend_task | H | F8 to USB (+0x290) / DIN (+0x291) every period; skips missed ticks; os_sleepUs(due-now); sem wait when both off |
| `0x2809cd3c` | midiClkSend_init | H | state 0x28196b28: USB ch +0x254, DIN ch +0x218, task +0x204, timer +0x20c (start 120.0 BPM), flags +0x290/+0x291, sem +0x294 |
| `0x2809ce54` | midiClkSend_setTempo | H | (float bpm): 0x28111a68(timer, bpm*10): period = 600e6 / (bpm10*24) us |
| `0x2809ce84` | midiClkSend_setMode | H | (0 off, 1 DIN, 2 USB, 3 both): starts / stops the outgoing clock per port, sending FA (msg type 0x13) or FC (0x15); called with setting 76 and by snapshot reselect (0 then the mode = clock restart) |
| `0x280a7950` | ctrl_apply | H | (model, src, cc, value 0..1) walks the source's list under the DSP model lock; kind 0 parameter, 1 setting, 2 bypass: MIDI (src 18) bypassed = value < 0.5 at once; ... |
| `0x280a9110` | ctrlModel_learnFrom | H | (model, source, value): if learning takes the source (footswitch 6..17 refused when the footswitch model owns it) by mode +0x2559: 0 controller assign, 1 snapshot, 2 bypass assign; then calls the callback |
| `0x280afcd0` | editInsp_pagePrev | H | previous page (mirror of 0x280afde4); CC 81 <= 63 |
| `0x280afde4` | editInsp_pageNext | H | next parameter page of the selected block (other model of a dual block at the end; model step with +0x93 on view 0); called by CC 81 >= 64 |
| `0x280b909c` | expToe_requestToggle | H | sets perform view +0xd8 bit 0 and posts app work +0xc0 (CC 59) |
| `0x280c7604` | looper_command | H | commands: 0 stop, 1 play, 2 record, 3 overdub, 4 play once, 5/6 reverse off / on (CC 65), 7/8 half speed on / off (CC 66), 9 undo, 10 show the looper footswitch mode, 11 leave it (CC 67) |
| `0x280c7a98` | midiIO_deferredWork | H | app task: pending PC load; looper cmd; footswitch mode (0x280b78c8 + repaint); CC 81 page step; key ring: 0x2c -> 0x280b909c, others only under overlay 0 (tuner view closed first), momentary -> press/release by value, latching -> press+release |
| `0x280c7cc8` | midiIO_onProgramChange | H | PC on the base channel (omni honours 0x281b8910): setlist = pending CC 32 bank or current (0x281043c0); ignores the current setlist / preset (0x281055c4); dropped while busy (0x28093018); else stores the target and raises the worker |
| `0x280c7d98` | midiIO_globalCC | H | global CC map (cases 1..0x51): CC 1-3 pedals, 49-59 key ring, 60-67 looper / tap, 68 tuner, 69 snapshot, 71 footswitch mode, 72 preset up/down, 74 save, 75-80 parameters, 81 page step |
| `0x280c8720` | midiIn_onCC | H | CC on the receive channel (setting 9, or 16 = omni): CC 4..31, 33..48, 82..127 -> controller value or learn; others -> global CC functions, or "This MIDI CC# is reserved..." while learning |
| `0x280c87b8` | midiIn_onMessagePort1 | H | MIDI-in handler posting clock records with port 1 (DIN by the setting 13 value names, M); also CC (0x280c8720), PC, identity request |
| `0x280c89e8` | midiIn_onMessagePort0 | H | same for port 0 (USB, M) |
| `0x280c8c18` | midiIO_send | H | Send one MIDI message struct: PC (type 5) routed by setting 77 MIDI PC Send (1 DIN, 2 USB, 3 both, 0 none); every other type goes to USB out 0x281b8860 and DIN out 0x281b87cc. Called by the looper ops (CC 60-66 echo), Command Center 0x280a25c4 and others |
| `0x280c8cf0` | midiIO_init | H | creates MIDI mutex 0x281b8844, channels 0x281b87cc / 0x281b8860 (out), 0x281b8808 kind 3 with rx callbacks DIN 0x280c87b8 / USB 0x280c89e8, attaches to hub 0x28114db8() |
| `0x280cd194` | panel_flashMessage | H | (text, ms): hides titles 1/2 and icons, shows text in title 3 with icon 0x281b8a08, message ticks = ms/10 + 1 |
| `0x280db1ec` | snapshot_select | H | select / recall snapshot (model, n < 8) -> 0 or -0x2e; per position sets block bypass, parameter entries, tempo (Tempo Select = Per Snapshot) and Command Center entries; own mutex model+4 |
| `0x280dd7c8` | tapTempo_onTap | H | tap: with external MIDI clock (0x2818a32c) only sends sub 0x11 (0x281481d0); else BPM from the average of up to the last 8 intervals, clamped 40..240, written to setting 16 (Tempo Select < 2) or 15 inside the tempo bracket |
| `0x281043b4` | preset_getCurrentPair | H | copies the current {setlist, preset} (S+0x510/0x514) under dsp_model_lock |
| `0x281043c0` | preset_currentSetlist | H | Current setlist index (0x28105608) |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501 (if that post fails: 0x0701 and no load), Spillover flip, 0x28106e50, event 0x0601, or 0x0701 when the Globals write fails |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x281055c4` | preset_isCurrent | H | (s, p) == current pair, under dsp_model_lock |
| `0x2810fbf0` | midiUsb_onIpc | H | M4 channel-1 receiver: parses the M0's raw MIDI bytes, stamps time, calls the USB rx callback |
| `0x2811007c` | midiHub_inputUsb | H | (hub, msg): packs the message, walks hub+0xC (kind-2 channels) calling channel +0x1C under hub+0x24; called by the IPC channel-1 handler (task 4) |
| `0x28110104` | midiManager_rxDin | H | Copies the driver message into 0x282c4ac4 (kind 1 channel msg / 2 sysex ptr+len) and calls every registered DIN input channel's callback, only when 0x28110744 = 1 |
| `0x28110248` | midiManager_addInput | H | Links an input channel into the per-port lists mgr+4 (DIN) / +0xc (USB) / +0x14 (Variax) by its port mask (+4: bit0 DIN, bit1 USB, bit2 Variax) |
| `0x28110508` | midiManager_addOutput | H | Fills an output channel's send functions by port mask: DIN +0x14 raw 0x100068e1 / +0x20 msg 0x10006885; USB +0x18 0x2810fe85 / +0x24 0x2810fda1; Variax +0x1c 0x10009069 / +0x28 0x100090c5; copies port-enabled flags into +0x38..0x3a |
| `0x28110668` | midi_setRxEnabled | H | switches MIDI input dispatch on / off (0x28110744); session 0xFF passes 0, 0xFE 1; the updater's begin callback also passes 0 |
| `0x28110680` | midiManager_init | H | Hooks the three ports: DIN (midiDin_100069a4 rx cb 0x28110104), USB (0x2810ff38 rx cb 0x2811007c), Variax VDI (variax_100094a4 rx cb 0x28110188); port-enabled bytes mgr+0x44/0x45/0x46. Manager object 0x282c579c (getter 0x28114db8) |
| `0x28110ce0` | midiChannel_sendMsg | H | Send a message struct on all ports of a channel; reads setting 11 (MIDI Over USB) and returns early unless its record type byte is 1; the USB port also needs the value on; forced on in boot modes 1/2 |
| `0x28110eb4` | midiCh_init | H | (chan, route, handler) sets route mask, clears owner; 0x28110508 (mgr, chan) attaches it and fills the send fns |
| `0x28111040` | midiChannel_sendRaw | H | Send raw bytes (sysex) on the channel's ports |
| `0x28111190` | midiChannel_send | H | Checks the channel is registered, then 0x28110ce0 |
| `0x281111ac` | midiCh_sendCC | H | (chan, ch, cc, val) builds a CC message and sends it; 0x281111ec sends Program Change; 0x28111228 (chan, code) sends an MMC message |
| `0x28111228` | midiCh_sendMmc | H | (chan, 0..8) -> message types 8..0x10, sent on all channel ports |
| `0x28114c64` | boot_mode_get | H | word 0x282c574c: bit 0x2 -> 1, 0x4 -> 2, 0x8 -> 3, 0x10 -> 4, 0x40 -> 6, 0x8000 -> 7, else 0 (normal app) |
| `0x28180398` | g_commandCenter | H | Command Center model (getter 0x280928bc): +0 preset-event handler 0x280a257d, +4 tick listener (0x280a10e0 ext-amp pulse timers +0x20/+0x24), +0x38 MIDI out channel (DIN+USB), +0x74 u8 type\[24\], +0x8c u8 param\[24\]\[7\], +0x1f8 i32 instant wait timer\[6\] |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list (bypass-threshold), +0x14c 64 entries x 0x48, +0x134c copy buffer (8 entries), +0x254c copy count ... |
| `0x28185254` | g_editInsp | H | block inspector data, 0xac bytes (layout in screens.md) |
| `0x2818a325` | g_presetBusy | H | Busy byte (app_isBusy 0x28093018) |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x28195624` | g_midiClockRx | H | clock receiver: +0 init, +1 started, +4+8k listener list k (0 start, 1 stop, 2 lost, 3 tempo), +0x24 / +0x24c tracker for port 0 / 1, +0x4ec / +0x4f4 their mutexes, +0x700 / +0xb08 task run flags |
| `0x281b8780` | midiIO_keyRing | H | 32 x 2-byte {key code, CC value} ring filled by 0x280c7d98 (CC 49-59, and CC 71 values 4 and above as key 0x25), drained by 0x280c7a98; indices 0x281b87c0 (read), 0x281b87c1 (write) |
| `0x281b8840` | midiIO_pending | H | Pending-action block: +0 looper cmd, +0x0c bank (CC32) with +0x0d valid flag, +0x0e CC81 value, +0x0f looper pending, +0x10 CC81 pending, +0x11 PC pending, +0x12 footswitch-mode pending; preset target in 0x281b87c4 (preset) / 0x281b87c8 (setlist) |
