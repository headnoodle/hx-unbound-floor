# Address index: Footswitches, controllers, MIDI, snapshots, tuner and meters

Every **high-confidence** address found for this part of firmware 3.80.0 (the subsystem notes explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100011ec` | __aeabi_dadd | H | GCC ieee754-df add/sub entry (0x100011e8 is the drsub stub); range 0x100011e8..0x10001bba is libgcc soft-double |
| `0x10001464` | __aeabi_ui2d | H | unsigned int -> double (ieee754-df signature: exponent 0x432) |
| `0x10001484` | __aeabi_i2d | H | int -> double |
| `0x100014a8` | __aeabi_f2d | H | float -> double |
| `0x10001558` | __aeabi_dmul | H | (see the note) |
| `0x100017ac` | __aeabi_ddiv | H | double divide; special cases in 0x1000191a |
| `0x1000198c` | __cmpdf2 | H | double compare core; 0x10001a08/0x10001a18 are the cdrcmple/cdcmple flag wrappers, 0x10001a3c..0x10001a78 the dcmp* boolean wrappers |
| `0x10001a8c` | __aeabi_d2iz | H | double -> int, truncating |
| `0x10001adc` | __aeabi_d2uiz | H | double -> unsigned int, truncating |
| `0x10001b1c` | __aeabi_d2f | H | double -> float with rounding |
| `0x10001dd0` | vsnprintf_tiny | H | (buf, size, fmt, va_list): small printf core; conversions c d f p s u x X; hex digit tables 0x100023d0/0x100023e4 |
| `0x10002370` | snprintf_tiny | H | varargs wrapper around 0x10001dd0 (veneer 0x28156898 from the app) |
| `0x100024d8` | nvic_enable | H | (irq, on): sets the ISER / ICER bit; the only NVIC access found in the M4 code (no priority write found: all IRQs and SysTick at 0) |
| `0x10003cf8` | gpio_setDir | H | (port 0-7, pin 0-31, out): sets or clears the pin in the port DIR register (table 0x1000c060) |
| `0x10003d28` | gpio_write | H | (port, pin, level): writes 1<<pin to the port SET or CLR register (tables 0x1000c0a0 / 0x1000c040) |
| `0x10003d58` | gpio_read | H | (port, pin) -> pin level from the port PIN register (table 0x1000c080) |
| `0x100062c4` | adc_read | H | (adc 0/1, ch, u32*) reads ADCn data register (0x400e3010/0x400e4010 + 4*ch), result bits 15:6 when DONE |
| `0x100065f4` | pot_readRaw | H | (0) -> ADC0 channel 7 (volume pot) 0..1023 |
| `0x10006644` | pedal_readRaw | H | (pedal 0..2) -> 10-bit ADC0 value via 0x100062c4; channels from bytes 0x1000c2dc = 2,5,3 |
| `0x100067ac` | midiDin_rxTask | H | task 22: reads UART1 bytes, echoes each one when the soft-thru flag 0x10083f08 is 1, parses them with 0x10006f28 into 0x10082c68 and calls the registered receive callback (0x10082cf0, the MIDI manager's 0x28110104) |
| `0x10006884` | midiDin_sendMsg | H | Encode (0x10007094) and write one message to UART 1 under mutex 0x10083d00 |
| `0x100068e0` | midiDin_sendL6Sysex | H | Writes F0 00 01 0C + payload + F7 (Line 6 manufacturer id) to DIN |
| `0x100069d0` | midiDin_init | H | DIN MIDI on UART 1 at 31250 baud, rx task 0x100067ac (prio 0x3d), sets ready flag 0x10082cd8 |
| `0x10006ac0` | l6LinkBC_watchdog | H | every 100 ms: gap since last link byte (u64 0x10084340) > 650 ms while flag 0x10084348 = 0 -> flag 1, cb(0); gap <= 650 ms while flag 1 -> flag 0, cb(1); cb at 0x10083f0c |
| `0x10006b44` | l6LinkBC_rxTask | H | UART 3 bytes -> MIDI byte parser 0x10006f28 -> ring 0x285a3410 (4 x 0x50 B), signals semaphore 0x10084320 |
| `0x10006c04` | l6LinkBC_read | H | (msg, buf, size) next message from the ring; SysEx payload copied to buf |
| `0x10006ca4` | l6LinkBC_init | H | opens UART 3 at 230400 baud (config double 0x410c2000 at literal 0x10006d74; same layout as MIDI DIN's 31250.0), rx buffer 0x285a3550 0x200 B, starts rx and watchdog tasks |
| `0x10006f10` | midi_parserInit | H | (state, sysex buffer, size) resets the parser; called before each ring slot is filled |
| `0x10006f28` | midi_parseByte | H | (state, byte, slot) running-status MIDI parser; slot {+0 kind 3 CC/5 PC/7 SysEx, +8 channel 0-based or SysEx length, +9 data1, +0xa data2, +0x10 SysEx bytes F0..F7}; returns 1 when complete |
| `0x10007094` | midi_encode | H | Message struct -> bytes. Types: 0 note off, 1 note on, 2 poly AT, 3 CC, 4 pitch bend (u16 at +10), 5 PC, 6 channel AT, 8..0x10 MMC (F0 7F 7F 06 01..09 F7: stop, play, deferred play, FF, rewind, punch in, punch out, rec pause, pause), 0x11..0x17 = F8, F9, FA ... |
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
| `0x10007d98` | l6Link_isDt | H | product byte (+0x11) == 0x15 |
| `0x10007da8` | l6LinkDt_buildRecord | H | DT record: role 02 09 (0..15), Channel 00 05, Topology 76 02 (0..3), Power Amp 76 00, Tube Config 76 01, Reverb 77 40 (bool), Rev Mix 77 05 (float 0..1), 12AX7 Boost 76 03, Feedbk Cap 76 05, B+ 76 04; ... |
| `0x10008304` | pcab_sendRole | H | role 0..3 -> two role bytes from tables 0x1000c3cc / 0x1000c3d0 (112) and 0x1000c3d4 / 0x1000c3d8 (212) |
| `0x100086f8` | l6Link_isPowercab | H | product byte == 0x23 |
| `0x10008708` | l6Link_powercabSubtype | H | 0 not Powercab, else +0x12 subtype (1 or 2) |
| `0x10008c38` | l6LinkT18_sendParam | H | (class, idx, value, dev) 16 B F0 00 01 0C 18 sub 73 addr class idx v (4+7+7+7+7 bits) F7 |
| `0x10008cf0` | l6LinkT18_sendObj | H | (see the note) |
| `0x10008e04` | l6LinkT18_sendRole | H | role byte b sent as b / b<<8 / b<<16 through 0x10008c38 class 00 idx 00 |
| `0x10008e34` | l6LinkT18_onReport | H | +0 handler: class 00 idx 01 value -> record +0x60 (subtype 1 or 4) else +0x34; returns no object (app does nothing) |
| `0x10008e98` | l6Link_isType18 | H | product byte == 0x18 (unidentified product) |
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
| `0x2807c860` | ctrlAssign_buildMain | H | knob 1 "Parameter", knob 2 "Controller" (source/19), knob 3 "CC#" (MIDI CC) or "Type" Latching/Momentary (footswitch) |
| `0x2807ccc4` | ctrlAssign_buildMinMax | H | knobs 4/5 "Min Value" / "Max Value" (hidden for None, Snapshots); knob 6 learn icon 0x135 / 0x138 |
| `0x2807e770` | ctrlAssignInsp_turnSnapshotControl | H | (view, dir): dir < 0 sets the entry flag 1 (Off), dir > 0 clears it (On); marks the preset edited, notifies 0x280a8c10 |
| `0x2807edb4` | tunerInsp_loadSetting | H | (view, item 0..11): reads settings 85..93, 100, 101, 133 into view +0x40+4*item, resetting out-of-range values to defaults |
| `0x2807f058` | tunerInsp_pushItem | H | (view, item): pushes one tuner setting to HelixCore (Output, Reference, Offsets, string offsets, Input) |
| `0x2807f104` | tunerView_onTick | H | class-3 tick listener of the tuner overlay: every 5th tick reads 0x2813b048, note < 15 -> 0x80, sets redraw bit and posts app work |
| `0x2807fec4` | factory_sqTest | H | boot mode 1 program (FS1 held at power-on), file sq.c; runs instead of the app |
| `0x28080614` | factory_bonTest | H | boot mode 2 program (FS7 without FS8 at power-on), labelled BON; runs instead of the app |
| `0x28082540` | g_l6Link | H | device records 4 x 0x18 at +0x18: +0 SysEx handler, +4 channel-message handler, +8 app record, +0xc unit version (identity reply, big-endian u32), +0x10 address = chain position 1..4, +0x11 product, +0x12 subtype, +0x14 present; +0x78 count |
| `0x28082604` | g_l6LinkRxMsg | H | current rx message header (+0 kind, +8 channel); SysEx payload at 0x280825c4 (64 B) |
| `0x28082684` | g_digitalAudioIo | H | driver state: +0 rate code, +1 output mode 2/3, +4 stream port, +0x1e4 port ptr, +0x3f8 L6 Link override, +0x3f9 open |
| `0x28082b0c` | globalEQ_labels | H | 13 x 27 B labels for 0xbe..0xca (Low Freq .. Apply EQ) |
| `0x280835c4` | globalEq_pageTable | H | u16\[18\] setting ids for 3 pages x 6 knobs: 0xbe..0xca then 0x17e |
| `0x280836cc` | l6app_roleTable | H | u8\[4\]\[4\] role per unit by the number of units of a family: {3}, {1,2}, {1,3,2}, {1,1,2,2} |
| `0x280836dc` | g_l6app | H | appL6Link object 0x1630 B: DT records 4x0x1bc at +0, product-0x18 records 4x0x88 at +0x6f0, Powercab records 4x0x348 at +0x910 |
| `0x280857e8` | fwUpdate_chunkBuf | H | cmd 7 / cmd 13 receive buffer, room for 0x1000 words (next referenced datum 0x28089818); only 0x281136d0 uses it; senders keep a chunk at or below the select reply's maxChunkSize |
| `0x2808a2cc` | uiDisplay_toggleStripBlank | H | (strip) 0x40 set -> drop 0xbe, else set 0x40; dirty, no signal |
| `0x2808a320` | uiDisplay_setStripClearOnly | H | (strip) flags := 0x40 (clear, all field bits dropped), dirty, signal |
| `0x2808a3bc` | uiDisplay_setStripInvert | H | (strip, on) flag 0x100 (on) / 0x200 (off), dirty |
| `0x2808a490` | uiDisplay_setStripTitleFont | H | (strip, font) +7, no flag/dirty |
| `0x2808a4c0` | uiDisplay_setStripTitlePos | H | (strip, x, y) record +4/+5, no flag/dirty |
| `0x2808a4f4` | uiDisplay_setStripTitleAlign | H | (strip, align) +6, no flag/dirty |
| `0x2808a608` | uiDisplay_setStripLineFont | H | (strip, line, font) +0x20 + 0x10*line, no flag/dirty |
| `0x2808a640` | uiDisplay_setStripLinePos | H | (strip, line, x, y) +0x1d/+0x1e + 0x10*line, no flag/dirty |
| `0x2808a67c` | uiDisplay_setStripLineAlign | H | (strip, line, align) +0x1f + 0x10*line, no flag/dirty |
| `0x2808a6b4` | uiDisplay_setStripIcon | H | (strip, slot, set, index) +0x41/+0x42 + 6*slot, flag 0x10 (slot 0) / 0x20 (slot 1), dirty, signal |
| `0x2808a72c` | uiDisplay_setIconNoWake | H | same as 0x2808a6b4 without waking the task |
| `0x2808a798` | uiDisplay_setStripIconPos | H | (strip, slot, x, y) +0x3d/+0x3e + 6*slot, no flag/dirty |
| `0x2808a7dc` | uiDisplay_setStripIconAlign | H | (strip, slot, align) +0x3f + 6*slot |
| `0x2808a818` | uiDisplay_setStripIconMode | H | (strip, slot, draw mode) +0x40 + 6*slot |
| `0x2808bdb0` | pedal_isConnected | H | (pedal) -> cal +0x12 |
| `0x2808c140` | ui_postPedalFromMidi | H | (pedal, value 0..127): class-6 event {6, pedal, value/127.0} via ui_event_post; tail-called by the MIDI CC map at 0x280c8262 |
| `0x2808c280` | pedal_setPolarity | H | (pedal, inv) writes cal +0x11; called by setting_set/limits for settings 0x44..0x46 (EXP 1-3 polarity) |
| `0x2808ef90` | msgpack_unpack_execute | H | msgpack-c unpacker state machine: switch on the type byte (0xc0 nil, 0xc2/0xc3 bool, 0xc4-0xd3 sized, 0xd9-0xdf str/array/map, fixmap/fixarray/fixstr below) |
| `0x2809086c` | app_onClockStart | H | clock list 0 listener: MIDI Start / Continue (FA / FB) on a port allowed by Receive MIDI Clock (mirror 0x28188e98: 1 port 1, 2 port 0, 3 both): 0x2818a32c = 1, posts 0x411b on change |
| `0x28090970` | app_onClockLost | H | clock list 2 listener: clock lost (no F8 for 0.5..1 s while running): same body as 0x28090b08 |
| `0x28090b08` | app_onClockStop | H | clock list 1 listener: Stop (FC): 0x2818a32c = 0, posts 0x411b on change, sends the stored preset or global tempo again |
| `0x28090ca0` | app_onClockTempo | H | list 3 listener: BPM float from F8 timing, clamped to 20..max; sets 0x2818a32c if clear; sends tempo bracketed by 0x28148154 |
| `0x280928ac` | ctrl_getModel | H | Returns 0x28180750 (controllers model) |
| `0x28092cfc` | app_requestClosePopup | H | sets nav bit 0x20 and wakes the app task: closes the tempo popup when layer 10 (node 0x2818f6a4) is current and restores the previous layer |
| `0x28092fac` | app_postWork | H | Queue a signal {link,link,callback} on the app work list 0x2817f2b4 and wake sem 0x2817f2a8 unless already queued |
| `0x28093018` | app_isBusy | H | returns byte 0x2818a325; a MIDI Program Change and the CCs that hand work to the app task are dropped on arrival while it is set |
| `0x28096080` | l6_settingLabels | H | Long labels for setting IDs 0xfa..0x17d, 27 B each (Powercab Remote .. DT Select) |
| `0x2809cbb4` | midiClk_postTick | H | (port, timestamp us): ring record kind 3; called for F8 |
| `0x2809cd3c` | midiClkSend_init | H | state 0x28196b28: USB ch +0x254, DIN ch +0x218, task +0x204, timer +0x20c (start 120.0 BPM), flags +0x290/+0x291, sem +0x294 |
| `0x2809ce54` | midiClkSend_setTempo | H | (float bpm): 0x28111a68(timer, bpm*10): period = 600e6 / (bpm10*24) us |
| `0x2809ce84` | midiClkSend_setMode | H | (0 off, 1 DIN, 2 USB, 3 both): starts / stops the outgoing clock per port, sending FA (msg type 0x13) or FC (0x15); called with setting 76 and by snapshot reselect (0 then the mode = clock restart) |
| `0x2809d09c` | variax_sendR | H | (sub, value) Line 6 SysEx F0 00 01 0C <family> <model> 52 sub value F7 to guitar and USB, only if model==5 and version >= "0180" |
| `0x2809d140` | variax_applyGuitarControl | H | CC 7 / CC 79 -> Volume/Tone Knob settings (Global or Per Preset, respecting Lock Control); PC n<60 -> Model = n+1 |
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
| `0x2809e11c` | variax_modelNameText | H | Value text for 0x22/0x2d: copies the guitar's model name 0x28196e98 |
| `0x2809e180` | variax_appInit | H | Sets up input channel 0x28196dd4 (USB+Variax rx), outputs 0x28196e0c (Variax) and 0x28196e48 (USB), sends start-up queries if a guitar is up |
| `0x2809ed38` | bypassAssign_onKey | H | knob 6 arms controller learn for bypass (0x280a80cc) and the footswitch pending assign (0x280be60c) together; again cancels both |
| `0x2809ffa0` | ccInsp_paintValue | H | Command Center value text; kind 30 = value x 50 + " ms"; MMC names order Stop, Play, Forward, Rewind, Pause, Record, Punch In, Punch Out |
| `0x280a02f4` | ccInsp_buildCommand | H | knob 1 "Command", further knobs = command fields from the CC model; 6 per page (instant slots) or 5 (footswitch slots, knob 6 custom-label icon 0x146/0x147); "Initial Val" / "Toggle Val" |
| `0x280a114c` | cc_sendCC | H | (cc, slot) sends Control Change: channel = param1-1 or base channel (setting 9), CC# param2, value param3, via 0x28111190(cc+0x38, msg) |
| `0x280a12d0` | cc_sendBankProg | H | (cc, slot) sends CC0 (param2-1), CC32 (param3-1) and Program Change (param4-1), each only if nonzero |
| `0x280a15f8` | cc_init | H | Registers tick listener, creates MIDI out channel (route 3) and attaches it to the MIDI manager, starts cc_waitTask |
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
| `0x280a83dc` | ctrl_assignSetting | H | (model, src, cc#, target, settingId u16) assign/replace a global-setting entry (kind 1); src 0 = unassign |
| `0x280a8730` | ctrl_assignBypass | H | (model, src, cc#, block, threshold %, u16) assign a block-bypass entry (kind 2); src 0 = remove; seeds state from current pedal position |
| `0x280a89ec` | ctrl_copyBlock | H | Copies all entries that target a block into the buffer model+0x134c (count +0x254c); 0x280a91d4 pastes them onto another block (M) |
| `0x280a8d68` | ctrl_assignParam | H | (model, src, cc#, block, sel, param, flag u8, half) assign/replace a block-parameter entry (kind 0); min/max seeded from the param limits (0x2814a834); errors with "Too many controller assignments!"; notifies editor + snapshots |
| `0x280a9110` | ctrlModel_learnFrom | H | (model, source, value): if learning takes the source (footswitch 6..17 refused when the footswitch model owns it) by mode +0x2559: 0 controller assign, 1 snapshot, 2 bypass assign; then calls the callback |
| `0x280a91d4` | ctrl_pasteBlock | H | pastes the copy buffer onto a block: kind 2 via 0x280a8730, kind 0 via 0x280a8d68 + min/max copy, kind 1 skipped |
| `0x280a9f78` | ctrl_init | H | boot init from app init: handler 0x280a9aa9, mutex, empty lists, every entry freed, learn state cleared |
| `0x280aa838` | ctrl_loadPreset | H | EXP 1-3 entries with position setting 2 flagged (+0x255A..C), then current pedal re-applied via ctrl_apply |
| `0x280aaff0` | ctrl_sourceNames | H | Controller source ids: 0 None, 1-3 EXP Pedal 1-3, 4 Variax Vol, 5 Variax Tone, 6-17 Footswitch 1-12, 18 MIDI CC, 19 Snapshots (u32 string ptrs) |
| `0x280b1c00` | favorites_insertRaw | H | on-unit / 0x77 save: writes record +0 = 0, name +1 (17 bytes), block record +0x2c (0x122 bytes), index into +0x2d..+0x30 |
| `0x280b20f0` | favorites_count | H | count at model+0xa800 (max 128) |
| `0x280b20fc` | favorites_getName | H | copies entry name (+1) |
| `0x280b224c` | favorites_restoreAssigns | H | reapplies the favorite's footswitch, colour and controller assignments to a position |
| `0x280b234c` | favorites_entry | H | model + idx*0x150 |
| `0x280b2648` | favorites_matchBlock | H | compares a block's 0x122-B record with each favorite: model +0x32, values +0x3e, dual +0x31 -> second model +0x36, second values +0xc7; floats within 1e-6 |
| `0x280b2a38` | favorites_indexOfPosition | H | returns the favorite index linked to a block position, optionally re-matching via 0x280b2648 |
| `0x280b2aa4` | favorites_matchAll | H | runs the match for positions 0..31 |
| `0x280b2dd8` | favorites_get | H | opens the favourites store if needed, returns its buffer (0x28198530 + offset); records 0x150 bytes, count at +0xa800 |
| `0x280b2e34` | favorites_save | H | writes the whole 0xa808 B model to the store |
| `0x280b3050` | fsTable_setType | H | (table, fs, type): type 2 becomes 5 / 6 / 0xd (arg param1-2) when Command Center slot fs+6 is 14 HX Preset with param 1 = 0 / 1 / other; keeps flag 0x28185320 = some switch holds type 0xc (no refusal) |
| `0x280b317c` | fsTable_setSnapshotArg | H | (table, fs, n): writes arg +5+2*fs only when the type is 0xe; else returns -0x1e |
| `0x280b3970` | fsPerf_paintPresetLayout | H | all preset rings colour 0x280b927c (0x000300ff), selected preset ring lit and strip inverted, others ring off (code 1) and strip normal; ring order table 0x280b9250 = 7,8,9,10,1,2,3,4 |
| `0x280b3e58` | fsPerf_paintTapStrip | H | FS12 strip: line 0 shows the BPM while +0x65 counts or setting 126 = 1, else the default text; "External"-style text when the tempo mode flag is set |
| `0x280b3f48` | fsPerf_setupModeAndTap | H | FS6 = type 9 (mode) and FS12 = type 1 (tap/tuner) on every repaint; paints the FS6 strip per mode (icons set 2 index 0xb / 10) |
| `0x280b4078` | expToe_getState | H | Returns byte +0x41 of perform view 0x281854a0 = EXP toe state (1 EXP 1, 2 EXP 2, 0 external EXP 2 present); +0x42 previous |
| `0x280b41cc` | fsPerf_paintStompSwitch | H | title centred (0x40,0x10, align 4), font 3 on / 4 off; ring lit with node RGB or custom colour when on; when off ring off (setting 25 = 0) or lit dim (1); selected switch gets icon set 2 index 5; looper blocks blink (mode 6, word 0x14d) in looper states 3 / 6 |
| `0x280b4e44` | expToe_setState | H | (view, 0/1/2, 3 refresh): +0x41 (+0x42 last nonzero), EXP strip labels, 0x410a on change, 0x280dc07c when nonzero |
| `0x280b509c` | fsPerf_paintSwitchIfStomp | H | (view, fs): if the switch is type 2, paints it with 0x280b41cc (0 when empty, 1 per visible node of types 1..4) |
| `0x280b510c` | fsPerf_paintStompLayout | H | paints +0xb0 stomp switches from FS1 (FS7 for layouts 1/5); block nodes via 0x280b509c (overlay shown only), types 2..4 via 0x280b41cc(.., 1), empty via (.., 0); converts types 3..8 back to 2 when the slot has no Command Center type; then fs 12. ... |
| `0x280b544c` | fsPerf_paintSnapshotLayout | H | snapshot footswitch mode: per snapshot ring = selected: lit in its colour (default colour when 0), unselected: dim colour if colour != 0 and view +0xb7, else off; strip title = snapshot name, camera icon 2n / 2n+1 |
| `0x280b5858` | fsPerf_setupUpDown | H | FS1/FS7 per setting 20 Up/Down Switches (+0xbb): 0 types 3/4, 1 types 5/6, 2 types 7/8; setting 117 Swap Up/Down (+0xb4) swaps them; skipped in 10-switch stomp mode; paints their strips and arrow icons |
| `0x280b5b38` | fsPerf_applyFootswitchMode | H | (view, mode 0..3 = setting 21): writes the function table for the mode: stomp FS2-5/FS8-11 = 2 (+FS1/FS7 with 10 switches), +0xb0 = 8/10; preset mode per layout +0xba (setting 18, 0..7) presets 0xd / snapshots 0xe (args 0..7) / stomps, +0xac / +0xb0; ... |
| `0x280b6238` | fsPerf_refreshAll | H | per mode / layout painters, then 0x280b4e44, 0x280b3f48, 0x280b5858, TAP ring (off when setting 26 = 0, else 0x280dd6a8 + 0x280dd6dc with 60000/BPM) |
| `0x280b6320` | fsPerf_stompToggle | H | (view, fs): walks the switch's nodes; type 1 flips node +0x20, refreshes the colour and calls 0x281483d0(preset, blockPos, bypassed = !on, 1); looper blocks go to the looper code; types 2/4 ctrl_apply source fs+6; type 3 Command Center |
| `0x280b6a3c` | fsPerf_loadSettings | H | reads settings into the perform view: 18 -> +0xba, 21 -> +0x40 (then 0x280b5b38), 25 -> +0xb7, 20 -> +0xbb, 117 -> +0xb4, 19 -> +0xb6, 17 -> +0xb5, 27 -> +0xb8, 14 -> +0xbc, 26 -> +0xbd, 102 -> +0xb9, 126 -> +0xbe; called on overlay show |
| `0x280b7a04` | fsPerf_doSwitch | H | (view, fs): commits a pending assignment if armed, then dispatches on the switch function type (table 0x28185324): type-1 index jump at 0x280b7a70 'subs r3,#1; cmp #0x13; bhi return; ldr pc,\[table 0x280b7a7c + 4*(type-1)\]'; type 2 (stomp) -> 0x280b6320 |
| `0x280b7a7c` | fsPerf_typeJumpTable | H | 20 Thumb targets for types 1..0x14: 1 tap/tuner, 2 stomp 0x280b7c5b, 3/4 bank up/down, 5/6 preset +/-, 7/8 snapshot +/-, 9/10 mode change, 0xb/0xc no-op (0x280b7a61), 0xd preset direct, 0xe snapshot direct, 0xf..0x14 looper actions |
| `0x280b7fd8` | fsPerf_onKey | H | footswitch view keys: 0x20+k contact, 0x14+k touch of FS k+1 (press flag +0x77+k), hold 0x14..0x18 / 0x1a..0x1e touch-select, 0x19/0x1f excluded |
| `0x280b909c` | expToe_requestToggle | H | sets perform view +0xd8 bit 0 and posts app work +0xc0 (CC 59) |
| `0x280b90d0` | perfView_overlayHandler | H | overlay 0 (data 0x281854a0, 0x118 B): footswitch performance view; key listener "perfV-sw" |
| `0x280b927c` | fsPerf_presetRingColour | H | u32 0x000300ff: the preset-mode ring colour (R ff, G 00, B 03) |
| `0x280bc9dc` | fsStomp_unassignNode | H | (model, fs, j): unlinks node j; if the switch list becomes empty, clears all 8 nodes and the momentary/label/colour flags; posts 0xc10d and core notice (twin 0x280bc85c identical; thunk 0x280bd48c) |
| `0x280bcb90` | fsStomp_swapSwitches | H | (fsModel, a, b): swaps two switches' slots and node arrays, re-links their controller entries, swaps their snapshot CC entries, posts 0xc10c; confirm panel kind 2 |
| `0x280bd74c` | fsStomp_listHead | H | (model, fs) -> &slot list sentinel (model + 0x20*(fs+1)) |
| `0x280bd76c` | fsStomp_firstNode | H | (model, fs<13) -> first assignment node or 0 when empty |
| `0x280bdd20` | fsStomp_autoLabel | H | (model, fs, out): auto label when no custom label: "MULTIPLE (n)" for n>=2 visible nodes, favourite name or node name for one node |
| `0x280bde54` | fsStomp_setLabel | H | (model, fs, str): copies up to 0x11 bytes (16 chars + NUL) into slot +0xa under the model mutex; editor cmd handler 0x280f2f48 calls it then setLabelFlag(1) |
| `0x280bdea0` | fsStomp_setLabelFlag | H | (model, fs, on): writes slot +9, posts editor notice 0xc10e {3, fs} and marks preset changed (0x281049f0); getter 0x280bde80, label pointer getter 0x280bde34 |
| `0x280bdef0` | fsStompModel_ledColour | H | (model, colour index, on) -> colour as 0x00BBGGRR (the form 0x2808a17c takes): bright or dim variant |
| `0x280be100` | fsStomp_setColourIndex | H | (model, fs, idx 0..11 = Auto, White, Red, Dark Orange, Light Orange, Yellow, Green, Turquoise, Blue, Violet, Pink, Off; names at 0x280c1da0 stride 0x10): writes slot +0x1c; getter 0x280be0e0 |
| `0x280be144` | fsStomp_setColourFlag | H | (model, fs, on): writes slot +0x1b (use the custom colour), posts 0xc10e, marks preset changed; getter 0x280be124 |
| `0x280be1a8` | fsStomp_getMomentary | H | (model, fs) -> slot +8; when set, 0x280b7a04 acts on release too (momentary); setter 0x280be1c8 (editor cmd 0x3a) also notifies Command Center switch fs+6, posts 0xc10e |
| `0x280be2b0` | fsStomp_fillBlockNode | H | (model, fs, j, blockPos): reads block type/state from the core, writes type 1, on = enabled, name (model name, or Input/Output/Split.../Join/Impulse Response), RGB from category colour; links node into switch list |
| `0x280be60c` | fsStompModel_startLearn | H | (model, cb, ctx, block): +0xc cb, +0x10 ctx, +0x14 = 1, +0x18 block; 0x280be604 stops |
| `0x280be96c` | fsStomp_addControllerNode | H | (model, fs 0..11, block, half, sel, param, flag): type-2 node {+0xc block, +0x10 half, +0x14 sel, +0x18 param, +0x1c flag, +0x24 param name}; removes the same target from other switches first; called by ctrl_assignParam 0x280a8d68 |
| `0x280bef60` | fsStomp_addSettingNode | H | (model, fs, target, settingId): type-4 node {+0xc target block, +0x10 u16 setting id}; called by 0x280a83dc |
| `0x280bf734` | fsStomp_assignBlockBypass | H | (model, fs, blockPos, assign): assign=1 moves the block from any other switch and adds a type-1 node in the first free slot (-0x1f = full, or looper on fs 12); assign=0 clears the switch; ... |
| `0x280bfc8c` | fsStomp_commitPendingAssign | H | (model, fs): on the next switch press, assigns the pending block (0x280bf734) and calls cb(ctx); returns -0x1e looper switch, -0x22 looper to populated switch, -0x1f full (messages shown by 0x280b7a04) |
| `0x280bfe2c` | fsStomp_onCoreNotice | H | the model's notice handler: snapshot / preset-load resync (0x280bf358), block moved / removed / model changed / bypass sync, pending-assign clear |
| `0x280c145c` | fsStomp_serialize | H | writes the model as msgpack map {7: EXP mode byte (view+0x41), 8: array\[13\] of node maps}; ... |
| `0x280c1704` | fsStomp_loadPreset | H | key 3 loader: {7 EXP byte, 8 array 13 of node lists, 5 string list}; node-map jump table 0x280c1b3a keys 8..16 (8 = legacy layout shift); others -> -3 |
| `0x280c2288` | globalEQInsp_panelSetup | H | sets colours/styles of the six-knob panel for the Global EQ inspector |
| `0x280c2388` | globalEQInsp_turnIdCheck | H | cmp id, #0xca: turns of ids above 0xca ignored |
| `0x280c24b4` | globalEQInsp_paintKnobs | H | draws the six knob labels/values of the current page and the BYPASS hint |
| `0x280c254c` | globalEQInsp_repaintIdCheck | H | repaint hides slots with id >= 0xcb (also 0x280c25b4) |
| `0x280c2608` | globalEQInsp_onSettingChange | H | repaints knobs when a setting 0xbe..0xca changes (msg type 9) |
| `0x280c2628` | globalEQInsp_changeIdCheck | H | change callback repaints only for ids 0xbe..0xca |
| `0x280c265c` | globalEQInsp_setModeUi | H | draws mode 0 knobs, mode 1 action, mode 2 "Reset Global EQ?" dialog |
| `0x280c277c` | globalEQInsp_setMode | H | changes +0x40 mode (keeps previous in +0x41) and repaints |
| `0x280c27b8` | globalEQInsp_onButton | H | button codes: 4 toggle on/off, 6/7 page, 0xc..0x11 reset knob setting, 5 action mode, mode 2 knob 6 reset all |
| `0x280c2934` | globalEQInsp_resetIdCheck | H | knob-press reset only for ids < 0xcb |
| `0x280c2a14` | globalEQInsp_handler | H | layer 8 show/hide: registers encoder (0x280c235c) and button (0x280c27b8) listeners, sets up panel, reads on/off |
| `0x280c2aa0` | globalEQInsp_init | H | clears the 0x50 B inspector struct and sets its change callback 0x280c2608 |
| `0x280c2ab8` | globalEQView_onSettingChange | H | shows/hides the on-icon when setting 0xcb changes |
| `0x280c2b04` | globalEQView_paint | H | repaints only the on-icon |
| `0x280c2c0c` | globalEQView_init | H | view 7 (Global EQ): static image 0x1b0, title, on-icon 0x1af |
| `0x280c4490` | l6app_activePowercabMode | H | Reads setting 0xfa (Powercab Remote); returns setting 0xfc (Per Preset) or 0x120 (Global) Powercab Mode, 0 when Off |
| `0x280c44f4` | l6app_getObject | H | Returns the appL6Link object 0x280836dc |
| `0x280c44fc` | appL6Link_pushPowercab | H | (see the note) |
| `0x280c53f4` | l6app_pushPowercabGroup | H | Helper: offsets a Powercab param id by unit index (+0xc) and Global mode (+0x24), then 0x280c44fc |
| `0x280c5480` | l6app_pushDtSetting | H | (obj, id, src, dev) DT setting 0x144..0x17d changed: honours DT Remote 0x144 and DT Select 0x145, sends to matching DT units |
| `0x280c59a0` | l6Link_clientCallback | H | app's L6 Link client callback (link +0x140, set by l6Link_1000792c via 0x280c61e8); task 26, and task 23 on the 2 s timeout |
| `0x280c61d8` | l6app_init | H | (obj) memset 0x1630 B and l6Link_init(0x280c59a1); called from boot sequence at 0x28115a42 |
| `0x280c61f4` | looper_onDspState | H | DSP subscription callback (set via HelixCore_2813a450): calls each list 0x281b8768 node's cb (0x280c68bc) under mutex 0x281b8760; DSP receive task |
| `0x280c622c` | looper_sendParam | H | (code): standard loopers: parameter and value from tables 0x280c78dc / 0x280c78ec through helixCore_setParam (PendingState 1 stop / 2 play once / 3 play / 4 record, OverdubEnable, Slow, Reverse, Once, Undo); shuffling loopers: codes 0, 2, 3, 13, 14 only |
| `0x280c67a8` | looper_record | H | command 2: record (state 2); echoes CC 60 = 127 |
| `0x280c6b40` | looper_overdub | H | command 3: overdub toggle (1 <-> 3, 5 <-> 6, record -> overdub); echoes CC 60 = 0 |
| `0x280c6c80` | looper_play | H | command 1: play (from record / overdub / play once -> state 1); echoes CC 61 = 127 |
| `0x280c6d3c` | looper_stop | H | command 0: stop; state +0x56 = 0; echoes CC 61 = 0 |
| `0x280c6dec` | looper_playOnce | H | command 4: play once (state 5, or 6 with overdub); echoes CC 62 = 127 |
| `0x280c6e90` | looper_undo | H | command 9: undo; echoes CC 63 = 127 |
| `0x280c7604` | looper_command | H | commands: 0 stop, 1 play, 2 record, 3 overdub, 4 play once, 5/6 reverse off / on (CC 65), 7/8 half speed on / off (CC 66), 9 undo, 10 show the looper footswitch mode, 11 leave it (CC 67) |
| `0x280c7a98` | midiIO_deferredWork | H | app task: pending PC load; looper cmd; footswitch mode (0x280b78c8 + repaint); CC 81 page step; key ring: 0x2c -> 0x280b909c, others only under overlay 0 (tuner view closed first), momentary -> press/release by value, latching -> press+release |
| `0x280c7cc8` | midiIO_onProgramChange | H | PC on the base channel (omni honours 0x281b8910): setlist = pending CC 32 bank or current (0x281043c0); ignores the current setlist / preset (0x281055c4); dropped while busy (0x28093018); else stores the target and raises the worker |
| `0x280c7d98` | midiIO_globalCC | H | global CC map (cases 1..0x51): CC 1-3 pedals, 49-59 key ring, 60-67 looper / tap, 68 tuner, 69 snapshot, 71 footswitch mode, 72 preset up/down, 74 save, 75-80 parameters, 81 page step |
| `0x280c8720` | midiIn_onCC | H | CC on the receive channel (setting 9, or 16 = omni): CC 4..31, 33..48, 82..127 -> controller value or learn; others -> global CC functions, or "This MIDI CC# is reserved..." while learning |
| `0x280c87b8` | midiIn_onMessagePort1 | H | MIDI-in handler posting clock records with port 1 (DIN by the setting 13 value names, M); also CC (0x280c8720), PC, identity request |
| `0x280c89e8` | midiIn_onMessagePort0 | H | same for port 0 (USB, M) |
| `0x280c8c18` | midiIO_send | H | Send one MIDI message struct: PC (type 5) routed by setting 77 MIDI PC Send (1 DIN, 2 USB, 3 both, 0 none); every other type goes to USB out 0x281b8860 and DIN out 0x281b87cc. Called by the looper ops (CC 60-66 echo), Command Center 0x280a25c4 and others |
| `0x280c8cf0` | midiIO_init | H | creates MIDI mutex 0x281b8844, channels 0x281b87cc / 0x281b8860 (out), 0x281b8808 kind 3 with rx callbacks DIN 0x280c87b8 / USB 0x280c89e8, attaches to hub 0x28114db8() |
| `0x280cec00` | saveInsp_build | H | layer 3 builder by save-view kind +0x3d: 0 save (Setlist / Destination knobs 4/5), 1/2 custom label / snapshot name (Switch LED knob 5), 5/6 remove-custom confirms (renamed from saveRename_paint) |
| `0x280ceea4` | insp_colourKnobTurn | H | knob handler: item kind 1 footswitch colour, kind 2 snapshot colour (0x280db1b0, clamped 0..11), then repaints the footswitches |
| `0x280d0adc` | setlistInsp_init | H | layer 5 init (0x164 B): readout labels "CC32", "PC", "CC69" at x 200, y 400/425/450, grey 808080 |
| `0x280d19f8` | sfModel_onTick | H | class-3 tick (entered through a pointer): counts +0x20 down; at zero calls 0x2814babc for the selected block |
| `0x280d1ab4` | sfModel_hasRowB | H | (model, path) -> byte +0x25+path |
| `0x280d1ae4` | sfModel_category | H | (model, path, col) -> browser category at +0x4d+16*path+col (0 when > 18) |
| `0x280d1af8` | sf_colToPos | H | (path, col 0..15) -> block position 20*path + col+1 (row A) or 20*path + 11 + (col&7) (row B) |
| `0x280d1b24` | sf_posToCol | H | (model, pos) -> column; input B -> split column, outputs -> merge column |
| `0x280d1c24` | sfModel_modelIds | H | (model, &out) -> pointer to the 40 model ids at +0x70 |
| `0x280d1c2c` | sfModel_linkFavorites | H | once per favorites change (flag favorites+0xa804) asks 0x280b2a38(fav, pos, 1) for every occupied slot |
| `0x280d1d38` | sfModel_rebuildPath | H | (model, path): reads the 16 slots of a path from HelixCore (block_desc_get, bypass 0x2813a7ec, split/merge positions 0x28139d30/0x2813a1c4) |
| `0x280d1e7c` | sfModel_onCoreChange | H | core/preset-manager change callback: 1/3 rebuild all, 5/10 and 5/0xf re-read the block at pos, 5/0x11 bypass, 5/0x12 split bypass, 5/0xe rebuild path, 7 path-end flags; 3/0x13 selection change moves the I/O meter subscription |
| `0x280d23b0` | sfModel_moveLeftRight | H | move mode, joystick left/right: moves the selected block one place (nudge 0x28139144 / 0x28138f94) or the split (0x28139e14) / merge (0x2813a2a8, output 0x28139c4c), then reselects it |
| `0x280d285c` | sfModel_cursorLeftRight | H | (model, path, dir): moves the selection one stop along the path through inputs, split, slots, merge and outputs; ends in select_block 0x281043ec; sets the reselect countdown to 15 |
| `0x280d2c80` | sfModel_cursorUpDown | H | (model, path, -1 up / +1 down): rows P1A, P1B, P2A, P2B, wrapping; column kept; split / merge icons go to row B; under spillover only the live path |
| `0x280d3428` | sfModel_moveUpDown | H | move mode up/down: split icon <-> separate input B (+0x27), merge icon <-> separate output B (+0x29, merge col 8); block row A col c <-> row B col c, same path only (0x28138cd0) |
| `0x280d36f0` | sfModel_init | H | zeroes the model, sets merge columns to 8 and model ids to 0x2f2, installs change callback 0x280d1e7d and the class-3 tick listener 0x280d19f9 |
| `0x280d3754` | homeView_invalidatePath | H | (view, path) marks every widget of the path and the title widgets dirty |
| `0x280d41c4` | homeView_erasePath | H | (view, path, fb) erases all of a path's widgets |
| `0x280d42e0` | homeView_paintPath | H | (view, path, fb) paints all of a path's widgets (lines, corners, blocks, I/O, split, merge) |
| `0x280d4400` | homeView_initPathWidgets | H | (view, path): 16 block images, I/O, split and merge images, grey line rects, connectors, corner images; geometry from 0x280d8544 |
| `0x280d488c` | homeView_layoutLines | H | (view, path): row line rects, split / merge corners and connectors, split and merge icons, I/O icons at x 25 / 775 by source and selection |
| `0x280d5214` | homeView_onKey | H | sfv-sw: 8/9 cursor up/down, 10/11 left/right (move in move mode), 4 BYPASS toggle on release, 0 with BYPASS held toggles setting 73, joystick release opens the model browser (nav 1, layer 1) |
| `0x280d56b8` | homeView_onTick | H | sfv-tk: counts +0x19a1 down and loads the pending preset with 0x28104484 |
| `0x280d56e0` | homeView_setSnapshotIcon | H | (view, snapshot): +0x18bc picture 0x1ec + 2*snapshot (+1 when setting 73 Snapshot Edits = 1) |
| `0x280d5ac0` | homeView_updateTitle | H | switches the title between preset number+name, "Bypass Assign" (layer 12, or editInspView mode 3) and "Controller Assign" (layer 11); +0x61 = 0/1/2 |
| `0x280d5c30` | homeView_onEncoder | H | sfv-enc: code 6 steps the pending preset (+0x19a0, 30-tick delay); code 7 moves the cursor depending on setting 104 and the joystick-held flag 0x28188dac |
| `0x280d5d14` | homeView_setEdited | H | (view, on) byte +0x186d; shows picture 0x18b (+0x1820) after the preset name unless layer 11/12 is up |
| `0x280d6064` | homeView_onCoreChange | H | (see the note) |
| `0x280d7360` | homeView_handlerBody | H | body of 0x280d735c: on show registers the encoder, switch and tick listeners, reads setting 0xcb, refreshes and moves the meter to the selected block; on hide removes the listeners |
| `0x280d7488` | homeView_init | H | builds title labels, title icons, link icons, move icon and both paths' widgets (0x280d4400); +4 = change callback 0x280d6065 |
| `0x280d794c` | tbl_inputPictures | H | 0x18 B per input source: picture ids for the input A/B images (index from 0x28139a24) |
| `0x280d7ae4` | tbl_outputPictures | H | 0x18 B per output destination (index from 0x28139bb0) |
| `0x280d837c` | tbl_blockPictures | H | u32\[19\]\[6\] picture ids per category: 0 normal, 1 selected in move mode, 2 selected, +3 bypassed (category 0 = 0x99) |
| `0x280d8544` | tbl_pathY | H | u32\[2\] path centre y = 126, 270 |
| `0x280d8594` | confirm_onKey | H | layer 9: knob 6 performs kind +0x1c: 0 copy snapshot + select, 1 swap + select, 2 swap footswitches, 3 toggle setting 117, 4 clear favourites, 5 setting 128 = 1, 6 setting 128 = 0 + reload preset; knob 1 cancel |
| `0x280d8894` | confirm_handler | H | layer 9 handler: show registers keys 0x280d8594 and tick 0x280d854c (400), builds the question from the kind and snapshot numbers; hide removes both listeners |
| `0x280d8c68` | snapshotRecord_copy | H | (model, dst, src, full): copy blocks, used param/CC entries, tempo, pedal; full=1 also name, custom flag, LED and sets dst valid |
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
| `0x280dd7c8` | tapTempo_onTap | H | tap: with external MIDI clock (0x2818a32c) only sends sub 0x11 (0x281481d0); else BPM from the average of up to the last 8 intervals, clamped 40..240, written to setting 16 (Tempo Select < 2) or 15 inside the tempo bracket |
| `0x280ddac4` | tempoInsp_onTick | H | class-3 tick: decrements +0x5c; at 0 calls 0x28092cfc (close) |
| `0x280ddaf0` | tempoInsp_paintKnob | H | draws one tempo knob; shows "External" when mode flag 0x2818a32c set |
| `0x280ddd74` | tempoInsp_onKnob | H | steps the knob's setting and writes it through 0x28150914 source 7; locked for Tempo/BPM when mode flag set |
| `0x280ddedc` | tempoInsp_onKnob | H | knob codes 2..5: reset countdown to 200 and handle the turn; 6/7 close |
| `0x280ddf4c` | tempoInsp_handler | H | layer 10 handler entry: runs the body 0x280ddf50 when r0 is 0; show / hide registers buttons 0x280ddcdc, knobs 0x280ddedc, tick 0x280ddac4; knobs 3..6 = settings 13, 76, 14, 15/16 |
| `0x280ddf50` | tempoInsp_handler | H | layer 10 show/hide: listeners for buttons (0x280ddcdc), knobs (0x280ddedc), tick (0x280ddac4); knobs 3..6 = settings 13, 76, 14, 15/16 |
| `0x280dea64` | tunerInspView_show | H | Tuner settings page: pushes mode, reference, offsets on and six string offsets to HelixCore (0x2813b2d8, 0x2813b0ac, 0x2813b134, 0x2813b1bc x6, 0x2813b250) |
| `0x280dee98` | tunerView_tunerCb | H | the overlay's tunerEnable callback: returns 0, does nothing |
| `0x280dfc70` | tunerView_showHide | H | on show: paints, reads setting 100, registers listeners, mutes each DSP root (0x281474e0) and with setting 133 Trails Off its output (0x28147590), meters off (0x2814e028), tuner on with cb 0x280dee98; hide reverses it and re-enables the meters |
| `0x280e0000` | ctrlSer_writeRecord | H | Packs one entry into the 0x40-byte record at 0x281b9f8c (inverse of 0x280e0114), adds the element index and writes it as msgpack bin16 |
| `0x280e0114` | ctrl_entryKindFields | H | Shows per-kind entry fields: kind0 +0x30 i32 selector (-2 / -3 from +0x3c==0/1), +0x34 u32 param index, +0x38 u8 flag, +0x3c u32, +0x40 u8; kind1 +0x30 u16 setting id, +0x32 u8; kind2 +0x30 u8 state, +0x31 u8 threshold %, +0x32 u16, +0x36 u8 mode. ... |
| `0x280e9e9c` | notice_dispatch | H | job callback: walks subscriber list 0x281c3b5c (mutex 0x281c3b64), calls handler(id, payload) for mask matches |
| `0x280e9fc8` | notice_subscribe | H | (node, handler, mask): links a subscriber; the editor notify service subscribes with mask 0x100, handler 0x280eb669 |
| `0x280ea058` | editor_postNotice | H | (id, 64-byte payload): job on pool 0x281c3b08 -> 0x280e9e9c calls subscribers whose mask & id != 0; dropped while 0x281c3b6c is set |
| `0x280f7b04` | heap_init | H | (heap, arena, size): creates the heap mutex, zeroes the arena, empty free list |
| `0x280f7b2c` | busHeap_free | H | inserts by address and merges with neighbours |
| `0x280f7ba0` | busHeap_alloc | H | first-fit free list in 8-byte units, 8-byte header {next, units}; grows from the arena tail (>= 16 units); NULL when nothing fits |
| `0x280fa730` | globals_writeFile0 | H | tail call 0x280fa4cc(0): saves the Global EQ store |
| `0x28101234` | favorite_unpackRecord | H | parses a favourite record map (editor key 0x22) into a zeroed 0x150-byte record: 0x6D name -> +1 (16 chars), 0x76 index -> out, keys 0x20..0x44 through the jump table 0x28101354; key 0x44 (case 0x281013e8) stores its byte at record +0 |
| `0x281043c0` | preset_currentSetlist | H | Current setlist index (0x28105608) |
| `0x281043d4` | preset_currentIndex | H | Current preset index |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501 (if that post fails: 0x0701 and no load), Spillover flip, 0x28106e50, event 0x0601, or 0x0701 when the Globals write fails |
| `0x28107b34` | list_init | H | circular doubly-linked list head: next = prev = self (37 callers) |
| `0x28107b3c` | list_remove | H | unlinks a node and clears its links |
| `0x28107b70` | list_insertHead | H | inserts a node after the head |
| `0x28107b80` | list_popFront | H | removes and returns the first node, NULL when empty |
| `0x28107ba8` | list_insertTail | H | inserts a node before the head (38 callers) |
| `0x28107bb8` | list_count | H | counts nodes |
| `0x28107bd0` | md5_transform | H | MD5 block transform (RFC 1321 constants, 0xd76aa478 at 0x28107f44); only caller md5_update 0x28108480 |
| `0x28108918` | fifo_reset | H | byte ring buffer: clears read/write indices and counters |
| `0x28108928` | fifo_read | H | (fifo, dst, n): copies out of the ring with wrap-around via memcpy, advances the read index, returns bytes read |
| `0x2810ef38` | factory_ledTool | H | boot mode 6 program (FS2 at power-on): footswitch LED colour tool (a switch picks a ring, encoders 1..3 set red, green, blue) |
| `0x2811007c` | midiHub_inputUsb | H | (hub, msg): packs the message, walks hub+0xC (kind-2 channels) calling channel +0x1C under hub+0x24; called by the IPC channel-1 handler (task 4) |
| `0x28110104` | midiManager_rxDin | H | Copies the driver message into 0x282c4ac4 (kind 1 channel msg / 2 sysex ptr+len) and calls every registered DIN input channel's callback, only when 0x28110744 = 1 |
| `0x28110248` | midiManager_addInput | H | Links an input channel into the per-port lists mgr+4 (DIN) / +0xc (USB) / +0x14 (Variax) by its port mask (+4: bit0 DIN, bit1 USB, bit2 Variax) |
| `0x28110508` | midiManager_addOutput | H | Fills an output channel's send functions by port mask: DIN +0x14 raw 0x100068e1 / +0x20 msg 0x10006885; USB +0x18 0x2810fe85 / +0x24 0x2810fda1; Variax +0x1c 0x10009069 / +0x28 0x100090c5; copies port-enabled flags into +0x38..0x3a |
| `0x28110668` | midi_setRxEnabled | H | switches MIDI input dispatch on / off (0x28110744); session 0xFF passes 0, 0xFE 1; the updater's begin callback also passes 0 |
| `0x28110680` | midiManager_init | H | Hooks the three ports: DIN (midiDin_100069a4 rx cb 0x28110104), USB (0x2810ff38 rx cb 0x2811007c), Variax VDI (variax_100094a4 rx cb 0x28110188); port-enabled bytes mgr+0x44/0x45/0x46. Manager object 0x282c579c (getter 0x28114db8) |
| `0x28110b60` | bootFlag_write | H | writes the boot request value (editor 0x79 non-zero, 0x57, the install's end with 1, keys 0x22 + 0x26 with 0 = demo mode) |
| `0x28110ce0` | midiChannel_sendMsg | H | Send a message struct on all ports of a channel; reads setting 11 (MIDI Over USB) and returns early unless its record type byte is 1; the USB port also needs the value on; forced on in boot modes 1/2 |
| `0x28110eb4` | midiCh_init | H | (chan, route, handler) sets route mask, clears owner; 0x28110508 (mgr, chan) attaches it and fills the send fns |
| `0x28111040` | midiChannel_sendRaw | H | Send raw bytes (sysex) on the channel's ports |
| `0x28111190` | midiChannel_send | H | Checks the channel is registered, then 0x28110ce0 |
| `0x281111ac` | midiCh_sendCC | H | (chan, ch, cc, val) builds a CC message and sends it; 0x281111ec sends Program Change; 0x28111228 (chan, code) sends an MMC message |
| `0x28111228` | midiCh_sendMmc | H | (chan, 0..8) -> message types 8..0x10, sent on all channel ports |
| `0x28112af8` | crc32_table | H | 1 KB CRC-32 table (reflected poly 0xEDB88320) used by crc32_update 0x28112abc |
| `0x281130b0` | appImage_check | H | checks a main-program image at its data sector: magic 0x230b0c5e, +0xc == 2, size <= 0x400000, CRC32 of \[0x34:size\] == +8; an optional second CRC over a RAM range is zero in 3.80.0 |
| `0x281141a8` | fwUpdate_versionReply | H | cmd 1 reply bytes 01 04 04 04: protocol version 1, then the wire size in bytes of the three integer field classes the host serializer uses (all 4) |
| `0x28118c88` | appDspFlow_setInputSelect | H | (appDsp, flow, i, v): caches v at flow+0x2D + i*0x150, sends root inputSelect.i on a change, then refreshes the DSP state |
| `0x2811e13c` | appDsp_setMic | H | (appDsp, node, sel, mic 0..15): mutes all roots unless busy, loads the mic class (table 0x28124804) into the mic sub-slot node+0x3c+4*sel, copies the cab model's Distance (0x829) value into it, unmutes |
| `0x2811f20c` | appDsp_getElementEnabled | H | (appDsp, element, out): element +0x20 bit 0 as it is (1 = on) |
| `0x281227fc` | appDsp_blockParamName | H | name of a parameter: Entry 4 string meta for model parameters; block parameters 0x805 "Mic", 0xffff3000 "Trails" |
| `0x2812460c` | appDsp_micSymbol | H | mic index (< 16) -> Entry 4 symbol from 0x28124804, else -3 |
| `0x28124638` | appDsp_micIndex | H | mic model symbol -> index 0..15 (inverse of 0x2812460c) |
| `0x28124804` | appDsp_micTable | H | 16 x 0x18 bytes {Entry 4 symbol, display name}: 57 Dynamic, 409, 421, 30, 20 Dynamic, 121, 160, 4038 Ribbon, 414, 84, 67, 87, 47 Cond, 112, 12, 7 Dynamic |
| `0x28125040` | appDsp_ampListAppend | H | appends an element index to the amp-type list (+0x16848..), count +0x1685C; at most 4 entries (-0x13); caller 0x2811ff2c |
| `0x28125f08` | appDsp_findOutputByName | H | (dsp, slot, name symbol, out info): scans the slot's outputs for that name; -0x15 if none |
| `0x28126180` | tuner_onValue | H | DSP tuner output callback (rec, tuner obj): x = float MIDI note at rec+0xc; x<0 -> note 0x80 / dev 0; else (offsets on: x -= cents/100 in string bands 38-43..62-67) note = trunc(x+0.5), dev = trunc((x-note)*1000) 0.1 cent; ... |
| `0x281266ec` | tuner_init | H | Tuner object (0x218 B, at HelixCore core+0x42e0, global 0x282c69b4): finds DSP child 0xfe3, subscribes its output with cb 0x28126180, looks up params 0x105a/0x105b/0x1056/4, seeds defaults |
| `0x28126a20` | tuner_getReading | H | (tuner, &note, &dev) under the tuner mutex; -3 when tuner is null |
| `0x28134d84` | modelTab_sortAll | H | calls the sort 0x28134c84; caller found: 0x28137b04 |
| `0x2813a0c8` | core_getSplitBypass | H | (handle, dsp, &out): 1 when the split element is bypassed (its on bit clear), through core+0x10ac |
| `0x2813a134` | core_setSplitBypass | H | (preset, path, on) -> appDsp_setBlockBypass on the path's split element |
| `0x2813abdc` | helixCore_setParam | H | (h, pos, query {sel, paramIdx, kind}, packed5): sel -2 at a split / join position sets split / join parameters (notices 0x1506 / 0x1606); otherwise helixCoreInt_setBlockParam 0x2813f3f4 and notice 0x1406 when the value changed |
| `0x2813aefc` | helixCore_getTempo | H | (core, out5) copies the effective tempo {u8 3, f32 BPM} under the core lock |
| `0x2813afbc` | helixCore_tunerEnable | H | (preset, on, cb): dsp_model_lock; stores cb at core+0x44f8 and sets the tuner-on parameter (0x281263a8); then notice 0x1a0a (0x2813bb9c) |
| `0x2813b0ac` | helixCore_tunerSetReference | H | (h, float Hz 425..455 from setting 86) -> float DSP param at +0x98 (0x28126400), notice 0x200b |
| `0x2813b134` | helixCore_tunerSetOffsetsOn | H | -> 0x28126454 sets +0xc4/+0xc8 |
| `0x2813b1bc` | helixCore_tunerSetStringOffset | H | (preset, string 0..5, cents) -> 0x28126474 |
| `0x2813b360` | setting_postChange | H | (h, id, value8): dsp_model_lock, coreInt_valueToPacked 0x28143960, notice 0x1909 through 0x2813bb54; callers setting_set (only when the value changed), globalEQ_setOn |
| `0x2813bb54` | core_notifySetting | H | (core, id, value5): listener slot 9 code 0x1909 {+8 id, +0xA value}; no change test |
| `0x2813bbd8` | core_notifyMeterLevel | H | notice 0x280c (category 12): kind, output id, level, flag = level above -1.0 |
| `0x2813c784` | helixCore_tempoPtr | H | core+0x1268 u8 source (1=Global): returns core+0x1269 Global BPM else core+0x126e Preset BPM (each {u8 tag 3, f32}); written by 0x2813c5e0 for ids 14/15/16 |
| `0x281483d0` | core_setBlockBypassed | H | (h, pos, bypassed, source): same sense as 0x2813a894 |
| `0x2814bd60` | meter_onValue | H | I/O meter callback (DSP receive task): ids 1 / 2 stored at +0x5c / +0xa8 when moved over the threshold, id 3 at +0x5c always; then dsp_model_lock and notice 0x280c (0x2813bbd8) or 0x290c (0x2813bc4c) |
| `0x2814be90` | meterSend_onValue | H | send meter callback: on a move over the threshold posts 0x2a0e (0x2813bd20) with clip flag = level above the output's max |
| `0x2814c1a8` | meter_enableAt | H | (preset, position, on): input positions use records core+0x44fc+i*0xb0 (on flag +8, sub +0x4c), output positions core+0x47bc+i*0xb0 (on +8, stereo +9, subs +0x4c/+0x98); subscribe with cb 0x2814bd60 |
| `0x2814ce3c` | meter_enablePath | H | (core, path, on): toggles the meters of the path's input/output positions (table 0x2814e854: {0,9,10,19},{20,29,30,39}) and of split/merge per topology 0x28146fc4 |
| `0x2814d24c` | meterFixed_setup | H | (see the note) |
| `0x2814d634` | meter_enableFixed | H | (see the note) |
| `0x2814da30` | meter_disableAll | H | Unsubscribes every I/O meter; wrapper 0x2814e028 takes the core lock; called by preset load 0x28104484 and the tuner |
| `0x281506ac` | globalEQ_getOn | H | reads Global EQ on/off (store +0x244) under settings mutex into a byte |
| `0x281506d4` | globalEQ_setOn | H | sets Global EQ on/off: DSP param 0x107b on root slot 1, marks dirty 0x284e80a4, posts change id 0xcb via 0x2813b360 |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag 0x2818a32c is 0 or source is 0xe |
| `0x28150b44` | globalEQ_resetAll | H | writes the stored default of every ID 0xbe..0xca through setting_set |
| `0x28151070` | globalEQ_initFromDsp | H | finds the two Global EQ blocks (models 0x1069/0x106a), fills each record's param info and reads current values from DSP |
| `0x281517cc` | globalEQ_dspParamIds | H | parameter NAME symbols: LowFreq 0x1d .. Level 0x44, applyEQ 0x107c (0 Off, 1 1/4", 2 XLR, 3 both), enableGlobalEQ 0x107b |
| `0x28155230` | cabMic_loadIr | H | (cab, mic, out float\[1024\], ..., gain): reads 1024 int16 samples of a legacy cab IR from the cab package stream, scales by gain/32767 into floats; 0x2815451c etc. are per-cab wrappers rotating four 4 KB buffers at 0x2854d6b8 |
| `0x28155ca4` | strncmp | H | newlib strncmp: word-at-a-time compare while aligned, byte tail; returns byte difference |
| `0x28155d30` | strncpy | H | newlib strncpy: word copy until a zero byte, byte tail, pads the rest with zeros (43 callers) |
| `0x28155d94` | stpcpy | H | copies a C string and returns the address of the copied terminator |
| `0x28155ddc` | memcmp | H | newlib memcmp: word compare while aligned, then bytes |
| `0x28155e3c` | memmove | H | newlib memmove: copies backwards when dst overlaps above src |
| `0x28155fd8` | strcat | H | finds the end of dst, then strcpy 0x2815631c |
| `0x28156018` | setjmp | H | no Ghidra function: saves r4-r11, sp, lr to the jmp_buf, returns 0 |
| `0x28156024` | longjmp | H | restores r4-r11, sp, lr from the jmp_buf; returns val (1 if val==0) |
| `0x28156048` | strcmp | H | (see the note) |
| `0x2815631c` | strcpy | H | newlib strcpy, word-at-a-time (38 callers) |
| `0x281563d8` | strchr | H | newlib strchr (byte splat + zero-byte test) |
| `0x281564a4` | memcpy | H | newlib memcpy, 64-byte unrolled aligned loop (277 callers) |
| `0x28156600` | strlen | H | newlib strlen using uadd8/sel (44 callers) |
| `0x281566e0` | veneer_block | H | 0x281566e0..0x28156d1c: 174 four-byte veneers (ldr pc) from the app segment into seg0 drivers and the seg1 RTOS; ignore when reading call graphs |
| `0x28174a38` | g_stripRecords[13] | H | 13 scribble-strip records of 0x4a B (0..11 = FS1..FS12, 12 = EXP indicator): +2 u16 changed-field bits (2 title, 4/8 line 0/1, 0x10/0x20 slot 0/1, 0x40 blank, 0x80, 0x100/0x200), +4..+7 style bytes, +8 title\[21\], +0x1d+0x10*n line n attrs (4 B) + text\[12\] ... |
| `0x281751c0` | g_ledRingRecords[12] | H | 12 LED-ring records of 0xc B (FS1..FS12): +0 index (filled on send), +1 mode code (1 off, 2 lit, 6, 10), +4 u32 value (blink/level, e.g. 0x14d, 500), +8 R, +9 G, +0xa B; dirty bytes 0x28174a2c\[12\], any-dirty 0x28174a19; lock 0x28173a08 |
| `0x28175a10` | g_pedalPlugCount[3] | H | Ticks with raw<1000 per jack pedal; >29 (~300 ms) marks connected; raw>=1000 resets cal and count |
| `0x28175a14` | g_pedalCal[3] | H | Per pedal 0x14 B: +0 min raw, +4 max raw (seeded 450/750 onboard, 950/200 jacks), +8 last posted value, +0xc deadband 0.01, +0x10 curve (1 = squared, never set), +0x11 polarity, +0x12 jack connected. Not persisted: auto-range every boot |
| `0x28175a50` | g_pedalAvg[3] | H | Per pedal 0x14 B: u32\[4\] last raw samples, +0x10 count, +0x11 ring index |
| `0x2818030c` | g_bypassHeldArmed | H | u8 set by a BYPASS press, cleared by its release or hold use |
| `0x28180398` | g_commandCenter | H | Command Center model (getter 0x280928bc): +0 preset-event handler 0x280a257d, +4 tick listener (0x280a10e0 ext-amp pulse timers +0x20/+0x24), +0x38 MIDI out channel (DIN+USB), +0x74 u8 type\[24\], +0x8c u8 param\[24\]\[7\], +0x1f8 i32 instant wait timer\[6\] |
| `0x2818074c` | g_bypassKnobUsed | H | u8 set when a knob was pressed during a BYPASS hold (blocks the Global EQ toggle) |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list (bypass-threshold), +0x14c 64 entries x 0x48, +0x134c copy buffer (8 entries), +0x254c copy count ... |
| `0x281807fc` | g_ctrlTimedBypassQueues | H | ctrl model +0xac: 20 list heads (8 B) of kind-2 entries waiting for their delay, linked by entry +8 |
| `0x2818089c` | ctrl_entryTable | H | 64 entries of 0x48 at model+0x14c: +0x10 source, +0x14 CC, +0x18 / +0x20 typed min / max, +0x28 kind, +0x31 threshold, +0x32 wait, +0x36 behaviour |
| `0x28185321` | g_appStarted | H | Byte: 1 once the app has started (after the boot preset load); getter 0x2809300c; gates the preload sweep |
| `0x28185324` | g_fsFunctionTable | H | per-switch function table: +4+2*fs u8 type, +5+2*fs u8 argument (preset / snapshot number for 0xd / 0xe); setter 0x280b3050(table, fs, type) accepts 0xc on any number of switches; getter 0x280b3048 |
| `0x281854a0` | g_fsPerformView | H | footswitch overlay data (0x118 B): +0x3c shown, +0x40 footswitch mode, +0x41 toe state, +0x44 current preset, +0x4c first preset of the bank, +0x65 TAP BPM countdown, +0x6b pressed\[12\], +0x77 touched\[12\], +0xb0 stomp count, +0xb4..+0xbe setting bytes |
| `0x281855bc` | g_fsStompModel | H | fsStompModel object (0x1880 B), getter 0x280928d4: +0 notice handler (0x280bfe2d), +4 mutex, +0xc/+0x10 pending-assign callback / context, +0x14 pending flag, +0x18 pending block position |
| `0x281855dc` | fsStomp_switchSlot[13] | H | per-switch slot 0x20 B (fs 0..11 = FS1..FS12, 12 = EXP toe switch): +0 list head/sentinel (8 B), +8 u8 momentary flag, +9 u8 custom-label flag, +0xa char label\[17\] (16 chars + NUL), +0x1b u8 custom-colour flag, +0x1c u8 colour index 0..11 |
| `0x2818577c` | fsStomp_assignNode[13][8] | H | assignment node 0x38 B: +0 next, +4 prev, +8 slot j (8 = free), +9 type (0 none, 1 block bypass, 2 controller/param, 3 Command Center item, 4 type-4 with u16 at +0x10, default 0x17e), +0xc block position or target id, +0x10..+0x1c type-specific, +0x20 u8 on ... |
| `0x28188dad` | g_joystickTurnedHeld | H | set by app_onEncoder 0x2808ffbc when the joystick turns while held; blocks the browser open on release |
| `0x2818a2e4` | g_modelBrowserNode | H | node variable of nav view 1 (model browser); 0x2818c100 setlist (nav 4), 0x28180670 Command Center (nav 2), 0x281887f8 Global EQ (nav 7), 0x2818f7a0 tuner (nav 6) |
| `0x2818c104` | g_sfModel | H | signal-flow model (0x118 B): +0 change callback, +4 tick listener, +0x20 reselect countdown, +0x21/+0x23 split/merge column per path, +0x25 row B in use, +0x2b split bypass, +0x2d bypass\[2\]\[16\], +0x4d category\[2\]\[16\], +0x70 model id per position ... |
| `0x2818dbdc` | g_snapshotModel | H | snapshot model object, 0x1a48 B, returned by app_280928c4; +0 listener fn 0x280d9fa5, +4 mutex, +0xc 8 snapshot records of 0x2d4, +0x16ac u8\[40\] per-position 'bypass follows snapshot', +0x16d5 param-entry count, +0x16d6 CC-entry count, +0x16d7 current ... |
| `0x2818dbe8` | snapshotRecord[8] | H | record n at 0x2818dbe8+n*0x2d4 (model+0xc): +0 u8\[40\] block on/off per position, +0x28 u8\[40\] backup, +0x50 64x7 param entries {ctlIdx(0x40 free), tag, u32 value, u8 fs-state}, +0x210 19x9 CC entries {ccId(0x18 free), u8\[7\] msg, u8 state}, +0x2bb valid ... |
| `0x2818f2b3` | g_currentSnapshot | H | current snapshot index (snapshot model +0x16d7) |
| `0x28196dd4` | variax_inChannel | H | MIDI input channel, port mask 6; +0x1c USB rx 0x2809d885, +0x28 Variax rx 0x2809d359, +0x34 status 0x2809d82d |
| `0x28196e0c` | variax_outChannel | H | MIDI output channel, port mask 4 (Variax VDI) |
| `0x28196e48` | variax_usbMirrorChannel | H | MIDI output channel, port mask 2 (USB) for the Workbench bridge |
| `0x28196e84` | g_variax | H | Variax state: +0 connected, +1 name, +0x14 model name, +0x27 list, +0x40 device info, +0x60 identity (+0x65 model u16, +0x67 version) |
| `0x281b8780` | midiIO_keyRing | H | 32 x 2-byte {key code, CC value} ring filled by 0x280c7d98 (CC 49-59, and CC 71 values 4 and above as key 0x25), drained by 0x280c7a98; indices 0x281b87c0 (read), 0x281b87c1 (write) |
| `0x281b8840` | midiIO_pending | H | Pending-action block: +0 looper cmd, +0x0c bank (CC32) with +0x0d valid flag, +0x0e CC81 value, +0x0f looper pending, +0x10 CC81 pending, +0x11 PC pending, +0x12 footswitch-mode pending; preset target in 0x281b87c4 (preset) / 0x281b87c8 (setlist) |
| `0x281b9b3c` | g_tapPeriodMs | H | TAP blink period in ms, read by task 29 0x280dd590 |
| `0x281b9b40` | g_tapFlashOn | H | u8 TAP flash flag: set by 0x280dd6dc, cleared by 0x280dd73c; task 29 blinks ring 11 while it is set |
| `0x281b9f44` | g_tapState | H | tap state: 0x281b9f70 last tap us, 0x281b9f44 count, 0x281b9f48 u32\[8\] intervals, 0x281b9b42 armed, 0x281b9b43 ring full, 0x281b9b40 LED ring flashing |
| `0x281f1f58` | g_selection | H | +0xd8 u32 selected block position, +0xdc u8 row flag (pos 10 row 0 = split icon, pos 19 row 0 = merge icon); under dsp_model_lock |
| `0x282c69b4` | tuner_obj | H | Pointer to the tuner object: +0x14 note (0x80 none), +0x18 deviation in 0.1 cent, +0x20/0x48/0x70/0x98 DSP param ids, +0xc8 offsets on, +0xf0 + 0x28*s string offset (s 0..5), +0x210/+0x214 change callback/ctx |
| `0x284e6990` | g_globalEqStore | H | 14 records of 0x2c: +0 DSP param id, +4 {type,value}, +0x20 min, +0x24 max, +0x28 default (ids 0xbe..0xcb) |
| `0x284e9620` | g_globalEQ_unbal | H | pointer to HD2_AppDSP1 member "GlobalEQ.unbal" (name symbol 0x1069), the 1/4" output EQ |
| `0x284e9624` | g_globalEQ_xlr | H | pointer to HD2_AppDSP1 member "GlobalEQ.XLR" (name symbol 0x106a), the XLR output EQ |
