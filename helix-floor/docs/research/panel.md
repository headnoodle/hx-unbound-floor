# Front-panel MCU (Entry 3)

The Floor's front panel has its own microcontroller. It scans the panel buttons, the touch pads and the encoders,
lights the 12 footswitch LED rings and draws the 13 scribble strips; the main program only sends it records and
receives its input events over one UART. Its firmware is Entry 3 of the update file. This note is for a feature
that wants to change what the rings and strips show or to understand the input codes: what the chip is, how the
image is packed and updated, the link protocol, and what each record field does on the panel side. All of it was
read offline in the panel image and in the main program's matching code. Panel addresses are written
`panel:0x...`; main-program addresses are Entry 0 (Thumb, add 1 to call). The main-program side of the rings and
strips (records, setters, the sender task) is in [footswitches.md](footswitches.md) and [ui.md](ui.md).

Terms used below: a **record** is the fixed-size message the main program keeps per ring or strip and sends whole;
a **scan pass** is one run of the panel's 10 ms input task; a **tick** of the panel's RTOS is 20 us.

## At a glance

```mermaid
sequenceDiagram
    participant M as main CPU uiComm
    participant P as panel MCU
    M->>P: reset pulse on GPIO7 pin 16
    P->>M: type 0 READY plus u32 version
    Note over M: boot compares the version with the stored Entry 3 header and reflashes if they differ
    Note over M,P: every message is an 8-byte header u32 length, u32 type, then the payload
    P->>P: toggles P3.0 before each read (ready for one message)
    M->>P: type 3 LED-ring record, 12 bytes
    M->>P: type 2 scribble-strip record, 0x4a bytes
    M->>M: toggles GPIO7 pin 15 before each read
    P->>M: type 1 input event, 8 bytes, one per message
    Note over P: events are queued and sent from the 10 ms scan pass, at most every third pass
```

## Key facts

### Chip and image

- **Chip.** [verified offline] An NXP LPC177x/8x-class Cortex-M part (or the pin-compatible LPC407x/8x): the IOCON,
  GPIO, PLL0, clock-select and UART register layouts all match that family, there are 41 IRQ vectors and no FPU
  instructions. The exact part number is [inferred]: the updater erases sectors 0..17 (at least 128 KB of flash)
  and syncs the NXP boot loader at 12000 kHz. RAM is 32 KB local SRAM plus the peripheral SRAM at `0x20000000`.
- **Clock and RTOS.** [verified offline] 12 MHz internal oscillator, PLL0 x8 = 96 MHz (`panel:0x00000758`). A small
  preemptive RTOS (16 task slots, create `panel:0x000005b8`) ticks every 20 us; the sleep call `panel:0x10000440`
  takes microseconds. Internal events use the main program's 8-byte format `{u8 class, u8 code, 2 unused, s32 value}`
  with 7 classes x 64 listeners (register `panel:0x00001850`, post `panel:0x000016a4`).
- **Container header.** [verified offline] 16 bytes before the image: magic `0x31323334` ("1234" as stored), version
  `0x03150161`, the image length in words (`0x1d0d` = 7437 words = 29,748 bytes) and the 32-bit sum of all image
  words (`0xa00b92f5`, checked: it matches). **The container stores each 32-bit word of the header and image
  big-endian**; swap every word to get the little-endian flash image. The image is flash from address 0. Vector
  word 7 holds the NXP boot checksum (checked).
- **Reset.** [verified offline] `panel:0x000000e4` copies flash `0x5d7c..0x6774` to `0x10000000` (the RTOS core,
  SysTick and UART interrupt code run from RAM), flash `0x6774..0x7434` to `0x20000000` (font and icon pointer tables
  and the version word at `panel:0x20000004`), clears the rest and starts the init task `panel:0x00000746`.
- **Reset line.** [verified offline for the main side] The main program drives GPIO7 pin 16 as the panel's reset:
  uiComm_init `0x10002970` drives it low for 70 ms, high again, then blocks until the panel's READY. The panel sends
  READY only once, from its app init (`panel:0x00001d1c`), so the main's link recovery (the panel receive task
  `0x2808b788` back into `0x10002970`) and the ISP entry both work only because this pulse restarts the panel. That
  the pin reaches the panel's reset is [inferred]: the board wiring is not visible in firmware.
- **Version.** [verified offline] The panel sends its version word in its READY message; `0x10002970` stores it at
  `0x10080530` (getter `0x10002afc`).
- **When the main program reflashes it.** [verified offline] At every boot, before the partition header check,
  app_main `0x2811525c` reads the 16-byte Entry 3 container header from eMMC sector `0x880a` (`0x2807c104`) and, in
  the loop at `0x28115608`, compares its version word with the panel's READY version.
  - Equal: start-up goes on, nothing is written to the panel.
  - Different, and the stored word is not `0xffffffff`: the screen shows an "Updating UI MCU Firmware" message,
    `0x2807c18c` flashes the panel, uiComm is set up again (reset pulse and a new READY) and the versions are
    compared again. An update error goes through boot_failure `0x281141ac` and the loop tries again.
  - The header cannot be read: boot_failure, and the comparison is skipped.
  - Rule for builders: an Entry 3 whose header version differs from the panel's is flashed on the next boot; one
    with the same version word is never flashed, whatever its image bytes are. Change the version word whenever the
    image changes.
