# Editor (USB) protocol

This note covers how HX Edit and the repo's host tools talk to the Floor over USB, as the Floor's main program
handles it: Entry 0 of firmware 3.80.0, both the small M0 USB core (`0x2000xxxx`) and the M4 application
(`0x28xxxxxx`). Code is Thumb, so code addresses here are even; add 1 to call one. RAM addresses are given as they
are. FINDINGS.md (2026-11-13/14) already has the table address, the free ids, the reply helpers and the 512-byte
limit. This note adds the layers, the services, the dispatch and wire rules, and what the stock command groups do.
The handlers of the stock groups (among them footswitches, controllers, block records and parameters, globals and
Global EQ, the librarian's setlist and preset file commands) were read, and the command registration and the
validators emulated. The preset file that 0x04 / 0x05 / 0x16 carry is described in preset_format.md.

## At a glance

```mermaid
flowchart TD
    usb["USB vendor bulk on the M0 core<br/>(OUT 0x01 / IN 0x81, 512-byte packets)"] --> ipc["inter-core IPC channel 3<br/>(at most 512 bytes a message)"]
    ipc --> router["message router 0x28109f84<br/>(8-byte header, narrowest mask wins)"]
    router --> stream["stream layer 0x2810b24c / 0x2810abd4<br/>(SYN / FIN / DATA / WIN / heartbeat, sequence per direction)"]
    stream --> svc{"service chosen by the first message<br/>(any service opens on 0xED or 0xEF)"}
    svc -->|"6 editor, usually port 0xED, 512-byte pieces"| disp["dispatcher 0x280ee2a8<br/>(table 0x281c927c, 20-byte entries)"]
    svc -->|"2 librarian, usually port 0xEF, 1024-byte pieces"| disp
    svc -->|"0 last log line, 1 file manager, 3 updater, 5 identity"| other["own handlers, no command table"]
    disp --> val["validator (+4): runs first,<br/>a negative result = error reply"]
    val --> sync["sync handler (+8): replies itself"]
    val --> async["async handler (+0xC): queued, status 1 now"]
    async --> worker["the Requests worker 0x280e9888<br/>(the result later on the notify stream)"]
```

## Key facts

- **Layers.** [verified offline] The M0 runs the USB vendor bulk interface (OUT endpoint 0x01, IN 0x81, 512-byte
  packets; init `0x2000388c`). It passes every OUT buffer unchanged to the M4 over inter-core IPC channel 3
  (header `{u16 chan, u16 type, u32 len}`, at most 512 bytes per message; M4 receiver `0x2810f3cc`). On the M4, a
  message router (`0x28109f84`) feeds a stream layer, and the streams feed the services. No layer has a checksum;
  the only one on this path is the IR sample sum (below).
- **Router framing.** [verified offline] A USB transfer holds one or more messages, each padded to 4 bytes, each
  with an 8-byte header of two LE words. Word 0 = type (bits 28-31), version (bits 26-27), length (bits 0-15).
  Word 1 = `{u16 src, u16 dst}`. A message goes to the port whose address matches `dst` under its mask (the
  narrowest mask wins). A SYN's MTU is clamped to the port's MTU.
- **Stream layer.** [verified offline] Receive handler `0x2810b24c` (packets, and a 200 ms tick), transmit job
  `0x2810abd4`. Flags: SYN 1 (carries a 4-byte MTU word), FIN 2, DATA 4, WIN 8, heartbeat 0x10, heartbeat request
  (HBREQ) 0x20. Each direction has an 8-bit sequence; a received packet whose sequence is not the last one + 1 is
  logged and dropped. [verified on a unit] The hxtra tooling branch's `hx_ctl.py` implements the same layer; it
  was used against the Floor for the backup of 2026-11-09 (FINDINGS).
  - **Heartbeat and timeout run only when the peer's SYN carries HBREQ.** Then the unit sends a heartbeat after 1 s
    without sending anything (every sent packet reloads that timer) and closes the stream with an error (its
    readers and writers are woken) after 4 s without receiving anything. Without HBREQ both are off and the stream
    never times out. [inferred] So a host that dies without FIN leaves its stream open: set HBREQ in the SYN.
  - The heartbeats come from the message layer, not from the service: the tick task (task 9, every 200 ms) counts
    the port's countdown (`+0x1CC`) down and schedules the transmit job in task 8.
- **Ports.** [verified offline] Stream ports: 0xED (editor server, object `0x281bb7d0`), 0xEF (multiplexer,
  `0x281bbcdc`), 0xF0 (notify, `0x281c66d0`). The first message on a stream selects a service: one body byte, 6 at
  most (`0x280e9014`); the reply echoes that byte, or a service's open hook answers instead.
- **Any service opens on either port.** [verified offline] The session (`0x280e9b3c`) refuses a service only when
  the service entry's port tag (`+0x10`) ANDed with the server's allow mask (`server+0x1e8`) is non-zero. No code
  writes the mask, and the mask words (`0x281bb9b8`, `0x281bbec4`, `0x281c68b8`) read 0 in three memory dumps taken
  on a unit, so any service 0-6 can be opened on 0xED or 0xEF.
- **Services.**
  - 6 = editor and 2 = librarian. [verified offline] They share one dispatcher (`0x280ee2a8`) and one command
    table, so every command id works on both. Only the piece size differs (512 bytes on the editor, 1024 on the
    librarian).
  - 4 = notify. [verified offline] The stream that selects it receives async completions; data sent on it is
    ignored (`0x280eb594`).
  - 3 = updater. [verified offline] Its open hook (`0x280e9374`) accepts only service 3 (else -3); its handler
    (`0x280e9384`) runs the update protocol `0x281136d0` (update_and_boot.md).
  - 5 = identity. [verified offline] Selecting it returns a 24-byte reply at once (`0x280e9174`): u8 5, the
    NUL-terminated string "P21", at +0xC the unit's serial number (the u32 at `0x282c5808`, the same word the M4
    sends to the M0 as system word 0, m0_usb.md), u32 0x03800020 at +0x10 and u32 0x07D01F5E at +0x14. Later data
    on the stream is read and ignored (`0x280e916c`).
  - 1 = file manager. [verified offline] A byte-command file manager over the store registry (`0x280eac14`,
    `usbFileManager.c`). Body byte 0 is the command:
    - 0x20, 0x40, 5, 0x90: start a transfer in read, write, whole-store dump, or a fourth mode (accepted, no other
      use found);
    - 1 open `{byte 1 file, byte 5 store 0..9}` (`0x280ea1bc`): sets the store up from the registry if needed; read
      mode opens the file for reading, write mode for writing;
    - 0 size (`0x280ea880`): a u32 at +1, the file's size when reading, the size sent when writing, the dump's total
      size in mode 5;
    - 2 list stores (`0x280ea294`): `{u8 index, u8 name length, name}` per used registry entry;
    - 3 chunk `{byte 1 n}`: reads n bytes into the reply at +5 (byte 1 = n), or writes n bytes taken from +5;
    - 4 close (commits a write) and reset;
    - 0x10 next chunk of the mode-5 dump (`0x280ea9f0`): a msgpack array of every file of the store as str; bytes
      1-4 give the largest chunk wanted, at most 0x138D bytes;
    - 0x80 geometry: 21 bytes holding the store object's base sector, sectors per file, file count, bytes per copy
      and one more store word (storage.md).

    Writes go straight to the store: treat service 1 as a write path.
  - 0 = last log line. [verified offline] It returns only the most recent line of the firmware's log, not the
    log: the log function `0x28109430` (kernel.md; the full log goes to a serial port) also formats each line,
    prefixed with the task id, into `0x281ffdc0` (length `0x28200054`, pending flag `0x28200058`) while the
    enable byte `0x281fdd99` is set (`0x280b1b08`). Body byte 0xBC: if a line is pending, it sends a 6-byte header
    (`'#'`, the length, 0xFF, three zeros) and the text, and clears the flag; 0xBB ends the session; any other byte
    gets a short "FILL" reply. A unit's memory dump showed logging enabled and nothing pending.
- **Request and reply.** [verified offline]
  - A service message is `{u16 type, u16 svc, u32 len}` plus a body. Type 1 = request, 2 = echo, 3 = refused;
    replies use type 0.
  - A request body is a msgpack map of exactly three keys: 0x66 seq, 0x64 command id, 0x65 params. **Put 0x65
    last**: the parser records where the params start and does not skip over them.
  - A reply body is `{0x66 seq (msgpack uint16), 0x67 status, 0x68 result}`. Status 0 = ok. 1 = accepted (async:
    the result comes later on the notify stream). 0xFF = error, normally with result `{0x6F: code}`.
  - Codes seen: -2 wrong value type (0x1E), -3 bad params, -9 favourites full, -10 wrong favourite record kind,
    -19 model not available, -21 preset slot has no file, -30 not allowed here (Command Center slot/type, path
    position), -31 footswitch full (or the looper on FS12), -32 busy, -42 too big, -44 and -307 the core is not
    ready, -45 unknown command, -46 slot or index out of range, -101 export refused, -116 Globals restore refused
    until the model preload ends (0x56), -303 the record's kind does not fit the position. Result strings are
    NUL-terminated, and the NUL counts toward the 31-byte fixstr limit.
- **Async commands.** [verified offline, emulated] Stock 3.80 registers async handlers for 0x02, 0x03, 0x05-0x0A,
  0x14, 0x15, 0x56 and 0x57 only; every other id is sync. The notify stream carries `{0x69: 1 (librarian ids) or
  0x14 (editor ids), 0x6A: {seq, status, result}}` (`0x280edcf8`). [inferred] The host must keep that stream open
  and read it: the hxtra tooling branch's `hx_ctl.py` records a unit hanging after about 30 async writes whose
  notifications were not read.
- **Command table.** [verified offline, emulated] RAM `0x281c927c`, 124 entries of 20 bytes (ids 0x00..0x7B),
  filled at boot: `+0 u8 id`, `+4 validator(stream, ctx)`, `+8 sync_handler(stream, ctx)`, `+0xC
  async_handler(job, ctx)`. Register `0x280ee19c(id, &{validator, sync, async})` copies the 12 bytes to `+4` and
  stores the id; an id of 0x7C or more returns -3. Stock registration runs once at boot (librarian ids through
  `0x280ee594`, editor ids through `0x280f228c`); emulating both gives exactly 112 ids. `+4` is the validator,
  which runs first (supersedes the entry layout in FINDINGS 2026-11-14).
- **Checked on a unit.** [verified on a unit, read-only memory reads and queries, FINDINGS 2026-12-01] The live
  table holds the same 112 entries (validator, sync and async pointers) as the emulated registration, plus the
  repo's own ids 0x4F-0x52. Read-only queries confirmed the store list (0x69 / 0x6C), the setlist names in Globals
  file 3 (0x00) and 0x65 returning the Variax model name.
- **Dispatch order.** [verified offline] On a request's first piece the dispatcher parses the map into a context
  (seq u16 at `+0xC`, id u8 at `+0xE`, validator results from `+0x10`). An id above 0x7B is a session
  pseudo-command (below) or -45; a missing validator also gives -45. The validator runs (negative = error reply),
  then the sync handler if there is one (it replies itself); otherwise the request becomes a job for the "Requests"
  worker task (`0x280e9888`) and status 1 goes back at once.
- **One piece per sync request.** [verified offline] A service reads a message in pieces no bigger than its piece
  size, and only the first piece is parsed and validated. Later pieces are not parsed: a sync command's handler is
  called again for each of them, and an async command gets each piece as its own job (no status reply). So a sync
  request must fit in one piece. Large data goes either as one async message (the handler collects the pieces) or
  as many small sync requests. [verified on a unit] Longer requests to the repo's commands are cut with no error
  (FINDINGS 2026-11-14); those commands do their work in the validator slot, which later pieces skip.
