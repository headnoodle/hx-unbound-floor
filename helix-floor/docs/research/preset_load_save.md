# Preset load and save

How firmware 3.80.0 loads, applies and saves presets: every entry point and the task it runs in, the order in which
a stored preset is applied, how the editor's edit-buffer write differs, when the preset file, its raw cache and
Globals are written, the "edited" flag, and three stock issues a feature or editor should not trigger. All addresses
are in Entry 0; code is Thumb, so add 1 to call. The file format itself is in preset_format.md. Preset events are
written as `code << 8 | group`: 0x0601 is group 1, code 6 [verified offline]. Everything below was read offline, and
the stored loader was emulated on a RAM image of a running unit; no load or save in this note was tried on a unit.
Task numbers are the kernel's task slots ([kernel.md](kernel.md)).

## At a glance

A stored load through `preset_load 0x28104484(setlist, preset)`:

```mermaid
flowchart TD
    callers["footswitch, knob, setlist view, MIDI worker,<br/>editor 0x14, librarian reload, boot"] --> pl["preset_load 0x28104484"]
    pl --> met["meters off 0x2814e028"]
    met --> e5["event 0x0501 load start"]
    e5 --> sp{"Preset Spillover on?"}
    sp -->|yes| flip["flip the live DSP<br/>0x28091e94, byte 0x28093ed0"]
    sp -->|no| lk
    flip --> lk["0x28106e50: preset mutex 0x281ee44c,<br/>then dsp_model_lock"]
    lk --> ld["0x28106d8c opens file and raw cache,<br/>loader 0x280fe4e0"]
    ld --> bb["bulk begin: roots muted, ports corked"]
    bb --> ir["key 12: IR remap by MD5"]
    ir --> d1["DSP 1, key 1: raw, normal or legacy"]
    d1 --> d0["DSP 0, key 0: raw, normal or legacy"]
    d0 --> k5["key 5: per-preset settings"]
    k5 --> q{"EXP position 2 or<br/>MIDI snapshot pending?"}
    q -->|no| be1["bulk end"]
    q -->|yes| sec
    be1 --> sec["footswitches, controllers,<br/>Command Center, selection, snapshots"]
    sec --> pend["if a MIDI snapshot is pending:<br/>recall it, then bulk end"]
    pend --> fix["rewrite file or raw cache if needed,<br/>unlock, settings 0x1c / 0x1d to Globals"]
    fix --> e6["event 0x0601 done or 0x0701 failed"]
    e6 --> app["event bus task 30: busy off, edited off,<br/>Command Center instants, MIDI out"]
```

## Key facts

### Entry points

- **Boot** (task 0). [verified offline] App init `0x280933bc` turns MIDI input off, rebuilds missing raw caches
  (`0x28106fe8`), turns MIDI on and editor notices back on (`0x280e9f08(0)`), reads settings 0x1c (preset) and 0x1d
  (setlist) and loads that pair; reset bit 16 first clears that slot (`0x28104780`). Then the "app started" byte
  `0x28185321` becomes 1, and from then on every load stores 0x1c / 0x1d.
- **Footswitches** (scan task 6). [verified offline] `0x280b7a04` (preset-mode switches, bank commit, a preset
  number per switch); preset up / down with wrap 0..127: `0x280b6850` / `0x280b6c78`.
- **Knob and setlist view.** [verified offline] The home view tick `0x280d56b8` loads 30 ticks after the last turn
  of the preset knob; the setlist view tick `0x280d0c40` does the same (both tick listeners, scan task 6); the
  setlist view's select key `0x280d0f8c` loads (setlist, 0) (panel task 7). All of these run under the UI listener
  mutex `0x28175a08`.
- **MIDI Program Change and CC 72.** [verified offline] The receive path only stores a target (`0x281b87c8` setlist,
  `0x281b87c4` preset), sets the pending flag `0x281b8851` and raises the app signal. The worker `0x280c7a98` (app
  task 27) loads it. A request that arrives while the busy byte `0x2818a325` is set is dropped by the receive
  handler (`0x280c7cc8` for PC, `0x280c7d98` for CC 72) before anything is stored. A target stored earlier stays
  pending while the worker finds the app busy; the pending flag is cleared only after the load returns.
