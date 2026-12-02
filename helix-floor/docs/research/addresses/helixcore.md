# Address index: HelixCore engine

Every **high-confidence** address found for this part of firmware 3.80.0 ([helixcore.md](../helixcore.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x2807e9a0` | looper_onTick | H | class-3 tick listener: counts down +0x70 / +0x74 / +0x6C; at 0 sets +0x4C bit 5 and posts work +0x30 (app_postWork) |
| `0x2807e9e8` | looperModel_init | H | (model 0x28188dcc): fields, looper list 0x281b8770, DSP-state node (+0x20, cb 0x280c68bc) on list 0x281b8768, tick listener 'lv-tck' (cb 0x2807e9a0, class 3), bus handler +0x1C = 0x280c634c, work item +0x30 (cb 0x280c6c18). Was labelled an L6 Link object |
| `0x2809016c` | app_coreNoticeFanout | H | per-code actions (tempo resend on 0x0301 with external clock, edited flag, auto bypass on 0x0A05, auto impedance on 0x0D05), then the six models, current view, layer, tuner, overlay, editor notice mapping |
| `0x28090ea0` | app_busSubscriber | H | event-bus subscriber (task 30): switch on bus type 0 preset events, 1 core notices, 2 setting notices, 3 Variax, 4 controller model, 5 footswitch model |
| `0x280912a4` | bus_settingPerPreset | H | bus type 2 ids 0x1E, 0x21, 0x2D-0x38, 0x6F-0x74, 0x86: edited = 1 unless busy, then the generic fan-out |
| `0x28091492` | bus_settingPresetBpm | H | bus type 2 id 16: snapshot model handler, then edited = 1 unless 0x2818a32c or busy |
| `0x280915a8` | bus_onSnapshotRecallDone | H | Bus subscriber case {2,0x0d}: Snapshot CC Send (0x87) on -> CC 69 = snapshot on base channel, then edited unless busy |
| `0x28091730` | bus_sendPcOnLoad | H | Load done: MIDI PC Send (0x4D) -> CC0 0, CC32 setlist, PC preset; skip if unchanged unless Duplicate PC Send (0x4F) |
| `0x28091eb8` | app_setSpilloverMirror | H | stores r0 into 0x2818f624; caller confirm_onKey case 6 after setting 128 = 0 |
| `0x2809308c` | app_mirrorSettings | H | copies settings into RAM mirrors: 128 -> 0x2818f624, 14 -> 0x2818f6a8, 13 -> 0x28188e98, 77 -> 0x28188eb4, 9 -> 0x28188e7c, 76 -> 0x2809ce84, 11 -> 0x28110674, 66/71/72 -> 0x2818a2e8\[0..2\] |
| `0x280931ac` | bus_postVariax | H | bus type 3, 8 bytes (appVariax) |
| `0x280931b8` | bus_postControllerEvent | H | bus type 4, 0x1c bytes (controllers model) |
| `0x280931c4` | bus_postFootswitchEvent | H | bus type 5, 0x20 bytes (footswitch model) |
| `0x28093f08` | appBgModelCache_tick | H | Class-3 tick listener: every 5th tick, when 0x28185321 is set and the sweep is not paused, preloads entry 0x2818f858++ (0x2813b398); a negative result ends the sweep |
| `0x28097c58` | settingLabelTable | H | Setting labels, 0x1B bytes per setting id (0x0E Tempo Select, 0x1E Guitar In-Z, 0x80 Preset Spillover, 0x87 Snapshot CC Send) |
| `0x2809c580` | hotkey_queueRelease | H | queues {1, 0...} (all keys up) |
| `0x280aa158` | ctrl_serializeAssign | H | assignment -> msgpack map {0 src,1 cc,2 min,3 max,4 kind,5 pos; kind0 6 param ref,7 A/B,13 snapCtl; kind1 8 setting id,13; kind2 9 thr,10 wait,11 state,12 behaviour} |
| `0x280c0d80` | fsStomp_packNode | H | node writer: keys 0, 5, 6, 7, 8, 9, 0x5E; key 8 = node +0xC for types 1, 2 and 4 |
| `0x280c78dc` | looper_cmdParamTable | H | 13 bytes {9,9,9,9,6,6,4,4,5,5,7,7,8}: PendingState, OverdubEnable, Slow, Reverse, Once, Undo |
| `0x280c78ec` | looper_cmdValueTable | H | 13 words {1,2,3,4,1,0,1,0,1,0,1,0,1}: PendingState 1 stop, 2 play once, 3 play, 4 record |
| `0x280d8dac` | snapshot_convertParamValues | H | (record, dir): for entries whose controller targets a parameter the core flags (0x281380d4), converts tag-2 int values (dir 1 load: inverse of dir 0 save, 0x28138164) |
| `0x280dd560` | snap_ccScalarOffsetTable | H | 11 words: byte offset (after byte 1) where an old-form scalar CC payload goes, by Command Center type 1..11 |
| `0x280f7c80` | busPool_free | H | adapter: 0x280f7c60 (lock, 0x280f7b2c) |
| `0x280f7c8c` | busPool_alloc | H | adapter: 0x280f7ba0, *out = p, -9 when NULL |
| `0x280f7ca4` | busPool_init | H | (pool, heap, buffer, size): heap init 0x280f7b04, pool = {alloc 0x280f7c8d, free 0x280f7c81, heap} |
| `0x280f7cf0` | evq_post | H | (kind, data, size): copies the data into a node from the bus arena and queues it (item type 2, kind in the payload) on the event container 0x281db354; dropped when the arena has no room |
| `0x280f7d64` | evq_task | H | task 30: waits +0x2c, pops items, calls the handler (+0x14 = 0x280f8004), frees the item |
| `0x280fbea0` | preset_readStoredOtherDsp | H | reads the slot's stored key 1 into a 0x16A9 image; when nil / unreadable clears the non-live DSP quietly (0x28137dc0) and saves its empty image instead |
| `0x28100318` | signalFlow_packModelMap | H | split/join model map {8 u32 id, 13 byte position, 10 bool, 7 params} |
| `0x28100458` | signalFlow_unpackModelMap | H | parser of the model map (also the body of types 4/5): id +0, key13 +4, params +8, key10 +0x91 |
| `0x28102a60` | market_getWord0 | H | (store, file): record +0 (editor key 0x7D) |
| `0x28102ac0` | market_getFlag | H | (store, file): flag +8 (bitmap when loaded) |
| `0x28102b40` | market_getWord4 | H | (store, file): record +4 (editor key 0x7C) |
| `0x28102ba0` | market_setFlag | H | sets the flag only, record + bitmap bit |
| `0x28102c94` | market_setWord0 | H | sets +0 only and rewrites the 12-byte record |
| `0x28104c44` | presetEvent_wrap | H | wraps a 20-byte preset event in a core-style record (code 0xD3C8, +8 = copy in a 10-entry ring 0x281e3e7c) |
| `0x28104c9c` | presetEvent_unwrap | H | (record, out ptr): true when the record is a wrapped preset event |
| `0x28104ef0` | setlist_fillListEntry | H | 0x24-byte list entry: +0x18 = 0x7D word, +0x1C = 0x7C word, +0x20 = marketplace flag |
| `0x28107630` | irMarket_setWord4 | H | IR store: sets +4 only |
| `0x28137b04` | helixCore_libInit | H | (name1, name2): ref-counted library start (count 0x284c945c); state byte 0x284c9460+8 goes 0 -> 1 -> 2; ... |
| `0x28137bcc` | helixCore_create | H | (arg, outHandle): under the registry mutex 0x2813c494 zeroes the core at 0x284e03c0 (0x5398 B), sets *0x284e5758, creates the core mutex core+8, stores the appDsp sub-pointers and the tempo defaults (120.0); ... |
| `0x28137d30` | helixCore_clearDsp | H | (h, dsp): ready check, dsp_model_lock, 0x28143150(core, dsp, 0) clears that DSP's paths, 0x2813c7a4 copies the global tempo (+0x1269) over the preset tempo (+0x126e), then notice 0x0301 via 0x2813b3dc; caller preset_loadEmpty 0x280fe314 |
| `0x28137dc0` | helixCore_clearDspQuiet | H | as 0x28137d30 without the 0x0301 notice; caller 0x280fbea0 (preset write path) |
| `0x28137e48` | helixCore_muteAll | H | (h, on): ready check, takes the REGISTRY mutex 0x284c9460 (not the core lock), 0x2813df74 = appDsp_muteAllRoots(core+0x505c, on) and starts / accumulates the mute timer at core+0x5334; ... |
| `0x28137eb8` | helixCore_nopA | H | returns 0 (empty hook); caller snapshot_select 0x280db1ec |
| `0x28137ebc` | helixCore_nopB | H | returns 0 (empty hook); caller snapshot_select 0x280db1ec |
| `0x28137ec0` | helixCore_setListeners | H | (h, table, unused): ready check, dsp_model_lock, 0x2813b3c0 copies 15 callback pointers to core+0x42a0 (NULL table clears them); caller found app_init 0x280933bc |
| `0x28137f30` | helixCore_loadDspFromPreset | H | preset-load step between 0x280fe4e0 and 0x28146c14: applies a preset's DSP position records |
| `0x28137fd8` | helixCore_saveDspToPreset | H | (h, dsp, buf, len): same frame (core+0x10 = 3 meanwhile) around 0x281401d8(core, dsp, buf, 3, len), which serialises the DSP's paths into a 0x16a9-byte buffer; no notice; callers preset_serialize 0x280fdb94, 0x280fdc74, 0x280fbea0, 0x280fc29c, 0x280fc398 |
| `0x28138068` | helixCore_refreshIrBlocks | H | (h): ready check, dsp_model_lock, 0x2813f74c walks the IR table core+0xa98, re-derives the IR slot names (ir_slotIdString) and posts param notices; callers irStore_notifyCore 0x2809bad8, ir_delete 0x2809bb74. (0x2813f74c read in full in the Internal pass) |
| `0x281380d4` | core_posIsIrBlock | H | (h, pos): true when the position is a block slot, the block is not empty (record+0 != -1) and its block type (record+0x44) is 0x13..0x15 (IR blocks); no lock; callers ctrl_apply, ctrl_savePreset, ctrl_loadPreset, midiIO_globalCC, snapshot_select |
| `0x281380f0` | core_modelIsAmp | H | (modelId): model info table 0x284e575c\[id\] byte 0 (block type) == 0x11; callers modelListModel_*, 0x28148a8c |
| `0x281380f4` | core_modelIsCab | H | (modelId): 0x2813e7c4(id, 0): true for block types 0x0F (legacy cab) and 0x1F / 0x20; ids above 0x340 or without an entry give false |
| `0x281380fc` | core_modelIsLegacyCab | H | (modelId): 1 when 0x2813e7c4 says cab and the type is 0x0F |
| `0x2813811c` | core_modelRecordIsCab | H | (9-byte model record by value in r0..r2, useB, outIsLegacy): unpacks model A (bytes 1..4) or B (bytes 5..8) and calls 0x2813e7c4; callers ctrl_apply, editInspView, fsPerf_onKey, fsPedalEditView, midiIO_globalCC |
| `0x2813814c` | core_irRemapGet | H | (h, presetIrIndex): core+0xc08\[i\], the preset-IR-index -> IR store slot table (129 words, filled by preset_remapIrListByMd5 0x280fe228); no lock |
| `0x28138164` | core_irRemapFind | H | (h, slot): reverse lookup in core+0xc08 (identity hit returns at once, else the last index holding the slot, else the input) |
| `0x2813817c` | core_irRemapReset | H | (h): core+0xc08\[i\] = i for i = 0..0x80; callers irStore_reloadPresetIrRefs, preset_remapIrListByMd5, preset_loadFromFile |
| `0x2813818c` | core_dspHasIrBlock | H | (h, dsp 0/1, 2 = either): true when one of the 4 IR-table entries (core+0xa98 stride 0x5c, word 0 block id) belongs to that DSP's 16 blocks; callers preset_serialize, preset_loadFromFile |
| `0x281381a4` | helixCore_setIrSlotName | H | (h, pos, irSlot, which): irSlot < 0 -> 0; decode, dsp_model_lock, 0x2813ce6c writes ir_slotIdString(irSlot) into the IR-table entry of that block, name A (+0x14) or B (+0x35); no notice; callers ctrl_apply, midiIO_globalCC, snapshot_select |
| `0x2813824c` | helixCore_getSplitModelRecord | H | (h, dsp, out9): dsp_model_lock, 0x2813cf80 copies the split descriptor core+0x10b0+dsp*0x54; out9 = {1, u32 split model (descriptor +0xc), u32 model of the row-B input element (+0xc)}; -3 when out is NULL |
| `0x28138304` | helixCore_getMergeModelRecord | H | as 0x2813824c for the merge (0x2813cfec, core+0x1158+dsp*0x54) |
| `0x281383bc` | helixCore_getModelRecord | H | (h, pos, out9): position dsp*20+10 / +19 delegate to the split / merge getter; else decode, 0x2813e578 (row-B input/output become split/merge when the DSP has one), dsp_model_lock, element descriptor (0x2813cee0) -> 0x2813e148 packs {desc\[0\], u32 model A ... |
| `0x281384b0` | helixCore_exportBlock | H | (h, pos, buf, size >= 0x122): decode, split/merge adapt, dsp_model_lock, 0x2814019c writes the position's 0x122-byte preset-format record; callers favorites_addFromBlock, favorites_match, 0x2814b514 |
| `0x28138578` | helixCore_getModelId | H | (h, pos, wantA, outU32): model id A (wantA != 0) or B of the position; split/merge positions via the record getters, else 0x2813d18c under dsp_model_lock; NULL out traps (udf); callers ctrl_*, fsStompModel 0x280bf50c |
| `0x28138680` | helixCore_getModelIdA | H | 0x28138578 with wantA = 1; caller modelListView_stepModel |
| `0x28138774` | helixCore_getModelIdB | H | 0x28138578 with wantA = 0; caller modelListView_stepModel |
| `0x28138868` | core_getBlockFavorite | H | (h, pos, out): block positions copy block record +0x50 (core+0x64+i*0x54, the linked favourite index, -1 none), other positions give -1; no lock; callers favorites_match, favorites_indexOfPosition, favorites_matchAll, 0x280d1cb0 |
| `0x281388c8` | helixCore_setBlockModel | H | (h, pos, modelRecord9): the set / swap-model entry. 0x28141264 builds element ref + 0x50-B descriptor from the record; ... |
| `0x28138aa4` | helixCore_setBlockModelForced | H | identical to 0x281388c8 but calls 0x28143fdc (force 1: reloads even when the same model is there); caller found: 0x28148a8c |
| `0x28138c80` | core_setBlockFavorite | H | (h, pos, idx): reads the model record (0x281383bc), 0x28141264 -> element ref, 0x2813d224 stores idx at block record +0x50; no lock of its own; callers favoritesModel, editInsp_onKnob, app_28091f38, 0x280c9190 |
| `0x28138cd0` | helixCore_moveBlock | H | (h, from, to): the same column on the other row swaps the two rows' blocks; otherwise moves the block, also to the other DSP |
| `0x28138f94` | helixCore_nudgeBlockRight | H | (h, pos): 0x2814412c(core, pos, pos+1) then notice 0x0d05 (pos, pos+1) and split / merge column notices; callers sfModel_moveLeftRight, edcmd35 |
| `0x28139144` | helixCore_nudgeBlockLeft | H | as 0x28138f94 towards pos-1; callers sfModel_moveLeftRight, edcmd34 |
| `0x281392f4` | helixCore_clearBlock | H | (h, pos): removes the block (0x2814477c) and posts the removal and any split / merge / flow-state notices |
| `0x281394ac` | helixCore_copyBlockToClipboardEx | H | as helixCore_copyToClipboard 0x28139548 but passes a caller flag to 0x2813f9ec; no callers (dead) |
| `0x28139800` | helixCore_clipboardFits | H | (h, pos): as 0x281396fc without mode: split records only onto row-B outputs (kind 3), merge records onto row-B inputs (kind 2); empty clipboard -> -0x12f |
| `0x281398dc` | helixCore_clipboardClear | H | (h): dsp_model_lock, zero core+0x50ec (0x122 B), kind byte = 8 (empty); caller app_taskSetup |
| `0x28139944` | helixCore_clipboardRead | H | (h, buf, size >= 0x122): copies the clipboard record out under the lock |
| `0x281399c8` | helixCore_clipboardIsEmpty | H | (h): true when core+0x50ec kind byte is 8 |
| `0x28139a24` | helixCore_getPathInput | H | (h, pos input A/B, out): dsp_model_lock, 0x2813d238 -> appDspFlow_28118da0(flow\[dsp\], row & 1, out) (the path input source); -0x12d if pos is not an input; 29 callers (inspector, model list, controller assign, fs pedal edit) |
| `0x28139ac0` | helixCore_setPathInput | H | (h, pos input, value): 0x28141758 sets it, notice 0x1707 {pos, value}, plus 0x0904 when the DSP's flow state byte (flow+1) changed; callers modelListView_stepInputSource, sfModel_moveUpDown, edcmd2e / edcmd2a, preset_loadEmpty, app_28091f38 |
| `0x28139bb0` | helixCore_getPathOutput | H | (h, pos output A/B, out): 0x2813d2d4 -> appDspFlow_281195b8; -0x12d if not an output |
| `0x28139c4c` | helixCore_setPathOutput | H | (h, pos output, value): 0x281418e0, notice 0x1808, 0x0904 on flow-state change; callers modelListView_stepOutput, sfModel_*, edcmd2a / edcmd2f, preset_loadEmpty |
| `0x28139d30` | helixCore_getSplitInfo | H | (h, dsp, outPos, outModel9): 0x2813d378 copies the split descriptor and its column (core+0x11fc+dsp*4); no split -> pos = dsp*20; column 8 (end of row) reported as dsp*20+9; caller sfModel_rebuildPath |
| `0x28139e14` | helixCore_moveSplit | H | (h, pos in dsp*20+1..+9): fit check 0x2813ec30 with the current split descriptor, 0x28140800 places the split at that column, notice 0x0704 {pos}, 0x0904 on flow-state change; callers sfModel_move*, edcmd2e_moveSplit |
| `0x28139f28` | helixCore_getSplitType | H | (h, dsp, out): out = core+0x10bc+dsp*0x54 (split descriptor +0xc, its model id) |
| `0x28139f94` | helixCore_setSplitType | H | (h, dsp, modelId 0x100..0x102 or 0x233): coreInt_setSplitModel 0x28142a18, notice 0x0b05 {dsp, id}; callers modelListView_stepSplitType, edcmd28_setBlock, preset_loadEmpty |
| `0x2813a1c4` | helixCore_getMergeInfo | H | mirror of 0x28139d30 for the merge (0x2813d510, column core+0x1204+dsp*4) |
| `0x2813a2a8` | helixCore_moveMerge | H | mirror of 0x28139e14 for the merge (descriptor core+0x1158, 0x28140ac8, notice 0x0804); callers sfModel_move*, edcmd2f_moveMerge |
| `0x2813a450` | helixCore_looperSubscribe | H | (h, callback): no looper (core+0xa94 < 0) -> 0; NULL -> -3; dsp_model_lock, 0x28141c74 subscribes the looper block's DSP outputs (records core+0x5000 / +0x5030) with the callback; callers looper model 0x2807eacc, 0x2807eba4, 0x280c634c, 0x280c67a8, 0x280c7830 |
| `0x2813a4c4` | helixCore_looperUnsubscribe | H | (h): 0x2813d5fc clears the looper slot's subscriptions (dspSlot_clearSubscriptions) |
| `0x2813a52c` | helixCore_getLooperPosition | H | (h, outPos): 1 + encoded position of the looper block (core+0xa94), 0 when none |
| `0x2813a590` | helixCore_getLooperRecord | H | (h, outPos, outModel9): 0x28142e7c fills element ref + descriptor of the looper (kind 8 / model 0x2f2 when none), packs model record and position; 23 callers (fsStomp, editInsp, modelListView, looper views) |
| `0x2813a63c` | helixCore_removeLooper | H | (h): coreInt_removeLooper 0x2814659c, notice 0x1005, split / merge column notices; no callers |
| `0x2813a780` | helixCore_removeLooperQuiet | H | (h): 0x2814659c only; no callers |
| `0x2813a7ec` | helixCore_getBlockBypassed | H | (h, pos, out): 1 when bypassed (bit 0 == 0) |
| `0x2813a894` | helixCore_setBlockBypassed | H | (h, pos, bypassed): 1 = off; notice 0x1105 {pos, bypassed} |
| `0x2813a990` | helixCore_getSplitParam | H | (h, dsp, query, out): -3 on NULL; dsp_model_lock, 0x2813d810: query\[0\] -2 = split model params, -3 = row-B input params; only caller core_getParam 0x2813aab8. (0x2813d810 read in full in the Internal pass) |
| `0x2813ae68` | helixCore_setGlobalDspSetting | H | (h, id, packed5): ready check, dsp_model_lock, coreInt_setGlobalSetting 0x2813c5e0, notice 0x1909 {id, value} through 0x2813bb54 on every call (no change test) |
| `0x2813af5c` | helixCore_getPresetTempo | H | (h, out5): copies core+0x126e (preset tempo, packed {tag, u32}) under the lock; caller preset_serializeRest 0x280fba40 |
| `0x2813b048` | helixCore_getTunerReading | H | (preset, &note, &dev) under dsp_model_lock (0x2813de84 -> 0x28126a20); used by the tuner overlay tick 0x2807f104 |
| `0x2813b250` | helixCore_tunerSetInput | H | (h, setting 101 + 1: 1 Multi .. 16 USB 7/8) -> tuner DSP param at +0x20, notice 0x1c0b |
| `0x2813b2d8` | helixCore_tunerSetOutput | H | (h, byte 0..9 = setting 85 Output: Mute, Multi, 1/4 inch, XLR, Send 1/2, Send 3/4, Digital, USB 1/2, 3/4, 5/6) -> tuner DSP param at +0x48, notice 0x1e0b |
| `0x2813b398` | helixCore_preloadSweepLocked | H | (h, arg): dsp_model_lock around helixCoreExt_preloadSweep 0x281470a8; caller the class-3 tick listener 0x28093f08 (task 6) |
| `0x2813b3c0` | core_setListenerTable | H | (core, table): memcpy 0x3c bytes to core+0x42a0, or zero them when table is NULL |
| `0x2813b3dc` | core_notifyPresetReset | H | (core): meters off / on (0x2814e028, 0x2814d634, meter_enablePath both DSPs), listener slot 1 code 0x0301, and editor_postNotice(0x4102, record) |
| `0x2813b43c` | core_notifyDspLoaded | H | end of each DSP load: meter_enablePath(core, dsp, 1), 0x2814d634(core, 1), slot 2 code 0x0402 (re-enables meters after preset load) |
| `0x2813b488` | core_notifySplitMoved | H | (core, pos): slot 4 code 0x0704 {+8 pos} |
| `0x2813b4c0` | core_notifySplitType | H | (core, dsp, id): slot 5 code 0x0b05 {+8 u8 dsp, +0xc id} |
| `0x2813b500` | core_notifySplitParam | H | (core, dsp, query9, value5): slot 6 code 0x1506 {+8 u8 dsp, +0x11 query, +0x1a value}; caller 0x28107460 |
| `0x2813b55c` | core_notifySplitBypass | H | (core, dsp, value): slot 5 code 0x1205, +6 source 10 |
| `0x2813b5a4` | core_notifySplitBypassFrom | H | (core, dsp, value, source): slot 5 code 0x1205 with caller-given source byte; caller 0x2814849c |
| `0x2813b5f0` | core_notifyDspFlowState | H | (core, dsp): 0x2814c450, meter_enablePath(dsp), slot 4 code 0x0904 {+8 u8 dsp} |
| `0x2813b638` | core_notifyMergeMoved | H | (core, pos): slot 4 code 0x0804 {+8 pos} |
| `0x2813b670` | core_notifyMergeParam | H | as 0x2813b500 with code 0x1606 |
| `0x2813b6cc` | core_notifyModelChanging | H | (core, pos, record9): slot 5 code 0x2f05 {+8 pos, +0xc u8, +0x10 model A, +0x14 model B}, sent before a block model change |
| `0x2813b778` | core_notifyBlockModelChanged | H | (core, pos, index or 0xff): re-subscribes / drops the block's meters (HelixCoreMetering 0x2814e0f8 / 0x2814e670), then listener slot 5 with code 0x0a05 {+8 pos, +0xc u8}; callers setBlockModel(Forced), pasteFromClipboard, 0x28147dc8 |
| `0x2813b824` | core_notifyBlockMoved | H | (core, from, to): 0x2813cd50, re-subscribes meters of metered models, slot 5 code 0x0d05 {+8 from, +0xc to} |
| `0x2813b8b4` | core_notifyPositionsRemapped | H | (core, map\[40\]): meter fix-up for every moved entry, slot 5 code 0x2705 with the 0xa0-byte map at +8 |
| `0x2813b930` | core_notifyBlockCleared | H | (core, pos, oldModel): meter drop, slot 5 code 0x0e05 {+8 pos, +0x10 old model} |
| `0x2813b980` | core_notifyLooperSet | H | notice 0x0F05, +8 = position |
| `0x2813b9b8` | core_notifyLooperRemoved | H | (core): slot 5 code 0x1005 |
| `0x2813b9ec` | core_notifyBlockEnabled | H | (core, pos, enabled): slot 5 code 0x1105, +6 source 10 |
| `0x2813ba30` | core_notifyBlockBypassedFrom | H | (core, pos, bypassed, source): slot 5 code 0x1105 with the source byte; caller core_setBlockBypassed 0x281483d0 |
| `0x2813bad4` | core_notifyInputChanged | H | (core, pos, value): slot 7 code 0x1707 |
| `0x2813bb14` | core_notifyOutputChanged | H | (core, pos, value): slot 8 code 0x1808 |
| `0x2813bb9c` | core_notifyTunerOn | H | (core, on): slot 10 code 0x1a0a {+0xc u8 on} |
| `0x2813bc4c` | core_notifyMeterOver | H | (core, kind, id, rec, value): listener slot 11 code 0x290C {+8 rec+4, +0xC kind, +0x10 f32 value, +0x14 rec+0xC, +0x18 threshold rec+0x10, +0x1C id, +0x21 value > threshold}; caller meter_onValue 0x2814bd60 |
| `0x2813bcc0` | core_notifyMeter0d | H | (core, x, rec, value): listener slot 12, code 0x2D0D or 0x2E0D by rec+0xE; caller 0x2814bf60 |
| `0x2813bd20` | core_notifySendMeter | H | 0x2A0E {+8 level, +0xc min, +0x10 max, +0x14 output id, +0x18 clip = level above max, +0x19 pair, +0x1c index} |
| `0x2813bd94` | core_notifyReturnMeter | H | 0x2B0E, flag = level above -1.0 |
| `0x2813be0c` | core_notifyTuner1c | H | (core, byte): slot 10 code 0x1c0b {+0xc byte} |
| `0x2813be48` | core_notifyTunerMode | H | (core, byte): slot 10 code 0x1e0b |
| `0x2813be84` | core_notifyTunerReference | H | (core, value): slot 10 code 0x200b {+8 value} |
| `0x2813bebc` | core_notifyTunerOffsetsOn | H | (core, on): slot 10 code 0x220b |
| `0x2813bef8` | core_notifyTunerStringOffset | H | (core, string, value): slot 10 code 0x230b {+8, +0xc} |
| `0x2813bf6c` | coreInt_readElementModels | H | (core, elementIdx, out): element node + model info from appDsp (0x2811fccc); for a block (kind 1) counts its models (2 for block types 0x10, 0x12, 0x20, 0x21, else 1) and reads each model's info (0x281206b0, 7 words each); ... |
| `0x2813c078` | coreInt_readSlotOutputs | H | (core, slotNode, maxCount): asks the DSP interface for the slot's output count/info and stores them at core+0x5020 + i*0x30 {output id, type byte, extra}; -0x13 if more than maxCount; used only for the looper meter subscriptions |
| `0x2813c10c` | coreInt_tunerChanged | H | tuner +0x210 callback (ctx core): reads note/dev (0x28126a20), calls core+0x44f8 (tunerEnable cb) and listener slot 10 with notice 0x1b0a {+8 note, +0xc dev} |
| `0x2813c1b0` | coreInt_readModelParamBlocks | H | (core, elementIdx, outA, outB): for each model of the element writes a packed param block {u8 count, u8 count-minus-extra, then count x {u8 tag, u32 value}} (max 27 params; -0x2a over) from appDsp_getParam; ... |
| `0x2813c3b0` | coreInt_updateLooperIndex | H | (core, blockIdx): if block record +0x44 (block type) is 0x16 (looper) stores the index at core+0xa94, else clears core+0xa94 to -1 when it named this block |
| `0x2813c454` | core_isReady | H | (handle): true when handle==0, the core exists and core+0x10 state == 2 (ready); every HelixCore API entry tests it after the library state 0x284c9460+8==2 |
| `0x2813c474` | core_isBusy | H | (see the note) |
| `0x2813c494` | core_create | H | (libObj, outHandle): only one core: core = 0x284e03c0, memset 0x5398, creates the core mutex at core+8, then under it: +0 handle 0, +4 libObj, +0x10 state 0, appDsp words +0x505c=0x284c97c8 (flow data), +0x5060=0x284e0044 (element table), +0x5064=0x284e019c ... |
| `0x2813c79c` | coreInt_presetTempoPtr | H | returns core+0x126e (the 5-byte preset BPM {tag 3, float}); used by 0x2813af5c (get preset tempo) |
| `0x2813c7a4` | coreInt_resetPresetTempo | H | copies the global BPM (+0x1269) over the preset BPM (+0x126e); called by clear-all-paths 0x28137c88 and 0x28137d30 / 0x28137dc0 |
| `0x2813c7bc` | coreInt_getSplitModelMap | H | fills a split model map: preset id, key13 = (core+0x11FC & 0xF)+1 or 0, enable bit of the element, params |
| `0x2813c908` | coreInt_getJoinModelMap | H | join twin: key13 from core+0x1204, key 10 always 1 |
| `0x2813c9e4` | coreInt_readInputRecord | H | (core, inAddr kind 0/2, out): out\[0\] = the path input's source byte (flow input element +0x29, 0x28118da0), then its param block when non-zero; timed on core+0x5334 |
| `0x2813cad4` | coreInt_readOutputRecord | H | (core, outAddr kind 1/3, out): out\[0\] = the path output's destination byte (flow output element +0x29, 0x281195b8), then its param block |
| `0x2813cd50` | coreInt_irTableFollowMove | H | (core, fromPos, toPos): when a block moves, converts both positions to block indices (p - 1 - 2*(p/10)) and rewrites the IR-table entry that held the old index; caller 0x28138cd0 (move block) and 0x2813b824 |
| `0x2813ce6c` | coreInt_irTableSetName | H | (core, addr, irSlot, which 0/1): sets the IR identity string (A +0x14 / B +0x35) of this block's IR-table entry from slot irSlot; caller 0x281381a4 |
| `0x2813ceb0` | coreInt_getDspCost | H | returns appDsp_getCostTotal (0x281259d8) for the core's appDsp; error in *out |
| `0x2813cf80` | coreInt_getSplitDescs | H | (core, dsp, outSplitDesc, outInBDesc): copies the split descriptor (core+0x10b0+dsp*0x54) and the path-B input descriptor (input index 2*dsp+1) |
| `0x2813cfec` | coreInt_getJoinDescs | H | same for the join (core+0x1158+dsp*0x54) and the path-B output descriptor |
| `0x2813d18c` | coreInt_getModelPresetId | H | (core, addr, sel, out): record +0x10 (model A preset id) when sel!=0, record +0x14 (model B) when sel==0; any element kind |
| `0x2813d224` | coreInt_setBlockFavorite | H | (core, addr, value): blocks only: stores value at block record +0x50 (the linked favourite index, -1 none; meaning from its callers core_setBlockFavorite 0x28138c80 / favourites); also bytes 1..4 of the block edit record |
| `0x2813d238` | coreInt_getInputSource | H | (core, inAddr, out): path input source byte (flow input element +0x29) |
| `0x2813d2d4` | coreInt_getOutputDest | H | (core, outAddr, out): path output destination byte (flow output element +0x29) |
| `0x2813d378` | coreInt_getSplitPos | H | (core, dsp, outAddr, outDesc): split descriptor and its position as an addr {6, core+0x11fc\[dsp\]} or {8} when -1 |
| `0x2813d3b0` | coreInt_getSplitModelId | H | (core, dsp, out): split record +0x10 (model preset id) |
| `0x2813d478` | coreInt_getSplitEnabled | H | (core, dsp, out): out = !bypass bit (element +0x20 bit 0, 0x2811f20c); no split -> untouched |
| `0x2813d4d0` | coreInt_setSplitEnabled | H | (core, dsp, on): appDsp_setBlockBypass(split element, !on) |
| `0x2813d510` | coreInt_getJoinPos | H | join descriptor and position addr {6, core+0x1204\[dsp\]} or {8} |
| `0x2813d5fc` | coreInt_looperUnsubscribe | H | looper block's slot node (0x281203d4) -> dspSlot_clearSubscriptions; caller 0x2813a4c4 |
| `0x2813d640` | coreInt_getLooperAddr | H | out = {7, core+0xa94} and returns 1 when a looper exists, else {8} and 0; caller 0x2813a52c |
| `0x2813d660` | coreInt_getBlockBypassed | H | (core, decoded pos, out): out = 1 when element +0x20 bit 0 is clear (block bypassed) |
| `0x2813d720` | coreInt_setElementBypassed | H | (core, addr, bypassed): 1 = off; returns 1 when the state changed (then Auto Impedance rerun if setting 127 == 1) |
| `0x2813d810` | coreInt_getSplitSideParam | H | (core, dsp, query{modelId/-2/-3, paramIdx, kind}, out5, outDesc, outElem): picks path-B input (-3 or its model id) or split (-2 or its id), reads appDsp_getParam, packs {tag,u32}; -0x12e if the id matches neither |
| `0x2813da34` | coreInt_getJoinSideParam | H | same for path-B output / join |
| `0x2813dc5c` | coreInt_findCabIrParams | H | (core, desc, modelSel, addr, out x5): looks up the model's param indices for symbols 0x805, 0x0f, 0x829, 0x82b, 0x82d (0x28120f0c); the first four are the inputs of the synthesized cab IR, the fifth the IR blob param \[names of the 5 params M\] |
| `0x2813de54` | coreInt_tunerEnable | H | (core, on, cb): core+0x44f8 = cb, then tuner on (0x281263a8 on core+0x42e0) |
| `0x2813de84` | coreInt_tunerRead | H | tuner note (+0x14) and deviation (+0x18) under the tuner's own mutex (0x28126a20) |
| `0x2813deac` | coreInt_tunerSetReference | H | -> 0x28126400 on the tuner object |
| `0x2813ded4` | coreInt_tunerSetOffsetsOn | H | -> 0x28126454: tuner +0xc4 tag 1, +0xc8 value |
| `0x2813defc` | coreInt_tunerSetStringOffset | H | -> 0x28126474(string<6, value): tuner +0xf0+s*0x28 {tag 2, value} |
| `0x2813df24` | coreInt_tunerSetParamA | H | -> 0x281264c4: sends tuner DSP param at tuner+0x20 (int) and caches it; caller 0x2813b250 which then posts notice 0x2813be0c (event 0x1c0b) |
| `0x2813df4c` | coreInt_tunerSetParamB | H | -> 0x28126518: tuner DSP param at tuner+0x48; caller 0x2813b2d8 (notice 0x2813be48) |
| `0x2813df74` | coreInt_muteAll | H | (core, on): appDsp_muteAllRoots and marks mute start/stop times on core+0x5334; its API 0x28137e48 holds the library mutex 0x284c9460, not the core lock |
| `0x2813e078` | coreInt_resolveSplitSideByModel | H | helper of 0x2813e18c: for position dsp*20+10 / +19 picks path-B input/output (-3 or matching id), split/join (-2 or matching id), else {8} and -0x12e |
| `0x2813e148` | coreInt_packModelRef | H | (desc, out9): {u8 dual flag, u32 model A preset id, u32 model B preset id} |
| `0x2813e18c` | coreInt_posToAddrForModel | H | (core, pos 0..0x27, modelId, outAddr): like posToElement but positions 10/19 (+20) resolve to split/join when present (core+0x1214/+0x1234 kinds) and by model id; used by every parameter entry in HelixCoreExtensions |
| `0x2813e408` | coreInt_blockTypeForModels | H | (modelRef9, outType): single model -> its type byte from the model table 0x284e575c\[id\] (or modelListModel_findSpecial); dual: amp+legacy cab 0x12, amp+other 0x21, legacy cab pair 0x10, cab-unit/IR pair (0x1f/0x20) 0x20 |
| `0x2813e510` | coreInt_normalizeAddrForSplit | H | (core, dsp, addr, force): a path-B input (odd idx) becomes the split {4} and path-B output the join {5} when force==0 or they exist |
| `0x2813e578` | coreInt_normalizeAddr | H | same mapping only when the split/join exists, else B input -> input 0 / B output -> output 1 |
| `0x2813e604` | coreInt_splitPosition | H | (core, dsp): position id of the split: dsp*20 + core+0x11fc\[dsp\] + 1, or dsp*20+10 when -1 |
| `0x2813e620` | coreInt_joinPosition | H | position id of the join: dsp*20 + core+0x1204\[dsp\] + 1, or dsp*20+19 |
| `0x2813e670` | coreLib_initApplyOrder | H | fills the 20-word table 0x284e0350 with the preset-apply position order 0, 9, 11..18, 10, 19, 1..8 (the decompiler shows 8-byte stores as pairs); the unit dump holds exactly that order; read by core_applyDspRecords 0x28146c14 |
| `0x2813e7ac` | coreInt_isAmpModel | H | model table entry type byte == 0x11; no direct callers |
| `0x2813e7c4` | coreInt_isCabModel | H | (id, outIsLegacy): type 0x0f (legacy cab, sets *out) or 0x1f/0x20 (cab units / IR); ids > 0x340 false |
| `0x2813e800` | coreInt_addrFitsPlacement | H | (addr, placement, .., err): placement code 0 input, 1 output, 2 split, 3 join, 4..0x13/0x16/0x17 block, 0x14 block or output, 0x15 block or input; err -0x12f |
| `0x2813e878` | coreInt_modelFitsAddr | H | (core, addr, modelRef, err): model placement code(s) from 0x281245c0 checked with 0x2813e800, both models for a dual ref |
| `0x2813e990` | coreInt_modelRefEqual | H | compares two element model refs (kind, type, ids; second id only for dual types via table 0x281470c8) |
| `0x2813ea20` | coreInt_flowForDsp | H | (core, dsp): appDsp flow data + dsp*0xb424; used by the editor commands and the model browser |
| `0x2813ea30` | coreInt_addrToDsp | H | addr -> DSP 0/1 (inputs/outputs idx>1, split/join idx, blocks idx>15), 2 invalid |
| `0x2813ea68` | coreInt_addrToDsp2 | H | identical copy of 0x2813ea30 |
| `0x2813eaa0` | coreInt_addrToRowCol | H | block address -> DSP (index > 15), row (0 before split, 1 path A, 2 path B, 3 after merge, from the split / merge positions core+0x11fc / +0x1204 and kinds core+0x1214 / +0x1234 per DSP) and column within the row |
| `0x2813ec30` | coreInt_canPlaceDesc | H | (core, addr, desc, err): for a block: one looper only (type 0x16, else -0x131), then the type rules and the cost check (total + new - replaced <= 9000) through appDsp_canPlace 0x28125a2c |
| `0x2813ee40` | coreInt_getParam | H | (core, addr, query{model -2 A / -3 B, paramIdx, kind}, out5): appDsp_getParam (cached values, no DSP read) packed as {tag, u32}; the read side used by core_getParam 0x2813aab8, step/adjust and the cab-IR builder |
| `0x2813f2f8` | coreInt_canMoveTo | H | (core, srcAddr, dstAddr, err): empty source -> ok; else source descriptor must fit the destination (0x2813e878) |
| `0x2813f74c` | coreInt_irTableResync | H | for each IR-table entry: if the stored identity string no longer matches the slot, finds the IR by identity (ir_findSlotById), and if the block's IR Index param still holds the old slot, sets it (0x2813f3f4) and posts core_notifyParamChanged; ... |
| `0x2813f9ec` | coreInt_buildEditRecord | H | (core, addr, part 0 all/1 A/2 B, out 0x122): editor/clipboard record: \[0\] kind (7 looper, 8 empty), \[1..4\] block tag (+0x50), \[5\] dual, \[6..9\]/\[10..13\] model ids, \[14\] block type, \[15\] enabled, \[0x10\] params A, \[0x99\] params B; ... |
| `0x28140194` | coreInt_buildEditRecordAll | H | wrapper: 0x2813f9ec(part 0); editor commands 0x28 / block record |
| `0x2814019c` | coreInt_getEditRecord | H | memset 0x122 then 0x2813f9ec(part 0); caller 0x281384b0 |
| `0x281401d8` | coreInt_buildDspDump | H | (core, dsp, out 0x16a9): \[0\] flow state byte (flow+1), then 20 edit records of 0x122 indexed by position (input A, 16 blocks, output A, B input + split, B output + join); caller 0x28137fd8 |
| `0x28140484` | coreInt_getElementInfo | H | addr -> element index -> 0x2811fccc element info (known as block_address_map); caller mlist_updateAvailability |
| `0x28140520` | coreInt_classifyModel | H | (modelDesc, out16): model id 0xb5 join (kind 5), 0x93 split (4), 0x97 output (3), 0x100..0x102/0x233 input (2, sub 1..3 by symbol 0xfa5/0xfae/0xfbc), ids < 0x341 block (1) with type from 0x2813e408 |
| `0x28140654` | coreInt_buildDspChangeReq | H | (core, addr, desc, out 0x1dc): request for appDsp_applyBlockChange: {-1, element kind, dsp, row, col (0x2813eaa0), enable (0 for the looper), type, symbol A, symbol B} |
| `0x28140800` | coreInt_setSplit | H | (core, dsp, posAddr, desc): replaces the split model when different (0x28140654 + appDsp_applyBlockChange, element from flow +0x544, desc copied to core+0x10b0), then moves it: pos 9/0x19 removes (routing op 3), else steps the pre row size (0x2811aa04 ops ... |
| `0x28140ac8` | coreInt_setJoin | H | (core, dsp, addr, desc): replaces the join model when the descriptor differs; moves it by stepping the flow (ops 0/1), adds (op 2) or removes it (op 3); -0x130 for routing state 0 or a column left of the pre-row |
| `0x28141034` | coreInt_descFillBrowser | H | (desc): block: browser category/sub/item of model A into +0x14/+0x15/+0x18 and, if dual, model B into +0x28/+0x29/+0x2c (modelListModel_findItem); other kinds zeroed |
| `0x281411f4` | coreInt_canPasteRecord | H | (core, addr, editRecord, err): block record -> descriptor -> 0x2813ec30; looper record only if no other looper (-0x131) |
| `0x28141264` | coreInt_recordToAddrDesc | H | (pos, record, outAddr, outDesc): position -> addr (block kind 6, kind 7 when the model is a looper 0x281275c8) and descriptor (core_modelDescFromRecord) |
| `0x28141368` | coreInt_applySplitModelMap | H | (core, dsp, map): id -> desc, position dsp*20+key13 -> 0x28140800, params, element enable from key 10 |
| `0x281414ec` | coreInt_applyJoinModelMap | H | join twin via 0x28140ac8; does not read key 10 |
| `0x28141650` | coreInt_refreshDesc | H | (core, elementIdx, desc): rebuilds a 0x50 descriptor from the appDsp element: kind/type/symbols (+0x3c..+0x48), dual flag +0, symbols +4/+8, preset ids +0xc/+0x10 (0xffff none), browser fields (0x28141034) |
| `0x28141758` | coreInt_setInputSource | H | (core, inAddr, source<17): path-B input on a DSP in routing state 1/2 first removes the split; dspflow_setInputSource (0x281251d0); refreshes the input record descriptor |
| `0x281418e0` | coreInt_setOutputDest | H | (core, outAddr, dest): output twin via 0x28125510; may remove or re-place the join (core+0x1234/+0x1238/+0x1204) |
| `0x28141adc` | coreInt_looperStop | H | sets the current looper's DirectStop (0xF94) else PendingState (0xF81) to int 1; called by core_applyDspRecords before the looper is removed or replaced |
| `0x28141c74` | coreInt_looperSubscribe | H | (core, cb): subscribes the looper slot's outputs (1 output for looper symbols 0x23a/0x23b/0x268/0x269, else 2) via appDspIf_subscribe into core+0x5000/+0x5010 and core+0x5030/+0x5040; caller 0x2813a450 |
| `0x28141df4` | coreInt_moveBlockBetweenRows | H | (core, srcElem, dstElem, outRemap\[40\]): same DSP only (-0x23 otherwise or when src empty / src==dst); ... |
| `0x281425b4` | coreInt_setMergeModel | H | (core, dsp, presetModelId): model id -> symbol (modelTab_symFromPresetId), builds a descriptor (0x28140520 / 0x28141034), replaces the merge element's model (0x28120174(appDsp, core+0x1154+dsp*0x54 element, req, 1)) and copies the 0x50 descriptor into the ... |
| `0x281426a8` | coreInt_applyJoinRecord | H | (core, dsp, joinPart = record+5): if byte +0x11c (preset key 18) set: merge part via 0x281414ec(+0x8a), output-B routing 0x28125510(appDsp,1,dsp,dest), refresh output-B record, output-B params; ... |
| `0x28142a18` | coreInt_setSplitModel | H | (core, dsp, presetModelId): as 0x281425b4 for the split element core+0x10ac+dsp*0x54 (record +4 gets the descriptor); callers 0x28139f94 (HelixCore API) and 0x28142b0c |
| `0x28142b0c` | coreInt_applySplitRecord | H | (core, dsp, splitPart = record+5): mirror of 0x281426a8 for the split: +0x11c set -> 0x28141368(+0x8a), input-B routing 0x281251d0, refresh input-B record, input-B params; ... |
| `0x28142e7c` | coreInt_getLooperInfo | H | (core, outElemRef, outDesc): no looper (core+0xa94 < 0) -> ref kind 8, empty descriptor; else ref {7, core+0xa94} and a descriptor rebuilt from the looper's appDsp element (symbols, preset ids); caller 0x2813a590 (HelixCore API, 23 callers) |
| `0x28142fe8` | coreInt_refreshRecordFromElement | H | (core, elementIdx, rec): rec+0 = element; -1 -> empty record (symbols 0x2f2); else reads the element's {kind, btype, symA, symB} (0x2811fccc) into rec+0x40, sets the dual flag rec+4 (btype 0x12 or table 0x281470c8), symbols rec+8/+0xc, browser info ... |
| `0x28143150` | coreInt_resetDspPath | H | (core, dsp, keepLooper): root mute, appDspFlow_clearAll(appDsp, flow, !keepLooper), unmute (time in core+0x5334 +0x1c); ... |
| `0x281434dc` | coreInt_init | H | (core): appDsp_init(core+0x505c, 2 DSPs), tuner_init(dspIf core+0x5068, core+0x42e0, cb 0x2813c10d), 32 empty block records, looper -1, inputs/outputs/splits/merges from the flow, source/sink tables {0,i}/{1,i}, resets both DSP paths, 0x28155c0c, metering ... |
| `0x28143960` | coreInt_valueToPacked | H | 8-byte value {u8 tag, pad, u32} -> packed 5-byte {u8 tag, u32}; tags 1 byte, 2 int, 3 float; others give 0; 9 callers (UI, snapshots, core_stepParam) |
| `0x281439b4` | coreInt_valueFromPacked | H | packed 5-byte {tag, u32} -> 8-byte {tag, pad, u32}; tag 1 widens the byte; 10 callers |
| `0x28143a1c` | coreInt_valueCopy | H | copies an 8-byte value; tag 0 or >3 gives value 0 and -0x2d; callers 0x280e0000, 0x280e0114 (metering module) |
| `0x28143a48` | coreInt_packedValueEqual | H | compares two packed values: tags must match; 1 byte, 2 and 5 int compare, 3 float within 1e-5; callers 0x28107460, core_adjustParam 0x2814b134, 0x2814b360 |
| `0x28143b30` | coreInt_commitElementChange | H | (core, elemRef, desc, req, keep): appDsp_applyBlockChange(core+0x505c, req, keep), appDsp_updateAutoImpedance, stores the new element index in the core record selected by ref kind (0/2 inputs +0xe0c, 1/3 outputs +0xf5c, 4 split +0x10ac, 5 merge +0x1154, 6/7 ... |
| `0x28143c40` | coreInt_setBlockModel | H | (core, elemRef, desc, force): the model set / swap for one block (desc+0x3c must be 1); skips when not forced and the element already holds the same model(s) and desc+0x4c == -1; builds an appDsp request (0x28140654); ... |
| `0x28143fd4` | coreInt_setBlockModelA | H | sets r3 = 0 (not forced) and branches to coreInt_setBlockModel 0x28143c40; caller 0x281388c8 |
| `0x28143fdc` | coreInt_setBlockModelB | H | sets r3 = 1 (forced) and branches to 0x28143c40; caller 0x28138aa4 |
| `0x28143fe4` | coreInt_syncRoutingFromFlow | H | (core, dspFlow): mirrors flow+1 routing state into the core: 0 none (row B from input / to output, split and join positions -1), 1 split+join (row B source split kind 4, sink merge kind 5, split pos = pre size + dsp*16, join pos = 8 - post size + dsp*16), 2 ... |
| `0x2814412c` | coreInt_moveBlockInRow | H | (core, src, dst): moves a block along its row one step at a time (appDspFlow_applyRouting op 0 / 1) until it reaches dst's column; ... |
| `0x2814477c` | coreInt_removeBlock | H | (core, element): removes an element; IR blocks clear their IR-table entry, the looper clears its DSP subscriptions |
| `0x281449c4` | coreInt_removeBlockForMove | H | as 0x2814477c but keeps the IR-table entry and calls appDsp_removeBlockLocked(..., 0) (no looper special handling in appDspFlow_removeFromPath); used only by 0x28145b0c when moving the looper inside its DSP |
| `0x28144bc0` | coreInt_addFirstLowerRowBlock | H | (core, elemRef row B, record): used when a block goes onto row B while the DSP has no split (flow state 0): adds the block in the same column of row A (or saves the block already there with 0x2813f9ec), routing op 3 moves it to the lower row (creates the ... |
| `0x28145b0c` | coreInt_moveBlockByRecreate | H | (core, src, dst): move across rows or DSPs: lone row-B block moving inside row B shifts by routing; ... |
| `0x28146148` | coreInt_moveBlockGeneric | H | (core, src, dst): different DSP -> 0x28145b0c; same DSP: column steps (op 0/1), row change by op 2/3 + routing sync, then moves the core record and calls 0x2813c3b0 for the destination; caller 0x28146928 only (looper move) |
| `0x2814659c` | coreInt_removeLooper | H | (core): removes the block at core+0xa94 (inline copy of 0x2814477c incl. slot subscription clear), sets core+0xa94 -1 and resyncs the DSP's routing inline; callers 0x2813a63c, 0x2813a780, 0x28146928 |
| `0x28146928` | coreInt_setLooper | H | (core, elemRef, desc): one looper across both DSPs: existing looper + model -1 -> remove; at another position -> move (0x28146148); model differs -> 0x28143c40; no looper yet -> builds a type-7 record {model, btype 0x16} and applies it (0x28144f50); ... |
| `0x28146afc` | coreInt_applyLooperFromPreset | H | (core, dsp, records, i): turns record i's looper model (+5 in the record) into a descriptor and calls 0x28146928 with ref {7, block index of position i} |
| `0x28146fc4` | coreInt_getDspRoutingState | H | (core, dsp): returns flow\[dsp\]+1 (routing state 0..4, see 0x28143fe4); 8 callers incl. HelixCore move/delete APIs |
| `0x28146fe0` | coreInt_getParamValueName | H | (core, blockRec, paramIdx, useB, buf, len): finds the model (symbol rec+4 or +8) and param record through the DSP interface (core+0x5068), its string meta 0x20, writes the symbol string; returns buf or "Unknown"; caller 0x281472b0 (Extensions) |
| `0x281470c8` | dualBlockTypeTable | H | u32\[18\] indexed by btype-0x10: 1 for 0x10 (dual cab), 0x20 (dual cab/IR), 0x21 (amp+cab IR); 0x12 (amp+cab) is tested explicitly; marks two-model blocks |
| `0x2814714c` | coreExt_redirectToSyncSelect | H | (core, decoded pos, paramRef {-2 model A / -3 model B, index, isBlockParam}, out changed): if the model's meta "sync" is 1 or 2 it looks up TempoSync1/SyncSelect1 (or ...2); ... |
| `0x281472b0` | coreExt_fillParamInfo | H | (core, decoded pos, element, model, paramRef, out info, fmtBuf, fmtLen): param record (0x281245c8) -> out\[0\] unit code from meta displayType (0x281228b8), +4 range/step value (0x28122364), +8 name 0x11 chars (coreInt_getParamValueName 0x28146fe0, or ... |
| `0x281474c0` | coreExt_getHandle | H | returns the core handle stored at 0x284e66f8; current_preset()/core_ctx 0x28114a1c is a b.w veneer to it; every HelixCore API takes this handle as arg 0 (it is 0) |
| `0x281474cc` | coreExt_setHandle | H | stores the core handle at 0x284e66f8; only caller app_boot 0x2811431c (after HelixCore_28137bcc(0, &handle) opens the core) |
| `0x281474d8` | veneer_dsp_model_lock | H | b.w 0x2813e63c (core lock); used by hdi_PresetManagement.c and ctrl_apply 0x280a7950 |
| `0x281474dc` | veneer_dsp_model_unlock | H | b.w 0x2813e654 (core unlock) |
| `0x281474e0` | core_setDspRootMute | H | (handle, dsp, on): ready checks, dsp_model_lock, waits 10 ms, sets the DSP root's mute parameter (root slot flow+0xac8, id flow+0xacc) to on |
| `0x28147590` | core_setDspRootMuteOutput | H | same as 0x281474e0 for the root's muteOutput parameter (flow+0xAD0) |
| `0x28147640` | core_reloadJoinDefaults | H | join element holds its model -> all join parameters back to DB defaults (written); else loads HD2_AppDSPFlowJoin |
| `0x28147678` | core_getRowSourceKind | H | (handle, position, out u8): ready check (no lock), decodes the position and returns core.rowSource\[position/10\].kind (core+0x120C + row*8; 0/2 input A/B, 4 split). Caller sfModel_pathEndFlags 0x280d1bb4 |
| `0x281476f8` | coreExt_recordToPublicDesc | H | (record, out): packs the 0x34-byte public block descriptor with the model info of model A / B; no lock |
| `0x281478c8` | mlist_categoryName | H | (category < 0x13, buf, len): copies modelListModel_categoryName; -3 for bad category |
| `0x28147968` | core_getModelPictureCategory | H | (see the note) |
| `0x28147a14` | core_getBlockPictureCategory | H | (handle, position, which: 0 model B / !=0 model A, out u8): core lock; block's model id (HelixCore_281383bc) -> same mapping as 0x28147968 (0x19 when empty). 12 UI callers (home_layout, bypass assign, editInsp, fsStomp) |
| `0x28147d14` | coreExt_entryRecordModelIds | H | (entry record, out idA, out idB): kind 2/3 bytes +0x8F..0x92; kind 4/5/7 bytes +5..8; kind 6 idA = +6, idB = +10 only when +0xE category is 0x10 or table 0x2814bca8\[cat-0x12\] != 0; kinds 0/1/8 -> -0x2d. Callers librarian cmds 0x6E/0x70 |
| `0x28147dc8` | core_setBlockAtPosition | H | (handle, pos, record): ready checks, kind must fit (-303), applies the record under the core lock |
| `0x28147e94` | core_setBlockAtPositionNotifyPath | H | as 0x28147dc8 but snapshots core.splitPos/joinPos (core+0x11FC..0x1208) before, notifies 0xF05 (0x2813b980, position) instead of 0xA05, and sends 0x704 split-moved (0x2813b488) / join-moved (0x2813b638) notices for each DSP whose split / join position ... |
| `0x28148030` | core_updateAutoImpedance | H | (handle): ready check, core lock, appDsp_updateAutoImpedance 0x28124e24; caller the notice fan-out 0x2809016c (event-bus task 30) |
| `0x28148088` | core_redirectToSyncSelect | H | (handle, position, paramRef, out changed): only for model params (paramRef+8 == 0); position -> element (0x2813e18c), core lock, 0x2814714c. 18 callers (editInsp_knobTurned, ctrl_apply, snapshot recall, MIDI CC) |
| `0x28148248` | core_getSplitParamInfo | H | (handle, dsp, paramRef, outValue, fmtBuf, fmtLen): core lock, coreInt 0x2813d810 (split element param value), then coreExt_fillParamInfo into paramRef+0xC |
| `0x2814830c` | core_getJoinParamInfo | H | same as 0x28148248 for the join element (coreInt 0x2813da34) |
| `0x2814849c` | core_setSplitBypassed | H | (handle, dsp < 2, bypassed, source): core lock, sets the split element core+0x10AC+dsp*0x54 on = !bypassed through appDsp_setBlockBypass, notice 0x1205 (0x2813b5a4) |
| `0x28148528` | core_isInputPosition | H | (position, pathBUsed): 0 / 20 -> 1; 10 / 30 (input B) -> pathBUsed != 0; else 0 |
| `0x28148548` | core_isOutputPosition | H | (position, pathBUsed): 9 / 29 -> 1; 19 / 39 (output B) -> pathBUsed != 0; else 0 |
| `0x28148568` | veneer_coreInt_valueToPacked | H | b.w 0x28143960 (8-byte {tag,u32} value -> packed 5-byte {tag,u32}) |
| `0x2814856c` | veneer_coreInt_valueFromPacked | H | b.w 0x281439b4 (packed -> 8-byte value); used by ctrl_apply and MIDI CC |
| `0x28148570` | core_flowLocToPosition | H | (handle, kind, loc {u8 dsp, u8 row/sub, u32 index}, out position): kind 1 block in row 0 pre / 1 upper / 2 lower / 3 post (uses row sizes flow+0xAB8 / +0xAC0) -> position; 2 -> split (dsp*20+10); 3 -> join (dsp*20+19); 4 input, 5 output; no lock. ... |
| `0x2814868c` | coreExt_descToPublicDesc | H | (0x50 core desc, out 0x34 public desc): copies dual flag, model ids, category / subcategory and adds modelInfo (3 words) of model A and B; layout in notes |
| `0x28148798` | coreExt_recordModelName | H | (handle, record, whichModelA, buf, len): no callers; name for Split A/B / Split Y / Split Crossover / Split Dynamic / Join / Input / Output ids, else modelListModel_itemName |
| `0x28148908` | coreExt_assignModelCommon | H | hidden body (r3 = fromEditor) shared by 0x28148a84 / 0x28148a8c: record -> desc -> load the user default (dual: modelListModel_readUserDefault, else 0x28126f0c) into an entry record; ... |
| `0x28148a8c` | core_assignModelFromEditor | H | movs r3,#1 ; b.w 0x28148908. Callers edcmd28_setBlockModel 0x280f255c (USB worker task) and the inspector model knob app_28091f38 |
| `0x28148b8c` | coreExt_getSplitDesc | H | hidden (no direct calls; reached from block_desc_get): (handle, dsp, out 0x34): ready, core lock, coreInt 0x2813cf80, block_recordToDesc |
| `0x28148c2c` | coreExt_getJoinDesc | H | hidden, same for the join (coreInt 0x2813cfec) |
| `0x28148dd0` | core_getBlockModelName | H | (handle, position, whichModelA, buf, len): block_desc_get then special names for model ids 0x100 Split A/B, 0x101 Split Y, 0x102 Split Crossover, 0x233 Split Dynamic, 0x97 Join, 0xB5 Output, 0x93 Input, else modelListModel_itemName. ... |
| `0x28148f08` | core_isInputSourceAvailable_noHandle | H | same test on a core pointer (inside 0x28148fd4) |
| `0x28148fd4` | core_isInputSourceAvailable | H | (handle, source 0..16, &avail): clears avail for Multi / Variax / Variax Magnetics while any used input is S/PDIF and for S/PDIF while any is one of those; same test on a core pointer is 0x28148f08 |
| `0x28148ff4` | coreExt_mlistItemToDesc | H | (category, subcategory, item, out 0x34): model-list item -> desc; category 0xB (amp+cab) and 0xE (cab) subcat 1/3 get model B too (0xE cab category); used by mlist_updateAvailability |
| `0x28149174` | coreExt_findNextModel | H | (core, entry, sameListOnly, path, out 0x34): from the block's current list position walks forward over available items (g_mlAvailability 0x284e6660\[path*19+cat\], item+0x28), skipping Looper (cat 0x12) when core.looperBlock is set; ... |
| `0x28149580` | core_nextModel | H | (handle, position, out 0x34, mode): core lock, coreExt_findNextModel with the block's entry. Caller app_28091f38 (inspector model knob) |
| `0x28149618` | core_firstModel | H | (handle, position, out 0x34): same with an empty entry = first available model. Caller app_28091f38 |
| `0x281496d4` | coreExt_findNextSubcategoryModel | H | first available model of the next subcategory / category after the block's current one |
| `0x28149acc` | core_nextSubcategoryModel | H | (handle, position, out 0x34): core lock + 0x281496d4. Caller app_280925e8 (inspector) |
| `0x28149b64` | coreExt_findPrevModel | H | backwards counterpart of 0x28149174 (only for kind 1 = fx element) |
| `0x28149e30` | core_prevModel | H | (handle, position, out 0x34, mode): core lock + 0x28149b64. Caller app_28091f38 |
| `0x28149ec4` | coreExt_findPrevSubcategoryModel | H | previous subcategory's model (counterpart of 0x281496d4) |
| `0x2814a1a0` | core_prevSubcategoryModel | H | (handle, position, out 0x34): core lock + 0x28149ec4. Caller app_280925e8 |
| `0x2814a238` | coreExt_toggleTempoSync | H | (core, element, paramRef, outRef, outVal): finds the parameter's TempoSync companion (0x28124218), writes its logical NOT with appDsp_setParamLocked |
| `0x2814a3dc` | core_toggleTempoSync | H | (handle, position, paramRef): core lock, 0x2814a238, notifies; called at 0x280b0d92 (block inspector knob press) and 0x280bb2e2 (parameter edit overlay) |
| `0x2814a4a8` | coreExt_isPedalParam | H | (core, element, paramRef, out bool): 1 when the parameter's name symbol is 0xCA "Pedal" or 0xF "Position" (wah / volume pedal params) |
| `0x2814a574` | core_isPedalParam | H | (handle, position, paramRef, out bool): core lock + 0x2814a4a8; caller 0x280a9aa8 (EXP auto-assign) |
| `0x2814a664` | coreExt_getParamInfo | H | (core, element, paramRef, outPacked, fmtBuf, fmtLen, redirect): optional sync redirect (0x2814714c), appDsp_getParam (cached value), pack it, coreExt_fillParamInfo into paramRef+0xC |
| `0x2814a770` | core_getBlockParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen, redirect, remap): decode, remap 0x2813e510, core lock, 0x2814a664 |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit, fsStomp, ctrl assign, MIDI) |
| `0x2814a8ac` | coreExt_formatValue | H | (core, element, paramRef, packedValue, buf, len): formats a given value of a parameter as display text (0x28122d38: units Hz/kHz/ms/sec/degrees, Off) without setting it |
| `0x2814a9a4` | core_formatParamValue | H | (handle, position, paramRef, packedValue, buf, len): core lock + 0x2814a8ac; caller 0x2807ccc4 (controller assign view) |
| `0x2814aa58` | coreExt_resetParamToDefault | H | (core, element, paramRef, outPacked): default from the parameter record (0x28122308) or, for a block's Mic (0x805), the harness default (0x2811f244); appDsp_setParamLocked(...,1); re-sends the cab IR when a cab mic param changed and core+0x429C == 0; ... |
| `0x2814aca8` | core_resetParamToDefault | H | (handle, position, paramRef): core lock, 0x2814aa58, notifies; called at 0x280b143e (block inspector knob press and release) |
| `0x2814b238` | coreExt_stepGivenValue | H | (core, element, paramRef, delta, inout packed, accel): steps a caller-supplied value within the parameter's range (setting_step), does not set the DSP |
| `0x2814b360` | core_stepGivenValue | H | steps a caller-held value (Controller Assign min/max) and posts 0x1406 with it when it differs from the live value |
| `0x2814b464` | core_loadModelDefault | H | (0x34 desc, out entry record): user default record for the model (dual: readUserDefault(idA, idB), else 0x28126f0c(idA)) |
| `0x2814b488` | core_saveModelDefault | H | (0x34 desc, entry record): writeUserDefault (dual) or 0x28126f88, then hdi_PresetManagement_28104bd4(idA, idB, dual) persists it; no static callers |
| `0x2814b4d0` | core_clearModelDefault | H | (0x34 desc): 0x281271f0 / 0x28127180, then hdi_PresetManagement_28104c0c; no static callers |
| `0x28185241` | g_navViewIndex | H | current navigation view index (0 = home), byte +1 of 0x28185240; tested by the BYPASS-hold Global EQ toggle |
| `0x2818ac18` | g_lastBankSent | H | Last bank LSB (setlist) sent at load done |
| `0x281e8f58` | g_presetManager | H | preset-manager object: +0 its own mutex, +0x1d0 the setlist entries (0x281e9128), +0x13d0 the order map, +0x54f4 the preset mutex |
| `0x281ee478` | g_presetReloadCb | H | preset manager + 0x5520: written once by presets_initStores (0x2810525e); no read found |
| `0x284c945c` | helixCore_libRefCount | H | libInit reference count |
| `0x284c9460` | helixCore_registryMutex | H | mutex used by libInit / create / muteAll; byte +8 = library state (0 none, 1 starting, 2 ready); every API entry returns -0x2c unless it is 2 |
| `0x284ca254` | flow0_rootMuteCount | H | DSP 0 root-mute nesting on this image (*(*0x282c69b0)+0xA8C); DSP 1 at 0x284d5678; 0 idle |
| `0x284e0350` | coreApplyOrder | H | 20 positions in preset-apply order: 0, 9, 11..18, 10, 19, 1..8 (input A, output A, row-B blocks, split, join, row-A blocks); read from the unit SDRAM dump |
| `0x284e03c0` | core_object | H | the single HelixCore object (0x5398 bytes), pointer at 0x284e5758; created by 0x2813c494 |
| `0x284e66f8` | g_coreHandle | H | u32 core handle (instance id, 0 on the unit) returned by current_preset() |
