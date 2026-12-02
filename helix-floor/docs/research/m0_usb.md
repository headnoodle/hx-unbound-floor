# M0 core: USB device, USB audio, inter-core IPC

The Floor's main processor has a second, small Cortex-M0 core. In firmware 3.80.0 its program is segment 3 of Entry 0
(`0x20000000..0x200066c4`, AHB SRAM), and it runs the whole USB device: enumeration, the vendor bulk pipe HX Edit
uses, USB audio, USB MIDI and a HID keyboard. No M4 access to the USB controller was found; the M4 talks to the
M0 through two mailboxes. This note covers the M0's start-up and RTOS, the USB device and its descriptors, the
vendor requests, the audio path, the mailboxes and channels, MIDI and the keyboard, the ECOM bus behind the vendor
requests, and what a feature could use. Code is Thumb, so code addresses are even; add 1 to call one. Related notes:
[editor_protocol.md](editor_protocol.md) (what travels over the vendor bulk pipe), [midi.md](midi.md) (the M4's MIDI
side), [kernel.md](kernel.md) (the M4's RTOS). Nothing in this note was run on a unit; the M4 side was read where it
meets the M0.

## At a glance

```mermaid
flowchart LR
    host["USB host"] <-->|"if0 vendor bulk 0x01 / 0x81"| m0["M0 core<br/>USB0 driver, 11 threads"]
    host <-->|"if2 / if3 iso audio 0x03 / 0x83<br/>8 ch, 24-bit, 48 kHz"| m0
    host <-->|"if4 MIDI 0x04 / 0x84, if5 HID 0x85"| m0
    m0 <-->|"I2S0, slave<br/>one word at a time"| aud["audio side<br/>(8 slots a frame)"]
    m0 -->|"mailbox 0x2000c000"| m4["M4 main program<br/>IPC task 4"]
    m4 -->|"mailbox 0x2000c400"| m0
```

## Key facts

### Start-up and RTOS

- **Start-up.** [verified offline] The M4 brings the M0 up (`ipc.c`, `0x1000268c`): it holds the M0 in reset (RGU
  `0x40053104` bit 24), clears the M0 -> M4 mailbox, writes `0xffffffff` at `0x2000c404`, releases the reset and
  waits until the M0 clears that word. No M4 write to the M0's memory-map register (CREG M0APPMEMMAP `0x40043404`)
  was found, so the M0 starts from the chip's reset default or whatever the bootloader left there; [inferred] that
  is `0x20000000`, where its vector table is. The M0's reset (`0x200000c0`) sets its MSP (interrupt) stack at
  `0x2000c000`, zeroes its data `0x20006800..0x20009570`, fills that stack `0x2000be00..0x2000c000` with `0xff`,
  makes PendSV the lowest priority and starts its RTOS (`0x20000668`).
- **RTOS.** [verified offline] The same design as the M4's kernel: 12 thread slots of 0x30 bytes at `0x20006880`,
  a ready list sorted by priority (bigger runs first), recursive mutexes and counting semaphores with no timeout
  (`0x20004d40` lock, `0x20004df4` unlock, `0x20004e88` wait, `0x20004ee4` post). Create `0x200005d8(entry, prio,
  stack, size, arg)`, start `0x20005148`.
- **Tick.** [verified offline] The RIT timer (`0x400c0000`, set up by `0x200048ec`) counts to `0x7f7` and clears on
  the match, an interrupt every 2,040 of its clocks (ISR `0x200048d4`); SysTick is programmed but the RIT drives the
  tick. The 64-bit tick is at `0x20006800`. `0x20005194(n)` sleeps (n + 9) / 10 ticks. [inferred] With the RIT on
  the 204 MHz core clock that is a 10 us tick, as on the M4, and the sleep is in microseconds. (The M4 computes its
  core clock as 12 MHz x (PLL1 MSEL + 1) / 2, `0x100024b4`; the PLL is set before the app.) The words
  `0x20006808` / `0x20006810` are the same CYCCNT snapshot and sum as on the M4 kernel; the M0 has no cycle counter.
- **Threads.** [verified offline] 11 of the 12 slots are used:

  | Thread | Entry | Prio |
  |---|---|---|
  | EP0 control | `0x20001950` | 75 |
  | IPC receive | `0x20002ea0` | 65 |
  | audio restart | `0x20003780` | 20 |
  | vendor bulk OUT, MIDI OUT, MIDI IN, MIDI host watch, HID host watch | `0x200037e0`, `0x20003db8`, `0x20003b10`, `0x20003bb8`, `0x200041f8` | 15 |
  | USB state | `0x20000a20` | 10 |
  | main | `0x200047d0` | 1 |
  | idle | | 0 |

- **Interrupts.** [verified offline] The vector table at `0x20000000` has handlers for PendSV (`0x20000490`),
  IRQ1 M4 doorbell (`0x200049f4`), IRQ8 USB0 (`0x200014f8`), IRQ11 RIT, IRQ12..15 the timers and IRQ28 I2S0
  (`0x200046d4`). main sets the priorities: I2S0 0 (the most urgent), USB0 `0x40`, RIT `0xc0`. No code was found
  that enables the timer interrupts or fills their callback table (`0x20009530`); the M0 reads TIMER1's count
  (`0x200049e0(1)`, register table `0x20005854`) for its MIDI time stamps.
- **Interrupt masking.** [verified offline] The USB0 handler (`0x200014f8`) and the RTOS tick (`0x20004f54`) run
  their whole body with PRIMASK set (`0x20004d14` at entry, `0x20004d20` at exit), so the I2S interrupt waits for
  them despite its higher priority. [inferred, from the cycle model below] That wait is up to about 820 cycles
  (4 us) behind a USB interrupt. The I2S receive interrupt fires when 4 of its FIFO's 8 words are full, which leaves
  about 10 us before the FIFO is full: enough at 8 channels. Rule: keep any M0 interrupt work or PRIMASK section a
  feature adds to a few microseconds.

### Waiting for the M4 before USB

- [verified offline] main (`0x200047d0`) sets the interrupt priorities, starts the RIT and IPC, registers channels 0
  and 2, clears the M4 -> M0 mailbox (`0x20004b84`; this is the "M0 is up" answer the M4 waits for), then waits until
  the M4 has sent both system words on channel 0. Only then does it build the USB device (`0x20000bac`) and attach.
  After that main sleeps for good.
- [verified offline] The M4 sends word 0 = the serial number (`0x28115956`; the number is also kept at
  `0x282c5808`) and word 1 = 1 from the app's init (`0x28093a7c`) and at the end of the boot (`0x28115b20`), with
  `0x2810f604(type, value)`. So **the Floor appears on USB only once the M4 app is up**. The serial string is built
  from word 0: ten characters, decimal, right-aligned, space-padded.

### The USB device

- **Driver.** [verified offline] Its own driver for USB0 (no ROM stack), high speed. `0x20000f30` starts PLL0USB, the
  USB0 clock and PHY, resets the controller and sets device mode; queue heads at `0x20007000` (6 endpoints x 2),
  transfer descriptors from `0x20007300`. The ISR handles setup, completion, NAK, port change, reset, suspend and
  VBUS loss; no start-of-frame interrupt is enabled, so only the two iso completions per microframe carry audio
  work. The endpoint helpers serve endpoints 1..5.
- **State to the M4.** [verified offline] Channel 0, type 0, the value in the length field: 1 full speed, 2 high
  speed, `0xff` suspended, 0 VBUS / session gone. On 0 the state thread stops audio and re-opens bulk IN `0x81`,
  which wakes a writer waiting on it.
- **Control.** [verified offline] The EP0 thread offers every request to the class handlers first (room for 8; two
  registered: audio `0x200031fc`, HID `0x2000428c`), then standard requests (table `0x200055fc`), vendor requests
  to `0x20000a74`; other class requests stall. GET_DESCRIPTOR serves device, configuration (high- or full-speed by
  the port's speed), string and qualifier; there is no other-speed configuration.
- **Descriptors.** [verified offline] Static data in the image; only the serial string is patched at run time.
  Device `0x20005214`: USB 2.0, class EF/02/01 (interface association), EP0 64 bytes, VID `0x0e41`, PID `0x4248`,
  bcdDevice 2.00, one configuration (self-powered bit set, 100 mA).
  - **Full speed** (`0x20005234`, 32 bytes): only interface 0, vendor bulk `0x81` / `0x01` at 64 bytes. No audio,
    MIDI or HID at full speed.
  - **High speed** (`0x20005258`, 304 bytes, 6 interfaces):
    - if0 vendor (FF/00/00, "Msg Pipe"): bulk IN `0x81`, OUT `0x01`, 512 bytes.
    - if1..4 under one association, USB Audio Class 2.0. if1 Audio Control: clock source `0x10` (internal, fixed,
      no controls), input terminal `0x20` (8 channels), output terminal `0x40` fed by `0x20`; no feature unit, no
      interrupt endpoint.
    - if2 playback (host -> Floor), alt 1: PCM, 8 channels, 4-byte subslots, 24 bits; iso OUT `0x03`,
      asynchronous, 224 bytes, every microframe.
    - if3 capture (Floor -> host), alt 1: the same format; iso IN `0x83`, asynchronous, implicit feedback,
      224 bytes, every microframe.
    - if4 MIDI Streaming ("HELIX MIDI"): one embedded and one external jack each way, one cable; bulk OUT `0x04`,
      IN `0x84`, 512 bytes.
    - if5 HID keyboard (no boot subclass): report descriptor `0x20005714` (8 modifier bits and one key byte),
      interrupt IN `0x85`, 8 bytes, interval 8.
  - **Strings** (`0x20005388`): 1 "LINE 6", 2 "HELIX", 3 the serial, 4 "Msg Pipe", 6 "HELIX Audio", 7
    "HELIX MIDI"; 5 and 8 exist but no descriptor uses them.
  - The playback stream is linked to an input terminal typed as a microphone and capture to an output terminal
    typed as a speaker, rather than USB-streaming terminals. Hosts accept it; it matters only to a feature that
    edits the descriptors.
- **Clock.** [verified offline] The audio class handler answers GET CUR sample rate 48000, GET RANGE one range
  48000..48000, clock valid 1. SET requests are not handled (they stall): the device is fixed at 48 kHz.

### Vendor requests

[verified offline] `0x20000a74` takes vendor requests to any recipient:

- **bRequest 2:** wValue not 0 starts audio streaming, 0 stops it.
- **bRequest `0x67`, "ECOM"** (sub-command in wValue's low byte): `0x21` read request (length in wValue's high
  byte, address in wIndex), `0x22` write (setup, then the data stage), `0x12` read the status byte, `0x13` read up to
  8 data bytes, `0x11` a 5-byte info reply, `0x01` a command. Each becomes a channel 2 message to the M4 (below),
  which runs it on the ECOM bus.

### The USB audio path

- **I2S0, slave.** [verified offline] The link to the audio side is I2S0 (`0x400a2000`) as a slave in both
  directions, 4-pin (transmit uses the receive clocks), 32-bit words, receive interrupt at 4 words; pins P6_0, P3_1,
  P3_2, P6_2 (`0x200045f4`), no MCLK pin. [inferred, from the chip's pin-function table] Those are receive bit clock
  (P6_0), receive word select (P3_1), receive data (P6_2) and transmit data (P3_2). There is no DMA on this side: the
  M0 moves every sample.
- **Who makes the audio clocks.** [verified offline] Neither core sets up PLL0AUDIO, the audio base clock or a clock
  output (the only clock-generator accesses found are the M4's PLL1 read `0x100024b4` and the LCD clock
  `0x1000337c`).
  So the bit clock (12.288 MHz: 8 x 32 bits x 48 kHz) and the frame clock come from the far end of the link.
- **Frame.** [verified offline] 8 slots of 32 bits per 48 kHz frame, each way. Slot 0 carries a marker in bit 0 (set
  on slot 0, clear on the others). The I2S ISR (`0x200046d4`, driver state `0x20009510`) locks on the first
  received word with the marker, then for every received word stores it and pushes one transmit word, in strict
  lockstep. A missing marker at slot 0, or no room in the transmit FIFO, requests a stream restart.
- **Buffers.** [verified offline] 8 transfer descriptors per direction (IN `0x20007ba0`, OUT `0x20007ca0`), each
  with a 224-byte buffer (IN `0x200058c4..`, OUT `0x20005fc4..`, 0x700 bytes each). The USB controller moves the
  packets to and from them.
- **Host to DSP.** [verified offline] OUT completions (`0x20002fe8`) record each packet's length and re-queue it;
  playback starts once 4 packets are buffered. The transmit callback (`0x20002d94`) takes the next word from the
  current packet and forces the slot-0 marker into bit 0 (below the 24-bit samples). When no host packet is waiting
  it sends zero words.
- **DSP to host and packet sizing.** [verified offline] The receive callback (`0x20002e14`) writes each word into
  the current IN packet. Each IN completion (`0x20003094`) sizes the next packet from the difference between words
  received from I2S and words sent to USB: 160, 192 or 224 bytes (5, 6 or 7 frames a microframe, 6 on average). The
  host takes its playback rate from these sizes (implicit feedback). If the backlog runs empty or grows past 447
  words the path requests a restart. I2S starts (`0x20004568`) once the first 4 IN packets have completed.
- **The audio object.** [verified offline] `0x20006af8`: +0x30 / +0x38 the descriptor rings, +0x44 IN index, +0x50
  u64 words received from I2S, +0x58 u64 words sent to USB, +0x70 I2S started, +0x78 restart semaphore, +0x80
  restart pending, +0x81 streaming. Start and stop both zero +0x50..+0x5F, so a drop in the received-word count
  marks a restart.
- **Start, stop, restart.** [verified offline] SET_INTERFACE(if2, alt 1) starts both directions and
  SET_INTERFACE(if3, alt 0) stops both; if2 alt 0 and if3 alt 1 do nothing. Vendor request 2 also starts and stops.
  A restart (thread `0x20003780`) is a stop and a start with no pause between: the counters are cleared, the IN
  buffers zeroed, I2S re-synced. The gap is the re-buffering: capture sends zeroed IN packets until 4 IN completions
  have started I2S (4 microframes, about 24 frames, 0.5 ms), and playback sends zero words until 4 OUT packets are
  queued (0.5 ms). Whatever was in flight at the stop is lost.

### Inter-core mailboxes and channels

- **Two one-slot mailboxes** [verified offline] in AHB SRAM: `0x2000c000` M0 -> M4 and `0x2000c400` M4 -> M0, each
  `{u32 written, u32 read, u32 len, u8 data[512]}`. The writer waits until the slot is free, copies up to 512 bytes,
  bumps "written", then DMB and SEV; the reader waits until it is full, copies, bumps "read", DMB, SEV. Each core's
  doorbell interrupt (M0: IRQ1 `0x200049f4`; M4: IRQ1 `0x100024fc`) compares the counters and wakes the waiting
  side. M0: write `0x20004af8`, read `0x20004a94`; M4: write `0x10002604`, read `0x100025a0`.
- **Messages.** [verified offline] An 8-byte header `{u16 chan, u16 type, u32 len}` in one fill, then the payload in
  the next (none on channel 0, where len is the value itself). The receiving task calls the channel's handler with
  the type and length, and the handler reads its payload from the mailbox itself. Keep a payload to 512 bytes, so it
  fits one fill.
- **Calls.** [verified offline] Send `(chan, type, len, data)`: M4 `0x2810fac4` (it holds its lock until the
  mailbox has taken the message), M0 `0x20002f98`. Register `(chan, {fn, ctx})` for channels 0..5: M4 `0x2810fa28`,
  M0 `0x20002f04`. The M4's handlers run in its IPC receive task (task 4, priority 65, `0x2810f9c4`) with the
  dispatch lock held, the M0's in its IPC thread (`0x20002ea0`, priority 65). On both cores, a message whose channel
  has no registered handler makes the receive task stop for good: that core takes no further IPC message until the
  next restart.
- **Channels** [verified offline]:

  | Chan | Use | M4 side | M0 side |
  |---|---|---|---|
  | 0 | system: config words to the M0 (type 0 serial, type 1 app ready), USB state to the M4 | `0x2810f604` | `0x20002d28` |
  | 1 | USB MIDI, both ways | `0x2810fbf0` (registered by `0x2810ff70`) | `0x20003d04` |
  | 2 | ECOM vendor requests | handler `0x2810f6f0`, task 5 `0x2810f778` | `0x20003950` |
  | 3 | vendor bulk (HX Edit's pipe) | receive `0x2810f3cc`, send `0x2810f45c` (task 12) | `0x2000388c` init |
  | 4 | HID keyboard reports | `0x28110a4c` send | `0x2000422c` |
  | 5 | free on both cores | | |

- **Rules for a feature.** Use channels 0..5 only, and register a channel's handler on both cores before anything
  is sent on it (otherwise the receiving core's IPC stops until restart, above). Keep handlers short and do USB
  writes outside the IPC task: the stock vendor bulk IN write runs inside the M0's IPC thread and waits for the host
  to read `0x81` [verified offline], and while it waits the M0 takes no other message from the M4, whose sender
  keeps its lock until the host reads or USB disconnects. On the M4 the waiting sender is task 12
  (`0x281107a8`), which drains the outgoing editor messages into channel 3. The MIDI path (a ring and its own sending
  thread) is the pattern to copy.

### USB MIDI both ways

- **Host -> M4.** [verified offline] EP `0x04` OUT (512 bytes) -> thread `0x20003db8` turns each 4-byte USB-MIDI
  packet into raw MIDI bytes (CIN table `0x2000577c`; the cable number is ignored) and sends channel 1
  `{u32 TIMER1 count, up to 64 MIDI bytes}`. The time stamp is the same TIMER1 the M4 reads as micros. The M4
  handler `0x2810fbf0` runs the bytes through its MIDI parser, stamps the time and calls `0x2811007c`, the MIDI
  manager's USB input ([midi.md](midi.md)).
- **M4 -> host.** [verified offline] `0x2810fda0` / `0x2810fcf0` build USB-MIDI packets (cable 0) and send one
  4-byte packet per channel 1 message. The M0 handler `0x20003d04` takes whole 4-byte packets into a 512-byte ring;
  thread `0x20003b10` sends the ring on EP `0x84`. Every 10 ms `0x20003bb8` checks that the host is polling `0x84`
  (NAK interrupts) and drops the ring when it is not, so MIDI to an absent host never blocks.

### The USB keyboard

- **M0 side.** [verified offline] The M4 sends channel 4 with up to four 2-byte reports `{modifiers, key}`
  (`0x28110a4c`); the M0 queues them (ring `0x200093c0`, 40 bytes) and sends one per poll of `0x85`, dropping them
  after 100 ms without polls (`0x200041f8`). It answers SET_IDLE, GET_DESCRIPTOR (report) and GET_REPORT.
- **M4 side.** [verified offline] Task 21 (`0x2809c2cc`, priority 15; object `0x28195250`, set up by `0x2809c3f4`,
  started by `0x2809c490`) pops 10-byte records `{u8 kind (0 key down, else release all), u8 key, 8 modifier
  flags}` from its ring (`0x2819546c`, 40 records, semaphore `0x28195464`, mutex `0x2819561c`). It maps key k to HID
  usage k + 3 (table `0x2809c5f0`: key 1 is usage 4, "a"; 0 is no key), packs the flags into the modifier byte and
  sends the reports with `0x28110a4c`, up to four at a time.
- **Producer API.** [verified offline] `0x2809c4d8(key, f1, ..., f8)` queues a key-down: key 0..99 is accepted
  (0 = no key, 1..99 = HID usages 4..0x66; above 99 it returns 1), then eight modifier flags in the order left
  Shift, left Alt, left Ctrl, left GUI, right Shift, right Alt, right Ctrl, right GUI (key and the first three flags
  in r0-r3, the other five on the stack). `0x2809c580()` queues release-all. Both take the mutex, so any task may
  call them. Keys come out only while the host polls interface 5. The ring holds 40 records; a key queued while it
  is full is dropped with no error, so queue no more than the sender can drain.
- **What feeds it.** [verified offline] Only the Command Center Hotkey command was found (types 12 / 13, see
  [controllers.md](controllers.md)). `0x280a1c4c(cc, slot, pressed)`: a press queues a key-down with parameter 4 as
  the key (1..99) and parameters 1..3 each selecting one modifier (1..8 in the flag order above, 0 none); a release
  queues release-all; the EXP toe slot (18) releases right after the press. Its callers are the footswitch / toe
  handler `0x280a2020`, the instant commands `0x280a25c4`, the preset-load sender `0x280a2284`, the wait timers
  (`0x280a1e58`) and snapshot recall `0x280db1ec` (only entries that differ from the previous snapshot).
  Release-all also comes from those and from the preset event handler `0x280a257c`. No other caller of
  `0x2809c4d8` was found.

### The ECOM bus

- **Protocol over USB.** [verified offline] M0 -> M4 on channel 2: type 1 command, type 2 read `{u16 address,
  u16 length}`, type 3 write `{u16 address, u16 length}`, type 4 write data. M4 -> M0: length 1..8 = read data;
  length 0 with type `(sel << 8) | value` sets the status byte (sel 2) or one of two flags (`0x200087be` sel 1,
  `0x200087bf` sel 0). On the M4 the channel handler `0x2810f6f0` queues `{type, address, length}` and posts task 5
  (`0x2810f778`, semaphore `0x282c00ec`), which runs the request on the bus and answers on channel 2.
- **The bus.** [verified offline] `ecomDrv.c` is a bit-banged I2C master on GPIO5[4] (clock, pad P2_4) and GPIO5[3]
  (data, pad P2_3), the I2C1 pads used as GPIO (set up by `0x1000a3ec`). A line is released by switching its pad to
  an input with pull-up and driven as an output. Each half bit is `sleep(2)`, at least one 10 us tick, so the
  clock runs at about 25-50 kHz. The device address byte is `0xB0` with page bits and the R/W bit (7-bit addresses
  `0x58..0x5F`). A read moves up to 8 bytes per transaction, never across an 8-byte boundary, and the address wraps
  at 64.
- **Driver API** (M4, all under mutex `0x10085e7c`). [verified offline] Read request `0x1000a4f0(addr16, len)`,
  write `0x1000a548(addr16, data, len)`, both with len 1..8; status `0x1000a5ac` (`0xff` busy, `0xaa` error, else
  done); fetch the read data `0x1000a5b8(dst, n)`; reset `0x1000a48c`. Task 16 (`0x1000a13c`, priority 3) performs
  the queued request, then polls every 5 ms for 10 rounds, otherwise every 500 ms. So a caller queues a request,
  polls the status, then fetches.
- **Users.** [verified offline] Task 5 (the host's ECOM requests) and the system code `0x2810c010..` (init sets
  `0x28201adc` = 1 when the bus answers; `0x2810c050` reads 1 byte at `0x80c2`, using its low 3 bits, and 4 bytes at
  `0x80d0` and `0x8228`).

## What a feature could use

- **Free resources** [verified offline]: IPC channel 5; USB endpoint 2 (IN and OUT) and endpoint 5 OUT, which the
  bulk helpers can serve; one M0 thread slot; six free class-handler slots; string indexes 5 and 8. TIMER2 and
  TIMER3 are unused on both cores ([kernel.md](kernel.md)), and no M0 code was found that enables a timer interrupt.
- **Free M0 RAM** [verified offline, static]: `0x20009970..0x2000be00` (about 9.3 KB). No reference into it was found
  in M0 or M4 code: the M0 uses `0x20006800..0x20009570` (data), `0x20009570..0x20009970` (the main thread's stack),
  `0x2000be00..0x2000c000` (the MSP, or interrupt, stack) and the mailboxes from `0x2000c000`; the only AHB SRAM
  addresses found in M4 code are the two mailboxes. To confirm on a unit, read the range twice, minutes apart, with
  USB audio, MIDI and HX Edit active: unchanged means unused.
- **Typing on the host.** Queue keys with `0x2809c4d8` and release them with `0x2809c580` (above).
- **A custom USB interface.** Add an interface and its endpoints to the high-speed configuration. The configuration
  sits right before the strings, so a larger one has to move: point the literal `0x20000cd4` (passed to
  `0x20002668`) at a new copy and update wTotalLength and bNumInterfaces. Bulk calls: open `0x20002a78`, read
  `0x200028e4`, write `0x200029a4` (blocking). Do the writes from a thread of your own.
- **More audio channels** are not an M0-only change: the I2S frame has 8 slots, fixed by the partner's clocks. On the
  M0 the 8 shows in the ISR's slot counter, the marker spacing, the packet sizes (160 / 192 / 224) and the 8 x 224
  buffers, plus bNrChannels and wMaxPacketSize in the descriptors. [verified offline, from the frame format] 16
  channels would need a 24.576 MHz bit clock and twice the per-word interrupt work. [inferred, from the cycle model
  below] The I2S share would double to about 78% and the M0 would be about 95% busy: not workable without a slower
  RTOS tick or a shorter per-word path.
- **The M0's CPU budget at 8 channels.** [inferred, from a cycle model: the real handlers were run in an emulator on
  a steady streaming state (4 OUT packets queued, I2S locked, 11 threads) and each instruction priced with Cortex-M0
  timings at 204 MHz, zero-wait SRAM, 16 + 16 cycles for interrupt entry and exit] Per millisecond (204,000 cycles):
  - I2S interrupt: 384 words in 96 interrupts of 4 words, about 206 cycles (108 instructions) a word: about 39%;
  - USB interrupt (8 OUT and 8 IN completions): 3-5%;
  - the 10 us RTOS tick, which walks all 11 threads' wake times (about 290 cycles a tick): about 14%;
  - context switches: about 0.3%.
  - Total about 56-59% busy, so about 41-44% is left for a feature. Not in the model: bus contention with the M4
    and the USB DMA, and the 204 MHz clock and 10 us tick themselves (open question 4).
- **Other sample rates** need SET CUR on the clock (not implemented) and a matching rate on the DSP and I2S side.

## Open questions

1. **Which device drives the I2S0 clocks** (the DSP's serial port or the codec / FPGA side). The firmware side is
   settled (the LPC is a slave and makes no audio clock); the schematic, a probe on P6_0 / P3_1, or the SHARC's
   serial-port set-up would settle the partner.
2. **Do stream restarts cause the short glitches?** The 2026-11-09 click test (FINDINGS) found two 32-48-sample
   events in two minutes without NAM. Unit, read-only: while audio plays and records over USB, read `0x20006b48`
   (16 bytes: words received u64, words sent u64) and `0x20006b78` (2 bytes: restart pending, streaming) every
   0.5 s for 2-3 minutes. The received count should grow by about 384,000 a second; a fall to a small value is a
   restart. Restarts at the click times mean they cause them; clicks with no restart mean another cause.
3. **The M0's start address.** Unit, read-only: read `0x40043404` (4 bytes). `0x20000000` confirms the default
   map; any other value means the bootloader remaps the M0.
4. **The M0 tick rate.** Unit, read-only: read the M0 tick `0x20006800` (8 bytes) and TIMER1 `0x40085008`
   (4 bytes) back to back, again 60 s later. Tick difference x 10 = TIMER1 difference confirms the 10 us tick and
   the microsecond sleep; a constant factor k between them means the M0's RIT clock differs by k.
5. **The ECOM device.** Which part answers at `0x58..0x5F` on the P2_3 / P2_4 lines needs the board or its
   datasheet.
6. **The M0's spare CPU.** No read-only measure exists (the M0 has no cycle counter). A test build that counts idle
   loops or toggles a pin around the I2S interrupt would check the modelled 41-44% spare at 8 channels.
7. **The M0's interrupt-stack (MSP) peak.** Unit, read-only: read `0x2000be00..0x2000c000` (0x200 bytes) during USB
   audio; the first byte from the bottom that is not `0xff` marks the deepest use.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100024b4` | clk_readCoreHz | H | core Hz = 12 MHz x (PLL1 MSEL+1) / 2 from CGU 0x40050044 -> 0x10080280 |
| `0x100024fc` | irq_m0app | H | IRQ1, M0 doorbell: clears the event; posts 0x1008028c (IPC receive task 4) when the M0 -> M4 mailbox holds a message, 0x1008029c (waiting sender) when the M4 -> M0 mailbox was read; stops the M4 if a read counter is ahead of its written counter |
| `0x100025a0` | ipc_mbxRead_m4 | H | M4 reads one fill from 0x2000c000 |
| `0x10002604` | ipc_mbxWrite_m4 | H | M4 writes fills to 0x2000c400 |
| `0x1000268c` | ipc_init_m4 | H | M4 ipc.c: holds M0 in reset (RGU bit 24), clears mailboxes, releases, waits for the M0 handshake |
| `0x1000a13c` | ecomDrv_task | H | task 16: runs the queued read (0x1000b6dc) or write (0x1000b6ec); polls every 5 ms for 10 rounds after a request, otherwise every 500 ms |
| `0x1000a3ec` | ecomDrv_init | H | GPIO5\[4\]/GPIO5\[3\] (pads P2_4/P2_3) bit-banged I2C, backing stream at +0x14, mutex 0x10085e7c, task 16 (prio 3) |
| `0x1000a48c` | ecomDrv_reset | H | clears state, rewinds the stream, resets the bus state (0x1000b534) |
| `0x1000a4f0` | ecomDrv_read | H | (addr16, len <= 8): queues a read, status 0xff (busy); len > 8 -> status 0xaa |
| `0x1000a548` | ecomDrv_write | H | (addr16, data, len <= 8): copies data to 0x100861c4, queues a write, status 0xff |
| `0x1000a5ac` | ecomDrv_status | H | status byte: 0xff busy, 0xaa error, else done (read: byte count) |
| `0x1000a5b8` | ecomDrv_getData | H | (dst, n <= 8): copies the read data from 0x100861c4 |
| `0x200000c0` | m0_reset | H | M0 reset: MSP 0x2000c000, zero bss 0x20006800..0x20009570, fill MSP stack with 0xff, PendSV lowest, rtos_init, jump into main |
| `0x20000490` | rtos_pendSV | H | PendSV context switch (vector 14) |
| `0x200005d8` | rtos_threadCreate | H | (entry, prio, stack, size, arg) -> slot id; 12 slots of 0x30 B at 0x20006880 |
| `0x20000668` | rtos_init | H | idle + main thread, SysTick setup (cpu MHz 0xcc), returns main id |
| `0x20000a20` | usbState_task | H | waits for USB state events, on 0 stops audio and re-opens bulk IN, sends state to the M4 on IPC channel 0 |
| `0x20000a74` | appUSB_vendorRequest | H | vendor requests: bRequest 2 audio on/off (wValue), bRequest 0x67 Line 6 ECOM (0x21 read, 0x22 write, 0x12 status, 0x13 data, 0x11 info, 0x01 cmd) |
| `0x20000bac` | appUSB_init | H | builds the serial string from system word 0, runs usbd_init with descriptors 0x20005214 / 0x20005234 / 0x20005258 / 0x20005388 / 0x20005228, sets up the vendor handler, state thread, audio, MIDI, bulk and HID, then attaches |
| `0x20000f30` | usbd_hwInit | H | PLL0USB + BASE_USB0_CLK, USB0 PHY on, controller reset, device mode, dQH 0x20007000, dTD pool 0x20007300, IRQ 8 |
| `0x200014f8` | usb0_isr | H | USB0 interrupt: setup, complete, NAK, port change (speed), reset, suspend, VBUS/session end |
| `0x20001950` | ep0_task | H | control state machine (jump table 0x200055dc), standard requests (table 0x200055fc), vendor dispatch |
| `0x20002668` | usbd_init | H | device struct 0x20006d84: hw init, descriptor pointers (+0xb8 device, +0xbc FS config, +0xc0 HS config, +0xc4 strings, +0xc8 qualifier), EP0 init |
| `0x200028e4` | bulk_read | H | (ep, dst, n) blocking read from the received packet |
| `0x200029a4` | m0usb_epWrite | H | (ep, buf, len) blocking write in max-packet pieces; semaphore wait has no timeout; fails if not connected |
| `0x20002a78` | bulk_openEp | H | registers a bulk endpoint 1..5 (OUT: buffer/size; IN: writer semaphore) |
| `0x20002d28` | sys_onIpc | H | IPC channel 0 handler: type 0/1 value stored at 0x20007954/0x20007958 |
| `0x20002d94` | uac_i2sTxWord | H | next host-playback word for I2S TX; forces slot-0 marker in bit 0; zero word on underrun |
| `0x20002e14` | uac_i2sRxWord | H | slot pointer in the current IN packet for the next I2S RX word; counts words |
| `0x20002ea0` | ipc_rxTask | H | M0 IPC thread (prio 65): reads the 8-byte header and calls the channel's handler; a message on a channel with no handler stops it for good |
| `0x20002f04` | ipc_registerChannel | H | (chan < 6, {fn, ctx}) into table 0x2000795c |
| `0x20002f98` | m0ipc_send | H | M0 IPC send: header {u16 chan, u16 type, u32 len} in one mailbox fill, then the data in the next |
| `0x20002fe8` | uac_outEpEvent | H | EP 0x03 OUT completions: record length, callback, re-queue 224 B |
| `0x20003094` | uac_inEpEvent | H | EP 0x83 IN completions: start I2S after 4 packets, choose 160/192/224 B, request restart outside 1..447 words |
| `0x200031fc` | uac_classRequest | H | clock 0x10: GET CUR 48000, GET RANGE 48000..48000, CLOCK_VALID 1; event 0xe reset |
| `0x20003780` | usbAudio_restartTask | H | waits for a restart request, then stop + start |
| `0x200037e0` | usbBulk_outTask | H | M0; reads bulk OUT bytes, forwards to the M4 with ipc_send(3,0,len,buf) |
| `0x2000388c` | usbBulk_init | H | M0; struct 0x200081a0: IPC chan 3, IN 0x81, OUT 0x01, 512-B packets |
| `0x20003950` | usbEcom_onIpc | H | IPC channel 2 handler (M4 -> M0): length 1..8 = read data into 0x200087c0; length 0 sets the status byte or one of two flags |
| `0x20003b10` | usbMidi_inTask | H | ring -> bulk IN 0x84 (<= 512 B) while the host is polling |
| `0x20003bb8` | usbMidi_hostWatch | H | every 10 ms checks the host polls 0x84 (NAK interrupt); drops the ring if not |
| `0x20003d04` | usbMidi_onIpc | H | IPC channel 1 handler: 4-byte USB-MIDI packets (len %4 == 0, < 64) into the ring if a host is present |
| `0x20003db8` | usbMidi_outTask | H | EP 0x04 packets -> raw MIDI bytes -> ipc_send(1, 0, 4+n, {u32 TIMER1 count, bytes <= 64}) |
| `0x200041f8` | hidKbd_hostWatch | H | every 100 ms: drop queued reports if the host stopped polling 0x85 |
| `0x2000422c` | hidKbd_onIpc | H | IPC channel 4: up to 4 two-byte keyboard reports into ring 0x200093c0 |
| `0x2000428c` | hidKbd_classRequest | H | SET_IDLE, GET_DESCRIPTOR report (0x20005714, 37 B), GET_REPORT, interface 5 |
| `0x20004568` | i2s_start | H | I2S0 IRQ 28 on, run/unmute, clear lock |
| `0x200045f4` | i2s_init | H | pins P6_0/P3_1/P3_2/P6_2, DAI 0x7fb (32-bit, slave), DAO 0x87fb, TXMODE 6 (4-pin), rates 0 |
| `0x200046d4` | i2s0_isr | H | per RX word: lock on bit-0 marker, 8-slot counter, store RX word, push one TX word; error callback on lost marker or full TX FIFO |
| `0x200047d0` | main | H | IRQ priorities, RIT, IPC, channels 0/2, mailbox handshake, waits for system words 0 and 1, appUSB_init |
| `0x200048d4` | rit_isr | H | clears RIT flag, calls the RTOS tick |
| `0x200048ec` | m0_ritInit | H | RIT compare 0x7f7, CTRL 0xf (int, clear on match, run in debug, enable), NVIC 11 |
| `0x200049e0` | m0_timerCount | H | (n): TIMERn TC via table 0x20005854; used only for TIMER1 (MIDI time stamps) |
| `0x200049f4` | m4core_isr | H | IRQ1: clears CREG M4TXEVENT, wakes mailbox reader/writer from the counters |
| `0x20004a94` | mbx_read | H | reads one fill from 0x2000c400, read++, DMB, SEV |
| `0x20004af8` | mbx_write | H | writes <=512 B fills to 0x2000c000, written++, DMB, SEV |
| `0x20004b84` | mbx_init | H | clears 0x2000c400 (M0-up handshake), sets mailbox pointers, enables IRQ1 |
| `0x20004d14` | irq_save | H | MRS PRIMASK, CPSID i; returns 1 if interrupts were enabled |
| `0x20004d20` | irq_restore | H | CPSIE i when the argument is non-zero |
| `0x20004d40` | mutex_lock | H | recursive, no timeout |
| `0x20004df4` | mutex_unlock | H | hands over to a waiter |
| `0x20004e88` | sem_wait_raw | H | no timeout; -1 from interrupt context |
| `0x20004ee4` | sem_post_raw | H | wake first waiter or count up |
| `0x20004f54` | rtos_tick | H | M0 RTOS tick (from rit_isr every 10 us): masks interrupts, bumps the 64-bit tick 0x20006800, reads 0xe0001004 into the cycle snapshot/sum 0x20006808/0x20006810, walks every thread on the list 0x2000686c (link +0x2c) and wakes those sleeping (+0xc = -2) whose ... |
| `0x20005148` | thread_start | H | marks a created thread ready, PendSV |
| `0x20005194` | sleep_us | M | sleep (n+9)/10 ticks; microseconds if the core runs at 204 MHz |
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
| `0x2809c2cc` | hotkey_task | H | task 21: ring records -> HID reports {modifier byte, usage = table 0x2809c5f0\[key\] = key+3} via 0x281109fc / 0x28110a4c |
| `0x2809c3f4` | hidKbd_init | H | ring 0x2819546c (10-byte records, 0x190 B), sem 0x28195464, creates task 21 (prio 15), mutex 0x2819561c |
| `0x2809c490` | hidKbd_start | H | sets run flag +0x210, starts task 21 |
| `0x2809c4d8` | hotkey_queuePress | H | (key 0..99, 8 modifier flags; 0 = no key, above 99 returns 1): queues a 10-byte record {0, key, flags} into ring 0x2819546c (object 0x28195250) and wakes task 21; a full ring drops the key |
| `0x2809c580` | hotkey_queueRelease | H | queues {1, 0...} (all keys up) |
| `0x2809c5f0` | hidKbd_usageTable | H | 100 bytes: 0, then HID usages 0x04..0x66 for keys 1..99 |
| `0x280a1c4c` | cc_fireHotkey | H | (cc, slot, pressed): key +0x90, three modifier picks +0x8d..+0x8f -> 0x2809c4d8; release 0x2809c580 (EXP toe slot releases at once) |
| `0x280a1e58` | cc_waitTask | H | 1 ms task (prio 0x10): counts instant wait timers down and fires the expired instant command |
| `0x280a2020` | cc_fireSwitch | H | (cc, slot, pressed, ?): runs a footswitch or toe command on press / release (CC, CC toggle, Bank/Prog, Note, MMC, Ext Amp, CV out, Hotkey, HX snapshot / looper); callers found 0x280b52bc, 0x280db1ec |
| `0x280a2284` | cc_sendOnPresetLoad | H | instants 1-6: timer = wait param x 50 ms (matches the UI) |
| `0x280a257c` | cc_onPresetEvent | H | preset-management event handler: event {1, 6} -> cc_sendOnPresetLoad; {3, 0x11} -> hotkey release-all 0x2809c580 |
| `0x280a25c4` | cc_fireInstant | H | (cc, slot, useWait): arms timer = wait param x 5 ms (UI shows x 50 ms); only caller snapshot_select |
| `0x280db1ec` | snapshot_select | H | select / recall snapshot (model, n < 8) -> 0 or -0x2e; per position sets block bypass, parameter entries, tempo (Tempo Select = Per Snapshot) and Command Center entries; own mutex model+4 |
| `0x2810c010` | sysEcom_init | H | calls ecomDrv_init, sets 0x28201adc = 1 on success |
| `0x2810c050` | sysEcom_readCaps | M | reads ECOM 0x80c2 (1 byte, low 3 bits) via the driver, polling status every 10 ms |
| `0x2810f3cc` | bulkUsb_onIpcRx | H | M4 IPC channel 3 handler: reads the payload and passes it to usbLink_rx |
| `0x2810f45c` | bulkUsb_send | H | M4; ipc_send(3,0,min(len,0x200),data) |
| `0x2810f604` | ipc_sendSys | H | M4 ipc_send(0, type, value): type 0 serial, type 1 ready |
| `0x2810f778` | ecomUsb_task | H | task 5: runs the ECOM requests queued by the channel-2 handler 0x2810f6f0 with the ECOM driver and answers the M0 on channel 2 |
| `0x2810f9c4` | ipc_rxTask | H | M4 IPC receive task 4 (prio 65): reads the header and calls the channel's handler (channels 0..5) with the dispatch lock held; a message on a channel with no handler stops it for good |
| `0x2810fa28` | ipc_registerChannel | H | M4; (chan<6, {fn,ctx}) |
| `0x2810fac4` | ipc_send | H | M4; (chan,type,len,data) |
| `0x2810fbf0` | midiUsb_onIpc | H | M4 channel-1 receiver: parses the M0's raw MIDI bytes, stamps time, calls the USB rx callback |
| `0x2810ff70` | midiUsb_init | H | M4: MIDI parser state, registers channel 1 (0x2810fbf0) |
| `0x2811007c` | midiHub_inputUsb | H | (hub, msg): packs the message, walks hub+0xC (kind-2 channels) calling channel +0x1C under hub+0x24; called by the IPC channel-1 handler (task 4) |
| `0x281107a8` | usbMsgChannel_task | H | task 12: drains outgoing editor messages (0x28109e24) into bulkUsb_send (IPC channel 3), then runs the completion callbacks; waits while the host does not read 0x81 |
| `0x28110a4c` | hidKbd_send | H | M4: ipc_send(4, 0, 2*n, reports), n <= 4 |
| `0x28195250` | g_hidKbd | H | +0 init flag, +0x20c task id, +0x210 run flag, +0x214 sem, +0x21c record ring, +0x3cc mutex (0x2819561c) |