- **Wire rules.** [verified offline, emulated]
  - Name key last: the favourites validators (`0x280f2114`, `0x280f7918`) record where the 0x6D name starts and
    do not step over its body, so 0x6D must be the last key (a key after it gives -3). The name must be a fixstr;
    17 bytes are kept.
  - 0x07's params are a fixmap of 3 with key 0x6C twice: `{0x6B setlist, 0x6C a, 0x6C b}` (validator
    `0x280f1dc0`). Two keys gives -3.
  - Moves (0x2B / 0x33, 0x34 / 0x35, validator `0x280f69fc`): send 0x4B before 0x4C. The validator stores the
    value of the last key it reads into the "to" field, so `{0x4C, 0x4B}` moves a block onto itself.
  - Block positions (keys 0x62, 0x4B, 0x4C, and 0x18 for controllers, 0x38 / 0x39 and 0x53 / 0x54) use 20 ids
    per DSP: 0 input A, 1-8 row A blocks, 9 output A, 10 input B, 11-18 row B blocks, 19 output B; the second DSP
    is 20-39 the same way. They are the entry indexes of a preset's path section (preset_format.md).
  - Status 0xFF with a nil result (error code 0) is a failure without a code: 0x73, 0x74 and 0x6E report errors
    this way. 0x07's completion is always status 0 with nil, even when it did nothing (-3 in the handler).
  - Of the commands in the groups below, only 0x02, 0x03, 0x05-0x08, 0x56 and the IR commands 0x09 and 0x0A are
    async.
  - Footswitch numbers: 0x21, 0x22 and 0x23 take the switch as 0x66 = 1..13 (FS1..FS12, 13 the EXP toe switch),
    but 0x38-0x3E take it as 0x66 = 0..12, and 0x21's reply numbers it from 0 as well. Send 0..12 to 0x38-0x3E.
  - Label and name text (0x3B, 0x59, 0x75, and the setlist name of 0x03): send at most 16 characters; 17 bytes
    are kept with the NUL. A snapshot (0x59) keeps only the first 10 characters of its name (`0x280dbc54`); 16
    is the width of the field in the preset file.
  - 0x2D is the same table entry as 0x1A, 0x27 the same as 0x1B, 0x33 the same as 0x2B and 0x3F the same as 0x25
    (same validator and handlers); 0x43 runs the same code as 0x31.
- **Command details.** [verified offline] 0x76 applies a favourite to a block and 0x77 saves a block as a
  favourite. 0x07 swaps two presets in the current setlist. 0x34 / 0x35 move a block one place left / right. 0x2A
  acts on path inputs and outputs. 0x65 returns one Variax string, the Preset Variax Model. The tables below have
  the full validator key lists, including those of favourites, Command Center, controllers, snapshots and
  0x2E/0x2F. `0x280f3814` is the shared body of the block-record get (0x1A / 0x2D) and set (0x1B / 0x27). The
  validator `0x280f6168` takes {0x62, 0x1A}, `0x280f6278` takes {0x62, 0x1A, 0x63} where 0x63 is a whole block
  record, and `0x280f6694` takes {0x62, 0x1A, 0x1C, 0x1D, 0x77}: 0x1E **sets** one parameter. `0x280f71a8`
  (0x48-0x4D) is the Global EQ validator, and `0x280f73f8` is the position validator of 0x53 / 0x54. 0x79 with
  value 0 deletes the boot request.
- **Free ids.** [verified offline, emulated] Stock 3.80 leaves 0x13, 0x1D, 0x1F, 0x20, 0x26, 0x2C, 0x36, 0x37 and
  0x4F-0x52 free. The repo uses 0x4F-0x52, which leaves 8. Going past 0x7B would need both range checks patched
  (register and dispatcher) and RAM past the table: avoid it.
- **Session lock: 0xFF takes the panel too.** [verified offline] Pseudo-command 0xFF (`0x280ed4e4`) takes an
  exclusive mode, held in `0x281c910a`: 1 from the librarian (service 2), 2 from the editor (service 6); the other
  service gets -32 while it is held. Taking it also sets the UI input flag `0x28177adc`, so the UI event post
  drops class 1, 2 and 6 events (keys, footswitches, knobs and expression pedals stop), turns MIDI input dispatch
  off (`0x28110668(0)`) and takes over the screen title with a "transferring data, please wait" message
  (`0x28091edc`, screens.md). 0xFE (`0x280ed524`, the title restored through `0x28091ee0`) undoes all of it. No
  other release of the mode byte was found: **a host that sends 0xFF must send 0xFE**, also on its error paths.
  The input flag and MIDI input have other writers: the factory test programs and app start-up clear the flag
  (`0x2808c2a4`, memory.md), and the updater's begin callback (`0x28114870`) sets it and turns MIDI input off.
  [inferred] No command handler checks the mode, so commands work without taking it.
