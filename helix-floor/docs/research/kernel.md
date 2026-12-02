# Kernel: tasks, scheduling, locks, timers, interrupts

The main program (Entry 0) of firmware 3.80.0 runs on a small RTOS of its own in segment 1 (code
`0x10088a30..0x10089a38`), with a thin library layer on top (the firmware's file names call it PODPlay: `Mutex.c`,
`TaskManager.c`, `Thread.h`). This note is for feature authors: the tick, how the scheduler picks a task, the task
list, the locks and how to wait, timers and deferred work, the interrupts, faults and the log, what may be called from
where, and where a feature's own code should run. Code is Thumb, so code addresses are even; add 1 to call one. The
app (in SDRAM) calls the kernel through veneers at `0x281567xx..0x28156dxx`; the main ones are given in brackets.
Priorities are decimal here (other notes give some in hex: `0x14` = 20). The RAM the kernel and the stacks use is in
[memory.md](memory.md); the M0 core's own RTOS is in [m0_usb.md](m0_usb.md).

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
  the main stack (`0x100001e0..0x100011e0`, 4 KB). No SVC call was found: every task runs privileged. Critical sections
  set PRIMASK: `0x100891b8` disables and returns whether interrupts were on [`0x28156b00`], `0x100891c8` restores
  [`0x28156958`]. BASEPRI is not used.
- **Context switch.** [verified offline] PendSV `0x10088ab0` saves r4-r11 (and s16-s31 when the task has used the
  FPU, lazy stacking) on the task's stack, stores the stack pointer in the task record and calls `0x10089644` to pick
  the next task. Each task's stack has a guard word `0xdeadbeef` at its base; the switch checks the outgoing task's
  guard and stops the M4 (interrupts off, breakpoint) if it is not intact.
- **State.** [verified offline, verified on a unit: bank-1 read, a read-only memory read of the local SRAM bank
  `0x10080000..` on a running unit] 64-bit tick `0x10086200`; idle task record pointer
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
  unit's task state] About 242 instructions a tick, 282 when it wakes someone. [inferred, from an emulated cycle
  model with Cortex-M4 timings] 405-487 cycles a tick, 450-530 when it wakes tasks: 20-24% of the 2,040 cycles in a
  tick (22-26% with wake-ups). The run-list walk is a chain of dependent loads, which do not pipeline; bus
  contention is not in the model. Plan on a feature getting at most about three quarters of the M4, less the other
  interrupts.
- **Ticks can be missed.** [verified offline] The kernel only sets PendSV's priority byte (SHPR3 OR `0x00ff0000`,
  `0x10088a40`), so SysTick stays at priority 0 with every device interrupt, and its single pending bit holds at most
  one tick. Any interrupt handler or PRIMASK section that spans two tick edges (longer than 10 us) loses ticks.
  [inferred] The SPIComm frame handlers (SPIComm is the framing of the two DSP links), which run whole under PRIMASK
  (tasks 10/11, below), are the likeliest source. Keep handlers and critical sections well under 10 us, and measure
  real time with micros (below), not ticks.
- **No cycle counter.** [verified offline] The tick adds DWT CYCCNT deltas into `0x10086210`, and no code was found
  that sets DEMCR.TRCENA, which CYCCNT needs. [verified on a unit: bank-1 read] `0x10086208` and `0x10086210` both
  read `0x40000000`, so CYCCNT is stopped on the unit.
  [verified offline] No other reader of those two words was found, and the tick adds the delta every tick whatever
  ran, so with TRCENA set the sum would count all elapsed cycles (about 2,040 a tick): an exact clock and a lost-tick
  detector, not a CPU-load meter. A load meter needs time stamps in the idle task or in the switch.

### Scheduling

- **Priorities 0..70, bigger is more urgent.** [verified offline] Idle is 0, the boot task 1, the per-DSP link
  tasks 70. The run list (built by `0x100895b8` on every task create) holds every used task sorted by priority,
  ties in slot order. PendSV runs the first READY task in it; with none ready it runs the idle task (slot 40, entry
  `0x10088b1a`, a branch to itself: the core never sleeps). [verified on a unit: bank-1 read of the run list] The
  live list was in exactly that order (37 tasks).
- **Fully preemptive.** [verified offline] Every wake-up (semaphore post, mutex hand-over, condition broadcast, task
  start, timed wake) pends PendSV, so a more urgent task runs as soon as the waking code leaves its critical section
  or interrupt.
- **No time slicing.** [verified offline] The tick only wakes sleepers. Tasks of equal priority never share the CPU:
  the lower slot wins every time. A task that does not block starves every task below it, the UI included.
- **No priority inheritance.** [verified offline] The priority fields are written only at create, so a task of
  middle priority can hold up an urgent task that waits for a lock a low-priority task owns.

### The tasks

[verified offline: create sites and task loops read; verified on a unit: the task records, and stack use from
bank-1 and SDRAM reads] Stack = base, size, peak use (bytes from the top down to the first byte that is not the
`0xff` fill).

