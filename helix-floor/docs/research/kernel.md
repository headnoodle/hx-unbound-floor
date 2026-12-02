# Kernel: tasks, scheduling, locks, timers, interrupts

The main program (Entry 0) of firmware 3.80.0 runs on a small RTOS of its own in segment 1 (code
`0x10088a30..0x10089a38`), with a thin library layer on top (the firmware's file names call it PODPlay: `Mutex.c`,
`TaskManager.c`, `Thread.h`). This note is for feature authors: the tick, how the scheduler picks a task, the task
list, the locks and how to wait, timers and deferred work, the interrupts, what may be called from where, and where a
feature's own code should run. Code is Thumb, so code addresses are even; add 1 to call one. The app (in SDRAM) calls
the kernel through veneers at `0x281567xx..0x28156dxx`; the main ones are given in brackets. Priorities are decimal
here (other notes give some in hex: `0x14` = 20). The RAM the kernel and the stacks use is in [memory.md](memory.md);
the M0 core's own RTOS is in [m0_usb.md](m0_usb.md).

## At a glance

```mermaid
flowchart TD
    st["SysTick every 10 us<br/>tick ISR 0x10089520"] -->|"wakes sleepers whose time is up"| pend["PendSV 0x10088ab0<br/>(lowest exception priority)"]
    isr["device ISRs<br/>(USART, M0 doorbell, LCD, SDIO, TIMER0)"] -->|"semaphore post"| pend
    tsk["a task posts, unlocks,<br/>broadcasts or starts a task"] --> pend
    pend --> pick["pick 0x10089644: first READY task<br/>in the priority-sorted run list"]
    pick --> run["run it until it blocks<br/>or something more urgent wakes"]
    pick -->|"nothing ready"| idle["idle task 40<br/>(spins, no WFI)"]
```

## Key facts

### The kernel

- **Privileged, no SVC.** [verified offline] Tasks run in Thread mode on the process stack, interrupt handlers on
  the main stack (`0x100001e0..0x100011e0`, 4 KB). Nothing calls SVC: every task runs privileged. Critical sections
  set PRIMASK: `0x100891b8` disables and returns whether interrupts were on [`0x28156b00`], `0x100891c8` restores
  [`0x28156958`]. BASEPRI is not used.
- **Context switch.** [verified offline] PendSV `0x10088ab0` saves r4-r11 (and s16-s31 when the task has used the
  FPU, lazy stacking) on the task's stack, stores the stack pointer in the task record and calls `0x10089644` to pick
  the next task. Each task's stack has a guard word `0xdeadbeef` at its base; the switch checks the outgoing task's
  guard and stops the M4 (interrupts off, breakpoint) if it is not intact.
- **State.** [verified offline, verified on a unit: bank-1 read] 64-bit tick `0x10086200`; idle task record pointer
  `0x10086268`; run-list head `0x1008626c`; used task count `0x10086270`; current task index `0x10086274`; task
  records `0x10086280` (41 records of 0x30 bytes: slots 0..39 and the idle task as 40).
- **Task record.** [verified offline] +0 saved stack pointer, +4 stack top, +8 stack base (the guard word),
  +0xC the object waited on (mutex, semaphore, condition, or a task record for a join; -2 while sleeping, 0 when
  none), +0x10 id, +0x14 flags (bit 0 used, bit 1 READY, bit 2 exited), +0x18 priority, +0x1C the priority the run
  list is sorted by, +0x20 entry, +0x24 wake tick, +0x28 user word, +0x2C next in the run list.

### The tick: 10 microseconds