- **Repo precedent.** [verified offline] `m4/unbound_info.s` (0x4F) and `m4/floor_mirror.s` (0x50-0x52) register
  through an 8-byte trampoline at `0x280ee594` that runs the stock librarian registrations and then registers
  them. `m4/live_bulk.s` replaces entry 0x50's `+8` word (`0x281c98c4`) at run time. They pass `{work, NO_PARAMS,
  0}`, so the work runs in the validator slot. Side effects: a negative return gets a second (error) reply, and
  later pieces skip the work. [verified on a unit: the screen mirror, the poke and the bulk write, FINDINGS
  2026-11-13 / 2026-11-14] All of these commands are in use on the Floor.
- **Adding a command.** [verified offline unless marked] Take one free id and put a sub-operation key in the
  params, so later features need no new ids. Register `{validator, sync, 0}` or `{validator, 0, async}` after the
  stock ones in the `0x280ee594` chain, with the work at `+8` or `+0xC` and a real or no-op validator at `+4`. The
  validator sees the first piece only and writes its results from `ctx+0x10` (the async path copies the context
  into the job). A sync handler replies with `0x280ed960(stream, seq, status, msgpack bytes, len)`,
  `0x280edbc4(stream, seq)` (ok, nil) or `0x280edac0(stream, seq, err)`, seq being the u16 at `ctx+0xC`; an async
  handler collects its pieces and ends with `0x280edcf8`. Chunk on the host so each sync request fits one piece
  ([verified on a unit] 496-byte chunks reached about 157 KB/s with live_bulk, FINDINGS 2026-11-14). For a live
  test through poke, write `+8`/`+0xC` before `+4` (a NULL validator answers -45), one store per word. Keep the
  stack 8-byte aligned at firmware calls. A handler that blocks stops command handling on its own stream only
  (heartbeats come from the message layer), but keep handlers short so the editor stays responsive.

## Command groups

Keys are msgpack map keys inside 0x65. "nil" = status 0 with a nil result. Rows are [verified offline] (handlers
read, validators emulated) unless marked *(inferred)*. All are sync unless marked async.

**IR slots** (librarian ids; 128 slots numbered from 0). [verified on a unit: the IR/NAM filter's tests of
2026-12-01, with captures imported from HX Edit] HX Edit Unbound's slot scan reads slots through 0x0C / 0x0D, and
NAM captures travel as ordinary user IRs through 0x09 (8,192 bytes, 1 channel).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x09 async | 0x70 slot, 0x6D name, 0x71 sum, 0x72 channels (1..2), 0x73 class (1/2/3 = 512/1024/2048 samples), 0x6E samples (str16, **last**); optional 0x7B/0x7C/0x7D | Import (`0x280eea2c`, validator `0x280f12fc`). The store write `0x2809bf18` checks the 32-bit wrapping sample sum (-3 on a mismatch), writes the file, records the samples' MD5, updates RAM and sends the IR to both DSPs (`0x2809be54`); result on notify. [verified on a unit: a marker IR imported, with SDRAM dumps before and after, FINDINGS 2026-12-01] It ends in that DSP send |
| 0x0A async | 0x70, 0x6D | Rename: rewrites the name (64 characters) in the file and RAM. *(inferred)* HX Edit's 31-character cut is its own |
| 0x0B | 0x70, 0x65 flag | Export: the samples (file minus its 512-byte header) as one str; a marketplace slot gives -101 unless the flag is set |
| 0x0C / 0x0D | 0x70 / none | Info of one slot (sum, name, channels, class, marketplace fields) / list of used slots with name and MD5 hex |
| 0x0F | 0x70 | Delete in the user and marketplace stores, clear RAM, have both DSPs clear the slot; slot 128 or above -46 |

**Favourites** (up to 128 records of 0x150 bytes, count at +0xA800, one 0xA808-byte file). Keys: 0x76 (or 0x4B)
index, 0x4C second index, 0x22 record, 0x1F insert flag, 0x6D name (last). Every change saves the store and fixes
the favourite links of the current preset's blocks (`0x2814bc04`, `0x2814bc38`, `0x2814bc60`).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x70 | none | Array of `{0x76 index, 0x40 model, 0x69 second model (-1 none), 0x6D name}` (`0x280ef5e0`) |
| 0x71 | 0x76 | The full record `{0x76, 0x44 byte, 0x6D, 0x40 block record, 0x23 footswitch {0x46, 0x41}, 0x20/0x21 controller assignments}`; nil if index >= count but < 128; -46 at 128 (`0x280ef428`). The 0x44 byte is record byte +0: 0x72 stores whatever the host sends there (the record parser `0x28101234` keeps it and the whole record is copied), 0x77 and the unit's own save write 0. The only reader found is the reply packer `0x28100b84` (0x71 and 0x72's replies): nothing on the unit acts on it |
| 0x72 | 0x76, 0x22, [0x1F], [0x6D] | Overwrite, insert (0x1F set) or append (index >= count); -9 when full, -10 unless the record kind is 6 or 7; replies the stored record (`0x280eefd4`, `0x280b2af4`) |
| 0x73 | 0x76, 0x4C | Swap two; nil; failure = 0xFF/nil (`0x280ef16c`) |
| 0x74 | 0x76 | Delete, shift the rest down; nil; failure = 0xFF/nil (`0x280ef1c8`) |
| 0x75 | 0x76, 0x6D | Rename (17 bytes); nil (`0x280ef23c`) |
| 0x78 | 0x76 from, 0x4C to, [0x1F] | Move (insert or overwrite); nil (`0x280ef054`) |
| 0x76 | 0x76, 0x62 position | Apply the favourite to the block: model (-19 if not available), link, its footswitch and controller assignments; nil (`0x280f372c`) |
| 0x77 | 0x76, 0x62, [0x6D], [0x1F] | Save the block, its footswitch and up to 2 controller assignments as favourite 0x76; nil (`0x280f3780`, `0x280b1d30`) |

**Command Center** (24 slots: 0-5 instants, 6-18 footswitches 1-13, 19-23 EXP 1-3, Variax Volume and Variax Tone,
controllers.md). Validator `0x280f6cb0`: 0x18 slot (< 24), 0x4D message type (< 22), 0x4E array of value bytes or
0x51 one value, 0x1C; then `0x280a34c0` checks the slot/type pair (-30): slots 0-5 take types 0, 8 and 0x12-0x14,
slots 6-18 types 0, 1, 2, 4 and 5 (both groups also take the types in a lookup table), slots 19-23 only types 0, 3
and 10. The type ids (names in the firmware, ten bytes each at `0x280a3ae8`, looked up by `0x280a2b74`): 0 none,
1 MIDI CC, 2 CC toggle, 3 MIDI CC from a pedal, 4 bank / program, 5 note on, 6 MMC, 7 and 8 external amp, 9 and 10
CV out, 11 CV toggle, 12 and 13 hotkey, 14 HX preset, 15 HX snapshot, 16 and 17 HX looper, and 18-21 MIDI CC, bank /
program, MMC and CV out again (the variants other slot groups use).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x30 | 0x18 | `{0x18 slot, 0x4D type, 0x4E [value bytes]}` (`0x280f48bc`) |
| 0x31 | 0x18, 0x4D, 0x4E or 0x51 | Set the slot's type and values; nil (`0x280f2c78`) |
| 0x32 | 0x18 | Clear the slot; nil (`0x280f2cbc`) |
| 0x5C / 0x5D | none | Copy all slots to the clipboard / paste all (`0x280f2d9c`, one handler for 0x5C-0x5F) |
| 0x5E / 0x5F | 0x18 | Copy one slot / paste into a slot (no-op if the clipboard holds "all") |
| 0x43 | as 0x31 | The same as 0x31 (the handler `0x280f3d2c` is the same code as `0x280f2c78`); nil |
| 0x44 | 0x18 slot, 0x4D type, 0x1C value index, 0x51 value | Sets one value of the slot, clamped to that type's minimum / maximum (`0x280a170c`); the slot's type must equal 0x4D (-30 otherwise). On a footswitch slot (6..18) whose field kind is 0x0D or 0x15, a value 0/1 also sets the switch's momentary flag. The per-snapshot copy is kept in step; nil (`0x280f2d00`) |

**Footswitches** (the current preset's switch setup, saved with the preset as key 3; footswitches.md has the model
and preset_format.md the stored form). 0x38-0x3E share validator `0x280f6ad0` (keys 0x66, 0x62 or 0x18, 0x41,
0x6D, 0x42; another key -3; the 0x6D body is stepped over, so the keys may come in any order) and number the switch
0..12. 0x21-0x23 number it 1..13 (validators `0x280f689c`, `0x280f6900`).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x38 | 0x66 fs, 0x62 or 0x18 position | Assigns the block's bypass to the switch, moving it from any other switch; -31 when the switch is full or for the looper on FS12; refresh; nil (`0x280f2e48`) |
| 0x39 | as 0x38 | Removes the block's node, only if the block is on that switch; nil always (`0x280f2eac`) |
| 0x3A | 0x66, 0x41 0/1 | Momentary off / on; also tells Command Center slot fs+6 and marks the preset changed; nil (`0x280f2f08`) |
| 0x3B | 0x66, 0x6D fixstr (16 characters at most) | Custom label (scribble strip) and label flag 1; nil (`0x280f2f48`) |
| 0x3C | 0x66 | Label flag 0: back to the automatic label; nil (`0x280f2f88`) |
| 0x3D | 0x66, 0x42 colour 0..11 | Custom LED colour (0 Auto ... 11 Off, footswitches.md) and colour flag 1; nil (`0x280f2fb8`) |
| 0x3E | 0x66 | Colour flag 0: automatic colour; nil (`0x280f2ff8`) |
| 0x21 | 0x66 n (1..13) | `{0x66 n-1 (from 0), 0x41 momentary, 0x6D custom label or nil, 0x42 custom colour or nil, 0x43 nodes or nil}`. Node `{0x3B on, 0x44 type (1 block, 2 controller, 3 Command Center, 4), 0x42 RGB as one int, 0x45 target}`; target `{0x6D name}` when it has no position, `{0x6D, 0x62, 0x1D, 0x1A, 0x1C parameter, 0x78 {...}}` for a parameter, `{0x6D, 0x62, 0x5E id, 0x78 {...}}` for type 4 (`0x280f2b50`, builder `0x280f9260`). The nested 0x78 is a map of two keys: 0x38, the target's DSP (0 = path 1, 1 = path 2), then by the element's kind: 0x32 `{0x39 row, 0x76 column}` for a block (row 0 before the split, 1 path A, 2 path B, 3 after the merge; column = the slot within that row, from 0; `0x2813eaa0`), 0x35 for a split and 0x36 for a join (both repeat the DSP), 0x33 for an input and 0x34 for an output (0 = A, 1 = B); a type-4 node has 0x78 nil |
| 0x22 | 0x66 n (1..13), then 0x46 | **Do not use.** The validator parses 0x46 with the preset file's node parser (`0x280c11b8`: numeric keys 0-9 and 0x5E, the key-3 node of preset_format.md), but the handler (`0x280f2be0`, `0x280f9d30`) reads that area as a whole switch record in 0x21's layout and writes it into switch n-1. The two layouts do not match and 0x21's keys give -3, so 0x22 cannot restore 0x21's output; nil |
| 0x23 | 0x66 n (1..13) | Clear footswitch n: its 8 stomp assignments, label fields and Command Center slot n+5; nil (`0x280f2c3c`, validator `0x280f689c`) |

**Controllers** (64 assignments of 0x48 bytes, controllers.md; `0x280a80fc` and neighbours). One validator,
`0x280f6e54`, serves 0x24, 0x25 / 0x3F, 0x40-0x42, 0x60, 0x61, 0x7A and 0x7B. The target:

- 0x62 (or 0x18) the block position, then
- with 0x1C (parameter index), 0x1A (0/1, model A or B) and 0x1D (bool: model or block parameter): a block
  parameter (assignment kind 0);
- with 0x5E (u16): a Global Setting id (kind 1; the Variax and output-block settings are assigned this way);
- with neither: the block's bypass (kind 2).

The other keys: 0x4A source (0 none, 1-3 EXP 1-3, 4 / 5 Variax volume / tone, 6-17 FS1-FS12, 18 MIDI CC, 19
snapshots); 0x47 MIDI CC number (for source 18; for a bypass target, the separate MIDI-in bypass CC); 0x5F bypass
threshold in percent (the panel's "Position"); 0x60 u16 bypass wait (meant as ms; a wait of N takes effect after
about N/2 ms, controllers.md); 0x80 bypass behaviour for an EXP source (entry +0x36: 0 toggle, 1 heel down, 2 toe
down, the order of the name table `0x2809f70c` the assign screen `0x2809e9e0` indexes with it); 0x81 Snapshot Control (0 = on, non-zero = off;
entry +0x40 for a parameter, +0x32 for a setting, as the assign screen `0x2807d45c` shows it); 0x77 a typed value.

| Cmd | Params | Does / replies |
|---|---|---|
| 0x24 | target | The assignment as a map with numeric keys (`0x280f451c`, serializer `0x280aa158`): 0 source, 1 CC, 2 min, 3 max, 4 kind, 5 block position; kind 0 adds 6 parameter ref, 7 model A/B, 13 Snapshot Control; kind 1 adds 8 setting id, 13; kind 2 adds 9 threshold, 10 wait, 11 state (bool), 12 behaviour. nil when there is none. For a parameter, keys 2 and 3 are the parameter's full range (what a new assignment starts with), not the stored min / max: read those from the preset (0x16). For a bypass, key 1 is the MIDI-in bypass CC |
| 0x25 = 0x3F | target, 0x4A, [0x47], options | Set (`0x280f5854`, body `0x280f5560`). A parameter: assigns source 0x4A with CC 0x47, then applies 0x81 unless the source is 19. A setting: assigns it by 0x5E. A bypass: first removes the block from any footswitch, then assigns the bypass with 0x5F and 0x60, sets 0x80 for an EXP source, and adds a MIDI-CC bypass entry (source 18, threshold 5, wait 300; it bypasses the block for CC values 0..63) when 0x47 is non-zero, else removes it. Source 0 clears. Replies the assignment as 0x24 does |
| 0x40 | target, 0x47 | Sets the assignment's CC number (+0x14; for a bypass target the MIDI-bypass entry's); nil (`0x280f311c`) |
| 0x41 / 0x42 | target (parameter or 0x5E), 0x77 | Sets min (+0x1C) / max (+0x24). Only the u32 is copied, the type byte stays: send the parameter's own type (a float for a float parameter); nil (`0x280f302c`) |
| 0x60 / 0x61 / 0x7A | position only (bypass), 0x5F / 0x60 / 0x80 | Sets the bypass threshold (+0x31) / wait (+0x32, u16) / behaviour (+0x36); nil (`0x280f3194`, `0x280f31e0`, `0x280f3224`) |
| 0x7B | target, 0x81 | Sets the Snapshot Control flag and marks the preset edited; nil (`0x280f3098`) |

**Snapshots** (8). Validator `0x280f76a0`: 0x5C snapshot (< 8), 0x6D name (17 bytes), 0x42 (0..11).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x58 | 0x5C | Select; nil (`0x280f34ec`) |
| 0x59 | 0x5C, 0x6D | Rename; the snapshot keeps the first 10 characters; nil (`0x280f3570`) |
| 0x5A / 0x5B | none | Copy the current snapshot / paste into the current one and re-select it (`0x280f35e8`) |
| 0x62 | 0x5C, 0x42 | Sets the snapshot's colour (byte +0x2C4 of snapshot n's record, that is model +0x2D0 + n x 0x2D4), the same 12-entry list as footswitch colours (0 Auto ... 11 Off). It colours that snapshot's footswitch LED in snapshot mode (`0x280b32f0`); nil (`0x280f35ac`) |
| 0x66 | 0x62 (default selected block), 0x3B bool (default the opposite of now) | Sets the block's "Snapshot Bypass" flag (the same flag as the edit inspector's Snapshot Bypass knob, `0x280ae6d8`, `0x280db14c`) and copies the block's on/off into all 8 snapshots; nil (`0x280f3538`, validator `0x280f6478`) |

**Backup** (store registry `0x281c500c`, 10 slots: 0 Globals, 1 IR, 2 Presets, 3 Raw Presets, 4 Factory Presets,
5 Setlists, 6 Factory Setlists, the boot's registration order (storage.md) and read back on a unit with 0x69
(FINDINGS 2026-12-01)). Store index in 0x6B or 0x7E; only 0-3 and 5 are allowed (-46).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x69 | none | Array of 10 `{0x6D registry name}` (`0x280eeea4`) |
| 0x6A | store | Every file of the store as an array of str (`0x280ef4dc`) |
| 0x6B | store, file 0x6C (< 128) or 0x76 | One file as str (`0x280eeee4`, validator `0x280f1968`) |
| 0x6C | store | `{0x6D name, 0x7F number of files}` (`0x280ef830`) |

**Global settings** (ids as in global_settings.md: 0..0x88 Global Settings, 0x96..0xA4, 0xBE..0xCB, 0xFA..0x17D;
values travel as msgpack bool, int or float).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x18 | exactly `{0x76 id}` (id < 0x17E) | `{0x76 id (u16), 0x77 value}` (`0x280f3f8c`, validator `0x280f5f54`). Send exactly that one key: another map shape is not an error but reads setting 0 |
| 0x19 | `{0x76 id, 0x77 value}`, both, any order | Sets the setting as the editor (source 5); Global BPM (0x0F) and Preset BPM (0x10) are bracketed by `0x28148154`; nil (`0x280f2464`, validator `0x280f5fbc`) |
| 0x55 | none | Globals backup: one str holding a msgpack map of five sets, each an array of `{id: value}`: 0 = ids 0x96..0xA4, 1 = 0xBE..0xCB, 2 = 0..0x88 (all main records, spare ids included), 3 = 11 model-list records, 4 = 0xFA..0x17D. The reply is streamed, so the 512-byte reply limit does not apply (`0x280f42f0`) |
| 0x56 async | exactly `{0x6E str16}` | Globals restore: collects the pieces of a 0x55 map, then applies every set (set 0 is reset first; `0x280fad4c`, source 5); each `{id: value}` is stored by its id (`0x280fac64`), so send only ids that belong to the set; then every main setting except 34 and 45 is applied again. A decode error resets the main store to its defaults. Completion 0/nil or 0xFF `{0x6F}`. Gives -116 (-0x74) until the flag `0x2818f838` is 1: the background model preload (tick listener `0x28093f08`, one model every 5th 10 ms tick, so every 50 ms, once the boot preset has loaded; 0x56 pauses it through `0x2818f839`) sets the flag when its sweep ends or fails and removes itself, so it runs once per boot and a Globals restore right after boot is refused. [verified on a unit] The flag read 1 in a memory dump (`0x280f337c`, validator `0x280f74c4`) |

Sets 0-4 of 0x55 / 0x56 are the contents of Globals files 2, 0, 1, 4 and 5 (storage.md).

**Global EQ** (settings 0xBE..0xCB: 13 values 0xBE..0xCA and the on/off 0xCB; store `0x284e6990`, 14 records of 0x2C
bytes: +0 the DSP parameter id it drives, +4 the typed value, +0x20 min, +0x24 max, +0x28 default). The Global EQ
view reads 0xCB for its on/off (also shown as a home-view icon) and follows changes to 0xBE..0xCA; its knob table
(`0x280835c4`, three pages of six) lists 0xBE..0xCA in order. Validator `0x280f71a8`: 0x76 index (one byte), 0x77
value, 0x3F on/off; another key -3. Index i = 0..12 is setting 0xBE+i (13 is the on/off). [verified offline,
labels emulated; defaults read on a unit]

- i = 0-2: low band frequency (20-495 Hz, default 110), Q (0.1-10, default 0.707), gain (-12..+12 dB, default 0);
- i = 3-5: mid band frequency (125-8000 Hz, default 2000), Q, gain (same ranges as the low band);
- i = 6-8: high band frequency (500-18000 Hz, default 8000), Q, gain;
- i = 9: low cut (19.9-1000 Hz, default 19.9, off); 10: high cut (1000-20100 Hz, default 20100, off);
- i = 11: level (-60..+12 dB, default 0);
- i = 12: where the EQ applies, int 1..3 (default 3): 1 the 1/4" outputs, 2 the XLR outputs, 3 both
  (peripherals.md).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x48 | 0x3F bool | Global EQ on/off (setting 0xCB); refresh; nil (`0x280f24f8`) |
| 0x49 | 0x76 i | `{0x76 i, 0x77 value of setting 0xBE+i, 0x3F on/off}` (`0x280f41b0`) |
| 0x4A | 0x76 i, 0x77 v | Sets setting 0xBE+i; refresh; nil (`0x280f3cbc`) |
| 0x4B | 0x76 i, 0x77 v | Resets 0xBE+i to its default (`0x28150930`), then sets v; replies like 0x49 (`0x280f4730`) |
| 0x4C | none | `{0x3F on/off, 0x37 array of the 13 values 0xBE..0xCA}` (`0x280f4054`) |
| 0x4D | none | Resets 0xBE..0xCB to their defaults, then replies like 0x4C (`0x280f4150`) |

**Model lists** (model ids 0..0x340, one 0x122-byte block record each, validator `0x280f07d4`). Both model-list
stores (storage.md) hold the user model defaults: store A one record per model id, store B the records of model
pairs. The ids are the model ids a block record carries (0x6E takes them from the sent record). [inferred] They
are the ids preset files use, not the model database's 863 table positions (see Open questions). The unit's own
"save / restore model default" (`0x2814b488` / `0x2814b4d0`) use the same writers and clearers as 0x6E / 0x6F. A
model that was never saved holds an empty record (kind 8).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x6D | 0x40 model, [0x69 second model, 0x6A] | The model's record, or with 0x6A non-zero the record of the model pair 0x40 + 0x69 from the model-pair store (B; otherwise store A); nil when empty (`0x280eef6c`) |
| 0x6E | 0x63 block record | Writes it under the record's model(s) and echoes it; a record without a model = 0xFF/nil (`0x280ef488`) |
| 0x6F | as 0x6D | Resets the record to empty; nil (`0x280eefa4`) |

0x1B on a block position applies the record these commands hold for the sent model (see Block operations).

**Setlists**

| Cmd | Params | Does / replies |
|---|---|---|
| 0x01 | 0x6B setlist, [0x65 flag] | The setlist's preset list: array16 of 128 one-entry maps `{u16 slot: name}`, or with 0x65 set `{u16 slot: {0x6D name, 0x7B marketplace bool, 0x7C bool, 0x7D u32}}` (`0x280ee718`, writers `0x28103078` / `0x28103144`, validator `0x280f0e84`). The hxtra tooling branch's `hx_ctl.py` uses the same command on the HX Stomp |
| 0x02 async | exactly `{0x6B setlist, 0x65, 0x6E str16 file}`, 0x6E **last** | Writes setlist 0x6B's file whole (the file 0x0E reads); 0x65 is parsed (default 2) but not used; -46 when the file is larger than the store's file size. Then it reloads the current setlist's file list (`0x28106104`: 128 entries of `{u32 preset file index, 32-byte name}` into the preset manager at `0x281e8f58` + 0x1D0, preset event 0x100) and the "Transfer Setlist" cache (`0x28105ca0`, `0x281ebf58` + 0x254), and posts event 0x302; completion 0/nil or 0xFF `{0x6F}` (`0x280ee7b8`, validator `0x280f1004`) |
| 0x03 async | exactly `{0x6B, 0x6D name}`, 0x6D **last** | Renames the setlist: 16 characters into the setlist names (Globals file 3), unless unchanged; completion always 0/nil (`0x280ee8ec`, validator `0x280f1190`) |
| 0x0E | 0x6B or 0x7E | array16 of 128 one-entry maps, one per slot: `{u8 low byte of the slot's preset file index: u32 change tag}`, the value nil when that file is empty. The tag is the store's file tag (storage.md). 515 to 1027 bytes, written to the stream straight from a 0x1E03-byte buffer, so the 512-byte reply limit does not apply (`0x280ee914`, entry writer `0x280ef534`) |
| 0x67 | 0x6B | Loads that setlist's file list and sets a batch flag (no-op if set); nil (`0x280eedf4`). *(inferred)* Brackets a bulk import |
| 0x68 | none | Clears the batch flag; nil (`0x280eee4c`). While it is set, imports 0x05 / 0x08 skip reloading the live preset |

**Presets**

| Cmd | Params | Does / replies |
|---|---|---|
| 0x04 | 0x6B or 0x7E setlist, 0x6C or 0x76 slot, [0x65 flag] | Export: the stored preset file as one str (format in preset_format.md); a marketplace preset comes from the marketplace store and needs the flag (-101 without) (`0x280f03d4`, validator `0x280f1968`) |
| 0x05 async | 0x6B, 0x6C (0..127), [0x6D], [0x7B marketplace], [0x7C bool], [0x7D u32], 0x6E str16 file **last** | Import: writes the preset file as sent (with 0x7B set: deletes the user file and writes the marketplace store), deletes the slot's raw-preset file, and reloads the live preset when it is that slot and no 0x67 batch is open. The validator already records 0x7B / 0x7C / 0x7D for the target file in the marketplace index (`0x28107904`). 0x6D is ignored (0x08 uses it). -46 when the file is larger than the store's file size; completion 0/nil or 0xFF `{0x6F}` (`0x280efffc`, validator `0x280f0aac`) |
| 0x06 async | exactly `{0x6B, 0x6C (0..127), 0x6D fixstr}`, any order | Renames the slot in the setlist index (`0x28104358`, event 0x801; the preset file holds no name); completion always 0/nil (`0x280eed6c`, validator `0x280f1bf0`) |
| 0x07 async | 0x6B, 0x6C a, 0x6C b | Swaps the two presets' places in the current setlist and rewrites the setlist file; completion always 0/nil (`0x280eed94`) |
| 0x08 async | as 0x05, plus 0x6D | Imports the preset file 0x6E to setlist 0x6B slot 0x6C (marketplace flag: marketplace store), sets the slot's name, reloads the live preset if it was written and no batch is open (`0x280ef274`) |
| 0x10 | 0x6B, 0x6C | Deletes the slot's preset, raw and marketplace files and names it "New Preset"; -21 if it has no file; nil (`0x280eed28`) |
| 0x11 | 0x52 (required) | nil, no other effect (`0x280ee62c`); a ping |
| 0x12 | 0x6B, 0x6C | `{0x6D name (a default name if none), 0x7B marketplace bool, 0x7C bool, 0x7D id}` (`0x280ef91c`) |

**Block operations**

Element records: 0x1A, 0x1B, 0x28, 0x53 and 0x54 work on the core's 0x122-byte element record, the record of
preset_format.md. On the wire it is the preset file's path entry `{0x13 kind, 0x1C entry id (u32), 0x14 body by
kind}` (`0x28101080`, writer `0x28100940`). The body parser (`0x28100064`) accepts only the body keys 9, 10, 11, 12,
0x18 and 0x1B (another key gives -3). The kind follows the position (`0x2813e2e4`): 0/20 input A (0), 9/29 output A
(1), 10/30 input B = split (2), 19/39 output B = merge (3), every other position a block (6). 7 is the looper (the
core allows one per preset), 8 is empty; 4 and 5 exist but no position maps to them. A block position takes kinds
6, 7 and 8 (`0x2813c564`).

| Cmd | Params | Does / replies |
|---|---|---|
| 0x1A = 0x2D | 0x62, [0x1A] | The element at the position as now held: `{0x0D position, 0x18 record}` (the shape of 0x28's reply), or nil when the position is empty (kind 8). 0x1A is parsed but not used (`0x280f39d8`, body `0x280f3814`, validator `0x280f6168`) |
| 0x1B = 0x27 | 0x62, 0x63 element record, [0x1A] | Sets the element: the record's kind must fit the position (-303; -44 or -307 when the core is not in its ready state). For a block (kind 6 or 7) it first looks up the user model default of the record's model or model pair (`0x281476f8`, the model-list store) and, when the stored record's kind is 6 or 7, applies it **instead of** the sent one; a never-saved model holds an empty record (kind 8), and then the sent record is applied. For seven synth-generator and sustain / feedback model ids (0x175, 0x179-0x17B, 0x243, 0x265, 0x312) it first clears record byte 0xF (body key 0x0A, the block's enabled flag). Then it refreshes favourite links and the views and replies like 0x1A (`0x280f39c0`, `0x280f3814`, `0x28147dc8`, validator `0x280f6278`). On a block whose model has a saved default, 0x1B means "load the model's saved default": use 0x28 to set a block as sent. On inputs, outputs, split and merge it sets the record as sent |
| 0x1C | 0x62 | Clears the block at the position (`0x281392f4`, which removes it from the core); if the looper view is up and that block was the looper, closes the view; refresh; nil. It selects nothing (`0x280f2704`, validator `0x280f6168`) |
| 0x1E | 0x62, 0x1A 0/1 (which model of a dual block), 0x1C parameter index (u32), 0x1D bool (true = a model parameter, false = the block's own parameter), 0x77 value (nil, bool, int or float) | Sets one parameter through the core (`0x2813abdc`; split and merge positions use their own setters), which notifies listeners when the value changed. Reply `{0x62, 0x1D, 0x1A, 0x1C (one byte), 0x77 value}` (`0x280f4b64`, validator `0x280f6694`). 0x1D must be a bool; a str value gives -2. Always send 0x1A: without it the first model is set but the reply says 0x1A 1. With 0x1D = false only blocks have parameters (split, merge, inputs and outputs give -3), and only these, all at index 0: Trails (bool, model A) on delays (block type 8) and FX Loops (types 9..0xE); Mic (int 0..15) on the legacy cabs (single cab 0xF model A, dual cab 0x10 models A and B, amp + cab 0x12 model B). Every other block type gives -3 (`0x28120b24`). Send Trails as a bool: with another type, turning the block off fails with -3 |
| 0x28 | 0x62, 0x64 block record | Sets the block (model and parameters); split models 0x100-0x102 and 0x233 at an input B set the split type; rechecks the favourite link; replies `{0x0D position, 0x18 record as now held}` (`0x280f255c`) |
| 0x29 | 0x62 (default selected), 0x3B bool (true = on, false = bypassed; default: the opposite of now) | Block on/off through `0x2813a894(preset, pos, bypassed)`; nil (`0x280f26b0`) |
| 0x2A | 0x62, 0x33 or 0x34 | Path ends. An input (0/10/20/30) takes 0x33, the input source index (below 17; `0x28141758`); an output (9/19/29/39) takes 0x34, the output destination (`0x281418e0`); other positions -30. Changing input B's source can remove row B's split (flow states 1 and 2). The index names are not mapped here; nil (`0x280f2974`) |
| 0x2B = 0x33 | 0x4B from, 0x4C to (0x4B first) | Moves the block from 0x4B to 0x4C through the core's move (`0x28138cd0`): the same column on the other row swaps the two rows' blocks; otherwise the block is moved, also to the other DSP. Then it selects the destination; -3 when the core cannot read the source's model record; nil (`0x280f39f0`, validator `0x280f69fc`) |
| 0x2E | 0x62 | Split. 10/30: copies input A's source to input B, clears input B's controllers and selects it. Positions 1-9: on a DSP in flow state 3 or 4 it first sets input B's source to 0, then moves the split there; otherwise it moves the split; nil (`0x280f2834`) |
| 0x2F | 0x62 | Merge. 19/39: re-attaches output B with destination 1. Positions 1-9: on a DSP in flow state 2 or 4 it first sets output B to 0, then moves the merge; otherwise it moves the merge; nil (`0x280f2a14`) |
| 0x34 / 0x35 | 0x4B, 0x4C | Moves the block at 0x4B one place left / right, exchanging it with its neighbour (0x4C only feeds the "changed" mark); nil (`0x280f4a34`, `0x280f4acc`) |
| 0x4E | 0x62, 0x1A 0/1 | Sets the selected block and, for a dual block, which of its models is selected (preset management `0x281043ec`, event 0x1303); it does not select in the core; nil (`0x280f27e4`) |
| 0x53 | 0x62 or 0x18 (default 1) | Copies the element at the position into the core's block clipboard (core+0x50EC, one record; `0x28139548`); nil (`0x280f32fc`, validator `0x280f73f8`) |
| 0x54 | as 0x53 | Pastes the clipboard to the position (kind must fit, -303; `0x281395e0`); with an empty clipboard (kind 8) it removes the element instead (`0x2814477c`); refresh; nil (`0x280f32fc`) |

**Status and system**

| Cmd | Params | Does / replies |
|---|---|---|
| 0x79 | 0x3F u16 | Non-zero: writes the persistent boot request (storage.md), acted on at the next restart; it does not restart. 0, or no key: deletes a pending boot request, which also ends demo mode (a pending request of 0, storage.md); nil (`0x280f348c`; `0x28110b60` / `0x28110c1c`) |
| 0x63 | none | `{0x3F: bool}` from `0x2818a32c`: true while incoming MIDI clock drives the tempo (`0x280f3d70`). Set by the clock listeners for Start / Continue (FA / FB, `0x2809086c`) and for a tempo measured from the clock (`0x28090ca0`, when clear); cleared by the Stop listener (FC, `0x28090b08`), the clock-lost listener (no clock for 0.5..1 s while running, `0x28090970`) and a change of Receive MIDI Clock (setting 13). While it is set, Global BPM / Preset BPM (15 / 16) are rerouted. [verified on a unit] A memory dump on a unit read 0 |
| 0x64 | none | `{0x66: 0 no Variax, 1 or 2 Variax present, by setting 0x4E}` (`0x280f3ec4`) |
| 0x65 | none | `{0x6D: Preset Variax Model name}` (setting 0x2D, up to 16 characters; `0x280f3e04`) |
| 0x00 | none | Streams Globals file 3 as one str (`0x280ee684`): the 8 setlist names (storage.md). [verified on a unit: a read-only query, FINDINGS 2026-12-01] |

## Open questions

- An HX Edit USB capture would settle what the firmware cannot show: when HX Edit sends 0x2E / 0x2F (drag a split
  and a merge), 0x66, 0x67 / 0x68 and 0x0E (a setlist import, a connect); whether it sends 0x22, 0x1B, 0x4B, 0x53 /
  0x54 and 0x79, and with what; which favourite commands it uses and what it puts in 0x72's key 0x44; whether
  0x6D-0x6F are its user-model-default commands; and whether the 31-character IR name cut is its own (rename an IR
  with a long name).
- How the user-model-default ids (0..0x340) map to the model database's 863 table positions (model_db.md, ui.md):
  reading the id lookups the store set-up uses (`0x2813e7ac`, `0x281380f4`) would settle it.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2000388c` | usbBulk_init | H | M0; struct 0x200081a0: IPC chan 3, IN 0x81, OUT 0x01, 512-B packets |
