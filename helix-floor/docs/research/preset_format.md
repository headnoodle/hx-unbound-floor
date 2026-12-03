# Preset format (stored file and editor blob)

- **Covers:** the preset container, every section and key, raw presets, and how stock firmware treats unknown keys,
  unknown models and over-budget paths.
- **Read when:** writing or editing preset files or edit-buffer blobs.
- **Related:** [preset_load_save.md](preset_load_save.md), [editor_protocol.md](editor_protocol.md),
  [dsp_flow.md](dsp_flow.md), [snapshots.md](snapshots.md).

This note describes the preset file of firmware 3.80.0 as the main program (Entry 0) writes and reads it, for tools
that build or edit presets, such as HX Edit Unbound. Code is Thumb, so add 1 to call. The same container is used for
the stored preset file (librarian 0x04 / 0x05 / 0x08) and the editor's edit-buffer blob (editor 0x16 read, 0x15
write; editor_protocol.md). Everything here is [verified offline]: the writer and readers were read, the path
parsers and the stored loader were emulated, and two files written by units were decoded in full (a stored file of
8,290 bytes and an edit-buffer blob of 7,382 bytes); every table word and section of both matches what the writer
produces. Section keys are given in decimal, as the firmware's switch statements number them, with hex where it
helps.

## At a glance

```mermaid
flowchart LR
    hdr["fixstr l6-helix<br/>(0xA9 + 9 bytes)"] --> tbl["str16 of 48 bytes<br/>12 u32 LE offsets"]
    tbl --> map["fixmap of sections"]
    map --> k7["7 meta"] --> k0["0 DSP 0 paths"] --> k1["1 DSP 1 paths"] --> k3["3 footswitches"]
    k3 --> k4["4 controllers"] --> k2["2 Command Center"] --> k5["5 settings"] --> k6["6 selection"]
    k6 --> k10["10 snapshots"] --> k12["12 IR MD5s (only with an IR block)"]
```

## Key facts

### The container

- **Layout.** [verified offline] A msgpack fixstr `"l6-helix\0"` (0xA9 and 9 bytes), then a str16 (0xDA 00 30)
  holding 12 little-endian u32 offsets, then one fixmap of sections. There is no compression, no checksum and no
  MD5 of the preset; the only integrity check is the store's CRC of its own header (storage.md). The open check
  (`0x28104164`, editor side `0x28106a24`) wants a first byte whose low 5 bits are 9, the string "l6-helix", and the
  table as a str16 or fixstr. Write the table as a str16 of exactly 48 bytes.
- **The offset table.** [verified offline] Each word is the file offset of a section's **key byte** (readers take
  key and value together): w0 the top map, w1 key 0, w2 key 1, w3 key 3, w4 key 4, w5 key 2, w6 key 5, w7 key 6,
  w8 key 7, w9 key 10. w10 and w11 both hold the offset just after key 10, which is key 12's offset when key 12 is
  present and the end of the data otherwise.
- **Section order.** [verified offline] Write the sections in the order 7, 0, 1, 3, 4, 2, 5, 6, 10, 12. The reader
  (`0x28103f2c`) derives each size from the difference of two words: key 7 = w1-w8, key 0 = w2-w1, key 1 = w3-w2,
  key 3 = w4-w3, key 4 = w5-w4, key 2 = w6-w5, key 5 = w7-w6, key 6 = w9-w7, key 10 = w10-w9, key 12 = file size -
  w11 (w11-w10 is unused, so keep w10 = w11). A w9 of 0 means "the file size". Keep each section under 0x5000 bytes,
  the read buffer; a larger one gives -42.
- **Words 10 and 11.** [verified offline] Editor 0x15 never reads w10 / w11 (nor keys 7 and 12), so a blob with
  wrong values there loads through the editor but not as a stored file. The hxtra tooling branch's `hx_ctl.py` sets
  both to the end of the blob; that is right only when there is no key 12.
- **Logical sections.** [verified offline] `presetFile_readSection` (`0x28103abc`, mode 0 normal, 1 raw, 2 raw if
  present) numbers them 0 = key 7, 1 = key 0, 2 = key 1, 3 = key 3, 4 = key 4, 5 = key 2, 6 = key 5, 7 = key 6,
  8 = key 10, 9 = empty, 10 = key 12, 11 = the whole map.