- **How it is flashed.** [verified offline for each side's code] `0x2807c18c` checks the magic and the word sum, then
  `0x2807be40` holds GPIO7 pin 15 low, pulses the reset line GPIO7 pin 16 and opens UART0 for NXP's serial ISP
  protocol: sync, unlock, prepare and erase sectors 0..17, then 1 KB blocks written to RAM at `0x10000200` and
  copied to flash, each acknowledged or resent. That GPIO7 pin 15 is wired to the panel's P2.10, the NXP ISP-entry
  pin, is [inferred] from the matching handshake code on both sides.
- **Tasks.** [verified offline] After `panel:0x00001d1c` (uiComm and READY, inputs, LEDs and strips): receive and
  apply messages `panel:0x00001a60` (blocking), key and encoder scan `panel:0x0000182c` (10 ms), encoder sampling
  `panel:0x00001704` (250 us), touch status `panel:0x000016f4` (10 ms), LED PWM `panel:0x000013b8` (6 x 2.16 ms),
  LED blink state `panel:0x000013c4` (a 900 us sleep plus the work per pass), strip refresh `panel:0x00001350`
  (50 ms + transfer).

### The link

- **Physical.** [verified offline] UART0 on both sides, 250000 baud 8N1 (panel P0.2 / P0.3; main `0x10002970`).
  The panel receives into a 512-byte ring and sends in 16-byte FIFO bursts. The main side receives into the
  512-byte ring `0x10080330` (driver state `0x100805a0`: +0 buffer, +4 size, +0x10 write index, +0x14 read index),
  which holds the last 32 or so panel messages.
- **Handshake lines.** [verified offline for what each side does with its own pin] One line per direction, each a
  level that **toggles once per message**: the receiver flips its line before each read, and the sender waits until
  the line reaches the level it expects, then flips its expectation.
  - Main to panel: the main toggles GPIO7 pin 15 in its receive `0x10002754`; the panel's send `panel:0x000011d8`
    waits on its P2.10.
  - Panel to main: the panel toggles P3.0 in its receive `panel:0x00001144`; the main's send `0x100028c0` waits on
    GPIO6 pin 24 (polling every 100 us).
  - The pairings GPIO7 pin 15 = P2.10 and P3.0 = GPIO6 pin 24 are [inferred] from the matching code.
- **Framing.** [verified offline] An 8-byte header `{u32 length, u32 type}` (little-endian, only the low byte of
  the type is used), then the payload. The panel takes up to 128 payload bytes and discards any extra.
- **Message types.** [verified offline]

| Type | Direction | Payload |
|---|---|---|
| 0 | panel to main | 9 bytes: "READY" + u32 version, once after reset; the main checks the text |
| 1 | panel to main | 8 bytes: one input event; the panel receive task `0x2808b788` (task 7) posts it unchanged |
| 2 | main to panel | 0x4a bytes or more: one scribble-strip record |
| 3 | main to panel | 0x0c bytes or more: one LED-ring record |

  Other types and shorter payloads are ignored. On a UART error the panel's receive task stops for good; the
  main's error path re-inits uiComm, which resets the panel.
- **Event batching and latency.** [verified offline] Key and encoder events go into a double queue (2 x 100
  entries, `panel:0x0000197e`); consecutive joystick-wheel events (class 2 code 7) are merged by adding their
  values. The flush `panel:0x000019c8` runs on the class-3 tick posted at the end of each 10 ms scan pass, after
  that pass's events are queued. It tests its counter `panel:0x10004e78` before changing it:
  - counter 20 or more and events queued: the queue is sent (each event as its own type-1 message) and the counter
    goes back to 0;
  - otherwise the counter gains 10.
  So two flushes are at least three passes (30 ms) apart. An input scanned 20 ms or more after the last flush goes
  out in the same pass; at worst an input waits 20 ms after its scan (about 30 ms after the physical change).

### Inputs

- **Keys (class 1).** [verified offline] Codes 0..0x1f, scanned every 10 ms (`panel:0x00001758`) with no extra
  debounce. Values: 1 press, 2 release, then 3 if released before the hold time, 5 hold. The hold time is fixed in
  the image: a key's counter gains 10,000 us per scan and holds above 999,999 us (`panel:0x0000179a`), i.e. after
  100 scans (1.0 s).
  - Codes 0..0x13: 20 GPIO buttons, active low (pin table `panel:0x00002e40`). The main program's meanings are in
    ui.md (0 Save, 1 Menu, 2 Home, 4 Bypass, 5 Action, 6 / 7 page, 8..11 joystick, 12..17 knob presses, 18 preset
    knob press, 19 joystick press). The press pin of knobs 0, 1, 3, 4 and 5 and of the preset knob sits next to
    one of that knob's encoder pins [verified offline]. Code 18 is P0.15, beside the preset encoder's P0.16, and the
    main program opens the setlist view on it (ui.md): so code 18 is the preset knob press [inferred: pin placement
    plus the main program's use].
  - Code 3 is P2.8, an active-low button scanned like the others, between Save (code 0, P2.7) and Home (code 2,
    P2.9). The main program uses it as the browser's jump to Amp, and `0x2808c0a4` lights main LED id 2 for it
    (GPIO4 pin 15, through `0x10006558`). On the Floor P2.8 is the button with the amp / cab picture next to
    HOME [verified on a unit: it moves the selection through the amp-family blocks, the main program's code 3,
    ui.md].
  - Codes 0x14..0x1f: the 12 channels of a capacitive-touch controller (I2C0 at 400 kHz, device address 0x1c,
    detect threshold 20 written to registers 0x10..0x1b at init, `panel:0x00002718`). The part is [inferred] to be
    an AT42QT2120: no ID is read (init reads registers 0..4 only to clear the change line), but the address, the
    12 keys, the status in registers 3 / 4 and the threshold registers match that part exactly.
  - **Touch pads.** [verified offline] Code `0x14+k` is the touch pad of footswitch k+1: the main's footswitch key
    handler `0x280b7fd8` treats it so (a touch marks the pad touched at view +0x77+k; a hold runs touch-select for
    that switch, except codes 0x19 and 0x1f, the FS6 MODE and FS12 TAP pads). The panel reads controller key bit
    [5, 4, 3, 2, 1, 0, 6, 7, 8, 9, 10, 11][k] for it (table `panel:0x00002f10`): FS1..FS6 are controller keys 5..0,
    FS7..FS12 keys 6..11. So code 31 (key 11) is the TAP pad. That a TAP press normally gives touch code 31 first,
    then the contact code 0x2B, is [inferred] from a finger reaching the cap before the switch closes.
  - **Not from the panel:** the footswitch contacts, codes 0x20..0x2C, are scanned by the main CPU itself
    (`0x2808b7e0`) [verified offline].
- **Encoders (class 2).** [verified offline] Codes 0..7 (0..5 the six knobs, 6 the preset knob, 7 the joystick
  wheel, ui.md), value = signed count since the last 10 ms scan (zero is not sent). The pins are sampled every
  250 us (`panel:0x00000e54`). Encoders 0..5 count 4 steps per quadrature cycle (table `panel:0x00002e00`), 6 and 7
  one per cycle (table `panel:0x00002dc0`, a different part). Code 7 events are dropped while any of keys 8..11
  (the joystick directions) is held.

### LED rings (type 3)

- **Record.** [verified offline] `{+0 ring 0..11, +1 mode, +2 u16 unused, +4 u32 period, +8 R, +9 G, +0xa B,
  +0xb unused}`. Send ring numbers 0..11 only (FS1..FS12). The main's ring / strip sender task (task 2,
  `0x28089844`) sends each dirty record of `0x281751c0` as it is, filling in only byte 0.
- **Modes** (jump table `panel:0x00001a9a`, ring state set by `panel:0x00001598`). [verified offline] The main's
  setter `0x2808a1d8` takes 0/1/2/3 and stores the codes 1/2/6/10, so a stock call with 1 means lit (code 2).

| Mode | Panel action |
|---|---|
| 1 | off: the ring is written black on every pass, whatever colour the record carries; that colour is never shown |
| 2 | steady lit in the record's colour; the period word is ignored |
| 6 | blink, synchronised: colour stored, half-period = word / 2, and every ring in this mode restarts in its dark phase, so all mode-6 rings blink in step from this moment |
| 10 | blink, free-running: as 6 but the other rings are not re-phased |
| 3, 4, 5, 7, 8, 9, others | ignored |

- **Dark versus dim.** [verified offline] A record with mode code 1 and a colour (as the unselected preset rings
  read live, [footswitches.md](footswitches.md)) is a dark ring; the colour is left from an earlier paint. The
  stock dim look is not mode 1: the main program picks a bright or a dim RGB for the same item and sends the dim
  one lit (code 2). The pairs come from `0x280bdef0` for stomp models and from `0x2808ad58` for block families
  (a UI block-family number of its own, neither the browser category nor the flow block type, see [ui.md](ui.md));
  the dim values are about a sixteenth of the bright ones. Whether an off block shows the dim colour or goes dark is
  the Global Setting LED Ring Brightness (Off/Bright or Dim/Bright), held in the footswitch view at +0xb7
  ([footswitches.md](footswitches.md)).
- **Blink timing.** [verified offline for the counting] `panel:0x000014d4` sets the half-period to max(word / 2, 1)
  passes of the state task (`panel:0x000013c4`), which flips a blinking ring between its colour and black every
  half-period. So a full period is word passes: nominally the word in milliseconds, which is how the main program
  computes the TAP word (60000 / BPM). One pass is a 45-tick sleep (900 us) plus the work for 12 rings, so by that
  estimate a full period is about 0.9 x word ms: 500 gives about 2.2 Hz, 333 about 3.3 Hz [inferred: timing from
  the code, not measured].
- **TAP.** [verified offline] Two parts of the main program write FS12's ring (ring 11):
  - The performance view's writers. `0x280dd6a8` stores mode 6 with the word 60000 / BPM (skipped when the word is
    unchanged); `0x280dd6dc` sets the ring lit (mode 2) in a colour chosen by mode and sets the flash flag
    `0x281b9b40`; `0x280dd73c` sets it dark (mode 1) and clears the flag. Their callers (the view refreshes
    `0x280b6238` and `0x280b6668`, and the performance view's notice handler `0x280b712c`, which handles preset
    events and the setting notices 0x14 / 0x15 / 0x19 / 0x1a) call the first two, in that order, while the view's
    TAP ring flag (+0xbd) is set, and `0x280dd73c` only when it is clear.
  - Task 29, the tap tempo LED task `0x280dd590` ([kernel.md](kernel.md)). Every 1 ms, while the app is ready, the
    flash flag is set and FS12's function type is 1 (byte +0x1A of the switch function table `0x28185324`), it
    switches ring 11 between lit and off (`0x2808a1d8` with 1 and 0) every half beat, timed from the period in ms
    at `0x281b9b3c`, with its colour set through `0x2808a17c`. It keeps the ring off while overlay 1 or 2 shows.
  So the TAP ring flashes at tempo by record writes from the main program (byte +1 alternating 2 and 1), not by the
  panel's blink modes. `0x280b3790` and `0x280b41cc` use mode 6 with 333 (nominally a 3 Hz blink, about 3.3 Hz by
  the pass-time estimate); no main-program call with mode 10 was found.
