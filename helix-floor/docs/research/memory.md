# Memory: segments, stacks, free RAM, the boot state, running from RAM

The main program (Entry 0) of firmware 3.80.0: where its parts live, which RAM a feature can use, how the boot decides
on a reset, and what "running a build from RAM" can and can't mean on the Floor. The segment layout itself is in
[FINDINGS.md](../FINDINGS.md) ("Main program (Entry 0)"); this note adds what was found since. The kernel, the task
list with every task's stack, and the rules for a feature's own task are in [kernel.md](kernel.md); the M0 core's
RAM is in [m0_usb.md](m0_usb.md).

## Key facts

- **Startup** [verified offline]: the reset code in segment 0 sets the main stack at `0x100011e0`
  (`0x100001e0..0x100011e0`, filled with `0xff` first), zeroes the kernel's `.bss` (to `0x10086a30`) and enters segment 1
  at `0x10088a30` with the first process stack's base and size (`0x10086a30`, `0x2000`): that stack is
  `0x10086a30..0x10088a30`, the gap between the kernel's data and segment 1. It stays the boot task's (slot 0)
  stack: after the boot that task sleeps there for good [verified on a unit: its task record].
- **The last 8 KB of segment 1 are the DSP link's frame buffers** [verified offline; contents seen on a unit]:
  `0x10089a38..0x1008ba38` is zeros in the file and is not a task stack (no task record points into it; the task
  table is in [kernel.md](kernel.md)). At start-up `dsp_msg_channels_init` (`0x2810bf34`) gives each DSP link d
  (0 or 1) two areas of 2 KB:
  - receive: `0x10089a38 + 0x800 * d`, at `+0x30` of that link's context;
  - transmit: `0x1008aa38 + 0x800 * d`, at `+0x34`.

  The contexts are `0x10082bc0` and `0x10082c0c` (`0x4c` apart). Each area is a double buffer of two 1 KB frames:
  the link's frame pump (tasks 10 and 11, kernel.md) runs each link continuously in full-duplex 1 KB frames over
  SSP0 (link 0) and SSP1 (link 1), flipping between the two buffers. SPIComm (init `0x100030dc`, frame size `0x400`)
  builds every transmit frame (`0x10002edc`): the marker `0xfacef00d`, a word holding sequence << 24, channel << 16
  and the word count, the queued messages, and `0xd00fecaf` at the end of the frame. [verified on a unit: bank-1
  read] At run time the transmit area holds four such frames and receive frames of the same kind sit below it.
  The transmit area's start and end are also held as a pair at `0x10082b10` / `0x10082b14`. Nothing in the buffers
  reaches past `0x1008ba38`. Leave the whole range alone.
- **The segment-1 tail `0x1008ba38..0x10092000` is free at run time** [verified on a unit]. The repo's modules already
  run there (FINDINGS 2026-11-15 called it "unproven"). Evidence, 2026-12-01:
  - no code or data in any segment holds an address in it (a 4-byte scan of all four segments; the few hits are
    instruction bytes that look like addresses);
  - two 32 MB SDRAM dumps taken on the unit: the only pointer into it is the repo's own info module's command handler;
  - bank 1 read back on the unit (`0x10080000..0x1008ba38`): the only word holding an address in it is
    `0x1008ba38` itself at `0x10082b14`, the end of the frame buffers (previous point);
  - a pattern written over the free part and checked after a session of normal use, twice: 6,384 words on one build,
    5,808 on another (past the modules there), **0 changed** both times.
- **Free SDRAM** for live tests is `0x29900000..0x2a000000` as FINDINGS says; the repo's tools use parts of it (see
  FINDINGS). `0x29a10000..0x29a20000` was used for module tests on 2026-12-01 without trouble [verified on a unit].
- **The boot state word `0x282c574c`** [verified offline]: built in the boot `0x2811525c` at `0x28115688`. The boot
  clears it, then ORs in bits for power-on footswitch combinations. A key is read with `0x2808c034(key)`, which tests
  bit `key` of the bitmap `0x28175ad0`; the footswitch scan `0x2808b7e0` writes the word `0x28175ad4`, so key
  `0x20 + k` is footswitch scan index k (which physical switch each index is: open question below):
  - keys `0x24` + `0x25` give `0x100` (bit 8, the "reset Global Settings" combination);
  - `0x26` + `0x27` give `0x600` (bits 9, 10);
  - `0x27` + `0x28` give `0xe00` (bits 9-11);
  - `0x28` + `0x29` give `0xc0f00` (bits 8-11, 18, 19);
  - `0x24` + `0x2b` give `0x2000` (bit 13, "clear all");
  - `0x25` + `0x2b` give `0x20000` (bit 17, requested update mode: the boot tests it at `0x2811576a`, with the word
    held in a register, before any DSP entry is opened; [update_and_boot.md](update_and_boot.md)). Line 6
    documents FS 6 + FS 12 as the update-mode combination, which fits key `0x20 + k` being FS k+1 [inferred].
- **Seen on a unit.** [verified on a unit, 2026-12-01, read-only memory reads] The boot state word read 0 after a normal restart.

  An empty Globals file 3 adds `0xf00`. Then, when the persistent boot flag (the pending boot request read by
  `0x28110aac`) is set, it **replaces** the word with `flag << 8`, overriding the switches, and the flag is deleted.
  A firmware install ends with flag 1, so an install's first boot and the footswitch globals reset both have state
  `0x100`; nothing later tells them apart. The getters `0x28114a20..` test single bits (bit 8 Globals, 9 setlists,
  10 presets, 11 IRs, 12 rebuild presets, 13 "clear all", 14 load-time measuring (no effect), 16 clear current preset,
  18 user model defaults, 19 Favorites; [storage.md](storage.md) lists what each wipes). The boot shows a message for
  each reset value (`0x28114acc`).
- **The DSPs' memory is not readable from the ARM** with the repo's peek (SDRAM only). It can be read through the audio
  path instead; see FINDINGS 2026-12-01 ("Reading DSP memory through the audio output").

## Running a build from RAM

- **The Stomp's way is closed** [verified on a unit, FINDINGS 2026-11-01]: the Stomp restarts into the processor's USB
  boot loader (`1fc9:000c`) when its program leaves `BootIntoDfu!` at `0x1001ff00`. The Floor's update mode is run by
  the main program itself (it enumerates as Line 6's own device), and a probe build that left the note before every
  software restart came back normally: the Floor's bootloader ignores it. Only the boot-select pins remain.
- **What replaces it** [verified on a unit]: the screen mirror's editor command `0x50` (peek / poke / call, every build
  with `NAM_SCREEN_MIRROR=1`) and `floor/auto/floor_poke.py` (`patch_atomic`, `write_bulk`) load a feature's
  position-independent module into free SDRAM and point its hooks at it, checking the stock bytes first; a restart
  undoes it. FINDINGS' "dev mode only" list are such tests; the IR/NAM filter and the settings framework were proven
  this way before any image was built.
- **Not tried**: a loader inside our own firmware (fed through the same command) that copies a whole new main program
  into place and jumps to its entry, serving changed eMMC entries from RAM as the Stomp's loader does. Nothing rules it
  out; the unknowns are the state the USB, display and DSP links are in after a warm jump, and the clocks the
  bootloader leaves (the bootloader is not in the `.hxf`).

## Open questions

- Which physical footswitch each scan index is: on the unit, hold one footswitch and read the word `0x28175ad4`
  (4 bytes); the bit k that is set is that switch's scan index (key `0x20 + k`). Repeat for each switch.