| Slot | Prio | Entry | Stack | Role |
|---|---|---|---|---|
| 0 | 1 | `0x2811525c` | `0x10086a30`, 8 KB, 4.6 KB | boot, then sleeps 1 s forever |
| 1 | 65 | `0x28109340` | `0x281ffe50`, 0x200, 284 | log sender: log ring to USART2 (below) |
| 2 | 40 | `0x28089844` | `0x28173a10`, 0x800, 212 | LED ring and strip record sender ([ui.md](ui.md)) |
| 3 | 20 | `0x28089e60` | `0x28174210`, 0x800, 844 | render ([ui.md](ui.md)) |
| 4 | 65 | `0x2810f9c4` | `0x282c0238`, 0x800, 156 | IPC receive from the M0 core (semaphore `0x1008028c`) |
| 5 | 5 | `0x2810f778` | `0x282c00f4`, 0x100, 144 | ECOM requests from USB (`ecomUsb.c`; ECOM is the small bus behind USB vendor request 0x67, see [m0_usb.md](m0_usb.md)) |
| 6 | 59 | `0x2808b8c0` | `0x28175adc`, 0x1000, 1312 | 10 ms scan (switches, pot, pedals); posts the 10 ms UI tick (event class 3) |
| 7 | 65 | `0x2808b788` | `0x28176adc`, 0x1000, 360 | front-panel link receive (USART0) |
| 8 | 60 | `0x2810be48` | `0x282002f4`, 0x400, 504 | message layer: the one TaskManager (`0x282006f4`) |
| 9 | 30 | `0x2810be78` | `0x28200718`, 0x200, 228 | message layer housekeeping every 200 ms |
| 10, 11 | 70 | `0x10005d58` | `0x10081bc0` / `0x100823c0`, 0x800, 396 | SPIComm frame pump, DSP 0 / DSP 1 (contexts `0x10082bc0`, `0x10082c0c`) |
| 12 | 64 | `0x281107a8` | `0x282c4d2c`, 0x200, 216 | editor messages out to USB (`usbMsgChannel.c`) |
| 13, 14 | 65 | `0x1000cc74` | `0x2816b678` / `0x2816c278`, 0xc00, 1172 | DSP 0 / DSP 1 receive |
| 15 | 61 | `0x100091ec` | `0x1008478c`, 0x800, 216 | Variax receive |
| 16 | 3 | `0x1000a13c` | `0x10085e90`, 0x320, 204 | ECOM bus driver (`ecomDrv.c`, 5 ms / 500 ms) |
| 17 | 25 | `0x280e9e10` | `0x281bc1ec`, 0x1800, 2168 | editor port multiplexer server |
| 18 | 25 | `0x280e9e10` | `0x281b9fd0`, 0x1800, 2260 | editor session: the sync commands |
| 19 | 25 | `0x280e9e10` | `0x281c6bdc`, 0x800, 296 | notify server |
| 20 | 24 | `0x280e9888` | `0x281c84cc`, 0xc00, 240 | worker pool "Notifications" |
| 21 | 15 | `0x2809c2cc` | `0x2819525c`, 0x200, 152 | USB HID keyboard sender ([m0_usb.md](m0_usb.md)) |
| 22 | 61 | `0x100067ac` | `0x10082d00`, 0x1000, 332 | MIDI DIN receive (UART1) |
| 23 | 16 | `0x10009ae4` | `0x10085624`, 0x800, 212 | software timer service (1 ms) |
| 24 | 65 | `0x10006b44` | `0x10083f14`, 0x200, 328 | L6 Link receive (USART3) |
| 25 | 15 | `0x10006ac0` | `0x10084114`, 0x200, 240 | L6 Link watchdog (100 ms) |
| 26 | 61 | `0x100073a4` | `0x1008434c`, 0x400, 168 | L6 Link message receive |
| 27 | 59 | `0x2808ff54` | `0x2817f2bc`, 0x1000, 1792 | app task: runs `app_postWork` items |
| 28 | 61 | `0x280e9888` | `0x281c2b08`, 0x1000, 284 | worker pool "Event Dispatcher" |
| 29 | 16 | `0x280dd590` | `0x281b9b44`, 0x400, 152 | tap tempo LED blinker (1 ms loop) |
| 30 | 61 | `0x280f7d64` | `0x281d8b30`, 0x1400, 700 | app event queue (below) |
| 31 | 24 | `0x280e9888` | `0x281c56d0`, 0x1000, 1492 | worker pool "Requests": async editor jobs |
| 32 | 15 | `0x2809c660` | `0x28195d28`, 0x400, 148 | MIDI clock-in event drain |
| 33 | 15 | `0x2809c730` | `0x28195b20`, 0x200, 164 | MIDI clock-in: uptime to clock-in listeners every 500 ms |
| 34 | 15 | `0x2809c788` | `0x28196130`, 0x800, 140 | clock module event broadcaster |
| 35 | 66 | `0x2809cc8c` | `0x28196b2c`, 0x200, 136 | MIDI clock send |
| 36 | 16 | `0x280a1e58` | `0x28196ef8`, 0x400, 276 | Command Center wait timers (1 ms) |
| 40 | 0 | `0x10088b1a` | `0x10086218`, 0x50, 68 | idle |

- **Free slots.** [verified on a unit: the used task count `0x10086270` read 37 in a bank-1 read] 37 of 40 slots
  are used, so **three are free**. [verified offline] A create with no free slot stops the M4.
- **Creating a task.** [verified offline] `0x10088cb4(entry, prio, stack, size, arg)` [`0x28156770`] returns the
  slot id; it fills the stack with `0xff`, puts the guard word at its base and rebuilds the run list. The task is not
  ready until `0x100896cc(id)` [`0x28156ac8`] starts it. Thread objects create with entry 0, keep a pointer to their
  id in the user word (`0x10088c80` [`0x28156c48`], read with `0x10088c98` [`0x28156808`]) and set the entry with
  `0x10088d80(id, entry, arg)` [`0x28156790`] before the start. `0x10088e94` [`0x28156a68`] returns the current
  slot (-1 in an interrupt).
- **Ending a task.** [verified offline] A task whose entry returns lands in `0x10088c1c`: it is marked exited and
  tasks joined on it wake. `0x10088e0c(id)` waits for a task to exit; `0x10088d38(id)` frees an exited slot.

### What the service tasks do

[verified offline: each loop read to the end]

- **Tasks 10 / 11, the SPIComm frame pump.** One per DSP link, context `0x10082bc0` + 0x4C x n: +0x18 buffer index
  (0/1), +0x1C / +0x20 receive handler and argument (set with `0x10006190`), +0x24 / +0x28 transmit builder and
  argument (`0x100061c4`), +0x2C run flag, +0x30 two 1 KB receive blocks, +0x34 two 1 KB transmit blocks, +0x38 SSP
  handle, +0x44 semaphore. Link 0 uses SSP0 (`0x40083000`), link 1 SSP1 (`0x400c5000`), 16-bit frames at 20 MHz
  (`0x10005e68`). The DMA completion callback `0x10005d50` posts +0x44; the task flips the buffer, runs the receive
  handler (SPIComm `0x10002c7c`) on the block just received and the transmit builder (`0x10002edc`) on the next
  transmit block, and queues the next 256-word receive and transmit pair. So each link runs continuously in 1 KB
  full-duplex frames: `0xfacef00d`, a count / sequence word, the queued messages, and `0xd00fecaf` at +0x3FC. Both
  handlers run with PRIMASK set: add no work there.
- **Task 30, the app event queue** (helix-common `dispatchQueue.c` / `listDispatcher.c`, container `0x281db354`,
  set up by `0x280f8120`). `0x280f7cf0(kind, data, size)` copies the event into a queue item and posts the task;
  `0x280f823c(fn, ctx)` adds a listener. The task calls every listener as fn(ctx, event) in order, one event at a
  time. Posters: kind 0 preset events (0x14 bytes), 1 and 2 core and setting notices (0xA8 bytes), 3 Variax (8), 4
  controller model (0x1C), 5 footswitch model (0x20). The boot listeners are `0x28090ea0` (see
  [helixcore.md](helixcore.md) for what it does with each kind) and `0x28093ed4`.
- **Task 21, the HID keyboard sender.** It pops 10-byte key records and turns them into USB keyboard reports; the
  Command Center Hotkey is the only producer found. The API and the record format are in [m0_usb.md](m0_usb.md).
- **Task 29, the tap tempo LED.** Every 1 ms, when the app is ready (`0x28093000`), LED flashing is on
  (`0x281b9b40`) and footswitch 11's function is 1 (byte +0x1A of `0x28185324`), it times half a beat (period in ms
  at `0x281b9b3c`) with micros and toggles footswitch 11's ring (mode `0x2808a1d8`, colour `0x2808a17c`). The ring
  stays off while overlay 1 or 2 shows.
