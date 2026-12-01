# Preset load and save

How firmware 3.80.0 loads, applies and saves presets: every entry point and the task it runs in, the order in which
a stored preset is applied, how the editor's edit-buffer write differs, when the preset file, its raw cache and
Globals are written, the "edited" flag, and two stock issues a feature or editor should not trigger. All addresses
are in Entry 0; code is Thumb, so add 1 to call. The file format itself is in preset_format.md. Preset events are
written as `code << 8 | group`: 0x0601 is group 1, code 6 [verified offline]. Everything below was read offline;
nothing in this note has been tried on a unit.

## At a glance

A stored load through `preset_load 0x28104484(setlist, preset)`:

```mermaid
flowchart TD
    callers["footswitch, knob, setlist view, MIDI worker,<br/>editor 0x14, librarian reload, boot"] --> pl["preset_load 0x28104484"]
    pl --> met["meters off 0x2814e028"]
    met --> e5["event 0x0501 load start"]
    e5 --> sp{"Preset Spillover on?"}
    sp -->|yes| flip["flip the live DSP 0x28093ed0"]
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
    e6 --> app["app event task: busy off, edited off,<br/>Command Center instants, MIDI out"]
```

## Key facts

### Entry points

- **Boot.** [verified offline] App init `0x280933bc` turns MIDI input off, rebuilds missing raw caches
  (`0x28106fe8`), turns MIDI on and editor notices back on (`0x280e9f08(0)`), reads settings 0x1c (preset) and 0x1d
  (setlist) and loads that pair; reset bit 16 first clears that slot (`0x28104780`). Then the "app started" byte
  `0x28185321` becomes 1, and from then on every load stores 0x1c / 0x1d.
- **Footswitches** (app task). [verified offline] `0x280b7a04` (preset-mode switches, bank commit, a preset number
  per switch); preset up / down with wrap 0..127: `0x280b6850` / `0x280b6c78`.
- **Knob and setlist view** (app task). [verified offline] The home view tick `0x280d56b8` loads 30 ticks after the
  last turn of the preset knob; the setlist view tick `0x280d0c40` does the same; the setlist view's select key
  `0x280d0f8c` loads (setlist, 0).
- **MIDI Program Change and CC 72.** [verified offline] The receive path only stores a target (`0x281b87c8` setlist,
  `0x281b87c4` preset), sets the pending flag `0x281b8851` and raises the app signal. The worker `0x280c7a98` (app
  task) loads it. While the busy byte `0x2818a325` is set it skips and the target stays pending; the pending flag is
  cleared only after the load returns.
- **Editor 0x14** (Requests worker). [verified offline] Sends its completion first, then loads.
- **Librarian 0x05 / 0x08.** [verified offline] After writing the file and deleting the slot's raw cache, if no
  0x67 batch is open and the file is the current preset's, it sets a flag and raises an app signal; `0x280eedb8`
  (app task) reloads through `0x28104574`.
- **Other reloads.** [verified offline] Global Settings restore (`0x280c3838`); turning Preset Spillover off (the
  confirm handler `0x280d8594`, case 6, writes setting 128 = 0); a save to another slot (below). [inferred]
  `0x28104e50` reloads the last requested pair; it is stored as a callback in the preset state block, and its caller
  was not found statically.
- **Editor 0x15** (Requests worker), the edit-buffer write: `0x280f364c` collects the blob into the 0x5000-byte
  buffer `0x281e3f58`, then `0x28104584` applies it (section below). The same buffer serves editor 0x55 / 0x56
  (Globals), without a lock. [verified offline]
- **Saves.** [verified offline] `preset_saveToSlot 0x28104618(s, p)` and `preset_saveAsNamed 0x28104670(s, p,
  name)`. Callers: editor 0x45 (`0x28104618`) and 0x46 / 0x47 (`0x28104670`), synchronous in the session task; the
  save dialog (`0x280cf24e`, `0x280cf798`, and `0x280bb1e4` case 0xb, app task); `0x280bbba4` on a class-5 event
  '+'; **MIDI CC 74** (`0x280c7d98` case 0x4a): any value saves the live preset to the current slot, in the MIDI
  receive context, with no busy check. All except `0x280bbba4` and CC 74 first call `0x280dbd18`, which copies the
  live state into the current snapshot; those two save without it.
