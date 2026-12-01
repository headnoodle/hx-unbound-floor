# Address index: DSP side (Entry 2)

Every **high-confidence** address found for this part of firmware 3.80.0 ([dsp_core.md](../dsp_core.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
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
| `sw:0012c088` | prim9c51_process | H | Primitive 0x9C51 (stock stereo \[0,1>0,1\], registry 0x2005C8) process 0x8EAD8: veneer -> C sw:17BFB7 |
| `sw:0012c3a9` | sem_pend | H | Kernel: block until count > 0, then count--. No time argument. |
| `sw:0013b65c` | prim9c51_dsp | H | Channel loop c = 0..inst\[2\]-1 over in + c*inst\[0\] and out + c*inst\[0\] (channel k at +16k); init sets 16 and 2 (M) |
| `sw:0017461e` | dsp_main | H | Start-up calls (app init 60B846; last, sw:124405 clears FLAGS bit 6, a flag pin), then the background idle-measurement loop at sw:17470C |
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
| `sw:00176526` | msp_tx_job | H | Sends min(pending, request +0x72, window (+0x71 - +0x70)/4, max segment) words zero-copy via a free descriptor; header {flags<<24 / seq<<8, own limit +0x6F}; +0x70 += 4 ... |
| `sw:001767a7` | msp_link_event | H | Lower-link event: 0 = packet (SYN in state 0: timeouts only if flag bit 5 / header bit 29, else -1; stores ARM limit +0x71, max segment +0x74, seq; data into rx ring ... |
| `sw:00176bb9` | msp_tx_done | H | Descriptor completion: back to free list, tx ring relCount += words (frees space), wakes obj+1 waiters; negative status -> error state. |
| `sw:00176c88` | msp_read | H | vtbl\[0\]: waits on obj+1 while the rx ring is empty and state is 3; copies or skips; adds 4 x words read to obj+0x6F and queues the tx job to send the window update. |
| `sw:00176db5` | msp_skip | H | vtbl\[2\]: discard n received words (read with no destination); -43 on bad args. |
| `sw:00176dd5` | msp_write | H | vtbl\[1\]: while words remain: state != 3 -> -4; tx ring free 0 -> queue tx job, wait on obj+1 (no timeout); else copy. Returns n. Blocks the caller for as long as the ... |
| `sw:00176ef4` | msp_flush | H | vtbl\[3\]: arg 0: queue the tx job if data is pending, no wait (used by host loop and notify). Arg != 0: wait until nothing is pending. |
| `sw:001770cf` | defq_push | H | Adds a deferred record with interrupts masked only (no mutex); returns -9 when full. Producers never wait. |
| `sw:0017719d` | defq_dispatch | H | Drains the deferred queue (9-word records) under the queue mutex and listener mutex DM 0xC7356; calls the record callback and every listener on {e0,e1,e2}. |
| `sw:00177d05` | get_flag_c74a0 | H | Returns DM 0xC74A0 (type 0x21 sub 0x0F flag) |
| `sw:00177f42` | msg_read_payload | H | (stream, len, hdrbuf, nhdr, tailbuf, maxtail): reads nhdr words into hdrbuf and the remaining len-nhdr words into tailbuf; error -42 if len > nhdr+maxtail (rest ... |
| `sw:00177fdb` | notify_output_cb | H | Listener callback: lock 0xC7FE3; drop if tx ring free < n+4; else write {DM 0xC7EB2, n+2, key, outputId} + n values, flush(0); short write -> fault stop 124204. |
| `sw:001780a8` | host_msg_loop | H | Host thread (prio 0x55): accept, hello word 0x7D65EAE5, then per message: read 2-word header, run handler, lock DM 0xC7FE3, write reply {token, status, data}, flush(0) ... |
| `sw:001781f3` | msg01_load_graph_into_slot | H | {slot} + stream into buffer 0x21CD06 (max 0x7A612 words) -> api_load_graph(stream,n,sel=0): mem_init (ALL heaps reset), parse description into DM 0x96753, clear DM ... |
| `sw:001782de` | msg03_apply_class_blob | H | {slot} + blob into 0xED9000 (max 0xD4FB words); needs an existing slot object (made by 0x18/0x01/0x04); ready=0; api_apply_class_blob(blob,obj,n): blob word0 must be 3 ... |
| `sw:0017835c` | msg04_bind_member_slot | H | {parentSlot, memberIdx (1-based), newSlot}: slot_obj\[newSlot\] = member memberIdx of the parent object (obj+0x1D member table, 8-word entries, entry+2 = object) ... |
| `sw:001783ed` | msg05_set_param | H | {slot, param} + value (<=0x40 words on the stack, else buffer 0x12E6CFC up to 0x1000): slot must be ready; obj_set_param(obj,param,value): class setter (17A762) if the ... |
| `sw:00178544` | msg08_get_param | H | {slot, param}: slot must be ready; api_get_param -> class getter 17A8F6 writes <=0x40 words; reply {token, n, words} |
| `sw:0017878b` | msg0e_subscribe | H | {slot, outputId, key}: slot must be ready; listener_add({1, obj, outputId}, cb=notify_output_cb 0x177FDB, key); reply {token,1,handle}. The callback writes {DM 0xC7EB2 ... |
| `sw:00178807` | msg0f_unsubscribe_all | H | {slot}: slot must be ready; listener_remove_cb(obj, 0x177FDB) removes every host subscription of that object |
| `sw:00178867` | msg10_cache_info | H | No payload; replies {token, 2, -1 (M15), 0x400000} = the resource cache size in words. Nothing is freed on the DSP |
| `sw:00178875` | msg11_cache_upload | H | {id, offset, count} + count words -> DM 0xEE64FC+offset; needs offset+count <= 0x400000 and count == payload length (else payload discarded, -46); id is not used by the ... |
| `sw:001788ef` | msg12_ack3 | H | Reads 3 words and replies status 0; no DSP-side action |
| `sw:00178912` | msg13_apply_class_from_cache | H | {slot, x, offset, count}: count <= 0xD4FB, offset+count <= 0x400000; ready=0; memcpy cache+offset -> 0xED9000, then the same api_apply_class_blob as 0x03; ready=1 |
| `sw:001789bd` | msg18_load_root_graph | H | {sel, slot} + stream into 0x21CD06 -> api_load_graph(stream,n,sel): heaps reset, description parsed, root object built from root entry sel-1 (0 = default) ... |
| `sw:00178adb` | msg21_subcmd | H | {sub} + value (0xF0 uses a 0x1000-word buffer): subs 0x0F..0x12 via DM 0xC7EEB (index sub-0x0F), 0x80..0x84 via DM 0xC7EEF, 0xF0 IR load, 0xF1 IR clear, others -3 |
| `sw:00178ba3` | msg22_ping | H | {x}: reply {token, 3, DM 0xC7EA1, (word not written), x}. DM 0xC7EA1 is the audio block counter incremented by the frame loop (carry into 0xC7EA2) |
| `sw:00178bd2` | msg23_route_member | H | {parentSlot, a, b}: parent must be ready; obj_route_member(parent,a,b): if members a and b match in object fields +7 and +9 and b's entry+6 is 0, b's 8-word render entry ... |
| `sw:00178c48` | msg27_cache_move | H | {?, srcOff, srcLen, ?, dstOff, dstLen}: memmove of min(srcLen,dstLen) words inside the cache (0xEE64FC), both ranges must end <= 0x400000; overlap-safe |
| `sw:00178cc7` | msg28_set_param_batch | H | {n} then n x {slot, param, value}: under api_lock, each entry with a valid ready slot goes to api_set_param (same path as 0x05, 1-word value); invalid slots are skipped ... |
| `sw:00178e2e` | sub84_set_tempo | H | DM 0xC7FFF = value; posts deferred event {4,0,1} on the queue at 0xE3CA4 |
| `sw:00178e9e` | graph_parse | H | (see the note) |
| `sw:001792c5` | obj_bind_primitive | H | Looks the type up in trie DM 0x9DA51; obj\[0x1F..0x22\] = record +1..+4 (0 -> no-op sw:1792BF), obj\[0x23\] = +5 (process); calls obj\[0x1F\](obj). Composite ids go to ... |
| `sw:00179393` | obj_refresh_entries | H | For every parent render entry holding this object: routine = obj\[0x23\], I0/I8 = obj DM/PM base (0 if empty); composites get 0x8CBE0 |
| `sw:001794d2` | composite_rebuild_list | H | Builds the next active render list from enabled members (sw:1790C7), swaps it in under mutex DM 0x9DA73; calls obj\[0x21\] (reset hook) for each disabled primitive member |
| `sw:00179615` | obj_instantiate_composite | H | Marks composite (obj\[0x1B\] bit0), resets each sub-heap cursor to its base, clears only the H5 record range, builds members (1796F2) and the render list (1794D2) ... |
| `sw:00179dd8` | obj_route_member | H | with a's n_in/n_out, b's entry gets zero_outputs, then b's entry object = a's object and its entries are refreshed: position b runs a's object with b's buffers |
| `sw:0017a099` | mem_init | H | Registers 5 small pools 0x96754..0x96BA4 (table DM 0x96748: 5 bases, 5 sizes) at DM 0x9DA20, then 9 heaps {base,end,cur} at DM 0x9DA2F..0x9DA49, zero-fills each ... |
| `sw:0017a3e1` | id_trie_lookup | H | 16-way nibble trie lookup (table, id) -> record pointer; used for primitives (DM 0x9DA51) and ops (DM 0xC7FE9) |
| `sw:0017b300` | sdram_pools_init | H | Clears and registers 6 more SDRAM pools at DM 0xE39FB.. ({base,end,cur}): 0x12E7D2A..0x135DF30 (+0x2E words at 0x12E7CFC); highest statically used SDRAM address 0x135DF2F |
| `sw:0017bb1a` | api_apply_class_blob | H | First check: blob word 0 must be 3 (else error); then flag bits of word 1 select the relocation pass |
| `sw:0017be25` | event_thread | H | Thread prio 8 (created in dsp_app_init 60B892): pend sem DM 0xE3CBF, lock API lock DM 0xE3C9E, defq_dispatch(0xE3CA4), a second queue DM 0xE3CB2 (17753A), unlock, repeat. |
| `sw:0017bfb7` | prim9c51_process_c | H | (in, out, obj): instance DM\[3\] = in, DM\[4\] = out, calls sw:13B65C(instance) |
| `sw:006093a8` | hostlink_accept | H | (was hostlink_open) Resets both rings, waits on the condition for a SYN (state 1), sets own receive limit obj+0x6F = 4 x rx free, state 3, queues SYN-ACK. |
| `sw:00609578` | hostlink_init | H | MsgStreamPort init (DSP copy of PODPlay MsgStreamPort.c): rx ring obj+0x10, tx ring obj+0x18, condition obj+1, vtable DM 0xC6872, lower-link client obj+8 with event ... |
| `sw:0060b534` | host_thread_setup | H | Clears slot tables, creates the host thread (entry 1780A8, prio 0x55, TCB DM 0xC7EA5), inits mutex 0xC7FE3, builds link object 0xC7F62 (609578, buf 0xED7000, 0x1000 + ... |
| `sw:0060b6c1` | prim_registry_init | H | Inits trie DM 0x9DA51 (nodes from 0x200910) and inserts the first 0xCA = 202 records at 0x200000 (count at sw:60B6CF: R2 = 0x650), then mem_init |
| `sw:0060b7b4` | id_trie_insert | H | Inserts (id, record) into a nibble trie, allocating 0x20-word nodes |
| `sw:00613387` | prim822_set_param | H | Stomp 0x611DDD role (registry +4, obj\[0x22\]): (pid, valueptr, obj): pid 5..0x90 -> DM\[pid\], DM\[3\]=1; pid 2..4 -> DM\[0..2\] (+PM\[0..2\] when DM 0xC74A0 set); pid ... |
| `sw:0061343a` | prim822_init | H | Stomp 0x611E90 role. Clears DM\[0..0x90\], PM\[0..0xC\] (fixed sizes), DM\[3\]=1, DM\[4\]=0, and global scratch DM 0xE3FC8 (12) and 0xE3FD4 (10) |
| `sw:0061349e` | prim822_reset | H | Stomp 0x611EF4 role (registry +3, obj\[0x21\]). Clears PM\[3..12\]; called while the member is disabled at each list rebuild |