- **Tasks 32-34, MIDI clock in.** Task 32 pops 8-byte events {port, kind 0..3, -, -, u32 time} from `0x28196948`
  and feeds them to clock-in instance 0 (+0x24) or 1 (+0x24C) through `0x2811193c` / `0x281119b4` /
  `0x281119f0(time)` / `0x28111978`. Task 33, every 500 ms and under both clock-in mutexes, calls `0x281118e8`,
  which sends event 9 with the uptime to every listener of the clock-in registry `0x282c5420`. Task 34 pops 12-byte
  records from ring `0x28196a18` (semaphore `0x28196a08`, mutex `0x28196a10`) and calls one of the listener lists
  `0x28195628` / `0x28195630` / `0x28195638` / `0x28195640` by kind through `0x28108f9c`; kind 3 carries its value
  / 10 as a float.
- **Task 12, editor messages out.** It drains the outgoing editor message queue (`0x28109e24`) into the USB bulk
  pipe (IPC channel 3) and then runs the completion callbacks; it is the task that waits when the host stops reading
  the pipe.
- **Tasks 5 and 16, ECOM.** Task 16 drives the ECOM bus and task 5 serves the host's ECOM requests; see
  [m0_usb.md](m0_usb.md).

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
  milliseconds. The driver's register table is `0x1000c460` (0x1C bytes a timer). The timer start-up `0x10009b60`
  is the only user found: TIMER0 at 1 ms with an interrupt, TIMER1 free-running at 1 MHz without one.
- **TIMER2 and TIMER3 are free.** [verified offline] No code on either core was found that starts them or touches
  their registers (`0x400c3000`, `0x400c4000`), and none that enables a timer interrupt on the M0. Rule for using one
  with the stock driver: register the callback first (`0x10009ab4`), then start it with `0x10009934`. That start
  programs an MR0 match, but the stock TIMER2 / TIMER3 handlers clear IR bit 2 / bit 3, so the callback must clear
  MR0's flag itself (write 1 to IR, `0x400c3000` / `0x400c4000`), or the interrupt fires again at once. A slot with no
  callback is skipped.
- **Software timers.** [verified offline] TIMER0's callback posts `0x1008561c` every millisecond; task 23
  (priority 16) then advances the timer manager `0x10085e24` by 1 ms and runs the due callbacks, holding the
  manager's mutex (+0x1C). Create `0x2810910c`, start `0x281091a4(timer, interval)`, stop `0x2810916c`, active
  `0x2810907c`; `0x10009b9c(timer, ms, cb, arg)` creates and starts in one call. The only timer object found is
  the L6 Link 2,000 ms timeout `0x28082654` (callback `0x100072bc`, which stops the timer and hands the L6 Link
  client an empty message; so that client callback also runs in task 23); it is armed from `0x100072e8` and
  `0x1000764e`. No app code was found that makes a timer.
- **app_postWork.** [verified offline] `0x28092fac(signal)` queues a `{link, link, callback}` signal for the app
  task (slot 27, priority 59) and posts its semaphore, once per signal; it uses PRIMASK, so it works from tasks and
  interrupts. The callback runs in the app task with the UI listener mutex `0x28175a08` held. See
  [midi.md](midi.md) for a use.
