# Storage (eMMC map, stores, IR files, resets)

This note covers how the Floor's main program keeps user data on the eMMC: Entry 0 of firmware 3.80.0. Sectors
are 512 bytes, and sector numbers are absolute. Code is Thumb, so code addresses here are even; add 1 to call one.
RAM addresses are given as they are. FINDINGS.md already has the partition table, the "not in the table" ranges,
the scan for zeros (2026-11-14) and the FOCUS11 data loss (2026-11-15; FOCUS11 was a test build whose oversized
picture entry was written on past its partition, over user data). This note places every user store on that map
(including one range FINDINGS lists as unused), says what each store holds, and describes a power-cut fault in the
store's repair path (shown in emulation, 2026-12-01).

## Key facts

- **The store mechanism (`rJFS` in the firmware's file names).** [verified offline] A store is a contiguous run of
  sectors cut into N equal slots of S sectors, one slot per file. Files have no names and no directory, only an
  index 0..N-1. A slot starts with two 12-byte header records `{u32 length, u32 sequence, u32 CRC-32 of length and
  sequence}`, followed by copy 0 and copy 1 of the file, each up to M = (S x 512 - 24) / 2 bytes. A read takes the
  copy with the higher sequence (copy 0 on a tie). A write goes to the older copy, and closing the writer commits
  it by writing that copy's header with sequence + 1. An aborted write leaves the other copy valid. [verified
  offline, emulated] A write first overwrites the target copy's header with an invalid record (the slot's first
  sector, which holds both headers and the start of copy 0), then writes the data, then the first sector again
  with the new header.
- **No data checksum; blank is empty.** [verified offline] The CRC covers only the header record; users add their
  own checks (the IR store: a word sum and an MD5). A slot of all zeros reads as an empty file, so a zeroed range
  is a valid empty store and needs no format step. Capacity is fixed at set-up; a free file has length 0.
