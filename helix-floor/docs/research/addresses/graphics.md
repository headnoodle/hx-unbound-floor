# Address index: Pictures and fonts

Every **high-confidence** address found for this part of firmware 3.80.0 ([pictures.md](../pictures.md) and [fonts.md](../fonts.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x10006558` | ui_ledGpioSet | H | (ledId<15, on): GPIO port/pin from tables 0x1000c1d8 / 0x1000c214 -> 0x10003d28 |
| `0x10080330` | g_uart0RxRing | H | 512-byte receive ring of the panel link (holds the last ~32 panel messages) |
| `0x10080530` | g_panelVersion | H | u32 panel firmware version from READY bytes 5..8 (getter 0x10002afc) |
| `0x100805a0` | g_uart0State | H | UART0 driver state, 0x34 B: +0 rx buffer (0x10080330), +4 size (0x200), +0x10 write index, +0x14 read index, +0x30 error flag |
| `0x2807c104` | uiIsp_readStoredVersion | H | opens stream 0x10080574 on eMMC sector 0x880a (Entry 3 container header), reads 16 bytes, returns word 1 (version) through the pointer |
| `0x2808a36c` | uiDisplay_setStripFillWhite | H | (strip) flag 0x80, dirty |
| `0x2808b05e` | (patch point) glyph count | H | mov.w r2, #0x80: glyphs loaded per font; 0x100 works with the stride and base changes |
| `0x2808b072` | (patch point) table stride | H | addw r5, #0x604 in graphics_init; with movw #0x604 in 0x2808ae90/aec0/aedc/af00 and literals 0x2808aebc/aed8/aefc/af10 (base), 0x2808b104 (base+4) |
| `0x2808b11c` | g_fontRecordIndex | H | 5 words in the code segment: font id -> Entry 8 record (stock 718,719,721,720,722); followed directly by a string (no room); literal 0x2808b0fc |
| `0x280ab4ac` | editInsp_showSetting | H | (view, k, settingId, withName) shows a global setting on knob k: value text on the value label (trimmed to 130 px), long label on the name label; greys per I/O rules |
| `0x280b712c` | fsPerf_onNotice | H | performance view notice handler: preset-management events, else setting notices 0x14 (+0xbb), 0x15, 0x19 (+0xb7, dim-or-dark ring flag), 0x1a (+0xbd, TAP ring on); 0x15 / 0x1a refresh the TAP ring |
| `0x281131d0` | partition_readHeader | H | reads the 16-byte header {magic 0x56112603, version, crc32, length} at the partition's header sector |
| `0x281135f0` | partition_size_check | H | boot check of all 16 headers (Entry 1 included): magic, non-zero length, length within the partition, version word equal to partition 0's; the first failure sets the flag; no CRC or data read |
| `0x28114dc0` | boot_partitionCheck | H | sets up the updater state with the index and runs 0x281135f0; flag -> caller calls boot_failure |
| `0x28115608` | app_main panel-update loop | H | compares stored Entry 3 version with the panel's READY version (0x10002afc); differ and stored != -1 -> message 0x28114f6c, 0x2807c18c, uiComm_init again, repeat |
| `0x281160dc` | partitionTable | H | 16 x 3-word partition records {header sector, data sector, size in sectors}, indexed through 0x2811619c |
| `0x2811619c` | partition_index | H | 16 x {idx, descriptor, record}; descriptor +8 = type (0: 2, 1: 3, others 6); record {header sector, data sector, sectors} |
| `0x28175938` | gfx_meta_stream | H | Stream object for part 8 (0x1c B); 0x28175970 = Entry 9 table stream, 0x28175954 = pixel stream |
| `0x2817598c` | gfx_meta_state | H | {stream, base 0, record table, record count, name table, name count, font table, font count} |
| `0x281759ac` | gfx_res_state | H | {table stream, pixel stream, item count, table offset, data offset, mutex, -, mutex, -} |
| `0x2871af50` | gfx_index_window | H | 512 B window of the Entry 8 stream |
| `0x2871b150` | gfx_table_window | H | 2 KiB window of the Entry 9 item table stream |
| `0x2871b950` | gfx_pixel_window | H | 16 MiB SDRAM copy of sectors 0x1327c..0x1b27c (part 9 + 4 MiB gap), filled at graphics_init |