- **TaskManager.** [verified offline] A job `{link, link, manager, fn}` is queued with `0x281092e8` (PRIMASK and a
  semaphore post, so interrupt-safe, never queued twice); the manager's runner `0x2810925c` runs the jobs one at a
  time with the manager's mutex held. One TaskManager was found, `0x282006f4` (init `0x2810923c`; its only caller
  found is the message layer's set-up `0x2810be98`), and task 8 runs it. The message router `0x282002c8` and every
  message port queue their jobs on it (each port's job gets the manager in `msgStreamPort_init` `0x2810b7f4`):
  the editor session server `0x280e9080` (stream port 0xED, task 18), the stream multiplexer `0x280e927c` (port
  0xEF, task 17) and the notify server `0x280ebb1c` (port 0xF0, task 19). So a job that blocks stalls every editor
  port.
- **Worker pools.** [verified offline] `0x280e93fc` starts a pool task from an object (+0x18 semaphore of up to 60
  jobs, +0x24 stack, +0x28 size, +0x2C priority, +0x3C id, +0x40 name): "Requests" (`0x281c5674`, 24),
  "Notifications" (`0x281c5620`, 24), "Event Dispatcher" (`0x281c3b08`, 61). Each runs one job at a time.

### Interrupts

- **One priority.** [verified offline] The vector table is at `0x10000000` (57 entries). No NVIC priority write was
  found, so every interrupt and SysTick run at priority 0 and never nest; PendSV is set to the lowest priority.
  The MemManage, BusFault and UsageFault handlers are not enabled, so faults go to HardFault (below). NMI, SVC,
  DebugMon and every unused interrupt stop the core (`0x100001bc`). `0x100024d8(irq, on)` is the only NVIC access
  found.
- **In use:**
  - IRQ1, M0 core doorbell `0x100024fc`: posts the mailbox semaphores, `0x1008028c` (the IPC receive task, 4) and
    `0x1008029c` (a waiting sender). See [m0_usb.md](m0_usb.md).
  - IRQ2, GPDMA `0x100053e8`: calls the channel callbacks (table `0x10081b44`, arguments `0x10081b64`) with PRIMASK
    set; the SPIComm link's completion callback is one of them.
  - IRQ6, SDIO (eMMC) `0x10004a94`: posts `0x1008070c` / `0x10080714`.
  - IRQ7, LCD `0x10003264`: the frame swap, posts `0x10080590`.
  - IRQ12, TIMER0 `0x10009a14`: the callback table above. IRQ13..15 have handlers of the same shape (`0x10009a3c`,
    `0x10009a64`, `0x10009a8c`) that never fire: TIMER1 runs without a match interrupt and TIMER2 / TIMER3 are
    never started.
  - IRQ24..27, USART0 / UART1 / USART2 / USART3 (`0x1008979c`, `0x1008983c`, `0x100898dc`, `0x1008997c`, in segment
    1): received bytes go to a ring and post the port's receive semaphore; transmit-empty posts its send semaphore.
    The port states start at `0x100805a0`, 0x34 bytes each (+0 ring buffer, +4 size, +0x10 write index, +0x14 read
    index); USART0's receive ring is 512 bytes at `0x10080330`. USART0 is the front panel (task 7), UART1 MIDI DIN
    (22), USART2 the log (1), USART3 L6 Link (24). The writer is `0x10003bfc(port, buf, n)`, 16-byte bursts per
    transmit-empty.
  - SysTick, the 10 us tick `0x10089520`; PendSV, the switch.

### Faults and the log

- **A fault freezes the M4.** [verified offline] HardFault `0x100001c0` picks the faulting frame (main or process
  stack, by EXC_RETURN bit 2) and jumps through the segment-0 thunk `0x10011790` to the app's handler `0x28109d2c`,
  which copies the eight stacked words (r0-r3, r12, lr, pc, xPSR) into a 32-byte local on the main stack and then
  branches to itself. Nothing is logged and nothing resets. HardFault outranks every interrupt and PendSV, so the
  screen, the switches and the editor link all stop; the M0 core keeps running.
- **No watchdog.** [verified offline] No access to the windowed watchdog (`0x40080000`) was found in any segment. A
  fault or a task that never blocks hangs the unit until power-off.
- **For a debugger.** [verified offline] When the fault came from a task, the 32-byte copy sits just below the main
  stack top `0x100011e0` and the original frame is on that task's stack.
- **The log.** [verified offline] `0x28109430(fmt, ...)` is a printf. It does nothing while the gate byte
  `0x281fdd99` is 0; log_init `0x2810952c`, called early by app_main, sets it to 1, so logging is always on. Each
  line gets the prefix "NN|" (the current task id, two digits) and is formatted into one static 128-byte buffer
  `0x281ffdc0`; then, under PRIMASK, it is appended to an 8 KB byte ring (header `0x281ffda0`, storage
  `0x281fdd9c..0x281ffd9c`), with CR LF when the byte `0x28109640` is set. When the ring has no room the line is
  dropped and the ring-full flag `0x281ffd9c` is set. Either way the semaphore `0x281ffe40` is posted.
- **Log output.** [verified offline] Task 1 sends the ring in pieces of up to 128 bytes on USART2 at 115200 baud;
  after a full ring it sends a short marker line and empties it. The error reporter `0x28109a84(code, file, line)`
  turns an error code into text and logs it; the assert helper `0x28109ce8` logs too. An editor service returns the
  last formatted line ([editor_protocol.md](editor_protocol.md)).
- **Reading the log without a cable.** [verified offline; verified on a unit: 73 lines read back] The ring keeps the
  most recent 8 KB of log text in RAM even after task 1 has sent it, so a read-only memory read of
  `0x281fdd9c..0x281ffd9c` shows recent "NN|text" lines, errors and asserts included. The header `0x281ffda0` (0x20
  bytes) holds the storage address, the size `0x2000`, two positions modulo the size and four byte counts since
  boot [verified on a unit: all equal on a drained ring that had not wrapped]. On an idle unit most lines are one
  three-line end-of-file error per editor message stream each time an editor session closes [verified on a unit:
  three closed sessions added six].
- **Logging rule.** [verified offline] The formatting happens in the shared buffer outside the critical section, so
  two tasks that log at the same moment can mix their lines. Log from tasks, not interrupts, and keep lines short.

### What is safe from where

- **From an interrupt** [verified offline]: semaphore post, condition broadcast, mutex unlock, task start, the
  PRIMASK helpers, tick and micros reads, `app_postWork`, TaskManager schedule.
- **From a task only:** mutex lock and try-lock, semaphore wait, condition wait and join (from an interrupt they
  return at once without waiting), sleep, and the log. Sleep never belongs in an interrupt: it has no interrupt
  check and would put the interrupted task to sleep.
- **An interrupt handler a feature adds** should not use the FPU [verified offline]: the kernel's "in an interrupt"
  test `0x100891d0` is true only while CONTROL reads 0. A handler's first FP instruction sets CONTROL.FPCA (lazy
  stacking stays on: no write to FPCCR was found), so after it the handler counts as a task and the task-only calls
  would try to block.
- **Who holds which lock** [verified offline]: the HelixCore lock (`dsp_model_lock`, core+8, recursive, taken by
  every HelixCore call) is taken by the app task (27), the editor session (18), the Requests worker (31; an editor
  0x15 write of the edit buffer rebuilds the preset and holds it throughout, see
  [editor_protocol.md](editor_protocol.md)), the DSP receive tasks (13, 14: the meter callback, see
  [tuner_meters.md](tuner_meters.md)) and the render task (3) while building the NAM meter. The UI listener mutex
  `0x28175a08` is taken by the app task while it drains work and by `ui_postEvent` `0x2808b668`, which runs the UI
  listeners in the posting task: the scan task (6), the front-panel receive task (7), the MIDI receive callbacks
  (the global CC map `0x280c7d98`, under the MIDI mutex `0x281b8844`; they run in the IPC receive task 4 for USB
  MIDI and in task 22 for DIN) and the UI event set-up. The preset mutex `0x281ee44c`: preset load, save and delete
  ([preset_load_save.md](preset_load_save.md)). `gui_lock` `0x28178e6c`: widget code. The back-buffer mutex
  `0x2817590c`: painting. The DSP-manager mutex `0x28156d20`, the port mutexes and the cache mutex (context
  +0xA498): whoever sends to a DSP.
- **Lock order.** [verified offline: a call-graph search from all 126 callers of `dsp_model_lock`, over direct
  calls; the only indirect calls made under that lock are the notice callbacks, which only copy into the event bus]
  The orders found are:
  - MIDI mutex, then listener mutex: the CC map's pedal post (`0x2808c140`). No code found that holds the listener
    mutex takes the MIDI mutex.
  - MIDI mutex, then preset mutex, then HelixCore: the CC 74 save (`0x28104618` -> `0x281071ac`). It releases them
    all and then posts a preset event on the event bus (`0x280f7cf0`); no path from it to the listener mutex was
    found.
  - listener mutex, then preset mutex or HelixCore: switch handlers (task 6) and app work (task 27), for example a
    preset load from a footswitch or the MIDI worker.
  - preset mutex, then HelixCore: preset loads.
  - HelixCore, then DSP manager / port. The DSP receive tasks run their notify callbacks with no DSP-manager lock
    held, so the meter callback takes HelixCore without holding a DSP lock.
  - No path was found that holds HelixCore and then takes the listener mutex.
- **Rule:** take them in the order MIDI, listener, preset, HelixCore, DSP manager / port, and never take one of them
  while holding a later one in that list. One stock path takes HelixCore before the preset mutex (a save to another
  slot, which calls the preset load under HelixCore); see [preset_load_save.md](preset_load_save.md) for how to stay
  clear of it.

## Where to run feature code

- **Default: `app_postWork`.** From any task or interrupt; the callback runs in the app task (59) with the listener
  mutex held, where HelixCore and UI calls are fine. Keep each item short: footswitch handling and the screen wait
  behind it.
- **UI listeners** run in whichever task posts the event (scan task 6, the panel receive task 7, the app task 27,
  MIDI receive in task 4 or 22), so a slow listener stalls the switch scan or the panel link.