- **Colour and brightness.** [verified offline] One RGB colour per ring. PWM1 channels 1..6 drive two rings at a
  time over 6 multiplex phases of 2.16 ms (about 77 Hz per frame, `panel:0x00001080`). PWM1 counts at 32 MHz
  (96 MHz / 3, `panel:0x00000f30`) with six single-edge outputs, not inverted. Each phase stops the timer, clears
  the counter, loads each output's match with its colour byte halved (0..127, so a pulse of 0..3.97 us) and
  restarts; the period match (255) does not reset the counter, so each output switches at most once each way per
  phase. How bright a given value looks depends on the PWM's set behaviour and the ring driver circuit (open
  question). There is no brightness command: brightness is the RGB values. All rings are black at power-on.

### Scribble strips (type 2)

- **Displays.** [verified offline] 13 monochrome 128 x 32 LCDs with ST7565-type controllers on one SPI bus (8 MHz),
  picked by a 4-bit select (0..12, `panel:0x00001da8`). Strip 12 is the EXP indicator. Contrast is fixed at init;
  there is no backlight or contrast command. Each has a 512-byte framebuffer at `panel:0x100011a0 + 0x200*i`
  (4 bands of 8 rows x 128 columns).
- **Redraw.** [verified offline] The refresh task sends all 13 framebuffers every 50 ms plus about 7-10 ms of
  transfer, so a change shows within about 60 ms.