- **Editor 0x14** (the editor's Requests worker, task 31). [verified offline] Sends its completion first, then loads.
- **Librarian 0x05 / 0x08.** [verified offline] After writing the file and deleting the slot's raw cache, if no
  0x67 batch is open and the file is the current preset's, it sets a flag and raises an app signal; `0x280eedb8`
  (app task 27) reloads through `0x28104574`.
- **Other reloads.** [verified offline] Global Settings restore (`0x280c3838`); turning Preset Spillover off (the
  confirm handler `0x280d8594`, case 6, writes setting 128 = 0); a save to another slot (below). `0x28104e50` would
  reload the last requested pair, but no caller was found: its address is stored once, at `0x281ee478` by the store
  set-up (`0x2810525e`), and no read of that word was found.
- **Editor 0x15** (task 31), the edit-buffer write: `0x280f364c` collects the blob into the 0x5000-byte buffer
  `0x281e3f58`, then `0x28104584` applies it (section below). The same buffer serves editor 0x55 / 0x56 (Globals),
  without a lock. [verified offline]
- **Saves.** [verified offline] `preset_saveToSlot 0x28104618(s, p)` and `preset_saveAsNamed 0x28104670(s, p,
  name)`. Callers: editor 0x45 (`0x280f326c`: snapshot capture, `0x28104618`, then the view is re-shown) and 0x46 /
  0x47 (the same handler: capture, then `0x28104670` with the 17-byte name at +0x18 of the request, no re-show),
  synchronous in the editor task; the
  save dialog (`0x280cf24e`, `0x280cf798`, and `0x280bb1e4` case 0xb); the footswitch block-picker overlay's key
  listener `0x280bbba4` (holding footswitch 12, key code 0x2B, saves the current slot through `0x28104618` and
  closes the overlay);
  **MIDI CC 74** (`0x280c7d98` case 0x4a): any value saves the live preset to the current slot, in the MIDI receive
  task (4 for USB, 22 for DIN) under the MIDI mutex `0x281b8844`, with no busy check. Its lock order is MIDI mutex,
  preset mutex, then the core lock (per DSP image, the raw write and the IR resync), and it never takes the UI
  listener mutex. All except `0x280bbba4` and CC 74 first call `0x280dbd18`, which copies the live state
  into the current snapshot; those two save without it.
- **Slot operations.** [verified offline] Clear `0x28104780` deletes the preset, raw and marketplace files, names the
  slot "New Preset" and posts 0x0b01; it does not reload. Swap `0x281047e0` (librarian 0x07, through `0x28105720`)
  and `0x2810484c` (setlist view, through `0x281057bc`) both swap two entries of the setlist's order map
  (`0x281ea328`) and rewrite the setlist file (event 0x0901); only the setlist view's swap moves the current pair
  along with the preset.

### preset_load 0x28104484

1. **Meters off.** [verified offline] `0x2814e028` takes dsp_model_lock and drops the I/O level-meter subscriptions
   of both DSPs. HelixCore turns each DSP's meters back on when it has applied that DSP ([helixcore.md](helixcore.md)).
2. **Event 0x0501** {s, p}, load start. [verified offline]
3. **Preset Spillover.** [verified offline] When the byte `0x2818f624` is set, it flips the live DSP (the byte
   `0x28093ed0` holds the path / DSP in use, and every load toggles it) so the new preset goes to the other DSP, and clears controller-model +0x254e and footswitch-model +0x1c. The byte
   mirrors setting 128, Preset Spillover: copied at boot and on a Global Settings restore (`0x2809308c`), on every
   setting-128 change notice (bus case at `0x28091338`), and cleared with the setting by the confirm handler
   (`0x28091eb8`). The home view paints a single path while it is set.
4. **The load**, `0x28106e50`, inside the load-time profiler (`0x28107970`, stages `0x28107a28`, used by reset
   mode 14; it does not change the load). [verified offline]
5. **Event 0x0601 (done) or 0x0701 (failed).** [verified offline] 0x0701 is posted in two cases: the Globals write
   of 0x1c / 0x1d fails, or posting the 0x0501 event itself fails (then the load is skipped altogether). A preset
   that fails to parse or apply still gives 0x0601, because `0x28106d8c` returns 0 on every path.

### Locks and bookkeeping: 0x28106e50

- [verified offline] It takes the **preset mutex `0x281ee44c`** (recursive, at `0x28106e66`) and then
  **dsp_model_lock** (at `0x28106e96`), and holds both for the file load, the apply, any rewrite and the raw-cache
  write. Between the two it maps the pair to a setlist entry and, on a setlist change, reads the setlist file. The
  byte `0x281ee454` marks a load in progress: a nested call returns 0 without doing anything.
- [verified offline] Pairs {setlist, preset}: `0x281ee460` being loaded, `0x281ee468` current, `0x281ee458` last
  requested (initialised to 9 / 0x81). When the setlist changes, its file is read (`0x28105b20`) into `0x281e9128`
  (128 entries of 0x24 bytes) and the order map `0x281ea328` is reset; a read failure is logged and the load goes
  on with the old entries. `0x28106204` maps (s, p) through the order map to the entry {file index, name}.
- [verified offline] Once the app has started, it writes settings 0x1c and 0x1d through `0x28150914` (source 9)
  under the mutex at the start of the preset-manager object `0x281e8f58` (the same object holds the preset mutex at
  +0x54F4): **every preset change is followed by a Globals save.**

### The stored file: 0x28106d8c and the loader 0x280fe4e0

- [verified offline, emulated] `0x28106d8c` opens the normal file and, only if it exists, the raw cache (descriptor
  `0x281ee64c`), then runs the loader. A negative result with a raw cache deletes the cache and loads again from the
  normal file; a negative result without one leaves whatever the loader applied. A result of 1 rewrites the stored
  file (`0x28106af4`) and then the raw cache; a result of 0 writes a raw cache when none exists (`0x28106c54`). Raw
  writes happen only when the normal file exists. There is no freshness check: a raw cache that parses is used.
- **Loader order** (stage numbers from the profiler). [verified offline]
  - 0, no normal file: editor notices off (counter `0x281c3b6c`), bulk begin, defaults (`0x280fe314`), bulk end,
    delete the slot's preset, raw and marketplace files, notices on.
  - 1, bulk begin: `appDsp_bulkUpdate 0x28125fa4(1)` mutes both roots (each DSP's top model, so its outputs go
    silent), corks both send ports (holds DSP messages back to send them together), clears both DSPs and opens a
    DSP-manager batch ([dsp_flow.md](dsp_flow.md)).
  - 2, key 12 (normal file): IRs are remapped by MD5; a missing or bad list is cleared (`0x2813817c`).
  - 3, **DSP 1** (key 1; skipped in Spillover): the raw section, else the normal one, else the legacy parser
    `0x280fd560`; either fallback asks for a rewrite.
  - 4, **DSP 0** (key 0; in Spillover into the live DSP, after opening the tempo bracket `0x28125af4`, which sends
    the DSP message sub 0x10 "on" only when setting 0x41 is a bool holding 1, while "off" is always sent), same
    fallbacks.
  - When all three parsers fail for a DSP, the loader resets the preset to defaults (`0x280fe314`), ends the bulk
    update and returns the reset's result, 0 (at `0x280fea20`) [verified offline, emulated].
  - 5, key 5 per-preset settings (`0x280fb6b8`): it first resets 0x1E Guitar In-Z and 0x86 Guitar Pad to their
    defaults (source 9), writes every per-preset setting of the section straight into the settings store (no
    notices), then pushes a few through setting_set with source 8: the Variax settings (when Variax Settings is per
    preset), ids 0xFA and 0x144 (when 1), **Preset BPM (16) always** (and Global BPM 15 when Tempo Select is
    Global), the impedance and Guitar Pad. When key 5 is missing or fails, `0x280fc484` runs instead: it resets the
    85 other per-preset ids (all but 16) to their defaults, then 0x1E and 0x86. On success, `0x28124f30` follows:
    when setting 30 (Guitar In-Z) is Auto, it takes the first block's impedance per DSP (`0x2811964c`) and sets it
    when it differs, without the mute bracket during a load.
  - 6, bulk end, unless an EXP position setting (66 / 71 / 72, mirror `0x2818a2e8`) is 2 or a MIDI snapshot is
    pending.
  - 7, key 3 footswitches (`0x280c1704`, `0x280bf50c`); 8, key 4 controllers (`0x280aa838`: entries whose source
    is EXP 1-3 with position setting 2 are flagged at +0x255A..+0x255C, and at the end the current pedal value is
    read and applied through ctrl_apply), then the bulk end for the EXP case; 9, key 2 Command Center
    (`0x280a373c`); 10, key 6 selection (normal file only; `0x281043ec` posts 0x1303; position +-20 in Spillover);
    11, key 10 snapshots (`0x280dc8e4`; its rules are in [snapshots.md](snapshots.md)).
  - 12, the pending MIDI snapshot (byte `0x2818f58e`, snapshot model +0x19b2): recall the snapshot in +0x19b3 with
    +0x19b1 cleared, then bulk end, only when no sticky error is set.
- [verified offline] From step 5 on, a failing section sets a sticky error and every later section gets defaults.
  An absent section (0 bytes) is not an error [emulated]. The loader returns the sticky error; else 1 when a
  fallback parser ran, or when a DSP has an IR block but key 12 was missing or bad (it then also refreshes the IR
  UI); else 0.
- **A preset whose paths cannot be applied comes up empty, and stays so.** [verified offline, emulated] Since the
  loader returns 0 after the defaults reset, `0x28106d8c` sees a good load: no raw delete, no retry, and when the
  slot has no raw cache it writes one from the emptied preset. Later loads read that cache first, so the slot keeps
  loading empty while the stored file is untouched, until the raw cache is deleted (librarian import of the slot,
  clear, a save, reset bit 12, or a later load error). Two ways in: an unknown model id ([preset_format.md](preset_format.md)),
  and a DSP over the 9000 cost cap: the apply clears the DSP first, so every block goes through appDsp's add path,
  which enforces the cap in record order ([dsp_flow.md](dsp_flow.md)). A preset saved by a build with a raised cap
  loads on stock 3.80.0 as a default preset.
- **Not on this path.** [verified offline] Meters off (only in `preset_load`), Command Center instant messages
  (fired later by the 0x0601 event: `0x280a257c` then `0x280a2284`), the MIDI PC send, clearing the edited flag.
- **After 0x0601.** [verified offline] `0x2808ffdc` posts the event on the event bus `0x281db354` through the
  queue `0x280f7f30`. Queue nodes come from the bus's own arena `0x281d5728` (`0x3400` bytes, pool `0x281d571c`): a
  first-fit free list in 8-byte units that grows from the untouched tail of the arena; a node costs the payload +
  0x10 + 8 bytes, rounded up to 8. When no free block fits and the tail is used up, the allocator returns no node
  at once (no wait, no retry, no log), and the event is dropped silently: the post still returns 0. Freed nodes
  are merged with their neighbours. [verified on a unit: on an idle unit the arena heap `0x281d56fc` held size
  `0x3400` at +0x14, buffer `0x281d5728` at +0x18 and a carved mark of `0x18e0` at +0x1c, so at most 48% had ever
  been used]
  The bus task 30 runs the app's case `0x2809160a`: it clears the busy byte, fixes the selection in Spillover, sends
  the load-done MIDI messages and clears the edited flag; the snapshot listener resumes; the Command Center model
  fires the instants. This runs in task 30, after the loading task has posted the event.
- **Load-done MIDI out**, `0x28091730`. [verified offline] With setting 0x4D (MIDI PC Send) on: CC 0 = 0, CC 32 =
  the setlist, Program Change = the preset, on the base channel; skipped when the pair equals the last one sent
  (preset byte `0x2818a324`, setlist byte `0x2818ac18`) unless setting 0x4F (Duplicate PC Send) is on. Then the
  selected block is refreshed (`0x2814babc`) and the Command Center types updated.

### Editor 0x15: the edit-buffer write

[verified offline] `0x28104584` posts 0x1003 (begin), then 0x1103 (done) or 0x1203 (failed), around `0x28106acc`,
which holds dsp_model_lock for the whole apply (`0x28106a24` checks the header and reads the offset table,
`0x280fdeb4` applies). Compared with a stored load: no preset mutex, no meters off, no Spillover flip, no files
touched, the current pair unchanged, key 12 ignored (no IR remap). Order: bulk begin; DSP 1 (key 1), then DSP 0
(key 0); a failing or missing key 1 clears both DSPs before key 0 is applied, and a failing key 0 clears both again;
**bulk end right after the paths**; footswitches; controllers; Command Center; key 5 (`0x280fb6b8`, or
`0x280fc484` when key 5 is missing or fails); snapshots; key 6
selection (`0x280fc5fc`, `0x281043ec`); then the favourites links (`0x280b2aa4`) and the completion. Each section
fails on its own and gets its own defaults. 0x1103 refreshes the selected block and queues a "release all keys"
message to the USB HID keyboard task (`0x2809c580` -> `0x2809c2cc`), releasing any Command Center hotkey held down;
it does not fire Command Center instants and does not clear the edited flag (key 5 can set it, below).

### Saving

- [verified offline] Both save calls run `0x281071ac`: (1) the preset mutex only, not dsp_model_lock; (2) copy the
  current preset's marketplace attributes to the target (`0x28107904` -> `0x28102ddc`: a 12-byte record in the
  marketplace index file, and the file's bit in the index bitmap) and refresh the IR UI;
  (3) `0x28106af4` writes the stored file (a marketplace target: delete its user and raw files and write the
  marketplace store; writer `0x280fdb94`, in Spillover `0x280fdc74`); (4) `0x28106c54` writes the raw cache; (5)
  unlock; then event 0x0301 (save done).
- [verified offline] What the save reads: each DSP's image under the core lock, one DSP at a time
  (helixCore `0x28137fd8`; the core is busy meanwhile and other core entries return -0x133), the preset BPM under
  the lock (`0x2813af5c`), and the footswitch, controller, Command Center and snapshot sections from the UI models
  with no core lock. A save taken while another task edits can mix states from slightly different moments.
- [verified offline] In Spillover the writer takes key 0 from the live DSP (either DSP) and key 1 from the slot's
  stored key 1 (`0x280fbea0`); when that stored key is missing or unreadable, `0x280fbea0` quietly clears the
  other DSP (`0x28137dc0`, no notice) and saves its empty image. So in Spillover a save can clear the other DSP.
- [verified offline] `0x28104670` then renames the slot in the setlist file (0x0801) and calls `0x281056bc`, which
  takes dsp_model_lock (at `0x281056c6`) and, when (s, p) differs from the last requested pair, calls `preset_load`
  (at `0x281056e8`): "save to another slot" switches to that slot.
- **The marketplace record** of a file. [verified offline] +0 u32 = the editor's key 0x7D, +4 u32 = key 0x7C (a
  bool), +8 u16 = the key 0x7B marketplace flag (with the file's bitmap bit). Written by `0x28102ddc` (imports
  through the validators `0x280f0aac` presets / `0x280f12fc` IRs, and the saves above) and by single-field setters
  (`0x28102c94` +0, `0x28107630` +4, `0x28102ba0` the flag); read by `0x28102a60`, `0x28102b40` and `0x28102ac0`.
  For presets the two words are only stored, copied on save and reported (editor 0x12, 0x01 with 0x65, the setlist
  list entry `0x28104ef0`: +0x18 key 0x7D, +0x1C key 0x7C, +0x20 the flag). For IRs, +4 picks the store in
  `0x2809b8dc` ([storage.md](storage.md)). What HX Edit means by them is the host's matter.

