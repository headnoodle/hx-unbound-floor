# HelixCore: the engine between the UI and the DSPs

HelixCore is the layer of the Floor's ARM main program (firmware 3.80.0, Entry 0) that every block, parameter,
bypass, tempo and preset change goes through: the UI, the USB editor, MIDI, snapshots and the preset loader all call
its entries, and it drives appDsp and the DSPs underneath ([dsp_flow.md](dsp_flow.md)). This note is for feature
authors: the core object, the lock and calling pattern, the change notices, how a preset is applied to a DSP, how a
block's model is set or swapped (NAM included), and which entry does what. ARM addresses are Thumb code addresses:
even, add 1 to call. Function names are ours. Everything is [verified offline] (read in full) unless tagged; values
marked [verified on a unit] come from a read-only SDRAM read of an idle unit with a 7-block preset (2026-12-01).

## At a glance

Every public entry follows the same pattern; notices reach the UI later, on the event-bus task:

```mermaid
sequenceDiagram
    participant C as caller task (UI, editor, MIDI, preset load)
    participant API as HelixCore entry
    participant INT as coreInt function
    participant AD as appDsp and the DSPs
    participant L as listener slot at core+0x42a0
    participant BUS as event bus task
    C->>API: handle 0, position, query, value
    API->>API: library and core ready checks, decode the position
    API->>API: dsp_model_lock, the recursive mutex at core+8
    API->>INT: one internal call
    INT->>AD: element change or parameter set
    API->>L: 0xa8-byte notice record
    L->>BUS: copy the record into the event bus 0x281db354
    API->>API: dsp_model_unlock
    API-->>C: 0 or a negative error
    BUS->>BUS: subscriber 0x28090ea0 updates the UI models, without the core lock
```

## Key facts

- **The core object.** One object at `0x284e03c0` (pointer at `0x284e5758`), `0x5398` bytes, zeroed and given its
  mutex by `0x2813c494` (from helixCore_create `0x28137bcc`) and filled by coreInt_init `0x281434dc` (appDsp, tuner,
  32 empty blocks, inputs / outputs / split / join, both DSP paths reset, meter subscriptions). The handle every
  entry takes is 0, stored at `0x284e66f8` and returned by current_preset() `0x28114a1c` [verified on a unit].
- **Core fields.** +`0x0000` handle (0, copied into every notice); +`0x0004` the library object `0x284c9460`
  (registry mutex; its byte +8 is the library state, 2 = up); +`0x0008` the core mutex; +`0x0010` state byte: 0
  created, 2 ready, 3 busy (a DSP is being loaded from or saved to a preset); +`0x0014` 32 block records (below);
  +`0x0A94` the looper's block index (block type `0x16`, one looper across both DSPs, -1 none); +`0x0A98` the IR
  table, 4 entries of `0x5C`: block index (-1 free), raw IR index A / B, IR slot A / B (1-based), the IR identity
  strings A / B at +`0x14` / +`0x35` (`0x21` bytes each: the preset's IR identities, not display names) and the
  model count at +`0x58`; +`0x0C08` the IR remap, 129 words from the preset's IR index to the IR store slot (identity
  when nothing is remapped); +`0x0E0C` the four path inputs 1A, 1B, 2A, 2B, +`0x0F5C` the four outputs, +`0x10AC`
  two splits, +`0x1154` two joins (records of the same `0x54`-byte form as blocks); +`0x11FC` / +`0x1204` the split
  / join column per DSP (-1 = at the path-B input / output); +`0x120C` per DSP `0x10` bytes: the `{kind, index}` of
  path A's source and path B's source (kind 4 at +`0x1214` = a split feeds path B), +`0x122C` the same for the sinks
  (kind 5 at +`0x1234` = a join); +`0x1268` tempo source byte, +`0x1269` global BPM and +`0x126E` preset BPM (packed
  `{tag 3, float}`, both 120.0 [verified on a unit]); +`0x3298` the synthesized cab IR (`0x400` samples); +`0x429C`
  a byte that holds back cab-IR rebuilds during a bulk apply [inferred]; +`0x42A0` the listener table (15 words);
  +`0x42E0` the tuner object (`0x218` bytes) and +`0x44F8` its callback; +`0x5000` the looper output subscriptions;
  +`0x505C` appDsp; +`0x50EC` the clipboard, one `0x122`-byte position record (kind byte 8 = empty); +`0x5331` /
  +`0x5332` / +`0x5333` three flags setParam reads (position by posToElement / caller already holds the lock / send
  no notice), zero at create and written nowhere in the program, so always 0; +`0x5334` timing counters.