- **Record as the panel reads it.** [verified offline]

| Offset | Field | Flag |
|---|---|---|
| +0 | strip 0..12 | |
| +2 | u16 flags | |
| +4..+7 | title x, y, align, font | |
| +8 | title text, 21 bytes (20 characters and a NUL) | 0x002 |
| +0x1d..+0x20 | line 0 x, y, align, font | |
| +0x21 | line 0 text, 12 bytes | 0x004 |
| +0x2d..+0x30 | line 1 x, y, align, font | |
| +0x31 | line 1 text, 12 bytes | 0x008 |
| +0x3d..+0x42 | icon A: x, y, align, draw mode, set, index | 0x010 |
| +0x43..+0x48 | icon B: same | 0x020 |

  Other flags: 0x040 clear the framebuffer to black first, 0x080 fill it white, 0x100 inverted display on, 0x200
  inverted off (applied at refresh). Bit 0 and bits 10..15 are unused. Work order: clear, fill, invert, title,
  line 0, line 1, icon A, icon B. End each text with a NUL inside its field: titles of up to 20 characters, lines of
  up to 11.
- **Drawing.** [verified offline] Text (`panel:0x00002b60`) is drawn opaque; characters a font lacks are skipped.
  (x, y) is the anchor; align 0 centre/top, 1 right/top, 2 left/centre, 3 centre/centre, 4 right/centre,
  5 left/bottom, 6 centre/bottom, 7 right/bottom, anything else left/top. For centre and right alignment the panel
  drops trailing characters until the text starts at x >= 0. Keep every item inside the 128 x 32 area. Icons
  (`panel:0x00002988`) use draw mode 0 copy, 1 OR, 2 erase. Icon B is drawn only when icon A names a glyph, so
  fill icon A whenever B is used.
- **Partial updates.** [verified offline] Field bits without 0x040 draw over the old pixels, so a shorter new text
  leaves the old one's tail. A full redraw sends 0x040 with the field bits. The main's `0x2808a264` sets 0x040 and,
  if it was already pending, drops the field bits: it blanks the strip.
- **Fonts.** [verified offline] Six fonts of 128 glyph slots each (pointer lookup `panel:0x00002940`, extra column
  gaps 3, 3, 1, 1, 3, 2): 1 and 2 large 22 px capitals and digits (1 with a few more symbols, including up/down
  chevrons), 3 a 15 px font with nearly all printable ASCII, 4 font 3 in a 50% checkerboard (greyed), 5 a 14 px
  font of digits and a few capitals, 6 a 7 px font for unit text.
- **Icon sets** (+0x41 / +0x47). [verified offline; what each glyph means is our reading of the pictures] 0: 9
  note-value glyphs, 13 px. 1: 6 shapes, 26 px (triangles, circle, square, solid and greyed). 2: 12 items (small
  triangles, a full-strip frame, a dotted line, chevrons, a PRESET banner solid and greyed). 3: 18 items (snapshot
  camera icons 1..8 outline and filled, a SNAPSHOT banner with down and up chevrons). Use indexes below each set's
  count.

