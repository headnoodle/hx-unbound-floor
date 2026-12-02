# Updates and boot: how an install writes a copy, the boot check, Entry 0 and Entry 1

The main program of firmware 3.80.0 is stored twice: Entry 0 (partition 0, type 2) and Entry 1 (partition 1,
type 3), byte-identical in the stock file. This note covers what the main program itself does with the two copies:
how an install writes a partition (and what the update protocol's replies hold), what the boot checks, what a boot
failure leaves behind, the factory modes footswitches can pick at power-on, and what that means for builds that
change Entry 0. The bootloader is not in the `.hxf`, so its own rule is **[inferred]** here. The update
mode's entry and the boot request word are in [memory.md](memory.md); the partition sectors in
[storage.md](storage.md); the front-panel MCU in [panel.md](panel.md).

## At a glance

```mermaid
sequenceDiagram
    participant H as Updater (PC)
    participant U as update protocol 0x281136d0
    participant E as eMMC partition
    H->>U: 5 select partition (length, Fletcher sums)
    Note over U: refuses Entry 0 / 1 when it is<br/>the only good copy
    H->>U: 6 open
    U->>E: header sector = 16 zero bytes (copy now invalid)
    loop data chunks
        H->>U: 7 chunk (sequence, chunk sum)
        U->>E: payload from header + 0x10
    end
    H->>U: 9 finish
    U->>E: read the whole partition back, compare sums
    U->>E: write the 16-byte header (the commit)
    H->>U: 10 end
    Note over U: restart with boot request 1<br/>(the install's first boot)
```

## Key facts

### The partition header

- **16 bytes at each partition's header sector** [verified offline]: `{u32 magic 0x56112603, u32 version, u32 CRC32
  of the payload, u32 payload length}`. These are the first 16 bytes of the `.hxf` entry's sub-header; the payload
  starts at the next sector (the data sector). In 3.80.0 every entry's version word is `0x03800000`, and the file has
  16 entries.
- **The partition index** `0x2811619c` [verified offline, emulated]: 16 records `{index, descriptor, record}`. The
  descriptor's `+8` is the type (partition 0: 2, partition 1: 3, the rest: 6, as in the `.hxf`); the record is one
  of the 16 three-word entries at `0x281160dc`, `{header sector, data sector, sector count}`: Entry 0
  `{0x0, 0x1, 0x4001}`, Entry 1 `{0x4003, 0x4004, 0x4001}`. The users found are the updater's set-up callers: the
  boot header check `0x28114dc0`, `0x28114e30`, the update server start `0x28114ecc` and the update-mode path of
  main at `0x28115d14`. Other readers, such as the graphics code, use fixed sectors, so the partition sizes in it
  matter only to the header check and the updater.
- **What the types mean** [verified offline: the Line 6 Updater's names for the values it receives]: type 2 is
  "main code", type 3 "recovery code" and type 6 "data" (the host also knows 1 boot, 4 test code, 5 other code and
  7 user data, which 3.80.0 does not use). So Entry 0 is the main program and Entry 1 its recovery copy.

### How an install writes a partition

- **The update service runs in every normal boot** [verified offline]: the USB stream multiplexer's service 3
  (handler `0x280e9384`) runs the update protocol `0x281136d0`, set up by `0x28114110` and started at `0x28114ecc`. So
  an install works while the Floor runs normally; the same service also runs in update mode and after a boot failure.
  If the protocol fails, the unit shows "Update failed, please reboot and try again!" (`0x28114d18`).
- **The commands** [verified offline, emulated]: 1 protocol version; 3 information (the 16 partitions); 4 query one
  partition (status, version, type, and whether it is the only good main-program copy); 2 begin (the begin callback
  `0x28114870` stops the DSP link, the DSP resources and the preset streams); 13 total size, for the progress screen
  (`0x28114758`, "Updating Helix Firmware... %d%%"; the Line 6 Updater on hand never sends it); 5 select a partition;
  6 open it; 7 a data chunk; 9 finish; 10 end; 8 abort. Only 1 to 4 are accepted before 2.
- **Request and reply format** [verified offline: the firmware and two host programs read, the Line 6 Updater and
  the updater engine of Line 6 Central; neither was run]. A request starts with 4 bytes `{0xAA, 0, 0, command}`;
  the firmware uses only the command byte. The version reply (cmd 1) is the 4 bytes `01 04 04 04` (`0x281141a8`):
  protocol version 1, then three field sizes in bytes. The host takes them as the size of every later integer
  field, so every later field on the wire is a 4-byte word.
- **Information reply (3)** [verified offline] (`0x28114184`): the partition count (16, filled in at run time), a
  map of three `{u32 key, u8 value}` entries `{1: 0, 2: 0, 3: 1}`, and an empty second map. Neither host program
  read acts on the maps (both look up key 3 before sending data and drop the result).
- **Query reply (4)** [verified offline]: a status word and the type word (types above). The host's status names:
  1 OK, 2 in use, 3 in use and protected, 4 not present, 5 corrupted.
- **Select (5)** names the partition, a flags word, its length in words (the `0x200`-byte sub-header plus the
  payload) and two Fletcher sums, which are the `.hxf` entry header's two check words.
- **Select reply** [verified offline]: the word 0 (refused) followed by a fail code (the firmware sends -1), or the
  word 1 (accepted) followed by the constraints at `0x2811414c`:
  - the maximum chunk, `0x1000` **words** (16 KiB). The host sends chunks of at most that many words, and the
    firmware's chunk buffer (`0x280857e8`, used by commands 7 and 13) holds exactly that;
  - a count (4) and four `{key, kind, value}` entries: `{1, 1, 10000}`, `{2, 1, 10000}`, `{3, 1, 5000}`,
    `{4, 2, 1}`. The host stores the values of keys 1, 2 and 3 for open (6), chunk (7) and finish (9). [inferred]
    They are reply timeouts in milliseconds (what reads them in the host was not found). No host program read uses
    key 4.
  - The firmware sends these tables and never reads them.
- **Rule for a host that writes its own install:** send command 1 first and use 4-byte fields; keep every chunk (7)
  at or under the maximum chunk of the select reply (`0x1000` words, 16 KiB).
- **One good copy is always kept** [verified offline, emulated]: select refuses (`{0, -1}`, nothing written) when the
  target is Entry 0 or Entry 1, is good, and the other copy is not. With Entry 1's header blanked, a request to write
  Entry 0 is refused; on a stock disk it is accepted. `0x281133c4` makes this test.
- **Open (6)** writes 16 zero bytes over the header, so the copy reads as invalid from here on.
- **Chunks (7)** carry a sequence number and their own Fletcher sum, both checked. The first 16 bytes (the header) are
  held in RAM (`0x282c56e0`); everything after them is written through, so the payload lands on the data sector.
- **Finish (9)** reads the partition back and compares the Fletcher sums with select's. A mismatch returns -5 and the
  header stays zero. A match writes the 16-byte header: **the header is the commit, and it is the last write to the
  partition**. For Entry 0 / 1 the image is then checked by `0x281130b0` (image magic `0x230b0c5e`, type field 2,
  size up to `0x400000`, CRC32 of the image from `+0x34`); this check comes after the header is written, so an image
  that fails it still has a committed header.
- **End (10)** runs the end callback `0x28114dac`: preset housekeeping, then a restart with boot request 1 (the
  install's first boot, state `0x100`). No other "install complete" flag was found.
- Emulated full write of Entry 0 (stock body, 128-word chunks): 2,962 eMMC writes, the first the zeroed header and the
  last the committed header; afterwards the disk holds the exact stock header and payload, and the boot check passes.
- **Entry 1 is written from the file** [verified offline]: the protocol writes only what the host sends, to the
  partition the host names. No command copies one partition to another, and nothing reads Entry 0's data to write
  Entry 1. The order the two are written in is the host's choice.
- **Either order keeps a good copy** [verified offline: follows from the emulated refusal rule]. The copy being
  written is blanked only after select has found the other copy good. If its write fails, a following request to
  write the remaining good copy is refused, and writing the failed copy again is allowed.

### What the boot checks

- **The panel firmware first** [verified offline]. At every boot, before the partition header check, main reads the
  panel image's 16-byte container header at the start of Entry 3's data (eMMC sector `0x880a`, `0x2807c104`) and, in
  a loop at `0x28115608`, compares its version word (stock `0x03150161`) with the version the panel MCU reported when
  it started. Equal: boot goes on. Different (and the stored word is not `0xffffffff`): "Updating UI MCU Firmware" is
  shown, the panel is reflashed (`0x2807c18c`) and reset, and the versions are compared again. A failed update or
  header read goes to `boot_failure` (below). **Rule for builds:** change the container's version word whenever the
  panel image changes; an image with the panel's current version word is never flashed ([panel.md](panel.md)). This
  word is not the partition header's version word, which stays equal to Entry 0's (below).
- **Every boot reads all 16 partition headers** (`0x28115658` → `0x28114dc0` → `0x281135f0`), Entry 1 included
  [verified offline, emulated]. A partition is good when its magic is present, its length is non-zero and within the
  partition, and its version word equals Entry 0's. The CRC and the payload are not read at boot. Emulated: a blanked
  Entry 1 header, a different version word in Entry 0 or Entry 1, or a length past the partition each flag a failure;
  corrupted Entry 1 data or a wrong header CRC does not.
- **The only other run-time reads of Entry 1 found** are the updater's commands 4 and 5 (the one-good-copy test).
  There "good" means the same three header tests (magic, non-zero length, length within the partition); the CRC does
  not change the result [verified offline, emulated]. No code was found that compares the two copies.
- Main also looks up three boot pictures by name at every boot (`0x2808b31c`, the same lookup the font set-up
  uses); the names it needs are in [pictures.md](pictures.md).

### A boot failure

- **`boot_failure` `0x281141ac` records in RAM only** [verified offline]: the first error code (`0x282c5728`), the
  flag `0x282c5724`, and a red error label if the display is up. Start-up carries on. About 40 init steps in main
  (`0x2811525c`) can call it, plus the header check.
- After the last init step (`0x28115a50`), a set flag shows "Boot Failure, Entered Update Mode!" (`0x28115f9c`) and
  keeps the update service running.
- **Nothing persistent is written on a failure**: no boot counter, no flag in storage or in a backup register, and the
  boot request store is read and cleared at boot, never written on failure. The bootloader cannot learn that the
  program failed [verified offline].
- **Requested update mode** (the documented FS 6 + 12 at power-on, or a boot request asking for it) is a separate
  path: it is checked at `0x2811576a`, before the DSP entries are opened, shows "Entered Update Mode!" and serves the
  update service ([memory.md](memory.md)).

### Factory modes chosen by footswitches at power-on

**Warning:** these are Line 6's factory test functions. What each one writes was not traced, and the same boot code
handles the switch combinations that reset Global Settings, setlists, presets and IRs ([storage.md](storage.md)).
They can reset or overwrite data on the unit. Do not use them, and do not use them as checks.

- **How the boot picks one** [verified offline]. Next to the reset combinations, the boot (`0x28115688..0x281156be`
  and `0x28115b2e`) sets low bits of the boot state word `0x282c574c` for four single footswitches held at
  power-on. Keys are read as in [memory.md](memory.md) (key `0x20 + k` is footswitch scan index k; that index k is
  FS k+1 is [inferred]). `0x28114c64` turns the bits into a mode, and after the start-up steps (and after the update
  service has started) the dispatch at `0x28115a74` runs the mode's program instead of the normal app
  (`0x2811431c`); when that program returns, main sleeps for good.
  - key `0x20` (FS1): mode 1, a factory test whose file name is `sq.c` (`0x2807fec4`);
  - key `0x26` (FS7) without key `0x27` (FS8): mode 2, a factory test labelled "BON" (`0x28080614`);
  - key `0x23` (FS4): mode 4, the factory final test (`0x2810d388`); its hidden menu is in [ui.md](ui.md);
  - key `0x21` (FS2): mode 6, an LED colour tool for the footswitch rings (`0x2810ef38`).
- **DSP programs** [verified offline]. In modes 1, 2, 4 and 6 the boot loads the DSPs from partitions 6 and 7 (data
  sectors `0x1cfbd` / `0x1cffe`, tables `0x2811641c` / `0x28116438`) instead of Entries 4 and 5.
- With key `0x27` (FS8) also held, FS7 does not select mode 2; that pair belongs to the reset combinations.

### What the bootloader hands over

- The image header (Entry 0 / 1 payload `+0x00..+0x33`) is a loader format: magic, size, CRC, type 2, four segments,
  the entry point `0x100000e5`, and an argument block at `0x1008025c` (32 bytes), followed by the segments' size and
  load address [verified offline].
- Start-up clears local SRAM only from `0x10080280`, so `0x10080000..0x1008027f` keeps what the bootloader left: the
  eMMC card state and the argument block. Main gets `argv = 0x1008025c`; when `argv[1][0] == 2` it re-initialises the
  SD/MMC controller (`0x100052dc`), otherwise `0x10005380` reuses the bootloader's card state [verified offline].
- On a unit running a build that changes Entry 0, the block held `{0, pointer}` with the pointed-to argument empty
  (first byte 0), and nothing that names a copy or a sector [verified on a unit, from a read-only memory read]. As far
  as the block shows, the bootloader does not tell the program which copy it loaded.

### Which copy runs

- **Entry 0 runs in normal use** [verified on a unit: the repo's builds installed and their features seen working]:
  the repo's builds change Entry 0 only and keep Entry 1 byte-identical to stock, and the unit runs the build's
  features. So the two copies do not have to match, and Entry 0 wins when both are valid.
- **The likely bootloader rule** [inferred]: run Entry 0 when it is valid (its header, and most likely the image's own
  magic, type and CRC, as `0x281130b0` checks); otherwise run Entry 1. The order is fixed, not "newest": both copies
  carry the same version word and there is no sequence number. A fallback can only follow an invalid Entry 0, for
  example an install cut off while writing it (its header is still zero); a valid Entry 0 that crashes or hangs does
  not cause one, since nothing records the failure. Whether the bootloader checks the image CRC, and Entry 1 before
  running it, is open question 1.

## For builds and recovery

- **Keep Entry 1 stock.** It is the copy the fallback runs. Stock Entry 1 with changed data entries still passes the
  header check and reaches the FS 6 + 12 update mode, which comes before any DSP entry is opened.
- **Every partition header keeps Entry 0's version word**, or the unit reports Boot Failure. Keeping the stock
  sub-headers and changing only the CRC and length words does this. A changed panel image also gets a new version
  word in its own container header inside Entry 3's data (the panel check above).
- **Entry 0's image must stay at or under `0x400000` bytes** (4 MiB, the image check), not just inside its 8 MiB
  partition. Stock is about 1.44 MiB.
- **The image's internal CRC must be correct.** The updater commits the header before the image check, and the boot
  check reads headers only, so a wrong internal CRC would be caught (if at all) only by the bootloader.
- An install whose Entry 0 fails the read-back leaves Entry 0 without a header; [inferred] the next start runs
  Entry 1, which reports Boot Failure and serves the update service, so installing again fixes it.
- If Entry 1's header were ever invalid, the updater would refuse to write Entry 0 until Entry 1 had been written.

## Open questions

1. **The bootloader's own checks and order** (host: needs the bootloader image). The state it starts from is read
   [verified on a unit: read-only eMMC reads of sectors `0x0`, `0x1`, `0x4003`, `0x4004`]: both 16-byte headers carry
   magic `0x56112603` and version `0x03800000`, Entry 1 the stock CRC `0xc2103472` and length `0x171cc0`, Entry 0 the
   installed build's own CRC and length; both `0x34`-byte image headers carry magic `0x230b0c5e`, type 2, their copy's
   size and CRC, the entry point `0x100000e5` and the argument block `0x1008025c` (size `0x20`). That is the starting
   point of the inferred rule, not the rule.
2. **The order in which the Line 6 Updater writes the entries** (host side; a USB capture of an install would show
   it).
3. **What the information reply's three flags and the select reply's key 4 mean** (host: no host program on hand
   reads them; a newer Line 6 host program would be needed). Whether keys 1..3 are timeouts would show in the host
   code that reads the stored values, or in a USB capture of a slow install.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100000e4` | reset | H | VTOR 0x10000000, FPU on, MSP 0x100011e0, zeroes .bss 0x10080280..0x10086a30 and SDRAM .bss 0x28156d20..0x285a3210, then enters the kernel with (stack 0x10086a30, 0x2000, 204 MHz) |
