# Address index: Kernel and RTOS

Every **high-confidence** address found for this part of firmware 3.80.0 ([kernel.md](../kernel.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100000e4` | reset | H | VTOR=0x10000000, FPU on (CPACR), MSP 0x100011e0, zero .bss 0x10080280..0x10086a30 and SDRAM .bss 0x28156d20..0x285a3210, jump to the kernel with (stack 0x10086a30 ... |
| `0x100001bc` | defaultHandler | H | bkpt; b . for NMI, SVC, DebugMon and all unused IRQs |
| `0x100024fc` | irq_m0app | H | IRQ1, doorbell from the M0 core: clears the event, posts 0x1008028c (IPC rx task) / 0x1008029c; bad ring indexes -> halt |
| `0x10003264` | irq_lcd | H | IRQ7: LCD frame swap, posts 0x10080590 |
| `0x10004a94` | irq_sdio | H | IRQ6: eMMC interrupt, posts 0x1008070c / 0x10080714 |
| `0x100053e8` | irq_gpdma | H | IRQ2: clears channel status, calls per-channel callback table 0x10081b44 (args 0x10081b64) with PRIMASK set |
| `0x10009934` | timer_startPeriodic | H | (ms, n): NVIC on, PR = 204*ms-1, MR0 = 999 -> one interrupt every ms milliseconds |
| `0x10009a14` | irq_timer0 | H | IRQ12-15 share the shape (0x10009a3c/64/8c): clear IR, call table 0x100855fc\[n\](0x100890fc\[n\], 0x1008560c\[n\]) |
| `0x10009ab4` | timer_setCallback | H | (cb, arg, n): hardware timer callback slot |
| `0x10009ae4` | softTimer_task | H | task 23, prio 16: each TIMER0 post advances manager 0x10085e24 by 1 ms and fires due timers |
| `0x10009b60` | timers_init | H | TIMER0 1 ms with callback 0x10009b10 (posts 0x1008561c), TIMER1 free-running at 1 MHz |
| `0x10009bcc` | micros | H | TIMER1 counter, 1 us, 32-bit free-running (veneer 0x28156d10) |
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
| `0x10088c1c` | os_taskExit | H | (see the note) |
| `0x10088c80` | os_setUserWord | H | (id, value) -> TCB+0x28 (veneer 0x28156c48) |
| `0x10088c98` | os_getUserWord | H | (id) -> TCB+0x28, 0 if id > 39 (veneer 0x28156808) |
| `0x10088d38` | os_taskReap | H | (id): frees an exited TCB (flags 5 -> 0); -1 otherwise |
| `0x10088d80` | os_taskSetEntry | H | (id, entry, arg): -1 if READY, else rebuilds the start frame and clears exited; Thread objects use it before start (veneer 0x28156790) |
| `0x10088de0` | os_tickLo | H | low word of the 10 us tick (veneer 0x28156c78) |
| `0x10088dec` | os_uptimeUs | H | 64-bit tick*10 = microseconds (veneer 0x28156988) |
| `0x10088e0c` | os_taskJoin | H | (id): waits (untimed) until the task exits; -1 if already exited; 0 in an ISR or for self |
| `0x10088e94` | os_currentId | H | current task index, -1 in an ISR (veneer 0x28156a68) |
| `0x10088ec0` | os_init | H | tick=0, idle task (TCB 40, stack 0x10086218 0x50 B, prio 0), boot task TCB 0 prio 1, SysTick set up and enabled |
| `0x10088fb8` | os_sysTickSetup | H | (MHz, 10): SysTick LOAD = MHz*10-1 on the core clock (10 us tick), TICKINT; DWT CYCCNTENA (DEMCR.TRCENA never set) |
| `0x10088fd8` | os_sysTickStart | H | SysTick ENABLE |
| `0x1008910c` | mutex_init | H | PODPlay Mutex.c init -> os_mutexInit (veneer 0x28156cc8) |
| `0x10089148` | mutex_lock | H | PODPlay Mutex.c lock: os_mutexLock; on error logs -38 (file Mutex.c, line 20) via 0x28109a84 and returns without the lock (veneer 0x281567e0) |
| `0x10089168` | mutex_unlock | H | PODPlay Mutex.c unlock (veneer 0x281569f8) |
| `0x10089174` | os_semCreate | H | (sem, init, max) -> os_semInit (veneer 0x28156750) |
| `0x10089188` | os_atomicInc | H | ++*p under PRIMASK, returns new value |
| `0x100891a0` | os_atomicDec | H | --*p under PRIMASK, returns new value |
| `0x100891b8` | os_irqSave | H | PRIMASK set, returns 1 if interrupts were on (veneer 0x28156b00) |
| `0x100891c8` | os_irqRestore | H | cpsie i if arg != 0 (veneer 0x28156958) |
| `0x100891dc` | os_mutexInit | H | {owner 0, count 0} |
| `0x10089258` | os_mutexTryLock | H | takes it if free or own (count+1), else -1; ISR -> -1 (veneer 0x28156c90) |
| `0x1008931c` | os_semInit | H | (sem, max, init): max 0 means 0xfffffffe; count = min(init, max) |
| `0x100893ec` | os_semCount | H | returns the count (veneer 0x28156b08) |
| `0x10089400` | os_condInit | H | returns 0 (cond holds no state; its address is the key) (veneer 0x28156a30) |
| `0x100894d4` | os_condBroadcast | H | wakes every task waiting on cond; PendSV if any; ISR-safe (veneer 0x28156b20) |
| `0x10089520` | os_sysTick | H | tick+1 (64-bit 0x10086200), adds CYCCNT delta to 0x10086210, wakes every sleeper whose wake tick passed, PendSV if any; ~242 instructions a tick on the unit's state |
| `0x100895b8` | os_buildRunList | H | links every used TCB via +0x2C sorted by +0x1C descending, ties by TCB index; head 0x1008626c, count 0x10086270 |
| `0x10089644` | os_pickNext | H | halts if the outgoing task's guard 0xdeadbeef is gone; runs the first READY task of the run list, else idle (40) |
| `0x100896a8` | os_runListHead | H | returns *0x1008626c |
| `0x100896b4` | os_currentTcb | H | pointer to the current TCB |
| `0x100896cc` | os_taskStart | H | (id): sets READY if used and not exited, PendSV; no ISR check, PRIMASK only (veneer 0x28156ac8) |
| `0x1008971c` | os_sleepUs | H | sleep ceil(us/10) ticks (min 1) from now; no ISR check (would sleep the interrupted task); scan task sleep(10000) = 10 ms; boot task sleep(1000000) seen ~0.75 s from ... |
| `0x1008977c` | os_taskIsExited | H | (id) -> flags bit 2 |
| `0x2809cc8c` | midiClkSend_task | H | task 35, prio 66: MIDI clock out (sem 0x28196dbc, micros, sleep) |
| `0x280e93fc` | workerPool_start | H | (pool): sem +0x18 (max 60), creates task 0x280e9888 with prio +0x2C, stack +0x24/+0x28, id at +0x3C, name at +0x40; pools Requests 0x281c5674 (24), Notifications ... |
| `0x280f7e30` | thread_create | H | PODPlay Thread.h: creates the task with entry 0 and params {prio, stack, size}, user word = &id |
| `0x280f7ed4` | thread_start | H | sets entry 0x280f7d64 (trampoline, arg = Thread) and starts the task |
| `0x281090d0` | softTimer_advance | H | (mgr, delta64): now += delta, fires due timers, all under the manager mutex (+0x1C) |
| `0x2810910c` | softTimer_create | H | (timer, mgr, cb, arg...): init fields, link |
| `0x2810916c` | softTimer_stop | H | unlinks a timer |
| `0x281091a4` | softTimer_start | H | (timer, interval64): links into the manager's active list |
| `0x2810923c` | taskMgr_init | H | sem (+0xC), mutex (+4), job list (+0x1C) |
| `0x2810925c` | taskMgr_run | H | waits the manager sem, then runs every queued job's fn with the manager mutex held |
| `0x281092e8` | taskMgr_schedule | H | PODPlay TaskManager: queue a job {link,link,mgr,fn} once, under PRIMASK, and post the manager sem; ISR-safe |
| `0x2810be48` | msgLayer_task | H | task 8, prio 60: starts task 9 then runs TaskManager 0x282006f4 forever |
| `0x2810be78` | msgLayer_tick | H | task 9, prio 30: every 200 ms 0x2810a544(0x28200280, 200) |
| `0x2811525c` | app_main | H | main, run as task 0 (prio 1, 8 KB SRAM stack), argv = 0x1008025c: argv\[1\]\[0\] == 2 -> full SD/MMC init; boot order: panel MCU update, header check 0x28115658 ... |