## Hook points

All on the main-program side; the panel image itself is not a sensible place for a feature.

- **What can be shown** is exactly what these two records describe. The panel keeps no other state, so resending
  every record restores the look after a panel reset [verified offline]. There is no message that writes pixels
  directly, so arbitrary graphics are not possible.
- **Unused capacity worth using** [inferred: suggestions]: the two icon slots with the built-in glyphs, the inverted
  flag (a cheap "selected" look), font 4 (greyed text), mode 10 (free blink) and mode 6 (re-phased whenever a mode-6
  ring gets a new period: good for tempo-locked blinking). For a dim look, send a low RGB lit (code 2), as stock does.
- **The TAP ring belongs to task 29** while the flash flag `0x281b9b40` is set [verified offline]: other writes to
  ring 11's mode are overwritten every half beat. A feature that wants ring 11 for something else calls
  `0x280dd73c` first (ring dark, flash flag cleared); the next performance-view refresh turns it back on while the
  TAP ring setting is on [inferred: advice from the code read, not tried].
- **Stock setters for every strip field.** [verified offline] All take the strip number 0..12 first and hold the
  lock `0x28173a08` while they write the record at `0x28174a38 + 0x4a*s`:
  - title: position `0x2808a4c0` (s, x, y), align `0x2808a4f4`, font `0x2808a490`, text `0x2808a420`;
  - lines: position `0x2808a640` (s, line, x, y), align `0x2808a67c`, font `0x2808a608`, text `0x2808a524`
    (s, line, text);
  - icons: position `0x2808a798` (s, slot, x, y), align `0x2808a7dc`, draw mode `0x2808a818`, glyph `0x2808a6b4` /
    `0x2808a72c` (s, slot, set, index; flag 0x010 for slot 0, 0x020 for slot 1);
  - invert `0x2808a3bc` (s, on: flag 0x100 or 0x200), fill white `0x2808a36c` (flag 0x080), clear only
    `0x2808a320` (flags become 0x040), blank `0x2808a264` (and `0x2808a2cc`, the same without waking the task).
  The position, align, font and draw-mode setters write the byte only: no flag, no dirty mark, no wake-up. They take
  effect with the next text or icon setter for the same strip, which sets its field flag, marks the strip dirty
  (`0x28174a1c + s`, `0x28174a18`) and signals the ring / strip sender task `0x28089844` (semaphore `0x281752fc`).
  So set the fields first, then the text or icon. The stock preset and snapshot layouts use icons this way
  (`0x280b3424`, `0x280b34ec`, `0x280b35c0`).
- **The whole strip record is sent.** [verified offline] The sender task copies a dirty record whole (0x4a bytes,
  `0x281564a4`) to `0x28174dfc + 0x4a*s`, then clears flag bits 1..9 in the source record: every field a feature
  writes in the record reaches the panel with the next send.
- **Fixed in the panel image:** [verified offline] the 1 s hold time (`panel:0x0000179a`), the 10 ms key scan
  (`panel:0x0000182c`), the 250 us encoder sampling and the touch threshold 20 (`panel:0x00002718`). Changing them
  means reflashing the panel through the ISP path above (with a new header version), which a feature should avoid.

## Open questions

Before any unit check, read `0x10080530` (4 bytes): `0x03150161` is the panel image this note describes; any other
value is a different panel image and the panel-side facts need re-checking. [verified on a unit: the unit these
notes were checked on reads `0x03150161`]

- **Touch codes on the Floor.** Read the main's UART0 receive state `0x100805a0` (0x18 bytes: +0 buffer, +4 size,
  +0x10 write index, +0x14 read index), then the ring `0x10080330` (0x200 bytes), right after lightly touching one
  footswitch cap without pressing. Each panel message is 16 bytes: the header {8, 1}, then {class, code, 0, 0, s32
  value}; the newest ends just before the write index (wrapping at 0x200). FS1..FS12 should give codes 0x14..0x1f,
  and pressing the preset knob code 18.
- **LED brightness curve.** How bright each PWM value looks (one pulse of 0..3.97 us per 2.16 ms phase). A scope on
  a PWM1 output, or a camera on rings whose colour is read from `0x281751c0 + 0xc*ring` (bytes +8..+0xa), settles it.
- **Blink pass time.** The 0.9 ms per pass is an estimate from the code. Film a ring in mode 6 with word 333 (record
  byte +1 = 6, word +4 = `0x14d`) and count the flashes: about 3.3 Hz confirms the estimate, 3.0 Hz means a pass of
  1 ms.
- **Board wiring.** The reset line and the two handshake pairings above are inferred from code on both sides; the
  board schematic or a continuity check settles them.
