# MIDI in and out

How firmware 3.80.0 receives and sends MIDI: the ports, the objects that connect them, the input path and its Global
Settings, the fixed CC map, Program Change, MIDI clock out, and the calls a feature can use to send. All addresses
are in Entry 0; the main program is in SDRAM (`0x28xxxxxx`) and the kernel drivers in local SRAM (`0x1000xxxx`).
Code is Thumb, so add 1 to call. Controller assignments that MIDI CCs drive are in controllers.md; incoming MIDI
clock and the tempo are in snapshots.md.

## At a glance

Where an incoming CC or Program Change goes:

```mermaid
flowchart TD
    din["DIN in: UART 1, 31250 baud<br/>rx task 0x100067ac"] --> mgr["midiManager 0x28110104 (DIN)<br/>0x2811007c (USB)"]
    usb["USB MIDI in"] --> mgr
    mgr -->|"only while 0x28110744 = 1"| rx["midiIO rx 0x280c87b8 (DIN)<br/>0x280c89e8 (USB)"]
    rx -->|"MIDI Thru, setting 10"| out["both outputs"]
    rx -->|"clock F8 FA FB FC"| clk["clock rx 0x2809cbb4"]
    rx -->|"CC on the base channel, setting 9"| cc["CC filter 0x280c8720"]
    rx -->|"PC, setting 12"| pc["0x280c7cc8 Program Change"]
    cc -->|"CC 0-3, 32, 49-81"| g["global map 0x280c7d98"]
    cc -->|"every other CC"| ctl["ctrl_apply 0x280a7950<br/>source 18 + CC number"]
    g -->|"CC 49-59"| ring["key ring 0x281b8780"]
    g -->|"CC 69"| snap["snapshot_select 0x280db1ec"]
    g -->|"CC 75-80"| par["parameters 1-6 of the selected block"]
    ring --> work["app task worker 0x280c7a98"]
    pc --> work
    work -->|"key codes, only under the performance view"| key["key_event 0x2808bca0"]
    work -->|"pending load"| load["preset_load 0x28104484"]
```

## Key facts

### Ports and objects

- **Ports.** [verified offline] Three ports, each a bit in a port mask: 1 DIN, 2 USB, 4 Variax VDI.
  - DIN: UART 1 at 31250 baud (`0x100069d0`), receive task `0x100067ac` (priority 0x3d). Bytes are parsed by
    `0x10006f28` (below) and handed to the registered callback. A soft-thru flag (`0x10083f08`) echoes each byte.
    Send: `0x10006884` encodes and writes one message under the mutex `0x10083d00`; `0x100068e0` writes a Line 6
    SysEx (manufacturer id 00 01 0C).
  - USB: `midiUsb` (`0x2810fcf0..`), message send `0x2810fda0`, raw send `0x2810fe84`.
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
  - **Base channel** (setting 9; 16 = omni): CCs on other channels are ignored. With omni, channel 16 is ignored
    while `0x281b8910` is set (the Variax mirror).
  - **PC Receive** (setting 12: 1 DIN, 2 USB, 3 both).
  - **MIDI Over USB** (setting 11) gates USB sending (below).
  - Clock and transport (F8, FA, FB, FC) go to the clock receiver with the port (1 DIN, 0 USB).
  - CC 32 stores a pending bank for the next Program Change; a CC 69 right after a Program Change (flag
    `0x281b8851`) is stored as the snapshot for the pending load (snapshot model +0x19b2 / +0x19b3).
  - A Universal Identity Request gets a reply (below).
- **Identity reply.** [verified offline] The request must be exactly F0 7E 7F 06 01 F7 (device id 7F, six bytes)
  and arrive while MIDI input dispatch is on (no editor session). The 17-byte reply F0 7E 7F 06 02 00 01 0C 21 00 01
  00 03 50 00 20 F7 always goes out on the USB output `0x281b8860` as raw bytes (`0x28111040`, no MIDI Over USB
  check), never on DIN, whichever port the request came from.