### When files are written

- **Stored preset file.** [verified offline] User saves; a load that returned 1; librarian 0x05 / 0x08 (bytes as
  sent). Deleted by clear (reset bit 16 included) and by loading an empty slot.
- **Raw cache.** [verified offline] After every save; after a load that returned 0 or 1 when it is missing
  (including a load that fell back to defaults); at boot for every slot with a preset and no cache (`0x28106fe8`
  loads each through `0x28106e50` with the roots muted, showing "Rebuilding Preset"). Deleted by imports, clear,
  any load error (then rebuilt) and reset bit 12 (`0x28105980`, all 1,026).
- **Setlist file:** rename, save-as, swap, clear. **Globals:** settings 0x1c / 0x1d after every load once booted.

### The "edited" flag

- [verified offline] One byte, `0x2818da89` (home view `0x2818c21c` + 0x186d); nothing persistent. The setter
  `0x280d5d14(view, v)` is the only writer found; it refuses 1 while the busy byte is set or the app is not ready
  (`0x28093000`), and also shows or hides the indicator picture (view+0x1820), except while view+0x61 is set or on
  two other pages. Editor 0x17 reports it as key **0x75** (getter `0x280d5d08`).
- **Set to 1** [verified offline] by about 45 edit sites through `0x28091ec4(1)`: editor 0x31, 0x32, 0x38, 0x43,
  0x44, 0x5C-0x5F, 0x66 and 0x7B directly; the footswitch, Command Center and snapshot views; the home view handler;
  and the event bus ([helixcore.md](helixcore.md)): core notices of categories 5 and 6 when the current view is not
  home (byte `0x28185241`), categories 7 and 8 and the split / join moves 0x0704 / 0x0804 always (`0x280906a0`,
  `0x2809081a`, `0x28090ee8`); setting notices of the per-preset ids 0x1E, 0x21, 0x2D-0x38, 0x6F-0x74 and 0x86
  (`0x280912a4`); Preset BPM (setting 16) notices (`0x28091492`, not while the external-clock flag `0x2818a32c` is
  set); and controller- and footswitch-model events. Block edits from the editor arrive this way: 0x28 as 0x0A05,
  0x1E through helixCore_setParam as 0x1406. The snapshot event {2, 0x0d} (`0x280915a8`) sets it only when setting
  0x87, Snapshot CC Send, is on, after sending CC 69 = the snapshot number on the base channel (`0x280c8c18`).