- **Block records** (core+`0x14` + i x `0x54`, i = DSP x 16 + row x 8 + column, rows = path A, path B):
  +`0x00` the appDsp element index (-1 empty); +`0x04..0x53` a `0x50`-byte descriptor: +`0x04` dual flag (a
  two-model block), +`0x08` / +`0x0C` model symbols A / B (`0x2f2` none), +`0x10` / +`0x14` preset model ids A / B
  (-1 or `0xffff` none), +`0x18` / +`0x19` / +`0x1C` browser category / subcategory / item of model A (category
  `0x12` = looper), +`0x2C` / +`0x2D` / +`0x30` the same for model B, +`0x40` element kind (0 empty, 1 block, 2
  split, 3 join, 4 input, 5 output), +`0x44` block type, +`0x48` / +`0x4C` symbols A / B again, +`0x50` the linked
  favourite index (-1 none, reset to -1 on a model change). The unit's amp record read element `0xE`, kind 1, type
  `0x11`, as this layout says [verified on a unit].
- **Positions.** An entry's position is 0..`0x27`, 20 per DSP: +0 input A, +1..+8 path A, +9 output A, +10 input B,
  +11..+18 path B, +19 output B; on a DSP with a split, +10 / +19 address the split / join. A block's index is
  p - 1 - 2 x (p / 10). Inside, an address is `{u8 kind, u32 index}`: 0 / 2 input, 1 / 3 output, 4 split, 5 join,
  6 block 0..31, 7 the looper block, 8 none.
- **Values** are packed 5 bytes `{u8 tag, u32}` at the API and in preset records (tags 1 byte / bool, 2 int, 3
  float, 4 string, 6 blob), 8 bytes `{tag, pad, u32}` inside (converters `0x28143960` / `0x281439b4`); floats
  compare equal within 1e-5. A parameter query is `{int sel, int paramIdx, u8 kind}`: sel -2 = model A (or the only
  model), -3 = model B; kind 0 = a model parameter, 1 = a block (harness) parameter.

## The lock and the calling pattern

- **Every public entry** takes r0 = handle 0, then: library state (`0x284c9460`+8) == 2, else -`0x2C`; core state
  == 2, else -`0x133` while busy (3) and -`0x2C` otherwise; decode the position; dsp_model_lock; **one** coreInt_
  call; the notice; unlock. Errors: -3 bad argument, -`0x12D` wrong position kind, -`0x12E` model id does not match,
  -`0x12F` does not fit, -`0x131` a second looper, -`0x23` a move that changes nothing.
- **dsp_model_lock** `0x2813e63c` / unlock `0x2813e654` (veneers `0x281474d8` / `0x281474dc`) take the kernel's
  recursive mutex at core+8 (`{owner task, count}`, no time-out). A task that already holds it can call any entry:
  the lock nests. Call it from a task, never from an interrupt (there it returns -1 without locking).
- **Internal functions (coreInt_) never lock and never notify.** Outside HelixCore, the preset-management code and
  ctrl_apply `0x280a7950` take the lock themselves. Exceptions: libInit `0x28137b04`, create and muteAll `0x28137e48`
  take the registry mutex instead; the IR-remap helpers, the model-info getters, get / set block favourite,
  `0x28147640` (reload the join defaults, only for an empty preset) and `0x2814a620` (sub `0x12` to both DSPs) take
  none.
- **Rule for a feature:** call the public entries from any task with handle 0. To make several internal steps one
  change, take dsp_model_lock, call the coreInt_ functions, post the notices the matching entry would post (below),
  then unlock [inferred from the pattern]. Expect -`0x133` while a preset is loading or saving.

## Notices

- **Record.** The sender builds a zeroed `0xA8`-byte record on its stack: +0 handle, +4 u16 code = event x 256 +
  category, +6 source byte (10 = a core entry; some senders take it from their caller), +8 payload. Category c uses
  listener slot c for 1..10 and c - 1 for 11..14 (tuner categories 10 and 11 share slot 10); an empty slot means no
  notice. The callback runs in the sender's task with the core lock held.
- **The callback table** is filled only by app_init2 `0x280933bc` through helixCore_setListeners `0x28137ec0`:
  every slot `0x2808f708`, slot 9 (settings) `0x2808f6fc` [verified on a unit]. Both copy the record into the
  **event bus** `0x281db354` (its own task, stack `0x1400`, priority `0x3D`), whose subscriber `0x28090ea0` handles
  it later without the core lock. The 15th word holds a stale non-function value on the unit; no category uses it
  [inferred]. A new listener should do as the stock ones do: copy and return.
- **Codes** (payload offsets in the record). setParam and the step entries send `0x1406` only when the value really
  changed.