- **MIDI input is off during an editor session.** [verified offline] `0x28110668(on)` writes `0x28110744`. The
  editor's session pseudo-command 0xFF passes 0 and 0xFE passes 1 (editor_protocol.md), so the Floor ignores all
  incoming MIDI while HX Edit holds a session. Separately, `0x28093018` returns the busy byte `0x2818a325`, and a MIDI
  preset request made while it is set stays pending until the app task can act on it
  ([preset_load_save.md](preset_load_save.md)).
- **CC filter.** [verified offline] `0x280c8720` sends CC 0-3, 32 and 49-81 to the global map `0x280c7d98`. Every
  other CC (4-31, 33-48, 82-127) goes to the controller layer as `ctrl_apply(0x28180750, 18, cc, value/127)`, or to
  learn (`0x280a9110`) when learn is armed (controllers.md). A CC assigned to a block's bypass bypasses the block
  for values 0-63 and turns it on for 64-127 [verified offline].
- **The global CC map** (`0x280c7d98`, a `tbh` switch at `0x280c7dac`, cases 1..0x51). [verified offline]
  - CC 1-3: EXP 1-3 as a class 6 pedal event (`0x2808c140`).
  - CC 49-53 and 54-58: FS1-5 and FS7-11 (key codes 0x20-0x24 and 0x26-0x2a), queued in the key ring and replayed
    by the app task **only while the performance view (overlay 0) is current**; the tuner view is closed first. A
    momentary switch gets a press for a value above 63 and a release for 63 or less; a latching switch gets a press
    and a release for any value. CC 59 (code 0x2c) toggles the EXP toe through `0x280b909c` for any value.
  - CC 60-63, 65 and 66: looper commands (`0x280c7604`; values and commands in snapshots.md); CC 64: tap tempo
    (`0x280dd7c8`); CC 67 (deferred): 64 or more shows the looper footswitch mode, below 64 leaves it.
  - CC 68 tuner on/off; CC 69 snapshot (0-7 select, 8 next, 9 previous) through `0x280db1ec`; CC 71 footswitch mode;
    CC 72 preset up/down (deferred load).
  - **CC 75-80 set parameters 1-6 of the selected block**, following the knob page, scaled to each parameter's range.
  - CC 74 (any value) saves the current preset (`0x281043b4`, `0x28104618`).
  - **CC 81** (deferred to the app task) pages the block editor: while the block inspector (layer 1, data
    `0x28185254`, byte +0) is open, 64 or more goes to the next parameter page (`0x280afde4`) and 63 or less to the
    previous one (`0x280afcd0`); past the last (first) page of a dual block it selects the other model. With the
    inspector's flags +0x93 / +0x94 set on view 0 it steps the block's model instead (`0x280925e8` +1 / -1). Nothing
    else calls these two functions.
- **Key ring and deferred work.** [verified offline] The ring `0x281b8780` holds 32 entries of {key code, value}
  (read index `0x281b87c0`, write index `0x281b87c1`). The pending block `0x281b8840` holds the looper command (+0),
  the CC 32 bank (+0x0c, valid +0x0d), the CC 81 value (+0x0e) and pending flags (+0x0f looper, +0x10 CC 81, +0x11 PC,
  +0x12 footswitch mode). The worker `0x280c7a98` runs in the app task: it loads a pending preset, runs the looper
  command, the footswitch-mode change (`0x280b78c8` and a repaint) and the CC 81 page step, then drains the ring into
  `key_event 0x2808bca0` (CC 59 excepted, above).
- **Program Change.** [verified offline] `0x280c7cc8` takes the setlist from the pending CC 32 bank or the current
  one (`0x281043c0`), checks that the preset exists (`0x281055c4`), stores the target (`0x281b87c8` setlist,
  `0x281b87c4` preset), sets `0x281b8851` and raises the worker, which calls `preset_load 0x28104484(setlist,
  preset)`. `preset_load` turns the meters off, loads, and sends the load notices. [verified on a unit] Program
  Change over USB loads presets (FINDINGS 2026-11-06: PC 21 / 22 gave 06B / 06C in setlist USER 1).

### Output