- **Editor 0x15 sets it.** [verified offline] Key 5's apply always pushes Preset BPM (16) through setting_set with
  source 8, which posts the setting notice 0x1909 with no test whether the value changed
  ([helixcore.md](helixcore.md)), and `0x28091492` then marks the preset edited. 0x15 never sets the busy byte, so a
  0x15 whose blob has a key 5 marks the preset edited even when nothing changed. A second route: the resets of 0x1E
  and 0x86 at the start of key 5 mark it when the live value differed from the default. Neither happens while MIDI
  clock drives the tempo (setting_set then only stores the BPM) or while the core is busy or not ready.
- **Cleared** [verified offline] by event {1, 6} (load done), {1, 3} (save done), boot (`0x28093c66`) and home view
  init `0x280d7488`. Loading from the editor (0x14) clears it; 0x15 does not. The busy byte is set by {1, 5} and
  cleared by {1, 6}.

### No undo in the firmware

[verified offline] None of the 112 registered editor commands is an undo, redo or revert, and no copy of the previous
edit buffer is kept: `0x281e3f58` holds the last 0x15 blob only until the next 0x15 / 0x55 / 0x56. Copies that are
not undo: the stored file and raw cache (a reload reverts to the saved preset), the block clipboard, the snapshot
clipboard and the per-snapshot block-state backup. HX Edit's undo must therefore be done on the host side.

## Stock issues a feature or editor should not trigger

- **(a) Outputs stay muted after a failed load with a pending MIDI snapshot.** [verified offline, emulated; not
  seen on a unit] The MIDI CC handlers (`0x280c87b8` DIN, `0x280c89e8` USB) set `0x2818f58e` when CC 69 arrives on
  the base channel while a Program Change load is pending (`0x281b8851`); the only code found that clears it is a
  snapshot recall (`0x280db1ec`), and only while snapshot model +0x19b1 is 0. With the byte set at the key-5 check (or the key-4 check when an
  EXP position is 2), the bulk end moves to step 12, which runs it only without a sticky error. So if any later
  section (keys 5, 3, 4, 2, 6, 10: a parse or read error) fails, the bulk update opened in step 1 is never closed:
  both root-mute counts (flow+0xA8C, [dsp_flow.md](dsp_flow.md)) stay at 1, so both DSP outputs stay muted through
  every later load, the DSP-manager batch depth `0x28171f84` stays at 1, so later batched parameter sends are never
  flushed, and the DSP manager's hold stays on. Later begin / end pairs only move the counts between 1 and 2. Only a
  reboot recovers. Without the byte, the same failures stay balanced.
  - Timing [emulated]: CC 69 during key 5 gives the normal deferred end; during keys 3..10 a second, harmless bulk
    end (the counts stop at 0) with the unmute before the recall; after step 12 the byte stays set, and the next
    stored load defers its bulk end and recalls that stale snapshot. A pending load whose two DSP chains both fail,
    or of an empty slot, ends the bulk update but never recalls, so it also leaves the byte set.
  - Read-only check on an idle unit: u32 `0x28171f84`, u32 `0x284ca254` and `0x284d5678` (the root-mute counts of
    DSP 0 / 1 on this image) and byte `0x2818f58e` are all 0 [verified on a unit: idle reads]; non-zero at idle is
    this stuck state.
  - Avoid it: only store presets whose sections all load, never set the pending-snapshot byte from a feature, and
    pair every bulk begin with a bulk end on every path.