- **Slot operations.** [verified offline] Clear `0x28104780` deletes the preset, raw and marketplace files, names the
  slot "New Preset" and posts 0x0b01; it does not reload. Swap `0x281047e0` (librarian 0x07) and `0x2810484c`
  (setlist view) both swap two setlist entries and rewrite the setlist file (event 0x0901); only the setlist view's
  swap moves the current pair along with the preset.

### preset_load 0x28104484

1. **Meters off.** [verified offline] `0x2814e028` takes dsp_model_lock and drops the I/O level-meter subscriptions
   of both DSPs.
2. **Event 0x0501** {s, p}, load start. [verified offline]
3. **Preset Spillover.** [verified offline] When the byte `0x2818f624` is set ([inferred] the mirror of setting 128,
   Preset Spillover; the home view also paints a single path while it is set), it flips the live DSP
   (`0x28093ed0`) so the new preset goes to the other DSP, and clears controller-model +0x254e and footswitch-model
   +0x1c.
4. **The load**, `0x28106e50`, inside the load-time profiler (`0x28107970`, stages `0x28107a28`, used by reset
   mode 14; it does not change the load). [verified offline]
5. **Event 0x0601 (done) or 0x0701 (failed).** [verified offline] 0x0701 is posted only when the Globals write of
   0x1c / 0x1d fails. A preset that fails to parse or apply still gives 0x0601, because `0x28106d8c` returns 0 on
   every path.

### Locks and bookkeeping: 0x28106e50

- [verified offline] It takes the **preset mutex `0x281ee44c`** (recursive) and then **dsp_model_lock**, and holds
  both for the file load, the apply, any rewrite and the raw-cache write. The byte `0x281ee454` marks a load in
  progress: a nested call returns 0 without doing anything.
- [verified offline] Pairs {setlist, preset}: `0x281ee460` being loaded, `0x281ee468` current, `0x281ee458` last
  requested (initialised to 9 / 0x81). When the setlist changes, its file is read (`0x28105b20`) into `0x281e9128`
  (128 entries of 0x24 bytes) and the order map `0x281ea328` is reset; a read failure is logged and the load goes
  on with the old entries. `0x28106204` maps (s, p) to the entry {file index, name}.
- [verified offline] Once the app has started, it writes settings 0x1c and 0x1d through `0x28150914` (source 9)
  under the Globals mutex `0x281e8f58`: **every preset change is followed by a Globals save.**

### The stored file: 0x28106d8c and the loader 0x280fe4e0

- [verified offline] `0x28106d8c` opens the normal file and, only if it exists, the raw cache (descriptor
  `0x281ee64c`). A failed load with no raw cache returns 0 and leaves whatever the loader applied; with a raw cache
  it deletes the cache and loads again from the normal file. A result of 1 rewrites the stored file (`0x28106af4`)
  and then the raw cache; a result of 0 without a raw cache writes one (`0x28106c54`). Raw writes happen only when
  the normal file exists.
