# Address index: Kernel and RTOS

Every **high-confidence** address found for this part of firmware 3.80.0 ([kernel.md](../kernel.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100000e4` | reset | H | VTOR 0x10000000, FPU on, MSP 0x100011e0, zeroes .bss 0x10080280..0x10086a30 and SDRAM .bss 0x28156d20..0x285a3210, then enters the kernel with (stack 0x10086a30, 0x2000, 204 MHz) |
| `0x100001bc` | defaultHandler | H | bkpt; b . for NMI, SVC, DebugMon and all unused IRQs |
| `0x100001c0` | hardFault | H | (see the note) |
| `0x100024b4` | clk_readCoreHz | H | core Hz = 12 MHz x (PLL1 MSEL+1) / 2 from CGU 0x40050044 -> 0x10080280 |
| `0x100024fc` | irq_m0app | H | IRQ1, M0 doorbell: clears the event; posts 0x1008028c (IPC receive task 4) when the M0 -> M4 mailbox holds a message, 0x1008029c (waiting sender) when the M4 -> M0 mailbox was read; stops the M4 if a read counter is ahead of its written counter |
| `0x10002edc` | spiComm_buildTxFrame | H | 1 KB frame {0xfacef00d, seq<<24/chan<<16/words, payload, 0xd00fecaf at end} |
| `0x100030dc` | spiComm_init | H | frame size 0x400; registers rx 0x10002c7c and tx builder 0x10002edc with the SPI driver |
| `0x100031f4` | spiComm_start | H | writes empty frames (0xfacef00d / 0xd00fecaf) into both tx blocks, starts the link (0x100060d0) |
| `0x10003264` | irq_lcd | H | IRQ7: LCD frame swap, posts 0x10080590 |
| `0x10003bfc` | uart_write | H | (port 0..3, buf, n): writes 16-byte bursts to THR (table 0x1000c020: USART0, UART1, USART2, USART3) after each transmit-empty semaphore |
| `0x10003de8` | ssp_open | H | (handle, cfg): handle 0 SSP0 0x40083000, 1 SSP1 0x400c5000; cfg {u16 bits, u8, u8, u32 MHz} |
| `0x10004a94` | irq_sdio | H | IRQ6: eMMC interrupt, posts 0x1008070c / 0x10080714 |
| `0x100053e8` | irq_gpdma | H | IRQ2: clears channel status, calls per-channel callback table 0x10081b44 (args 0x10081b64) with PRIMASK set |
| `0x10005d50` | spiLink_dmaDone | H | SSP DMA completion callback: posts ctx+0x44 (wakes task 10/11) |
| `0x10005d58` | dspSpiLink_task | H | tasks 10 / 11 (prio 70): per completed 1 KB block flips the buffer index, runs the receive handler (ctx+0x1c) on the block just received and the transmit builder (ctx+0x24) on the next transmit block, then queues the next pair |
| `0x10005e68` | dspSpiLink_open | H | (link 0/1): pins, SSP0 (link 0) or SSP1 (link 1) 16-bit 20 MHz, two mutexes, 500 us settle |
| `0x100060d0` | dspSpiLink_start | H | creates the link task (prio 70, stack ctx+4, 0x800), sem ctx+0x44, DMA-done callback 0x10005d50, queues the first rx/tx blocks |
| `0x10006150` | dspSpiLink_stop | H | clears run flag, joins and reaps the link task |
| `0x10006178` | dspSpiLink_txBlock | H | (link, i) -> ctx+0x34 + i*0x400 |
| `0x10006190` | dspSpiLink_setRxHandler | H | (link, fn, arg) -> ctx+0x1c/+0x20 under mutex ctx+0x10 |
| `0x100061c4` | dspSpiLink_setTxBuilder | H | (link, fn, arg) -> ctx+0x24/+0x28 under mutex ctx+0x10 |
| `0x10009934` | timer_startPeriodic | H | (ms, n): NVIC on, PR = 204*ms-1, MR0 = 999 -> one interrupt every ms milliseconds |
| `0x100099a8` | timer_initFreeRun | H | (prescale, n): reset, PR = prescale-1, TC = 0, MCR = 0; used once for TIMER1 (204 -> 1 MHz) |
| `0x100099dc` | timer_run | H | (n): TCR = 1 |
| `0x100099f8` | timer_reset | H | (n): TCR = 3 (stop + reset) |
| `0x10009a14` | irq_timer0 | H | IRQ12-15 share the shape (0x10009a3c/64/8c): clear IR, call table 0x100855fc\[n\](0x100890fc\[n\], 0x1008560c\[n\]) |
| `0x10009a64` | irq_timer2 | H | IRQ14: writes IR = 4 (the MR2 flag, not MR0) and calls callback slot 2 if set; no code found that starts TIMER2 |
| `0x10009a8c` | irq_timer3 | H | IRQ15: writes IR = 8 and calls callback slot 3 if set; no code found that starts TIMER3 |
| `0x10009ab4` | timer_setCallback | H | (cb, arg, n): hardware timer callback slot |
| `0x10009ae4` | softTimer_task | H | task 23, prio 16: each TIMER0 post advances manager 0x10085e24 by 1 ms and fires due timers |
| `0x10009b60` | timers_init | H | TIMER0 1 ms with callback 0x10009b10 (posts 0x1008561c), TIMER1 free-running at 1 MHz |
| `0x10009b9c` | softTimer_add | H | (timer, ms, cb, arg): creates and starts a timer on manager 0x10085e24; callers found 0x100072e8 and 0x1000764e (L6 Link) |
| `0x10009bcc` | micros | H | TIMER1 counter, 1 us, 32-bit free-running (veneer 0x28156d10) |
| `0x1000a13c` | ecomDrv_task | H | task 16: runs the queued read (0x1000b6dc) or write (0x1000b6ec); polls every 5 ms for 10 rounds after a request, otherwise every 500 ms |
| `0x1000a3ec` | ecomDrv_init | H | GPIO5\[4\]/GPIO5\[3\] (pads P2_4/P2_3) bit-banged I2C, backing stream at +0x14, mutex 0x10085e7c, task 16 (prio 3) |
| `0x1000a48c` | ecomDrv_reset | H | clears state, rewinds the stream, resets the bus state (0x1000b534) |
| `0x1000a4f0` | ecomDrv_read | H | (addr16, len <= 8): queues a read, status 0xff (busy); len > 8 -> status 0xaa |
| `0x1000a548` | ecomDrv_write | H | (addr16, data, len <= 8): copies data to 0x100861c4, queues a write, status 0xff |
| `0x1000a5ac` | ecomDrv_status | H | status byte: 0xff busy, 0xaa error, else done (read: byte count) |
| `0x1000a5b8` | ecomDrv_getData | H | (dst, n <= 8): copies the read data from 0x100861c4 |
| `0x1000b6fc` | ecomI2c_readByte | H | (nack): reads 8 bits MSB first, then ACK or NACK |
| `0x1000b80c` | ecomI2c_writeByte | H | MSB first, half bit sleep(2) (one 10 us tick or more), returns 1 on ACK |
| `0x1000b8a0` | ecomI2c_start | H | start condition then sends the address byte (0x1000b80c), returns ack |
| `0x1000b908` | ecomI2c_stop | H | stop condition |
| `0x1000b994` | ecomI2c_readBlock | H | reads up to 8 bytes per transaction without crossing an 8-byte boundary; address byte 0xB1 / page bits; address wraps at 64 |
| `0x1000c460` | timer_regTable | H | TIMER0..3, 0x1c B each: IR, TCR, TC, PR, MCR, MR0 addresses + IRQ number (12..15) |
| `0x10086200` | os_tick64 | H | 64-bit 10 us tick count |
| `0x10086208` | os_cycSnapshot | H | last DWT CYCCNT read by the tick; on the unit 0x40000000 = frozen counter |
| `0x10086210` | os_cycSum64 | H | sum of CYCCNT deltas per tick; stuck at 0x40000000 on the unit (TRCENA off) |
| `0x10086268` | os_idleTcb | H | -> TCB 40 (0x10086a00) |
| `0x1008626c` | os_runList | H | head of the priority-sorted list of all used TCBs (next at +0x2C) |
| `0x10086270` | os_taskCount | H | used TCBs: 37 on the unit (3 free of 40) |
| `0x10086274` | os_currentIdx | H | index of the running task (40 = idle) |
| `0x10088a30` | os_entry | H | fills the first stack with 0xff, PendSV priority 0xFF (SHPR3), PSP, os_init(boot 0x2811525d), CONTROL=2, starts task 0 |
| `0x10088ab0` | os_pendSV | H | context switch: r4-r11 (+s16-s31 if FP used) on PSP, SP to TCB+0, picks next via 0x10089644 |
| `0x10088b1a` | os_idle | H | idle task body: b . (no WFI) |
| `0x10088b34` | os_resetContext | H | rebuilds a TCB's initial frame (entry, arg) without touching prio/stack |
| `0x10088b8c` | os_initTcb | H | (tcb, entry, exitLR 0x10088c1d, prio, stack, size, arg): guard 0xdeadbeef at base, initial frame, flags used |
| `0x10088c1c` | os_taskExit | H | where every task's entry returns: clears READY, sets exited, wakes the tasks joined on it, pends PendSV |
| `0x10088c80` | os_setUserWord | H | (id, value) -> TCB+0x28 (veneer 0x28156c48) |
| `0x10088c98` | os_getUserWord | H | (id) -> TCB+0x28, 0 if id > 39 (veneer 0x28156808) |
| `0x10088d38` | os_taskReap | H | (id): frees an exited TCB (flags 5 -> 0); -1 otherwise |
| `0x10088d80` | os_taskSetEntry | H | (id, entry, arg): -1 if READY, else rebuilds the start frame and clears exited; Thread objects use it before start (veneer 0x28156790) |
| `0x10088de0` | os_tickLo | H | low word of the 10 us tick (veneer 0x28156c78) |
| `0x10088dec` | os_uptimeUs | H | 64-bit tick*10 = microseconds (veneer 0x28156988) |
| `0x10088e0c` | os_taskJoin | H | (id): waits (untimed) until the task exits; -1 if already exited; 0 in an ISR or for self |
| `0x10088e94` | os_currentId | H | current task index, -1 in an ISR (veneer 0x28156a68) |
| `0x10088ec0` | os_init | H | tick=0, idle task (TCB 40, stack 0x10086218 0x50 B, prio 0), boot task TCB 0 prio 1, SysTick set up and enabled |
| `0x10088fb8` | os_sysTickSetup | H | (MHz, 10): SysTick LOAD = MHz x 10 - 1 on the core clock (10 us tick), TICKINT; sets DWT CYCCNTENA (no write to DEMCR.TRCENA found) |
| `0x10088fd8` | os_sysTickStart | H | SysTick ENABLE |
| `0x1008910c` | mutex_init | H | PODPlay Mutex.c init -> os_mutexInit (veneer 0x28156cc8) |
| `0x10089148` | mutex_lock | H | PODPlay Mutex.c lock: os_mutexLock; on error logs -38 (file Mutex.c, line 20) via 0x28109a84 and returns without the lock (veneer 0x281567e0) |
| `0x10089168` | mutex_unlock | H | PODPlay Mutex.c unlock (veneer 0x281569f8) |
| `0x10089174` | os_semCreate | H | (sem, init, max) -> os_semInit (veneer 0x28156750) |
| `0x10089188` | os_atomicInc | H | ++*p under PRIMASK, returns new value |
| `0x100891a0` | os_atomicDec | H | --*p under PRIMASK, returns new value |
| `0x100891b8` | os_irqSave | H | PRIMASK set, returns 1 if interrupts were on (veneer 0x28156b00) |
| `0x100891c8` | os_irqRestore | H | cpsie i if arg != 0 (veneer 0x28156958) |
| `0x100891d0` | os_inIsr | H | clz(CONTROL) >> 5: true only while CONTROL is 0, so a handler that has used the FPU (FPCA = 1) counts as a task |
| `0x100891dc` | os_mutexInit | H | {owner 0, count 0} |
| `0x10089258` | os_mutexTryLock | H | takes it if free or own (count+1), else -1; ISR -> -1 (veneer 0x28156c90) |
| `0x1008931c` | os_semInit | H | (sem, max, init): max 0 means 0xfffffffe; count = min(init, max) |
| `0x100893ec` | os_semCount | H | returns the count (veneer 0x28156b08) |
| `0x10089400` | os_condInit | H | returns 0 (cond holds no state; its address is the key) (veneer 0x28156a30) |
| `0x100894d4` | os_condBroadcast | H | wakes every task waiting on cond; PendSV if any; ISR-safe (veneer 0x28156b20) |
| `0x10089520` | os_sysTick | H | cycle model on the unit state: 405-487 cycles a tick (20-24% of 2,040), 450-530 with wake-ups; CYCCNT sum = elapsed cycles, not busy time |
| `0x100895b8` | os_buildRunList | H | links every used TCB via +0x2C sorted by +0x1C descending, ties by TCB index; head 0x1008626c, count 0x10086270 |
| `0x10089644` | os_pickNext | H | halts if the outgoing task's guard 0xdeadbeef is gone; runs the first READY task of the run list, else idle (40) |
| `0x100896a8` | os_runListHead | H | returns *0x1008626c |
| `0x100896b4` | os_currentTcb | H | pointer to the current TCB |
| `0x100896cc` | os_taskStart | H | (id): sets READY if used and not exited, PendSV; no ISR check, PRIMASK only (veneer 0x28156ac8) |
| `0x1008971c` | os_sleepUs | H | sleeps ceil(us / 10) ticks (at least 1) from now; task only (it has no interrupt check); the scan task's sleep(10000) is 10 ms (veneer 0x28156af0) |
| `0x1008977c` | os_taskIsExited | H | (id) -> flags bit 2 |
| `0x28082654` | l6Link_timeoutTimer | H | the only software timer found: 2000 ms, callback 0x100072bc (stops itself, calls the L6 Link client callback +0x140 with an empty message) |
| `0x2809c2cc` | hotkey_task | H | task 21: ring records -> HID reports {modifier byte, usage = table 0x2809c5f0\[key\] = key+3} via 0x281109fc / 0x28110a4c |
| `0x2809c3f4` | hidKbd_init | H | ring 0x2819546c (10-byte records, 0x190 B), sem 0x28195464, creates task 21 (prio 15), mutex 0x2819561c |
| `0x2809c490` | hidKbd_start | H | sets run flag +0x210, starts task 21 |
| `0x2809c4d8` | hotkey_queuePress | H | (key 0..99, 8 modifier flags; 0 = no key, above 99 returns 1): queues a 10-byte record {0, key, flags} into ring 0x2819546c (object 0x28195250) and wakes task 21; a full ring drops the key |
| `0x2809c5f0` | hidKbd_usageTable | H | 100 bytes: 0, then HID usages 0x04..0x66 for keys 1..99 |
| `0x2809c660` | midiClkIn_drain | H | task 32: 8-byte events {port, kind 0..3, -, -, u32 time} -> 0x2811193c / 0x281119b4 / 0x281119f0(time) / 0x28111978 on clock-in instance +0x24 (port 0) or +0x24c (port 1) |
| `0x2809c730` | midiClk_timeoutTask | H | every 500 ms sends event 9 (uptime us) to every tracker (0x281118e8) |
| `0x2809c788` | midiClk_notifyTask | H | ring 0x28196a18 (12-B {port, -, event{kind, -, value}}): tracker kind 0/2 -> list 0, 1 -> list 1, 3 -> list 2, 4 -> list 3 with tenths/10 as float |
| `0x2809cc8c` | midiClkSend_task | H | F8 to USB (+0x290) / DIN (+0x291) every period; skips missed ticks; os_sleepUs(due-now); sem wait when both off |
| `0x280a1c4c` | cc_fireHotkey | H | (cc, slot, pressed): key +0x90, three modifier picks +0x8d..+0x8f -> 0x2809c4d8; release 0x2809c580 (EXP toe slot releases at once) |
| `0x280dd590` | tempoLed_task | H | task 29: every 1 ms, while the app is ready, flash flag 0x281b9b40 is set and FS12's function type is 1, switches ring 11 lit / off every half beat (period in ms at 0x281b9b3c); ring off while overlay 1 or 2 shows |
| `0x280e93fc` | workerPool_start | H | (pool): semaphore +0x18 (up to 60 jobs), creates task 0x280e9888 with priority +0x2C, stack +0x24 / +0x28, id +0x3C, name +0x40; pools Requests 0x281c5674 (24), Notifications 0x281c5620 (24), Event Dispatcher 0x281c3b08 (61) |
| `0x280f7e30` | thread_create | H | PODPlay Thread.h: creates the task with entry 0 and params {prio, stack, size}, user word = &id |
| `0x280f7ed4` | thread_start | H | sets entry 0x280f7d64 (trampoline, arg = Thread) and starts the task |
| `0x280f8004` | evq_dispatch | H | app event queue dispatcher (task 30): queue item type 1 returns -17, types 0 and 2 go to every listener in order; evq_post always queues type 2 with the event kind 0..5 in the payload |
| `0x280f8120` | bus_init | H | event bus 0x281db354: stack arena 0x281d8b28 (0x2800, pool 0x281db348), task stack 0x1400 prio 0x3D; event arena 0x281d5728 (0x3400), heap 0x281d56fc (+0x14 size, +0x18 buffer, +0x1C carved), pool 0x281d571c |
| `0x280f823c` | evq_subscribe | H | (fn, ctx): adds a listener; fn(ctx, payload) runs in task 30 for every posted event (event kinds 0..5) |
| `0x281090d0` | softTimer_advance | H | (mgr, delta64): now += delta, fires due timers, all under the manager mutex (+0x1C) |
| `0x2810910c` | softTimer_create | H | (timer, mgr, cb, arg...): init fields, link |
| `0x2810916c` | softTimer_stop | H | unlinks a timer |
| `0x281091a4` | softTimer_start | H | (timer, interval64): links into the manager's active list |
| `0x2810923c` | taskMgr_init | H | (mgr): sem +0xc, mutex +4, job list +0x1c; only caller found the message layer set-up 0x2810be98 (one TaskManager, 0x282006f4) |
| `0x2810925c` | taskMgr_run | H | waits the manager sem, then runs every queued job's fn with the manager mutex held |
| `0x281092a4` | taskMgr_jobInit | H | (job, mgr, fn): callers MsgRouter 0x2810a1c8 and msgStreamPort_init 0x2810b7f4 only |
| `0x281092e8` | taskMgr_schedule | H | PODPlay TaskManager: queue a job {link,link,mgr,fn} once, under PRIMASK, and post the manager sem; ISR-safe |
| `0x28109340` | log_task | H | task 1: waits 0x281ffe40, sends the log ring in pieces of up to 128 bytes on USART2 (0x10003bfc, port 2); after a full ring sends a short marker line and empties the ring |
| `0x28109430` | log_printf | H | %02d/+task id + text (<=0x80) into 0x281ffdc0 when 0x281fdd99 set; len 0x28200054, pending flag 0x28200058; also queued to a ring 0x281ffda0 |
| `0x2810952c` | log_init | H | opens USART2 at 115200, sets up the 8 KB ring 0x281ffda0 on 0x281fdd9c and sem 0x281ffe40, creates and starts task 1 (prio 65, stack 0x281ffe50, 0x200), sets 0x281fdd99 = 1; called early by app_main |
| `0x28109a84` | log_error | H | (code, file, line): maps the error code to a text (jump table) and prints it through log_printf; returns the code |
| `0x28109d2c` | app_hardFault | H | copies the 8 stacked words (r0-r3, r12, lr, pc, xPSR) to a 32-byte local on the MSP, then b . forever; no log, no reset |
| `0x2810be48` | msgLayer_task | H | task 8, prio 60: starts task 9 then runs TaskManager 0x282006f4 forever |
| `0x2810be78` | msgLayer_tick | H | task 9, prio 30: every 200 ms 0x2810a544(0x28200280, 200) |
| `0x2810c010` | sysEcom_init | H | calls ecomDrv_init, sets 0x28201adc = 1 on success |
| `0x2810f778` | ecomUsb_task | H | task 5: runs the ECOM requests queued by the channel-2 handler 0x2810f6f0 with the ECOM driver and answers the M0 on channel 2 |
| `0x281107a8` | usbMsgChannel_task | H | task 12: drains outgoing editor messages (0x28109e24) into bulkUsb_send (IPC channel 3), then runs the completion callbacks; waits while the host does not read 0x81 |
| `0x281118e8` | clkIn_broadcastTime | H | sends event 9 {time} to every listener of the clock-in registry 0x282c5420 (when both enable bytes set) |
| `0x2811525c` | app_main | H | boot task entry (slot 0, prio 1): start-up steps, panel and partition checks, power-on mode dispatch (0x28115a74), the app; then sleeps 1 s at a time forever; also looks up the boot pictures by name |
| `0x28115a74` | boot_modeDispatch | H | after the boot-failure test: mode 1 runs 0x2807fec4, 2 0x28080614, 4 0x2810d388, 6 0x2810ef38, any other mode app_boot 0x2811431c; main then sleeps for good |
| `0x28195250` | g_hidKbd | H | +0 init flag, +0x20c task id, +0x210 run flag, +0x214 sem, +0x21c record ring, +0x3cc mutex (0x2819561c) |
| `0x281db354` | g_eventContainer | H | helix-common hd_container: +8 init flag, +9 started, +0xc dispatch queue, +0x40 allocator |
| `0x281fdd99` | g_logEnabled | H | u8 log gate, 1 after log_init |
| `0x281ffda0` | g_logRing | H | header (0x20 bytes) of the 8 KB log byte ring 0x281fdd9c..0x281ffd9c: positions; ring-full flag 0x281ffd9c, run flag 0x281ffe4c, task id 0x281ffe48 |
| `0x282006f4` | g_msgTaskManager | H | the only TaskManager; run by task 8; router 0x282002c8 and every MsgStreamPort queue jobs on it |