- **Calls.** [verified offline] Set-up (no disk access): `0x2811268c(fs, locks, lock bytes >= 2N, base, total,
  S)`, or `0x281125ec` with a cache buffer of your own. Open `0x28112020` (stock callers use the veneer
  `0x281121e8`): mode 0 read, 1 write (truncate), 2 modify (copies the newest data into the older copy first).
  Read `0x28112338`, write `0x28112498` (clamps at M), seek `0x281123ec`, close/commit `0x28112290`, abort
  `0x28112568`, size `0x281128b8`, tag (the newest header's CRC) `0x28112918`, delete `0x281127fc`, format
  `0x2811271c`. Open checks both headers (`0x28111dac`) and repairs a bad one (see below). A store object is 0x7C
  bytes and a handle 0x58; at most 5 writers can be open per store. Each store object keeps its own lock bytes
  (the array at `+0x1C`). Open keeps the header records in static RAM. [verified offline, emulated] Size and tag
  also run the header check and repair, so a size query can write.
- **Calling context for patch code.** [verified offline] The store code has no lock of its own and keeps open
  state in static RAM. The stock callers are the boot, the USB editor and librarian handlers, and UI handlers,
  each holding only its own store's mutex around the store calls. A mutex lock taken in an interrupt returns -1
  without locking (kernel.md). So patch code must run in a task, never an ISR, and hold the owning store's mutex
  from open to close. The safe choice is the editor session task, holding the IR mutex `0x2818f8b8` when touching
  IR slots.
- **Window reads.** [verified offline] The eMMC stream reader (`0x100043bc`) reads through a window; a read that
  ends exactly at the window's end also loads the next window. Keep the end of data a stream reads below a window
  boundary rather than equal to it (pictures.md has the 16 MiB picture window).
- **eMMC map of every store.** [verified offline] Every store set-up call in the firmware was resolved. "Bytes per
  copy" is M, the largest file:

  | Store | Base sector | Sectors | Sectors/file | Files | Bytes per copy |
  |---|---|---|---|---|---|
  | User IRs | 0x1da80 | 0x1202 | 0x24 | 128 | 9204 |
  | Globals | 0x1ec82 | 0xa0 | 0x14 | 8 | 5108 |
  | Setlists | 0x1ed24 | 0xa0 | 0x14 | 8 | 5108 |
  | Presets | 0x1edc6 | 0x80400 | 0x200 | 1026 | 131060 |
  | Raw Presets | 0x9f1c8 | 0x80400 | 0x200 | 1026 | 131060 |
  | User model defaults A | 0x1a0d0d | 0x640 | 0x640 | 1 | 409588 |
  | appGlobalParams | 0x22174a | 0xa0 | 0x28 | 4 | 10228 |
  | IR Marketplace index | 0x2217ea | 0x80 | 1 | 128 | 244 |
  | Preset Marketplace index | 0x22186c | 0x406 | 1 | 1030 | 244 |
  | Preset Marketplace data | 0x222073 | 0x80400 | 0x200 | 1026 | 131060 |
  | IR Marketplace data | 0x2a2474 | 0x1202 | 0x24 | 128 | 9204 |
  | Boot request (pending reset) | 0x2a3677 | 4 | 4 | 1 | 1012 |
  | Favorites | 0x2a367c | 0x100 | 0x100 | 1 | 65524 |
  | User model defaults B | 0x2a377e | 0x488 | 0x488 | 1 | 296948 |

  Factory images, all firmware partitions the size of their store [verified offline]: entry 10 IRs (0x11f5c9),
  11 Presets (0x12090d), 12 Setlists (0x12086d), 13 Globals (0x1207cc), 14 Raw Presets (0x1a134e).
- **0x22174e..0x2a3c07 (about 260 MiB) is in use** (supersedes FINDINGS 2026-11-14, which lists it as unused).
  [verified offline] It holds appGlobalParams, both Marketplace stores, the boot request, Favorites and model
  defaults B, back to back up to partition 15's header. 0x1d03e..0x9f1c6 is user data too.
- **The unused range: 0x3b7607..0x3fffff (about 145 MiB).** [verified offline] It lies between the end of
  partition 15 and the repo's picture store at 0x400000, and no stock store set-up or stream open refers to it.
  [verified on a unit] It read as zeros (FINDINGS 2026-11-14). Caveats:
  - [verified on a unit, FINDINGS 2026-11-15] Every entry of a build must fit its partition: FOCUS11's did not,
    and its install overwrote user data. The repo's partition guard checks this at build time; it must also keep
    entry 15 (ends 0x3b7607) inside its partition.
  - [inferred] An official update with a new layout could take the range over. Read-scan it before the first
    write, and stay clear of 0x400000 and up (the repo's pictures, icons and backgrounds).
  - [verified offline] The only other range no stock code refers to, 0x1927c..0x1cfbc, was partly written by
    FOCUS13 (a later test build with a smaller oversized picture entry, FINDINGS 2026-11-15). Do not use it.
- **Store registry and backup.** [verified offline] Stores register by name in a 10-entry registry (`0x281c500c`,
  register `0x280ea374`; factory images through `0x280ea5ec`). A new name takes the first free entry; registering
  a name again reuses its entry and replaces the store object. The boot registers Globals first (`0x280fa034`,
  called at `0x2811567e`, before the reset word is built), then IR (`ir_init` from the app's task set-up), then
  the preset manager's stores (Globals again, Presets, Raw Presets, Factory Presets, Setlists, Factory Setlists).
  So the registry holds 0 Globals, 1 IR, 2 Presets, 3 Raw Presets, 4 Factory Presets, 5 Setlists, 6 Factory
  Setlists (7-9 empty), and its Globals entry ends up holding the preset manager's object (`0x281e8f60`, below).
  [verified on a unit: read-only librarian queries 0x69 / 0x6C, FINDINGS 2026-12-01] The same order read back; the
  file counts read 8, 128, 1026, 1026 and 8, and stores 4 and 6 are refused with -46. Globals file 3 read back as
  the eight setlist names. [verified offline] The librarian's backup commands work on the registry: 0x69 lists the store names, 0x6a streams every file of a store, 0x6b one
  file, 0x6c gives a store's name and file count. Only stores 0-3 and 5 (the user stores) are allowed. USB service 1
  (`usbFileManager.c`, `0x280eac14`) is a byte-command file manager over the same registry: list stores, open,
  read or write in chunks, close and commit, sizes, a whole-store dump and the store geometry (base sector, sectors
  per file, file count, bytes per copy). Its writes go straight to the store (editor_protocol.md has the commands).

## What the stores hold

- **IR file format (one file per slot, index = slot 0..127).** [verified offline] At 0: a 0x6C-byte record
  `{u8 channels (1..2) @+0, u8 length class (0/1/2 = 512/1024/2048 samples) @+1, u32 sum of the sample words @+4,
  char name[64] @+8, char md5_hex[33] @+0x49}`. [verified offline, emulated] The firmware recomputes the MD5 of the
  sample bytes on every write, and a write with a wrong sum is refused with nothing written. At 0x200: the samples,
  as 32-bit words that the M4 does not interpret. File length = 0x200 + 4 x samples x channels; a 2048-word NAM
  capture takes 8704 bytes of the 9204 available. RAM keeps a copy of the records at `0x2818f8c0` (128 entries of
  0x70 bytes: the record, then the file size at `+0x6C`, 0 = empty). The screen reads names only from this table.
  Slot i starts at sector 0x1da80 + 0x24 x i. [inferred] FOCUS11 wrote up to about sector 0x1eb0f, which ends
  inside slot index 117 (slot 118 counted from 1). That roughly fits the loss of slots 1-119 and the survival of
  120 and up; the loss of slot 119 is not explained (see Open questions). [verified offline] The librarian's import
  (`0x280f12fc`) takes a count of 1 or 2 and a format of 1/2/3; for a NAM capture use count 1, format 3.
- **Every boot rewrites every occupied IR file.** [verified offline, emulated] The boot load (`ir_init`
  `0x2809c1a8`, loop `0x2809c0d0`) writes each used slot back through the normal store write (`0x2809bf18`: other
  copy, sequence + 1, new MD5) and sends it to both DSPs. So each boot alternates the copy every IR is written to.
- **Marketplace IRs.** [verified offline] A second 128-slot store with the same geometry backs purchased IRs. A
  12-byte index file per slot `{u32 @+0 (key 0x7d), u32 @+4 (key 0x7c), u16 flag @+8 (key 0x7b)}` decides which
  store a slot number uses, so it adds no slots. Most IR functions test the flag (`0x2810759c`); the slot-used test
  `0x2809b8dc` uses the +4 field instead. Exporting such a slot is refused. Presets have the same arrangement.
- **Which file a preset slot uses.** [verified offline] A setlist's file holds its slot list: 128 entries of
  `{u32 preset file index, 32-byte name}`. `0x28106104` reads the current setlist's list into the preset manager
  (`0x281e8f58` + 0x1D0, so the entries start at `0x281e9128`); moving or swapping presets permutes the file
  indexes instead of moving files. [verified on a unit: a memory dump] On one unit a run of slots in setlist 0
  pointed at the next file up and two neighbouring slots were swapped. So a tool must take a slot's file index from
  the setlist's list (editor command 0x01 or 0x0E, or the setlist file); never assume setlist x 128 + slot.
- **How presets find IRs.** [verified offline] A preset file is msgpack that starts with the short tag `l6-helix`.
  An IR block stores a 1-based slot number and the MD5 of the IR's samples (dual-IR blocks store two of each). On
  load, if that slot's MD5 differs, all slots are searched for the MD5 and the block is pointed at the slot that has
  it; if none has it, the stored slot is kept. A preset-level MD5 list (a numbered section of the file) is remapped
  the same way. A stored preset is not rewritten for an IR move; after an import or a delete, only the current
  preset is remapped (the loader does rewrite a stored file in a few other cases, see
  [preset_format.md](preset_format.md)). So a moved IR is followed, and a deleted one leaves the block on an empty
  slot.
  - [verified on a unit: FINDINGS 2026-12-01, a capture sent to the DSPs as slot 1 played on a NAM block set to
    Model 1, and the IR/NAM filter's knob-1 tests] A NAM block selects its capture with its first parameter, a slot
    from 1 to 128 stepped by knob 1. The repo's IR/NAM filter (PR #37 in this repository) relies on this.
  - [verified offline] Only the IR block kinds 0x13-0x15 get the MD5 key (body key 0x1B, preset_format.md), so NAM
    presets follow the slot number only, and moving a capture breaks them.
- **Globals files.** [verified offline] 8 files at 0x1ec82 (set-up `0x280fa034`). Files 0, 1, 2, 4 and 5 are
  msgpack: a one-entry map from a set number to a list of `{id: value}` entries, read by `0x280fa8e8` and written
  by the shared writer `0x280fa4cc(file)`. The set numbers are those of editor commands 0x55 / 0x56. File 3 is
  written separately, as a name list:
  - file 0 (set 1): the Global EQ, ids 0xbe..0xcb (14 entries; written through `0x280fa730`; editor_protocol.md has
    which id is which);
  - file 1 (set 2): the Global Settings values, ids 0..0x88;
  - file 2 (set 0): ids 0x96..0xa4 (15 entries), the I/O settings: mic input low cut, USB input 1/2 trim and
    destination, return type, amp / cab link, volume knob target, headphones monitor, the re-amp sources of USB 7
    and 8, digital output level; 0x97, 0x98, 0x9d, 0xa2 and 0xa3 have no label (0x9d is a float 0..1);
  - file 3: the names of the 8 setlists (8 x 16 bytes, rewritten by the setlist rename `0x28105538`). This is why
    it survives a Globals reset and is restored from factory entry 13 together with the setlists. Editor command
    0x00 streams it.
  - file 4 (set 3): 11 model-list records;
  - file 5 (set 4): ids 0xfa..0x17d (132 entries), the Powercab and DT25 / DT50 settings (peripherals.md): 0xfa..0x143
    Powercab, 0x144..0x17b DT25 / DT50, 0x17c and 0x17d the speaker and DT selections;
  - files 6 and 7: no writer found.

  The stores behind the 0x96.. and 0xbe.. sets are `0x284e66fc` and `0x284e6990`: records of 0x2c bytes, `+0` the DSP
  parameter id the setting drives, `+4` the typed value, `+0x20` min, `+0x24` max, `+0x28` default
  (global_settings.md has the main store). Two store objects (`0x281db6bc` and `0x281e8f60`, the second set up by
  `0x28106000` for the preset manager) are set up over the same Globals sectors, each with its own lock bytes, so
  their file locks do not protect each other. [verified on a unit: the settings framework's hardware test of
  2026-12-01, two installs and a power cycle] The repo's settings framework (PR #38 in this repository) carries
  its settings across an install and a power cycle on top of file 1.
- **appGlobalParams.** [verified offline] A binary backup of the Globals settings, set up by `0x280fb364` (store
  object `0x281db738`). File 0 copies Global Settings (`0x280fb38c`), file 1 the 0x96.. set (`0x280fb47c`), each as
  a count, a table of `{u16 id, u32 offset}` entries and fixed-size records (0x28 and 0x2c bytes). It is read
  (`0x280fb568`) as a fallback when the msgpack read of the Globals file fails. A deferred save (`0x2814f14c`)
  writes each changed Globals file and mirrors file 1 and the 0x96.. set into this store; it runs from a class-3
  tick listener (`0x2814f25c`) when that listener's counter reaches 300 (300 UI ticks of 10 ms, about 3 s).
- **User model defaults (both "model list" stores).** [verified offline] Both stores hold user model defaults,
  0x122-byte block records, set up by `0x28126dd4` (one file each): A (0x1a0d0d) has one record per model id
  (0..0x340, the record at id x 0x122); B (0x2a377e) has records for model pairs, indexed through a per-id table at
  `0x283c6ae8` that the set-up builds. A model with no saved default holds an empty record (kind 8). Each store is
  rebuilt when it is empty and on reset bits 13 or 18. The ids are the model ids block records carry; [inferred]
  how they map to the model database's 863 table positions is open (editor_protocol.md). Editor commands
  0x6d / 0x6e / 0x6f read, write and reset one model's record, through the same writers as the unit's own save and
  restore of a model default.
- **Favorites.** [verified offline] One file of up to 128 records of 0x150 bytes, rebuilt empty by `0x280b2e8c`.
- **Boot request (pending reset) and demo mode.** [verified offline] The 1-file store at 0x2a3677 (`demoMode.c`
  in the firmware's file names). At boot `0x28110aac` reads it; if it holds a non-zero value, the reset word becomes
  that value << 8 and the file is deleted (`0x28110c1c`). A request of value 0 is demo mode: it stays, and every
  boot sets the reset word to 0xf00 ("Demo Mode Active. Will restore Factory Settings"), so each start-up restores
  the factory presets, setlists and IRs and resets Globals. Only the power-on keys 0x22 + 0x26 turn it on or off
  (Boot resets, below). It is written (`0x28110b60`) by editor command 0x79 when its value is non-zero
  (0x79 with 0, or with no value, deletes a pending request instead), by the restart command 0x57, and by
  `0x28114dac` with value 1 (the value an install leaves).

## Boot resets

- **The reset word.** [verified offline] The reset word `0x282c574c` is built in the boot at `0x28115688` and
  acted on in preset start-up (`0x281053bc`); the Globals reset runs earlier, in app start-up. The boot clears it,
  then tests keys held at power-on. Key `0x20 + k` is footswitch scan index k: `0x2808c034(key)` tests a bit of
  `0x28175ad0`, and the footswitch scan `0x2808b7e0` writes the word `0x28175ad4` (memory.md). In order:
  - Single keys first set the low bits that start a factory program instead of the normal one (memory.md).
  - If Globals file 3 is empty (`0x281156ec`), the boot adds 0xf00 and skips the combinations and the boot request
    below.
  - Otherwise each combination held adds its bits (several combinations add up):

  | Keys held | Reset word | Bits |
  |---|---|---|
  | 0x24 + 0x25 | 0x100 | 8 |
  | 0x26 + 0x27 | 0x600 | 9, 10 |
  | 0x27 + 0x28 | 0xe00 | 9, 10, 11 |
  | 0x28 + 0x29 | 0xc0f00 | 8-11, 18, 19 |
  | 0x29 + 0x2a | 0x1000 | 12 |
  | 0x2a + 0x2b | 0x10000 | 16 |
  | 0x24 + 0x2b | 0x2000 | 13 |
  | 0x25 + 0x2b | 0x20000 | 17 |

  - Then the boot request (above) is read. A pending request with a non-zero value replaces the word with its
    value << 8, overriding the switches, and is deleted. A pending request of value 0 is demo mode (below).
  - Keys 0x22 + 0x26 held switch demo mode and restore factory settings: they set the word to 0xf00 (erasing
    Globals, setlists, presets and IRs) and either write a request of value 0 through the request writer
    `0x28110b60` ("Demo Mode Activated") or, when such a request is pending, delete it (`0x28110c1c`, "Demo Mode
    Deactivated").

  The footswitch globals reset and an install both give 0x100. [verified on a unit: FINDINGS 2026-12-01,
  "Settings and resets"] Global Settings are back at their defaults after an install. The boot's reset message
  (`0x28114acc`) also has texts for the values 0x700, 0x110 and 0x10. **These combinations are Line 6's reset
  functions: they delete or overwrite user data (presets, setlists, IRs and NAM captures, settings). They are
  described here for reference, not as checks.**
- **What each bit does.** [verified offline]
  - 8: Globals reset. Deletes Globals files 0-2 and 4-7 and keeps file 3 (the setlist names).
  - 9: restores Setlists and Globals file 3 from the factory images.
  - 10: restores Presets and Raw Presets from the factory images; clears the preset marketplace index.
  - 11: clears all 128 IR slots (and the DSPs' copies), restores the IR store from its factory image and reloads
    it; clears the IR marketplace.
  - 12: deletes all raw presets (they are rebuilt).
  - 13: clears Globals file 3, Setlists, all presets and raw presets, the marketplace stores and all 128 IRs.
    Favorites and the user model defaults are rebuilt.
  - 14: "Measuring Preset load times" (0x4000). No key combination sets it; a boot request of 0x40 does. Its
    test (`0x28114a80`) runs once at the end of the reset handler and the result is unused, so in 3.80 it only
    shows the boot message.
  - 16: clears the current preset (`0x28114a90`, used by app start-up).
  - 17: requested update mode (a boot request of 0x200 or the keys above): the boot tests it at `0x2811576a`
    before any DSP entry is opened and runs the updater ([update_and_boot.md](update_and_boot.md)); it wipes
    nothing.
  - 18: rebuilds the user model defaults (both stores) only (`0x28114aac`).
  - 19: rebuilds Favorites (`0x28114abc`).

  **Any reset that restores IRs wipes all 128 slots, NAM captures included.** No reset touches sectors outside
  the stores above.
- **Adding a store.** [inferred] In the unused range it needs only the set-up call. Load it at boot after the
  reset handler (near `bl app_init2` at `0x28114362`): a factory IR restore runs late and clears all DSP IR slots.

## The power-cut fault in the repair path

[verified offline, emulated] When open finds one bad header and one good one, the header check `0x28111dac`
repairs the bad copy: it copies the good header over it, then copies the good copy's data (the file's length in
bytes) into the bad copy. The data is read from the wrong place: from the sector base of the store's **file 0**,
not from the damaged file's own slot. A write that is cut leaves exactly this state (the target header has already
been invalidated), so the next open "repairs" the file with file 0's data.

```mermaid
flowchart TD
    W1["Write starts: the older copy's header is invalidated"] --> W2["Data sectors of that copy written"]
    W2 --> W3["Close: header written with sequence + 1 (commit)"]
    W1 -. "power cut" .-> R1["Next open: one header bad, one good"]
    W2 -. "power cut" .-> R1
    R1 --> R2["Repair copies the good header over the bad one"]
    R2 --> R3["Stock: data copied from file 0's slot, not this file's slot"]
    R3 --> R4["Sequences equal, copy 0 wins the tie: wrong data if copy 0 was being written"]
```

- **On the store alone.** [verified offline, emulated] With a power cut after each sector write of a rewrite of
  file 3 into copy 0 (7 sector writes), every cut except before the first and after the last left file 3 reading
  file 0's data, under file 3's length and sequence. A rewrite into copy 1 read back correctly at every cut,
  because copy 0 (the file's own good data) wins the tie. The same scan on file 0 itself always read correctly.
  So any file other than file 0, in any store, is exposed while a write into its copy 0 is in progress.
- **In the IR store.** [verified offline, emulated] The real IR store code and boot loop were emulated with four
  NAM-sized IRs, with a power cut while the boot rewrote slot 3 (1-based) into copy 0. On the next boot the repair
  filled slot 3 with IR 1's data: it came up as "User IR 1" with IR 1's MD5 and samples, was sent to both DSPs and
  was written back as a new version, so both copies then held IR 1 and IR 3 was gone. Because the boot rewrites every
  occupied slot and alternates copies, a cut during any boot can replace any slot except slot 1 with a copy of IR 1.
- **Why the checks don't catch it.** [verified offline] The header CRC covers only the header, and the repaired
  header is a valid copy of the file's own good header. The data is IR 1's complete file, with its own matching
  sum and MD5, whenever IR 1 has the same length as the damaged file; every 2048-sample NAM capture is 8704
  bytes, so for NAM captures it always does. The boot's sum check passes and the MD5 is recomputed from the
  copied samples. A preset that used the lost IR keeps pointing at that slot (its stored MD5 is found nowhere, and
  the stored slot is kept) and plays IR 1; NAM blocks follow the slot number only, so they play IR 1 too.
- **The fix (2 bytes).** [verified offline, emulated] At `0x28111eb0`, inside the header check, the instruction
  that loads the repair's source sector reads the store object's base sector (the store at +8, which is file 0's
  slot). Changing it to read the start sector held in the damaged file's handle (the handle at +4, which is that
  file's own slot) makes the repair read from the right slot. Same instruction size, two bytes changed. With it,
  every cut point in both scans (rewrites into copy 0 and into copy 1) read back a committed version of the file.
  **This was shown in emulation only and has not been tested on a unit.**
- **A smaller case.** [verified offline, emulated] The invalidated header is whatever 12 bytes the writer has on
  its stack. If they read as `{length 0, a sequence not below the good one, CRC 0}`, the check sees a valid empty
  record, no repair runs and the file reads as empty. Whether the stack ever holds such bytes is not known.

## Open questions

- What the two extra preset files (1024 and 1025) are for. No stock code computes these indexes, and both read
  back empty on one unit [verified on a unit: read-only query, FINDINGS 2026-12-01]. Unit check: select each
  setlist in turn on the unit and read `0x281e9128`, 0x1200 bytes (128 entries of 0x24 bytes); the u32 at +0 of
  each entry is that slot's file index. A value 0x400 or 0x401 shows a slot using file 1024 or 1025; none in all 8
  setlists means they are unused spares.
- Confirm that footswitch scan index k (key `0x20 + k`) is FS k+1 (memory.md): with the unit running normally,
  hold one footswitch and read the word `0x28175ad4` (4 bytes); the bit that is set is that switch's index.
- Where FOCUS11's write ended: the arithmetic puts the end inside slot 118 (1-based), but the loss reached slot
  119. The exact end sector of that install's Entry 9 write (a record of the install, not in the firmware) would
  settle it.
- Whether an eMMC sector write is atomic on power loss (a slot's first sector holds both headers and copy 0's
  start): the eMMC's datasheet. The emulation cut only between whole sectors.
- Whether a future official firmware uses the unused range: only that firmware's store set-up calls can tell.
- The repair fix, and a store added in the unused range, on real hardware: a scratch store there (write file 3
  into copy 0, cut the power before close, reopen) would show the stock fault and then the fix without touching
  user data. This needs a write test, outside read-only checks.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100043bc` | emmc_stream_read | H | a read that reaches the window end exactly also loads the next window (moves the window) |
| `0x2808b7e0` | ui_scanFootswitches | H | 13 switches, posts class 1 codes 0x20+k (1 press,2 rel,3 rel-before-hold,5 hold) |
| `0x2808c034` | ui_isKeyDown | H | bit 'code' of 0x28175ad0; footswitch scan writes word 0x28175ad4 (codes 0x20+k) |
| `0x2809b8dc` | ir_slotUsed | H | (slot0) -> file present |
| `0x2809bf18` | irStore_write | H | emulated import: copy 1 first (seq 1), MD5 correct; wrong checksum -> raise -3, nothing written, returns 0 |
| `0x2809c0d0` | ir_loadAll | H | boot: fills RAM table 0x2818f8c0 (128 x 0x70) |
| `0x2809c1a8` | ir_init | H | emulated on a fake eMMC: rjfs_init + boot loop; every occupied IR file is rewritten each boot (seq +1, other copy) and sent to both DSPs |
| `0x280b2e8c` | favorites_rebuild | H | opens Favorites file 0 mode 1 and writes 128 empty 0x150-byte records (+0x2c = 8, ff ff ff ff) |
| `0x280ea374` | storeRegistry_register | H | (fs, name): first free entry of the 10 at 0x281c500c, or the entry with the same name (store object replaced) |
| `0x280ea5ec` | storeRegistry_registerFactory | H | registers a read-only factory image store (Factory Presets, Factory Setlists) in the same registry |
| `0x280eac14` | svc1_usbFileManager | H | service 1: byte commands 0, 1, 2, 3, 4, 0x10, 0x80 and transfer modes 0x20 / 0x40 / 5 / 0x90 over the store registry |
| `0x280f12fc` | lib_validateIrImport | H | validator of 0x09: 0x70 slot, 0x6d name, 0x71 sum, 0x72 channels 1..2, 0x73 class 1..3, optional 0x7b..0x7d, 0x6e samples (str16, last) |
| `0x280fa034` | globals_init | H | rjfs_init(0x281db6bc, locks, 0x10, 0x1ec82, 0xa0, 0x14) + register "Globals" |
| `0x280fa4cc` | globals_writeFile | H | (n) shared Globals writer; n 0 = Global EQ (byte 01 + map of 14, ids 0xbe..0xcb), 2 = ids 0x96..0xa4, 5 = ids 0xfa..0x17d (byte 04 + map16 132), 3 nothing |
| `0x280fa730` | globals_writeFile0 | H | tail call 0x280fa4cc(0): saves the Global EQ store |
| `0x280fa8e8` | globals_readFile | H | (file): opens Globals file n (fs 0x281db6bc, inits on demand), reads it whole, msgpack-parses a 1-entry map {set: \[{id: value}...\]} and applies it (0x280fa79c) |
| `0x280fb364` | globalParams_init | H | rjfs_init(0x281db738, locks, 0x10, 0x22174a, 0xa0, 0x28): 4 files |
| `0x280fb38c` | globalParams_writeFile0 | H | file 0 = u8 count (4 B), count x {u16 id, u32 offset} (8 B), records of 0x28 at 0x644; written with g_settings_main (0x89 records) |
| `0x280fb47c` | globalParams_writeFile1 | H | file 1 = same layout with 0x2c-byte records (the 0x96.. set) |
| `0x280fb568` | globalParams_readFile | H | (file): reads the index and applies each record (0x28150914); fallback when the msgpack Globals read fails |
| `0x281053bc` | presetMgmt_bootResetHandler | H | acts on reset word 0x282c574c |
| `0x28105538` | setlist_rename | H | (setlist, name): changes the 16-char name (8 entries, table +0xb4, 8th at +0x1b0) and rewrites the name list (8 x 16 B) into Globals file 3 |
| `0x28106000` | presetMgmt_init | H | Globals fs, preset stores, setlists, boot reset handler |
| `0x28106104` | setlist_reloadCurrent | H | reads the current setlist file list (128 x {u32 file, name\[32\]}) into 0x281e8f58+0x1d0; resets order; event 0x100 |
| `0x2810759c` | irMarket_isMarketSlot | H | u16 flag at +8 of the slot's 12-byte marketplace index file (key 0x7b), from an in-RAM bitmap once scanned (0x28102974) |
| `0x28110aac` | bootFlag_read | H | reads the boot request (store 0x2a3677) at boot: non-zero gives reset word value << 8 and is deleted; 0 is demo mode (stays) |
| `0x28110b60` | bootFlag_write | H | writes the boot request value (editor 0x79 non-zero, 0x57, the install's end with 1, keys 0x22 + 0x26 with 0 = demo mode) |
| `0x28111dac` | rjfs_openSlotCheckHeaders | H | opens a slot and CRC-checks both headers; one bad: repairs it with data read from the store's base sector (file 0): the power-cut fault |
| `0x28111eb0` | rjfs_repairSrcSector | H | the repair's source-sector load (store +8, file 0's slot); using the handle's +4 instead is the 2-byte fix (emulated) |
| `0x28112020` | rjfs_open | H | (fs, index, mode 0 read/1 write/2 modify, handle, force); headers kept in statics 0x282c5684/0x282c5690 |
| `0x281121e8` | rjfs_open_veneer | H | calls 0x28112020; used by all stock callers |
| `0x28112290` | rjfs_close | H | writer: flush, seq+1, write header (commit) |
| `0x28112338` | rjfs_read | H | (h, buf, n) clamped to length |
| `0x281123ec` | rjfs_seek | H | (h, off, whence 0 = from data start / 1 = relative); raises a writer's length |
| `0x28112498` | rjfs_write | H | (h, buf, n) clamped to max copy size |
| `0x28112568` | rjfs_abort | H | close without commit |
| `0x281125ec` | rjfs_initBuffered | H | (fs, locks, locks_size, base, total, spf, cache_buf, cache_log2_sectors) |
| `0x2811268c` | rjfs_init | H | (fs, locks, locks_size, base, total, spf); locks_size >= 2*nfiles; max copy = (spf*512-24)/2 |
| `0x2811271c` | rjfs_format | H | rjfs_delete on every file |
| `0x281127fc` | rjfs_delete | H | open mode 1 with force + close -> committed length 0 |
| `0x281128b8` | rjfs_size | H | (fs, index) -> newest length, 0 = empty; runs the header check, so it also performs the (buggy) repair and can write; compares seq unmasked (open masks 0x0fffffff) |
| `0x28112918` | rjfs_fileTag | H | (fs, index) -> crc field of the newest header (masked seq compare); emulated: equals the newest header's crc; also runs the repair; callers 0x280ef534, 0x281048c4 |
| `0x28114a80` | resetMode_measureLoadTimes | H | bit 14 (0x4000): run once at the end of the boot reset handler, result unused; set by a boot request of 0x40 only |
| `0x28114a90` | resetMode_clearCurrentPreset | H | bit 16 ("Clearing current Preset...", 0x10000); called by app_init2 0x280938ee |
| `0x28114aac` | resetMode_umds | H | bit 18: used only by the UMD store init (0x28126dd4) |
| `0x28114abc` | resetMode_favorites | H | bit 19: favorites_init rebuilds Favorites on it |
| `0x28114acc` | resetMode_message | H | status string for the reset value |
| `0x28114dac` | fwUpdate_endCb | H | end of install: preset housekeeping 0x28105980 then system_reset(1) (boot request 1) |
| `0x28115688` | boot_readKeys | H | clears the boot state word 0x282c574c and ORs in bits for footswitches held at power-on (single-switch modes, then the reset combinations) |
| `0x28126dd4` | modelListModel_init | H | sets up the user-model-default stores A (0x1a0d0d, 0x640) and B (0x2a377e, 0x488), builds B's per-id table 0x283c6ae8 (ids 0..0x340), rebuilds a store when empty or on reset bits 13 / 18 |
| `0x2814f14c` | globals_saveWorker | H | saves dirty settings stores: +4 (Global EQ) -> 0x280fa730, +5/+10 main store, +6 0x96 store, +9 another |
| `0x2818f8b8` | g_irMutex | H | IR table mutex |
| `0x2818f8c0` | g_irTable | H | 128 x 0x70: +0 ch,+1 lenClass,+4 checksum,+8 name\[64\],+0x49 id\[33\],+0x6c present |
| `0x281e8f58` | g_presetManager | H | preset-manager object: +0 its own mutex, +0x1d0 the setlist entries (0x281e9128), +0x13d0 the order map, +0x54f4 the preset mutex |
| `0x281e9128` | g_currentSetlistFiles | H | 128 x 0x24 {u32 preset file index, char name\[32\]}; dump shows a permuted mapping |
| `0x282c574c` | g_bootStateWord | H | built at boot from footswitches held at power-on: low bits boot mode (FS1 /3, FS2 /0x40, FS4 /0x11, FS7 without FS8 /5), high bits reset requests (storage.md) |
| `0x284e66fc` | g_ioSettingsStore | H | 15 records of 0x2c, ids 0x96..0xa4 (I/O settings) |
| `0x284e6990` | g_globalEqStore | H | 14 records of 0x2c: +0 DSP param id, +4 {type,value}, +0x20 min, +0x24 max, +0x28 default (ids 0xbe..0xcb) |