- **Loader order** (stage numbers from the profiler). [verified offline]
  - 0, no normal file: editor notices off (counter `0x281c3b6c`), bulk begin, defaults (`0x280fe314`), bulk end,
    delete the slot's preset, raw and marketplace files, notices on.
  - 1, bulk begin: `appDsp_bulkUpdate 0x28125fa4(1)` mutes both roots, corks both send ports, clears both DSPs and
    opens a DSP-manager batch.
  - 2, key 12 (normal file): IRs are remapped by MD5; a missing or bad list is cleared (`0x2813817c`).
  - 3, **DSP 1** (key 1; skipped in Spillover): the raw section, else the normal one, else the legacy parser
    `0x280fd560`; either fallback asks for a rewrite. If all three fail: defaults, bulk end, return the error.
  - 4, **DSP 0** (key 0; in Spillover into the live DSP, after opening the tempo bracket `0x28125af4`), same
    fallbacks.
  - 5, key 5 per-preset settings (`0x280fb6b8`), then always `0x280fc484` (pushes the per-preset setting ids,
    source 9) and, on success, `0x28124f30` ([inferred] an auto-impedance pass per DSP).
  - 6, bulk end, unless an EXP position setting (66 / 71 / 72, mirror `0x2818a2e8`) is 2 or a MIDI snapshot is
    pending.
  - 7, key 3 footswitches (`0x280c1704`, `0x280bf50c`); 8, key 4 controllers (`0x280aa838`, re-applies EXP pedals
    whose position setting is 2), then the bulk end for the EXP case; 9, key 2 Command Center (`0x280a373c`);
    10, key 6 selection (normal file only; `0x281043ec` posts 0x1303; position +-20 in Spillover); 11, key 10
    snapshots (`0x280dc8e4`).
  - 12, the pending MIDI snapshot (byte `0x2818f58e`, snapshot model +0x19b2): recall the snapshot in +0x19b3 with
    +0x19b1 cleared, then bulk end.
- [verified offline] From step 5 on, a failing section sets a sticky error and every later section gets defaults.
  The loader returns the sticky error; else 1 when a fallback parser ran, or when a DSP has an IR block but key 12
  was missing or bad (it then also refreshes the IR UI); else 0.
- **Not on this path.** [verified offline] Meters off (only in `preset_load`), Command Center instant messages
  (fired later by the 0x0601 event: `0x280a257c` then `0x280a2284`), the MIDI PC send, the edited flag.
- **After 0x0601.** [verified offline] `0x2808ffdc` queues the event to the app event queue (`0x280f7f30`; [inferred]
  dropped when its pool is empty). The app event task (`0x2809160a`) clears the busy byte, fixes the selection in
  Spillover, sends the load-done MIDI messages (`0x28091730`) and clears the edited flag; the snapshot listener
  resumes. For a load that runs in the app task itself, this happens after the load returns.

### Editor 0x15: the edit-buffer write

[verified offline] `0x28104584` posts 0x1003 (begin), then 0x1103 (done) or 0x1203 (failed), around `0x28106acc`,
which holds dsp_model_lock for the whole apply (`0x28106a24` checks the header and reads the offset table,
`0x280fdeb4` applies). Compared with a stored load: no preset mutex, no meters off, no Spillover flip, no files
touched, the current pair unchanged, key 12 ignored (no IR remap). Order: bulk begin; DSP 1 (key 1), then DSP 0
(key 0); a failing or missing key 1 clears both DSPs before key 0 is applied, and a failing key 0 clears both again;
**bulk end right after the paths**; footswitches; controllers; Command Center; key 5; `0x280fc484`; snapshots; key 6
selection (`0x280fc5fc`, `0x281043ec`); then the favourites links (`0x280b2aa4`) and the completion. Each section
fails on its own and gets its own defaults. 0x1103 refreshes the selected block and [inferred] releases a hotkey
(`0x2809c580`); it does not fire Command Center instants and does not clear the edited flag.

### Saving