- **Sending.** [verified offline]
  - `midiIO_send 0x280c8c18(msg)`: a Program Change goes where **MIDI PC Send** (setting 77: 0 none, 1 DIN, 2 USB,
    3 both) says; every other type goes to USB `0x281b8860` and DIN `0x281b87cc`.
  - `0x28111190(chan, msg)` checks that the channel is registered and calls `0x28110ce0`, which sends on all the
    channel's ports. It reads setting 11 (MIDI Over USB) and USB sending needs it on (forced on in boot modes 1/2).
  - `0x28111040(chan, bytes, len)` sends raw bytes (SysEx).
  - `0x281111ac(chan, ch, cc, value)` sends a CC and `0x281111ec(chan, ch, program)` a Program Change;
    `0x28111228(chan, 0..8)` sends MMC as message types 8..0x10 (Stop, Play, Deferred Play, Fast Forward, Rewind,
    Record Strobe, Record Exit, Record Pause, Pause) through `0x28110ce0`.
  - The looper echoes CC 60-63 (snapshots.md); the Command Center sends on its own channel (`0x28180398` + 0x38,
    DIN and USB).
- **Duplicate PC Send** (setting 79). [verified offline] On snapshot recall an Instant Command Center entry is
  re-sent only when its bytes changed; with setting 79 on, an Instant Bank/Prog entry (type 0x13) counts as changed,
  so it is sent on every snapshot change. The Program Change sent after a preset load (with MIDI PC Send on) is
  skipped when the setlist / preset pair equals the last one sent, unless setting 79 is on
  ([preset_load_save.md](preset_load_save.md)).
- **Snapshot CC Send** (setting 135). [verified offline] When it is 1, a snapshot change sends CC 69 = the snapshot
  number on the base channel (preset_load_save.md).
- **Clock out.** [verified offline] `0x2809cd3c` sets up the sender: state `0x28196b28` (0x29c bytes) with its own
  DIN channel (+0x218, `0x28196d40`, route 1) and USB channel (+0x254, `0x28196d7c`, route 2), the task handle
  +0x204, a timer +0x20c {BPM x 10, period, due time}, the enable flags +0x290 USB and +0x291 DIN and the semaphore
  +0x294; it starts at 120.0 BPM. App init applies setting 76 Send MIDI Clock through `0x2809ce84(mode)` (0 off, 1
  DIN, 2 USB, 3 both), which sends FA on a port that turns on and FC on one that turns off. `0x2809ce54(bpm)` sets
  the period to 2.5e6 / BPM us (24 clocks per quarter note). The task `0x2809cc8c` (priority 0x42) sends F8 to each
  enabled port, moves the due time on by one period, skips ticks it missed, and sleeps until the next one is due;
  with both ports off it waits on the semaphore `0x28196dbc`.
- **Clock restart on snapshot reselect.** [verified offline] Selecting the snapshot that is already current, with
  setting 76 on, calls `0x2809ce84(0)` (FC) and then `0x2809ce84(mode)` (FA), before Snapshot Reselect is checked.
- **Clock in.** [verified offline] The receiver queues 8-byte events (tick `0x2809cbb4`, start/continue `0x2809caec`,
  stop `0x2809cb50`) into the ring `0x28196948` (mutex `0x28196940`, semaphore `0x28196938`). The clock BPM comes
  through the ring `0x28195684` in tenths of a BPM (FINDINGS 2026-11-15). Setting 13 Receive MIDI Clock; what the
  app does with the events is in snapshots.md (Tempo): while incoming clock drives the tempo, `0x2818a32c` is 1.

## Hook points

- **A new global CC**: patch an entry of the `tbh` table at `0x280c7dac`, or catch a CC in `0x280c8720` before it
  falls through to `ctrl_apply`. [verified offline]
- **Task context.** [verified offline] This code runs in the MIDI driver's task (the DIN receive task, or the USB
  driver's) with `0x281b8844` held. Stock code defers preset loads, looper-block commands, mode changes, page steps
  and key presses to the app task. A feature should do the same for UI work: queue a signal with `app_postWork
  0x28092fac(signal)` ({link, link, callback}; it wakes the app task). Snapshot select, tap tempo and `ctrl_apply`
  take their own locks and are called directly by stock code.