| `0x100052dc` | sdmmc_hwInit | H | SD/MMC controller (0x40004000) and pins set-up from scratch |
| `0x10005380` | sdmmc_initOrReuse | H | (force): if not forced and card struct 0x10080000 +0x258 == 51,000,000, reuse the existing (bootloader's) card state; else 0x100052dc + card init |
| `0x1008025c` | bootArgs | M | argument block named by the image header (+0x18 address, +0x1c size 0x20), passed to main as argv; kept through start-up (zeroing starts at 0x10080280); filled by the bootloader |
| `0x2807c104` | uiIsp_readStoredVersion | H | opens stream 0x10080574 on eMMC sector 0x880a (Entry 3 container header), reads 16 bytes, returns word 1 (version) through the pointer |
| `0x2807c18c` | uiIspUpdate_run (main) | H | checks the "1234" magic and word sum, then NXP ISP: sync 12000, U 23130, P/E 0 17, W 0x10000200 1024 + C, OK/RESEND per block |
| `0x2807fec4` | factory_sqTest | H | boot mode 1 program (FS1 held at power-on), file sq.c; runs instead of the app |
| `0x28080614` | factory_bonTest | H | boot mode 2 program (FS7 without FS8 at power-on), labelled BON; runs instead of the app |
| `0x280857e8` | fwUpdate_chunkBuf | H | cmd 7 / cmd 13 receive buffer, room for 0x1000 words (next referenced datum 0x28089818); only 0x281136d0 uses it; senders keep a chunk at or below the select reply's maxChunkSize |
| `0x2808b31c` | gfxMeta_lookupName | H | argument check, then gfxMeta_findByName; callers: graphics_init (5 font names) and app_main (3 boot picture names, calls at 0x2811534a, 0x28115444, 0x28115bb8) |
| `0x280e9384` | svc3_handler | H | service 3 data handler: runs 0x281136d0, on error 0x28114d18 |
| `0x2810d388` | finalTest_init | H | factory final-test UI, run instead of the app at boot mode 4: header, 9 UI Test items, 5 test views |
| `0x2810ef38` | factory_ledTool | H | boot mode 6 program (FS2 at power-on): footswitch LED colour tool (a switch picks a ring, encoders 1..3 set red, green, blue) |
| `0x281130b0` | appImage_check | H | checks a main-program image at its data sector: magic 0x230b0c5e, +0xc == 2, size <= 0x400000, CRC32 of \[0x34:size\] == +8; an optional second CRC over a RAM range is zero in 3.80.0 |
| `0x281133c4` | fwUpdate_onlyGoodCopy | H | (idx, out): out = 1 when idx is type 2/3, is good, and its twin (3/2) is not good; cmd 5 then refuses with {0,-1} |
| `0x281135f0` | partition_size_check | H | boot check of all 16 headers (Entry 1 included): magic, non-zero length, length within the partition, version word equal to partition 0's; the first failure sets the flag; no CRC or data read |
| `0x281136d0` | fwUpdate_protocol | H | service-3 update protocol: 1 version, 2 begin, 3 info, 4 query, 5 select (one-good-copy rule), 6 blank header, 7 chunk, 8 abort, 9 read-back + commit header (+ image check for types 2 / 3), 10 end, 13 total size |
| `0x28114110` | fwUpdate_setup | H | fills the updater state 0x282c56a4: index table, count, begin / end / progress callbacks and args |
| `0x2811414c` | fwUpdate_selectTable | H | select (cmd 5) accept reply body after {1}: maximum chunk 0x1000 words, count 4, {1,1,10000}, {2,1,10000}, {3,1,5000}, {4,2,1} (values the host keeps for cmds 6 / 7 / 9; key 4 unused by the hosts read) |
| `0x28114184` | fwUpdate_infoTable | H | info (cmd 3) reply body: partition count (written at run time), a map {1: 0, 2: 0, 3: 1} of {u32, u8} entries, an empty second map |
| `0x281141a8` | fwUpdate_versionReply | H | cmd 1 reply bytes 01 04 04 04: protocol version 1, then the wire size in bytes of the three integer field classes the host serializer uses (all 4) |
| `0x281141ac` | boot_failure | H | RAM only: error code -> 0x282c5728 (err >= 0 keeps the old one), flag 0x282c5724 = 1, red error label if the display is up; boot continues; nothing persistent |
| `0x2811431c` | app_boot | H | the normal app start-up (every boot mode other than 1, 2, 4, 6): HelixCore set-up, then the app task set-up and init |
| `0x28114758` | fwUpdate_progressCb | H | (total, n): adds n, shows Updating Helix Firmware... %d%% |
| `0x28114870` | fwUpdate_beginCb | H | updater begin callback: sets the UI input flag 0x28177adc and turns MIDI input off |
| `0x28114c64` | boot_mode_get | H | word 0x282c574c: bit 0x2 -> 1, 0x4 -> 2, 0x8 -> 3, 0x10 -> 4, 0x40 -> 6, 0x8000 -> 7, else 0 (normal app) |
| `0x28114d18` | fwUpdate_failedMsg | H | shows Update failed, please reboot and try again! (called by the service-3 handler on error) |
| `0x28114dac` | fwUpdate_endCb | H | end of install: preset housekeeping 0x28105980 then system_reset(1) (boot request 1) |
| `0x28114dc0` | boot_partitionCheck | H | sets up the updater state with the index and runs 0x281135f0; flag -> caller calls boot_failure |
| `0x28114e30` | updateServer_startAfterFailure | H | boot-failure path: optional DSP link init, then the same set-up unless already started |
| `0x28114ecc` | updateServer_start | H | normal boot (0x28115972): set up the updater and register it on the USB stream mux; sets the started flag |
| `0x2811525c` | app_main | H | boot task entry (slot 0, prio 1): start-up steps, panel and partition checks, power-on mode dispatch (0x28115a74), the app; then sleeps 1 s at a time forever; also looks up the boot pictures by name |
| `0x28115608` | app_main panel-update loop | H | compares stored Entry 3 version with the panel's READY version (0x10002afc); differ and stored != -1 -> message 0x28114f6c, 0x2807c18c, uiComm_init again, repeat |
| `0x28115688` | boot_readKeys | H | clears the boot state word 0x282c574c and ORs in bits for footswitches held at power-on (single-switch modes, then the reset combinations) |
| `0x28115a50` | boot_failureCheck | H | after start-up: flag 0x282c5724 set -> 0x28115f9c Boot Failure, Entered Update Mode!, update server, main returns |
| `0x28115a74` | boot_modeDispatch | H | after the boot-failure test: mode 1 runs 0x2807fec4, 2 0x28080614, 4 0x2810d388, 6 0x2810ef38, any other mode app_boot 0x2811431c; main then sleeps for good |
| `0x281160dc` | partitionTable | H | 16 x 3-word partition records {header sector, data sector, size in sectors}, indexed through 0x2811619c |
| `0x2811619c` | partition_index | H | 16 x {idx, descriptor, record}; descriptor +8 = type (0: 2, 1: 3, others 6); record {header sector, data sector, sectors} |
| `0x282c56e0` | fwUpdate_heldHeader | H | the first 16 bytes of the entry, written to the header sector only at commit (cmd 9) |
| `0x282c5724` | boot_failed | H | byte flag set by boot_failure; tested at 0x28115a50 |
| `0x282c5728` | boot_failureCode | H | first error code passed to boot_failure |
| `0x282c574c` | g_bootStateWord | H | built at boot from footswitches held at power-on: low bits boot mode (FS1 /3, FS2 /0x40, FS4 /0x11, FS7 without FS8 /5), high bits reset requests (storage.md) |