| Category | Codes |
|---|---|
| 1 | `0x0301` preset reset (also editor notice `0x4102`) |
| 2 | `0x0402` DSP loaded `{+8 dsp, +0xC data}` |
| 4 | `0x0704` split moved, `0x0804` join moved `{+8 position}`, `0x0904` DSP flow state `{+8 dsp}` |
| 5 | `0x2F05` model about to change `{+8 position, +0xC model record}`, `0x0A05` block model changed (also re-subscribes the block's meters), `0x0B05` split type `{dsp, id}`, `0x0D05` block moved `{+8 from, +0xC to}`, `0x0E05` block cleared `{+8 position, +0x10 old model}`, `0x0F05` looper set, `0x1005` looper removed, `0x1105` block enabled `{position, enabled, source}`, `0x1205` split bypass, `0x2705` positions remapped (a 40-entry map at +8) |
| 6 | `0x1406` parameter changed `{+8 position, +0xC 9-byte query, +0x15 5-byte value}`, `0x1506` / `0x1606` split / join parameter |
| 7, 8 | `0x1707` path input source, `0x1808` path output |
| 9 | `0x1909` global setting `{+8 id, +0xA value}` |
| 10, 11 | tuner: `0x1A0A` on / off, `0x1B0A` reading, `0x1C0B` (tuner parameter `0x105A`), `0x1E0B` mode, `0x200B` reference, `0x220B` string offsets on, `0x230B` string offset |
| 12..14 | I/O meters: `0x290C`, `0x2D0D` / `0x2E0D`, `0x2A0E` / `0x2B0E` (level over a threshold) [inferred: senders read, meaning from their callers] |

## Applying a preset to a DSP

- **Entry.** helixCore_loadDspFromPreset `0x28137f30(h, dsp, data, len)`: lock, state 3 (other entries now give
  -`0x133`), core_applyDspRecords `0x28146c14`, state 2, notice `0x0402`, unlock. Clearing uses `0x28137c88` /
  `0x28137d30` (notice `0x0301`); saving `0x28137fd8` builds the DSP's `0x16A9`-byte image (`0x281401d8`).
- **core_applyDspRecords**, in order: mute the DSP's root; the looper first (one per unit: keep, move, remove or
  recreate); coreInt_resetDspPath `0x28143150` (mute, clear the flow, unmute, empty the 16 block records, bypass the
  split, re-read inputs / outputs / split / join, clear this DSP's IR-table entries); then the 20 position records
  (`0x122` bytes each) in the order of the table `0x284e0350` = 0, 9, 11..18, 10, 19, 1..8: input A, output A, the
  path-B blocks, split, join, then the path-A blocks [verified on a unit: the table holds exactly that order; set at
  library start by `0x2813e670`]. Each record must fit its position (else -`0x12E` and the DSP's load stops) and
  goes through coreInt_applyPositionRecord `0x28144f50`; finally unmute. There is no outer cork (`0x2811d164` does
  nothing); appDsp corks per change.
- **coreInt_applyPositionRecord** applies one record of any kind: input / output source and parameters, split / join
  model and parameters, or a block: its model (`0x28143c40`), its IR-table entry (IR slots found again by the
  record's IR identities), parameters through coreInt_setParam with sel -2 / -3, cab IRs, and the enable last
  (`0x2813d720`). It sends no notice. Paste, the model browser (`0x28147dc8` / `0x28147e94`), block moves across
  DSPs (save, remove, re-apply) and the looper use it too. Snapshot recall does not: it calls setParam,
  setBlockEnabled and the split bypass per change ([snapshots.md](snapshots.md)).

## Setting or swapping a block's model

- **helixCore_setBlockModel** `0x281388c8(h, position, {u8 dual, u32 model A, u32 model B})` (forced variant
  `0x28138aa4` reloads even the same model): build the address and descriptor (`0x28141264`); check the model's kind
  fits the position and return at once when it is the same model (`0x2813e878`, before the lock); lock; check it
  fits (`0x2813ec30`: one looper, the type rules and the DSP cost); notice `0x2F05`; coreInt_setBlockModel
  `0x28143c40` (through `0x28143fd4`, forced `0x28143fdc`); favourite index -1; notice `0x0A05`; unlock. A split or
  join model goes to `0x28140800` / `0x28140ac8` with `0x0704` / `0x0804`.
- **coreInt_setBlockModel** `(core, address, descriptor, force)`: skips when not forced, the models are the same and
  no favourite is linked; otherwise builds the appDsp change request (`0x28140654`) and commits it (`0x28143b30`:
  appDsp_applyBlockChange, Auto impedance, the record, the looper index). **The new model starts at its defaults.**
  Current values are kept only when the old and new blocks are both two-model types (`0x10`, `0x12`, `0x20`, `0x21`)
  and one of the two models is unchanged: that model keeps its parameters. Then the tempo is resent (global or
  preset BPM by core+`0x1268`) and cab models rebuild their cab IR.
- **User defaults.** The model browser (block_assignModel `0x28148a84`) and the editor's command `0x28` and the
  inspector's model knob (`0x28148a8c`) share `0x28148908`: it loads the model's user-default record, stops the
  looper if a non-looper replaces it, then for a block calls core_setBlockAtPosition `0x28147dc8` (lock, kind check,
  applyPositionRecord, notice `0x0A05`), so the defaults go in with the model; a looper goes to `0x28147e94`
  (notice `0x0F05` plus split / join moves); the other cases (split, join, inputs / outputs, a dual block keeping
  model A) use `0x281388c8` (UI) or `0x28138aa4` (editor).
- **NAM** (an amp: block type `0x11`, browser category `0xC`, one model) takes the block route with no branch of its
  own; its limits (2 amps per DSP, fx records 13..15) are applied by `0x2813ec30` ([dsp_flow.md](dsp_flow.md)).

## Parameters, bypass, IR, tempo and selection

- **Read** `0x2813aab8` -> coreInt_getParam `0x2813ee40`: the value appDsp caches, never a DSP read.
- **Set** helixCore_setParam `0x2813abdc` -> coreInt_setParam `0x2813f3f4` -> appDsp_setParamLocked; IR blocks
  (category 15) parameters 0 / 6 update the IR table; four cab parameters rebuild the cab IR (`0x2813eff0`); notice
  `0x1406` on change. Sel -2 at positions +10 / +19 sets split / join parameters (`0x2813d3c4` / `0x2813d548`).
- **Step** core_adjustParam `0x2814b134(h, position, query, delta, accel)` -> core_stepParam `0x2814ad70` -> notice
  on change. Also: parameter info `0x2814a834`, format a value without setting it `0x2814a9a4`, reset to default
  `0x2814aca8`, TempoSync redirect `0x28148088`, TempoSync toggle `0x2814a3dc`; user defaults load / save / clear
  `0x2814b464` / `0x2814b488` / `0x2814b4d0`.
- **Bypass** get / set `0x2813a7ec` / `0x2813a894` and core_setBlockEnabled `0x281483d0` (with a source byte) end in
  one setter for every element kind, `0x2813d720` (appDsp element +`0x20` bit 0; Auto impedance re-run when Global
  Setting 127 is 1); notice `0x1105`. Split bypass `0x2814849c` (`0x1205`).
- **IR table**: store `0x2813cbc8`, set an identity string `0x281381a4`, follow a block move `0x2813cd50`, resync
  after the IR store changes `0x28138068` (finds each IR by its identity, retargets the IR Index parameter,
  notifies); remap get / find / reset `0x2813814c` / `0x28138164` / `0x2813817c`.
- **Tempo**: `0x2813ae68` -> coreInt_setGlobalSetting `0x2813c5e0`: id 14 the tempo source (+`0x1268`), 15 the
  global BPM, 16 the preset BPM; each sends the selected BPM (global when +`0x1268` is non-zero) as sub `0x84` to both
  DSPs, then notice `0x1909`. Preset BPM read `0x2813af5c`; tap `0x281481d0` (sub `0x11`) and tempo bracket
  `0x28148154` (sub `0x10`) to both DSPs.
- **Selection**: the core keeps no selected block; the UI models do ([ui.md](ui.md)).

## Which task calls what

[inferred: from the callers' modules, no task ids traced]

- Boot: app_boot starts the library and creates the core; app_init2 sets the listeners; app_taskSetup mutes all
  and clears the clipboard.
- UI / app task: the model browser, inspector knobs, signal-flow moves, stomp and performance footswitches,
  snapshot select, tuner views, favourites, the looper model, timed bypass from app_onTick.
- USB editor service: the editor's block, model, move, bypass and parameter commands.
- MIDI CC and the Command Center (`0x28107460`); the preset load / save code; the background model-cache task
  (`0x2813b398`, preload sweep).
- Meter notices come from the I/O meter callbacks in the DSP receive task, which take the core lock
  ([tuner_meters.md](tuner_meters.md)).

## Hook points

- **Swap a block's model with the lock held:** call `0x28143fd4`+1 with r0 = core, r1 = pointer to `{u8 6, u32
  block index}`, r2 = a `0x50`-byte descriptor (core_modelDescFromRecord `0x281410f4`), r3 = force. Check the fit
  (`0x2813ec30`) and post `0x2F05` / `0x0A05` yourself, or call `0x281388c8` instead, which does all of it.
- **Parameter stepping:** the category-15 branch of core_stepParam at `0x2814ae34` is where the repo's IR / NAM
  filter hooks in.
- **Change notices:** a slot of the listener table core+`0x42A0` (set with `0x28137ec0`).

## Open questions

1. How the bus subscriber `0x28090ea0` routes each code to the UI models: a static read of its switch.
2. Which Tempo Select choice is core+`0x1268` = 0: a live read while switching the setting.
3. The meanings of the cab symbols `0x805` / `0x0F` / `0x829` / `0x82B`, the looper symbols `0xF94` / `0xF81`, tuner
   parameter `0x105A`, I/O options 1 / 4 / 5 / 13, preset key 18 in split / join records and the `0x0F05` payload:
   the model database's symbol names, and a live read of flow+`0x2D` and core+`0x120C` with a split preset.
4. Which task runs each entry: a live read of the running task during an HX Edit edit.
5. Who sets core+`0x429C` and when, and why `0x2814b360` (controller min / max) notifies a value it does not set:
   an HX Edit capture.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x280933bc` | app_init2 | M | bl 0x28104274 (b.w presetMgmt_init 0x28106000) at 0x280934cc confirmed |
| `0x280a7950` | ctrl_apply | H | (model, src, cc#, float bits in r3, soft-float) walks the source's list; kind0 lerps min..max (bool: <0.5 min) and sets the block param via HelixCore_2813abdc; kind1 ... |
| `0x28114a1c` | core_ctx | H | ir_title CTX_FN (thunk 0x281474c0) |
| `0x28137b04` | helixCore_libInit | H | (name1, name2): ref-counted library start (count 0x284c945c); state byte 0x284c9460+8 goes 0 -> 1 -> 2; creates the registry mutex 0x284c9460, copies the two <256-char ... |
| `0x28137bcc` | helixCore_create | H | (arg, outHandle): under the registry mutex 0x2813c494 zeroes the core at 0x284e03c0 (0x5398 B), sets *0x284e5758, creates the core mutex core+8, stores the appDsp ... |
| `0x28137c88` | core_clearAllPaths | H | clears both DSPs (0x28143150 for 0 and 1) and resets |
| `0x28137d30` | helixCore_clearDsp | H | (h, dsp): ready check, dsp_model_lock, 0x28143150(core, dsp, 0) clears that DSP's paths, 0x2813c7a4 copies the global tempo (+0x1269) over the preset tempo (+0x126e) ... |
| `0x28137e48` | helixCore_muteAll | H | (h, on): ready check, takes the REGISTRY mutex 0x284c9460 (not the core lock), 0x2813df74 = appDsp_muteAllRoots(core+0x505c, on) and starts / accumulates the mute timer ... |
| `0x28137ec0` | helixCore_setListeners | H | (h, table, unused): ready check, dsp_model_lock, 0x2813b3c0 copies 15 callback pointers to core+0x42a0 (NULL table clears them); only caller app_init2 0x280933bc |
| `0x28137f30` | helixCore_loadDspFromPreset | H | (see the note) |
| `0x28137fd8` | helixCore_saveDspToPreset | H | (h, dsp, buf, len): same frame (core+0x10 = 3 meanwhile) around 0x281401d8(core, dsp, buf, 3, len), which serialises the DSP's paths into a 0x16a9-byte buffer; no ... |
| `0x28138068` | helixCore_refreshIrBlocks | H | (h): ready check, dsp_model_lock, 0x2813f74c walks the IR table core+0xa98, re-derives the IR slot names (ir_slotIdString) and posts param notices; callers ... |
| `0x2813814c` | core_irRemapGet | H | (h, presetIrIndex): core+0xc08\[i\], the preset-IR-index -> IR store slot table (129 words, filled by preset_remapIrListByMd5 0x280fe228); no lock |
| `0x28138164` | core_irRemapFind | H | (h, slot): reverse lookup in core+0xc08 (identity hit returns at once, else the last index holding the slot, else the input) |
| `0x2813817c` | core_irRemapReset | H | (h): core+0xc08\[i\] = i for i = 0..0x80; callers irStore_reloadPresetIrRefs, preset_remapIrListByMd5, preset_loadFromFile |
| `0x281381a4` | helixCore_setIrSlotName | H | (h, pos, irSlot, which): irSlot < 0 -> 0; decode, dsp_model_lock, 0x2813ce6c writes ir_slotIdString(irSlot) into the IR-table entry of that block, name A (+0x14) or B ... |
| `0x281388c8` | helixCore_setBlockModel | H | (h, pos, modelRecord9): the set / swap-model entry. 0x28141264 builds element ref + 0x50-B descriptor from the record; blocks: 0x2813e878 (same model -> return, kind ... |
| `0x28138aa4` | helixCore_setBlockModelForced | H | identical to 0x281388c8 but calls 0x28143fdc (force 1: reloads even when the same model is there); caller 0x28148a8c only |
| `0x2813a7ec` | helixCore_getBlockEnabled | H | (h, pos, outBool): any element kind (input/output/split/merge/block); 0x2813d660 reads the element's bypass flag (0x2811f20c) and returns !bypass; empty -> 0; 16 callers ... |
| `0x2813a894` | helixCore_setBlockEnabled | H | (h, pos, enabled): 0x2813d720 -> appDsp_setBlockBypass(appDsp, elem, !enabled); returns 1 if the state changed (then, with global setting 0x7f == 1 ... |
| `0x2813aab8` | core_getParam | H | RE-CHECK: (h, pos, query, out): sel -2 at dsp*20+10 -> split params (0x2813a990), at +19 -> merge params (0x2813da34); else decode, adapt, dsp_model_lock, 0x2813ee40 ... |
| `0x2813abdc` | helixCore_setParam | H | RE-CHECK: (h, pos, query{sel, paramIdx, ...}, packed5). sel -2 on pos dsp*20+10 / +19 = split / merge model params (setSplitParam / setMergeParam, notices 0x1506 / ... |
| `0x2813ae68` | helixCore_setGlobalDspSetting | H | (h, id, packed5): known as dsp_param_send; ready check, dsp_model_lock, helixCoreInt_setGlobalDspSetting 0x2813c5e0, notice 0x1909 {id, value} (0x2813bb54); callers ... |
| `0x2813af5c` | helixCore_getPresetTempo | H | (h, out5): copies core+0x126e (preset tempo, packed {tag, u32}) under the lock; caller preset_serializeRest 0x280fba40 |
| `0x2813b398` | helixCore_preloadSweepLocked | H | (h, arg): dsp_model_lock around helixCoreExt_preloadSweep 0x281470a8; caller background model cache task 0x28093f08 |
| `0x2813c494` | core_create | H | (libObj, outHandle): only one core: core = 0x284e03c0, memset 0x5398, creates the core mutex at core+8, then under it: +0 handle 0, +4 libObj, +0x10 state 0, appDsp ... |
| `0x2813c5e0` | coreInt_setGlobalSetting | H | (core, settingId, value5): id 14 Tempo Select -> +0x1268 (u8); 15 Global BPM -> +0x1269; 16 Preset BPM -> +0x126e; after any of the three sends DSP sub 0x84 with the ... |
| `0x2813cbc8` | core_irTableStore | H | (core, entry 0x5c): copies the entry into the IR table core+0xa98 at the slot with the same block index, else the first free (-1); -0x13 when all 4 are used (confirms ui ... |
| `0x2813cd50` | coreInt_irTableFollowMove | H | (core, fromPos, toPos): when a block moves, converts both positions to block indices (p - 1 - 2*(p/10)) and rewrites the IR-table entry that held the old index; caller ... |
| `0x2813d3c4` | coreInt_setSplitParam | H | (core, dsp, query{.., paramIdx, kind}, value5): appDsp_setParamLocked on the split element, model 0 (confirms core_dsp name) |
| `0x2813d548` | coreInt_setJoinParam | H | join twin of 0x2813d3c4 (confirms core_dsp name helixCoreInt_setMergeParam) |
| `0x2813d720` | coreInt_setElementEnabled | H | (core, addr, on): appDsp_setBlockBypass(element, !on); returns 1 when the state changed and then, if Global Setting 127 Auto Impedance == 1, re-runs ... |
| `0x2813e63c` | dsp_model_lock | H | (handle): handle 0 -> v_mutex_lock(core+8); a non-zero handle locks address 8 (bogus); the mutex is the kernel's recursive mutex {owner TCB, count} (0x100891e8), no ... |
| `0x2813e654` | core_unlock | H | FINDINGS |
| `0x2813e670` | coreLib_initApplyOrder | H | fills the 20-word table 0x284e0350 with the preset-apply position order 0, 9, 11..18, 10, 19, 1..8 (the decompiler shows 8-byte stores as pairs); the unit dump holds ... |
| `0x2813e878` | coreInt_modelFitsAddr | H | (core, addr, modelRef, err): model placement code(s) from 0x281245c0 checked with 0x2813e800, both models for a dual ref |
| `0x2813ec30` | coreInt_canPlaceDesc | H | (core, addr, desc, err): block: only one looper (type 0x16, -0x131), then type rules and cost check via 0x28125a2c (move_paste_caller_a, -> appDsp_checkCostFits ... |
| `0x2813ee40` | coreInt_getParam | H | (core, addr, query{model -2 A / -3 B, paramIdx, kind}, out5): appDsp_getParam (cached values, no DSP read) packed as {tag, u32}; the read side used by core_getParam ... |
| `0x2813eff0` | coreInt_buildCabIr | H | (core, desc, modelSel, addr, muteRoots): reads the 4 cab params, synthesizes a 0x400-sample IR (0x281552dc) into core+0x3298 {n=0x400, samples}, sends it as a tag-6 ... |
| `0x2813f3f4` | coreInt_setParam | H | (core, addr, query, value5): appDsp_setParamLocked(element, model B when query\[0\]==-3 on a block, paramIdx, kind==0 = model param); IR blocks (category 15) param 0 / ... |
| `0x281401d8` | coreInt_buildDspDump | H | (core, dsp, out 0x16a9): \[0\] flow state byte (flow+1), then 20 edit records of 0x122 indexed by position (input A, 16 blocks, output A, B input + split, B output + ... |
| `0x28140654` | coreInt_buildDspChangeReq | H | (core, addr, desc, out 0x1dc): request for appDsp_applyBlockChange: {-1, element kind, dsp, row, col (0x2813eaa0), enable (0 for the looper), type, symbol A, symbol B} |
| `0x28140800` | coreInt_setSplit | H | (core, dsp, posAddr, desc): replaces the split model when different (0x28140654 + appDsp_applyBlockChange, element from flow +0x544, desc copied to core+0x10b0), then ... |
| `0x28140ac8` | coreInt_setJoin | M | join twin of 0x28140800: core+0x1158 desc, core+0x1154 element, core+0x1204\[dsp\], core+0x1234 kind 5 (or 1), post row via flow +0xabc/+0xab8 \[read once, not every ... |
| `0x281410f4` | core_modelDescFromRecord | H | record model fields -> descriptor; unknown preset id -> -302 (free id: 0x2813e408 gives -21) |
| `0x28141264` | coreInt_recordToAddrDesc | H | (pos, record, outAddr, outDesc): position -> addr (block kind 6, kind 7 when the model is a looper 0x281275c8) and descriptor (core_modelDescFromRecord) |
| `0x28143150` | coreInt_resetDspPath | H | (core, dsp, keepLooper): root mute, appDspFlow_clearAll(appDsp, flow, !keepLooper), unmute (time in core+0x5334 +0x1c); re-reads the DSP's input/output elements into ... |
| `0x281434dc` | coreInt_init | H | (core): appDsp_init(core+0x505c, 2 DSPs), tuner_init(dspIf core+0x5068, core+0x42e0, cb 0x2813c10d), 32 empty block records, looper -1, inputs/outputs/splits/merges from ... |
| `0x28143960` | coreInt_valueToPacked | H | 8-byte value {u8 tag, pad, u32} -> packed 5-byte {u8 tag, u32}; tags 1 byte, 2 int, 3 float; others give 0; 9 callers (UI, snapshots, core_stepParam) |
| `0x281439b4` | coreInt_valueFromPacked | H | packed 5-byte {tag, u32} -> 8-byte {tag, pad, u32}; tag 1 widens the byte; 10 callers |
| `0x28143b30` | coreInt_commitElementChange | H | (core, elemRef, desc, req, keep): appDsp_applyBlockChange(core+0x505c, req, keep), appDsp_updateAutoImpedance, stores the new element index in the core record selected ... |
| `0x28143c40` | coreInt_setBlockModel | H | (core, elemRef, desc, force): the model set / swap for one block (desc+0x3c must be 1); skips when not forced and the element already holds the same model(s) and ... |
| `0x28143fd4` | coreInt_setBlockModelA | H | tail call to 0x28143c40; caller 0x281388c8 (HelixCore set-model API) |
| `0x28143fdc` | coreInt_setBlockModelB | H | tail call to 0x28143c40; caller 0x28138aa4 (second HelixCore set-model API) |
| `0x28144f50` | coreInt_applyPositionRecord | H | (core, elemRef, rec 0x122): applies one preset-format position record: type 8 none; 0/1 input/output source/dest (0x28141758 / 0x281418e0) + params; 2/3 split/join ... |
| `0x28146c14` | core_applyDspRecords | H | (confirms preset entry) (core, dsp, records\[20\] at image+1): mutes the DSP root, finds the looper record (type 7): decides keep / move / recreate (0x28141adc ... |
| `0x281474d8` | veneer_dsp_model_lock | H | b.w 0x2813e63c (core lock); used by hdi_PresetManagement.c and ctrl_apply 0x280a7950 |
| `0x281474dc` | veneer_dsp_model_unlock | H | b.w 0x2813e654 (core unlock) |
| `0x28147640` | core_reloadJoinDefaults | M | (handle, dsp): no checks, no lock; appDspFlow_28118168(appDsp, flow+0x6A0 join element, join model flow+0x6CC, 1) = reload the join element's model and copy its ... |
| `0x28147dc8` | core_setBlockAtPosition | H | (handle, position, entry record): ready checks, decode, core_entryTypeFits (kind vs position, else -0x12F), core lock, 0x281411f4 (needs apply? looper rule core+0xA94 -> ... |
| `0x28147e94` | core_setBlockAtPositionNotifyPath | H | as 0x28147dc8 but snapshots core.splitPos/joinPos (core+0x11FC..0x1208) before, notifies 0xF05 (0x2813b980, position) instead of 0xA05, and sends 0x704 split-moved ... |
| `0x28148088` | core_redirectToSyncSelect | H | (handle, position, paramRef, out changed): only for model params (paramRef+8 == 0); position -> element (0x2813e18c), core lock, 0x2814714c. 18 callers ... |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, appDsp_sendTempoBracket (sub 0x10) to DSP 0 then 1. Existing name tap_tempo_pitch_bracket; callers snapshot recall, ctrl_apply ... |
| `0x281481d0` | core_sendTapEvent | H | (handle): ready check, core lock, appDsp_sendSub11 (sub 0x11) to DSP 0 then 1; only caller tapTempo_onTap 0x280dd7c8 (confirms verify/dspflow M -> H for the body) |
| `0x281483d0` | core_setBlockEnabled | H | (handle, position, enabled, flag): ready check, decode, remap input B / output B to split / join when the row is fed by a split (0x2813e578), core lock, 0x2813d720 = ... |
| `0x2814849c` | core_setSplitEnabled | H | (handle, dsp < 2, enabled, flag): core lock, 0x2813d4d0 = appDsp_setBlockBypass(core split element core+0x10AC+dsp*0x54, !enabled), notice 0x1205 (0x2813b5a4); caller ... |
| `0x28148908` | coreExt_assignModelCommon | H | hidden body (r3 = fromEditor) shared by 0x28148a84 / 0x28148a8c: record -> desc -> load the user default (dual: modelListModel_readUserDefault, else 0x28126f0c) into an ... |
| `0x28148a84` | block_assignModel | H | movs r3,#0 ; b.w 0x28148908 (UI variant). Callers modelListView_enterMode / stepModel, app_280925e8 |
| `0x28148a8c` | core_assignModelFromEditor | H | movs r3,#1 ; b.w 0x28148908. Callers edcmd28_setBlockModel 0x280f255c (USB worker task) and the inspector model knob app_28091f38 |
| `0x2814a3dc` | core_toggleTempoSync | H | (handle, position, paramRef): core lock, 0x2814a238, core_notifyParamChanged; caller fsPedalEditView_280bb1e4 |
| `0x2814a620` | core_sendSub12BothDsps | H | (handle, v): appDsp_sendSub12 to DSP 0 then 1; NO ready check and NO core lock; caller preset rebuild 0x28106fe8 (0 before, 1 after per verify/dspflow) |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit ... |
| `0x2814a9a4` | core_formatParamValue | H | (handle, position, paramRef, packedValue, buf, len): core lock + 0x2814a8ac; caller 0x2807ccc4 (controller assign view) |
| `0x2814aca8` | core_resetParamToDefault | H | (handle, position, paramRef): core lock, 0x2814aa58, core_notifyParamChanged; no static callers (pointer or unused) |
| `0x2814ad70` | core_stepParam | H | re-checked: (core, element, paramRef, delta, outPacked, accel): current value (0x2813ee40), param record, setting_step (step+clamp, misnamed) ... |
| `0x2814ae34` | hook_irNamFilterSite | H | bl 0x28122a48 inside core_stepParam (4-byte BL) |
| `0x2814b134` | core_adjustParam | H | re-checked: (handle, position, paramRef, delta, accel): core lock, old value, core_stepParam, notify (core_notifyParamChanged) only if the packed value changed. Callers ... |
| `0x2814b360` | core_stepGivenValue | H | (handle, position, paramRef, delta, inout packed, accel): core lock, 0x2814b238, and calls core_notifyParamChanged with the stepped value when it differs from the live ... |
| `0x2814b464` | core_loadModelDefault | H | (0x34 desc, out entry record): user default record for the model (dual: readUserDefault(idA, idB), else 0x28126f0c(idA)) |
| `0x2814b488` | core_saveModelDefault | H | (0x34 desc, entry record): writeUserDefault (dual) or 0x28126f88, then hdi_PresetManagement_28104bd4(idA, idB, dual) persists it; no static callers |
| `0x2814b4d0` | core_clearModelDefault | H | (0x34 desc): 0x281271f0 / 0x28127180, then hdi_PresetManagement_28104c0c; no static callers |
| `0x284c9460` | helixCore_registryMutex | H | mutex used by libInit / create / muteAll; byte +8 = library state (0 none, 1 starting, 2 ready); every API entry returns -0x2c unless it is 2 |
| `0x284e0350` | coreApplyOrder | H | 20 positions in preset-apply order: 0, 9, 11..18, 10, 19, 1..8 (input A, output A, row-B blocks, split, join, row-A blocks); read from the unit SDRAM dump |
| `0x284e03c0` | core_object | H | the single HelixCore object (0x5398 bytes), pointer at 0x284e5758; created by 0x2813c494 |
| `0x284e5758` | helixCore_ptr | H | holds the HelixCore core pointer; 0x284e03c0 on this image |
| `0x284e66f8` | g_coreHandle | H | u32 core handle (instance id, 0 on the unit) returned by current_preset() |