- **Writer.** [verified offline] `0x280fdb94` writes the top map (9 entries, 10 when the preset has an IR block),
  key 7 and the two path sections, then `0x280fba40` writes keys 3 to 12. The table is written as zeros first and
  rewritten at the end. The stored file (`0x28106af4`, Presets or Marketplace store) and editor 0x16 (`0x280f3a98`,
  a 0x5000-byte buffer) use the same writer, so **the stored file and the editor blob are the same format**; the two
  samples differ only in content and in the writing firmware's version.
- **Preset Spillover writer.** [verified offline] When Preset Spillover is on (setting 128, mirrored in
  `0x2818f624`), both callers use `0x280fdc74`: key 0 is the live DSP's path (whichever DSP is live) and key 1 an
  image read beforehand from the target slot's stored key 1 by `0x280fbea0`. When that stored key is nil or cannot
  be read, `0x280fbea0` quietly clears the other DSP (`0x28137dc0`) and writes its empty image as key 1, so in
  Spillover a save can clear the other DSP.
- **The name is not in the file.** [verified offline] A preset's name lives in the setlist file (`0x28104358`,
  librarian 0x06 / 0x08). A slot's file index is the first word of its entry in the setlist file, reached through
  the setlist's order map (preset_load_save.md, storage.md); it is setlist x 128 + preset only until presets are
  swapped (1,026 files; 1024 and 1025 are extra). A host must read the index (editor command 0x01 or 0x0E, or the
  setlist file), never compute it. Librarian 0x04 streams the stored bytes; 0x05 / 0x08 store the bytes as sent
  and delete the slot's raw file. The file is first parsed when the preset loads.
- **Raw presets are a load cache.** [verified offline] Store 3 (Raw Presets) holds a second file per slot, built by
  `0x28106c54` (writers `0x280fc29c` / `0x280fc398`) after a load that returned 0 or 1 when none exists. Same header
  and table, a fixmap of 7: keys 8 and 9 = DSP 0 and DSP 1 as str16 record images (0x16A9 bytes each, layout below),
  keys 3, 4, 2, 10 in compact forms, key 5 as a str16 of 86 eight-byte `{type, value}` records; no keys 7, 6, 12.
  The loader prefers the raw sections and falls back to the normal file; a load error deletes the raw file and
  reloads from the normal one (`0x28106d8c`). Reset bit 12 deletes all raw presets. `0x28106d8c` only asks whether a
  raw file exists: there is no freshness check against the normal file, and a raw section that parses is used.
  **Never write or restore a raw file from a host**, and a host that writes a preset file by any path other than
  0x05 / 0x08 must delete that slot's raw file too, or the unit keeps loading the old cache.
- **Loaders.** [verified offline] The stored-preset loader (`0x280fe4e0`) reads key 12 (IR remap), key 1, key 0
  (raw, then normal, then a legacy parser `0x280fd560`), then keys 5, 3, 4, 2, 6, 10; once a section from key 5 on
  fails, every later section gets its defaults (preset_load_save.md). Editor 0x15 (`0x280fdeb4`) handles each
  section on its own, each falling back to its own default.

### The sections

- **Key 7, meta.** [verified offline] A fixmap of 3: 0x24 (36) cstring device code "P21" (the same as the service-5
  identity), 0x23 (35) u32 always written as 0xCE = the firmware version (0x03800020 = 3.80 build 0x20), 0x25 (37)
  cstring build id (empty in files from older firmware). **Not read on load**: none of the 15 section-read call
  sites found reads key 7, so no code found checks the device or the version.