- **Editor commands.** Sync handlers run in the editor session task (18, priority 25). The stream heartbeats come
  from the message layer (tasks 8 and 9), so a blocked handler stops only its own stream's commands, but it should
  still not block. Long work goes to the Requests worker (31), as the stock async commands do
  ([editor_protocol.md](editor_protocol.md)). A TaskManager job must never block: task 8 runs every port's jobs.
- **DSP receive callbacks** (tasks 13 / 14): never block in them and never take the HelixCore lock there. The
  receive task is what lets a lock holder's DSP sends complete. Hand the work to `app_postWork` instead. The render
  task should not wait for the HelixCore lock either: a rebuild holds it for a long time and the screen stops.
- **App-side change events:** subscribe to the app event queue with `0x280f823c(fn, ctx)`; the listener runs in task
  30 (priority 61), one event at a time, so it must be short.
- **Periodic work:** a sleep loop of 1-10 ms in its own task, or a software timer (1 ms steps; the callbacks run in
  task 23 at priority 16 under the timer mutex, so they must be short and must not block). For a hardware tick,
  TIMER2 or TIMER3 (rule above).
- **A new task:** three slots are free. Priority 16-24 for background work (below the editor and the UI, above the
  clock workers); 59 or more only for a task that is blocked nearly all the time; never above 65 (70 is the DSP
  link). It must block (sleep or wait) on every pass. Stack 0x400 or more (0x48 bytes more if it uses the FPU), in
  free SDRAM (`0x29900000..`) or the segment-1 tail (see [memory.md](memory.md)).
- **Time:** `sleep(us)` has 10 us steps; measure with micros (TIMER1).
- **Testing risky code:** a fault is a silent freeze with no watchdog, so check progress with the log (USART2,
  115200, or the RAM ring) or with memory read-backs.

## Open questions

1. **How often ticks are lost.** Unit, read-only: read the tick `0x10086200` (8 bytes) and TIMER1's count
   `0x40085008` (4 bytes) back to back, wait 60 s, read both again. Lost ticks = (TIMER1 difference, modulo 2^32) /
   10 minus the tick difference. Zero to a few means no loss; a steady shortfall means ticks are lost, at that
   fraction. Repeat with HX Edit connected and while switching presets.