- **Touch controller part.** Read the chip marking to confirm the AT42QT2120.
- **Exact part number.** Read the part ID through ISP, or the PCB marking.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x10002754` | uiComm_receive (main) | H | toggles GPIO7\[15\] (= panel P2.10), reads header and payload; main task 0x2808b788 posts type 1 as events |
| `0x100028c0` | uiComm_send (main) | H | waits for GPIO6\[24\] (= panel P3.0) to toggle, sends header {min(len,128), type} and payload |
| `0x10002970` | uiComm_init (main) | H | pulses GPIO7\[16\] (panel reset), sets handshake lines, UART0 250000 8N1, waits for the panel's "READY"+version and stores the version |
| `0x10006558` | ui_ledGpioSet | H | (ledId<15, on): GPIO port/pin from tables 0x1000c1d8 / 0x1000c214 -> 0x10003d28 |
| `0x10080330` | g_uart0RxRing | H | 512-byte receive ring of the panel link (holds the last ~32 panel messages) |
| `0x10080530` | g_panelVersion | H | u32 panel firmware version from READY bytes 5..8 (getter 0x10002afc) |
| `0x100805a0` | g_uart0State | H | UART0 driver state, 0x34 B: +0 rx buffer (0x10080330), +4 size (0x200), +0x10 write index, +0x14 read index, +0x30 error flag |
| `0x2807be40` | uiIspComm_enterIsp (main) | H | holds GPIO7\[15\] low (panel ISP pin P2.10) and pulses GPIO7\[16\], opens UART0 for the NXP ISP |
| `0x2807c104` | uiIsp_readStoredVersion | H | opens stream 0x10080574 on eMMC sector 0x880a (Entry 3 container header), reads 16 bytes, returns word 1 (version) through the pointer |
| `0x2807c18c` | uiIspUpdate_run (main) | H | checks the "1234" magic and word sum, then NXP ISP: sync 12000, U 23130, P/E 0 17, W 0x10000200 1024 + C, OK/RESEND per block |
| `0x28089844` | uiDisplay_panelSendTask | H | task 2, the ring / strip sender: waits on sem 0x281752fc; sends dirty ring records as type 3 (12 bytes) and dirty strip records whole as type 2 to the panel MCU |
| `0x2808a17c` | uiDisplay_setLedRingColor | H | (fs<12, 0x00BBGGRR): stores R,G at +8 and B at +0xa of the ring record, marks dirty, signals the strip task (sem 0x281752fc) |
| `0x2808a1d8` | uiDisplay_setLedRingMode | H | (fs<12, m): m 0->code 1 (off), 1->2 (lit), 2->6, 3->10 at record +1, marks dirty, signals |
| `0x2808a264` | uiDisplay_stripBlank | H | sets strip flag 0x40 (panel: clear the strip first); if already pending it drops the field bits 0xbe, so the strip is blanked |
| `0x2808a2cc` | uiDisplay_toggleStripBlank | H | (strip) 0x40 set -> drop 0xbe, else set 0x40; dirty, no signal |
| `0x2808a320` | uiDisplay_setStripClearOnly | H | (strip) flags := 0x40 (clear, all field bits dropped), dirty, signal |
| `0x2808a36c` | uiDisplay_setStripFillWhite | H | (strip) flag 0x80, dirty |
| `0x2808a3bc` | uiDisplay_setStripInvert | H | (strip, on) flag 0x100 (on) / 0x200 (off), dirty |
| `0x2808a420` | uiDisplay_setStripText | H | (strip 0..12, text): worker 0x2808a426 copies up to 21 bytes to record +8 (keep titles to 20 characters plus NUL), sets flag 2, signals; line text 0x2808a524 / 0x2808a52a |
| `0x2808a490` | uiDisplay_setStripTitleFont | H | (strip, font) +7, no flag/dirty |
| `0x2808a4c0` | uiDisplay_setStripTitlePos | H | (strip, x, y) record +4/+5, no flag/dirty |
| `0x2808a4f4` | uiDisplay_setStripTitleAlign | H | (strip, align) +6, no flag/dirty |
| `0x2808a524` | uiDisplay_setStripLine | H | checked entry (strip <= 12) of 0x2808a52a |
| `0x2808a608` | uiDisplay_setStripLineFont | H | (strip, line, font) +0x20 + 0x10*line, no flag/dirty |
| `0x2808a640` | uiDisplay_setStripLinePos | H | (strip, line, x, y) +0x1d/+0x1e + 0x10*line, no flag/dirty |
| `0x2808a67c` | uiDisplay_setStripLineAlign | H | (strip, line, align) +0x1f + 0x10*line, no flag/dirty |
| `0x2808a6b4` | uiDisplay_setStripIcon | H | (strip, slot, set, index) +0x41/+0x42 + 6*slot, flag 0x10 (slot 0) / 0x20 (slot 1), dirty, signal |
| `0x2808a72c` | uiDisplay_setIconNoWake | H | same as 0x2808a6b4 without waking the task |
| `0x2808a798` | uiDisplay_setStripIconPos | H | (strip, slot, x, y) +0x3d/+0x3e + 6*slot, no flag/dirty |
| `0x2808a7dc` | uiDisplay_setStripIconAlign | H | (strip, slot, align) +0x3f + 6*slot |
| `0x2808a818` | uiDisplay_setStripIconMode | H | (strip, slot, draw mode) +0x40 + 6*slot |
| `0x2808ad58` | ui_familyLedColour | H | (UI block family id, lit) -> pointer to 3 colour bytes R,G,B in 0x2808ae40..0x2808ae8f; not the browser category or the flow block type |
| `0x2808b788` | ui_panelCommTask | H | uiEvent.c task prio 0x41: reads uiComm 0x10002754, posts type-1 messages as events |
| `0x2808b7e0` | ui_scanFootswitches | H | 13 switches, posts class 1 codes 0x20+k (1 press,2 rel,3 rel-before-hold,5 hold) |
| `0x2808c0a4` | ui_setLed | H | key code -> LED id: 0->0, 1->1, 2->4, 3->2, 4->5, 5->3, 8->6, 0x1f->0xb; called from setting_set ids 0..5, 8, 0x1f |
| `0x280b41cc` | fsPerf_paintStompSwitch | H | title centred (0x40,0x10, align 4), font 3 on / 4 off; ring lit with node RGB or custom colour when on; when off ring off (setting 25 = 0) or lit dim (1); selected switch gets icon set 2 index 5; looper blocks blink (mode 6, word 0x14d) in looper states 3 / 6 |
| `0x280b6238` | fsPerf_refreshAll | H | per mode / layout painters, then 0x280b4e44, 0x280b3f48, 0x280b5858, TAP ring (off when setting 26 = 0, else 0x280dd6a8 + 0x280dd6dc with 60000/BPM) |
| `0x280b712c` | fsPerf_onNotice | H | performance view notice handler: preset-management events, else setting notices 0x14 (+0xbb), 0x15, 0x19 (+0xb7, dim-or-dark ring flag), 0x1a (+0xbd, TAP ring on); 0x15 / 0x1a refresh the TAP ring |
| `0x280b7fd8` | fsPerf_onKey | H | footswitch view keys: 0x20+k contact, 0x14+k touch of FS k+1 (press flag +0x77+k), hold 0x14..0x18 / 0x1a..0x1e touch-select, 0x19/0x1f excluded |
| `0x280bdef0` | fsStompModel_ledColour | H | (model, colour index, on) -> colour as 0x00BBGGRR (the form 0x2808a17c takes): bright or dim variant |
| `0x280dd590` | tempoLed_task | H | task 29: every 1 ms, while the app is ready, flash flag 0x281b9b40 is set and FS12's function type is 1, switches ring 11 lit / off every half beat (period in ms at 0x281b9b3c); ring off while overlay 1 or 2 shows |
| `0x280dd6a8` | tap_setBlinkPeriod | H | (word) skipped if same word and ring-on flag 0x281b9b40; else ring 11 code 6 + word |
| `0x280dd6dc` | tap_ringOn | H | sets 0x281b9b40; ring 11 code 2, colour 0x280ddac0 or 0x280ddabc by 0x2809305c / view +0x1a |
| `0x280dd73c` | tap_ringOff | H | if the flash flag 0x281b9b40 is set: ring 11 dark (code 1) and clears the flag; called by the performance-view writers while the TAP ring setting is off |
| `0x281141ac` | boot_failure | H | RAM only: error code -> 0x282c5728 (err >= 0 keeps the old one), flag 0x282c5724 = 1, red error label if the display is up; boot continues; nothing persistent |
| `0x2811525c` | app_main | H | boot task entry (slot 0, prio 1): start-up steps, panel and partition checks, power-on mode dispatch (0x28115a74), the app; then sleeps 1 s at a time forever; also looks up the boot pictures by name |
| `0x28115608` | app_main panel-update loop | H | compares stored Entry 3 version with the panel's READY version (0x10002afc); differ and stored != -1 -> message 0x28114f6c, 0x2807c18c, uiComm_init again, repeat |
| `0x281564a4` | memcpy | H | newlib memcpy, 64-byte unrolled aligned loop (277 callers) |
| `0x28174a38` | g_stripRecords[13] | H | 13 scribble-strip records of 0x4a B (0..11 = FS1..FS12, 12 = EXP indicator): +2 u16 changed-field bits (2 title, 4/8 line 0/1, 0x10/0x20 slot 0/1, 0x40 blank, 0x80, 0x100/0x200), +4..+7 style bytes, +8 title\[21\], +0x1d+0x10*n line n attrs (4 B) + text\[12\] ... |
| `0x281751c0` | g_ledRingRecords[12] | H | 12 LED-ring records of 0xc B (FS1..FS12): +0 index (filled on send), +1 mode code (1 off, 2 lit, 6, 10), +4 u32 value (blink/level, e.g. 0x14d, 500), +8 R, +9 G, +0xa B; dirty bytes 0x28174a2c\[12\], any-dirty 0x28174a19; lock 0x28173a08 |
| `0x28185324` | g_fsFunctionTable | H | per-switch function table: +4+2*fs u8 type, +5+2*fs u8 argument (preset / snapshot number for 0xd / 0xe); setter 0x280b3050(table, fs, type) accepts 0xc on any number of switches; getter 0x280b3048 |
| `0x281b9b3c` | g_tapPeriodMs | H | TAP blink period in ms, read by task 29 0x280dd590 |
| `0x281b9b40` | g_tapFlashOn | H | u8 TAP flash flag: set by 0x280dd6dc, cleared by 0x280dd73c; task 29 blinks ring 11 while it is set |
| `panel:0x000000e4` | panel_reset | H | copies flash 0x5d7c..0x6774 to 0x10000000 and 0x6774..0x7434 to 0x20000000, zeroes bss, starts the RTOS with the init task |
| `panel:0x000005b8` | panel_taskCreate | H | (entry, prio, stack, size, arg): creates one of 16 task slots of 0x30 bytes |
| `panel:0x00000746` | panel_initTask | H | clock init, GPIO power, app init 0x1d1c, then idles |
| `panel:0x00000758` | panel_clockInit | H | 12 MHz IRC, PLL0 x8, CPU and peripheral clock 96 MHz (LPC177x/8x register layout, PLOCK bit 10) |
| `panel:0x00000e54` | enc_sample | H | (enc) quadrature step: table 0x2e00 (4 counts/cycle) for 0..5, 0x2dc0 (1 count/cycle) for 6..7, adds to the count |
| `panel:0x00000f30` | led_pwmInit | H | PWM1: PR 2 (32 MHz), MR0 255, MCR 0 (no reset), PCR 0x7e00, LER 0x7f, TCR 9; pins IOCON 0x32 |
| `panel:0x00001080` | led_pwmFrame | H | 6 multiplex phases: select lines P3.5/P0.23/P3.6 = phase, PWM1 ch1-3 = ring k, ch4-6 = ring k+6, value = colour byte / 2 |
| `panel:0x00001144` | uiComm_receive | H | toggles P3.0 (ready line to the main), reads 8-byte header {u32 len, u32 type}, payload up to the buffer size, discards the rest |
| `panel:0x000011d8` | uiComm_send | H | (type, buf, len): waits until main's line P2.10 reaches the expected level, flips the expectation, sends header {len<=128, type} and payload |
| `panel:0x00001350` | strip_refreshTask | H | task: writes all 13 framebuffers (4 pages, columns 127..0, XOR if inverted) to the LCDs, then sleeps 50 ms |
| `panel:0x000013b8` | led_pwmTask | H | task: loops led_pwmFrame with 2160 us per phase |
| `panel:0x000013c4` | led_stateTask | H | task: per pass (900 us sleep) applies off/lit and toggles blinking rings between colour and black every half-period passes |
| `panel:0x000014d4` | led_setPeriod | H | (ring<12, word): half-period = max(word/2, 1) passes; if the ring is in state 2, every state-2 ring restarts dark |
| `panel:0x00001598` | led_setState | H | (ring<12, state 0 off / 1 lit / 2 blink synced / 3 blink free), resets the ring's blink counter |
| `panel:0x000016a4` | event_post | H | calls the listeners registered for the event's class |
| `panel:0x00001704` | enc_pollTask | H | task: samples all 8 encoders every 250 us |
| `panel:0x00001758` | input_scanKeys | H | 32 keys (0..0x13 GPIO active low, 0x14..0x1f touch): press 1, release 2 (+3 if before hold), hold 5 after 1.0 s |
| `panel:0x0000182c` | input_scanTask | H | task every 10 ms: encoder events, key events, then posts class 3 (flush tick) |
| `panel:0x00001850` | event_addListener | H | (class, {handler, ctx}) into a 64-slot list per class |
| `panel:0x0000197e` | evq_append | H | appends an 8-byte event (max 100); merges consecutive class 2 code 7 events by adding values |
| `panel:0x000019c8` | evq_flush | H | on each class-3 tick: if counter panel:0x10004e78 >= 20 and events are queued, sends each queued event as a type-1 message and sets the counter to 0; else adds 10 (flushes at least three passes apart) |
| `panel:0x00001a60` | panel_rxTask | H | task: receives messages; type 2 (>=0x4a) strip record, type 3 (>=0xc) LED record; other types ignored; stops forever on a UART error |
| `panel:0x00001a9a` | panel_ledModeSwitch | H | LED record mode jump table: 1 off, 2 lit (colour), 6 blink synced (state 2 + period), 10 blink free (state 3 + period), 3/4/5/7/8/9 ignored |
| `panel:0x00001d1c` | panel_appInit | H | uiComm init + READY, input init, LED/strip init, registers queue listeners for classes 1/2 and the flush on class 3, starts receive task 0x1a60 |
| `panel:0x00001da8` | strip_select | H | (display) puts the 4-bit display number on the select pins |
| `panel:0x00002718` | touch_init | H | I2C0 400 kHz, reset P3.23, change line P0.29; device 0x1c; reads regs 0..4, writes 0x14 to regs 0x10..0x1b (AT42QT2120-style detect thresholds) |
| `panel:0x00002940` | font_glyph | H | (char, font 1..6) -> glyph pointer from tables at 0x2000020c/0x2000000c/0x2000063c/0x2000043c/0x20000860/0x20000a60 |
| `panel:0x00002988` | strip_drawBitmap | H | (display, x, y, bitmap, align, mode 0 copy / 1 OR / 2 erase, gap) draws a {w,h,data} glyph at any y |
| `panel:0x00002b60` | strip_drawText | H | (display, font 1..6, text, x, y, align 0..7, mode): measures, drops trailing chars until x>=0 for centre/right, draws glyphs; no right/bottom clipping |
| `panel:0x00002e40` | input_keyPinTable | H | 20 (port,pin) pairs for key codes 0..0x13 |
| `panel:0x00002f10` | touch_keyMap | H | 12 words 5,4,3,2,1,0,6,7,8,9,10,11: QT key bit for touch code 0x14+k (= FS k+1) |
| `panel:0x10000440` | panel_sleepUs | H | sleep the calling task for ceil(us/20) ticks (argument in microseconds) |
