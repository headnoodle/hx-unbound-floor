# Updates and boot: how an install writes a copy, the boot check, Entry 0 and Entry 1

The main program of firmware 3.80.0 is stored twice: Entry 0 (partition 0, type 2) and Entry 1 (partition 1,
type 3), byte-identical in the stock file. This note covers what the main program itself does with the two copies:
how an install writes a partition, what the boot checks, what a boot failure leaves behind, and what that means for
builds that change Entry 0. The bootloader is not in the `.hxf`, so its own rule is **[inferred]** here. The update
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
  descriptor's `+8` is the type (partition 0: 2, partition 1: 3, the rest: 6, as in the `.hxf`); the record is
  `{header sector, data sector, sector count}`: Entry 0 `{0x0, 0x1, 0x4001}`, Entry 1 `{0x4003, 0x4004, 0x4001}`.
  Only the updater's set-up callers use it: the boot header check `0x28114dc0`, `0x28114e30`, the update server
  start `0x28114ecc` and the update-mode path of main at `0x28115d14`. Other readers, such as the graphics code, use
  fixed sectors, so the partition sizes in it matter only to the header check and the updater.

### How an install writes a partition

- **The update service runs in every normal boot** [verified offline]: the USB stream multiplexer's service 3
  (handler `0x280e9384`) runs the update protocol `0x281136d0`, set up by `0x28114110` and started at `0x28114ecc`. So
  an install works while the Floor runs normally; the same service also runs in update mode and after a boot failure.
  If the protocol fails, the unit shows "Update failed, please reboot and try again!" (`0x28114d18`).
- **The commands** [verified offline, emulated]: 1 protocol version; 3 information (the 16 partitions); 4 query one
  partition (status, version, type, and whether it is the only good main-program copy); 2 begin (the begin callback
  `0x28114870` stops the DSP link, the DSP resources and the preset streams); 13 total size, for the progress screen
  (`0x28114758`, "Updating Helix Firmware... %d%%"); 5 select a partition; 6 open it; 7 a data chunk; 9 finish; 10 end;
  8 abort. Only 1 to 4 are accepted before 2.