2. **The tick's real CPU share.** No read-only measure exists (CYCCNT is stopped, and its sum counts elapsed cycles
   anyway). A test build with time stamps in the idle task or the context switch would settle it against the
   modelled 20-24%.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100001bc` | defaultHandler | H | bkpt; b . for NMI, SVC, DebugMon and all unused IRQs |
| `0x100001c0` | hardFault | H | (see the note) |
| `0x100024d8` | nvic_enable | H | (irq, on): sets the ISER / ICER bit; the only NVIC access found in the M4 code (no priority write found: all IRQs and SysTick at 0) |
| `0x100024fc` | irq_m0app | H | IRQ1, M0 doorbell: clears the event; posts 0x1008028c (IPC receive task 4) when the M0 -> M4 mailbox holds a message, 0x1008029c (waiting sender) when the M4 -> M0 mailbox was read; stops the M4 if a read counter is ahead of its written counter |
| `0x10002c7c` | spiComm_parseRx | M | SPIComm rx handler for one 1 KB frame; swaps halfwords of header/trailer; runs under PRIMASK |
| `0x10002edc` | spiComm_buildTxFrame | H | 1 KB frame {0xfacef00d, seq<<24/chan<<16/words, payload, 0xd00fecaf at end} |
| `0x10003264` | irq_lcd | H | IRQ7: LCD frame swap, posts 0x10080590 |
| `0x10003bfc` | uart_write | H | (port 0..3, buf, n): writes 16-byte bursts to THR (table 0x1000c020: USART0, UART1, USART2, USART3) after each transmit-empty semaphore |
| `0x10004a94` | irq_sdio | H | IRQ6: eMMC interrupt, posts 0x1008070c / 0x10080714 |
| `0x100053e8` | irq_gpdma | H | IRQ2: clears channel status, calls per-channel callback table 0x10081b44 (args 0x10081b64) with PRIMASK set |
| `0x10005d50` | spiLink_dmaDone | H | SSP DMA completion callback: posts ctx+0x44 (wakes task 10/11) |
| `0x10005d58` | dspSpiLink_task | H | tasks 10 / 11 (prio 70): per completed 1 KB block flips the buffer index, runs the receive handler (ctx+0x1c) on the block just received and the transmit builder (ctx+0x24) on the next transmit block, then queues the next pair |
| `0x10005e68` | dspSpiLink_open | H | (link 0/1): pins, SSP0 (link 0) or SSP1 (link 1) 16-bit 20 MHz, two mutexes, 500 us settle |
| `0x10006190` | dspSpiLink_setRxHandler | H | (link, fn, arg) -> ctx+0x1c/+0x20 under mutex ctx+0x10 |
| `0x100061c4` | dspSpiLink_setTxBuilder | H | (link, fn, arg) -> ctx+0x24/+0x28 under mutex ctx+0x10 |
| `0x100067ac` | midiDin_rxTask | H | task 22: reads UART1 bytes, echoes each one when the soft-thru flag 0x10083f08 is 1, parses them with 0x10006f28 into 0x10082c68 and calls the registered receive callback (0x10082cf0, the MIDI manager's 0x28110104) |
| `0x10006ac0` | l6LinkBC_watchdog | H | every 100 ms: gap since last link byte (u64 0x10084340) > 650 ms while flag 0x10084348 = 0 -> flag 1, cb(0); gap <= 650 ms while flag 1 -> flag 0, cb(1); cb at 0x10083f0c |
| `0x10006b44` | l6LinkBC_rxTask | H | UART 3 bytes -> MIDI byte parser 0x10006f28 -> ring 0x285a3410 (4 x 0x50 B), signals semaphore 0x10084320 |
| `0x100072bc` | l6Link_onTopologyTimer | H | timer callback: calls the app callback (+0x140) with event 0 |
| `0x100072e8` | l6Link_truncateDevices | H | (n<=4) clears device records from n on, sets count n, restarts the 2 s topology timer 0x28082654 |
| `0x100073a4` | l6Link_rxTask | H | task 26: channel messages go to the unit whose address is the channel (its +4 handler), Line 6 SysEx to the unit matched by address, product and subtype (its +0 handler), then app event 1; also handles identity replies and discovery |
| `0x100091ec` | variaxDrv_rxTask | H | Packet type 1 = connection status (sends 07 00 2A 01 on connect, calls status cb); type 3 = MIDI bytes -> parser -> message cb |
| `0x10009934` | timer_startPeriodic | H | (ms, n): NVIC on, PR = 204*ms-1, MR0 = 999 -> one interrupt every ms milliseconds |
| `0x10009a14` | irq_timer0 | H | IRQ12-15 share the shape (0x10009a3c/64/8c): clear IR, call table 0x100855fc\[n\](0x100890fc\[n\], 0x1008560c\[n\]) |
| `0x10009a64` | irq_timer2 | H | IRQ14: writes IR = 4 (the MR2 flag, not MR0) and calls callback slot 2 if set; no code found that starts TIMER2 |
| `0x10009a8c` | irq_timer3 | H | IRQ15: writes IR = 8 and calls callback slot 3 if set; no code found that starts TIMER3 |
| `0x10009ab4` | timer_setCallback | H | (cb, arg, n): hardware timer callback slot |
| `0x10009ae4` | softTimer_task | H | task 23, prio 16: each TIMER0 post advances manager 0x10085e24 by 1 ms and fires due timers |
| `0x10009b60` | timers_init | H | TIMER0 1 ms with callback 0x10009b10 (posts 0x1008561c), TIMER1 free-running at 1 MHz |
| `0x10009b9c` | softTimer_add | H | (timer, ms, cb, arg): creates and starts a timer on manager 0x10085e24; callers found 0x100072e8 and 0x1000764e (L6 Link) |
| `0x10009bcc` | micros | H | TIMER1 counter, 1 us, 32-bit free-running (veneer 0x28156d10) |
| `0x1000a13c` | ecomDrv_task | H | task 16: runs the queued read (0x1000b6dc) or write (0x1000b6ec); polls every 5 ms for 10 rounds after a request, otherwise every 500 ms |
| `0x1000c460` | timer_regTable | H | TIMER0..3, 0x1c B each: IR, TCR, TC, PR, MCR, MR0 addresses + IRQ number (12..15) |
| `0x1000cc74` | dspMgr_rxThread | H | token replies also go to listener nodes {token, cb, arg, oneShot, next} at ctx+0x24C (one-shot ones unlinked and freed to the pool ctx+0x228); stock code never adds one |
| `0x10080330` | g_uart0RxRing | H | 512-byte receive ring of the panel link (holds the last ~32 panel messages) |
| `0x100805a0` | g_uart0State | H | UART0 driver state, 0x34 B: +0 rx buffer (0x10080330), +4 size (0x200), +0x10 write index, +0x14 read index, +0x30 error flag |
| `0x10086200` | os_tick64 | H | 64-bit 10 us tick count |
| `0x10086208` | os_cycSnapshot | H | last DWT CYCCNT read by the tick; on the unit 0x40000000 = frozen counter |
| `0x10086210` | os_cycSum64 | H | sum of CYCCNT deltas per tick; stuck at 0x40000000 on the unit (TRCENA off) |
| `0x10086268` | os_idleTcb | H | -> TCB 40 (0x10086a00) |
| `0x1008626c` | os_runList | H | head of the priority-sorted list of all used TCBs (next at +0x2C) |
| `0x10086270` | os_taskCount | H | used TCBs: 37 on the unit (3 free of 40) |
| `0x10086274` | os_currentIdx | H | index of the running task (40 = idle) |
| `0x10086280` | os_tcbTable | H | 41 records of 0x30 bytes (slots 0..39, idle 40): +0 SP, +4 stack top, +8 base (guard 0xdeadbeef), +0xC wait object (-2 sleeping), +0x10 id, +0x14 flags (1 used, 2 ready, 4 exited), +0x18 / +0x1C prio, +0x20 entry, +0x24 wake tick, +0x28 user word, +0x2C next |
| `0x10088a30` | os_entry | H | fills the first stack with 0xff, PendSV priority 0xFF (SHPR3), PSP, os_init(boot 0x2811525d), CONTROL=2, starts task 0 |
| `0x10088ab0` | os_pendSV | H | context switch: r4-r11 (+s16-s31 if FP used) on PSP, SP to TCB+0, picks next via 0x10089644 |
| `0x10088b1a` | os_idle | H | idle task body: b . (no WFI) |
| `0x10088c1c` | os_taskExit | H | where every task's entry returns: clears READY, sets exited, wakes the tasks joined on it, pends PendSV |
| `0x10088c80` | os_setUserWord | H | (id, value) -> TCB+0x28 (veneer 0x28156c48) |
| `0x10088c98` | os_getUserWord | H | (id) -> TCB+0x28, 0 if id > 39 (veneer 0x28156808) |
| `0x10088cb4` | os_taskCreate | H | (entry, prio, stack, size, arg) -> id; stack filled with 0xff; task NOT ready until os_taskStart; no free TCB of 40 -> cpsid i; bkpt (veneer 0x28156770) |
| `0x10088d38` | os_taskReap | H | (id): frees an exited TCB (flags 5 -> 0); -1 otherwise |
| `0x10088d80` | os_taskSetEntry | H | (id, entry, arg): -1 if READY, else rebuilds the start frame and clears exited; Thread objects use it before start (veneer 0x28156790) |
| `0x10088de0` | os_tickLo | H | low word of the 10 us tick (veneer 0x28156c78) |
| `0x10088dec` | os_uptimeUs | H | 64-bit tick*10 = microseconds (veneer 0x28156988) |
| `0x10088e0c` | os_taskJoin | H | (id): waits (untimed) until the task exits; -1 if already exited; 0 in an ISR or for self |
| `0x10088e94` | os_currentId | H | current task index, -1 in an ISR (veneer 0x28156a68) |
| `0x10088fb8` | os_sysTickSetup | H | (MHz, 10): SysTick LOAD = MHz x 10 - 1 on the core clock (10 us tick), TICKINT; sets DWT CYCCNTENA (no write to DEMCR.TRCENA found) |
| `0x1008910c` | mutex_init | H | PODPlay Mutex.c init -> os_mutexInit (veneer 0x28156cc8) |
| `0x10089148` | mutex_lock | H | PODPlay Mutex.c lock: os_mutexLock; on error logs -38 (file Mutex.c, line 20) via 0x28109a84 and returns without the lock (veneer 0x281567e0) |
| `0x10089168` | mutex_unlock | H | PODPlay Mutex.c unlock (veneer 0x281569f8) |
| `0x10089174` | os_semCreate | H | (sem, init, max) -> os_semInit (veneer 0x28156750) |
| `0x100891b8` | os_irqSave | H | PRIMASK set, returns 1 if interrupts were on (veneer 0x28156b00) |
| `0x100891c8` | os_irqRestore | H | cpsie i if arg != 0 (veneer 0x28156958) |
| `0x100891d0` | os_inIsr | H | clz(CONTROL) >> 5: true only while CONTROL is 0, so a handler that has used the FPU (FPCA = 1) counts as a task |
| `0x100891dc` | os_mutexInit | H | {owner 0, count 0} |
| `0x100891e8` | os_mutexLock | H | recursive {owner, count}, no timeout; from an interrupt returns -1; a busy mutex makes the caller wait (record +0xC = the mutex); no priority inheritance (veneer 0x28156758) |
| `0x10089258` | os_mutexTryLock | H | takes it if free or own (count+1), else -1; ISR -> -1 (veneer 0x28156c90) |
| `0x1008929c` | os_mutexUnlock | H | count-1; at 0 hands it to the first waiter in run-list order (highest prio) with count 1 and PendSV; in an ISR no owner check (veneer 0x28156980) |
| `0x1008931c` | os_semInit | H | (sem, max, init): max 0 means 0xfffffffe; count = min(init, max) |
| `0x10089334` | os_semWait | H | count>0 -> count-1; else wait untimed; ISR -> -1; failed wake check -> cpsid i; bkpt (veneers 0x28156aa0, thunk 0x10089180 / 0x281567c0) |
| `0x10089390` | os_semPost | H | wakes the first (highest-prio) waiter without counting, else count+1 capped at max; ISR-safe (veneers 0x281568f0, thunk 0x10089184 / 0x281568a8) |
| `0x100893ec` | os_semCount | H | returns the count (veneer 0x28156b08) |
| `0x10089400` | os_condInit | H | returns 0 (cond holds no state; its address is the key) (veneer 0x28156a30) |
| `0x10089404` | os_condWait | H | (cond, mutex): caller must own mutex; saves its count, releases (hands to a waiter), waits untimed, retakes, restores count; ISR -> -1 (veneer 0x281567f8) |
| `0x100894d4` | os_condBroadcast | H | wakes every task waiting on cond; PendSV if any; ISR-safe (veneer 0x28156b20) |
| `0x10089520` | os_sysTick | H | cycle model on the unit state: 405-487 cycles a tick (20-24% of 2,040), 450-530 with wake-ups; CYCCNT sum = elapsed cycles, not busy time |
| `0x100895b8` | os_buildRunList | H | links every used TCB via +0x2C sorted by +0x1C descending, ties by TCB index; head 0x1008626c, count 0x10086270 |
| `0x10089644` | os_pickNext | H | halts if the outgoing task's guard 0xdeadbeef is gone; runs the first READY task of the run list, else idle (40) |
| `0x100896cc` | os_taskStart | H | (id): sets READY if used and not exited, PendSV; no ISR check, PRIMASK only (veneer 0x28156ac8) |
| `0x1008971c` | os_sleepUs | H | sleeps ceil(us / 10) ticks (at least 1) from now; task only (it has no interrupt check); the scan task's sleep(10000) is 10 ms (veneer 0x28156af0) |
| `0x28082654` | l6Link_timeoutTimer | H | the only software timer found: 2000 ms, callback 0x100072bc (stops itself, calls the L6 Link client callback +0x140 with an empty message) |
| `0x28089844` | uiDisplay_panelSendTask | H | task 2, the ring / strip sender: waits on sem 0x281752fc; sends dirty ring records as type 3 (12 bytes) and dirty strip records whole as type 2 to the panel MCU |
| `0x28089e60` | uiDisplay_renderTask | H | GUI paint loop: waits sem 0x281752e8, paints first visible layer node (list 0x281739e0) and view node (list 0x28175908) into back buffer, flips |
| `0x2808a17c` | uiDisplay_setLedRingColor | H | (fs<12, 0x00BBGGRR): stores R,G at +8 and B at +0xa of the ring record, marks dirty, signals the strip task (sem 0x281752fc) |
| `0x2808a1d8` | uiDisplay_setLedRingMode | H | (fs<12, m): m 0->code 1 (off), 1->2 (lit), 2->6, 3->10 at record +1, marks dirty, signals |
| `0x2808b668` | ui_postEvent | H | synchronous dispatch to listeners of event class; drops classes 1,2,6 while \[0x28177adc\] |
| `0x2808b788` | ui_panelCommTask | H | uiEvent.c task prio 0x41: reads uiComm 0x10002754, posts type-1 messages as events |
| `0x2808b8c0` | ui_inputScanTick | H | 10 ms: footswitch scan 0x2808b7e0, detect inputs 0x2808b6c0, volume pot (0x100065f4 / 1023 -> class 4 code 0), expression pedals (class 6) |
| `0x2808c140` | ui_postPedalFromMidi | H | (pedal, value 0..127): class-6 event {6, pedal, value/127.0} via ui_event_post; tail-called by the MIDI CC map at 0x280c8262 |
| `0x2808ff54` | app_task | H | task 27, prio 59: created with entry 0 by app_taskSetup, entry set by app_init; runs app_postWork items |
| `0x28090ea0` | app_busSubscriber | H | event-bus subscriber (task 30): switch on bus type 0 preset events, 1 core notices, 2 setting notices, 3 Variax, 4 controller model, 5 footswitch model |
| `0x28092fac` | app_postWork | H | Queue a signal {link,link,callback} on the app work list 0x2817f2b4 and wake sem 0x2817f2a8 unless already queued |
| `0x2809c2cc` | hotkey_task | H | task 21: ring records -> HID reports {modifier byte, usage = table 0x2809c5f0\[key\] = key+3} via 0x281109fc / 0x28110a4c |
| `0x2809c660` | midiClkIn_drain | H | task 32: 8-byte events {port, kind 0..3, -, -, u32 time} -> 0x2811193c / 0x281119b4 / 0x281119f0(time) / 0x28111978 on clock-in instance +0x24 (port 0) or +0x24c (port 1) |
| `0x2809c730` | midiClk_timeoutTask | H | every 500 ms sends event 9 (uptime us) to every tracker (0x281118e8) |
| `0x2809c788` | midiClk_notifyTask | H | ring 0x28196a18 (12-B {port, -, event{kind, -, value}}): tracker kind 0/2 -> list 0, 1 -> list 1, 3 -> list 2, 4 -> list 3 with tenths/10 as float |
| `0x2809cc8c` | midiClkSend_task | H | F8 to USB (+0x290) / DIN (+0x291) every period; skips missed ticks; os_sleepUs(due-now); sem wait when both off |
| `0x280a1e58` | cc_waitTask | H | 1 ms task (prio 0x10): counts instant wait timers down and fires the expired instant command |
| `0x280c7d98` | midiIO_globalCC | H | global CC map (cases 1..0x51): CC 1-3 pedals, 49-59 key ring, 60-67 looper / tap, 68 tuner, 69 snapshot, 71 footswitch mode, 72 preset up/down, 74 save, 75-80 parameters, 81 page step |
| `0x280dd590` | tempoLed_task | H | task 29: every 1 ms, while the app is ready, flash flag 0x281b9b40 is set and FS12's function type is 1, switches ring 11 lit / off every half beat (period in ms at 0x281b9b3c); ring off while overlay 1 or 2 shows |
| `0x280e9080` | appEditServer_start | H | stream port 0xED server (editor) |
| `0x280e927c` | msgPortMux_start | H | stream port 0xEF server (librarian/updater/identity) |
| `0x280e93fc` | workerPool_start | H | (pool): semaphore +0x18 (up to 60 jobs), creates task 0x280e9888 with priority +0x2C, stack +0x24 / +0x28, id +0x3C, name +0x40; pools Requests 0x281c5674 (24), Notifications 0x281c5620 (24), Event Dispatcher 0x281c3b08 (61) |
| `0x280e9888` | usbRequests_workerTask | H | waits on its job semaphore (untimed), pops one job, runs it to the end; jobs run one at a time |
| `0x280e9e10` | bandstationMsgServer_task | H | accept loop, then session |
| `0x280ebb1c` | notifyServer_start | H | stream port 0xF0 |
| `0x280f7cf0` | evq_post | H | (kind, data, size): copies the data into a node from the bus arena and queues it (item type 2, kind in the payload) on the event container 0x281db354; dropped when the arena has no room |
| `0x280f7d64` | evq_task | H | task 30: waits +0x2c, pops items, calls the handler (+0x14 = 0x280f8004), frees the item |
| `0x280f8120` | bus_init | H | event bus 0x281db354: stack arena 0x281d8b28 (0x2800, pool 0x281db348), task stack 0x1400 prio 0x3D; event arena 0x281d5728 (0x3400), heap 0x281d56fc (+0x14 size, +0x18 buffer, +0x1C carved), pool 0x281d571c |
| `0x280f823c` | evq_subscribe | H | (fn, ctx): adds a listener; fn(ctx, payload) runs in task 30 for every posted event (event kinds 0..5) |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x281071ac` | preset_saveLocked | H | (lock order) preset mutex 0x281ee44c around market info, file write and raw write (each takes the HelixCore lock inside); no UI post |
| `0x2810910c` | softTimer_create | H | (timer, mgr, cb, arg...): init fields, link |
| `0x2810916c` | softTimer_stop | H | unlinks a timer |
| `0x281091a4` | softTimer_start | H | (timer, interval64): links into the manager's active list |
| `0x2810923c` | taskMgr_init | H | (mgr): sem +0xc, mutex +4, job list +0x1c; only caller found the message layer set-up 0x2810be98 (one TaskManager, 0x282006f4) |
| `0x2810925c` | taskMgr_run | H | waits the manager sem, then runs every queued job's fn with the manager mutex held |
| `0x281092e8` | taskMgr_schedule | H | PODPlay TaskManager: queue a job {link,link,mgr,fn} once, under PRIMASK, and post the manager sem; ISR-safe |
| `0x28109340` | log_task | H | task 1: waits 0x281ffe40, sends the log ring in pieces of up to 128 bytes on USART2 (0x10003bfc, port 2); after a full ring sends a short marker line and empties the ring |
| `0x28109430` | log_printf | H | %02d/+task id + text (<=0x80) into 0x281ffdc0 when 0x281fdd99 set; len 0x28200054, pending flag 0x28200058; also queued to a ring 0x281ffda0 |
| `0x2810952c` | log_init | H | opens USART2 at 115200, sets up the 8 KB ring 0x281ffda0 on 0x281fdd9c and sem 0x281ffe40, creates and starts task 1 (prio 65, stack 0x281ffe50, 0x200), sets 0x281fdd99 = 1; called early by app_main |
| `0x28109a84` | log_error | H | (code, file, line): maps the error code to a text (jump table) and prints it through log_printf; returns the code |
| `0x28109d2c` | app_hardFault | H | copies the 8 stacked words (r0-r3, r12, lr, pc, xPSR) to a 32-byte local on the MSP, then b . forever; no log, no reset |
| `0x2810b7f4` | msgStreamPort_init | M | (port,link,buf,0x200,0x100) |
| `0x2810be48` | msgLayer_task | H | task 8, prio 60: starts task 9 then runs TaskManager 0x282006f4 forever |
| `0x2810be78` | msgLayer_tick | H | task 9, prio 30: every 200 ms 0x2810a544(0x28200280, 200) |
| `0x2810f778` | ecomUsb_task | H | task 5: runs the ECOM requests queued by the channel-2 handler 0x2810f6f0 with the ECOM driver and answers the M0 on channel 2 |
| `0x2810f9c4` | ipc_rxTask | H | M4 IPC receive task 4 (prio 65): reads the header and calls the channel's handler (channels 0..5) with the dispatch lock held; a message on a channel with no handler stops it for good |
| `0x281107a8` | usbMsgChannel_task | H | task 12: drains outgoing editor messages (0x28109e24) into bulkUsb_send (IPC channel 3), then runs the completion callbacks; waits while the host does not read 0x81 |
| `0x281118e8` | clkIn_broadcastTime | H | sends event 9 {time} to every listener of the clock-in registry 0x282c5420 (when both enable bytes set) |
| `0x2811525c` | app_main | H | boot task entry (slot 0, prio 1): start-up steps, panel and partition checks, power-on mode dispatch (0x28115a74), the app; then sleeps 1 s at a time forever; also looks up the boot pictures by name |
| `0x281567e0` | veneer_mutex_lock | H | veneer to 0x10089149; paired with unlock around store critical sections |
| `0x281569f8` | veneer_mutex_unlock | H | veneer to 0x10089169 |
| `0x28156cc8` | veneer_mutex_create | H | ldr.w pc veneer to 0x1008910d; used once per mutex object before lock/unlock |
| `0x28175a08` | g_listenerMutex | H | UI listener mutex: taken by ui_postEvent 0x2808b668 (listeners run in the posting task) and by the app task while it runs app_postWork items |
| `0x28178e6c` | g_guiMutex | H | gui_lock: the widget code's mutex |
| `0x28185324` | g_fsFunctionTable | H | per-switch function table: +4+2*fs u8 type, +5+2*fs u8 argument (preset / snapshot number for 0xd / 0xe); setter 0x280b3050(table, fs, type) accepts 0xc on any number of switches; getter 0x280b3048 |
| `0x281b9b3c` | g_tapPeriodMs | H | TAP blink period in ms, read by task 29 0x280dd590 |
| `0x281b9b40` | g_tapFlashOn | H | u8 TAP flash flag: set by 0x280dd6dc, cleared by 0x280dd73c; task 29 blinks ring 11 while it is set |
| `0x281db354` | g_eventContainer | H | helix-common hd_container: +8 init flag, +9 started, +0xc dispatch queue, +0x40 allocator |
| `0x281ee44c` | g_presetMutex | H | recursive mutex at preset manager 0x281e8f58 + 0x54f4, held by load (0x28106e50), save (0x281071ac), delete (0x2810732c) |
| `0x281fdd99` | g_logEnabled | H | u8 log gate, 1 after log_init |
| `0x281ffda0` | g_logRing | H | header (0x20 bytes) of the 8 KB log byte ring 0x281fdd9c..0x281ffd9c: positions; ring-full flag 0x281ffd9c, run flag 0x281ffe4c, task id 0x281ffe48 |
| `0x282006f4` | g_msgTaskManager | H | the only TaskManager; run by task 8; router 0x282002c8 and every MsgStreamPort queue jobs on it |
