# Address index: Preset format

Every **high-confidence** address found for this part of firmware 3.80.0 ([preset_format.md](../preset_format.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x2808ffdc` | app_onPresetMgmtEvent | H | handler for all preset-management groups: queues the 20-byte event to the app event queue (selection events 0x13 deduplicated) |
| `0x2809160a` | app_presetEventCase | H | app event code, group 1: code 5 sets busy 0x2818a325; code 6 clears busy, Spillover selection fix, MIDI out, clears edited; code 3 (save) clears edited |
| `0x28091ec4` | app_markEdited | H | (v): homeView_setEdited(0x2818c21c, v) unless busy; ~45 edit sites pass 1 |
| `0x280a35c4` | cc_savePreset | H | key 2: {0 array16 24 types as int16, 1 array16 24 x 7 uint8}; raw: fixstr 24 + str16 0xa8 |
| `0x280a373c` | cc_loadPreset | H | key 2 loader; unknown key -> -3 |
| `0x280aa63c` | ctrl_savePreset | H | key 4: array16 of 20 sources, each nil or array of {0 slot, 1 entry (0x280aa158)} |
| `0x280b6850` | fsPerf_presetUp | H | preset index +1 (wrap at 127) in the current setlist, load |
| `0x280b6c78` | fsPerf_presetDown | H | preset index -1 (wrap to 127), load |
| `0x280bbba4` | fsBlockPick_onKey | H | FS6 press = next page; item press = select block + overlay 2 (+ layer 1); FS12 release = overlay 0; FS12 hold = save preset + overlay 0 |
| `0x280c11b8` | fsStomp_parseNode | H | preset node map: key 0 type, 1..9 by jump table 0x280c1246, 0x5e u16 -> +0x10; stores j at +8 |
| `0x280d0c40` | setlistView_onTick | H | counts +0x6d down and loads (+0x58, +0x59) |
| `0x280d0f8c` | setlistView_onKey | H | keys 0xb/0x12/0x13: loads (setlist +0x58, preset 0) |
| `0x280d5d08` | homeView_getEdited | H | returns view+0x186d (editor 0x17 key 0x75) |
| `0x280e9f08` | editorNotice_suppress | H | (1/0) counter 0x281c3b6c; editor_postNotice 0x280ea058 drops notices while it is non-zero |
| `0x280eedb8` | lib_deferredReload | H | app signal callback: if the import flag is set, reloads via 0x28104574 |
| `0x280f7f30` | appEvent_queue | H | (queue, data, len, copyFn): node of len + 0x10 from the bus pool 0x281d571c; no node: the event is dropped and 0 returned; sequence number, link under the queue mutex, wakes the consumer |
| `0x280fb6b8` | preset_loadSettings | H | key 5 apply: resets 0x1E / 0x86 to defaults, writes every per-preset setting into the store (no notices), then pushes the Variax settings (when per preset), 0xFA / 0x144 (when 1), Preset BPM 16 (always; ... |
| `0x280fba40` | preset_serializeRest | H | key 3 (0x280c145c), key 4 (0x280aa63c), key 2 (0x280a35c4), key 5 (map16 of 86 settings ids from u16 table 0x280fef58, id 16 from the core), key 6 {0x62 selected block, 0x1a}, key 10 (0x280dc214), key 12 (128 IR MD5 cstrings) when an IR block exists; ... |
| `0x280fc484` | presetSettings_defaults | H | runs when key 5 is missing or fails: resets the 85 per-preset ids other than 16 to their defaults, then 0x1E and 0x86 |
| `0x280fc5fc` | preset_loadSelection | H | key 6 parser {0x62 selected block, 0x1a byte}; also reads the legacy {4: ...} form |
| `0x280fda64` | preset_writeTable | H | writes da 00 30 + 48 table bytes |
| `0x280fdaa4` | preset_readTable | H | editor-side table read, clamps the string to 48 bytes |
| `0x280fdb08` | preset_writeMeta | H | key 7: fixmap 3 {0x24 cstring device "P21", 0x23 u32 (0xce) firmware version, 0x25 cstring build id} |
| `0x280fdb94` | preset_serialize | H | top fixmap (9 + IR present), key 7, key 0 (DSP0), key 1 (DSP1) via signalFlowPack_28101560, then 0x280fba40; fills table words 0,8,1,2 |
| `0x280fdc74` | preset_serializeAlt | H | with r3 = 1 (both callers): key 0 = the live DSP's image (DSP 0 or 1), key 1 = the image passed in (from 0x280fbea0) |
| `0x280fde28` | preset_loadPath | H | path section -> records: str16 0x16a9 (raw) used as is, map parsed by 0x28101608; then HelixCore_28137f30(core, dsp, records) |
| `0x280fdeb4` | editBuffer_applySections | H | editor 0x15 apply: bulk begin, key1 then key0 paths, bulk end, FS, controllers, CC, key 5, 0x280fc484, snapshots; each section fails on its own |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x280fe4e0` | presetFile_applyStored | H | a DSP section that fails in all three parsers -> 0x280fe314 (defaults), bulk end, returns 0x280fe314's result (0 on success), not the error (disasm 0x280fea20) |
| `0x280fe892` | presetFile_applyStored_bulkEndBug | H | the pending-MIDI-snapshot bulk end is skipped when the sticky error is set: appDsp_bulkUpdate(1) left unpaired (roots stay muted, batch depth stays 1) |
| `0x280fef58` | presetScopeSettingIds | H | u16 list of settings saved per preset: 0x10, 0x2d..0x38, 0x1e, 0x6f..0x74, 0xfc..0x11f, 0x146..0x160, 0x17c, 0x17d, 0x86 |
| `0x280ff414` | signalFlow_packParams | H | {2 count, 3 count, 4 array of count values} (values via 0x281439b4 + 0x280f8ce4) |
| `0x280ff518` | signalFlow_unpackParams | H | (see the note) |
| `0x280ff66c` | signalFlow_packModel | H | {23 dual, 25 model id, 26 second id} with signed ints |
| `0x280fff68` | signalFlow_packBlockBody | H | fixmap 5 {24 model map, 9 kind, 10 on, 11 params, 12 second params or 27 IR MD5 cstring for kinds 0x13-0x15} |
| `0x28100940` | signalFlow_packEntry | H | writes one path entry {19 type, 28 id, 20 body} for types 0-8 |
| `0x28101080` | signalFlow_unpackElementRecord | H | block/element record msgpack -> 0x122-B record: 0x13 kind (0 in A,1 out A,2 split,3 merge,4,5,6 block,7,8 empty), 0x1c u32 at +1, 0x14 body by kind (6: 0x28100064) |
| `0x28101560` | signalFlow_packPath | H | record image -> {21, 22}; round trip byte-identical on all 4 sample path sections |
| `0x28101608` | signalFlow_unpackPath | H | path parser: {21 u8, 22 array of 20 entries} -> 1 + 20 x 0x122 record image |
| `0x281038a8` | presetFile_sectionSize | H | size of a logical section (normal / raw / larger of both) |
| `0x2810396c` | presetFile_hasSection | H | section size != 0 (used with 11/raw to test whether a raw file exists) |
| `0x28103f2c` | presetFile_sectionSizes | H | sizes from the 12-word table: key7=w1-w8, key0=w2-w1, key1=w3-w2, key3=w4-w3, key4=w5-w4, key2=w6-w5, key5=w7-w6, key6=w9-w7, key10=w10-w9, key12=size-w11; raw layout variant (key8=w3-w1, key9=w1-w2) |
| `0x28104358` | preset_rename | H | renames in the setlist file only (the preset file holds no name) |
| `0x281043b4` | preset_getCurrentPair | H | copies the current {setlist, preset} (S+0x510/0x514) under dsp_model_lock |
| `0x28104574` | preset_loadPair | H | load from a {setlist, preset} pair; librarian reload path (0x280eedb8) |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x28104670` | preset_saveAsNamed | H | 0x281071ac, event 0x0301, rename in setlist (0x0801), then 0x281056bc (loads the slot if it is not the last requested one) |
| `0x28104780` | preset_clearSlot | H | 0x2810732c (delete preset/raw/marketplace files, name "New Preset") then event 0x0b01; no reload |
| `0x281047e0` | preset_swapLibrarian | H | librarian 0x07: 0x28105720 swaps two setlist entries and rewrites the setlist file; current pair not moved; event 0x0901 |
| `0x2810484c` | preset_swapUi | H | setlist view: 0x281057bc swaps entries, rewrites the setlist file and moves the current pair to the target; event 0x0901 |
| `0x28104e50` | preset_reloadRequested | H | reloads the last requested pair; no caller found |
| `0x281055c4` | preset_isCurrent | H | (s, p) == current pair, under dsp_model_lock |
| `0x28105608` | preset_getCurrent | H | current setlist and/or preset under dsp_model_lock |
| `0x281056bc` | preset_loadIfNew | H | (see the note) |
| `0x28105720` | setlist_swapEntries | H | under a mutex: swap two order bytes (+0x13d0) of the loaded setlist and rewrite the setlist file (0x28103758) |
| `0x281057bc` | setlist_swapEntriesFollow | H | as 0x28105720 and sets the current pair to the second slot |
| `0x28105980` | rawPresets_deleteAll | H | deletes raw files 0..0x401 (reset bit 12 path, caller 0x28114dae) |
| `0x281059a0` | presetEvt_setHandlers | H | stores 7 event handlers (groups 0-6) at 0x281f7044..; app_init passes 0x2808ffdc for all seven |
| `0x281059e0` | presetEvt_hasHandler | H | (group): handler registered for that group |
| `0x28105aa0` | presetEvt_post | H | calls the group's handler with the 20-byte event {u8 group, u8 code, args} |
| `0x28106204` | setlist_entryFor | H | (s, p) -> 0x24-byte setlist entry {u32 file index, name}; other setlists through a one-setlist cache at +0x3250 (reads flash, no lock) |
| `0x28106a24` | editBuffer_apply | H | checks "l6-helix", reads the offset table (clamped), 0x280fdeb4, then key 6 selection via 0x280fc5fc + 0x281043ec |
| `0x28106af4` | presetFile_write | H | writes the stored file of a slot (marketplace target: deletes user + raw, writes marketplace store); writer 0x280fdb94, Spillover 0x280fdc74; table rewritten after a seek back |
| `0x28106c54` | rawPreset_write | H | writes the raw cache file (writer 0x280fc29c, Spillover 0x280fc398) |
| `0x28106d8c` | presetFile_loadStored | H | result 0 + no raw cache -> writes raw cache; 1 -> rewrite file + raw; <0 + raw -> delete raw, retry; <0 without raw -> nothing |
| `0x28106e50` | preset_loadLocked | H | preset mutex 0x281ee44c + dsp_model_lock around 0x28106d8c; in-progress flag S+0x4fc; loads another setlist file when needed; stores current/requested pairs; after boot writes settings 0x1c/0x1d |
| `0x28106fe8` | rawPresets_rebuildMissing | H | boot: for all 8 x 128 slots with a preset but no raw file, load it (0x28106e50) to build the raw file; roots muted, helixCoreExt_setSub12(1) |
| `0x281071ac` | preset_saveLocked | H | (lock order) preset mutex 0x281ee44c around market info, file write and raw write (each takes the HelixCore lock inside); no UI post |
| `0x2810732c` | preset_deleteFiles | H | preset mutex; delete preset, raw and marketplace files, clear marketplace index, rename entry to the default name |
| `0x28107970` | loadProfiler_start | H | starts the preset load-time profiler (16 stage stamps) used by reset mode 14 |
| `0x28107a28` | loadProfiler_stage | H | (stage): timestamp a profiler stage; no effect on loading |
| `0x28107aec` | loadProfiler_end | H | closes the profiler run (0x28107ab0 likewise) |
| `0x28124f30` | appDsp_updateAutoImpedanceOnLoad | H | twin of 0x28124e24 without the busy early-out (called after key 5 on preset load); when busy it sets the value without the root mute |
| `0x28137c88` | core_clearAllPaths | H | clears both DSPs (0x28143150 for 0 and 1) and resets |
| `0x2813c564` | helixCore_kindFitsPosition | H | may record kind k go to an element of this kind: block positions take 6/7, kind 8 (empty) fits anywhere, path kinds per tables |
| `0x281410f4` | core_modelDescFromRecord | H | record model fields -> descriptor; unknown preset id -> -302 (free id: 0x2813e408 gives -21) |
| `0x28146c14` | core_applyDspRecords | H | the first failing position record (e.g. -0x13 over the cap) ends the DSP's load: earlier records stay applied, later ones are skipped, root unmuted, error returned |
| `0x2814e028` | meters_allOff | H | dsp_model_lock + 0x2814da30: unsubscribes the input/output level meters of both DSPs |
| `0x2818a2e8` | g_expPositionMirror | H | settings 0x42 / 0x47 / 0x48 (EXP 1-3 position) when int; value 2 moves the load's bulk end after the controllers |
| `0x2818a325` | g_presetBusy | H | Busy byte (app_isBusy 0x28093018) |
| `0x2818da89` | g_presetEdited | H | byte: unsaved-changes flag of the live preset (home view +0x186d); not persistent |
| `0x2818f58e` | g_snapPendingMidi | H | set by the CC 69 handlers 0x280c87b8 / 0x280c89e8 only while a PC load is pending (0x281b8851); cleared by snapshot_select 0x280db1ec (no other clearing code found) |
| `0x2818f624` | g_presetSpillover | H | setting 128 Preset Spillover mirror; limits snapshot recall to the live DSP's 20 positions; written by 0x2809308c and 0x28091eb8 (confirm panel kind 6) |
| `0x281e3f58` | g_blob5000 | H | 0x5000 buffer shared by editor 0x15 (edit buffer) and 0x55 / 0x56 (Globals backup), no lock |
| `0x281ee44c` | g_presetMutex | H | recursive mutex at preset manager 0x281e8f58 + 0x54f4, held by load (0x28106e50), save (0x281071ac), delete (0x2810732c) |
| `0x281ee454` | g_presetLoading | H | byte at preset manager + 0x54fc: a stored load is running |
| `0x281ee458` | g_presetRequested | H | preset manager + 0x5500 / + 0x5504: {setlist, preset} last requested (init 9 / 0x81) |
| `0x281ee460` | g_presetLoadingPair | H | preset manager + 0x5508 / + 0x550c: pair being loaded |
| `0x281ee468` | g_presetCurrent | H | preset manager + 0x5510 / + 0x5514: current {setlist, preset} |
| `0x281ee64c` | g_presetLoadDesc | H | 0x188-byte descriptor of the loader: +0 file index, +0x18 normal file, +0x6c normal present, +0xd0 raw file |
| `0x284e575c` | modelInfoTable | H | model id (<= 0x340) -> model info pointer; info byte 0 = block type (0x0F legacy cab, 0x11 amp, 0x1F / 0x20 cabs ...) |