- **10 us.** [verified offline] The reset code passes the core clock in MHz (204) to the kernel, which sets SysTick's
  reload to 204 x 10 - 1 on the core clock (`0x10088fb8`): one tick every 10 us at 204 MHz. [verified on a unit] The
  boot task sleeps one second at a time; its wake tick was 75,258 ticks ahead in a bank-1 read, which fits 100,000
  ticks a second and not 1,000. (The front-panel MCU's RTOS ticks every 20 us; see [panel.md](panel.md).)
- **Sleep.** [verified offline] `0x1008971c(us)` [`0x28156af0`] sleeps ceil(us / 10) ticks, at least one, counted
  from now (there is no periodic sleep, so a loop drifts by its own run time). `0x10088dec` [`0x28156988`] returns
  the uptime in microseconds (tick x 10, 64-bit); `0x10088de0` [`0x28156c78`] the low word of the tick.
- **Tick cost.** The tick interrupt walks the whole run list to wake sleepers. [verified offline, emulated on the
  unit's task state] About 242 instructions a tick, 282 when it wakes someone. [inferred] Against 2,040 core cycles a
  tick that is roughly 12-19% of the M4.
- **Ticks can be missed.** [inferred from the set-up] All interrupts share one priority and critical sections mask
  them all, so an interrupt handler or a PRIMASK section longer than 10 us delays the tick and loses ticks. Keep
  both well under 10 us, and measure real time with micros (below), not ticks.
- **No cycle counter.** [verified on a unit] The tick adds DWT CYCCNT deltas into `0x10086210`, but CYCCNT is
  stopped on the unit (`0x10086208` and `0x10086210` both read `0x40000000`): DEMCR.TRCENA is never set.
  [inferred] Setting it would turn that sum into a free CPU-time counter for a load meter; untested.

### Scheduling

- **Priorities 0..70, bigger is more urgent.** [verified offline] Idle is 0, the boot task 1, the per-DSP link
  services 70. The run list (built by `0x100895b8` on every task create) holds every used task sorted by priority,
  ties in slot order. PendSV runs the first READY task in it; with none ready it runs the idle task (slot 40, entry
  `0x10088b1a`, a branch to itself: the core never sleeps). [verified on a unit] The live list was in exactly that
  order (37 tasks).
- **Fully preemptive.** [verified offline] Every wake-up (semaphore post, mutex hand-over, condition broadcast, task
  start, timed wake) pends PendSV, so a more urgent task runs as soon as the waking code leaves its critical section
  or interrupt.
- **No time slicing.** [verified offline] The tick only wakes sleepers. Tasks of equal priority never share the CPU:
  the lower slot wins every time. A task that does not block starves every task below it, the UI included.
- **No priority inheritance.** [verified offline] The priority fields are written only at create, so a task of
  middle priority can hold up an urgent task that waits for a lock a low-priority task owns.

### The tasks

[verified offline: create sites read; verified on a unit: the task records, and stack use from bank-1 and SDRAM
reads] Stack = base, size, peak use (bytes from the top down to the first byte that is not the `0xff` fill).
Roles marked (i) are [inferred].

| Slot | Prio | Entry | Stack | Role |
|---|---|---|---|---|
| 0 | 1 | `0x2811525c` | `0x10086a30`, 8 KB, 4.6 KB | boot, then sleeps 1 s forever |
| 1 | 65 | `0x28109340` | `0x281ffe50`, 0x200, 284 | log text out to UART 2 in chunks of up to 128 bytes (i) |
| 2 | 40 | `0x28089844` | `0x28173a10`, 0x800, 212 | LED ring and strip record sender ([ui.md](ui.md)) |
| 3 | 20 | `0x28089e60` | `0x28174210`, 0x800, 844 | render ([ui.md](ui.md)) |
| 4 | 65 | `0x2810f9c4` | `0x282c0238`, 0x800, 156 | IPC receive from the M0 core (semaphore `0x1008028c`) |
| 5 | 5 | `0x2810f778` | `0x282c00f4`, 0x100, 144 | `ecomUsb.c` worker |
| 6 | 59 | `0x2808b8c0` | `0x28175adc`, 0x1000, 1312 | 10 ms scan (pot, pedals) |
| 7 | 65 | `0x2808b788` | `0x28176adc`, 0x1000, 360 | front-panel link receive (USART0) |
| 8 | 60 | `0x2810be48` | `0x282002f4`, 0x400, 504 | message layer: TaskManager runner (manager `0x282006f4`) |
| 9 | 30 | `0x2810be78` | `0x28200718`, 0x200, 228 | message layer housekeeping every 200 ms |
| 10, 11 | 70 | `0x10005d58` | `0x10081bc0` / `0x100823c0`, 0x800, 396 | per-DSP SPI link service (contexts `0x10082bc0`, `0x10082c0c`) (i) |
| 12 | 64 | `0x281107a8` | `0x282c4d2c`, 0x200, 216 | `usbMsgChannel.c` |
| 13, 14 | 65 | `0x1000cc74` | `0x2816b678` / `0x2816c278`, 0xc00, 1172 | DSP 0 / DSP 1 receive |
| 15 | 61 | `0x100091ec` | `0x1008478c`, 0x800, 216 | Variax receive |
| 16 | 3 | `0x1000a13c` | `0x10085e90`, 0x320, 204 | `ecomDrv.c` poller (sleeps 5 ms / 500 ms) |
| 17 | 25 | `0x280e9e10` | `0x281bc1ec`, 0x1800, 2168 | editor port multiplexer server |
| 18 | 25 | `0x280e9e10` | `0x281b9fd0`, 0x1800, 2260 | editor session: the sync commands |
| 19 | 25 | `0x280e9e10` | `0x281c6bdc`, 0x800, 296 | notify server |
| 20 | 24 | `0x280e9888` | `0x281c84cc`, 0xc00, 240 | worker pool "Notifications" |
| 21 | 15 | `0x2809c2cc` | `0x2819525c`, 0x200, 152 | HID keyboard report sender ([m0_usb.md](m0_usb.md)) (i) |
| 22 | 61 | `0x100067ac` | `0x10082d00`, 0x1000, 332 | MIDI DIN receive (UART1) |
| 23 | 16 | `0x10009ae4` | `0x10085624`, 0x800, 212 | software timer service (1 ms) |
| 24 | 65 | `0x10006b44` | `0x10083f14`, 0x200, 328 | L6 Link receive (USART3) |
| 25 | 15 | `0x10006ac0` | `0x10084114`, 0x200, 240 | L6 Link watchdog (100 ms) |
| 26 | 61 | `0x100073a4` | `0x1008434c`, 0x400, 168 | L6 Link message receive |
| 27 | 59 | `0x2808ff54` | `0x2817f2bc`, 0x1000, 1792 | app task: runs `app_postWork` items |
| 28 | 61 | `0x280e9888` | `0x281c2b08`, 0x1000, 284 | worker pool "Event Dispatcher" |
| 29 | 16 | `0x280dd590` | `0x281b9b44`, 0x400, 152 | 1 ms loop driving the tap tempo LED (i) |
| 30 | 61 | `0x280f7d64` | `0x281d8b30`, 0x1400, 700 | a Thread-class worker made at app set-up (i) |
| 31 | 24 | `0x280e9888` | `0x281c56d0`, 0x1000, 1492 | worker pool "Requests": async editor jobs |
| 32 | 15 | `0x2809c660` | `0x28195d28`, 0x400, 148 | MIDI clock-in event drain |
| 33 | 15 | `0x2809c730` | `0x28195b20`, 0x200, 164 | MIDI clock-in timing loop (i) |
| 34 | 15 | `0x2809c788` | `0x28196130`, 0x800, 140 | clock module worker (i) |
| 35 | 66 | `0x2809cc8c` | `0x28196b2c`, 0x200, 136 | MIDI clock send |
| 36 | 16 | `0x280a1e58` | `0x28196ef8`, 0x400, 276 | Command Center wait timers (1 ms) |
| 40 | 0 | `0x10088b1a` | `0x10086218`, 0x50, 68 | idle |

- **Free slots.** [verified on a unit] 37 of 40 slots are used, so **three are free**. A create with no free slot
  stops the M4.
- **Creating a task.** [verified offline] `0x10088cb4(entry, prio, stack, size, arg)` [`0x28156770`] returns the
  slot id; it fills the stack with `0xff`, puts the guard word at its base and rebuilds the run list. The task is not
  ready until `0x100896cc(id)` [`0x28156ac8`] starts it. Thread objects create with entry 0, keep a pointer to their
  id in the user word (`0x10088c80` [`0x28156c48`], read with `0x10088c98` [`0x28156808`]) and set the entry with
  `0x10088d80(id, entry, arg)` [`0x28156790`] before the start. `0x10088e94` [`0x28156a68`] returns the current
  slot (-1 in an interrupt).
- **Ending a task.** [verified offline] A task whose entry returns lands in `0x10088c1c`: it is marked exited and
  tasks joined on it wake. `0x10088e0c(id)` waits for a task to exit; `0x10088d38(id)` frees an exited slot.

### Waiting and locking

[verified offline] No primitive has a timeout: every wait lasts until it is satisfied. A wait with a deadline has to
be built from a loop of `sleep` and a non-blocking check (try-lock, the semaphore count). There are no event flags,
message queues or kernel timers; queues are library code (a ring, a mutex and a semaphore).

- **Mutex** `{owner, count}`, recursive. Init `0x100891dc`; lock `0x100891e8` [`0x28156758`]; try-lock `0x10089258`
  [`0x28156c90`]; unlock `0x1008929c` [`0x28156980`]. At count 0 unlock hands the mutex straight to the most urgent
  waiter and pends PendSV. The library wrappers are lock `0x10089148` [`0x281567e0`], unlock `0x10089168`
  [`0x281569f8`], init `0x1008910c` [`0x28156cc8`]; the wrapper's lock logs an error and returns when the lock call
  fails, so it must only be called from a task.
- **Counting semaphore** `{count, max}`. Init `0x1008931c(sem, max, initial)` or the wrapper
  `0x10089174(sem, initial, max)` [`0x28156750`] (max 0 means no practical limit). Wait `0x10089334` [`0x28156aa0`].
  Post `0x10089390` [`0x281568f0`] wakes the most urgent waiter (the count stays) or adds one up to max. Count
  `0x100893ec` [`0x28156b08`].
- **Condition.** `0x10089404(cond, mutex)` [`0x281567f8`]: the caller must own the mutex; the wait saves the mutex's
  count, releases it, waits, takes it back and restores the count. The only signal is a broadcast,
  `0x100894d4(cond)` [`0x28156b20`], which wakes every waiter. A condition holds no data: its address is the key
  (`0x10089400`, init, does nothing).
- **Start a task once.** The wait functions resume when the task is READY. Start a task only once, right after
  creating it (or setting its entry); calling the start on a task that is waiting makes it resume without what it
  waited for, and the kernel then stops that task or the whole M4.

### Timers and deferred work

- **micros.** [verified offline] `0x10009bcc` [`0x28156d10`] reads TIMER1, a free-running 32-bit counter at 1 MHz:
  the clock to measure with. The M0 core reads the same TIMER1 for its MIDI time stamps.
- **Hardware timers.** [verified offline] The TIMER0..3 interrupts call a callback table (`0x100855fc`, arguments
  `0x1008560c`) filled by `0x10009ab4(cb, arg, n)`; `0x10009934(ms, n)` starts timer n at one interrupt every ms
  milliseconds. The only caller of both is the timer start-up `0x10009b60`, for TIMER0 (1 ms).
- **Software timers.** [verified offline] TIMER0's callback posts `0x1008561c` every millisecond; task 23
  (priority 16) then advances the timer manager `0x10085e24` by 1 ms and runs the due callbacks, holding the
  manager's mutex (+0x1C). Create `0x2810910c`, start `0x281091a4(timer, interval)`, stop `0x2810916c`, active
  `0x2810907c`; `0x10009b9c` creates and starts in one call. [inferred] The only user is the L6 Link driver.
- **app_postWork.** [verified offline] `0x28092fac(signal)` queues a `{link, link, callback}` signal for the app
  task (slot 27, priority 59) and posts its semaphore, once per signal; it uses PRIMASK, so it works from tasks and
  interrupts. The callback runs in the app task with the UI listener mutex `0x28175a08` held. See
  [midi.md](midi.md) for a use.
- **TaskManager.** [verified offline] A job `{link, link, manager, fn}` is queued with `0x281092e8` (PRIMASK and a
  semaphore post, so interrupt-safe, never queued twice); the manager's runner `0x2810925c` runs the jobs one at a
  time with the manager's mutex held. Task 8 runs the message layer's manager.
- **Worker pools.** [verified offline] `0x280e93fc` starts a pool task from an object (+0x18 semaphore of up to 60
  jobs, +0x24 stack, +0x28 size, +0x2C priority, +0x3C id, +0x40 name): "Requests" (`0x281c5674`, 24),
  "Notifications" (`0x281c5620`, 24), "Event Dispatcher" (`0x281c3b08`, 61). Each runs one job at a time.

### Interrupts

- **One priority.** [verified offline] The vector table is at `0x10000000` (57 entries). No code writes an NVIC
  priority, so every interrupt and SysTick run at priority 0 and never nest; PendSV is set to the lowest priority.
  The MemManage, BusFault and UsageFault handlers are not enabled, so faults go to HardFault `0x100001c0`, which
  passes the stack to the app's handler `0x28109d2c`. NMI, SVC, DebugMon and every unused interrupt stop the core
  (`0x100001bc`). `0x100024d8(irq, on)` is the only NVIC call.
- **In use:**
  - IRQ1, M0 core doorbell `0x100024fc`: posts the mailbox semaphores, `0x1008028c` (the IPC receive task, 4) and
    `0x1008029c` (a waiting sender). See [m0_usb.md](m0_usb.md).
  - IRQ2, GPDMA `0x100053e8`: calls the channel callbacks (table `0x10081b44`, arguments `0x10081b64`) with PRIMASK
    set.
  - IRQ6, SDIO (eMMC) `0x10004a94`: posts `0x1008070c` / `0x10080714`.
  - IRQ7, LCD `0x10003264`: the frame swap, posts `0x10080590`.
  - IRQ12..15, TIMER0..3 (`0x10009a14` and three like it): the callback table above.
  - IRQ24..27, USART0 / UART1 / USART2 / USART3 (`0x1008979c`, `0x1008983c`, `0x100898dc`, `0x1008997c`, in
    segment 1): received bytes go to a ring (`0x100805a0` + 0x34 per port) and post the port's receive semaphore;
    transmit-empty posts its send semaphore. USART0 is the front panel (task 7), UART1 MIDI DIN (22), USART2 the log
    (1), USART3 L6 Link (24).
  - SysTick, the 10 us tick `0x10089520`; PendSV, the switch.

### What is safe from where

- **From an interrupt** [verified offline]: semaphore post, condition broadcast, mutex unlock, task start, the
  PRIMASK helpers, tick and micros reads, `app_postWork`, TaskManager schedule.
- **From a task only:** mutex lock and try-lock, semaphore wait, condition wait and join (from an interrupt they
  return at once without waiting), and sleep. Sleep never belongs in an interrupt: it has no interrupt check and
  would put the interrupted task to sleep.
- **An interrupt handler a feature adds** should not use the FPU [inferred]: the kernel's "in an interrupt" test
  (`0x100891d0`) reads CONTROL, and FPU use in a handler makes it look like a task.
- **Who holds which lock** [verified offline]: the HelixCore lock (`dsp_model_lock`, core+8, recursive, taken by
  every HelixCore call) is taken by the app task (27), the editor session (18), the Requests worker (31; a 0x15
  rebuild holds it throughout), the DSP receive tasks (13, 14: the meter callback, see
  [tuner_meters.md](tuner_meters.md)) and the render task (3) while building the NAM meter. The UI listener mutex
  `0x28175a08`: the app task while it drains work. `gui_lock` `0x28178e6c`: widget code. The back-buffer mutex
  `0x2817590c`: painting. The DSP-manager mutex `0x28156d20`, the port mutexes and the cache mutex (context +0xA498):
  whoever sends to a DSP. [inferred] The order seen is listener, then HelixCore, then DSP manager / port; take them
  in that order.

## Where to run feature code

- **Default: `app_postWork`.** From any task or interrupt; the callback runs in the app task (59) with the listener
  mutex held, where HelixCore and UI calls are fine. Keep each item short: footswitch handling and the screen wait
  behind it.
- **Editor commands.** Sync handlers run in the editor session task (18, priority 25), which also answers the
  heartbeats: they must not block. Long work goes to the Requests worker (31), as the stock async commands do
  ([editor_protocol.md](editor_protocol.md)).
- **DSP receive callbacks** (tasks 13 / 14): never block in them and never take the HelixCore lock there. The
  receive task is what lets a lock holder's DSP sends complete. Hand the work to `app_postWork` instead. The render
  task should not wait for the HelixCore lock either: a rebuild holds it for a long time and the screen stops.
- **Periodic work:** a sleep loop of 1-10 ms in its own task, or a software timer (1 ms steps; the callbacks run in
  task 23 at priority 16 under the timer mutex, so they must be short and must not block).
- **A new task:** three slots are free. Priority 16-24 for background work (below the editor and the UI, above the
  clock workers); 59 or more only for a task that is blocked nearly all the time; never above 65 (70 is the DSP
  link). It must block (sleep or wait) on every pass. Stack 0x400 or more (0x48 bytes more if it uses the FPU), in
  free SDRAM (`0x29900000..`) or the segment-1 tail (see [memory.md](memory.md)).
- **Time:** `sleep(us)` has 10 us steps; measure with micros (TIMER1).

## Open questions

1. **How often ticks are lost, and the tick's real CPU share.** Read the tick and TIMER1 together twice on a unit,
   some seconds apart, and compare the two clocks.
2. **What a fault does.** The app's HardFault handler `0x28109d2c` and the log sink `0x28109430` are not read;
   reading them would say whether a fault is reported anywhere.
3. **Roles marked (i).** Tasks 1, 10/11, 21, 29, 30, 33, 34: follow each loop's calls to the end.
4. **Which TaskManager each message port uses.** Trace the managers passed when the ports are made.
5. **TIMER2 and TIMER3.** No caller of the timer set-up uses them; a search for direct register access to them
   would say whether they are free.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100001bc` | defaultHandler | H | bkpt; b . for NMI, SVC, DebugMon and all unused IRQs |
| `0x100001c0` | hardFault | M | (see the note) |
| `0x100024d8` | nvic_enable | H | (irq, on): ISER/ICER bit; the only NVIC access in the M4 code (no priority writes: all IRQs and SysTick at 0) |
| `0x100024fc` | irq_m0app | H | IRQ1, doorbell from the M0 core: clears the event, posts 0x1008028c (IPC rx task) / 0x1008029c; bad ring indexes -> halt |
| `0x10003264` | irq_lcd | H | IRQ7: LCD frame swap, posts 0x10080590 |
| `0x10004a94` | irq_sdio | H | IRQ6: eMMC interrupt, posts 0x1008070c / 0x10080714 |
| `0x100053e8` | irq_gpdma | H | IRQ2: clears channel status, calls per-channel callback table 0x10081b44 (args 0x10081b64) with PRIMASK set |
| `0x10005d58` | dspSpiLink_task | M | tasks 10/11, prio 70 (highest): per-DSP link context 0x10082bc0 (+0x4c), waits ctx+0x44, runs spi.c transfers |
| `0x100067ac` | midiDin_rxTask | H | Reads UART bytes, echoes each byte when soft-thru flag 0x10083f08 = 1, parses with 0x10006f28 into 0x10082c68 and calls the registered rx callback (0x10082cf0 = ... |
| `0x10006ac0` | l6LinkBC_watchdog | H | Every 100 ms: no bytes for 650 ms -> cb(0); bytes again -> cb(1); cb pointer 0x10083f0c |
| `0x10006b44` | l6LinkBC_rxTask | H | UART 3 bytes -> MIDI byte parser 0x10006f28 -> ring 0x285a3410 (4 x 0x50 B), signals semaphore 0x10084320 |
| `0x100073a4` | l6Link_rxTask | H | Task (prio 0x3d): reads link messages, handles Line 6 discovery SysEx (7F 7F 20 n), routes device CCs to the unit rx fn and app event 1 |
| `0x100091ec` | variaxDrv_rxTask | H | Packet type 1 = connection status (sends 07 00 2A 01 on connect, calls status cb); type 3 = MIDI bytes -> parser -> message cb |
| `0x10009934` | timer_startPeriodic | H | (ms, n): NVIC on, PR = 204*ms-1, MR0 = 999 -> one interrupt every ms milliseconds |
| `0x10009a14` | irq_timer0 | H | IRQ12-15 share the shape (0x10009a3c/64/8c): clear IR, call table 0x100855fc\[n\](0x100890fc\[n\], 0x1008560c\[n\]) |
| `0x10009ab4` | timer_setCallback | H | (cb, arg, n): hardware timer callback slot |
| `0x10009ae4` | softTimer_task | H | task 23, prio 16: each TIMER0 post advances manager 0x10085e24 by 1 ms and fires due timers |
| `0x10009b60` | timers_init | H | TIMER0 1 ms with callback 0x10009b10 (posts 0x1008561c), TIMER1 free-running at 1 MHz |
| `0x10009b9c` | softTimer_add | M | seg0 wrapper create+start; only caller found the L6 Link driver 0x100072e8 |
| `0x10009bcc` | micros | H | TIMER1 counter, 1 us, 32-bit free-running (veneer 0x28156d10) |
| `0x1000a13c` | ecomDrv_task | M | task 16, prio 3: ecomDrv.c poller, sleeps 5 ms / 500 ms |
| `0x1000cc74` | dspMgr_rxThread | H | per-DSP receive loop: kind 0 notification, -2 error, else reply token + listeners at ctx+0x24c |
| `0x10086200` | os_tick64 | H | 64-bit 10 us tick count |
| `0x10086208` | os_cycSnapshot | H | last DWT CYCCNT read by the tick; on the unit 0x40000000 = frozen counter |
| `0x10086210` | os_cycSum64 | H | sum of CYCCNT deltas per tick; stuck at 0x40000000 on the unit (TRCENA off) |
| `0x10086268` | os_idleTcb | H | -> TCB 40 (0x10086a00) |
| `0x1008626c` | os_runList | H | head of the priority-sorted list of all used TCBs (next at +0x2C) |
| `0x10086270` | os_taskCount | H | used TCBs: 37 on the unit (3 free of 40) |
| `0x10086274` | os_currentIdx | H | index of the running task (40 = idle) |
| `0x10086280` | os_tcbTable | H | 41 x 0x30: +0 SP, +4 stack top, +8 base (guard 0xdeadbeef), +0xC wait object (-2 sleep), +0x10 id, +0x14 flags (1 used, 2 ready, 4 exited), +0x18/+0x1C prio, +0x20 ... |
| `0x10088a30` | os_entry | H | fills the first stack with 0xff, PendSV priority 0xFF (SHPR3), PSP, os_init(boot 0x2811525d), CONTROL=2, starts task 0 |
| `0x10088ab0` | os_pendSV | H | context switch: r4-r11 (+s16-s31 if FP used) on PSP, SP to TCB+0, picks next via 0x10089644 |
| `0x10088b1a` | os_idle | H | idle task body: b . (no WFI) |
| `0x10088c1c` | os_taskExit | H | (see the note) |
| `0x10088c80` | os_setUserWord | H | (id, value) -> TCB+0x28 (veneer 0x28156c48) |
| `0x10088c98` | os_getUserWord | H | (id) -> TCB+0x28, 0 if id > 39 (veneer 0x28156808) |
| `0x10088cb4` | os_taskCreate | H | (entry, prio, stack, size, arg) -> id; stack filled with 0xff; task NOT ready until os_taskStart; no free TCB of 40 -> cpsid i; bkpt (veneer 0x28156770) |
| `0x10088d38` | os_taskReap | H | (id): frees an exited TCB (flags 5 -> 0); -1 otherwise |
| `0x10088d80` | os_taskSetEntry | H | (id, entry, arg): -1 if READY, else rebuilds the start frame and clears exited; Thread objects use it before start (veneer 0x28156790) |
| `0x10088de0` | os_tickLo | H | low word of the 10 us tick (veneer 0x28156c78) |
| `0x10088dec` | os_uptimeUs | H | 64-bit tick*10 = microseconds (veneer 0x28156988) |
| `0x10088e0c` | os_taskJoin | H | (id): waits (untimed) until the task exits; -1 if already exited; 0 in an ISR or for self |
| `0x10088e94` | os_currentId | H | current task index, -1 in an ISR (veneer 0x28156a68) |
| `0x10088fb8` | os_sysTickSetup | H | (MHz, 10): SysTick LOAD = MHz*10-1 on the core clock (10 us tick), TICKINT; DWT CYCCNTENA (DEMCR.TRCENA never set) |
| `0x1008910c` | mutex_init | H | PODPlay Mutex.c init -> os_mutexInit (veneer 0x28156cc8) |
| `0x10089148` | mutex_lock | H | PODPlay Mutex.c lock: os_mutexLock; on error logs -38 (file Mutex.c, line 20) via 0x28109a84 and returns without the lock (veneer 0x281567e0) |
| `0x10089168` | mutex_unlock | H | PODPlay Mutex.c unlock (veneer 0x281569f8) |
| `0x10089174` | os_semCreate | H | (sem, init, max) -> os_semInit (veneer 0x28156750) |
| `0x100891b8` | os_irqSave | H | PRIMASK set, returns 1 if interrupts were on (veneer 0x28156b00) |
| `0x100891c8` | os_irqRestore | H | cpsie i if arg != 0 (veneer 0x28156958) |
| `0x100891d0` | os_inIsr | M | 1 when CONTROL == 0 (handler mode or before start); an ISR that used the FPU reads FPCA=1 and would count as a task |
| `0x100891dc` | os_mutexInit | H | {owner 0, count 0} |
| `0x100891e8` | os_mutexLock | H | recursive {owner TCB, count}; untimed; ISR -> -1; owner busy -> wait (TCB+0xC = mutex); failed wake check spins forever with interrupts on; no priority inheritance ... |
| `0x10089258` | os_mutexTryLock | H | takes it if free or own (count+1), else -1; ISR -> -1 (veneer 0x28156c90) |
| `0x1008929c` | os_mutexUnlock | H | count-1; at 0 hands it to the first waiter in run-list order (highest prio) with count 1 and PendSV; in an ISR no owner check (veneer 0x28156980) |
| `0x1008931c` | os_semInit | H | (sem, max, init): max 0 means 0xfffffffe; count = min(init, max) |
| `0x10089334` | os_semWait | H | count>0 -> count-1; else wait untimed; ISR -> -1; failed wake check -> cpsid i; bkpt (veneers 0x28156aa0, thunk 0x10089180 / 0x281567c0) |
| `0x10089390` | os_semPost | H | wakes the first (highest-prio) waiter without counting, else count+1 capped at max; ISR-safe (veneers 0x281568f0, thunk 0x10089184 / 0x281568a8) |
| `0x100893ec` | os_semCount | H | returns the count (veneer 0x28156b08) |
| `0x10089400` | os_condInit | H | returns 0 (cond holds no state; its address is the key) (veneer 0x28156a30) |
| `0x10089404` | os_condWait | H | (cond, mutex): caller must own mutex; saves its count, releases (hands to a waiter), waits untimed, retakes, restores count; ISR -> -1 (veneer 0x281567f8) |
| `0x100894d4` | os_condBroadcast | H | wakes every task waiting on cond; PendSV if any; ISR-safe (veneer 0x28156b20) |
| `0x10089520` | os_sysTick | H | tick+1 (64-bit 0x10086200), adds CYCCNT delta to 0x10086210, wakes every sleeper whose wake tick passed, PendSV if any; ~242 instructions a tick on the unit's state |
| `0x100895b8` | os_buildRunList | H | links every used TCB via +0x2C sorted by +0x1C descending, ties by TCB index; head 0x1008626c, count 0x10086270 |
| `0x10089644` | os_pickNext | H | halts if the outgoing task's guard 0xdeadbeef is gone; runs the first READY task of the run list, else idle (40) |
| `0x100896cc` | os_taskStart | H | (id): sets READY if used and not exited, PendSV; no ISR check, PRIMASK only (veneer 0x28156ac8) |
| `0x1008971c` | os_sleepUs | H | sleep ceil(us/10) ticks (min 1) from now; no ISR check (would sleep the interrupted task); scan task sleep(10000) = 10 ms; boot task sleep(1000000) seen ~0.75 s from ... |
| `0x28089844` | uiDisplay_stripTask | H | task: waits sem 0x281752fc; copies dirty ring records to 0x28175250 and sends each with uiComm 0x28156a40(3, rec, 0xc); copies dirty strip records to 0x28174dfc, clears ... |
| `0x28089e60` | uiDisplay_renderTask | H | GUI paint loop: waits sem 0x281752e8, paints first visible layer node (list 0x281739e0) and view node (list 0x28175908) into back buffer, flips |
| `0x2808b788` | ui_panelCommTask | H | uiEvent.c task prio 0x41: reads uiComm 0x10002754, posts type-1 messages as events |
| `0x2808b8c0` | ui_scanTask | H | 10 ms task (no Ghidra function): volume pot (class 4, deadband 0.01) and the 3 pedals inline (same math as 0x2808bdc8); onboard pedal posts code 1 when toe state = 2 ... |
| `0x2808ff54` | app_task | H | task 27, prio 59: created with entry 0 by app_taskSetup, entry set by app_init; runs app_postWork items |
| `0x28092fac` | app_postWork | H | Queue a signal {link,link,callback} on the app work list 0x2817f2b4 and wake sem 0x2817f2a8 unless already queued |
| `0x2809c2cc` | hidKbd_task | M | M4: 10-byte key records -> HID usage + modifiers -> hidKbd_send; source of records not traced |
| `0x2809c660` | midiClkIn_drain | M | task 32, prio 15: waits ring sem 0x28196938, handles queued clock events under a mutex |
| `0x2809cc8c` | midiClkSend_task | H | task 35, prio 66: MIDI clock out (sem 0x28196dbc, micros, sleep) |
| `0x280a1e58` | cc_waitTask | H | 1 ms task (prio 0x10): counts instant wait timers down and fires the expired instant command |
| `0x280dd590` | tempoLed_task | M | task 29, prio 16: sleep(1000) loop, sets the footswitch 11 LED ring mode/colour (tap tempo) |
| `0x280e93fc` | workerPool_start | H | (pool): sem +0x18 (max 60), creates task 0x280e9888 with prio +0x2C, stack +0x24/+0x28, id at +0x3C, name at +0x40; pools Requests 0x281c5674 (24), Notifications ... |
| `0x280e9888` | usbRequests_workerTask | H | waits on its job semaphore (untimed), pops one job, runs it to the end; jobs run one at a time |
| `0x280e9e10` | bandstationMsgServer_task | H | accept loop, then session |
| `0x2810910c` | softTimer_create | H | (timer, mgr, cb, arg...): init fields, link |
| `0x2810916c` | softTimer_stop | H | unlinks a timer |
| `0x281091a4` | softTimer_start | H | (timer, interval64): links into the manager's active list |
| `0x2810925c` | taskMgr_run | H | waits the manager sem, then runs every queued job's fn with the manager mutex held |
| `0x281092e8` | taskMgr_schedule | H | PODPlay TaskManager: queue a job {link,link,mgr,fn} once, under PRIMASK, and post the manager sem; ISR-safe |
| `0x28109340` | log_task | M | (see the note) |
| `0x2810be48` | msgLayer_task | H | task 8, prio 60: starts task 9 then runs TaskManager 0x282006f4 forever |
| `0x2810be78` | msgLayer_tick | H | task 9, prio 30: every 200 ms 0x2810a544(0x28200280, 200) |
| `0x2810f778` | ecomUsb_task | M | task 5, prio 5, 0x100 B stack (144 B used): ecomUsb.c worker, sem 0x282c00ec |
| `0x2810f9c4` | ipc_rxTask | H | M4; reads IPC headers, dispatches channel 0..5 |
| `0x281107a8` | usbMsgChannel_task | M | task 12, prio 64: usbMsgChannel.c, sem 0x282c586c |
| `0x2811525c` | app_main | H | main, run as task 0 (prio 1, 8 KB SRAM stack), argv = 0x1008025c: argv\[1\]\[0\] == 2 -> full SD/MMC init; boot order: panel MCU update, header check 0x28115658 ... |
| `0x281567e0` | veneer_mutex_lock | H | veneer to 0x10089149; paired with unlock around store critical sections |
| `0x281569f8` | veneer_mutex_unlock | H | veneer to 0x10089169 |
| `0x28156cc8` | veneer_mutex_create | H | ldr.w pc veneer to 0x1008910d; used once per mutex object before lock/unlock |
| `0x28175a08` | g_listenerMutex | H |  |
| `0x28178e6c` | g_guiMutex | H |  |