- **Keys 0 and 1, paths.** [verified offline, emulated] DSP 0 (paths 1A / 1B) and DSP 1 (2A / 2B): `{21 (0x15): u8
  routing state, 22 (0x16): array of 20 entries}`. Entry i: 0 input A, 1-8 path A slots, 9 output A, 10 split,
  11-18 path B slots, 19 join (the editor's positions, editor_protocol.md). Entry map `{19 (0x13): type, 28 (0x1C):
  entry id (only when not -1), 20 (0x14): body}`. Types: 0 input `{5 source, 7 params}`, 1 output `{6 destination, 7
  params}`, 2 split, 3 join, 6 block, 7 the looper, 8 empty (nil body); bodies below. Emulated, a path section
  round-trips byte for byte.
- **Key 21, the routing state.** [verified offline] The writer copies the DSP's routing-state byte (appDsp flow + 1,
  `0x281401d8`): 0 no split and no join (path B unused), 1 split and join, 2 split only (path B to its own output),
  3 join only (path B from its own input), 4 path B with its own input and output. The loader does not read it: the
  routing is rebuilt from entries 10 and 19 and the byte recomputed. Write the value the unit would compute.
- **Split and join entries.** [verified offline] Type 2 (entry 10) = `{14: the path-B input part {5 source, 7
  params}, 15: the split's model map, 18 bool}`; type 3 (entry 19) = `{16: the path-B output part {6 destination, 7
  params}, 17: the join's model map, 18 bool}`. A model map (writer `0x28100318`, parser `0x28100458`) is `{8 u32
  model id, 13 byte, 10 bool, 7 params}`.
  - Key 18 = this DSP has a split (entry 10) or a join (entry 19). 1: the split / join is placed from its model map,
    then path B's routing and parameters; 0: path B has its own input source or output destination, and the split /
    join model and parameters are still loaded into the unused element (`0x28142b0c`, `0x281426a8`).
  - Key 13 = where the split / join sits, as a position inside the DSP (applied at DSP x 20 + key 13 through
    `0x28140800` / `0x28140ac8`): the split at the pre-row size + 1, the join at 9 - the post-row size, 0 when there
    is none. Written as one byte; ignored when key 18 is 0.
  - Key 10 in the split's map = the split's enable bit, applied with the same sense as a block's key 10 (1 = on);
    in the join's map it is always written 1 and never read (`0x28141368` / `0x281414ec` apply the maps).
- **Types 4, 5 and 7.** [verified offline] Path sections always hold types 2 / 3 at entries 10 / 19. Types 4 (split)
  and 5 (join) are made only when the record builder `0x2813f9ec` is given a split / join address (the block
  clipboard, block export for favourites and user defaults); their body is the model map alone. Type 7 is the
  looper, written exactly when the block index is the core's looper index: `{8 u32 model id, 9 kind (always 0x16),
  10 enabled, 7 params}`, with no dual flag or second id; it is applied like a block.
- **The block body.** [verified offline] A fixmap of 5 (`0x280fff68`, parser `0x28100064`): 24 (0x18) model map
  `{23 dual bool, 25 model id (int), 26 second model / cab id or -1}`, 9 kind, 10 enabled, 11 params, then either 12
  the second model's params (dual blocks) or, for kinds 0x13-0x15 (IR blocks), 27 (0x1B) a cstring with the IR's MD5
  in hex (33 bytes; 65 for kind 0x15, the dual IR). On load the MD5 re-points the block at the slot that holds that
  IR.
  - Key 9 is the block's ARM block type as saved (dsp_flow.md, model_db.md; 8 when the element is not a block). On
    load the core takes the type from the model itself; key 9 matters only for IR blocks, where it sets the MD5
    length the parser reads and moves the IR-table entry for a block that starts row B. Write the model's real
    type, before key 27.
  - Key 10 = enabled (1 = on) [verified on a unit: in a read-only SDRAM read of an idle unit (helixcore.md), the
    element's on bit is clear only for the one block saved with key 10 false].
  - Params = `{2 u8 total, 3 u8 model count, 4 array of values}`: key 2 is the number of values in the array, key 3
    how many of them are model parameters. Each value is stored by its msgpack type (1 bool, 2 int, 3 float32).
    For every record kind, value i below key 3 is model parameter i and the rest are block (harness) parameters
    i - key 3 (`0x28144f50`); the second model's list works the same way for model B. An output at index 0 or 2
    applies exactly 2 values. In both samples every body with key 9 = 8 has key 3 = key 2 - 1 (one block
    parameter). Keep a params array to the model's parameter count, and write keys 2 and 3 as the unit writes them
    for that model.
- **The record image** (core record, raw sections, editor 0x1A / 0x1B, clipboard, user model defaults). [verified
  offline, emulated] One byte (key 21), then 20 records of 0x122 bytes: +0 type, +1 i32 entry id, +5 dual, +6 i32
  model, +0xA i32 second id, +0xE kind, +0xF on, +0x10 count (key 2), +0x11 count (key 3), +0x12 27 values of `{u8
  type, u32}`, +0x99 the second model's values or the IR MD5; for split / join records +0x121 holds key 18. A looper
  record is shorter: +5 model id, +9 kind, +0xA on, +0xB params.
- **Key 3, footswitches.** [verified offline] (`0x280c145c` / `0x280c1704`) `{7: EXP toe byte, 8: array of 13 (one
  per switch) of nil or an array of node maps}`. Node map `{10 node index, 11 node, 12 momentary, 13 label flag, 14
  label, 15 colour flag, 16 colour}`; keep labels to 16 characters. Node (writer `0x280c0d80`, parser `0x280c11b8`)
  `{0 type, 5 name, 6 RGB, 7 on, 8 target position, 9 parameter ref {28, 29 parameter index, 41}, 0x5E setting
  id}`. Node types as in footswitches.md: 1 block bypass, 2 a controller on a block parameter, 3 a Command Center
  item, 4 a controller on a global setting of the Input / Output block. Key 8 is the node's block position (node
  +0xC; for type 4 the Input / Output block), written for types 1, 2 and 4 as a msgpack unsigned integer of 1, 2
  or 3 bytes; key 0x5E is the u16 setting id of a type-4 node. The loader also takes 5 (an array of strings) and an
  older node layout that the writer never produces: 1 an old-style target (a block location map, converted to the
  target position), 2 the model A / B selector, 3 the parameter index and 4 a parameter flag. Write keys 8 and 9
  instead.
- **Key 4, controllers.** [verified offline] (`0x280aa63c`, entry writer `0x280aa158`, parser `0x280a7524`) array16
  of 20 sources, each nil or an array of `{0: slot byte, 1: entry}`; entry `{0 source, 1 u32 (the CC number), 2 min,
  3 max (typed), 4 kind, 5 target position}`, then by kind (controllers.md):
  - kind 0 (parameter): 6 parameter ref, 7 model A / B (0 or 1), 13 Snapshot Control (entry +0x40: 0 On, 1 Off);
  - kind 1 (global setting): 8 the setting id (u16), 13 Snapshot Control (entry +0x32: 0 On, 1 Off);
  - Snapshot Control is read by snapshot recall (with 1, a Variax, footswitch or MIDI CC entry, sources 4..18, is
    left alone), the Controller Assign page and editor 0x7B (snapshots.md, controllers.md);
  - kind 2 (block bypass): 9 Position, the threshold in %; 10 Wait in ms (stock assignments use 300); 11 the current
    state; 12 Behavior, 0..2 (entry +0x36); no key 13. [verified offline: the Bypass Assign view indexes its name
    table `0x2809f70c` with entry +0x36] 0 Toggle, 1 Heel Down, 2 Toe Down.
  - When key 4 holds a map (an old position record), keys 6-12 follow an older layout (6 parameter index, 7 flag, 8
    model A / B, 9 setting id, 10 threshold, 11 wait, 12 state); the writer never produces it.
- **Key 2, Command Center.** [verified offline] (`0x280a35c4`) `{0: array16 of 24 message types as int16 (0xD1), 1:
  array16 of 24 arrays of 7 uint8 (0xCC)}`; slots 0-5 instants, 6-18 FS 1-13, 19-23 others (controllers.md).
- **Key 5, per-preset settings.** [verified offline] (`0x280fba40`, parser `0x280fb6b8`) map16 `{setting id: typed
  value}` for 86 ids from the table `0x280fef58`: 16 (Preset BPM), 45-56, 30, 111-116 (Variax), 252-287, 326-352,
  380, 381, 134. Ids 45-56 (0x2D-0x38) are the per-preset Variax settings: model, volume, tone, lock, tuning,
  strings 1-6 and, at 56, Model Mag Mode, a bool that exists only per preset (firmware default 0)
  (peripherals.md). Value types: 0 nil, 1 bool, 2 or 9 int, 3 float32. A setting that cannot be read is written as
  id and nil. Older writers leave out 264, 265, 276 and 277. Key 5 sets these per-preset settings by id: write only
  these 86 ids. When key 5 is missing or fails to parse, the other 85 ids are reset to their defaults and the
  Preset BPM is left as it is; a key 5 that loads always pushes its Preset BPM to the DSPs (preset_load_save.md).
- **Key 6, selection.** [verified offline] `{0x62 (98): selected block, 0x1A (26): byte}`.
- **Key 10, snapshots.** [verified offline, emulated] `{6 current, 7 Command Center count, 8 parameter count, 9
  positions (40; 32 from older writers; read and ignored), 10 array of 8 records, 13 array of 40 bools (the "follows
  snapshots" flags)}`; a record holds 0 used, 1 Command Center list, 2 parameters `[flag, index, value]`, 3 block
  states, 4 name, 5 tempo f32, 11 EXP toe state, 12 LED colour, 14 custom-name flag. The name is written as a
  16-byte string, but a snapshot name keeps only its first 10 characters. Only these keys are accepted; the full
  rules for a writer are in snapshots.md.
- **Key 12, IR MD5s.** [verified offline] array16 of 128 cstrings, the MD5 of each IR slot (from the IR table
  `0x2818f8c0`, 0x70 bytes a slot), written only when the preset has an IR block. On load it re-points IR slots by
  MD5 (`0x280fe228`). Write exactly 128 entries, and only when the preset has an IR block (an older writer left one
  in a file without one).

### Unknown keys, unknown models and over-budget paths (stock 3.80)

- **Nothing is preserved.** [verified offline] Every save, and the editor 0x16 read, re-serializes from the live
  models, so a key the writer does not know is gone after the next save on the unit. A stored file is rewritten
  without a user save only when the loader asks for it: a path loaded through the legacy parser, a raw section that
  failed while the normal one loaded, or IR blocks present while key 12 is missing or bad.
- **Top-level keys.** [verified offline] Only the ranges the table points at are read, and an extra key inside a
  range is ignored by that section's parser. A key placed after key 10, where w10 / w11 point, is read as the IR
  list. Do not add top-level keys.
- **Do not add keys inside path maps.** [verified offline, emulated] The path parsers (`0x28101608`, `0x28101080`,
  `0x28100064`, `0x280ff518`, `0x280ff854`) only know their own keys; a key they do not know disturbs the entries
  after it. Emulated: an unknown key after 21 / 22 in the section map is harmless; before them, all 20 entries
  are lost; in an entry map or a block body, the rest of that DSP's entries come back wrong (type 0), and a type 0 at
  a block position fails `0x2813c564`, so the whole DSP fails to apply.
- **Other sections.** [verified offline] Footswitches and Command Center: an unknown key gives -3 and the section is
  rejected (defaults). Key 6: an unknown key is logged and its value is not stepped over. Use only the keys above.
- **Unknown model id.** [verified offline, emulated] The parser keeps any id; the apply step (`0x281410f4`) looks it
  up in the preset-id table `0x284c8758` and the info table `0x284e575c`. Emulated with stock code on RAM read from a
  unit: a known id applies, a free id gives -302. That aborts the DSP (`0x28146c14`); the loader tries the normal
  section and the legacy parser, then `0x280fe314` resets the **whole** preset to empty defaults (both DSPs cleared
  by `0x28137c88`; footswitches, controllers, Command Center and snapshots default) and the loader returns 0. The
  caller (`0x28106d8c`) takes that as a good load: it deletes nothing, and when the slot has no raw cache it writes
  one from the empty preset. So on stock firmware a preset with an unknown model (such as the NAM block, id 380)
  loads as an empty preset, and keeps loading empty from its raw cache, while the stored file stays on flash as it
  was, until the raw cache is deleted (import, clear, a save, reset bit 12) or the user saves over the slot. Through
  editor 0x15 only the paths are cleared; the other sections load.
- **NAM image.** [verified offline, emulated] With the repo's NAM image's tables, `0x281410f4` resolves id 380
  (result 0). [verified on a unit: FINDINGS.md, the two-hour soak of 2026-11-11] a preset with two NAM blocks,
  sent through the edit buffer (editor 0x15), loaded and ran on a NAM build.
- **Over-budget paths.** [verified offline, emulated] A DSP whose blocks together cost more than 9000 fails the same
  way: the apply clears the DSP first, so every block record goes through appDsp's add path, which checks the cost
  cap in record order, and the first block over the cap stops that DSP (dsp_flow.md). A preset saved by a build with
  a raised cap loads on stock 3.80.0 as a default preset, with the same raw-cache effect. Keep each DSP's total cost
  at or below 9000 in a preset meant for stock firmware.

## Hook points

- `0x280fdb94` (top map, keys 7, 0, 1) and `0x280fba40` (keys 3-12) write every section; `0x280fe4e0` (stored file)
  and `0x280fdeb4` (editor 0x15) read them; `0x28106d8c` loads a slot and decides on rewrites and raw files.
- `0x280fff68` / `0x28100064` write and parse one block body; `0x28100318` / `0x28100458` a split / join model map;
  `0x281410f4` resolves a record's model id.

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#preset_format) (none at present).

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2809f70c` | bypassAssign_behaviourNames | H | u32\[3\] string pointers indexed by kind-2 entry +0x36: 0 Toggle, 1 Heel Down, 2 Toe Down |
| `0x280a35c4` | cc_savePreset | H | key 2: {0 array16 24 types as int16, 1 array16 24 x 7 uint8}; raw: fixstr 24 + str16 0xa8 |
| `0x280a7524` | ctrl_unpackEntry | H | controller entry parser: keys 0-13 by kind; legacy layout (key 4 a map) keys 6-12 |
| `0x280a7950` | ctrl_apply | H | (model, src, cc, value 0..1) walks the source's list under the DSP model lock; kind 0 parameter, 1 setting, 2 bypass: MIDI (src 18) bypassed = value < 0.5 at once; ... |
| `0x280aa158` | ctrl_serializeAssign | H | assignment -> msgpack map {0 src,1 cc,2 min,3 max,4 kind,5 pos; kind0 6 param ref,7 A/B,13 snapCtl; kind1 8 setting id,13; kind2 9 thr,10 wait,11 state,12 behaviour} |
| `0x280aa63c` | ctrl_savePreset | H | key 4: array16 of 20 sources, each nil or array of {0 slot, 1 entry (0x280aa158)} |
| `0x280c0d80` | fsStomp_packNode | H | node writer: keys 0, 5, 6, 7, 8, 9, 0x5E; key 8 = node +0xC for types 1, 2 and 4 |
| `0x280c11b8` | fsStomp_parseNode | H | preset node map: key 0 type, 1..9 by jump table 0x280c1246, 0x5e u16 -> +0x10; stores j at +8 |
| `0x280c145c` | fsStomp_serialize | H | writes the model as msgpack map {7: EXP mode byte (view+0x41), 8: array\[13\] of node maps}; ... |
| `0x280c1704` | fsStomp_loadPreset | H | key 3 loader: {7 EXP byte, 8 array 13 of node lists, 5 string list}; node-map jump table 0x280c1b3a keys 8..16 (8 = legacy layout shift); others -> -3 |
| `0x280f3a98` | edcmd16_getEditBuffer | H | editor 0x16: the container written into a 0x5000-byte buffer by 0x280fdb94, or in Spillover 0x280fdc74 with the other DSP's records from the stored file |
| `0x280fb6b8` | preset_loadSettings | H | key 5 apply: resets 0x1E / 0x86 to defaults, writes every per-preset setting into the store (no notices), then pushes the Variax settings (when per preset), 0xFA / 0x144 (when 1), Preset BPM 16 (always; ... |
| `0x280fba40` | preset_serializeRest | H | key 3 (0x280c145c), key 4 (0x280aa63c), key 2 (0x280a35c4), key 5 (map16 of 86 settings ids from u16 table 0x280fef58, id 16 from the core), key 6 {0x62 selected block, 0x1a}, key 10 (0x280dc214), key 12 (128 IR MD5 cstrings) when an IR block exists; ... |
| `0x280fbea0` | preset_readStoredOtherDsp | H | reads the slot's stored key 1 into a 0x16A9 image; when nil / unreadable clears the non-live DSP quietly (0x28137dc0) and saves its empty image instead |
| `0x280fdb94` | preset_serialize | H | top fixmap (9 + IR present), key 7, key 0 (DSP0), key 1 (DSP1) via signalFlowPack_28101560, then 0x280fba40; fills table words 0,8,1,2 |
| `0x280fdc74` | preset_serializeAlt | H | with r3 = 1 (both callers): key 0 = the live DSP's image (DSP 0 or 1), key 1 = the image passed in (from 0x280fbea0) |
| `0x280fdeb4` | editBuffer_applySections | H | editor 0x15 apply: bulk begin, key1 then key0 paths, bulk end, FS, controllers, CC, key 5, 0x280fc484, snapshots; each section fails on its own |
| `0x280fe228` | preset_remapIrListByMd5 | H | key 12 array of IR MD5s -> the IR remap core+0xc08 (write exactly 128 entries) |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x280fe4e0` | presetFile_applyStored | H | a DSP section that fails in all three parsers -> 0x280fe314 (defaults), bulk end, returns 0x280fe314's result (0 on success), not the error (disasm 0x280fea20) |
| `0x280fef58` | presetScopeSettingIds | H | u16 list of settings saved per preset: 0x10, 0x2d..0x38, 0x1e, 0x6f..0x74, 0xfc..0x11f, 0x146..0x160, 0x17c, 0x17d, 0x86 |
| `0x280ff518` | signalFlow_unpackParams | H | (see the note) |
| `0x280fff68` | signalFlow_packBlockBody | H | fixmap 5 {24 model map, 9 kind, 10 on, 11 params, 12 second params or 27 IR MD5 cstring for kinds 0x13-0x15} |
| `0x28100064` | signalFlow_unpackBlockBody | H | reads the block body keys 9, 10, 11, 12, 24, 27 (27 = IR MD5: remaps the slot by MD5) |
| `0x28100318` | signalFlow_packModelMap | H | split/join model map {8 u32 id, 13 byte position, 10 bool, 7 params} |
| `0x28100458` | signalFlow_unpackModelMap | H | parser of the model map (also the body of types 4/5): id +0, key13 +4, params +8, key10 +0x91 |
| `0x28101080` | signalFlow_unpackElementRecord | H | block/element record msgpack -> 0x122-B record: 0x13 kind (0 in A,1 out A,2 split,3 merge,4,5,6 block,7,8 empty), 0x1c u32 at +1, 0x14 body by kind (6: 0x28100064) |
| `0x28101608` | signalFlow_unpackPath | H | path parser: {21 u8, 22 array of 20 entries} -> 1 + 20 x 0x122 record image |
| `0x28103abc` | presetFile_readSection | H | (desc, logical 0..11, mode 0 normal / 1 raw / 2 raw if present, buf, max) reads key+value bytes of one section; logical 0=key7 1=key0 2=key1 3=key3 4=key4 5=key2 6=key5 7=key6 8=key10 10=key12 11=whole map; -42 if larger than max |
| `0x28103f2c` | presetFile_sectionSizes | H | sizes from the 12-word table: key7=w1-w8, key0=w2-w1, key1=w3-w2, key3=w4-w3, key4=w5-w4, key2=w6-w5, key5=w7-w6, key6=w9-w7, key10=w10-w9, key12=size-w11; raw layout variant (key8=w3-w1, key9=w1-w2) |
| `0x28104164` | presetFile_open | H | opens the Presets (or Marketplace) file: checks the header, reads the offset table into desc+0xa0 and computes the section sizes (0x28103f2c) |
| `0x28104358` | preset_rename | H | renames in the setlist file only (the preset file holds no name) |
| `0x28106a24` | editBuffer_apply | H | checks "l6-helix", reads the offset table (clamped), 0x280fdeb4, then key 6 selection via 0x280fc5fc + 0x281043ec |
| `0x28106af4` | presetFile_write | H | writes the stored file of a slot (marketplace target: deletes user + raw, writes marketplace store); writer 0x280fdb94, Spillover 0x280fdc74; table rewritten after a seek back |
| `0x28106c54` | rawPreset_write | H | writes the raw cache file (writer 0x280fc29c, Spillover 0x280fc398) |
| `0x28106d8c` | presetFile_loadStored | H | result 0 + no raw cache -> writes raw cache; 1 -> rewrite file + raw; <0 + raw -> delete raw, retry; <0 without raw -> nothing |
| `0x28137c88` | core_clearAllPaths | H | clears both DSPs (0x28143150 for 0 and 1) and resets |
| `0x28137dc0` | helixCore_clearDspQuiet | H | as 0x28137d30 without the 0x0301 notice; caller 0x280fbea0 (preset write path) |
| `0x2813c564` | helixCore_kindFitsPosition | H | may record kind k go to an element of this kind: block positions take 6/7, kind 8 (empty) fits anywhere, path kinds per tables |
| `0x2813f9ec` | coreInt_buildEditRecord | H | (core, addr, part 0 all/1 A/2 B, out 0x122): editor/clipboard record: \[0\] kind (7 looper, 8 empty), \[1..4\] block tag (+0x50), \[5\] dual, \[6..9\]/\[10..13\] model ids, \[14\] block type, \[15\] enabled, \[0x10\] params A, \[0x99\] params B; ... |
| `0x281401d8` | coreInt_buildDspDump | H | (core, dsp, out 0x16a9): \[0\] flow state byte (flow+1), then 20 edit records of 0x122 indexed by position (input A, 16 blocks, output A, B input + split, B output + join); caller 0x28137fd8 |
| `0x28140800` | coreInt_setSplit | H | (core, dsp, posAddr, desc): replaces the split model when different (0x28140654 + appDsp_applyBlockChange, element from flow +0x544, desc copied to core+0x10b0), then moves it: pos 9/0x19 removes (routing op 3), else steps the pre row size (0x2811aa04 ops ... |
| `0x28140ac8` | coreInt_setJoin | H | (core, dsp, addr, desc): replaces the join model when the descriptor differs; moves it by stepping the flow (ops 0/1), adds (op 2) or removes it (op 3); -0x130 for routing state 0 or a column left of the pre-row |
| `0x281410f4` | core_modelDescFromRecord | H | record model fields -> descriptor; unknown preset id -> -302 (free id: 0x2813e408 gives -21) |
| `0x28141368` | coreInt_applySplitModelMap | H | (core, dsp, map): id -> desc, position dsp*20+key13 -> 0x28140800, params, element enable from key 10 |
| `0x281414ec` | coreInt_applyJoinModelMap | H | join twin via 0x28140ac8; does not read key 10 |
| `0x281426a8` | coreInt_applyJoinRecord | H | (core, dsp, joinPart = record+5): if byte +0x11c (preset key 18) set: merge part via 0x281414ec(+0x8a), output-B routing 0x28125510(appDsp,1,dsp,dest), refresh output-B record, output-B params; ... |
| `0x28142b0c` | coreInt_applySplitRecord | H | (core, dsp, splitPart = record+5): mirror of 0x281426a8 for the split: +0x11c set -> 0x28141368(+0x8a), input-B routing 0x281251d0, refresh input-B record, input-B params; ... |
| `0x28144f50` | coreInt_applyPositionRecord | H | (core, elemRef, rec 0x122): applies one preset-format position record: type 8 none; 0/1 input/output source/dest (0x28141758 / 0x281418e0) + params; 2/3 split/join (0x28142b0c / 0x281426a8); 4/5 split/merge parts; ... |
| `0x28146c14` | core_applyDspRecords | H | the first failing position record (e.g. -0x13 over the cap) ends the DSP's load: earlier records stay applied, later ones are skipped, root unmuted, error returned |
| `0x2818f624` | g_presetSpillover | H | setting 128 Preset Spillover mirror; limits snapshot recall to the live DSP's 20 positions; written by 0x2809308c and 0x28091eb8 (confirm panel kind 6) |
| `0x2818f8c0` | g_irTable | H | 128 x 0x70: +0 ch,+1 lenClass,+4 checksum,+8 name\[64\],+0x49 id\[33\],+0x6c present |
| `0x284e575c` | modelInfoTable | H | model id (<= 0x340) -> model info pointer; info byte 0 = block type (0x0F legacy cab, 0x11 amp, 0x1F / 0x20 cabs ...) |