- **(b) Save to another slot against a load: lock order.** [verified offline, code read] Loads take the preset
  mutex `0x281ee44c` (at `0x28106e66`), then dsp_model_lock (at `0x28106e96`). Save-as to a different slot
  (`0x28104670`: editor 0x46 / 0x47 through `0x280f326c`, or the save dialog through `0x280cf800`) first takes and
  drops the preset mutex in the save, then `0x281056bc` holds dsp_model_lock and calls `preset_load`, which takes
  the preset mutex second. Against a load in another task (footswitch or knob in task 6, the MIDI worker or the
  librarian reload in task 27, editor 0x14 through `0x280f2410` in task 31), each can hold the lock the other waits
  for; the kernel has no lock timeouts, so both stop for good. It needs the load to sit between `0x28106e66` and
  `0x28106e96` while the save-as reaches `0x281056e8`, and only a save-as to a pair other than the last requested
  one. Avoid it: take the preset mutex before dsp_model_lock, never call `preset_load` while holding
  dsp_model_lock, and do not issue a save-as while a load is pending or running.
- **(c) Librarian swap and "save to current".** [verified offline] Librarian 0x07 swaps two entries of the order
  map but leaves the current pair on its index, and saves resolve (s, p) through the order map (`0x28106204`), so a
  later save to the current slot (save dialog, CC 74, editor 0x45) writes the live preset over the preset that was
  swapped into that position, unless the host reloads or reselects after 0x07.

## Hook points

- **Loading from a feature.** [verified offline: same as the stock callers] Call `preset_load 0x28104484(setlist,
  preset)` from any task that holds neither the preset mutex nor dsp_model_lock (not from an interrupt); it posts
  0x0501 / 0x0601 itself, which set and clear busy and clear edited. Do not check for "load failed" (0x0701): it
  does not report parse errors. Read the result back through editor 0x16 / 0x17 instead.
- **Saving from a feature.** [verified offline: same as the stock callers `0x280bb2f2`, `0x280cf7ea`, `0x280f32a2`]
  Call `0x280dbd18` on the snapshot model first, then `0x28104618` for the current slot. A preset file written by
  any other path needs that slot's raw cache deleted.

## Open questions

- What HX Edit does on undo, and whether it reloads or reselects after librarian 0x07: a USB capture of HX Edit.
- What HX Edit means by the marketplace record's two words (editor keys 0x7C / 0x7D): a USB capture of HX Edit
  handling a marketplace preset.