- **Fixed reply tables** [verified offline for the contents; their meaning is the host's]. The information reply
  (cmd 3) is the partition count (16, filled in at run time) followed by the constant words 3, 1, 0, 2, 0, 3, 1, 0
  (`0x28114184`). An accepted select (cmd 5) replies 1 followed by the constant table at `0x2811414c`: `0x1000`, 4,
  then four 3-word records {1, 1, 10000}, {2, 1, 10000}, {3, 1, 5000}, {4, 2, 1}. The firmware only sends these
  tables and never reads them. Most likely `0x1000` is the chunk size in bytes the host should use, and the records
  are per-phase settings whose last words are timeouts in milliseconds [inferred]. A host that writes its own install
  keeps its chunks within `0x1000` bytes [inferred].
- **Select (5)** names the partition, its length in words (the `0x200`-byte sub-header plus the payload) and two
  Fletcher sums, which are the `.hxf` entry header's two check words.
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
  install's first boot, state `0x100`). There is no other "install complete" flag.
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
- **The only other run-time reads of Entry 1** are the updater's commands 4 and 5 (the one-good-copy test). There
  "good" means the same three header tests (magic, non-zero length, length within the partition); the CRC does not
  change the result [verified offline, emulated]. Nothing compares the two copies.
- Main also looks up the boot pictures by name at every boot (`0x2808b31c`); the names it needs are in
  [pictures.md](pictures.md).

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

- **Entry 0 runs in normal use** [verified on a unit]: the repo's builds change Entry 0 only and keep Entry 1
  byte-identical to stock, and the unit runs the build's features. So the two copies do not have to match, and Entry 0
  wins when both are valid.
- **The likely bootloader rule** [inferred]: run Entry 0 when it is valid (its header, and most likely the image's own
  magic, type and CRC, as `0x281130b0` checks); otherwise run Entry 1. The order is fixed, not "newest": both copies
  carry the same version word and there is no sequence number. A fallback can only follow an invalid Entry 0, for
  example an install cut off while writing it (its header is still zero); a valid Entry 0 that crashes or hangs does
  not cause one, since nothing records the failure.
- Whether the bootloader checks the image CRC, and whether it checks Entry 1 before running it, cannot be settled from
  the file.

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

- The bootloader's own checks and order (host: needs the bootloader image). A read-only eMMC read shows only the
  state it starts from: the 16-byte headers at sectors `0x0` and `0x4003` (both should show magic `0x56112603` and
  version `0x03800000`; Entry 1 the stock CRC `0xc2103472` and length `0x171cc0`, Entry 0 the build's own) and the
  `0x34`-byte image headers at sectors `0x1` and `0x4004` (magic `0x230b0c5e`, type 2, each copy's size and CRC). Both
  valid with Entry 1 stock confirms the starting point of the inferred rule, not the rule.
- The order in which the Line 6 Updater writes the entries (host side; a USB capture of an install would show it).
- The meaning of the fixed tables in the information and select replies (host side: the same USB capture would show
  the chunk size and timing the Updater uses).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x100000e4` | reset | H | VTOR=0x10000000, FPU on (CPACR), MSP 0x100011e0, zero .bss 0x10080280..0x10086a30 and SDRAM .bss 0x28156d20..0x285a3210, jump to the kernel with (stack 0x10086a30 ... |
| `0x100052dc` | sdmmc_hwInit | H | SD/MMC controller (0x40004000) and pins set-up from scratch |
| `0x10005380` | sdmmc_initOrReuse | H | (force): if not forced and card struct 0x10080000 +0x258 == 51,000,000, reuse the existing (bootloader's) card state; else 0x100052dc + card init |
| `0x1008025c` | bootArgs | M | argument block named by the image header (+0x18 address, +0x1c size 0x20); passed to main as argv; survives start-up (zeroing starts at 0x10080280); \[inferred\] filled ... |
| `0x2807c104` | uiIsp_readStoredVersion | H | opens stream 0x10080574 on eMMC sector 0x880a (Entry 3 container header), reads 16 bytes, returns word 1 (version) through the pointer |
| `0x2807c18c` | uiIspUpdate_run (main) | H | checks the "1234" magic and word sum, then NXP ISP: sync 12000, U 23130, P/E 0 17, W 0x10000200 1024 + C, OK/RESEND per block |
| `0x2808b31c` | gfxMeta_lookupName | H | Argument check, then gfxMeta_findByName; only caller graphics_init (fonts) |
| `0x280e9384` | svc3_handler | H | service 3 data handler: runs 0x281136d0, on error 0x28114d18 |
| `0x281130b0` | appImage_check | H | checks a main-program image at its data sector: magic 0x230b0c5e, +0xc == 2, size <= 0x400000, CRC32 of \[0x34:size\] == +8, optional second CRC of a RAM range ... |
| `0x281133c4` | fwUpdate_onlyGoodCopy | H | (idx, out): out = 1 when idx is type 2/3, is good, and its twin (3/2) is not good; cmd 5 then refuses with {0,-1} |
| `0x281135f0` | partition_size_check | H | boot check of all 16 headers (Entry 1 included): magic, non-zero length, length <= partition size, version word == partition 0's; any failure sets the flag; no CRC, no ... |
| `0x281136d0` | fwUpdate_protocol | H | service-3 update protocol: cmds 1 version, 2 begin, 3 info, 4 query partition, 5 select partition + refusal rule, 6 blank header, 7 data chunk (seq + Fletcher), 8 abort ... |
| `0x28114110` | fwUpdate_setup | H | fills the updater state 0x282c56a4: index table, count, begin / end / progress callbacks and args |
| `0x2811414c` | fwUpdate_selectTable | H | cmd 5 accept reply body after {1}: {0x1000, 4, {1,1,10000}, {2,1,10000}, {3,1,5000}, {4,2,1}}; never read by the firmware |
| `0x28114184` | fwUpdate_infoTable | H | cmd 3 reply body: {partition count (written at run time), 3, 1, 0, 2, 0, 3, 1, 0}; never read by the firmware |
| `0x281141ac` | boot_failure | H | RAM only: error code -> 0x282c5728 (err >= 0 keeps the old one), flag 0x282c5724 = 1, red error label if the display is up; boot continues; nothing persistent |
| `0x28114758` | fwUpdate_progressCb | H | (total, n): adds n, shows Updating Helix Firmware... %d%% |
| `0x28114870` | fwUpdate_beginCb | H | normal-mode begin: stops DSP link, DSP resources and metadata, closes two eMMC streams, shows Update message server Started / Gathering Update Information |
| `0x28114d18` | fwUpdate_failedMsg | H | shows Update failed, please reboot and try again! (called by the service-3 handler on error) |
| `0x28114dac` | fwUpdate_endCb | H | end of install: preset housekeeping 0x28105980 then system_reset(1) (boot request 1) |
| `0x28114dc0` | boot_partitionCheck | H | sets up the updater state with the index and runs 0x281135f0; flag -> caller calls boot_failure |
| `0x28114e30` | updateServer_startAfterFailure | H | boot-failure path: optional DSP link init, then the same set-up unless already started |
| `0x28114ecc` | updateServer_start | H | normal boot (0x28115972): set up the updater and register it on the USB stream mux; sets the started flag |
| `0x2811525c` | app_main (names) | H | boot screen looks up pictures by name: Helix_Splash (0x2811534a), fallback HelixLogo (0x28115bb8), Icon_Firmware (0x28115444) |
| `0x28115608` | app_main panel-update loop | H | compares stored Entry 3 version with the panel's READY version (0x10002afc); differ and stored != -1 -> message 0x28114f6c, 0x2807c18c, uiComm_init again, repeat |
| `0x28115a50` | boot_failureCheck | H | after start-up: flag 0x282c5724 set -> 0x28115f9c Boot Failure, Entered Update Mode!, update server, main returns |
| `0x2811619c` | partition_index | H | 16 x {idx, descriptor, record}; descriptor +8 = type (0: 2, 1: 3, others 6); record {header sector, data sector, sectors} |
| `0x282c56e0` | fwUpdate_heldHeader | H | the first 16 bytes of the entry, written to the header sector only at commit (cmd 9) |
| `0x282c5724` | boot_failed | H | byte flag set by boot_failure; tested at 0x28115a50 |
| `0x282c5728` | boot_failureCode | H | first error code passed to boot_failure |
