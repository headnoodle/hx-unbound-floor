# Address index: DSP side (Entry 2)

Every **high-confidence** address found for this part of firmware 3.80.0 ([dsp_core.md](../dsp_core.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x28116130` | partitionRecord_E4 | H | Entry 4's partition record {0x890c, 0x890d, 0x800} |
| `0x2811613c` | partitionRecord_E5 | H | Entry 5's partition record {0x910f, 0x9110, 0x7bf8} |
| `sw:00124204` | fault_stop | H | Interrupts off (MODE1 IRPTEN clear), DM 0xC3B9A = R15 (every caller loads R15 = its PC), zero DM 0xC74E0 (0x4E0), {0xDEADBEEF, R15} at DM 0xC62E2 and 0xC63E2, hang |
| `sw:00125fc8` | dai_isr | H | Reads IOP 0x2488: bit 26 -> sw:12608e, bit 2 -> sw:12616f (pulse bit 7 of IOP 0x24A8), bit 1 -> post DM 0xC7395 |
| `sw:0012608e` | dit_userbits_isr | H | Per DIT block (DAI interrupt sw:00125fc8, status bit 26): 6 words ring A -> IOP 0x24E0..0x24E5, 6 words B -> 0x24E8..0x24ED (0 when DM 0xC736C = 0 or ring empty), 0x24EF = 1; wakes writers |
| `sw:0012613f` | dit_userFeedOn | H | DM 0xC736C = 1 (user-bit feed on); sw:00126157 sets it 0 |
| `sw:0012632e` | graph_render | H | Saves the caller's whole register file (sw:1254EB/1255E1), walks the root member table's active render list (+7 base, +8 count) via sw:126373, restores |
| `sw:00126373` | render_list_run | H | DO loop over render-entry pointers (I7 circular, L7 = count): I15=E\[3\], I0=E\[4\], I8=E\[5\], I1=E\[6\], I2=E\[7\], I3=E; CALL (M15,I15) with M15=0 |
| `sw:001263a0` | render_composite (0x8CBE0) | H | Process routine of every composite: pushes loop state and its I1/I2 on the PM stack at DM 0xE387F, runs the child's active list, pops |
| `sw:00126418` | port_in_copy (0x8CC08) | H | In-port member (flag bit2): copies 16 x I8 words from the parent's input (stacked I1) to the member's output I2 |
| `sw:0012645d` | port_out_copy (0x8CC1F) | H | Out-port member (flag bit3): copies 16 x I0 words from the member's input I1 to the parent's output (stacked I2) |
| `sw:001264a2` | wire_copy (0x8CC36) | H | Wire member (flag bit0): copies 16 x I0 words I1 -> I2 |
| `sw:001264e1` | zero_outputs (0x8CC4B) | H | Silence member (flag bit1) and type-0x23 transition: zero-fills 16 x I8 words at I2 (I8 = n_out) |
| `sw:001265b0` | c_process_enter | H | ISA veneer prologue for C process routines: R4=I1 (in), R8=I2 (out), R12=DM(2,I3) (object); saves I7/B7/L7/M15 to DM 0xE3880..0xE3883; C stack DM 0xE3884..0xE3923 |
| `sw:001265dd` | c_process_leave | H | Restores L7/B7/I7/M15 saved by c_process_enter |
| `sw:001267ae` | fdiv | H | Float divide R0 / R1 (RECIPS + Newton steps) |
| `sw:00128a3a` | prim80_process | H | Mono ISA kernel of 0x80 (0x8D8BE): 16 x {DM(I1,1) -> DM(I2,1)}, state DM(0,I0), PM(0,I8) |
| `sw:0012a04e` | prim822_process | H | 0x822's ISA kernel (process 0x8E01A); uses DM 0xE3FC8 / 0xE3FD4 as scratch |
| `sw:0012c088` | prim9c51_process | H | Process routine of primitive 0x9C51 (registry 0x2005C8): C veneer -> sw:0017BFB7 -> channel loop sw:0013B65C |
| `sw:0012c3a9` | sem_pend | H | Kernel: block until count > 0, then count--. No time argument. |
| `sw:0012c40c` | sem_post | H | Count + 1 (capped), wakes waiters, raises the reschedule interrupt when the woken priority >= the running one |
| `sw:0012c469` | sched_pick_next | H | Walks ready list DM 0xE4159, returns the TCB with the largest priority word (first queued among equals) |
| `sw:0012c502` | sched_ready_insert | H | Moves a TCB node to the tail of a list |
| `sw:0012c5ec` | thread_init | H | Fills TCB words 2..0xB and the initial PM/DM stack frame for a new thread |
| `sw:0012c679` | thread_create | H | (tcb, entry, prio, arg on stack): tcb\[0\] = prio, tcb\[8\] = entry, tcb\[1\] = arg, then sw:12C5EC sets up the 12-word TCB and stack |
| `sw:0013b65c` | prim9c51_dsp | H | Channel loop c = 0..inst\[2\]-1 over in + c*inst\[0\] and out + c*inst\[0\] (channel k at +16k); init sets 16 and 2 (M) |
| `sw:0017461e` | dsp_main | H | Start-up calls (app init 60B846; last, sw:124405 clears FLAGS bit 6, a flag pin), then the background idle-measurement loop at sw:17470C |
| `sw:001755b4` | link12_thread | H | Port 0x12 loop: header type 1..5 via DM 0xC64EF: 1 AES3 96 kHz + link feed on, 2 S/PDIF consumer, 3 AES3 professional, 4 rate code, 5 link data into ring DM 0xC7381; mode word DM 0xC64EE |
| `sw:0017579e` | timer_tick_cb | H | Posts DM 0xC65EE |
| `sw:001757ae` | timer_tick_thread | H | Prio 0x56: pend DM 0xC65EE, advance timer list DM 0xC65F3 by 100, run due timers |
| `sw:00175861` | variax_status_cb | H | On a change of sw:608a76 stores it in DM 0xC6710 and sends {0x01000001, status} |
| `sw:00175941` | cond_wait | H | waiters++, unmask, sem pend, re-mask. No timeout. |
| `sw:0017596e` | cond_broadcast | H | Posts the semaphore once per waiter. |
| `sw:00175ba9` | ring_reset | H | Zeroes rd, wr and the four counters. |
| `sw:00175bbc` | ring_free | H | size - (wrCount - relCount). |
| `sw:00175bcc` | ring_pending | H | commitCount - rdCount (written, not yet taken). |
| `sw:00175bd9` | ring_init | H | {buf, size, 0...}. |
| `sw:00175bf0` | ring_read | H | Copy out up to pending words; advances rd, rdCount, relCount. |
| `sw:00175c66` | ring_skip | H | Like ring_read without copying. |
| `sw:00175c92` | ring_write | H | Copy in up to free words; advances wr, wrCount, commitCount. |
| `sw:00175d31` | ring_tx_segments | H | Up to 2 contiguous segments of pending data for zero-copy send. |
| `sw:00176526` | msp_tx_job | H | Sends min(pending, request +0x72, window (+0x71 - +0x70)/4, max segment) words zero-copy via a free descriptor; header {flags<<24 / seq<<8, own limit +0x6F}; +0x70 += 4 x words. Window 0 -> no data. |
| `sw:001767a7` | msp_link_event | H | Lower-link event: 0 = packet (SYN in state 0: timeouts only if flag bit 5 / header bit 29, else -1; stores ARM limit +0x71, max segment +0x74, seq; data into rx ring; ... |
| `sw:00176bb9` | msp_tx_done | H | Descriptor completion: back to free list, tx ring relCount += words (frees space), wakes obj+1 waiters; negative status -> error state. |
| `sw:00176c88` | msp_read | H | vtbl\[0\]: waits on obj+1 while the rx ring is empty and state is 3; copies or skips; adds 4 x words read to obj+0x6F and queues the tx job to send the window update. |
| `sw:00176db5` | msp_skip | H | vtbl\[2\]: discard n received words (read with no destination); -43 on bad args. |
| `sw:00176dd5` | msp_write | H | vtbl\[1\]: while words remain: state != 3 -> -4; tx ring free 0 -> queue tx job, wait on obj+1 (no timeout); else copy. Returns n. Blocks the caller for as long as the ring stays full. |
| `sw:00176ef4` | msp_flush | H | vtbl\[3\]: arg 0: queue the tx job if data is pending, no wait (used by host loop and notify). Arg != 0: wait until nothing is pending. |
| `sw:00176fe8` | defq_drain_callbacks | H | Under the queue mutex pops each deferred item and calls only its own callback; used before graph loads and rebuilds |
| `sw:001770cf` | defq_push | H | Adds a deferred record with interrupts masked only (no mutex); returns -9 when full. Producers never wait. |
| `sw:0017719d` | defq_dispatch | H | Drains the deferred queue (9-word records) under the queue mutex and listener mutex DM 0xC7356; calls the record callback and every listener on {e0,e1,e2}. |
| `sw:00177607` | dir_status_thread | H | Prio 0x32: pend DM 0xC7395, call the DM 0xC737B callbacks in table DM 0xE205E |
| `sw:0017763d` | ring_write_from_link | H | (ring, link, n): reads n words from the link into the ring, waiting while it is full |
| `sw:00177ccd` | dsp_evt_tempoBracket | H | listener for {4,0,2}: DM 0xC74A1 = (value != 0) |
| `sw:00177ced` | dsp_evt_killFlag | H | Listener for {4,0,3}: DM 0xC74A0 = (value != 0); nothing posts {4,0,3} on stock |
| `sw:00177d05` | get_flag_c74a0 | H | Returns DM 0xC74A0 (type 0x21 sub 0x0F flag) |
| `sw:00177d1d` | audio_dma_cb | H | Posts semaphore DM 0xC74D4 (sem_post sw:12C40C); registered twice in sw:60B27E |
| `sw:00177d2d` | audio_frame_loop | H | Pend DM 0xC74D4, lock DM 0x9DA73; variant by DM 0xC7360; graph_render only when DM 0xC74C4 and DM 0xC74A2 are non-zero; counts blocks in DM 0xC7EA1/2 |
| `sw:00177f42` | msg_read_payload | H | (stream, len, hdrbuf, nhdr, tailbuf, maxtail): reads nhdr words into hdrbuf and the remaining len-nhdr words into tailbuf; error -42 if len > nhdr+maxtail (rest discarded), -41 on short read |
| `sw:00177fdb` | notify_output_cb | H | Listener callback: lock 0xC7FE3; drop if tx ring free < n+4; else write {DM 0xC7EB2, n+2, key, outputId} + n values, flush(0); short write -> fault stop 124204. |
| `sw:001780a8` | host_msg_loop | H | Host thread (prio 0x55): accept, hello 0x7D65EAE5, then per message: header, handler, reply {w1, status, data} under DM 0xC7FE3, flush |
| `sw:001781f3` | msg01_load_graph | H | {slot} + graph stream: graph load with sel 0 (Blob 0's default top composite, both roots); slot_obj\[slot\] = root, ready |
| `sw:0017825f` | msg02_reinstantiate_slot | H | {slot, x}: ready = 0; api_reinstantiate; ready = 1. slot_obj is not rewritten (the root always sits at DM 0x297318) |
| `sw:001782de` | msg03_apply_class_blob | H | {slot} + blob into DM 0xED9000, applied to the existing slot object by sw:17BB1A; ready cleared during the load |
| `sw:0017835c` | msg04_bind_member_slot | H | {parent slot, member index (1-based), new slot}: slot_obj\[new slot\] = that member's object, ready; nothing is created |
| `sw:001783ed` | msg05_set_param | H | {slot, param} + value (up to 0x40 words inline, else via DM 0x12E6CFC): class setter sw:17A762, or sw:179CB1 for a classless object |
| `sw:00178468` | msg06_set_param_direct | H | {slot, id} + up to 0x40 words -> sw:179CB1 (no class setter): primitive set hook, or set / clear composite condition bit id and rebuild |
| `sw:00178544` | msg08_get_param | H | {slot, param}: slot must be ready; api_get_param -> class getter 17A8F6 writes <=0x40 words; reply {token, n, words} |
| `sw:0017878b` | msg0e_subscribe | H | {slot, output id, key}: adds a listener with callback sw:177FDB and the ARM's key; reply {w1, 1, handle} |
| `sw:00178807` | msg0f_unsubscribe_all | H | {slot}: slot must be ready; listener_remove_cb(obj, 0x177FDB) removes every host subscription of that object |
| `sw:00178867` | msg10_cache_info | H | No payload; replies {token, 2, -1 (M15), 0x400000} = the resource cache size in words. Nothing is freed on the DSP |
| `sw:00178875` | msg11_cache_upload | H | {id, offset, count} + count words -> DM 0xEE64FC+offset; needs offset+count <= 0x400000 and count == payload length (else payload discarded, -46); id is not used by the DSP |
| `sw:001788ef` | msg12_ack3 | H | Reads 3 words and replies status 0; no DSP-side action |
| `sw:00178912` | msg13_apply_class_from_cache | H | {slot, x, offset, count}: count <= 0xD4FB, offset+count <= 0x400000; ready=0; memcpy cache+offset -> 0xED9000, then the same api_apply_class_blob as 0x03; ready=1 |
| `sw:001789bd` | msg18_load_root_graph | H | {sel, slot} + stream into DM 0x21CD06 -> sw:17B3FE: heaps reset, Blob 0 parsed, root built (sel n: composite n-1; sel 0: default top composite) |
| `sw:00178a36` | msg19_load_description | H | {slot} + graph stream: mem_init and parse only, no root build |
| `sw:00178aa1` | msg20_query | H | {id}: 1 a constant, 2 100 - float DM 0xC3B9B (load %), 3 48000, 11 DM 0xC4882, 12 deferred-queue capacity and peak (peak cleared), 13 a string; 4..10 -3 |
| `sw:00178adb` | msg21_subcmd | H | {sub} + value (0xF0 uses a 0x1000-word buffer): subs 0x0F..0x12 via DM 0xC7EEB (index sub-0x0F), 0x80..0x84 via DM 0xC7EEF, 0xF0 IR load, 0xF1 IR clear, others -3 |
| `sw:00178ba3` | msg22_ping | H | {x}: reply {token, 3, DM 0xC7EA1, (word not written), x}. DM 0xC7EA1 is the audio block counter incremented by the frame loop (carry into 0xC7EA2) |
| `sw:00178bd2` | msg23_route_member | H | {parent slot, a, b}: if b is an empty class-0 member with a's in / out counts, b's entry runs a's object with b's buffers |
| `sw:00178c48` | msg27_cache_move | H | {?, srcOff, srcLen, ?, dstOff, dstLen}: memmove of min(srcLen,dstLen) words inside the cache (0xEE64FC), both ranges must end <= 0x400000; overlap-safe |
| `sw:00178cc7` | msg28_set_param_batch | H | {n} + n x {slot, param, value}: under the API lock each ready slot goes to the 0x05 setter (1-word value); replies n |
| `sw:00178e2e` | sub84_set_tempo | H | DM 0xC7FFF = value; posts deferred event {4,0,1} on the queue at 0xE3CA4 |
| `sw:00178e39` | sub0f_set_kill_flag | H | Changed M -> H: API lock, DM 0xC74A0 = value as sent, unlock |
| `sw:00178e56` | sub10_tempo_bracket | H | Non-zero: DM 0xC74A1 = 1 under the API lock (read by the ramp kernel sw:127699); zero: posts deferred event {4,0,2} |
| `sw:00178e85` | sub11_post_tap | H | Posts deferred event {4,0,4} (tap) |
| `sw:00178e8f` | sub12_graph_run_enable | H | DM 0xC74A2 = value, no lock; while 0 the frame loop skips graph_render and everything else still runs; boot value 1 (sw:60B4B4) |
| `sw:00178e9e` | blob0_relocate | H | (see the note) |
| `sw:001790c7` | member_condition_eval | H | (member record +1, 128-bit set) -> 1 active / 0: groups of terms, term = 2 x bit + polarity, true when bit != polarity |
| `sw:00179205` | control_thread | H | Thread prio 0x58 (TCB DM 0xC74AF): pends DM 0xC74C7, runs sw:16F3F8 / sw:173930 work |
| `sw:001792b3` | is_root | H | Returns 1 when obj == DM 0x9DA4A |
| `sw:001792c5` | obj_bind_primitive | H | Looks the id up in trie DM 0x9DA51; obj\[0x1F..0x22\] = record +1..+4, obj\[0x23\] = +5; calls init; composites go to sw:179615 |
| `sw:00179393` | obj_refresh_entries | H | For every parent render entry holding this object: routine = obj\[0x23\], I0/I8 = obj DM/PM base (0 if empty); composites get 0x8CBE0 |
| `sw:001794d2` | composite_rebuild_list | H | Builds the next list in member table +9/+10, then under DM 0x9DA73 swaps it with the active list +7/+8 (H7/H8 alternate roles) |
| `sw:00179615` | obj_instantiate_composite | H | Marks the composite, resets each sub-heap cursor, clears the H5 record range, builds members (sw:1796F2) and the render list (sw:1794D2) |
| `sw:001796f2` | obj_instantiate_members | H | Per member record: +13 DM -> H0, +14 PM -> H1, +15 SDRAM -> H2 (1K-aligned), +16 -> H3, +17 -> H4/H5/H7/H8, +18 -> H6; kind bits pick the routine |
| `sw:00179cb1` | obj_set_condition_bit | H | Type 0x06 and node type 1: primitive -> its set hook; composite -> set / clear condition bit (member table +12..+15) and rebuild the list |
| `sw:00179dd8` | obj_route_member | H | with a's n_in/n_out, b's entry gets zero_outputs, then b's entry object = a's object and its entries are refreshed: position b runs a's object with b's buffers |
| `sw:00179fa2` | post_output_event | H | Pushes {1, object, output id} on the deferred queue (output notifications) |
| `sw:0017a099` | mem_init | H | Zero-fills the 5 buffer pools and the 9 heaps on every graph load; root object = first H5 record (DM 0x297318), root member table from H3 |
| `sw:0017a2bc` | root_build | H | Root instance: index 0 -> the 7-word top record at Blob 0 header word 8 (both roots), index n -> composite n - 1; then sw:001796f2 / sw:001794d2 |
| `sw:0017a3e1` | id_trie_lookup | H | 16-way nibble trie lookup (table, id) -> record pointer; used for primitives (DM 0x9DA51) and ops (DM 0xC7FE9) |
| `sw:0017a564` | opnode_connect | H | Calls the node's connect hook (record +2) for one link |
| `sw:0017a651` | opnode_create | H | Changed: node +1 = instance +0x1B, +2 = entry flags, +3..+8 = record +1..+6; calls init (record +5) with (node, arg count, args) |
| `sw:0017a6bf` | opnode_emit | H | (node, output, value): calls set-input (node +3) of every {node, input} linked to that output |
| `sw:0017a762` | class_set_param | H | Parameter id -> index (instance +4 ids, +6 count) -> set-input on each linked node |
| `sw:0017a8f6` | class_get_param | H | Parameter id -> first linked node's hook +3 (node +5) |
| `sw:0017b092` | class_build_nodes | H | Builds a class instance's parameter-map nodes (11 words each at instance +0x23), links them, recurses into child classes |
| `sw:0017b300` | sdram_pools_init | H | Clears and registers 6 more SDRAM pools at DM 0xE39FB.. ({base,end,cur}): 0x12E7D2A..0x135DF30 (+0x2E words at 0x12E7CFC); highest statically used SDRAM address 0x135DF2F |
| `sw:0017b3fe` | api_load_graph | H | API lock, drain deferred queue, graph_load sw:60b1a9, unlock (wrapper only) |
| `sw:0017b4f0` | dsp_postTempo | H | Sub 0x84: posts deferred event {4,0,1} |
| `sw:0017b537` | dsp_postTempoBracketOff | H | sub 0x10 with 0: posts deferred event {4, 0, 2, value} to the queue DM 0xE3CA4 under the API lock |
| `sw:0017b57d` | dsp_postTap | H | sub 0x11: posts {4, 0, 4, 0} |
| `sw:0017b608` | api_reinstantiate | H | Under API lock DM 0xE3C9E: root -> drain deferred queue, sw:60B11C(x - 0x600000 + 1) (x - 0x600000 < 0 -> -0xC56E); else sw:179EAC(obj, x) |
| `sw:0017bb1a` | api_apply_class_blob | H | Class apply: blob word 0 must be 3; relocates, registers the class, binds members, builds the parameter map (sw:17B092), applies initial values |
| `sw:0017be25` | event_thread | H | Thread prio 8 (created in dsp_app_init 60B892): pend sem DM 0xE3CBF, lock API lock DM 0xE3C9E, defq_dispatch(0xE3CA4), a second queue DM 0xE3CB2 (17753A), unlock, repeat. |
| `sw:0017bfb7` | prim9c51_wrap | H | Stores the in / out pointers in instance DM\[3\] / DM\[4\], then calls the channel loop sw:0013B65C |
| `sw:00600c78` | cfg_stage_set | H | (id, valueptr): id 0/1/2 -> DM 0x212B10/11/12 (staged samples-per-block, block period, channels); id 3 no-op; returns 0 |
| `sw:00601093` | inst_cfg_build | H | Zero-fills instance DM\[0..0x80\]; DM\[0..2\] = staged 16, 1/3000, channels; DM\[0x2C\] = 0x90; resets the staging to 16, 1/3000, 1 |
| `sw:00608672` | link12_setup | H | Both DSPs: thread 0x54 sw:001755b4, stream link DM 0xE15BC on port 0x12; user-bit buffers (sw:0060a1f2) and channel-B pattern |
| `sw:00608838` | variax_rx_thread | H | Reads UART bytes, frames MIDI messages (running status, SysEx), sends them to the ARM as type-3 packets on port 0x13 while connected |
| `sw:00608a76` | variax_connected | H | 1 when IOP 0x2445 bits 24..29 == 5 and bit 4 of IOP 0x24A9 is set |
| `sw:00608aad` | variax_link_thread | H | Thread prio 0x52: accept loop on port 0x13 (link DM 0xE1EC8); header types 2..6 via DM 0xC6711 |
| `sw:00608c9f` | variax_cmd4_inputSelect | H | Arg 1 / 0: IOP 0x2445 bits 24..29 = 5 / 4 (SRU source field, M: SRU_DAT5) on the C7360 = 0 DSP |
| `sw:00608da5` | variax_cmd6_dirctlBit6 | H | Arg != 0 sets, 0 clears bit 6 of IOP 0x24A8 (DIRCTL, M) |
| `sw:00608df6` | variax_link_setup | H | Only on the DM 0xC7360 = 0 DSP: builds stream link DM 0xE1EC8 on port 0x13, mutex DM 0xE2052, threads 0x52 sw:00608aad and 0x57 sw:00608838, UART0 at 31,250 baud (sw:0060afc5); sets DM 0xC6707 = 1 |
| `sw:006093a8` | hostlink_accept | H | Resets both rings, waits on the condition for a SYN (state 1), sets own receive limit obj+0x6F = 4 x rx free, state 3, queues SYN-ACK. |
| `sw:00609578` | hostlink_init | H | Stream-port init: rx ring obj+0x10, tx ring obj+0x18, condition obj+1, vtable DM 0xC6872, lower-link client obj+8 |
| `sw:00609daf` | dsp_strap_read | H | At start (from dsp_main): DM 0xC7360 = bit 13 of IOP 0x1C31 as 0 / 1; the word picks the DSP's role |
| `sw:00609dc8` | dir_status_register | H | Adds a callback to table DM 0xE205E (count DM 0xC737B; accepted only while the count is below 2) |
| `sw:00609dea` | dit_disable | H | Clears bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter off (sub 0x81) |
| `sw:00609dfa` | dit_enable | H | Sets bit 0 (DIT_EN) of IOP 0x24A0: S/PDIF transmitter on (subs 0x80, 0x82) |
| `sw:00609e0a` | dit_set_consumer | H | Consumer format: status byte 0 = 0x04 on both channels, IEC 60958 rate code from DM 0xC736E in byte 3; DM 0xC736D = 0 |
| `sw:00609f27` | dit_set_professional | H | Professional (AES3) format: DITCTL top bytes 0x05/0x05, 0x2CC0 to 0x24A1/0x24A2, 0x9E0000 to 0x24D8/0x24DE; DM 0xC736D = 1 |
| `sw:00609f54` | dit_setRateCode | H | Only on the C7360 = 1 DSP: rate code 0..4 -> DM 0xC736E = 44100 / 48000 / 88200 / 96000 / 192000 (>= 5: 48000), reprograms the transmitter |
| `sw:0060a1f2` | dit_userbits_init | H | Ring A DM 0x21CC00 (0x100 words, ptrs DM 0xC7381..0xC7385), buffer B DM 0x21CD00 (6 words, DM 0xC738B..0xC738F), semaphores DM 0xC7386 / 0xC7390, DIRCTL = 0x4C, DIT set-up on the C7360 = 1 DSP |
| `sw:0060b0aa` | sub82_test_pattern | H | If DM 0xC7360 == 1: writes a walking-one pattern (bit 31 down to bit 8, repeating) to both channels of 0x60 stereo pairs at *DM 0xC74DE. Does not write DM 0xC7360 |
| `sw:0060b11c` | root_rebuild | H | (sel, &out): clears DM 0xC74C4 under the graph lock, zeroes DM 0xC74E0, sets bits 0, 1 of DM 0xC487D, builds the root (sw:17A2BC), stores it |
| `sw:0060b1a9` | graph_load | H | Clear root pointer DM 0xC74C4, graph_parse, zero DM 0xC74E0, graph_instantiate_root(sel), store the root |
| `sw:0060b27e` | audio_setup | H | Audio set-up: clears DM 0xC74E0, audio DMA with callback sw:177D1D, frame thread 0x5A, primitive registry, boot listeners {4,0,2} / {4,0,3}, control thread 0x58 |
| `sw:0060b534` | host_thread_setup | H | Clears the slot tables, creates the host thread (sw:1780A8, prio 0x55), inits mutex DM 0xC7FE3, builds link object DM 0xC7F62 (rings at DM 0xED7000) |
| `sw:0060b6c1` | prim_registry_init | H | Inits trie DM 0x9DA51 (nodes from 0x200910) and inserts the first 0xCA = 202 records at 0x200000 (count at sw:60B6CF: R2 = 0x650), then mem_init |
| `sw:0060b7b4` | id_trie_insert | H | Inserts (id, record) into a nibble trie, allocating 0x20-word nodes |
| `sw:0060ba63` | prim822_mode12 | H | 0x822 mode-12 routine (VISA); uses scratch DM 0xE3FC8 / 0xE3FD4 with helper sw:60B938 |
| `sw:0060bab8` | prim822_mode13 | H | 0x822 mode-13 routine (VISA); same scratch use |
| `sw:00613387` | prim822_set_param | H | Registry +4 (obj\[0x22\]): pid 5..0x90 -> DM\[pid\] and DM\[3\] = 1; 2..4 -> DM\[0..2\] (+PM\[0..2\] while DM 0xC74A0 set); 9000 -> DM\[4\], clears PM\[3..12\] |
| `sw:0061343a` | prim822_init | H | Registry +1: clears DM\[0..0x90\] and PM\[0..0xC\], DM\[3\] = 1, DM\[4\] = 0, clears scratch DM 0xE3FC8 (12) and 0xE3FD4 (10) |
| `sw:0061349e` | prim822_reset | H | Registry +3 (obj\[0x21\]): clears PM\[3..12\]; called for a disabled member at each list rebuild |
| `sw:00616804` | prim9c51_init | H | 0x9C51 init: stages 16, 1/3000, 2 and builds the instance via sw:601093 (DM block = obj\[0\]) |
| `sw:0061aa90` | pmapOp1_init | H | Type 1 init: state {index, kind, object} from 3 args |
| `sw:0061aac9` | pmapOp1_set | H | Type 1 set-input: kind 0 -> sw:179cb1(object, index, value); else sw:179d31 |
| `sw:0061ad31` | pmapOp54_bind | H | registers callback sw:0061ac35 for {4,0,1} (tempo set by sub 0x84); op 0x54 is used by 73 models (delays) |
| `sw:0061ad92` | pmapOp55_bind | H | registers callback sw:0061ac9f for {4,0,1}; op 0x55 is used by 83 models (choruses, other modulation) |
| `sw:0061af33` | pmapOp16_17_onTap | H | Changed: current value = low end, pushed on output 0 (sweep restart) |
| `sw:0061af4c` | pmapOp16_17_bind | H | bind code of parameter-map ops 0x16 / 0x17 (registry fields 0x61b0ba / 0x61b0d0): registers callback sw:0061af33 for event {4,0,4} (tap) |