- On a unit, the editor 0x15 rule above: with no MIDI clock, save a preset (byte `0x2818da89` reads 0), let HX Edit
  write the edit buffer without changing anything, then read 1 byte at `0x2818da89`: 1 confirms it, 0 means
  something on the path differs from the code reading.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2808ffdc` | app_onPresetMgmtEvent | H | handler for all preset-management groups: queues the 20-byte event to the app event queue (selection events 0x13 deduplicated) |
| `0x280912a4` | bus_settingPerPreset | H | bus type 2 ids 0x1E, 0x21, 0x2D-0x38, 0x6F-0x74, 0x86: edited = 1 unless busy, then the generic fan-out |
| `0x28091492` | bus_settingPresetBpm | H | bus type 2 id 16: snapshot model handler, then edited = 1 unless 0x2818a32c or busy |
| `0x280915a8` | bus_onSnapshotRecallDone | H | Bus subscriber case {2,0x0d}: Snapshot CC Send (0x87) on -> CC 69 = snapshot on base channel, then edited unless busy |
| `0x2809160a` | app_presetEventCase | H | app event code, group 1: code 5 sets busy 0x2818a325; code 6 clears busy, Spillover selection fix, MIDI out, clears edited; code 3 (save) clears edited |
| `0x28091730` | bus_sendPcOnLoad | H | Load done: MIDI PC Send (0x4D) -> CC0 0, CC32 setlist, PC preset; skip if unchanged unless Duplicate PC Send (0x4F) |
| `0x28091eb8` | app_setSpilloverMirror | H | stores r0 into 0x2818f624; caller confirm_onKey case 6 after setting 128 = 0 |
| `0x28091ec4` | app_markEdited | H | (v): homeView_setEdited(0x2818c21c, v) unless busy; ~45 edit sites pass 1 |
| `0x2809308c` | app_mirrorSettings | H | copies settings into RAM mirrors: 128 -> 0x2818f624, 14 -> 0x2818f6a8, 13 -> 0x28188e98, 77 -> 0x28188eb4, 9 -> 0x28188e7c, 76 -> 0x2809ce84, 11 -> 0x28110674, 66/71/72 -> 0x2818a2e8\[0..2\] |
| `0x280933bc` | app_init | H | app init: registers the 8 views, 12 layers and 3 overlays and their listeners; calls presetMgmt_init through 0x28104274 at 0x280934cc |
| `0x28093ed0` | g_spilloverLiveDsp | H | DSP (0/1) the Spillover preset is live on; read by 0x28091e88, flipped by 0x28091e94 from preset_load |
| `0x2809b8dc` | ir_slotUsed | H | (slot0) -> file present |
| `0x2809c2cc` | hotkey_task | H | task 21: ring records -> HID reports {modifier byte, usage = table 0x2809c5f0\[key\] = key+3} via 0x281109fc / 0x28110a4c |
| `0x2809c580` | hotkey_queueRelease | H | queues {1, 0...} (all keys up) |
| `0x280a2284` | cc_sendOnPresetLoad | H | instants 1-6: timer = wait param x 50 ms (matches the UI) |
| `0x280a257c` | cc_onPresetEvent | H | preset-management event handler: event {1, 6} -> cc_sendOnPresetLoad; {3, 0x11} -> hotkey release-all 0x2809c580 |
| `0x280a373c` | cc_loadPreset | H | key 2 loader; unknown key -> -3 |
| `0x280aa838` | ctrl_loadPreset | H | EXP 1-3 entries with position setting 2 flagged (+0x255A..C), then current pedal re-applied via ctrl_apply |
| `0x280b2aa4` | favorites_matchAll | H | runs the match for positions 0..31 |
| `0x280b6850` | fsPerf_presetUp | H | preset index +1 (wrap at 127) in the current setlist, load |
| `0x280b6c78` | fsPerf_presetDown | H | preset index -1 (wrap to 127), load |
| `0x280b7a04` | fsPerf_doSwitch | H | (view, fs): commits a pending assignment if armed, then dispatches on the switch function type (table 0x28185324): type-1 index jump at 0x280b7a70 'subs r3,#1; cmp #0x13; bhi return; ldr pc,\[table 0x280b7a7c + 4*(type-1)\]'; type 2 (stomp) -> 0x280b6320 |
| `0x280bb1e4` | fsPedalEdit_onKey | H | FS1-6 select parameter (hold: alternate form), FS7 back to overlay 1, FS8/9 page, FS10/11 value -/+ (hold repeats), FS12 exit, hold FS12 save + exit |
| `0x280bbba4` | fsBlockPick_onKey | H | FS6 press = next page; item press = select block + overlay 2 (+ layer 1); FS12 release = overlay 0; FS12 hold = save preset + overlay 0 |
| `0x280c1704` | fsStomp_loadPreset | H | key 3 loader: {7 EXP byte, 8 array 13 of node lists, 5 string list}; node-map jump table 0x280c1b3a keys 8..16 (8 = legacy layout shift); others -> -3 |
| `0x280c3838` | gsInsp_onKey | H | GS inspector class 1: press+release 6/7 page left/right (bounded by g_gsPageCounts), 5 toggles mode +0x44 (factory-reset page) |
| `0x280c7a98` | midiIO_deferredWork | H | app task: pending PC load; looper cmd; footswitch mode (0x280b78c8 + repaint); CC 81 page step; key ring: 0x2c -> 0x280b909c, others only under overlay 0 (tuner view closed first), momentary -> press/release by value, latching -> press+release |
| `0x280c7cc8` | midiIO_onProgramChange | H | PC on the base channel (omni honours 0x281b8910): setlist = pending CC 32 bank or current (0x281043c0); ignores the current setlist / preset (0x281055c4); dropped while busy (0x28093018); else stores the target and raises the worker |
| `0x280c7d98` | midiIO_globalCC | H | global CC map (cases 1..0x51): CC 1-3 pedals, 49-59 key ring, 60-67 looper / tap, 68 tuner, 69 snapshot, 71 footswitch mode, 72 preset up/down, 74 save, 75-80 parameters, 81 page step |
| `0x280c87b8` | midiIn_onMessagePort1 | H | MIDI-in handler posting clock records with port 1 (DIN by the setting 13 value names, M); also CC (0x280c8720), PC, identity request |
| `0x280c89e8` | midiIn_onMessagePort0 | H | same for port 0 (USB, M) |
| `0x280c8c18` | midiIO_send | H | Send one MIDI message struct: PC (type 5) routed by setting 77 MIDI PC Send (1 DIN, 2 USB, 3 both, 0 none); every other type goes to USB out 0x281b8860 and DIN out 0x281b87cc. Called by the looper ops (CC 60-66 echo), Command Center 0x280a25c4 and others |
| `0x280d0c40` | setlistView_onTick | H | counts +0x6d down and loads (+0x58, +0x59) |
| `0x280d0f8c` | setlistView_onKey | H | keys 0xb/0x12/0x13: loads (setlist +0x58, preset 0) |
| `0x280d56b8` | homeView_onTick | H | sfv-tk: counts +0x19a1 down and loads the pending preset with 0x28104484 |
| `0x280d5d08` | homeView_getEdited | H | returns view+0x186d (editor 0x17 key 0x75) |
| `0x280d5d14` | homeView_setEdited | H | (view, on) byte +0x186d; shows picture 0x18b (+0x1820) after the preset name unless layer 11/12 is up |
| `0x280d7488` | homeView_init | H | builds title labels, title icons, link icons, move icon and both paths' widgets (0x280d4400); +4 = change callback 0x280d6065 |
| `0x280d8594` | confirm_onKey | H | layer 9: knob 6 performs kind +0x1c: 0 copy snapshot + select, 1 swap + select, 2 swap footswitches, 3 toggle setting 117, 4 clear favourites, 5 setting 128 = 1, 6 setting 128 = 0 + reload preset; knob 1 cancel |
| `0x280db1ec` | snapshot_select | H | select / recall snapshot (model, n < 8) -> 0 or -0x2e; per position sets block bypass, parameter entries, tempo (Tempo Select = Per Snapshot) and Command Center entries; own mutex model+4 |
| `0x280dbd18` | snapshot_captureLive | H | before preset save (editor 0x45-0x47, save view): copy live block on/off, param values, CC states, Preset BPM (if Per Snapshot) and EXP toggle into the current record |
| `0x280dc8e4` | snapshot_deserialize | H | (model, ptr to key byte 10, len, 0): resets all records (0x280d8efc), parses normal and compact forms; exact round trip with 0x280dc214 in both forms; returns >= 0 on success |
| `0x280e9f08` | editorNotice_suppress | H | (1/0) counter 0x281c3b6c; editor_postNotice 0x280ea058 drops notices while it is non-zero |
| `0x280eedb8` | lib_deferredReload | H | app signal callback: if the import flag is set, reloads via 0x28104574 |
| `0x280f0aac` | libval_presetFile | H | validator of 0x05 / 0x08: 0x6b, 0x6c, 0x6d, 0x6e str16 (last), 0x7b, 0x7c, 0x7d; records the marketplace info |
| `0x280f12fc` | lib_validateIrImport | H | validator of 0x09: 0x70 slot, 0x6d name, 0x71 sum, 0x72 channels 1..2, 0x73 class 1..3, optional 0x7b..0x7d, 0x6e samples (str16, last) |
| `0x280f326c` | edcmd45_savePreset | H | 0x45: snapshot capture 0x280dbd18, save 0x28104618, re-show the view; 0x46 / 0x47: capture, save with the 17-byte name at request +0x18 through 0x28104670, no re-show |
| `0x280f364c` | edcmd15_setEditBuffer | H | async: collects the str16 pieces, runs 28104584, then sends the completion; HX Edit waits for the whole rebuild |
| `0x280f7f30` | appEvent_queue | H | (queue, data, len, copyFn): node of len + 0x10 from the bus pool 0x281d571c; no node: the event is dropped and 0 returned; sequence number, link under the queue mutex, wakes the consumer |
| `0x280fb6b8` | preset_loadSettings | H | key 5 apply: resets 0x1E / 0x86 to defaults, writes every per-preset setting into the store (no notices), then pushes the Variax settings (when per preset), 0xFA / 0x144 (when 1), Preset BPM 16 (always; ... |
| `0x280fbea0` | preset_readStoredOtherDsp | H | reads the slot's stored key 1 into a 0x16A9 image; when nil / unreadable clears the non-live DSP quietly (0x28137dc0) and saves its empty image instead |
| `0x280fc484` | presetSettings_defaults | H | runs when key 5 is missing or fails: resets the 85 per-preset ids other than 16 to their defaults, then 0x1E and 0x86 |
| `0x280fc5fc` | preset_loadSelection | H | key 6 parser {0x62 selected block, 0x1a byte}; also reads the legacy {4: ...} form |
| `0x280fdb94` | preset_serialize | H | top fixmap (9 + IR present), key 7, key 0 (DSP0), key 1 (DSP1) via signalFlowPack_28101560, then 0x280fba40; fills table words 0,8,1,2 |
| `0x280fdc74` | preset_serializeAlt | H | with r3 = 1 (both callers): key 0 = the live DSP's image (DSP 0 or 1), key 1 = the image passed in (from 0x280fbea0) |
| `0x280fdeb4` | editBuffer_applySections | H | editor 0x15 apply: bulk begin, key1 then key0 paths, bulk end, FS, controllers, CC, key 5, 0x280fc484, snapshots; each section fails on its own |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x280fe4e0` | presetFile_applyStored | H | a DSP section that fails in all three parsers -> 0x280fe314 (defaults), bulk end, returns 0x280fe314's result (0 on success), not the error (disasm 0x280fea20) |
| `0x28102a60` | market_getWord0 | H | (store, file): record +0 (editor key 0x7D) |
| `0x28102ac0` | market_getFlag | H | (store, file): flag +8 (bitmap when loaded) |
| `0x28102b40` | market_getWord4 | H | (store, file): record +4 (editor key 0x7C) |
| `0x28102ba0` | market_setFlag | H | sets the flag only, record + bitmap bit |
| `0x28102c94` | market_setWord0 | H | sets +0 only and rewrites the 12-byte record |
| `0x28102ddc` | mpIndex_setEntry | H | (index, file, flag, b, c): 12-byte record write + per-file bitmap bit (flag != 0) |
| `0x281043ec` | select_block | H | (pos, row): stores the selection and posts preset-manager message {3, 0x13, new pos, old pos, row, old row} |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501 (if that post fails: 0x0701 and no load), Spillover flip, 0x28106e50, event 0x0601, or 0x0701 when the Globals write fails |
| `0x28104574` | preset_loadPair | H | load from a {setlist, preset} pair; librarian reload path (0x280eedb8) |
| `0x28104584` | editBuffer_write | H | editor 0x15 body: events 0x1003 / 0x1103 / 0x1203 around 0x28106acc |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x28104670` | preset_saveAsNamed | H | 0x281071ac, event 0x0301, rename in setlist (0x0801), then 0x281056bc (loads the slot if it is not the last requested one) |
| `0x28104780` | preset_clearSlot | H | 0x2810732c (delete preset/raw/marketplace files, name "New Preset") then event 0x0b01; no reload |
| `0x281047e0` | preset_swapLibrarian | H | librarian 0x07: 0x28105720 swaps two setlist entries and rewrites the setlist file; current pair not moved; event 0x0901 |
| `0x2810484c` | preset_swapUi | H | setlist view: 0x281057bc swaps entries, rewrites the setlist file and moves the current pair to the target; event 0x0901 |
| `0x28104e50` | preset_reloadRequested | H | reloads the last requested pair; no caller found |
| `0x28104ef0` | setlist_fillListEntry | H | 0x24-byte list entry: +0x18 = 0x7D word, +0x1C = 0x7C word, +0x20 = marketplace flag |
| `0x281056bc` | preset_loadIfNew | H | (see the note) |
| `0x28105720` | setlist_swapEntries | H | under a mutex: swap two order bytes (+0x13d0) of the loaded setlist and rewrite the setlist file (0x28103758) |
| `0x281057bc` | setlist_swapEntriesFollow | H | as 0x28105720 and sets the current pair to the second slot |
| `0x28105980` | rawPresets_deleteAll | H | deletes raw files 0..0x401 (reset bit 12 path, caller 0x28114dae) |
| `0x28106204` | setlist_entryFor | H | (s, p) -> 0x24-byte setlist entry {u32 file index, name}; other setlists through a one-setlist cache at +0x3250 (reads flash, no lock) |
| `0x28106a24` | editBuffer_apply | H | checks "l6-helix", reads the offset table (clamped), 0x280fdeb4, then key 6 selection via 0x280fc5fc + 0x281043ec |
| `0x28106acc` | editBuffer_applyLocked | H | dsp_model_lock around 0x28106a24 |
| `0x28106af4` | presetFile_write | H | writes the stored file of a slot (marketplace target: deletes user + raw, writes marketplace store); writer 0x280fdb94, Spillover 0x280fdc74; table rewritten after a seek back |
| `0x28106c54` | rawPreset_write | H | writes the raw cache file (writer 0x280fc29c, Spillover 0x280fc398) |
| `0x28106d8c` | presetFile_loadStored | H | result 0 + no raw cache -> writes raw cache; 1 -> rewrite file + raw; <0 + raw -> delete raw, retry; <0 without raw -> nothing |
| `0x28106e50` | preset_loadLocked | H | preset mutex 0x281ee44c + dsp_model_lock around 0x28106d8c; in-progress flag S+0x4fc; loads another setlist file when needed; stores current/requested pairs; after boot writes settings 0x1c/0x1d |
| `0x28106fe8` | rawPresets_rebuildMissing | H | boot: for all 8 x 128 slots with a preset but no raw file, load it (0x28106e50) to build the raw file; roots muted, helixCoreExt_setSub12(1) |
| `0x281071ac` | preset_saveLocked | H | (lock order) preset mutex 0x281ee44c around market info, file write and raw write (each takes the HelixCore lock inside); no UI post |
| `0x28107630` | irMarket_setWord4 | H | IR store: sets +4 only |
| `0x28107904` | presetMarket_setInfo | H | (file, flag, b, c) -> 0x28102ddc stores {u32 c, u32 b, u16 flag} in the marketplace index file + bitmap bit |
| `0x28107970` | loadProfiler_start | H | starts the preset load-time profiler (16 stage stamps) used by reset mode 14 |
| `0x28107a28` | loadProfiler_stage | H | (stage): timestamp a profiler stage; no effect on loading |
| `0x2811964c` | appDspFlow_firstBlockImpedance | H | (appDsp, flow, &idx): first non-empty row in the order pre, upper, lower, post (bound flag bit 2); scans that row only (pre/upper/post up to their sizes, lower 8); setting 0x7F 0 First Block = first record, 1 First Enabled = first record with +0x20 bit 0; ... |
| `0x28124f30` | appDsp_updateAutoImpedanceOnLoad | H | twin of 0x28124e24 without the busy early-out (called after key 5 on preset load); when busy it sets the value without the root mute |
| `0x28125af4` | appDsp_sendTempoBracket | H | (appDsp, dsp, on): sub 0x10 {int on}; on = 1 is sent only when setting 0x41 reads 1; on = 0 always; under the appDsp lock |
| `0x28125fa4` | appDsp_bulkUpdate | H | begin's early returns after setHold(1) leave both ports corked, roots muted and sub 0x0F raised; the caller 280fdeb4 ignores begin's result and always runs end, which uncorks |
| `0x28137dc0` | helixCore_clearDspQuiet | H | as 0x28137d30 without the 0x0301 notice; caller 0x280fbea0 (preset write path) |
| `0x28137fd8` | helixCore_saveDspToPreset | H | (h, dsp, buf, len): same frame (core+0x10 = 3 meanwhile) around 0x281401d8(core, dsp, buf, 3, len), which serialises the DSP's paths into a 0x16a9-byte buffer; no notice; callers preset_serialize 0x280fdb94, 0x280fdc74, 0x280fbea0, 0x280fc29c, 0x280fc398 |
| `0x2813817c` | core_irRemapReset | H | (h): core+0xc08\[i\] = i for i = 0..0x80; callers irStore_reloadPresetIrRefs, preset_remapIrListByMd5, preset_loadFromFile |
| `0x2813af5c` | helixCore_getPresetTempo | H | (h, out5): copies core+0x126e (preset tempo, packed {tag, u32}) under the lock; caller preset_serializeRest 0x280fba40 |
| `0x2814babc` | mlist_refreshForBlock | H | lock + 0x2814b604 |
| `0x2814e028` | meters_allOff | H | dsp_model_lock + 0x2814da30: unsubscribes the input/output level meters of both DSPs |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag 0x2818a32c is 0 or source is 0xe |
| `0x28171f84` | dspMgr_batchDepth | H | dspMgr batch nesting (0 idle); stays 1 after a missed bulk end |
| `0x28175a08` | g_listenerMutex | H | UI listener mutex: taken by ui_postEvent 0x2808b668 (listeners run in the posting task) and by the app task while it runs app_postWork items |
| `0x28185241` | g_navViewIndex | H | current navigation view index (0 = home), byte +1 of 0x28185240; tested by the BYPASS-hold Global EQ toggle |
| `0x28185321` | g_appStarted | H | Byte: 1 once the app has started (after the boot preset load); getter 0x2809300c; gates the preload sweep |
| `0x2818a2e8` | g_expPositionMirror | H | settings 0x42 / 0x47 / 0x48 (EXP 1-3 position) when int; value 2 moves the load's bulk end after the controllers |
| `0x2818a325` | g_presetBusy | H | Busy byte (app_isBusy 0x28093018) |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x2818ac18` | g_lastBankSent | H | Last bank LSB (setlist) sent at load done |
| `0x2818c21c` | g_homeView | H | home view data, 0x19bc bytes (layout in ui.md) |
| `0x2818da89` | g_presetEdited | H | byte: unsaved-changes flag of the live preset (home view +0x186d); not persistent |
| `0x2818f58e` | g_snapPendingMidi | H | set by the CC 69 handlers 0x280c87b8 / 0x280c89e8 only while a PC load is pending (0x281b8851); cleared by snapshot_select 0x280db1ec (no other clearing code found) |
| `0x2818f624` | g_presetSpillover | H | setting 128 Preset Spillover mirror; limits snapshot recall to the live DSP's 20 positions; written by 0x2809308c and 0x28091eb8 (confirm panel kind 6) |
| `0x281db354` | g_eventContainer | H | helix-common hd_container: +8 init flag, +9 started, +0xc dispatch queue, +0x40 allocator |
| `0x281e3f58` | g_blob5000 | H | 0x5000 buffer shared by editor 0x15 (edit buffer) and 0x55 / 0x56 (Globals backup), no lock |
| `0x281e8f58` | g_presetManager | H | preset-manager object: +0 its own mutex, +0x1d0 the setlist entries (0x281e9128), +0x13d0 the order map, +0x54f4 the preset mutex |
| `0x281e9128` | g_currentSetlistFiles | H | 128 x 0x24 {u32 preset file index, char name\[32\]}; dump shows a permuted mapping |
| `0x281ee44c` | g_presetMutex | H | recursive mutex at preset manager 0x281e8f58 + 0x54f4, held by load (0x28106e50), save (0x281071ac), delete (0x2810732c) |
| `0x281ee454` | g_presetLoading | H | byte at preset manager + 0x54fc: a stored load is running |
| `0x281ee458` | g_presetRequested | H | preset manager + 0x5500 / + 0x5504: {setlist, preset} last requested (init 9 / 0x81) |
| `0x281ee460` | g_presetLoadingPair | H | preset manager + 0x5508 / + 0x550c: pair being loaded |
| `0x281ee468` | g_presetCurrent | H | preset manager + 0x5510 / + 0x5514: current {setlist, preset} |
| `0x281ee478` | g_presetReloadCb | H | preset manager + 0x5520: written once by presets_initStores (0x2810525e); no read found |
| `0x281ee64c` | g_presetLoadDesc | H | 0x188-byte descriptor of the loader: +0 file index, +0x18 normal file, +0x6c normal present, +0xd0 raw file |
| `0x284ca254` | flow0_rootMuteCount | H | DSP 0 root-mute nesting on this image (*(*0x282c69b0)+0xA8C); DSP 1 at 0x284d5678; 0 idle |
