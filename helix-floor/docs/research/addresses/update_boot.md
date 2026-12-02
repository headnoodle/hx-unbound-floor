# Address index: Updates and boot

Every **high-confidence** address found for this part of firmware 3.80.0 ([update_and_boot.md](../update_and_boot.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100052dc` | sdmmc_hwInit | H | SD/MMC controller (0x40004000) and pins set-up from scratch |
| `0x10005380` | sdmmc_initOrReuse | H | (force): if not forced and card struct 0x10080000 +0x258 == 51,000,000, reuse the existing (bootloader's) card state; else 0x100052dc + card init |
| `0x280e9384` | svc3_handler | H | service 3 data handler: runs 0x281136d0, on error 0x28114d18 |
| `0x28113298` | partition_check | H | (idx, hdr out, entry out, crc flag, status out): status 4 no magic or length 0, 5 length over partition, else 1; the CRC option reads from the header sector (wrong start) and a mismatch's 5 is overwritten by 1, so the CRC never counts |
| `0x281133c4` | fwUpdate_onlyGoodCopy | H | (idx, out): out = 1 when idx is type 2/3, is good, and its twin (3/2) is not good; cmd 5 then refuses with {0,-1} |
| `0x28113500` | fwUpdate_queryPartition | H | cmd 4 reply {status, header version word, type, 4, desc+0x10, only-good-copy flag, desc+0x18} |
| `0x28114110` | fwUpdate_setup | H | fills the updater state 0x282c56a4: index table, count, begin / end / progress callbacks and args |
| `0x281141ac` | boot_failure | H | RAM only: error code -> 0x282c5728 (err >= 0 keeps the old one), flag 0x282c5724 = 1, red error label if the display is up; boot continues; nothing persistent |
| `0x28114758` | fwUpdate_progressCb | H | (total, n): adds n, shows Updating Helix Firmware... %d%% |
| `0x28114870` | fwUpdate_beginCb | H | updater begin callback: sets the UI input flag 0x28177adc and turns MIDI input off |
| `0x28114d18` | fwUpdate_failedMsg | H | shows Update failed, please reboot and try again! (called by the service-3 handler on error) |
| `0x28114dac` | fwUpdate_endCb | H | end of install: preset housekeeping 0x28105980 then system_reset(1) (boot request 1) |
| `0x28114e30` | updateServer_startAfterFailure | H | boot-failure path: optional DSP link init, then the same set-up unless already started |
| `0x28114ecc` | updateServer_start | H | normal boot (0x28115972): set up the updater and register it on the USB stream mux; sets the started flag |
| `0x28115a50` | boot_failureCheck | H | after start-up: flag 0x282c5724 set -> 0x28115f9c Boot Failure, Entered Update Mode!, update server, main returns |
| `0x28115ac0` | boot_updateMode | H | reset word bit 17 (keys 0x25+0x2b, or boot request value 0x200): Entered Update Mode!, updater set-up, sleep loop; before any SHARC/DSP entry is opened |
| `0x28116390` | partitionDesc_entry0 | H | descriptor of partition 0: type 2 |
| `0x281163ac` | partitionDesc_entry1 | H | descriptor of partition 1: type 3 (the B copy; only the updater's twin logic uses the type) |
| `0x282c56a4` | fwUpdate_state | H | +0 state (0 idle, 1 begun), +8 index, +0xc count, +0x10/+0x14 begin cb/arg, +0x18/+0x1c end cb/arg, +0x20..+0x38 cmd 5 descriptor (+0x20 idx, +0x28 words, +0x2c/+0x30 Fletcher A/B), +0x3c kept header, +0x4c index entry, +0x50 seq, +0x54 stream, +0x58 words ... |
| `0x282c56e0` | fwUpdate_heldHeader | H | the first 16 bytes of the entry, written to the header sector only at commit (cmd 9) |
| `0x282c5724` | boot_failed | H | byte flag set by boot_failure; tested at 0x28115a50 |
| `0x282c5728` | boot_failureCode | H | first error code passed to boot_failure |