- **Send MIDI**: build the message struct and call `0x280c8c18`, or `0x281111ac` / `0x281111ec` on an existing
  channel, or `0x28111040(0x281b8860 or 0x281b87cc, bytes, len)` for SysEx. [verified offline]
- **Read the clock BPM**: the ring `0x28195684`.

## Open questions

- **Identity reply on a unit.** The code always answers on USB, but a 2026-11-06 automated test saw no reply over
  USB. Settle from a PC: with HX Edit closed (no editor session), send exactly F0 7E 7F 06 01 F7 over USB and
  expect the 17-byte reply on USB.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100067ac` | midiDin_rxTask | H | Reads UART bytes, echoes each byte when soft-thru flag 0x10083f08 = 1, parses with 0x10006f28 into 0x10082c68 and calls the registered rx callback (0x10082cf0 = ... |
| `0x10006884` | midiDin_sendMsg | H | Encode (0x10007094) and write one message to UART 1 under mutex 0x10083d00 |
| `0x100068e0` | midiDin_sendL6Sysex | H | Writes F0 00 01 0C + payload + F7 (Line 6 manufacturer id) to DIN |
| `0x100069d0` | midiDin_init | H | DIN MIDI on UART 1 at 31250 baud, rx task 0x100067ac (prio 0x3d), sets ready flag 0x10082cd8 |
| `0x10006f10` | midi_parserInit | H | (state, sysex buffer, size) resets the parser; called before each ring slot is filled |
| `0x10006f28` | midi_parseByte | H | (state, byte, slot) running-status MIDI parser; slot {+0 kind 3 CC/5 PC/7 SysEx, +8 channel 0-based or SysEx length, +9 data1, +0xa data2, +0x10 SysEx bytes F0..F7} ... |
| `0x10007094` | midi_encode | H | Message struct -> bytes. Types: 0 note off, 1 note on, 2 poly AT, 3 CC, 4 pitch bend (u16 at +10), 5 PC, 6 channel AT, 8..0x10 MMC (F0 7F 7F 06 01..09 F7: stop, play ... |
| `0x10009068` | variaxDrv_sendRaw | H | Encodes a message and sends it (header type 2) |
| `0x100090c4` | variaxDrv_sendSysex | H | Sends F0 00 01 0C + payload + F7 (header type 2) |
| `0x2808bca0` | ui_keyEvent | H | (code, down): press/hold/release state machine, posts class 1 |
| `0x2808c140` | pedal_postVirtual | H | clamps value to 127; posts class 6 {pedal, value/127.0} |
| `0x280925e8` | app_stepBlockModel | H | (dir) page-key chord on home: next (0x28149acc) / previous (0x2814a1a0) model for the selected block; before the first clears it (0x281392f4) |
| `0x28092fac` | app_postWork | H | Queue a signal {link,link,callback} on the app work list 0x2817f2b4 and wake sem 0x2817f2a8 unless already queued |
| `0x28093018` | app_isBusy | H | Returns byte 0x2818a325; MIDI and other async requests are dropped while it is set |
| `0x2809cbb4` | midiClk_rxTick | H | Queues an 8-byte clock event {port 0 USB/1 DIN, kind 3, -, -, u32 time} into ring 0x28196948 (mutex 0x28196940, sem 0x28196938) when 0x28195624\[0\] and \[1\] are set ... |
| `0x2809cc8c` | midiClkSend_task | H | F8 to USB (+0x290) / DIN (+0x291) every period; skips missed ticks; os_sleepUs(due-now); sem wait when both off |
| `0x2809cd3c` | midiClkSend_init | H | state 0x28196b28: USB ch +0x254, DIN ch +0x218, task +0x204, timer +0x20c (start 120.0 BPM), flags +0x290/+0x291, sem +0x294 |
| `0x2809ce54` | midiClkSend_setTempo | H | (float bpm): 0x28111a68(timer, bpm*10): period = 600e6 / (bpm10*24) us |
| `0x2809ce84` | midiClkSend_setMode | H | (0 off, 1 DIN, 2 USB, 3 both): starts / stops the outgoing clock per port, sending FA (msg type 0x13) or FC (0x15); called with setting 76 and by snapshot reselect (0 ... |
| `0x280a7950` | ctrl_apply | H | kind 2 (non-MIDI): threshold crossing per mode (0 toggle, 1 off-at-once / on-after-delay, 2 on-after-delay / off-at-once) with queue +0xac; MIDI kind 2 sets enabled = ... |
| `0x280a9110` | ctrl_learnFire | H | (model, src, cc#) when learn armed (+0x2558) assigns the armed target to the moved controller by kind (+0x2559), then calls callback +0x2550(+0x2554); src 11/17 refused |
| `0x280afcd0` | editInsp_pagePrev | H | previous page (mirror of 0x280afde4); CC 81 <= 63 |
| `0x280afde4` | editInsp_pageNext | H | next parameter page of the selected block (other model of a dual block at the end; model step with +0x93 on view 0); called by CC 81 >= 64 |
| `0x280b909c` | expToe_requestToggle | H | sets perform view +0xd8 bit 0 and posts app work +0xc0 (CC 59) |
| `0x280c7604` | looper_command | H | commands: 0 stop, 1 play, 2 record, 3 overdub, 4 play once, 5/6 +0x62 = 0/1 (CC 65), 7/8 +0x61 = 1/0 (CC 66), 9 undo, 10 show the looper footswitch mode, 11 leave it (CC ... |
| `0x280c7a98` | midiIO_deferredWork | H | app task: pending PC load; looper cmd; footswitch mode (0x280b78c8 + repaint); CC 81 page step; key ring: 0x2c -> 0x280b909c, others only under overlay 0 (tuner view ... |
| `0x280c7cc8` | midiIO_onProgramChange | H | PC on base channel (omni honours 0x281b8910): setlist = pending CC32 bank or current (0x281043c0), checks the preset exists (0x281055c4), stores target and raises the ... |
| `0x280c7d98` | midiIO_globalCC_cc74 | H | case 0x4a (CC 74, any value): saves the live preset to the current slot from the MIDI receive context, without the snapshot capture |
| `0x280c8720` | midiIO_onCC | H | CC filter on msg{+8 ch,+9 cc,+10 val}: CC 4..31, 33..48 and >81 go to the controller/learn layer 0x280a7950(appData, source 0x12 = MIDI CC, cc, val/127) (or 0x280a9110 ... |
| `0x280c87b8` | midiIO_rxDin | H | identity request F0 7E 7F 06 01 F7 (length 6) -> 17-byte reply on USB out 0x281b8860; drops FE; omni ignores ch 16 while 0x281b8910 |
| `0x280c89e8` | midiIO_rxUsb | H | USB input callback, the same body as 0x280c87b8 except PC accepted when setting 12 is 2 or 3 and clock events use port 0 |
| `0x280c8c18` | midiIO_send | H | Send one MIDI message struct: PC (type 5) routed by setting 77 MIDI PC Send (1 DIN, 2 USB, 3 both, 0 none); every other type goes to USB out 0x281b8860 and DIN out ... |
| `0x280c8cf0` | midiIO_init | H | Called from app_init2 0x280933bc: creates mutex 0x281b8844, the deferred-work signal 0x281b8854 {0,0,0x280c7a99}, MIDI clock rx/tx init ... |
| `0x280db1ec` | snapshot_select | H | select/recall snapshot (model, n<8) -> 0 or -0x2e; reselect toggles back if setting 103; invalid target gets a copy of current without core calls; else per position ... |
| `0x280dd7c8` | tapTempo_onTap | H | tap: interval from micros, >1714286 us restarts; average of up to the last 8; BPM=60e6/avg clamped 40..240; setting 16 (Tempo Select<2) or 15 (Global) via 0x28150914(src ... |
| `0x281043b4` | preset_getCurrentPair | H | copies the current {setlist, preset} (S+0x510/0x514) under dsp_model_lock |
| `0x281043c0` | preset_currentSetlist | H | Current setlist index (0x28105608) |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501, Spillover flips the live DSP, profiler, 0x28106e50, event 0x0601 or 0x0701 (0x0701 only when the Globals write of 0x1c/0x1d ... |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x281055c4` | preset_isCurrent | H | (s, p) == current pair, under dsp_model_lock |
| `0x2811007c` | midiManager_rxUsb | H | Same for USB into 0x282c4adc, also gated by 0x282c4ad8 (USB MIDI rx on) |
| `0x28110104` | midiManager_rxDin | H | Copies the driver message into 0x282c4ac4 (kind 1 channel msg / 2 sysex ptr+len) and calls every registered DIN input channel's callback, only when 0x28110744 = 1 |
| `0x28110248` | midiManager_addInput | H | Links an input channel into the per-port lists mgr+4 (DIN) / +0xc (USB) / +0x14 (Variax) by its port mask (+4: bit0 DIN, bit1 USB, bit2 Variax) |
| `0x28110508` | midiManager_addOutput | H | Fills an output channel's send functions by port mask: DIN +0x14 raw 0x100068e1 / +0x20 msg 0x10006885; USB +0x18 0x2810fe85 / +0x24 0x2810fda1; Variax +0x1c 0x10009069 ... |
| `0x28110668` | midi_setRxEnabled | H | Writes 0x28110744 (MIDI input dispatch on/off). The editor's exclusive session pseudo-command 0xFF passes 0 and 0xFE passes 1, so MIDI input is ignored while a session ... |
| `0x28110680` | midiManager_init | H | Hooks the three ports: DIN (midiDin_100069a4 rx cb 0x28110104), USB (0x2810ff38 rx cb 0x2811007c), Variax VDI (variax_100094a4 rx cb 0x28110188); port-enabled bytes ... |
| `0x28110ce0` | midiChannel_sendMsg | H | Send a message struct on all ports of a channel; reads setting 11 (MIDI Over USB) and returns early unless its record type byte is 1; the USB port also needs the value ... |
| `0x28110eb4` | midiCh_init | H | (chan, route, handler) sets route mask, clears owner; 0x28110508 (mgr, chan) attaches it and fills the send fns |
| `0x28111040` | midiChannel_sendRaw | H | Send raw bytes (sysex) on the channel's ports |
| `0x28111190` | midiChannel_send | H | Checks the channel is registered, then 0x28110ce0 |
| `0x281111ac` | midiCh_sendCC | H | (chan, ch, cc, val) builds type-3 message and sends; 0x281111ec (chan, ch, prog) sends Program Change; 0x28111228 (chan, code) MMC (switch not read: M) |
| `0x28111228` | midiCh_sendMmc | H | (chan, 0..8) -> message types 8..0x10, sent on all channel ports |
| `0x28180398` | g_commandCenter | H | Command Center model (getter 0x280928bc): +0 preset-event handler 0x280a257d, +4 tick listener (0x280a10e0 ext-amp pulse timers +0x20/+0x24), +0x38 MIDI out channel ... |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list ... |
| `0x28185254` | g_editInsp | H | block inspector data 0xac B (layout in findings.txt part 3) |
| `0x2818a325` | g_presetBusy | H | Busy byte (app_isBusy 0x28093018) |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo (set by the clock start / tempo listeners, cleared by stop and clock event kind 1); read by mode_flag_get 0x2809305c, editor ... |
| `0x281b8780` | midiIO_keyRing | H | 32 x 2-byte {key code, CC value} ring filled by 0x280c7d98 (CCs 49-59, 71) and drained by 0x280c7a98; indices 0x281b87c0 (read), 0x281b87c1 (write) |
| `0x281b8840` | midiIO_pending | H | Pending-action block: +0 looper cmd, +0x0c bank (CC32) with +0x0d valid flag, +0x0e CC81 value, +0x0f looper pending, +0x10 CC81 pending, +0x11 PC pending, +0x12 ... |