| `0x2807d45c` | ctrlAssignInsp_paintSnapshotControl | H | Snapshot\nControl knob: On when the controller entry's flag (+0x40 kind 0, +0x32 kind 1) is 0, Off when 1; only for sources 4..18 |
| `0x280835c4` | globalEq_pageTable | H | u16\[18\] setting ids for 3 pages x 6 knobs: 0xbe..0xca then 0x17e |
| `0x2809086c` | app_onClockStart | H | clock list 0 listener: MIDI Start / Continue (FA / FB) on a port allowed by Receive MIDI Clock (mirror 0x28188e98: 1 port 1, 2 port 0, 3 both): 0x2818a32c = 1, posts 0x411b on change |
| `0x28090970` | app_onClockLost | H | clock list 2 listener: clock lost (no F8 for 0.5..1 s while running): same body as 0x28090b08 |
| `0x28090b08` | app_onClockStop | H | clock list 1 listener: Stop (FC): 0x2818a32c = 0, posts 0x411b on change, sends the stored preset or global tempo again |
| `0x28090ca0` | app_onClockTempo | H | list 3 listener: BPM float from F8 timing, clamped to 20..max; sets 0x2818a32c if clear; sends tempo bracketed by 0x28148154 |
| `0x28093f08` | appBgModelCache_tick | H | Class-3 tick listener: every 5th tick, when 0x28185321 is set and the sweep is not paused, preloads entry 0x2818f858++ (0x2813b398); a negative result ends the sweep |
| `0x2809be54` | ir_sendSlotToDsps | H | DSP msg 0xf0 to both DSPs |
| `0x2809bf18` | irStore_write | H | emulated import: copy 1 first (seq 1), MD5 correct; wrong checksum -> raise -3, nothing written, returns 0 |
| `0x2809f70c` | bypassAssign_behaviourNames | H | u32\[3\] string pointers indexed by kind-2 entry +0x36: 0 Toggle, 1 Heel Down, 2 Toe Down |
| `0x280a170c` | ccModel_setValue | H | (model, slot, type, idx, delta): value += delta within the type's limits; 0/1 on a footswitch slot's kind 0x0d / 0x15 field also sets momentary |
| `0x280a2b74` | cc_typeName | H | (cc, type) -> 0x280a3ae8 + 10*type: 22 Command Center type names |
| `0x280a34c0` | ccModel_typeAllowed | H | slot 0-5: types 0,8,0x12-0x14 + table; 6-18 (footswitches 1-13): 0,1,2,4,5 + table; 19-23: 0,3,10 |
| `0x280a3ae8` | cc_typeNames | H | 22 Command Center type names, 10 bytes each |
| `0x280a80fc` | ctrl_findParamEntry | H | (ctrlModel, position, modelB, -, paramWord, paramByte, *index): first used kind-0 entry matching; returns entry (model+0x14C+0x48*i) or 0 |
| `0x280aa158` | ctrl_serializeAssign | H | assignment -> msgpack map {0 src,1 cc,2 min,3 max,4 kind,5 pos; kind0 6 param ref,7 A/B,13 snapCtl; kind1 8 setting id,13; kind2 9 thr,10 wait,11 state,12 behaviour} |
| `0x280ae6d8` | editInsp_onKnob | H | edit inspector knob handler: turns, snapshot-assign step, Snapshot Bypass knob, favourite reorder, joystick model change |
| `0x280b1b08` | svc0_debugLog | H | service 0: 0xBC -> {'#',len,ff,0,0,0}+last log line if pending; 0xBB end; else '"FILL' |
| `0x280b1d30` | favorites_addFromBlock | H | copies a block (HelixCore_281384b0, 0x122 B) plus its footswitch and two controller assignments into entry idx, saves |
| `0x280b2af4` | favorites_insertEntry | H | (store, record, name, index, overwrite): copies the whole 0x150-byte record (byte +0 kept), shifts on insert, writes the index into +0x2d..+0x30, bumps the count at +0xa800, saves (0xa808 bytes); -10 unless the block record kind (+0x2c) is 6 or 7 |
| `0x280c11b8` | fsStomp_parseNode | H | preset node map: key 0 type, 1..9 by jump table 0x280c1246, 0x5e u16 -> +0x10; stores j at +8 |
| `0x280db14c` | snapshot_setBlockFollows | H | (model, pos, flag): model+0x16ac\[pos\]=flag, copies live block on/off into all 8 records, hdi event 0xe02, notify 0x4411a if changed (editor cmd 0x66, edit inspector) |
| `0x280dbc54` | snapshot_rename | H | (model, n, name): copies the first 10 characters into snapshot n's name |
| `0x280e9014` | appEditServer_selectService | H | svc=body\[0\] (<=6), calls the open hook or echoes svc |
| `0x280e916c` | svc5_handler | H | returns the length: later service-5 data is consumed and ignored |
| `0x280e9174` | svc5_identityOpen | H | service 5 open hook: only svc 5; reply 24 B {u8 5, 'P21\0', 0..., u32 *(0x282c5808) @+0xc, u32 0x03800020 @+0x10, u32 0x07d01f5e @+0x14} |
| `0x280e9374` | svc3_openHook | H | service 3 (updater) open hook: only svc 3, else -3 |
| `0x280e9384` | svc3_handler | H | service 3 data handler: runs 0x281136d0, on error 0x28114d18 |
| `0x280e9888` | usbRequests_workerTask | H | waits on its job semaphore (untimed), pops one job, runs it to the end; jobs run one at a time |
| `0x280e9b3c` | bandstationMsgServer_session | H | server+0x1e8 mask: no store to it anywhere (scan of every str #0x1e8 / port+0x1e0); servers are bss (0x281bb7d0 0xED, 0x281bbcdc 0xEF, 0x281c66d0 0xF0) so the mask is 0 and the port tag is never enforced \[M\] |
| `0x280ea1bc` | svc1_cmdOpen | H | {b1 file, b5 store}: registry store (set up if absent); read mode 0, write mode 1; mode 5 raw stream |
| `0x280ea294` | svc1_cmdListStores | H | reply {u8 idx, u8 len, name} per used registry entry |
| `0x280ea880` | svc1_cmdSize | H | u32 size: write mode echo, mode 5 whole-dump size, else file size (rjfs_size) |
| `0x280ea9f0` | svc1_cmdDumpChunk | H | mode 5: next chunk (<= b1..4, cap 0x138d) of msgpack array of every file as str |
| `0x280eac14` | svc1_usbFileManager | H | service 1: byte commands 0, 1, 2, 3, 4, 0x10, 0x80 and transfer modes 0x20 / 0x40 / 5 / 0x90 over the store registry |
| `0x280eb594` | svc4_handler | H | returns 0: data sent on the notify stream is ignored |
| `0x280ed4e4` | usbSession_acquire | H | (mode, &cur): sets 0x281c910a, UI input lock 0x28177adc=1 (0x2808c298), MIDI rx off (0x28110668(0)); -32 if another mode holds it |
| `0x280ed524` | usbSession_release | H | clears the mode, MIDI rx on, UI input lock off (0x2808c2a4); only caller the 0xFE path |
| `0x280ed960` | usbReply_send | H | (stream,seq,status,payload or NULL,len) |
| `0x280edac0` | usbReply_sendError | H | (stream,seq,err) -> status 0xFF {0x6f:err} |
| `0x280edbc4` | usbReply_sendOkNil | H | (stream,seq) |
| `0x280edcf8` | usbNotify_sendCompletion | H | {0x69:1 or 0x14, 0x6a:{seq,status,result}} on notify |
| `0x280ee19c` | lib_registerCommand | H | table 0x281c927c, 0x14 B per command, index < 0x7c |
| `0x280ee2a8` | usbSvc_dispatch | H | parses {0x66, 0x64, 0x65}, runs the validator, then the sync handler or queues the async job; 0xFF / 0xFE session pseudo-commands |
| `0x280ee594` | libCmds_registerAll | H | inits 0x280f0528 + librarian ids; repo trampoline site |
| `0x280ee62c` | libcmd11_ping | H | sync, requires {0x52: x} (validator 0x280f0d84, else -3); reply nil |
| `0x280ee684` | libcmd00_readGlobalsFile3 | H | sync, no params: streams Globals file 3 (the 8 setlist names) as one msgpack str |
| `0x280ee718` | libcmd01_getPresetNames | H | librarian/editor 0x01 {0x6b setlist, \[0x65\]}: array16 of 128 {u16 index: name} or, with 0x65, {index: {0x6d,0x7b,0x7c,0x7d}} |
| `0x280ee7b8` | libcmd02_writeSetlistFile | H | async {0x6b, 0x65, 0x6e last}: writes the setlist file whole, reloads the current setlist (0x28106104) and the transfer cache (0x28105ca0), posts 0x302 |
| `0x280ee8ec` | libcmd03_renameSetlist | H | async: 0x281042fc -> 0x28105538 copies 16 chars into the setlist names (Globals file 3) unless unchanged; completion always 0/nil |
| `0x280ee914` | libcmd0e_getSetlistFileTags | H | sync {0x6b / 0x7e}: streams array16 of 128 {file index low byte: change tag, or nil when empty} |
| `0x280eea2c` | lib_cmdIrImport | H | librarian cmd 9, chunked; buffer 0x281cf23c, record 0x281d26ac |
| `0x280eed28` | libcmd10_clearPreset | H | sync {0x6b, 0x6c}: deletes the slot's preset, raw and marketplace files and names it New Preset; -21 without a file |
| `0x280eed6c` | libcmd06_renamePreset | H | async: preset_renameInSetlist (0x28104358) for (0x6b, 0x6c), event 0x801; completion always 0/nil |
| `0x280eed94` | libcmd07_swapPresets | H | async {0x6b, 0x6c a, 0x6c b}: swaps two presets in the current setlist and rewrites its file; completion 0/nil |
| `0x280eedf4` | libcmd67_beginSetlistBatch | H | sync {0x6b}: when the batch flag (+0x454) is clear, loads that setlist's file list and sets it; imports 0x05 / 0x08 then skip the live reload |
| `0x280eee4c` | libcmd68_endSetlistBatch | H | sync, no params: clears the batch flag; reply nil |
| `0x280eeea4` | libcmd69_listStores | H | sync, no params: array of 10 {0x6d registry name}; boot order 0 Globals, 1 IR, 2 Presets, 3 Raw Presets, 4 Factory Presets, 5 Setlists, 6 Factory Setlists |
| `0x280eeee4` | libcmd6b_exportStoreFile | H | sync {store 0x6b / 0x7e (0-3 or 5), file 0x6c or 0x76}: one store file as a str |
| `0x280eef6c` | libcmd6d_readUserModelDefault | H | sync {0x40 id, \[0x69, 0x6a\]}: 0x6a 0 reads store A at id x 0x122, else the pair's record from store B; replies the record |
| `0x280eefa4` | libcmd6f_clearUserModelDefault | H | sync {0x40 \[, 0x69, 0x6a\]}: writes an empty record (kind 8) for the id or the pair; nil |
| `0x280eefd4` | libcmd72_storeFavorite | H | sync {0x76, 0x22 record, \[0x1f\], \[0x6d last\]}: overwrite, insert or append (-9 full, -10 wrong kind); stores the record whole, 0x44 byte included |
| `0x280ef054` | libcmd78_moveFavorite | H | sync {0x76 from, 0x4c to, \[0x1f insert\]}: copies entry from->to (insert or overwrite), deletes the original, fixes preset links and numbering; reply nil or error |
| `0x280ef16c` | libcmd73_swapFavorites | H | sync {0x76 a, 0x4c b}: exchanges two favourites, saves, posts preset-mgmt event; reply nil; out of range -> status 0xFF with error code 0 (nil result) |
| `0x280ef1c8` | libcmd74_deleteFavorite | H | sync {0x76 idx}: deletes the entry, shifts the rest down, unlinks/decrements preset blocks' favourite links, renumbers, saves; reply nil; error -> status 0xFF code 0 |
| `0x280ef23c` | libcmd75_renameFavorite | H | sync {0x76 idx, 0x6d name last}: copies up to 17 B of the name into the entry, saves; reply nil |
| `0x280ef274` | libcmd08_importPresetAndName | H | async: as 0x05 and also sets the slot's name 0x6d in the setlist index (0x28104358) |
| `0x280ef428` | libcmd71_getFavorite | H | sync {0x76}: the full favourite map; nil past the count |
| `0x280ef488` | libcmd6e_writeUserModelDefault | H | sync {0x63 record}: ids from the record; one model to store A, a pair to store B; echoes the record |
| `0x280ef4dc` | libcmd6a_exportStore | H | sync {0x6b/0x7e store}: store must be 0-3 or 5 (user stores) else -46; streams every file as an array of str (0x280ede04) |
| `0x280ef534` | libcmd0e_entryWriter | H | 0x0E entry: {0xcc low byte of file index: 0xce tag (rjfs_fileTag) or nil if empty}; first entry writes array16 128 |
| `0x280ef5e0` | libcmd70_listFavorites | H | sync: array of {0x76 index, 0x40 model, 0x69 second model or -1, 0x6d name} |
| `0x280ef830` | libcmd6c_storeInfo | H | sync {0x6b/0x7e store}: same check; reply {0x6d name, 0x7f number of files} |
| `0x280ef91c` | libcmd12_getPresetAttrs | H | sync {0x6b, 0x6c}: reply {0x6d name (a default name if none), 0x7b marketplace bool, 0x7c bool, 0x7d id} |
| `0x280efffc` | libcmd05_importPreset | H | async: writes the preset file (0x7b: marketplace store), deletes the raw preset, reloads the live preset when it is that slot and no batch is open |
| `0x280f03d4` | libcmd04_exportPreset | H | sync {0x6b/0x7e, 0x6c/0x76, \[0x65\]}: marketplace preset without 0x65 -> -101; streams the preset file (marketplace store for marketplace presets) as one str |
| `0x280f07d4` | libval_modelList | H | 0x40 -> ctx+0x10 u16; 0x69 -> +0x12 (0x341 for 0x6e); 0x6a -> +0x136; 0x63 block record -> +0x14 (0x6e only, else -3) |
| `0x280f0aac` | libval_presetFile | H | validator of 0x05 / 0x08: 0x6b, 0x6c, 0x6d, 0x6e str16 (last), 0x7b, 0x7c, 0x7d; records the marketplace info |
| `0x280f0e84` | libval_setlistQuery | H | validator of 0x01: 0x6b setlist and an optional 0x65 flag |
| `0x280f1004` | libval_setlistFile | H | fixmap 3 exactly: 0x6b (< setlist count) -> +0x10, 0x6e str16 -> len +0x12 / offset +0x14 (must be last), 0x65 -> +0x16 (default 2); 0x6b and 0x6e required |
| `0x280f1190` | libval_setlistRename | H | fixmap 2 exactly: 0x6b (< count) -> +0x10; 0x6d str -> name offset +0x12; name must be last (-3 otherwise) |
| `0x280f12fc` | lib_validateIrImport | H | validator of 0x09: 0x70 slot, 0x6d name, 0x71 sum, 0x72 channels 1..2, 0x73 class 1..3, optional 0x7b..0x7d, 0x6e samples (str16, last) |
| `0x280f1968` | libval_position | H | created; map <=5 keys: 0x6b (<setlists) or 0x7e -> ctx+0x10; 0x6c (<128) or 0x76 -> +0x14; 0x65 -> +0x18; both halves required (-3) |
| `0x280f1bf0` | libval_presetRename | H | fixmap 3 exactly, any order: 0x6b (< count) -> +0x10, 0x6c (< 128) -> +0x11, 0x6d str -> offset +0x12 (body skipped) |
| `0x280f1dc0` | libval_presetPair | H | fixmap 3 only: 0x6b -> ctx+0x10 and +0x18; first 0x6c -> +0x14, second 0x6c -> +0x1c; all three required |
| `0x280f2114` | libval_favorite | H | favourite validator: 0x76 / 0x4b index, 0x4c second index, 0x22 record, 0x1f insert flag, 0x6d fixstr name (last) |
| `0x280f228c` | edCmds_registerAll | H | editor ids (0x280f4fe4..0x280f5dbc, 0x280f5914) |
| `0x280f2464` | edcmd19_setGlobal | H | sync: setting_set(id, value, source 5); ids 0x0f Global BPM / 0x10 Preset BPM bracketed by 0x28148154(preset,1/0); reshows the view in one mode; nil |
| `0x280f24f8` | edcmd48_setGlobalEqOn | H | sync {0x3f bool}: setting 0xcb (Global EQ on/off); nil |
| `0x280f255c` | edcmd28_setBlock | H | sync {0x62, 0x64 record}: sets the block as sent; split models at an input B set the split type; reply {0x0d, 0x18 record} |
| `0x280f26b0` | edcmd29_setBlockEnabled | H | sync {0x62, 0x3b true = on}: 0x2813a894(preset, pos, bypassed = !0x3b); nil |
| `0x280f2704` | edcmd1c_clearBlock | H | editor 0x1C {0x62 pos}: removes the block (helixCore_clearBlock 0x281392f4); closes the looper view if it was the looper; nil |
| `0x280f27e4` | edcmd4e_setSelectedBlock | H | sync {0x62 pos, 0x1a half}: 0x281043ec(pos, half) sets the selected block and dual-block half (half > 1 -> 0), posts event 0x1303; nil |
| `0x280f2834` | edcmd2e_moveSplit | H | sync {0x62}: 10/30 copy input A's source to input B, clear its controllers, select it; else in flow state 3/4 set input B to 0 first, then move the split (0x28139e14) |
| `0x280f2974` | edcmd2a_setPathEnd | H | sync {0x62, 0x33 / 0x34}: inputs take 0x33 (0x28139ac0), outputs 0x34 (0x28139c4c); other positions -30 |
| `0x280f2a14` | edcmd2f_moveMerge | H | sync {0x62}: 19/39 re-attach output B and select it; else in flow state 2/4 set output B to 0 first, then move the merge (0x2813a2a8) |
| `0x280f2b50` | edcmd21_getSwitchData | H | sync {0x66 n 1..13}: reply {0x66 n-1 (0-based), 0x41 momentary, 0x6d label or nil, 0x42 colour or nil, 0x43 nodes or nil} |
| `0x280f2be0` | edcmd22_setSwitchData | H | sync: writes ctx+0x14 into switch n-1 with 0x280f9d30 (which expects the 0x21 switch layout, not the node layout the validator fills: the two do not match); refresh; nil |
| `0x280f2c3c` | edcmd23_clearFootswitch | H | sync {0x66 n}: footswitch n-1: removes its 8 stomp assignments, clears its label/customisation fields, clears Command Center slot n+5; reply nil |
| `0x280f2c78` | edcmd31_ccSetSlot | H | sync {0x18 slot, 0x4d type, 0x4e values / 0x51 value}: sets the slot's message type and values (0x2809faa8), refreshes; reply nil |
| `0x280f2cbc` | edcmd32_ccClearSlot | H | sync {0x18 slot}: clears the slot (type none), focuses the CC view on it; reply nil |
| `0x280f2d00` | edcmd44_ccSetValue | H | sync {0x18 slot, 0x4d type (must equal the slot's, else -30), 0x1c value index, 0x51 value}: 0x280a170c sets that value (clamped by type); nil |
| `0x280f2d9c` | edcmd5c_5f_ccClipboard | H | Command Center clipboard: 0x5c copy all, 0x5d paste all, 0x5e copy one slot, 0x5f paste into a slot |
| `0x280f2e48` | edcmd38_assignBlockToSwitch | H | sync {0x66 fs 0-based, 0x62/0x18 pos}: fsStomp_assignBlockBypass(model, fs, pos, 1) (moves it from any other switch; -31 full / looper on FS12); refresh; nil |
| `0x280f2eac` | edcmd39_unassignBlockFromSwitch | H | sync {0x66 fs, 0x62/0x18 pos}: finds the switch holding the block (0x280bd8a8); removes the node only if it is that switch; nil always |
| `0x280f2f08` | edcmd3a_setSwitchMomentary | H | sync {0x66 fs, 0x41 0/1}: 0x280be1c8 sets slot+8, tells Command Center slot fs+6, marks preset changed; nil |
| `0x280f2f48` | edcmd3b_setSwitchLabel | H | sync {0x66 fs, 0x6d fixstr <=16 chars}: custom label text + label flag 1; nil |
| `0x280f2f88` | edcmd3c_clearSwitchLabel | H | sync {0x66 fs}: label flag 0 (auto label again); nil |
| `0x280f2fb8` | edcmd3d_setSwitchColour | H | sync {0x66 fs, 0x42 colour 0..11}: custom colour + colour flag 1; nil |
| `0x280f2ff8` | edcmd3e_clearSwitchColour | H | sync {0x66 fs}: colour flag 0 (auto colour); nil |
| `0x280f302c` | edcmd41_42_setAssignMinMax | H | editor 0x41 / 0x42: copies the u32 of 0x77 into min (+0x1c) / max (+0x24); type byte unchanged; nil |
| `0x280f3098` | edcmd7b_setSnapshotControl | H | editor 0x7B: Snapshot Control flag (0 = On) at +0x40 (param) / +0x32 (setting) from 0x81; marks preset edited; nil |
| `0x280f311c` | edcmd40_setAssignCc | H | editor 0x40: sets the assignment's CC number (+0x14) from 0x47; bypass targets use the MIDI-bypass entry; nil |
| `0x280f3194` | edcmd60_setBypassThreshold | H | editor 0x60 (bypass target): entry +0x31 = 0x5f threshold %; nil |
| `0x280f31e0` | edcmd61_setBypassWait | H | editor 0x61 (bypass target): entry +0x32 u16 = 0x60 wait ms; nil |
| `0x280f3224` | edcmd7a_setBypassBehaviour | H | editor 0x7A (bypass target): entry +0x36 = 0x80 behaviour; nil |
| `0x280f32fc` | edcmd53_54_blockClipboard | H | sync, by id: 0x53 copies the element at pos into core+0x50ec (0x28139548); 0x54 pastes it to pos (0x281395e0) and refreshes; nil |
| `0x280f337c` | edcmd56_setGlobals | H | pauses the sweep for the Globals write and returns -0x74 while the sweep is not done |
| `0x280f348c` | edcmd79_bootRequest | H | sync {0x3f u16}: non-zero writes the persistent boot request (0x28110b60; used at the next restart, no restart now); 0 or no key deletes it (0x28110c1c); nil. |
| `0x280f34ec` | edcmd58_selectSnapshot | H | sync {0x5c}: snapshotModel select; reply nil or error |
| `0x280f3538` | edcmd66_setBlockSnapshotBypass | H | sync {0x62, 0x3b}: 0x280db14c sets the block's Snapshot Bypass flag and copies its on/off into all 8 snapshots; nil |
| `0x280f3570` | edcmd59_renameSnapshot | H | sync {0x5c, 0x6d}: sets the snapshot name; reply nil |
| `0x280f35ac` | edcmd62_setSnapshotColor | H | sync {0x5c n, 0x42 0..11}: colour byte at snapshot record +0x2c4, the snapshot's footswitch LED colour |
| `0x280f35e8` | edcmd5a_5b_snapshotCopyPaste | H | sync, no params: 0x5a copies the current snapshot to the clipboard (+0x16dc); 0x5b pastes it into the current snapshot and re-selects it; reply nil |
| `0x280f372c` | edcmd76_applyFavoriteToBlock | H | sync {0x76, 0x62}: loads the favourite into the block (-19 if the model is unavailable), links it, restores its footswitch and controllers |
| `0x280f3780` | edcmd77_saveBlockAsFavorite | H | sync {0x76, 0x62, \[0x6d\], \[0x1f\]}: saves the block, its footswitch and up to 2 controller assignments as a favourite (byte +0 = 0) |
| `0x280f3814` | edcmd_blockRecordBody | H | uses the model default record only when its kind is 6/7, else the sent record; clears +0xf for 7 model ids |
| `0x280f39c0` | edcmd1b_27_setBlockRecord | H | sync {0x62 pos, 0x63 record}: set element (see 0x280f3814); ids 0x1b and 0x27 are the same entry |
| `0x280f39d8` | edcmd1a_2d_getBlockRecord | H | sync {0x62 pos}: reply {0x0d pos, 0x18 block record} or nil if empty; ids 0x1a and 0x2d are the same entry |
| `0x280f39f0` | edcmd2b_moveBlock | H | editor 0x2B = 0x33 {0x4b from, 0x4c to}: helixCore_moveBlock then selects the destination; nil |
| `0x280f3cbc` | edcmd4a_setGlobalEqParam | H | sync {0x76 i, 0x77 v}: sets setting 0xbe+i (raw id when i >= 14); refresh; nil |
| `0x280f3d2c` | edcmd43_ccSetSlot | H | same code as 0x31: {0x18 slot, 0x4d type, 0x4e values / 0x51 value}: 0x2809faa8; nil |
| `0x280f3d70` | edcmd63_getMidiClockFlag | H | sync, no params: reply {0x3f: bool 0x2818a32c}, true while incoming MIDI clock drives the tempo |
| `0x280f3e04` | edcmd65_getVariaxModelName | H | sync, no params: reply {0x6d: text of setting 0x2d 'Preset Variax Model' (<=16 chars)} |
| `0x280f3ec4` | edcmd64_variaxInfo | H | sync, no params: reply {0x66: 0 no Variax, 1 Variax + setting 0x4e == 0, 2 Variax + setting 0x4e != 0} |
| `0x280f3f8c` | edcmd18_getGlobal | H | sync {0x76 id}: reply {0x76 id (u16), 0x77 value} |
| `0x280f4054` | edcmd4c_getGlobalEq | H | sync, no params: {0x3f on (0xcb), 0x37 array of 13 values = settings 0xbe..0xca} |
| `0x280f4150` | edcmd4d_resetGlobalEq | H | sync: resets settings 0xbe..0xcb to defaults, then replies as 0x4c |
| `0x280f41b0` | edcmd49_getGlobalEqParam | H | sync {0x76 i}: reply {0x76 i, 0x77 setting 0xbe+i (raw id when i >= 14), 0x3f Global EQ on} |
| `0x280f42f0` | edcmd55_getAllGlobals | H | sync: one str holding the five Globals sets (0x96.., 0xbe.., 0..0x88, 11 model-list records, 0xfa..), streamed |
| `0x280f451c` | edcmd24_getControllerAssign | H | reply = 0x280aa158 map; for kind 0 min/max replaced by the parameter's full range; bypass CC from the MIDI entry |
| `0x280f4730` | edcmd4b_resetSetGlobalEqParam | H | sync {0x76 i, 0x77 v}: resets setting 0xbe+i to its default (0x28150930), then sets v; replies like 0x49 |
| `0x280f48bc` | edcmd30_ccGetSlot | H | sync {0x18 slot}: reply {0x18 slot, 0x4d type, 0x4e \[value bytes\]} |
| `0x280f4a34` | edcmd34_nudgeBlockLeft | H | sync {0x4b pos, 0x4c (only for the changed-mark)}: moves the block at pos to pos-1 (0x28139144, exchange with the neighbour); reply nil |
| `0x280f4acc` | edcmd35_nudgeBlockRight | H | as 0x34 but to pos+1 (0x28138f94) |
| `0x280f4b64` | edcmd1e_setParam | H | sync: helixCore_setParam(preset, pos, {model sel, index, model-param flag}, value); reply {0x62, 0x1d, 0x1a (1 unless sel -2), 0x1c (one byte), 0x77 value} |
| `0x280f5560` | edcmd25_body | H | set assignment by kind; bypass: unassign footswitch, ctrl_assignBypass, EXP behaviour, optional MIDI-CC bypass entry (src 18, 5, 300) |
| `0x280f5854` | edcmd25_setControllerAssign | H | editor 0x25 and 0x3F: tail-calls the body 0x280f5560 (assign by target kind) |
| `0x280f5f54` | edval_getGlobal | H | params must be exactly fixmap 1 {0x76 id}; id < 0x17e -> ctx+0x10 else -3; any other shape returns 0 leaving id 0 |
| `0x280f5fbc` | edval_setGlobal | H | fixmap 2 required: 0x76 id (< 0x17e) -> +0x10, 0x77 bool/int/float -> typed +0x14; both required (-3); the jump table on ids 0x0e..0x1e only reloads the same id |
| `0x280f6168` | edval_blockPos | H | 0x62 pos -> ctx+0x10; 0x1a 0/1 -> +0x14 (default 0; at pos 19 1 when the core's element state is 2); other keys -3. Used by 0x1a 0x1c 0x2d 0x2e 0x2f 0x4e |
| `0x280f6278` | edval_blockRecord | H | 0x62 pos -> +0x10; 0x1a -> +0x14; 0x63 block record -> +0x18 (0x28101080: key 0x13 kind -> +0, key 0x1c u32 -> +1, key 0x14 body -> +5); other keys -3 |
| `0x280f6478` | edval_blockEnable | H | validator of 0x29/0x66: 0x62 pos -> ctx+0x10 (default selected block); 0x3b true/false -> +0x14 (default = !current enabled) |
| `0x280f6694` | edval_setParam | H | validator of 0x1e: 0x62, 0x1a 0/1, 0x1c u32 index, 0x1d bool (true model parameter, false block parameter), 0x77 typed value |
| `0x280f689c` | edval_footswitchNum | H | validator of 0x21/0x23: params {0x66: n} with n 1..13 -> ctx+0x10 (else -3); no map -> 0 |
| `0x280f6900` | edval_switchData | H | 0x66 n (1..13 else -3) -> +0x10; 0x46 -> parsed by 0x280c11b8 into ctx+0x14 (needs 0x66 first); other keys -3 |
| `0x280f69fc` | edval_blockMove | H | validator of 0x2B/0x33/0x34/0x35: 0x4b -> ctx+0x10 and +0x14, 0x4c -> +0x14 (last key wins: send 0x4b first) |
| `0x280f6ad0` | edval_footswitchOps | H | validator of 0x38-0x3e: 0x66 switch 0..12, 0x62 or 0x18 position, 0x41, 0x6d, 0x42; other keys -3 |
| `0x280f6cb0` | edval_commandCenter | H | 0x18 slot (< 24), 0x4d type (< 22), 0x4e value bytes or 0x51 one value, 0x1c index |
| `0x280f6e54` | edval_controller | H | controller validator: target 0x62 / 0x18 with 0x1c (parameter), 0x5e (setting) or neither (bypass); 0x4a, 0x47, 0x5f, 0x60, 0x80, 0x81, 0x77 |
| `0x280f71a8` | edval_globalEq | H | validator of 0x48-0x4d: 0x76 -> +0x10 (one byte), 0x77 -> +0x14 typed value, 0x3f -> +0x1c; other keys -3 |
| `0x280f73f8` | edval_blockPosDefault1 | H | 0x62 or 0x18 pos -> +0x10, default 1; other keys -3; for 0x53/0x54 |
| `0x280f74c4` | edval_globalsBlob | H | fixmap 1 {0x6e str16} only: length -> +0x10, data offset -> +0x12; anything else -3 |
| `0x280f76a0` | edval_snapshot | H | 0x5c snapshot -> ctx+0x10 (<8 else -3); 0x6d str -> copied to +0x14 (17 B); 0x42 -> +0x25 (0..11 else -3) |
| `0x280f7918` | edval_favoriteBlock | H | 0x76 favourite idx -> ctx+0x10; 0x62 block position -> +0x14; 0x1f -> +0x1a insert flag; 0x6d fixstr name (offset +0x18, must be last) |
| `0x280f9260` | stompSerializer_switch | H | (changed) builds editor 0x21's reply for switch n from the staging copy 0x281db398 (node entries 0x3c bytes): +0x1c element kind, +0x30 DSP -> key 0x38, +0x34 row / A-B -> 0x39 / 0x33 / 0x34, +0x38 column -> 0x76 |
| `0x280f9d30` | fsStomp_writeSwitchRecord | H | (model, fs, rec): momentary +0, label flag +1, label +2, colour flag +0x13, colour +0x14, count +0x15, nodes at +0x18 step 0x3c -> slot and node list |
| `0x280fac64` | globalSerializer_decodeSet | H | 0x56: decodes one set's {id: value} entries and stores each by its id |
| `0x280fad4c` | globalSerializer_applyAll | H | 0x56 apply: sets 0..4; then setting_setById for every main id except 34, 45; error -> main defaults |
| `0x28100064` | signalFlow_unpackBlockBody | H | reads the block body keys 9, 10, 11, 12, 24, 27 (27 = IR MD5: remaps the slot by MD5) |
| `0x28100940` | signalFlow_packEntry | H | writes one path entry {19 type, 28 id, 20 body} for types 0-8 |
| `0x28101080` | signalFlow_unpackElementRecord | H | block/element record msgpack -> 0x122-B record: 0x13 kind (0 in A,1 out A,2 split,3 merge,4,5,6 block,7,8 empty), 0x1c u32 at +1, 0x14 body by kind (6: 0x28100064) |
| `0x28101234` | favorite_unpackRecord | H | parses a favourite record map (editor key 0x22) into a zeroed 0x150-byte record: 0x6D name -> +1 (16 chars), 0x76 index -> out, keys 0x20..0x44 through the jump table 0x28101354; key 0x44 (case 0x281013e8) stores its byte at record +0 |
| `0x28104358` | preset_rename | H | renames in the setlist file only (the preset file holds no name) |
| `0x281043ec` | select_block | H | (pos, row): stores the selection and posts preset-manager message {3, 0x13, new pos, old pos, row, old row} |
| `0x28105ca0` | setlist_reloadTransfer | H | same for the 'Transfer Setlist' cache 0x281ebf58+0x254 |
| `0x28106104` | setlist_reloadCurrent | H | reads the current setlist file list (128 x {u32 file, name\[32\]}) into 0x281e8f58+0x1d0; resets order; event 0x100 |
| `0x28107904` | presetMarket_setInfo | H | (file, flag, b, c) -> 0x28102ddc stores {u32 c, u32 b, u16 flag} in the marketplace index file + bitmap bit |
| `0x28109430` | log_printf | H | %02d/+task id + text (<=0x80) into 0x281ffdc0 when 0x281fdd99 set; len 0x28200054, pending flag 0x28200058; also queued to a ring 0x281ffda0 |
| `0x28109f84` | msgRouter_rxTask | H | splits a transfer into messages (pad 4), routes by dst/mask |
| `0x2810abd4` | msgStreamPort_txJob | H | TaskManager job: header {flags<<24 / seq<<8, ack}; DATA when queued, control flags from +0x1c3; reloads heartbeat countdown on each send |
| `0x2810b24c` | msgStreamPort_rxHandler | H | port callback: event 4 = 200 ms tick (heartbeat countdown +0x1cc, rx timeout +0x1d8 -> state -0x1c); event 0 = packet (SYN/FIN/DATA/WIN/HB, seq must be +1) |
| `0x2810f3cc` | bulkUsb_onIpcRx | H | M4 IPC channel 3 handler: reads the payload and passes it to usbLink_rx |
| `0x28110668` | midi_setRxEnabled | H | switches MIDI input dispatch on / off (0x28110744); session 0xFF passes 0, 0xFE 1; the updater's begin callback also passes 0 |
| `0x28110b60` | bootFlag_write | H | writes the boot request value (editor 0x79 non-zero, 0x57, the install's end with 1, keys 0x22 + 0x26 with 0 = demo mode) |
| `0x281136d0` | fwUpdate_protocol | H | service-3 update protocol: 1 version, 2 begin, 3 info, 4 query, 5 select (one-good-copy rule), 6 blank header, 7 chunk, 8 abort, 9 read-back + commit header (+ image check for types 2 / 3), 10 end, 13 total size |
| `0x28114870` | fwUpdate_beginCb | H | updater begin callback: sets the UI input flag 0x28177adc and turns MIDI input off |
| `0x28120b24` | appDsp_setParam | H | (added) block-parameter branch (model flag 0): element kind 1 only (else -3); index < count; types 0xF/0x10/0x12 index 0 stores Mic and reloads the mic (0x2811e13c); ... |
| `0x281380f4` | core_modelIsCab | H | (modelId): 0x2813e7c4(id, 0): true for block types 0x0F (legacy cab) and 0x1F / 0x20; ids above 0x340 or without an entry give false |
| `0x28138cd0` | helixCore_moveBlock | H | (h, from, to): the same column on the other row swaps the two rows' blocks; otherwise moves the block, also to the other DSP |
| `0x281392f4` | helixCore_clearBlock | H | (h, pos): removes the block (0x2814477c) and posts the removal and any split / merge / flow-state notices |
| `0x28139548` | helixCore_copyToClipboard | H | (preset, pos): reads the element record (0x2813f9ec) into the core's clipboard core+0x50ec (0x122 B) |
| `0x281395e0` | helixCore_pasteFromClipboard | H | (preset, pos): kind must fit (-303); an empty clipboard (kind 8) removes the element (0x2814477c); else applies the record |
| `0x2813a894` | helixCore_setBlockBypassed | H | (h, pos, bypassed): 1 = off; notice 0x1105 {pos, bypassed} |
| `0x2813abdc` | helixCore_setParam | H | (h, pos, query {sel, paramIdx, kind}, packed5): sel -2 at a split / join position sets split / join parameters (notices 0x1506 / 0x1606); otherwise helixCoreInt_setBlockParam 0x2813f3f4 and notice 0x1406 when the value changed |
| `0x2813c564` | helixCore_kindFitsPosition | H | may record kind k go to an element of this kind: block positions take 6/7, kind 8 (empty) fits anywhere, path kinds per tables |
| `0x2813e2e4` | helixCore_posToElement | H | position -> {kind, index}: 0/20 input (0), 9/29 output (1), 10/30 split (2), 19/39 merge (3), others block (6, index) |
| `0x2813e7ac` | coreInt_isAmpModel | H | model table entry type byte == 0x11; no direct callers |
| `0x2813eaa0` | coreInt_addrToRowCol | H | block address -> DSP (index > 15), row (0 before split, 1 path A, 2 path B, 3 after merge, from the split / merge positions core+0x11fc / +0x1204 and kinds core+0x1214 / +0x1234 per DSP) and column within the row |
| `0x28141758` | coreInt_setInputSource | H | (core, inAddr, source<17): path-B input on a DSP in routing state 1/2 first removes the split; dspflow_setInputSource (0x281251d0); refreshes the input record descriptor |
| `0x281418e0` | coreInt_setOutputDest | H | (core, outAddr, dest): output twin via 0x28125510; may remove or re-place the join (core+0x1234/+0x1238/+0x1204) |
| `0x2814477c` | coreInt_removeBlock | H | (core, element): removes an element; IR blocks clear their IR-table entry, the looper clears its DSP subscriptions |
| `0x281476f8` | coreExt_recordToPublicDesc | H | (record, out): packs the 0x34-byte public block descriptor with the model info of model A / B; no lock |
| `0x28147dc8` | core_setBlockAtPosition | H | (handle, pos, record): ready checks, kind must fit (-303), applies the record under the core lock |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, sub 0x10 to DSP 0 then DSP 1 via appDsp_sendTempoBracket |
| `0x2814b488` | core_saveModelDefault | H | (0x34 desc, entry record): writeUserDefault (dual) or 0x28126f88, then hdi_PresetManagement_28104bd4(idA, idB, dual) persists it; no static callers |
| `0x2814b4d0` | core_clearModelDefault | H | (0x34 desc): 0x281271f0 / 0x28127180, then hdi_PresetManagement_28104c0c; no static callers |
| `0x2814bc04` | core_favLinksInsert | H | walks the 32 core blocks (0x54 B, link at +0x64): link==a -> b, links >= b +1 |
| `0x2814bc38` | core_favLinksAfterDelete | H | links > idx decremented |
| `0x2814bc60` | core_favLinksClear | H | links == idx set to -1 |
| `0x28150930` | setting_resetToDefault | H | (core,id,src) writes a setting's stored default (main, 0x96, 0xbe and 0xfa stores) |
| `0x28177adc` | g_inputBlocked | H | drops classes 1,2,6 in ui_postEvent |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x2818f838` | appBgModelCache_done | H | 1 once the preload sweep has finished; gates editor 0x56 |
| `0x281c910a` | g_usbSessionMode | H | 0 none, 1 librarian, 2 editor (0xFF pseudo-command) |
| `0x281c927c` | g_usbCmdTable | H | 124 entries of 20 bytes (ids 0..0x7b): +0 id, +4 validator, +8 sync handler, +0xc async handler |
| `0x281e8f58` | g_presetManager | H | preset-manager object: +0 its own mutex, +0x1d0 the setlist entries (0x281e9128), +0x13d0 the order map, +0x54f4 the preset mutex |
| `0x281fdd99` | g_logEnabled | H | u8 log gate, 1 after log_init |
| `0x284e6990` | g_globalEqStore | H | 14 records of 0x2c: +0 DSP param id, +4 {type,value}, +0x20 min, +0x24 max, +0x28 default (ids 0xbe..0xcb) |