- [verified offline] Both save calls run `0x281071ac`: (1) the preset mutex only, not dsp_model_lock ([inferred] the
  models are read section by section while other tasks may edit); (2) copy the current preset's marketplace
  attributes to the target (`0x28107904`) and refresh the IR UI; (3) `0x28106af4` writes the stored file (a
  marketplace target: delete its user and raw files and write the marketplace store; writer `0x280fdb94`, in
  Spillover `0x280fdc74`, which takes the other DSP's section from the stored file via `0x280fbea0`); (4)
  `0x28106c54` writes the raw cache; (5) unlock; then event 0x0301 (save done).
- [verified offline] `0x28104670` then renames the slot in the setlist file (0x0801) and calls `0x281056bc`, which,
  holding dsp_model_lock, loads (s, p) when it differs from the last requested pair: "save to another slot"
  switches to that slot.

### When files are written

- **Stored preset file.** [verified offline] User saves; a load that returned 1; librarian 0x05 / 0x08 (bytes as
  sent). Deleted by clear (reset bit 16 included) and by loading an empty slot.
- **Raw cache.** [verified offline] After every save; after a load when it is missing; at boot for every slot with a
  preset and no cache (`0x28106fe8` loads each through `0x28106e50` with the roots muted, showing "Rebuilding
  Preset"). Deleted by imports, clear, any load error (then rebuilt) and reset bit 12 (`0x28105980`, all 1,026).
- **Setlist file:** rename, save-as, swap, clear. **Globals:** settings 0x1c / 0x1d after every load once booted.

### The "edited" flag

- [verified offline] One byte, `0x2818da89` (home view `0x2818c21c` + 0x186d); nothing persistent. The setter
  `0x280d5d14(view, v)` also shows or hides the indicator picture (view+0x1820), except while view+0x61 is set or on
  two other pages. Editor 0x17 reports it as key **0x75** (getter `0x280d5d08`).
- **Set to 1** [verified offline] by about 45 edit sites through `0x28091ec4(1)`: editor 0x31, 0x32, 0x38, 0x43,
  0x44, 0x5C-0x5F, 0x66 and 0x7B directly; the footswitch, Command Center and snapshot views; the app's core-change
  handling (`0x2809016c`, events 4/7, 4/8, 5/x, 6, 7, 8); the home view handler. [inferred] Block edits such as
  0x28 / 0x1E arrive as core events, and the snapshot event {2, 0x0d} sets it from setting 0x87. Ignored while the
  busy byte is set or the app is not ready (`0x28093000`).
- **Cleared** [verified offline] by event {1, 6} (load done), {1, 3} (save done), boot (`0x28093c66`) and home view
  init `0x280d7488`. Loading from the editor (0x14) clears it; 0x15 does not ([inferred] core notices during the
  rebuild may even set it). The busy byte is set by {1, 5} and cleared by {1, 6}.

### No undo in the firmware

[verified offline] None of the 112 registered editor commands is an undo, redo or revert, and no copy of the previous
edit buffer is kept: `0x281e3f58` holds the last 0x15 blob only until the next 0x15 / 0x55 / 0x56. Copies that are
not undo: the stored file and raw cache (a reload reverts to the saved preset), the block clipboard, the snapshot
clipboard and the per-snapshot block-state backup. [inferred] HX Edit's undo therefore resends state, as a whole
buffer (0x15) or as single commands (0x28, 0x1E, ...).

## Stock issues a feature or editor should not trigger

- **(a) Outputs stay muted after a failed load with a pending MIDI snapshot.** [verified offline, read; not seen on
  a unit] A CC 69 that arrives while a Program Change load is pending sets `0x2818f58e`, which moves the bulk end to
  step 12. Step 12's bulk end runs only when there is no sticky error, so if any section from key 5 on fails, the
  bulk update opened in step 1 is never closed: the root-mute nesting count (flow+0xA8C, dsp_flow.md) stays at 1, so
  both DSP outputs stay muted through every later load, and the DSP-manager batch depth stays 1, so later batched
  parameter sends are never flushed. Only a reboot recovers. Avoid it: only store presets whose sections all load,
  never set the pending-snapshot byte from a feature, and pair every bulk begin with a bulk end on every path.
  [inferred] The byte is set from the MIDI receive context while the loader runs in the app task: set between steps
  6 and 12 it causes a second, harmless bulk end (the counts stop at 0) with the unmute before the recall; set after
  step 12 it stays set, and the next load defers its bulk end and recalls that stale snapshot.
- **(b) Save to another slot against a load: lock order.** [verified offline, code read; timing inferred] Loads take
  the preset mutex `0x281ee44c`, then dsp_model_lock. Save-as to a different slot (`0x28104670`, editor 0x46 /
  0x47 in the session task) ends in `0x281056bc`, which holds dsp_model_lock and then calls `preset_load`, taking
  the preset mutex second. Racing a footswitch, MIDI or editor 0x14 load in another task, each can hold the lock the
  other waits for; the kernel has no lock timeouts, so both stop for good. Avoid it: take the preset mutex before
  dsp_model_lock, never call `preset_load` while holding dsp_model_lock, and do not issue a save-as while a load is
  pending or running.
- **(M) Librarian swap and "save to current".** [inferred] Librarian 0x07 swaps two setlist entries but leaves the
  current pair on the old index, so a later save to the current slot (save dialog, CC 74) writes the live preset over
  the preset that was swapped in, unless the host reloads or reselects after 0x07.

## Hook points

- **Loading from a feature.** [inferred] Call `preset_load 0x28104484(setlist, preset)` from the app task, holding
  no lock; it posts the events that clear busy and edited. Do not check for "load failed" (0x0701): it does not
  report parse errors. Read the result back through editor 0x16 / 0x17 instead.
- **Saving from a feature.** [inferred] Call `0x280dbd18` on the snapshot model first, as the UI does, then
  `0x28104618` for the current slot. A preset file written by any other path needs that slot's raw cache deleted.

## Open questions

- **Issue (a) on a unit.** Settle offline by emulating `0x280fe4e0` on a RAM image of a running unit with
  `0x2818f58e` set and a damaged key 3, and watching for the missing `appDsp_bulkUpdate(0)`; on a unit only with a
  spare preset and a recovery plan (CC 69 during a PC load of a preset with a damaged key 5..10 section).
- **Issue (b)'s window.** Settle by timing a save-as against a MIDI PC load on a unit with a spare slot.
- **Who calls `0x28104e50`.** Settle with a search for reads of the preset state's callback word.
- **Setting 0x87** in the {2, 0x0d} handler, **event class 5 '+'** (`0x280bbba4`) and the **MIDI messages sent at
  `0x28091730`**. Settle with static reads of those handlers.
- **`0x28124f30`** (an auto-impedance pass?). Settle with a static read of `0x2811964c`.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2808ffdc` | app_onPresetMgmtEvent | H | handler for all preset-management groups: queues the 20-byte event to the app event queue (selection events 0x13 deduplicated) |
| `0x2809160a` | app_presetEventCase | H | app event code, group 1: code 5 sets busy 0x2818a325; code 6 clears busy, Spillover selection fix, MIDI out, clears edited; code 3 (save) clears edited |
| `0x28091ec4` | app_markEdited | H | (v): homeView_setEdited(0x2818c21c, v) unless busy; ~45 edit sites pass 1 |
| `0x280933bc` | app_init2 | M | bl 0x28104274 (b.w presetMgmt_init 0x28106000) at 0x280934cc confirmed |
| `0x280a2284` | cc_sendOnPresetLoad | H | Sends instant 1-6 (or arms wait = value*50 ms) and re-sends FS CC-toggle / CV-toggle / Ext Amp states after a preset load |
| `0x280a257c` | cc_onPresetEvent | H | Preset-management event handler: event {1,6} -> cc_sendOnPresetLoad; {3,0x11} -> 0x2809c580 (hotkey release, name M) |
| `0x280a373c` | cc_loadPreset | H | key 2 loader; unknown key -> -3 |
| `0x280aa838` | ctrl_loadPreset | M | Rebuilds lists and entries from the preset blob (map or legacy record), then re-applies current EXP 1/2/3 positions when settings 0x42/0x47/0x48 == 2 (flags +0x255a..c) ... |
| `0x280b2aa4` | favorites_matchAll | H | runs the match for positions 0..31 |
| `0x280b6850` | fsPerf_presetUp | H | preset index +1 (wrap at 127) in the current setlist, load |
| `0x280b6c78` | fsPerf_presetDown | H | preset index -1 (wrap to 127), load |
| `0x280b7a04` | fsPerf_doSwitch | H | (view, fs): commits a pending assignment if armed, then dispatches on the switch function type (table 0x28185324): type-1 index jump at 0x280b7a70 'subs r3,#1; cmp ... |
| `0x280bb1e4` | fsPedalEdit_onKey | H | FS1-6 select parameter (hold: alternate form), FS7 back to overlay 1, FS8/9 page, FS10/11 value -/+ (hold repeats), FS12 exit, hold FS12 save + exit |
| `0x280bbba4` | fsView_saveNoCapture | M | class-5 event '+' handler: saves to the current slot without snapshotModel_280dbd18 |
| `0x280c1704` | fsStomp_loadPreset | H | key 3 loader: {7 EXP byte, 8 array 13 of node lists, 5 string list}; node-map jump table 0x280c1b3a keys 8..16 (8 = legacy layout shift); others -> -3 |
| `0x280c3838` | gsInsp_onKey | H | GS inspector class 1: press+release 6/7 page left/right (bounded by g_gsPageCounts), 5 toggles mode +0x44 (factory-reset page) |
| `0x280c7a98` | midiIO_deferredWork | H | Callback of signal 0x281b8854, runs in the app task: pending PC/preset-step load (flag 0x281b8851 -> 0x28104484(setlist 0x281b87c8, preset 0x281b87c4)), looper-block cmd ... |
| `0x280c7d98` | midiIO_globalCC_cc74 | H | case 0x4a (CC 74, any value): saves the live preset to the current slot from the MIDI receive context, without the snapshot capture |
| `0x280d0c40` | setlistView_onTick | H | counts +0x6d down and loads (+0x58, +0x59) |
| `0x280d0f8c` | setlistView_onKey | H | keys 0xb/0x12/0x13: loads (setlist +0x58, preset 0) |
| `0x280d56b8` | homeView_onTick | H | sfv-tk: counts +0x19a1 down and loads the pending preset with 0x28104484 |
| `0x280d5d08` | homeView_getEdited | H | returns view+0x186d (editor 0x17 key 0x75) |
| `0x280d5d14` | homeView_setEdited | H | (view, v): writes the edited byte view+0x186d (0x2818da89) and shows/hides the indicator image view+0x1820; ignored when the app is not ready, or v=1 while busy |
| `0x280d7488` | homeView_init | H | builds title labels, title icons, link icons, move icon and both paths' widgets (0x280d4400); +4 = change callback 0x280d6065 |
| `0x280d8594` | confirm_onKey | H | layer 9 keys: knob 1 cancel, knob 6 performs kind +0x1c (copy/swap snapshots, swap footswitches, clear favourites, spillover / path 2) |
| `0x280dbd18` | snapshot_captureLive | H | before preset save (editor 0x45-0x47, save view): copy live block on/off, param values, CC states, Preset BPM (if Per Snapshot) and EXP toggle into the current record |
| `0x280dc8e4` | snapshot_deserialize | M | parses the same map back (keys 6/7/8 seen); per-snapshot body not fully read |
| `0x280e9f08` | editorNotice_suppress | H | (1/0) counter 0x281c3b6c; editor_postNotice 0x280ea058 drops notices while it is non-zero |
| `0x280eedb8` | lib_deferredReload | H | app signal callback: if the import flag is set, reloads via 0x28104574 |
| `0x280f364c` | edcmd15_setEditBuffer | H | async: collects the str16 pieces, runs 28104584, then sends the completion; HX Edit waits for the whole rebuild |
| `0x280f7f30` | appEvent_queue | M | copies an event into a pooled node, links it under the queue mutex, wakes the consumer task when posted from another task; dropped if the pool is empty |
| `0x280fb6b8` | preset_loadSettings | H | (see the note) |
| `0x280fc484` | presetSettings_push | H | pushes each id of the per-preset settings table through appGlobalParams (source 9), then ids 0x1e and 0x86 |
| `0x280fc5fc` | preset_loadSelection | H | key 6 parser {0x62 selected block, 0x1a byte}; also reads the legacy {4: ...} form |
| `0x280fdb94` | preset_serialize | H | top fixmap (9 + IR present), key 7, key 0 (DSP0), key 1 (DSP1) via signalFlowPack_28101560, then 0x280fba40; fills table words 0,8,1,2 |
| `0x280fdc74` | preset_serializeAlt | H | alternation-mode variant: key 0 = live DSP (0x28093ed0), key 1 = stored records of the other DSP or nil |
| `0x280fdeb4` | editBuffer_applySections | H | editor 0x15 apply: bulk begin, key1 then key0 paths, bulk end, FS, controllers, CC, key 5, 0x280fc484, snapshots; each section fails on its own |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x280fe4e0` | presetFile_applyStored | H | stored-preset loader: bulk begin, key 12, DSP1, DSP0, key 5, bulk end (point depends on EXP setting 2 / pending MIDI snapshot), FS, controllers, CC, selection ... |
| `0x281043ec` | select_block | H | (pos, row): stores the selection and posts preset-manager message {3, 0x13, new pos, old pos, row, old row} |
| `0x28104484` | preset_load | H | (setlist, preset): meters off, event 0x0501, Spillover flips the live DSP, profiler, 0x28106e50, event 0x0601 or 0x0701 (0x0701 only when the Globals write of 0x1c/0x1d ... |
| `0x28104574` | preset_loadPair | H | load from a {setlist, preset} pair; librarian reload path (0x280eedb8) |
| `0x28104584` | editBuffer_write | H | editor 0x15 body: events 0x1003 / 0x1103 / 0x1203 around 0x28106acc |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x28104670` | preset_saveAsNamed | H | 0x281071ac, event 0x0301, rename in setlist (0x0801), then 0x281056bc (loads the slot if it is not the last requested one) |
| `0x28104780` | preset_clearSlot | H | 0x2810732c (delete preset/raw/marketplace files, name "New Preset") then event 0x0b01; no reload |
| `0x281047e0` | preset_swapLibrarian | H | librarian 0x07: 0x28105720 swaps two setlist entries and rewrites the setlist file; current pair not moved; event 0x0901 |
| `0x2810484c` | preset_swapUi | H | setlist view: 0x281057bc swaps entries, rewrites the setlist file and moves the current pair to the target; event 0x0901 |
| `0x28104e50` | preset_reloadRequested | M | reloads the last requested pair (S+0x500/0x504); stored as a callback at S+0x5520 by presets_initStores; caller not found statically |
| `0x281056bc` | preset_loadIfNew | H | (see the note) |
| `0x28105980` | rawPresets_deleteAll | H | deletes raw files 0..0x401 (reset bit 12 path, caller 0x28114dae) |
| `0x28106204` | setlist_entryFor | H | (s, p) -> 0x24-byte setlist entry {u32 file index, name}; other setlists through a one-setlist cache at +0x3250 (reads flash, no lock) |
| `0x28106a24` | editBuffer_apply | H | checks "l6-helix", reads the offset table (clamped), 0x280fdeb4, then key 6 selection via 0x280fc5fc + 0x281043ec |
| `0x28106acc` | editBuffer_applyLocked | H | dsp_model_lock around 0x28106a24 |
| `0x28106af4` | presetFile_write | H | writes the stored file of a slot (marketplace target: deletes user + raw, writes marketplace store); writer 0x280fdb94, Spillover 0x280fdc74; table rewritten after a ... |
| `0x28106c54` | rawPreset_write | H | writes the raw cache file (writer 0x280fc29c, Spillover 0x280fc398) |
| `0x28106d8c` | presetFile_loadStored | H | open normal (+raw if any), 0x280fe4e0; error with raw -> delete raw and retry from normal; result 1 -> rewrite file; writes raw when missing; always returns 0 |
| `0x28106e50` | preset_loadLocked | H | preset mutex 0x281ee44c + dsp_model_lock around 0x28106d8c; in-progress flag S+0x4fc; loads another setlist file when needed; stores current/requested pairs; after boot ... |
| `0x28106fe8` | rawPresets_rebuildMissing | H | boot: for all 8 x 128 slots with a preset but no raw file, load it (0x28106e50) to build the raw file; roots muted, helixCoreExt_setSub12(1) |
| `0x281071ac` | preset_saveLocked | H | preset mutex; copy marketplace attributes; ir_uiRefresh; 0x28106af4; 0x28106c54; no dsp_model_lock |
| `0x28107904` | presetMarket_setInfo | M | (file, 0x7b market flag, 0x7c bool, 0x7d u32) -> 0x28102ddc on the marketplace index; called from the 0x05/0x08 validator. Field meanings beyond the flag not traced |
| `0x28107970` | loadProfiler_start | H | starts the preset load-time profiler (16 stage stamps) used by reset mode 14 |
| `0x28107a28` | loadProfiler_stage | H | (stage): timestamp a profiler stage; no effect on loading |
| `0x2811964c` | appDspFlow_firstBlockImpedance | H | scans positions in path order, returns rec+0x48 of the first block (setting 0x7f selects which), default 8 |
| `0x28124f30` | appDsp_afterSettings | M | after key 5 on load: per-DSP pass through 0x2811964c (impedance lookup), like 0x28124e24 |
| `0x28125af4` | appDsp_sendTempoBracket | M | sub 0x10, setting 0x41 gate; DSP: nonzero -> DM 0xc74a1 flag, zero -> 0x17b537 |
| `0x28125fa4` | appDsp_bulkUpdate | H | begin's early returns after setHold(1) leave both ports corked, roots muted and sub 0x0F raised; the caller 280fdeb4 ignores begin's result and always runs end, which ... |
| `0x2813817c` | core_irRemapReset | H | (h): core+0xc08\[i\] = i for i = 0..0x80; callers irStore_reloadPresetIrRefs, preset_remapIrListByMd5, preset_loadFromFile |
| `0x2814e028` | meters_allOff | H | dsp_model_lock + 0x2814da30: unsubscribes the input/output level meters of both DSPs |
| `0x28150914` | setting_setById | H | (ctx=*(0x282c69b0), id<0x17e, &{u8 tag, u32}, source) -> setting_set 0x2814f448; ids 15/16 need tag 3 (float) and go to both DSPs (sub 0x84) only while mode flag ... |
| `0x2818a2e8` | g_expPositionMirror | H | settings 0x42 / 0x47 / 0x48 (EXP 1-3 position) when int; value 2 moves the load's bulk end after the controllers |
| `0x2818a324` | g_presetBusy | H | set by preset event {1,5}, cleared by {1,6}; blocks edited marking and pending MIDI loads (app_28093018) |
| `0x2818c21c` | g_homeView | H | home view struct 0x19bc B (layout in findings.txt part 1) |
| `0x2818da88` | g_presetEdited | H | byte: unsaved-changes flag of the live preset (home view +0x186d); not persistent |
| `0x2818f58e` | g_snapPendingMidi | H | snapshot model +0x19b2 (0x2818dbdc+0x19b2): CC 69 received while a PC load is pending; +0x19b3 the snapshot; recalled at the end of the stored load |
| `0x2818f624` | g_presetSpillover | M | setting 128 mirror (Preset Spillover; UI string "Preset\nSpillover"): alternate DSPs on preset load |
| `0x281e3f58` | g_blob5000 | H | 0x5000 buffer shared by editor 0x15 (edit buffer) and 0x55 / 0x56 (Globals backup), no lock |
| `0x281ee44c` | g_presetMutex | H | recursive mutex S+0x4f4 held by load (0x28106e50), save (0x281071ac), delete (0x2810732c) |
| `0x281ee454` | g_presetLoading | H | byte S+0x4fc: a stored load is running |
| `0x281ee458` | g_presetRequested | H | S+0x500/0x504 {setlist, preset} last requested (init 9 / 0x81) |
| `0x281ee460` | g_presetLoadingPair | H | S+0x508/0x50c pair being loaded (save and raw writer use it while S+0x4fc is set) |
| `0x281ee468` | g_presetCurrent | H | S+0x510/0x514 current {setlist, preset} |
| `0x281ee64c` | g_presetLoadDesc | H | 0x188-byte descriptor of the loader: +0 file index, +0x18 normal file, +0x6c normal present, +0xd0 raw file |
