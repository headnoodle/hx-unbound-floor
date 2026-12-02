# Address index: M0 core (USB)

Every **high-confidence** address found for this part of firmware 3.80.0 ([m0_usb.md](../m0_usb.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100025a0` | ipc_mbxRead_m4 | H | M4 reads one fill from 0x2000c000 |
| `0x10002604` | ipc_mbxWrite_m4 | H | M4 writes fills to 0x2000c400 |
| `0x1000268c` | ipc_init_m4 | H | M4 ipc.c: holds M0 in reset (RGU bit 24), clears mailboxes, releases, waits for the M0 handshake |
| `0x200000c0` | m0_reset | H | M0 reset: MSP 0x2000c000, zero bss 0x20006800..0x20009570, fill MSP stack with 0xff, PendSV lowest, rtos_init, jump into main |
| `0x20000490` | rtos_pendSV | H | PendSV context switch (vector 14) |
| `0x20000514` | rtos_initFrame | H | builds a thread's initial stack frame and record |
| `0x200005d8` | rtos_threadCreate | H | (entry, prio, stack, size, arg) -> slot id; 12 slots of 0x30 B at 0x20006880 |
| `0x20000668` | rtos_init | H | idle + main thread, SysTick setup (cpu MHz 0xcc), returns main id |
| `0x20000774` | rtos_sysTickSetup | H | writes SysTick CTRL=6, LOAD=mhz*10-1 (tick actually driven by the RIT) |
| `0x200007a8` | Mutex_lock | H | PODPlay Mutex.c wrapper of 0x20004d40 |
| `0x200007c8` | Mutex_unlock | H | wrapper of 0x20004df4 |
| `0x200007d4` | sem_init | H | (sem, initial, max) |
| `0x200007e4` | sem_wait | H | blocking, no timeout |
| `0x200007ec` | sem_post | H | wakes the first waiter or counts up |
| `0x200007f4` | memcpy | H | word/byte copy |
| `0x200008cc` | memset | H | fill |
| `0x2000096c` | appAudio_init | H | I2S init + stop, usbAudio_init, I2S callbacks (tx 0x20002d94, rx 0x20002e14, error 0x20002e84, start 0x20004568, stop 0x200045c8) |
| `0x200009c8` | appAudio_start | H | usbAudio_start if audio initialised (0x20006af0) |
| `0x200009f4` | appAudio_stop | H | usbAudio_stop if audio initialised |
| `0x20000a20` | usbState_task | H | waits for USB state events, on 0 stops audio and re-opens bulk IN, sends state to the M4 on IPC channel 0 |
| `0x20000a74` | appUSB_vendorRequest | H | vendor requests: bRequest 2 audio on/off (wValue), bRequest 0x67 Line 6 ECOM (0x21 read, 0x22 write, 0x12 status, 0x13 data, 0x11 info, 0x01 cmd) |
| `0x20000cf0` | usbd_busReset | H | USB0 bus reset: flush endpoints, clear dQH/dTD, EP0 64 B |
| `0x20000e60` | usbd_prepareDtd | H | fills one dTD (<=16 KB) and links it to the endpoint's dQH |
| `0x20000f30` | usbd_hwInit | H | PLL0USB + BASE_USB0_CLK, USB0 PHY on, controller reset, device mode, dQH 0x20007000, dTD pool 0x20007300, IRQ 8 |
| `0x2000103c` | usbd_connect | H | USBCMD run/stop bit (attach/detach) |
| `0x2000105c` | usbd_setAddress | H | DEVICEADDR with advance bit |
| `0x200010b0` | usbd_openEndpoint | H | configures dQH max packet and ENDPTCTRL type from an endpoint descriptor |
| `0x2000120c` | usbd_epEnable | H | ENDPTCTRL enable (OUT/IN) |
| `0x20001264` | usbd_epDisable | H | ENDPTCTRL disable |
| `0x200012b4` | usbd_epFlush | H | ENDPTFLUSH until clear, then data toggle reset |
| `0x20001318` | usbd_epStall | H | set stall |
| `0x20001344` | usbd_epClearStall | H | clear stall, reset toggle |
| `0x2000137c` | usbd_readSetup | H | copies the 8-byte setup packet with the setup tripwire |
| `0x200013e0` | usbd_epQueueWait | H | prime a transfer; waits for prime unless isochronous |
| `0x20001460` | usbd_epXferLen | H | bytes transferred = requested - dTD remaining |
| `0x2000148c` | usbd_epQueue | H | prime a transfer |
| `0x200014f8` | usb0_isr | H | USB0 interrupt: setup, complete, NAK, port change (speed), reset, suspend, VBUS/session end |
| `0x200017e4` | usbd_epIoctl | H | ops 4/5 enable/disable an endpoint's NAK interrupt (ENDPTNAKEN), 14..17 USBINTR bits |
| `0x20001850` | usbd_classDispatch | H | offers a request/event to the registered class handlers (max 8) |
| `0x200018b4` | usbd_onReset | H | reset callback: config 0, class handlers get event 0xe |
| `0x200018e0` | ep0_onEvent | H | EP0 completion callback: queues the event for the EP0 task |
| `0x2000191c` | ep0_sendData | H | sends up to 64 B of the pending control IN data |
| `0x20001950` | ep0_task | H | control state machine (jump table 0x200055dc), standard requests (table 0x200055fc), vendor dispatch |
| `0x2000247c` | usbd_vendorDispatch | H | calls the vendor handler (+0x38) with setup words, buffer, length, stage |
| `0x20002524` | ep0_init | H | EP0 task (prio 0x4b) and EP0 handlers |
| `0x200025c4` | usbd_setStdCallback | H | callback slots: 0 set-configuration, 1 set-interface, 2 other |
| `0x20002600` | usbd_setVendorHandler | H | stores the vendor request handler |
| `0x20002618` | usbd_setEpHandler | H | per-endpoint event callback + context |
| `0x20002644` | usbd_addClassHandler | H | adds a class handler (max 8) |
| `0x20002668` | usbd_init | H | device struct 0x20006d84: hw init, descriptor pointers (+0xb8 device, +0xbc FS config, +0xc0 HS config, +0xc4 strings, +0xc8 qualifier), EP0 init |
| `0x200026a8` | usbd_attach | H | connect/disconnect |
| `0x200026c0` | usbd_write | H | IN transfer in max-packet pieces |
| `0x20002744` | usbd_read | H | primes an OUT transfer |
| `0x200027b4` | usbd_rxLen | H | received length of the last OUT transfer |
| `0x200027ec` | bulkRx_onEvent | H | OUT complete: store length, post the reader |
| `0x2000288c` | bulkTx_onEvent | H | IN complete: post the writer semaphore |
| `0x200028e4` | bulk_read | H | (ep, dst, n) blocking read from the received packet |
| `0x20002a78` | bulk_openEp | H | registers a bulk endpoint 1..5 (OUT: buffer/size; IN: writer semaphore) |
| `0x20002bf0` | ring_init | H | byte ring {buf, size, rd, wr, counts} |
| `0x20002c2c` | ring_read | H | read from byte ring |
| `0x20002ca4` | ring_write | H | write to byte ring |
| `0x20002d28` | sys_onIpc | H | IPC channel 0 handler: type 0/1 value stored at 0x20007954/0x20007958 |
| `0x20002d40` | sys_getWord | H | reads system word 0 or 1 |
| `0x20002d58` | sys_sendUsbState | H | ipc_send(0, 0, state, -) |
| `0x20002d6c` | sys_init | H | clears the words, registers channel 0 |
| `0x20002d94` | uac_i2sTxWord | H | next host-playback word for I2S TX; forces slot-0 marker in bit 0; zero word on underrun |
| `0x20002e14` | uac_i2sRxWord | H | slot pointer in the current IN packet for the next I2S RX word; counts words |
| `0x20002e84` | uac_requestRestart | H | I2S error callback: posts the audio restart task once |
| `0x20002ea0` | ipc_rxTask | H | M0 IPC thread (prio 65): reads the 8-byte header and calls the channel's handler; a message on a channel with no handler stops it for good |
| `0x20002f04` | ipc_registerChannel | H | (chan < 6, {fn, ctx}) into table 0x2000795c |
| `0x20002f3c` | ipc_init | H | locks 0x20007b94/0x2000798c, clears table, rx task prio 0x41 |
| `0x20002fe8` | uac_outEpEvent | H | EP 0x03 OUT completions: record length, callback, re-queue 224 B |
| `0x20003094` | uac_inEpEvent | H | EP 0x83 IN completions: start I2S after 4 packets, choose 160/192/224 B, request restart outside 1..447 words |
| `0x200031fc` | uac_classRequest | H | clock 0x10: GET CUR 48000, GET RANGE 48000..48000, CLOCK_VALID 1; event 0xe reset |
| `0x20003338` | uac_outPacketHook | H | audio object +0x68 hook, called per OUT completion: zero-length packet stops playback (+0x43 = 0xff, +0x74 bit 1 clear); otherwise once 4 packets are queued (+0x42 vs start +0x43) sets +0x74 bit 1 (playback on) and the read index +0x48 |
| `0x2000339c` | usbAudio_init | H | struct 0x20006af8: EPs 0x83/0x03, dTDs 0x20007ba0/0x20007ca0, buffers 0x200058c4/0x20005fc4, handlers, restart task |
| `0x200034a4` | usbAudio_start | H | primes 8 x 224 B dTDs on 0x03 and 0x83, zeroes the IN buffers, enables both endpoints |
| `0x2000371c` | usbAudio_stop | H | disables both endpoints, clears counters, calls the I2S stop callback |
| `0x20003780` | usbAudio_restartTask | H | waits for a restart request, then stop + start |
| `0x200037a8` | usbAudio_onSetInterface | H | if2 alt 1 -> start; if3 alt 0 -> stop |
| `0x20003928` | usbBulk_rearm | H | re-opens bulk IN 0x81 (wakes a blocked writer) |
| `0x20003a00` | usbEcom_readReq | H | ipc_send(2, 2, 4, {addr, len}), status busy |
| `0x20003a44` | usbEcom_writeReq | H | ipc_send(2, 3, 4, {addr, len}), status busy |
| `0x20003a88` | usbEcom_writeData | H | ipc_send(2, 4, len, data) |
| `0x20003ab8` | usbEcom_cmd | H | ipc_send(2, 1, 0) for wValue 0x01 |
| `0x20003ae8` | usbEcom_init | H | registers IPC channel 2 |
| `0x20003b10` | usbMidi_inTask | H | ring -> bulk IN 0x84 (<= 512 B) while the host is polling |
| `0x20003bb8` | usbMidi_hostWatch | H | every 10 ms checks the host polls 0x84 (NAK interrupt); drops the ring if not |
| `0x20003c34` | usbMidi_outEpEvent | H | EP 0x04 OUT complete -> wake OUT task; NAK -> prime 512 B |
| `0x20003c84` | usbMidi_inEpEvent | H | EP 0x84 complete/NAK: host-present flags, wake IN task |
| `0x20003d04` | usbMidi_onIpc | H | IPC channel 1 handler: 4-byte USB-MIDI packets (len %4 == 0, < 64) into the ring if a host is present |
| `0x20003db8` | usbMidi_outTask | H | EP 0x04 packets -> raw MIDI bytes -> ipc_send(1, 0, 4+n, {u32 TIMER1 count, bytes <= 64}) |
| `0x20003ed0` | usbMidi_init | H | state 0x200087c8 (0xbe4 B), EP handlers, channel 1, three tasks |
| `0x200041f8` | hidKbd_hostWatch | H | every 100 ms: drop queued reports if the host stopped polling 0x85 |
| `0x2000422c` | hidKbd_onIpc | H | IPC channel 4: up to 4 two-byte keyboard reports into ring 0x200093c0 |
| `0x2000428c` | hidKbd_classRequest | H | SET_IDLE, GET_DESCRIPTOR report (0x20005714, 37 B), GET_REPORT, interface 5 |
| `0x20004374` | hidKbd_epEvent | H | EP 0x85 poll: send next/last 2-byte report |
| `0x200043e0` | hidKbd_init | H | state 0x200093ac, task, class handler, EP 0x85, channel 4 |
| `0x20004458` | usbMidiPkt_byte | H | byte i of a USB-MIDI packet (table 0x2000573c) |
| `0x20004494` | usbMidiPkt_len | H | MIDI byte count from CIN (table 0x2000577c: CIN 5/15 -> 1, 6/12/13 -> 2, else 3) |
| `0x20004568` | i2s_start | H | I2S0 IRQ 28 on, run/unmute, clear lock |
| `0x200045c8` | i2s_stop | H | I2S0 IRQ off, stop/reset/mute |
| `0x200045f4` | i2s_init | H | pins P6_0/P3_1/P3_2/P6_2, DAI 0x7fb (32-bit, slave), DAO 0x87fb, TXMODE 6 (4-pin), rates 0 |
| `0x20004688` | i2s_setCallbacks | H | ctx 0x20009510 {ctx, -, tx, rx, error, locked, slot}; RX interrupt at depth 4 |
| `0x200046d4` | i2s0_isr | H | per RX word: lock on bit-0 marker, 8-slot counter, store RX word, push one TX word; error callback on lost marker or full TX FIFO |
| `0x200047d0` | main | H | IRQ priorities, RIT, IPC, channels 0/2, mailbox handshake, waits for system words 0 and 1, appUSB_init |
| `0x20004890` | nvic_enable | H | (irq, on) ISER/ICER |
| `0x200048d4` | rit_isr | H | clears RIT flag, calls the RTOS tick |
| `0x200048ec` | m0_ritInit | H | RIT compare 0x7f7, CTRL 0xf (int, clear on match, run in debug, enable), NVIC 11 |
| `0x20004924` | midi_timestamp | H | TIMER1 TC (0x40085008) |
| `0x200049e0` | m0_timerCount | H | (n): TIMERn TC via table 0x20005854; used only for TIMER1 (MIDI time stamps) |
| `0x200049f4` | m4core_isr | H | IRQ1: clears CREG M4TXEVENT, wakes mailbox reader/writer from the counters |
| `0x20004a94` | mbx_read | H | reads one fill from 0x2000c400, read++, DMB, SEV |
| `0x20004af8` | mbx_write | H | writes <=512 B fills to 0x2000c000, written++, DMB, SEV |
| `0x20004b84` | mbx_init | H | clears 0x2000c400 (M0-up handshake), sets mailbox pointers, enables IRQ1 |
| `0x20004bf8` | udiv32 | H | software unsigned divide (M0 has no divider), used by sleep_us |
| `0x20004d14` | irq_save | H | MRS PRIMASK, CPSID i; returns 1 if interrupts were enabled |
| `0x20004d20` | irq_restore | H | CPSIE i when the argument is non-zero |
| `0x20004d40` | mutex_lock | H | recursive, no timeout |
| `0x20004df4` | mutex_unlock | H | hands over to a waiter |
| `0x20004e74` | sem_init_raw | H | {count, max} |
| `0x20004e88` | sem_wait_raw | H | no timeout; -1 from interrupt context |
| `0x20004ee4` | sem_post_raw | H | wake first waiter or count up |
| `0x20004f54` | rtos_tick | H | M0 RTOS tick (from rit_isr every 10 us): masks interrupts, bumps the 64-bit tick 0x20006800, reads 0xe0001004 into the cycle snapshot/sum 0x20006808/0x20006810, walks every thread on the list 0x2000686c (link +0x2c) and wakes those sleeping (+0xc = -2) whose ... |
| `0x20005148` | thread_start | H | marks a created thread ready, PendSV |
| `0x20005214` | usbDeviceDescriptor | H | VID 0x0e41 PID 0x4248 bcdDevice 2.00, IAD class, EP0 64 |
| `0x20005234` | usbConfigFS | H | full-speed config: vendor bulk only, 64 B |
| `0x20005258` | usbConfigHS | H | high-speed config, 304 B, 6 interfaces (vendor, UAC2 AC/AS out/AS in, MIDI, HID keyboard) |
| `0x20005388` | usbStrings | H | LINE 6 / HELIX / serial / Msg Pipe / Audio / HELIX Audio / HELIX MIDI / Empty |
| `0x20005714` | hidReportDescriptor | H | keyboard: 8 modifier bits + 1 key byte |
| `0x200058c4` | uacInBuffers | H | 8 x 224 B capture packets (Floor -> host) |
| `0x20005fc4` | uacOutBuffers | H | 8 x 224 B playback packets (host -> Floor) |
| `0x20006800` | m0_tick64 | H | M0 RTOS 64-bit tick (RIT); 0x20006808 CYCCNT snapshot, 0x20006810 sum (no CYCCNT on the M0) |
| `0x20006af8` | g_uac | H | M0 USB-audio object: +0x30/+0x38 descriptor rings, +0x44 IN index, +0x50 u64 I2S words received, +0x58 u64 words sent to USB, +0x70 I2S started, +0x78 restart sem, +0x80 restart pending, +0x81 streaming |
| `0x20009510` | g_m0I2s | H | I2S driver state: +0 callback ctx (the UAC object), +8 tx word cb, +0xc rx slot cb, +0x10 error cb, +0x14 locked, +0x18 slot counter |
| `0x20009530` | m0_timerCallbacks | H | M0 TIMER0..3 callback table; no code found that fills it or enables the M0's timer interrupts |
| `0x2000c000` | mbx_m0ToM4 | H | {u32 written, u32 read, u32 len, u8 data\[512\]} |
| `0x2000c400` | mbx_m4ToM0 | H | same layout |
| `0x2810f604` | ipc_sendSys | H | M4 ipc_send(0, type, value): type 0 serial, type 1 ready |
| `0x2810fbf0` | midiUsb_onIpc | H | M4 channel-1 receiver: parses the M0's raw MIDI bytes, stamps time, calls the USB rx callback |
| `0x2810ff70` | midiUsb_init | H | M4: MIDI parser state, registers channel 1 (0x2810fbf0) |
| `0x28110a4c` | hidKbd_send | H | M4: ipc_send(4, 0, 2*n, reports), n <= 4 |
