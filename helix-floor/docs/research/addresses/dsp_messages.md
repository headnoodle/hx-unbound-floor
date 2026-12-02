# Address index: ARM -> DSP messages and the flow layer

Every **high-confidence** address found for this part of firmware 3.80.0 ([dsp_messages.md](../dsp_messages.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100059e0` | dsp_bootBoth | H | boots both SHARCs from two LDR streams; veneer 28156718 |
| `0x1000ca1c` | dspSlot_createMembers | H | Walks the model's group records; skips a one-option group whose default model has flag m\[4\] != 0; collects (group index, member index, default model) and binds them 12 at a time (0x10010430, type 0x04) |
| `0x1000caf8` | dspSlot_instantiate | H | also ctx+0xA4A4 += 1 per class load (load counter; never read) |
| `0x1000cc74` | dspMgr_rxThread | H | token replies also go to listener nodes {token, cb, arg, oneShot, next} at ctx+0x24C (one-shot ones unlinked and freed to the pool ctx+0x228); stock code never adds one |
| `0x1000ce28` | dspMgr_setParamDirect | H | type 0x05 via slot client vtable +0x18 |
| `0x1000ceec` | dspMgr_setCork | H | dspCtx_setCork on both contexts (0x28156d28, 0x281611d0); veneer 28156c88; used by appDsp_bulkUpdate 28125fa4 |
| `0x1000cf10` | dspMgr_isBatching | H | batch depth 0x28171f84 > 0 |
| `0x1000cf24` | dspMgr_batchBegin | H | ++batch depth |
| `0x1000cf34` | dspMgr_batchEnd | H | depth-1; at 0 takes the DSP-manager mutex 0x28156D20 and sends the queued 0x28 batch per DSP (counts at 0x28171F78 DSP0 / 0x28171F7C DSP1), then flushes |
| `0x1000cfe8` | dspSlot_findChild | H | child slot by symbol; not a Ghidra function; wrapper 28116718 |
| `0x1000d070` | dspSlot_getGroupRecord | H | returns the slot's Entry 4 group record (node+0xc index) |
| `0x1000d0a0` | dspSlot_getParamCount | H | model(node+0x10).m\[7\] |
| `0x1000d0f4` | dspSlot_getParamInfo | H | Entry 4 param record by index; wrapper 28116734 |
| `0x1000d14c` | dspSlot_getOutputCount | H | model(node+0x10).m\[8\] |
| `0x1000d1a0` | dspSlot_getOutputInfo | H | dspMeta_getOutputRecord(model(node+0x10), i) |
| `0x1000d1f8` | dspSlot_findClassOption | H | index of the group option whose model word 2 == symbol; -0x15 if absent |
| `0x1000d31c` | dspSlot_getClassSymbol | H | model(node+0x10) word 2 |
| `0x1000d494` | dspSlot_findParam | H | param handle by name symbol; wrapper 28116768 |
| `0x1000d5a0` | dspMeta_findStringMeta | H | meta list {count<=0x24, off}: first entry with key==sym and type 7 -> {tag 7, value} |
| `0x1000d618` | dspMeta_findStringMeta2 | H | byte-for-byte same logic as 1000d5a0 (different assert line) |
| `0x1000d6c8` | dspMetaSym_getString | H | String by symbol: record at sym*12+8 {offset, CRC, length}; refuses a too-small buffer (-42) |
| `0x1000d6e4` | dspSlot_subscribe | H | find output record then 1000fc08 (type 0x0e); wrapper 281167e8; not a Ghidra function |
| `0x1000d788` | dspSlot_unsubscribeOne | H | tail-jump (b.w) to 1000fc7c: unlink one subscription node from its slot list under the ctx lock; sends NOTHING to the DSP |
| `0x1000d78c` | dspSlot_loadClass | H | group(node+0xc) option i -> model -> instantiate |
| `0x1000d81c` | dspMgr_preloadClass | H | cache a model class on one DSP without a slot: lookup, on miss upload (0x100114e4); wrapper 0x281167a4 |
| `0x1000d904` | dspSlot_bindPosition | H | (dst position slot, src slot) must share a parent; sends 0x23 {parentId, src group w4, dst group w4} w1=-2; DSP binds the position member to the src object |
| `0x1000d9c8` | dspMgr_loadRootClass | H | Boot calls (0,0) and (1,1) (0x281158d8 / 0x281158e6): model 0 / 1 (HD2_AppDSP0 / 1) instantiated into the root slot |
| `0x1000da38` | dspMgr_setParam | H | queue {slot,param,value} when batching (0x360/DSP) else direct; tag 6 forces flush+direct; wrapper 281167bc |
| `0x1000dc08` | dspMgr_setParams | H | {slot, param, value} items: outside a batch corked direct 0x05 sends; in a batch appended per DSP (0x2816ce78) under 0x28156d20; tag-6 values sent alone |
| `0x1000defc` | dspMgr_getParamSync | H | token=allocToken; prepareWait(value*); client vt+0x20 = type 0x08 {slot,param} w1=token; tail-calls waitReply |
| `0x1000dfa0` | dspMgr_sendCmd | H | (dsp<=1 else -4, sub, tagged value): payload = value inline, or by pointer for tags 4/6; length 4 (tags 1,2,3,5,7,8,9), strlen+1 (4), (buf\[0\]+1)*4 (6), else 0; client vt+0x4C (type 0x21), then kick |
| `0x1000e034` | dspMgr_handshake | H | token, prepareWait(null), type 0x22 {0} w1=token, waitReply; DSP answers 3 words which the ARM discards |
| `0x1000e0c0` | dspMgr_loadRootGraph | H | also ctx+0xA4A4 += 1 |
| `0x1000e1ac` | dspMgr_getRootSlot | H | ctx+0x250; wrapper 28116710 |
| `0x1000e1c8` | dspMgr_connectDsp | H | dsp 0 -> link 0x110, dsp 1 -> 0x210, ctx client = 0x28156D38 + dsp*0xA4A8; flags 0, so the DSP links have no timeouts |
| `0x1000e200` | dspMgr_init | H | dspRes_init (Entry 5), both contexts, rx tasks prio 0x41; veneer 28156a48 |
| `0x1000e298` | dspMgr_startRx | H | bring-up after link attach (0x28115890): task_start(rx task DSP0) + dspResCache_reset(DSP0 cache), same for DSP1; task handles at 0x1000e31c\[2\] (init -1) |
| `0x1000e324` | dspCtl_setCork | H | client vt+0x54: if client+8 callback set, tail-call it (cb 1000f238 -> port tx enable = !arg) |
| `0x1000e394` | dspCtl_receive | H | vtable +0x38: read {w0, nwords} + payload |
| `0x1000e480` | dspCtl_sendStream | H | generic header + stream payload in 0x200 chunks |
| `0x1000e5a4` | dspCtl_msg11 | H | vtable +0x5c type 0x11 {3 words}+stream (resource upload) |
| `0x1000e5cc` | dspCtl_msg03 | H | vtable +0x08 type 0x03 {slot}+stream (load class blob) |
| `0x1000e5ec` | dspCtl_msg18 | H | vtable +0x04 type 0x18 {dsp+1, rootSlot}+stream (root graph) |
| `0x1000e610` | dspCtl_msg01 | H | vtable +0x00 type 0x01 {a}+stream (unused) |
| `0x1000e630` | dspCtl_msg10 | H | vtable +0x58 type 0x10 no payload, word1=arg (resource free); not a Ghidra function |
| `0x1000e674` | dspCtl_msg20 | H | vtable +0x50 type 0x20 (unused) |
| `0x1000e6e8` | dspCtl_msg22 | H | vtable +0x3c type 0x22 {0}, word1=token |
| `0x1000e75c` | dspCtl_msg0F | H | vtable +0x34 type 0x0f {slot} (clear subscriptions) |
| `0x1000e7d4` | dspCtl_msg0D | H | vtable +0x48 type 0x0d (unused) |
| `0x1000e848` | dspCtl_msg02 | H | vtable +0x0c type 0x02 (unused) |
| `0x1000e8c0` | dspCtl_msg0B | H | vtable +0x40 type 0x0b, word1=token (unused) |
| `0x1000e934` | dspCtl_msg08 | H | vtable +0x20 type 0x08 {slot,param}, word1=token (get param) |
| `0x1000e9a8` | dspCtl_msg0A | H | vtable +0x2c type 0x0a, word1=token (unused) |
| `0x1000ea1c` | dspCtl_msg0E | H | vtable +0x30 type 0x0e {slot,output,key} (subscribe) |
| `0x1000ea94` | dspCtl_msg04 | H | vtable +0x14 type 0x04 {a,b,c}, word1=n |
| `0x1000eb0c` | dspCtl_msg07 | H | vtable +0x24 type 0x07 (unused) |
| `0x1000eb84` | dspCtl_msg23 | H | vtable +0x10 type 0x23 {parent,childB,childA} (route) |
| `0x1000ebfc` | dspCtl_msg12 | H | vtable +0x60 type 0x12 (resource cache) |
| `0x1000ec78` | dspCtl_msg13 | H | vtable +0x68 type 0x13 {slot,3 words} (instantiate from cache) |
| `0x1000ecf4` | dspCtl_msg27 | H | vtable +0x64 type 0x27 {6 words} (resource cache) |
| `0x1000ed78` | dspCtl_msg28 | H | vtable +0x6c type 0x28 {n, n x 12-byte param entries} |
| `0x1000ee20` | dspCtl_msg21 | H | vtable +0x4c type 0x21 {sub}+data |
| `0x1000eec4` | dspCtl_msg09 | H | vtable +0x28 type 0x09 (unused) |
| `0x1000ef68` | dspCtl_msg06 | H | vtable +0x1c type 0x06 (unused) |
| `0x1000f00c` | dspCtl_msg0C | H | vtable +0x44 type 0x0c (unused) |
| `0x1000f0b0` | dspCtl_msg05 | H | vtable +0x18 type 0x05 {slot,param}+value (set param) |
| `0x1000f154` | dspCtl_init | H | client {vtable 0x1000f1c8, port 0, callback}; set by dspCtlPort_init 1000f280 with cb 0x1000f239 |
| `0x1000f1c8` | dspCtl_vtable | H | data: 28-entry vtable |
| `0x1000f238` | dspCtl_corkCallback | H | r1=(arg==0); MsgStreamPort_2810bca0(client+0xc, r1) |
| `0x1000f280` | dsp_link_ctx_claim | H | DSP control client port = client+0xC (= ctx+0x1C): msgStreamPort_init with a 0x100-byte rx ring and a 0x400-byte tx ring, bind, send-enable on |
| `0x1000f318` | dspCtl_connect | H | (client, link, flags, ...): flags bit 0 set -> heartbeat timeouts 4000/1000 ms, clear -> none (-1); then 10011820 and attach 1000f168 |
| `0x1000fc08` | dspSlot_addSubscription | H | link into slot+0x18 list, send type 0x0e |
| `0x1000fc7c` | dspSlot_removeSubscription | H | body of 1000d788: walks slot+0x18 list, unlinks node; head case clears the list |
| `0x1000fcb8` | dspSlot_clearSubscriptions | H | if slot+0x18 list non-empty send 0x0F {slotId}; list=0 |
| `0x1000fcd4` | dspSlot_dispatchNotify | H | runs every matching subscription callback inline in the receive task (copies the value by tag first) |
| `0x1000fd5c` | dspSlot_findByKey | H | recursive search key = id / gen<<16 |
| `0x100102fc` | dspSlot_loadBlob | H | free all child nodes (0x0F for subscribed ones), 0x0F on the slot if subscribed, cork, type 0x03 {slot}+blob (w1=-2), uncork |
| `0x100103a4` | dspSlot_loadFromCache | H | same child teardown, then type 0x13 {slot,key,offset,size} w1=-2 |
| `0x10010430` | dspSlot_createChildren | H | per member: take a node from the 0x200 pool, node{ctx,id,parent,group,model,...}; type 0x04 {parentId, memberIdx(group w4), newId} w1=-2 |
| `0x100105a4` | dspCtx_init | H | sets node ids 0..0x1ff, free list at ctx+0x5480, cork 0, cache init at ctx+0x5484 |
| `0x1001068c` | dspCtx_setCork | H | Port cork: client vt+0x54(on) -> callback 0x1000f238 -> 0x2810bca0 clears / sets the send-enable bit; state stored at ctx+0xA4A0 |
| `0x100106b8` | dspCtx_isCorked | H | returns u8 ctx+0xa4a0 |
| `0x100106c4` | dspCtx_flush | H | port(ctx+0x1c) vt\[3\](port,0) = non-blocking flush (schedules tx task if data queued); called after every un-batched send unless corked |
| `0x100106d0` | dspCtx_allocToken | H | ctx+0x47c counter; skips 0,-1,-2 and tokens in use (listeners ctx+0x24c, waiters ctx+0x478) |
| `0x1001071c` | dspCtx_deliverReply | H | finds waiter by token; negative status logged; copies data by tag or into buffer; signals sem |
| `0x10010800` | dspCtx_prepareWait | H | waiter {result, token, tagged value*, buf, max, sem, ?, next} appended to ctx+0x478 |
| `0x10010884` | dspCtx_prepareWaitBuf | H | as 10010800 but raw output buffer+max (used by resource cache 0x10 query) |
| `0x10010910` | dspCtx_waitReply | H | uncorks+flushes the port, waits on the waiter sem, unlinks, returns status |
| `0x10010994` | dspCtx_cancelWait | H | unlink+free waiter (head-with-successor case leaves head linked: quirk) |
| `0x10010a04` | dspMeta_init | H | Reads Entry 4's 40-byte header; checks the magic 0x4023245e; keeps table offsets, counts, string offset, CRC and length at 0x28172990 |
| `0x10010ab0` | dspMeta_getStringTableOffset | H | str_off (must be 512-aligned, see 28114cac) |
| `0x10010abc` | dspMeta_getModel | H | 56-byte model record by index (index < model count); seek+read in the 1 MiB window |
| `0x10010b38` | dspMeta_findModelBySymbol | H | Linear search of all model records for word 2 == symbol; -0x15 if none |
| `0x10010c0c` | dspMeta_getGroupOfModel | H | Model's i-th group record: m\[9\] + i*32, i < m\[5\] |
| `0x10010c9c` | dspMeta_getGroupRecord | H | Group record by group index: group table + i*32, i < 183 |
| `0x10010d18` | dspMeta_getGroupOption | H | option i of a group record (count +0x14, list +0x18): a model index |
| `0x10010da8` | dspMeta_getParamRecord | H | Parameter record m\[11\] + i*32, i < m\[7\] |
| `0x10010e38` | dspMeta_getOutputRecord | H | Output record m\[12\] + i*28, i < m\[8\]: {0, meta off, name sym, type, output id, min, max} |
| `0x10010ecc` | dspMeta_readMetaList | H | Reads min(count, max) 12-byte {key, type, value} records of any {count, offset} record (model, parameter, group) |
| `0x10011070` | dspMetaSym_init | H | String stream: reads {count, length}; data base = count*12 + 8 |
| `0x10011118` | dspRes_init | H | Reads Entry 5's 6-word header; checks magic 0x28267e5e (else -14); keeps nblobs, directory and Blob 0 offsets at 0x281729b4 |
| `0x100111b4` | dspRes_getBlob | H | Blob i < nblobs: reads {length, offset} words from the directory, seeks the Entry 5 stream to offset*4, returns stream and length |
| `0x100112d8` | dspResCache_init | H | cache{+0 ctx, +4 capacity words, +8 max entries, +0xc.. 16-B entries {key,key,offset,sizeWords}, +0x400c sorted index, +0x500c count, +0x5010 valid, +0x5014 mutex} |
| `0x1001130c` | dspResCache_reset | H | under cache lock: if valid, type 0x12 for every entry; count=0; sync type 0x10 (token) -> reply {maxEntries, capacityWords}; cache+8=min(maxEntries,0x400), cache+4=capacity; valid=1 |
| `0x10011428` | dspResCache_lookupLocked | H | takes the cache mutex (left held) and bsearches key; status 0 invalid, 1 miss, 2 hit {key,offset,size} |
| `0x100114d8` | dspResCache_unlock | H | unlocks cache mutex (pairs with 10011428) |
| `0x100114e4` | dspResCache_upload | H | only an entry with the same key is freed (then later entries compacted with 0x27); never evicts other keys; full (count or words) -> not cached (caller sends 0x03) |
| `0x10086280` | os_tcbTable | H | 41 records of 0x30 bytes (slots 0..39, idle 40): +0 SP, +4 stack top, +8 base (guard 0xdeadbeef), +0xC wait object (-2 sleeping), +0x10 id, +0x14 flags (1 used, 2 ready, 4 exited), +0x18 / +0x1C prio, +0x20 entry, +0x24 wake tick, +0x28 user word, +0x2C next |
| `0x10088cb4` | os_taskCreate | H | (entry, prio, stack, size, arg) -> id; stack filled with 0xff; task NOT ready until os_taskStart; no free TCB of 40 -> cpsid i; bkpt (veneer 0x28156770) |
| `0x100891e8` | os_mutexLock | H | recursive {owner, count}, no timeout; from an interrupt returns -1; a busy mutex makes the caller wait (record +0xC = the mutex); no priority inheritance (veneer 0x28156758) |
| `0x1008929c` | os_mutexUnlock | H | count-1; at 0 hands it to the first waiter in run-list order (highest prio) with count 1 and PendSV; in an ISR no owner check (veneer 0x28156980) |
| `0x10089334` | os_semWait | H | count>0 -> count-1; else wait untimed; ISR -> -1; failed wake check -> cpsid i; bkpt (veneers 0x28156aa0, thunk 0x10089180 / 0x281567c0) |
| `0x10089390` | os_semPost | H | wakes the first (highest-prio) waiter without counting, else count+1 capped at max; ISR-safe (veneers 0x281568f0, thunk 0x10089184 / 0x281568a8) |
| `0x10089404` | os_condWait | H | (cond, mutex): caller must own mutex; saves its count, releases (hands to a waiter), waits untimed, retakes, restores count; ISR -> -1 (veneer 0x281567f8) |
| `0x28093f70` | appBgModelCache_isDone | H | returns done byte 0x2818f838 |
| `0x28093f9c` | appBgModelCache_start | H | from app_init: registers 0x28093f08 as a class-3 tick listener (object 0x2818f83c), index 0, done 0 |
| `0x28093fdc` | appBgModelCache_setPaused | H | byte 0x2818f839; set / cleared by editor 0x56 |
| `0x28095640` | gsStrings_autoImpedance | H | setting 0x7F value strings: 0 "First Block", 1 "First Enabled" (string fn in appGlobalParamStringsTrio.c) |
| `0x280e01d4` | modelInfo_get | H | Table 2 lookup (44-byte rows) |
| `0x28104584` | editBuffer_write | H | editor 0x15 body: events 0x1003 / 0x1103 / 0x1203 around 0x28106acc |
| `0x28106acc` | editBuffer_applyLocked | H | dsp_model_lock around 0x28106a24 |
| `0x2810a928` | msgStreamPort_write | H | port vt\[1\]: copies into the tx ring (port+0x50); when the ring is full it sets the push length, schedules the tx job and waits on port+0x10 with no timeout; port state != 3 -> -4 |
| `0x2810aa54` | msgStreamPort_read | H | port vt\[0\]: copies out of the rx ring (port+0x30); waits on port+0xC with no timeout while the stream is open and the ring is empty |
| `0x2810abd4` | msgStreamPort_txJob | H | TaskManager job: header {flags<<24 / seq<<8, ack}; DATA when queued, control flags from +0x1c3; reloads heartbeat countdown on each send |
| `0x2810b058` | msgStreamPort_flush | H | port vt\[3\]: arg 0 = schedule the tx job if data is queued (non-blocking); arg != 0 = also wait on port+0x10 until the tx ring is empty |
| `0x2810b24c` | msgStreamPort_rxHandler | H | port callback: event 4 = 200 ms tick (heartbeat countdown +0x1cc, rx timeout +0x1d8 -> state -0x1c); event 0 = packet (SYN/FIN/DATA/WIN/HB, seq must be +1) |
| `0x2810bca0` | msgStreamPort_setSendEnable | H | (port, on): on=0 clears +0x1C6 bit 1 (cork); on=1 sets it and schedules the tx job if data is queued |
| `0x2810be38` | msgStreamPort_vtable | H | {read 2810aa55, write 2810a929, 2810ab8d, flush 2810b059} |
| `0x2811414c` | fwUpdate_selectTable | H | select (cmd 5) accept reply body after {1}: maximum chunk 0x1000 words, count 4, {1,1,10000}, {2,1,10000}, {3,1,5000}, {4,2,1} (values the host keeps for cmds 6 / 7 / 9; key 4 unused by the hosts read) |
| `0x28114184` | fwUpdate_infoTable | H | info (cmd 3) reply body: partition count (written at run time), a map {1: 0, 2: 0, 3: 1} of {u32, u8} entries, an empty second map |
| `0x28114cac` | dspMetaSym_open | H | str_off must be a multiple of 512 (else -4, boot failure); opens the string stream at sector 0x890d + str_off/512 with a 32-sector window at 0x2981e5d4. |
| `0x28116710` | appDspIf_getRootSlot | H | -> 1000e1ac |
| `0x28116718` | appDspIf_findChild | H | -> 1000cfe8 |
| `0x28116734` | appDspIf_getParamInfo | H | -> 1000d0f4 |
| `0x28116768` | appDspIf_findParam | H | -> 1000d494 |
| `0x281167a4` | appDspIf_preloadClass | H | veneer 0x28156708 -> 0x1000d81c (drops the first argument) |
| `0x281167ac` | appDspIf_loadClass | H | -> 1000d78c |
| `0x281167b4` | appDspIf_bindPosition | H | veneer -> 1000d904 |
| `0x281167bc` | appDspIf_setParam | H | -> 1000da38 |
| `0x281167dc` | appDspIf_sendCommand | H | -> 1000dfa0 (type 0x21) |
| `0x281167e8` | appDspIf_subscribe | H | -> 1000d6e4 |
| `0x281167f4` | appDspIf_unsubscribeOne | H | veneer to 1000d788 (callers: HelixCoreMetering 2814c1a8..2814dcaa) |
| `0x28116804` | appDspIf_getSymbolString | H | -> 1000d6c8 |
| `0x2811681c` | appDspIf_stubZero | H | writes 0 |
| `0x2811684c` | appDspIf_getParamRecord | H | veneer 0x28156740 -> 0x10010da8 (drops the first argument) |
| `0x2811689c` | appDspFlow_bindRow | H | binds 8 routing children + disable params of one row |
| `0x28116af8` | appDspFlow_releaseBlock | H | flush port if not corked; unregister element (2811d4c4); for IR/cab-unit btypes 0x13-15,0x1f-21 load HD2_AppNullModelMono/Stereo into each model sub-slot (2811fe78); clear rec+0x24 bit0 |
| `0x28116ddc` | appDspFlow_deleteBlock | H | disable its position, reset tempo-sync fields, detach, releaseBlock |
| `0x28116eb8` | appDspFlow_attachToPosition | H | (flow,rec,row,pos): disable old position (disable*.n=1), bind new position via 0x23, enable it (disable*.n=0), rec+0x9f0=entry |
| `0x28117338` | appDspFlow_shiftRowRight | H | (appDsp, flow, srcRow, dstRow, srcLast, dstLast, n): moves n bound positions one place towards the row end |
| `0x281175f0` | appDspFlow_shiftRowLeftByOne | H | (appDsp, flow, srcRow, dstRow, n): positions 1..n of srcRow -> 0..n-1 of dstRow (disable, 0x23, enable) |
| `0x28117868` | appDspFlow_swapBlocks | H | disables both positions, binds them crosswise with 0x23, raises sub 0x0F, reloads both blocks (0x28116b64), lowers sub 0x0F, enables both |
| `0x28117b2c` | appDspFlow_allocFxRecord | H | btypes 0x10/0x11/0x12/0x21: first free of 13,14,15; all used -> first of 13,14,15 holding a small-capable btype (1..0xF, 0x13-0x15, 0x17, 0x18, 0x1F, 0x20) is moved to the first free record 0..n-1 (state copied, reloaded, re-bound) and taken; none -> 0. ... |
| `0x28118440` | appDspFlow_clearAll | H | (appDsp, flow, releaseLooper): remove every in-use record (0x28120464), the looper only if releaseLooper and it holds 0x16; 0x2811829c; sizes 0/8/0; flow+1 = 0 |
| `0x281188ec` | appDspFlow_insertBlock | H | (appDsp, flow, row, pos, desc, &rec): looper -> looper record, else allocator; loadBlock; occupied position -> release, -0x13; 0x23 bind, row entry, rec+0x24 bit 1, flags 7; disable*.n = 0; tempo-sync fields reset; 0x2811d474 |
| `0x28118dcc` | appDspFlow_setOutputSelect | H | (appDsp, flow, i, v <= 12): caches v at flow+0x2CD + i*0x150 and sends root outputSelect.i |
| `0x28118f2c` | appDspFlow_endPathB | H | ends path B: all path-A blocks onto upper (sizes 0/8/0), splitToLower / joinToLower = 0 if set, on DSP 1 also 0x28118eb8, state 0 |
| `0x28119378` | appDspFlow_removeFromPath | H | finds the record's row; deletes it (28116ddc); if it was the last block on the lower row also 28118f2c; looper type 0x16 special-cased (uncork/recork or batch end/begin) |
| `0x281195e4` | appDspFlow_setSplitToLower | H | caches flow+0x69C; sends root splitToLower only on a change |
| `0x28119618` | appDspFlow_setJoinToLower | H | caches flow+0x7F4; sends root joinToLower only on a change |
| `0x2811964c` | appDspFlow_firstBlockImpedance | H | (appDsp, flow, &idx): first non-empty row in the order pre, upper, lower, post (bound flag bit 2); scans that row only (pre/upper/post up to their sizes, lower 8); setting 0x7F 0 First Block = first record, 1 First Enabled = first record with +0x20 bit 0; ... |
| `0x28119af8` | appDspFlow_rootMute | H | nesting counter +0xA8C clamped at 0 on unmute; incremented before the send, so a failed send leaves it +1 |
| `0x28119bbc` | appDspFlow_rootMuteWait | H | same as 28119af8 plus 11 ms wait on first mute |
| `0x28119ca4` | appDspFlow_initDsp | H | builds the DspFlow struct (0xb424) for one DSP; n fx = param 5 |
| `0x2811a3f4` | appDspFlow_editJoin | H | join twin of 0x2811aa04: join ops 0/1 move the join one column, 2 restores it (4->3, 2->1), 3 removes it (1->2, 3->4) |
| `0x2811aa04` | appDspFlow_editSplit | H | op 0/1 split one column earlier/later; op 2 restore (3->1, 4->2; splitToLower 1, inputSelect.1 0); op 3 remove (pre merged into upper, splitToLower 0, inputSelect.1 = cached inputSelect.0; 0/1->3, 2->4); root-muted |
| `0x2811af58` | appDspFlow_moveBlock | H | (appDsp, pos{dsp,row,idx}, flow, rec, op): op 0/1 one column earlier/later (swap if occupied; spill pre<->upper<->post with size fix-ups, needs split/join per flow state), op 2 lower -> path A same column (<8 occupied; ... |
| `0x2811c808` | appDspFlow_countBlockTypes | H | +0xa90 cab units (0x13/0x1f/0x21 +1, 0x14/0x15/0x20 +2), +0xa94 legacy cabs (0xf +1, 0x10 +2, 0x12 +1), +0xa98 amps (0x11/0x12/0x21), +0xa9c loopers, +0xaa0 poly-pitch models, +0xaa4 sends, +0xaa8 returns, +0xab4 FX loops |
| `0x2811ce6c` | appDspFlow_sumCost | H | DSP cost total: 1500 + the +0x44 cost of every in-use record and the looper, stored at flow+0xA88 |
| `0x2811d024` | appDsp_muteRoot | H | one DSP's root mute (28119af8) plus 11 ms wait on a first mute; no-op when 28093018 is set |
| `0x2811d06c` | appDsp_muteAllRoots | H | (see the note) |
| `0x2811d4c4` | appDsp_unregisterElement | H | element table slot \[*rec\] = 0 if it points at rec |
| `0x2811d4ec` | appDsp_getElement | H | element table (76) |
| `0x2811d630` | appDsp_getFxElement | H | kind 1 only |
| `0x2811d67c` | appDsp_lock | H | non-recursive busy flag (*(appDsp+4)+0x1C, also checks +0x20) with an untimed condition wait; all 12 callers unlock on every path |
| `0x2811d7dc` | appDspFlow_recount | H |  |
| `0x2811d8d4` | appDsp_checkTypeLimits | H | replace-aware: amps<=2, legacy cab units<=2, cab units<=2 per DSP; looper <=1 over both DSPs; returns/FX loops exclusive I/O masks |
| `0x2811de44` | appDsp_checkCostFits | H | (appDsp, flow, replaced record or 0, desc, &fits): fits = flow+0xA88 + cost(desc) - replaced+0x44 <= 9000 (0x28135070); emulated 7884+1200 -> 0, 7884+35 -> 1 |
| `0x2811ee40` | appDsp_getParam | H | cached values |
| `0x2811f078` | appDsp_setElementEnabled | H | (appDsp, element, on): element +0x20 bit 0 = on; sends the DSP bypass parameter as !on |
| `0x2811f2cc` | appDsp_loadBlock | H | (added) fills the block-parameter list: node+0x60+0x1c*sel = count, entries 0x28 bytes at node+0x97c+0x28*(sel+i) {symbol, ?, value {tag,u32}, min, max, default}: Trails (symbol 0xffff3000, bool) for types 8..0xE, Mic (0x805, int 0..15) for 0xF, 0x10 (A and ... |
| `0x2811fe78` | appDsp_nullCabIrModels | H | uses record +0x24 bit 2 to pick the stereo null model 0x9AC instead of the mono 0xEA |
| `0x2811ff2c` | appDsp_replaceBlock | H | (appDsp, elem, desc, keep): type limits (replace-aware) but NO cost check, root mute, reload in place, amp list update (0x28125040 / 0x281250d4); emulated 9049 reached the reload |
| `0x28120464` | appDsp_removeBlockElement | H | element -> fx record; 281187bc, 28119378 (remove from path), dsp_state_refresh, 281250d4, Auto impedance 28124e24 |
| `0x28120564` | appDsp_removeBlockLocked | H | appDsp_lock, root mute of that DSP, 28120464, unmute, unlock, then the amp-list update 28125920 |
| `0x28120b24` | appDsp_setParam | H | (added) block-parameter branch (model flag 0): element kind 1 only (else -3); index < count; types 0xF/0x10/0x12 index 0 stores Mic and reloads the mic (0x2811e13c); ... |
| `0x28120ea4` | appDsp_setParamLocked | H |  |
| `0x28120fbc` | appDsp_applyBlockChange | H | (appDsp, req, withParams): kind 1 block: existing element at {dsp,row,pos} (0x28124d90) -> replace 0x2811ff2c (looper 0x281198e8), none -> add 0x28125c80; then params (0x2812088c) and bypass; ... |
| `0x281228b8` | param_displayTypeCode | H | parameter displayType symbol -> UI code (e.g. dynamicList 0x2C0 -> 0xC, 0x28 -> 1, 0x1F -> 2, 0xE3 -> 3) |
| `0x28124464` | appDsp_initStereoModelList | H | once: copies HD2_AppFxHarnessStereo's modelSlot (0x914) options (max 250) as {model index, name symbol} to 0x282c61d8, count 0x282c69ac; called from appDsp_init and 0x280931fc |
| `0x28124584` | appDsp_isStereoFxModel | H | symbol in the list at 0x282c61d8 -> 1 |
| `0x28124d90` | appDsp_findElementAt | H | (appDsp, {dsp,row}, pos) -> element index of the record at that row position or -1 (via 0x281188a8: rows 0 pre, 1 upper, 2 lower, 3 post) |
| `0x28124e24` | appDsp_updateAutoImpedance | H | only when global setting 0x1E == 0 and app_isBusy 0x28093018 is 0; 0x2811964c per DSP, DSP 0 first, stops at the first hit; applies a changed value under the root mute |
| `0x281252ac` | appDsp_init | H | 13 fx slots per DSP (mov.w sb,#0xd at 28125342) |
| `0x281259d8` | appDsp_getCostTotal | H | flow + dsp*0xB424 + 0xA88; dsp >= count -> -3 |
| `0x28125a2c` | appDsp_canPlace | H | (appDsp, dsp, replaced element or -1, desc, &ok): type limits, then 0x2811de44 with the replaced block's cost; caller found: 0x2813ec30 |
| `0x28125af4` | appDsp_sendTempoBracket | H | (appDsp, dsp, on): sub 0x10 {int on}; on = 1 is sent only when setting 0x41 reads 1; on = 0 always; under the appDsp lock |
| `0x28125b88` | appDsp_sendSub11 | H | sub 0x11 {int 0} under the appDsp lock |
| `0x28125be4` | appDsp_sendKillTails | H | Sub 0x0F per DSP, refcounted (flow+0x1687A), sent under the appDsp lock; always returns 0 |
| `0x28125c80` | appDsp_addBlock | H | (appDsp, req{dsp,row,pos}, desc, &elem): type limits (fail: -0x20 looper, else -0x13), cost check 0x2811de44 (fail -0x13), root mute 0x2811d024 + sub 0x0F, insertBlock 0x281188ec, dsp_state_refresh, amp-type list (btypes 0x11/0x12/0x21) append, sub 0x0F and ... |
| `0x28125ea8` | appDsp_sendSub12 | H | sub 0x12 {int (arg == 0)} under the appDsp lock |
| `0x28125f88` | appDsp_batchBegin | H |  |
| `0x28125f90` | appDsp_batchEnd | H |  |
| `0x28125fa4` | appDsp_bulkUpdate | H | begin's early returns after setHold(1) leave both ports corked, roots muted and sub 0x0F raised; the caller 280fdeb4 ignores begin's result and always runs end, which uncorks |
| `0x28134c84` | modelTab_sort | H | sorts Table 1 (0x2813520c, 0x337 rows {symbol, model, cost}) by symbol; called through 0x28134d84 from 0x28137b04; the cost getter 0x28134e30 relies on it |
| `0x28134e30` | modelTab_getCost | H | binary search |
| `0x28134ed0` | modelTab_getPresetId | H |  |
| `0x28134f88` | modelTab_symFromPresetId | H | 833 entries |
| `0x28134fb4` | modelTab_getBlockCost | H | 1 or 2 models |
| `0x28135070` | modelTab_costFits | H | <= 9000 |
| `0x28135080` | modelTab_getAutoImpedance | H | (model) -> Auto input impedance index 1..8 (8 = default) |
| `0x2813a960` | helixCore_getDspCost | H | (preset, dsp, &err): dsp_model_lock, 2813ceb0 -> 281259d8, unlock |
| `0x2813c554` | helixCore_getCore | H | *0x284e5758 |
| `0x2813c5e0` | coreInt_setGlobalSetting | H | (core, settingId, value5): id 14 Tempo Select -> +0x1268 (u8); 15 Global BPM -> +0x1269; 16 Preset BPM -> +0x126e; after any of the three sends DSP sub 0x84 with the selected BPM (+0x1269 when +0x1268!=0 else +0x126e) to DSP 0 and DSP 1; ... |
| `0x2813cee0` | helixCoreInt_getElementDesc | H | 0x50-byte descriptor of an element |
| `0x2813d3c4` | coreInt_setSplitParam | H | (core, dsp, query {.., paramIdx, kind}, value5): appDsp_setParamLocked on the split element, model 0 |
| `0x2813d548` | coreInt_setJoinParam | H | join twin of 0x2813d3c4 |
| `0x2813dfb8` | helixCore_decodePosition | H | position 0..0x27 -> {kind, index} |
| `0x2813e38c` | helixCore_encodePosition | H |  |
| `0x2813ebb4` | helixCoreInt_getElementIndex | H |  |
| `0x2813eff0` | coreInt_buildCabIr | H | (core, desc, modelSel, addr, muteRoots): reads the 4 cab params, synthesizes a 0x400-sample IR (0x281552dc) into core+0x3298 {n=0x400, samples}, sends it as a tag-6 (blob) value of the 5th param via appDsp_setParamLocked; ... |
| `0x2813f3f4` | helixCoreInt_setBlockParam | H | query sel -3 on a dual-block element (type 6) = second model's parameter; -2 = first model |
| `0x28144f50` | coreInt_applyPositionRecord | H | (core, elemRef, rec 0x122): applies one preset-format position record: type 8 none; 0/1 input/output source/dest (0x28141758 / 0x281418e0) + params; 2/3 split/join (0x28142b0c / 0x281426a8); 4/5 split/merge parts; ... |
| `0x281470a8` | helixCoreExt_preloadSweep | H | (core, index): preloads entry `index` of each of the three model tables (0x28134dc8 / 0x28134ddc / 0x28134d78) into every DSP; -0x29 once the index is past all three |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, sub 0x10 to DSP 0 then DSP 1 via appDsp_sendTempoBracket |
| `0x281481d0` | core_sendTapEvent | H | (handle): ready check, core lock, sub 0x11 to DSP 0 then DSP 1; caller tapTempo_onTap 0x280dd7c8 |
| `0x2814a620` | core_sendSub12BothDsps | H | (handle, v): sub 0x12 to DSP 0 then DSP 1, with no ready check and no core lock; caller the preset rebuild 0x28106fe8 (0 before, 1 after) |
| `0x2814bf28` | meterReturn_onValue | H | (see the note) |
| `0x2814f3b0` | appGlobal_setInputImpedance | H | 0 Auto (recompute), 1..8 -> ui_setOutput(0x39, 8-v); names Auto/10k/22k/32k/70k/90k/136k/230k/1M at 0x28099c.. |
| `0x28171f84` | dspMgr_batchDepth | H | dspMgr batch nesting (0 idle); stays 1 after a missed bulk end |
| `0x284e5758` | helixCore_ptr | H | holds the HelixCore core pointer; 0x284e03c0 on this image |
