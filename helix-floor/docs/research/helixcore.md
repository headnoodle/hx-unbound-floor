# HelixCore: the engine between the UI and the DSPs

HelixCore is the layer of the Floor's ARM main program (firmware 3.80.0, Entry 0) that every block, parameter,
bypass, tempo and preset change goes through: the UI, the USB editor, MIDI, snapshots and the preset loader all call
its entries, and it drives appDsp and the DSPs underneath ([dsp_flow.md](dsp_flow.md)). This note is for feature
authors: the core object, the lock and calling pattern, the change notices and where the event bus sends them, how a
preset is applied to a DSP, how a block's model is set or swapped (NAM included), and which task calls which entry.
ARM addresses are Thumb code addresses: even, add 1 to call. Function names are ours. Everything is [verified
offline] (read in full) unless tagged; values marked [verified on a unit] come from a read-only SDRAM read of an
idle unit with a 7-block preset (2026-12-01).

## At a glance

Every public entry follows the same pattern; notices reach the UI later, on the event-bus task:

```mermaid
sequenceDiagram
    participant C as caller task (UI, editor, MIDI, preset load)
    participant API as HelixCore entry
    participant INT as coreInt function
    participant AD as appDsp and the DSPs
    participant L as listener slot at core+0x42a0
    participant BUS as event bus task 30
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
  (kind 5 at +`0x1234` = a join); these two kinds are what key 18 of a preset's split / join record stores
  ([preset_format.md](preset_format.md)); +`0x1268` tempo source byte, +`0x1269` global BPM and +`0x126E` preset BPM
  (packed `{tag 3, float}`, both 120.0 [verified on a unit]); +`0x3298` the synthesized cab IR (`0x400` samples);
  +`0x429C` the cab-IR hold byte (below); +`0x42A0` the listener table (15 words); +`0x42E0` the tuner object
  (`0x218` bytes) and +`0x44F8` its callback; +`0x5000` the looper output subscriptions; +`0x505C` appDsp; +`0x50EC`
  the clipboard, one `0x122`-byte position record (kind byte 8 = empty); +`0x5331` / +`0x5332` / +`0x5333` three
  flags setParam reads (position by posToElement / caller already holds the lock / send no notice), zero at create
  and written nowhere in the program, so always 0; +`0x5334` timing counters.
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
  model), -3 = model B of a two-model block; kind 0 = a model parameter, 1 = a block (harness) parameter.
- **Model symbols** are string indices of the model database (Entry 4, [model_db.md](model_db.md)), so the names
  below are the database's own: the four cab-IR inputs are `0x805` Mic, `0x0F` Position, `0x829` Distance and
  `0x82B` Angle (`0x82D` IrData is the IR itself); the loopers' stop controls are `0xF94` DirectStop (the four
  shuffling loopers, int 0..1) and `0xF81` PendingState (the four standard loopers, int 0..4); `0x105A` is
  tunerInputSelect, parameter 50 of the DSP-0 root model (int 0..16, default 1).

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
  `0x28147640` and `0x2814a620` (sub `0x12` to both DSPs) take none. `0x28147640` (only caller preset_resetDefaults
  `0x280fe314`) puts every join parameter back to its database default when the DSP's join element holds the join
  model, and otherwise requests the stock join model HD2_AppDSPFlowJoin (`0xF66`) for it.
- **Rule for a feature:** call the public entries from any task with handle 0. To make several internal steps one
  change, take dsp_model_lock, call the coreInt_ functions, post the notices the matching entry would post (below),
  then unlock. Stock code does exactly this: `0x28147e94` applies a record and posts `0x0F05` and `0x0704` /
  `0x0804` under one hold, `0x281388c8` posts `0x2F05` and `0x0A05` under one hold; the listeners only copy the
  record into the bus, so posting under the lock is safe. Expect -`0x133` while a preset is loading or saving.

## Notices

- **Record.** The sender builds a zeroed `0xA8`-byte record on its stack: +0 handle, +4 u16 code = event x 256 +
  category, +6 source byte (10 = a core entry; some senders take it from their caller), +8 payload. Category c uses
  listener slot c for 1..10 and c - 1 for 11..14 (tuner categories 10 and 11 share slot 10); an empty slot means no
  notice. The callback runs in the sender's task with the core lock held.
- **The callback table** is filled only by app_init2 `0x280933bc` through helixCore_setListeners `0x28137ec0`:
  every slot `0x2808f708`, slot 9 (settings) `0x2808f6fc` [verified on a unit]. Both copy the record into the
  **event bus** `0x281db354` (below). Only slots 1..13 are ever read (every listener-table load in the core uses
  core+`0x42A4..0x42D4`); the first and the 15th word are never read (on the unit the 15th holds a stale non-function
  value). A new listener should do as the stock ones do: copy and return.
- **Codes** (payload offsets in the record). setParam and the step entries send `0x1406` only when the value really
  changed.

| Category | Codes |
|---|---|
| 1 | `0x0301` preset reset (also editor notice `0x4102`) |
| 2 | `0x0402` DSP loaded `{+8 dsp, +0xC data}` |
| 4 | `0x0704` split moved, `0x0804` join moved `{+8 position}`, `0x0904` DSP flow state `{+8 dsp}` |
| 5 | `0x2F05` model about to change `{+8 position, +0xC model record}`, `0x0A05` block model changed (also re-subscribes the block's meters), `0x0B05` split type `{dsp, id}`, `0x0D05` block moved `{+8 from, +0xC to}`, `0x0E05` block cleared `{+8 position, +0x10 old model}`, `0x0F05` looper set `{+8 position}`, `0x1005` looper removed, `0x1105` block bypass changed `{position, bypassed (1 = off), source}`, `0x1205` split bypass, `0x2705` positions remapped (a 40-entry map at +8) |
| 6 | `0x1406` parameter changed `{+8 position, +0xC 9-byte query, +0x15 5-byte value}`, `0x1506` / `0x1606` split / join parameter |
| 7, 8 | `0x1707` path input source, `0x1808` path output |
| 9 | `0x1909` global setting `{+8 id, +0xA value}` |
| 10, 11 | tuner: `0x1A0A` on / off, `0x1B0A` reading, `0x1C0B` (tuner input, `0x105A`), `0x1E0B` mode, `0x200B` reference, `0x220B` string offsets on, `0x230B` string offset |
| 12 | I/O level meters (meter_onValue `0x2814bd60`): `0x280C` on every level move (`0x2813bbd8`, flag = level above -1.0), `0x290C` level against the meter record's threshold (`0x2813bc4c`) |
| 13 | `0x2D0D` / `0x2E0D` (`0x2813bcc0`): per-block meter outputs (`0x2814bf60`), subscribed by `0x2814e554` / `0x2814e670` when a block's model is set |
| 14 | `0x2A0E` (level over the record's threshold) / `0x2B0E` (above -1.0), from the subscriptions of `0x2814d634` [inferred: the root models' send / return meters, from their output names] |

## The event bus subscriber

- **The bus.** Its own task (kernel slot 30, entry `0x280f7d64`, priority 61, stack `0x1400`); posts go through
  `0x280f7cf0(type, payload, len)`. The subscriber `0x28090ea0` switches on the bus type:
  - 0, preset-manager events (`0x2808ffdc`, 20 bytes): group 1 to the app's preset-event case `0x2809160a` (busy,
    edited, load-done MIDI: [preset_load_save.md](preset_load_save.md)); group 2 code `0x0d` (snapshot recalled) sends
    CC 69 when Snapshot CC Send is on; group 3 code `0x11` refreshes the selected block (`0x2814babc`). Then every
    preset event is wrapped as a core-style record (`0x28104c44`: code `0xD3C8`, +8 points at a copy in a 10-entry
    ring `0x281e3e7c`; models recognise it with `0x28104c9c`) and fanned out like a core notice.
  - 1, core notices from `0x2808f708`: the fan-out `0x2809016c` (next bullet).
  - 2, setting notices (`0x1909`, from `0x2808f6fc`): by setting id. The per-preset settings mark the preset
    edited (unless busy); a dozen ids have cases of their own (among them 14 Tempo Select, 16 Preset BPM, 127 Auto
    Impedance, 128 Preset Spillover); then the footswitch and snapshot models, the current view and layer, and
    editor notice `0x1101`.
  - 3, Variax events (`0x280931ac`): only while the block inspector is the current layer.
  - 4, controller-model events (`0x280931b8`) and 5, footswitch-model events (`0x280931c4`): mark the preset edited
    unless busy.
- **The fan-out `0x2809016c`**, in this order: per-code actions (`0x0301` with external clock: resend the preset or
  global BPM to the DSPs; `0x0704` / `0x0804`: edited, and the controllers follow the split / join when the DSP has
  no path B; `0x0A05`: an automatic footswitch bypass assignment for some model categories and a model-list
  refresh; `0x0D05`: Auto impedance `0x28148030`; `0x0E05` / `0x1005`: model-list refresh); then the "+0" handler of
  six models (grid `0x2818c104`, `0x28188dcc`, footswitches `0x281855bc`, controllers `0x28180750`, Command Center
  `0x28180398`, snapshots `0x2818dbdc`); the current view (byte `0x28185241`: home, model browser, Command Center,
  setlist, tuner); the current layer (byte `0x28185240`: block inspector, setlist and Command Center inspectors,
  Global EQ, confirm panel, Controller Assign, Bypass Assign); the tuner view / inspector for categories 10 / 11;
  the current overlay (performance view except for category 14, block picker, pedal edit); last, an editor notice
  (core category 3 -> `0x4102`, 7-9 -> `0x4103`, 10 -> `0x4104`, 11 / 12 -> `0x4105`, 14 -> `0x4101`, `0x14..0x16`
  -> `0x4107`, `0x17` / `0x18` -> `0x4108`, `0x19..0x24` -> `0x1101`, category 5 -> `0x2101`).
- **Edited flag from notices:** categories 5 and 6 mark the preset edited only when the current view is not home;
  7 and 8 (and `0x0704` / `0x0804`) always; never while the preset busy byte is set.
- **No UI lock.** None of this takes the UI listener mutex `0x28175a08`: the bus task updates UI models and view
  data while the UI tasks run their listeners under that mutex (each model has its own mutex at +4). [inferred] A
  feature that touches the same models from a listener should take those model mutexes.

## Applying a preset to a DSP

- **Entry.** helixCore_loadDspFromPreset `0x28137f30(h, dsp, data, len)`: lock, state 3 (other entries now give
  -`0x133`), core_applyDspRecords `0x28146c14`, state 2, notice `0x0402`, then `0x2813b43c` turns the DSP's meters
  back on (I/O level meters and `0x2814d634`'s subscriptions), unlock. Clearing (`0x28137c88` / `0x28137d30`, notice
  `0x0301`; `0x2813b3dc`) and DSP flow changes (`0x2813b5f0`) re-enable the meters the same way. Saving
  `0x28137fd8` builds the DSP's `0x16A9`-byte image (`0x281401d8`).
- **core_applyDspRecords**, in order: mute the DSP's root; the looper first (one per unit: keep, move, remove or
  recreate; before a looper is removed or replaced, `0x28141adc` sets its DirectStop, else its PendingState, to 1, a
  stop request, and a flow clear does the same through `0x28119378`); coreInt_resetDspPath `0x28143150` (mute, clear
  the flow, unmute, empty the 16 block records, bypass the split, re-read inputs / outputs / split / join, clear this
  DSP's IR-table entries); then the 20 position records (`0x122` bytes each) in the order of the table `0x284e0350`
  = 0, 9, 11..18, 10, 19, 1..8: input A, output A, the path-B blocks, split, join, then the path-A blocks [verified
  on a unit: the table holds exactly that order; set at library start by `0x2813e670`]; finally unmute. There is no
  outer cork (`0x2811d164` does nothing); appDsp corks per change.
- **Limits on load.** Because the DSP is cleared first, every block record goes through appDsp's add path, which
  checks the type limits and the 9000 cost cap (total + new <= 9000, else -`0x13`), summed in record order
  ([dsp_flow.md](dsp_flow.md)) [verified offline, emulated on the unit's flow image]. Each record must also fit its
  position (else -`0x12E`). The first failing record stops that DSP's apply: earlier records stay, the rest are
  skipped, the root is unmuted. What the preset loader then does is in
  [preset_load_save.md](preset_load_save.md): the slot comes up as a default preset.
- **coreInt_applyPositionRecord** `0x28144f50` applies one record of any kind: input / output source and parameters,
  split / join model and parameters, or a block: its model (`0x28143c40`), its IR-table entry (IR slots found again
  by the record's IR identities), parameters through coreInt_setParam with sel -2 / -3, cab IRs, and the bypass
  state last (`0x2813d720` with the record's enabled byte inverted). It sends no notice. Paste, the model browser
  (`0x28147dc8` / `0x28147e94`), block moves across DSPs (save, remove, re-apply) and the looper use it too.
  Snapshot recall does not: it calls setParam, the bypass setter and the split bypass per change
  ([snapshots.md](snapshots.md)).
- **The cab-IR hold, core+`0x429C`.** coreInt_setBlockModel and coreInt_applyPositionRecord set it to 1 when model
  A, or model B of a two-model block, is a cab (model info byte `0x1F` or `0x20`) before the parameters go in, and
  clear it after them; then they build the cab IR once per cab model (`0x2813eff0`). coreInt_setParam `0x2813f3f4`
  and reset-to-default `0x2814aa58` skip the IR rebuild while it is 1, so an apply synthesizes the IR once instead of
  once per cab parameter. coreInt_applyPositionRecord returns at once when a parameter fails, with the byte still 1;
  cab edits then stop rebuilding the IR until the next model set or record apply. Rule: apply only records whose
  values fit the model. A read-only check on a unit: the byte at `0x284e465c` is 0 at idle; 1 means a cab record
  failed to apply.

## Setting or swapping a block's model

- **helixCore_setBlockModel** `0x281388c8(h, position, {u8 dual, u32 model A, u32 model B})` (forced variant
  `0x28138aa4` reloads even the same model): build the address and descriptor (`0x28141264`); check the model's kind
  fits the position and return at once when it is the same model (`0x2813e878`, before the lock); lock; check it
  fits (`0x2813ec30`: one looper, the type rules and the DSP cost, total + new - replaced <= 9000 through
  `0x28125a2c`); notice `0x2F05`; coreInt_setBlockModel `0x28143c40` (through `0x28143fd4`, forced `0x28143fdc`);
  favourite index -1; notice `0x0A05`; unlock. A split or join model goes to `0x28140800` / `0x28140ac8` with
  `0x0704` / `0x0804`.
- **coreInt_setBlockModel** `(core, address, descriptor, force)`: skips when not forced, the models are the same and
  no favourite is linked; otherwise builds the appDsp change request (`0x28140654`) and commits it (`0x28143b30`:
  appDsp_applyBlockChange, Auto impedance, the record, the looper index). It applies no cost check of its own: that
  is `0x2813ec30`'s job. **The new model starts at its defaults.** Current values are kept only when the old and
  new blocks are both two-model types (`0x10`, `0x12`, `0x20`, `0x21`) and one of the two models is unchanged: that
  model keeps its parameters. Then the tempo is resent (global or preset BPM by core+`0x1268`) and cab models
  rebuild their cab IR under the hold above.
- **User defaults.** The model browser (block_assignModel `0x28148a84`) and the editor's command `0x28` and the
  inspector's model knob (`0x28148a8c`) share `0x28148908`: it loads the model's user-default record, stops the
  looper if a non-looper replaces it, then for a block calls core_setBlockAtPosition `0x28147dc8` (lock, kind check,
  applyPositionRecord, notice `0x0A05`), so the defaults go in with the model; a looper goes to `0x28147e94`
  (notice `0x0F05` with the position the looper went to, plus split / join moves); the other cases (split, join,
  inputs / outputs, a dual block keeping model A) use `0x281388c8` (UI) or `0x28138aa4` (editor).
- **NAM** (an amp: block type `0x11`, browser category `0xC`, one model) takes the block route with no branch of its
  own; its limits (2 amps per DSP, fx records 13..15) are applied by `0x2813ec30` ([dsp_flow.md](dsp_flow.md)).

## Parameters, bypass, IR, tempo and selection

- **Read** `0x2813aab8` -> coreInt_getParam `0x2813ee40`: the value appDsp caches, never a DSP read.
- **Set** helixCore_setParam `0x2813abdc` -> coreInt_setParam `0x2813f3f4` -> appDsp_setParamLocked; IR blocks
  (category 15) parameters 0 / 6 update the IR table; the four cab parameters (Mic, Position, Distance, Angle)
  rebuild the cab IR (`0x2813eff0`) unless the hold byte is set; notice `0x1406` on change. Sel -2 at positions +10
  / +19 sets split / join parameters (`0x2813d3c4` / `0x2813d548`).
- **Step** core_adjustParam `0x2814b134(h, position, query, delta, accel)` -> core_stepParam `0x2814ad70` -> notice
  on change. Also: parameter info `0x2814a834`, format a value without setting it `0x2814a9a4`, reset to default
  `0x2814aca8`, TempoSync redirect `0x28148088`, TempoSync toggle `0x2814a3dc`; user defaults load / save / clear
  `0x2814b464` / `0x2814b488` / `0x2814b4d0`.
- **Step a held value** core_stepGivenValue `0x2814b360`: steps a value the caller holds (the Controller Assign
  knob passes an assignment's min or max, `0x2807e0a4` / `0x2807e400`, and stores the result itself) and posts
  `0x1406` with the stepped value whenever it differs from the parameter's live value, although the parameter is not
  set. Listeners treat it as a parameter change: category 6 marks the preset edited off the home view, and screens
  showing that parameter redraw with the min / max being dialled. [inferred: path read, not emulated] The snapshot
  model's core listener `0x280d9fa4` passes such a `0x1406` for a controller-assigned parameter to
  snapshot_recordParam `0x280d9c34`. A feature that needs the same display effect can do the same; one that does not
  should step values itself and post nothing.
- **Bypass.** get `0x2813a7ec(h, pos, out)`, set `0x2813a894(h, pos, bypassed)` and `0x281483d0(h, pos, bypassed,
  source)` all end in one setter for every element kind, `0x2813d720(core, address, bypassed)`, which calls
  appDsp `0x2811f078(element, on)` with on = (bypassed == 0). The flag is "bypassed": 1 turns the element off, and
  the getter (`0x2813d660`) returns 1 when the element is bypassed. Element +`0x20` bit 0 = 1 means on [verified on
  a unit: set for the active blocks, clear for the one block saved as off]. The setters return 1
  when the state changed (then Auto impedance re-runs when Global Setting 127 is 1) and post `0x1105` with the same
  bypassed value. Split bypass `0x2814849c` (`0x1205`).
- **IR table**: store `0x2813cbc8`, set an identity string `0x281381a4`, follow a block move `0x2813cd50`, resync
  after the IR store changes `0x28138068` (finds each IR by its identity, retargets the IR Index parameter,
  notifies); remap get / find / reset `0x2813814c` / `0x28138164` / `0x2813817c`.
- **Input sources.** A path's input source is the byte at appDsp flow + DSP x `0xB424` + path x `0x150` + `0x2D`
  (written by `0x28118c88`). `0x28148f08` greys input sources 1 Multi, 4 Variax and 5 Variax Magnetics while any path
  input of either DSP uses 13 S/PDIF, and 13 while any uses 1, 4 or 5; a path B fed by a split is not counted. A
  feature that sets input sources should keep the same rule.
- **Tempo**: `0x2813ae68` -> coreInt_setGlobalSetting `0x2813c5e0`: id 14 the tempo source (+`0x1268`), 15 the
  global BPM, 16 the preset BPM; each sends the selected BPM (global when +`0x1268` is non-zero) as sub `0x84` to both
  DSPs, then notice `0x1909`. The Tempo Select setting maps to +`0x1268` in setting_set `0x2814f448` (case at
  `0x2815029e`): Per Snapshot (0) and Per Preset (1) give 0, Global (2) gives 1, higher values are refused (-4); so
  the DSPs run at the preset BPM unless Tempo Select is Global. Preset BPM read `0x2813af5c`; tap `0x281481d0` (sub
  `0x11`) and tempo bracket `0x28148154` (sub `0x10`) to both DSPs.
- **Selection**: the core keeps no selected block; the UI models do ([ui.md](ui.md)).

## Which task calls what

- **UI events run in the posting task.** ui_event_post `0x2808b668` calls every listener in the task that posts,
  under the UI listener mutex `0x28175a08`. The scan task 6 (`0x2808b8c0`, priority 59) posts footswitch keys
  (class 1), the 10 ms tick (class 3, `0x2808bacc`), volume (4), jacks (5) and pedals (6); the panel task 7 (priority
  65) posts buttons and encoders (classes 1, 2); the app task 27 takes the same mutex while it runs app_postWork
  items. So the "UI task" is three tasks serialised by one mutex.
- **Per entry.** setParam, the bypass setters, split bypass, tempo and global settings: key and encoder listeners
  (tasks 6, 7), tick and pedal listeners (task 6: timed bypass in app_onTick, EXP pedals), MIDI receive (DIN in task
  22 through `0x280c87b8`; USB MIDI through `0x280c89e8`, its task not traced), the editor's sync commands (task 18)
  and its async 0x14 / 0x15 (task 31), the bus task 30 (Command Center instants after a load, the automatic bypass
  assignment), the Command Center wait timers (task 36), boot (task 0) and app_postWork (27); L6 Link object
  callbacks `0x2807e9e8` [inferred: task 26]. setBlockModel, setBlockAtPosition and adjustParam: model-browser keys,
  inspector knobs (task 7) and editor 0x27 / 0x28 / 0x2D / 0x76 (task 18). loadDspFromPreset and the save: every
  preset path (task 6 for footswitch and knob loads, 18, 27, 31 and boot). core_stepGivenValue: the Controller
  Assign knob (task 7). Meter notices: the DSP receive tasks 13 / 14, which take the core lock
  ([tuner_meters.md](tuner_meters.md)).
- **The model-cache sweep** is not a task: `0x28093f08` is a class-3 tick listener (registered at `0x28093fb4`)
  that runs every 5th tick (50 ms) in task 6, steps helixCore_preloadSweepLocked `0x2813b398` once, and when the
  sweep ends sets `0x2818f838` and unregisters itself.

## Hook points

- **Swap a block's model with the lock held:** call `0x28143fd4`+1 with r0 = core, r1 = pointer to `{u8 6, u32
  block index}`, r2 = a `0x50`-byte descriptor (core_modelDescFromRecord `0x281410f4`), r3 = force. Call
  `0x2813ec30` first (it applies the one-looper, type and cost rules) and post `0x2F05` / `0x0A05` yourself, or call
  `0x281388c8` instead, which does all of it.
- **Parameter stepping:** the category-15 branch of core_stepParam at `0x2814ae34` is where the repo's IR / NAM
  filter hooks in.
- **Change notices:** a slot of the listener table core+`0x42A0` (set with `0x28137ec0`). [inferred: registration
  read, not tried] A second event-bus subscriber can be registered with `0x280f823c(fn, ctx)`, as `0x28090ea0` is;
  it runs in task 30.

## Open questions

- PendingState = 1 on a standard looper is a stop request by its use; the value names are not in the model
  database. Settle by reading how the DSP's looper model handles that parameter ([dsp_core.md](dsp_core.md)).
- The task of USB MIDI receive and of the L6 Link callbacks, and of the view / layer handlers reached only through
  pointers: settle by following their registrations to the task that runs them.
- Whether the snapshot listener records the `0x1406` posted by core_stepGivenValue as a snapshot parameter change:
  settle by emulating `0x280d9fa4` with such a record.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2808b668` | ui_postEvent | H | synchronous dispatch to listeners of event class; drops classes 1,2,6 while \[0x28177adc\] |
| `0x2808b8c0` | ui_inputScanTick | H | 10 ms: footswitch scan 0x2808b7e0, detect inputs 0x2808b6c0, volume pot (0x100065f4 / 1023 -> class 4 code 0), expression pedals (class 6) |
| `0x2808ffdc` | app_onPresetMgmtEvent | H | handler for all preset-management groups: queues the 20-byte event to the app event queue (selection events 0x13 deduplicated) |
| `0x2809016c` | app_coreNoticeFanout | H | per-code actions (tempo resend on 0x0301 with external clock, edited flag, auto bypass on 0x0A05, auto impedance on 0x0D05), then the six models, current view, layer ... |
| `0x28090ea0` | app_busSubscriber | H | event-bus subscriber (task 30): switch on bus type 0 preset events, 1 core notices, 2 setting notices, 3 Variax, 4 controller model, 5 footswitch model |
| `0x2809160a` | app_presetEventCase | H | app event code, group 1: code 5 sets busy 0x2818a325; code 6 clears busy, Spillover selection fix, MIDI out, clears edited; code 3 (save) clears edited |
| `0x280931ac` | bus_postVariax | H | bus type 3, 8 bytes (appVariax) |
| `0x280931b8` | bus_postControllerEvent | H | bus type 4, 0x1c bytes (controllers model) |
| `0x280931c4` | bus_postFootswitchEvent | H | bus type 5, 0x20 bytes (footswitch model) |
| `0x280933bc` | app_init2 | H | bl 0x28104274 (b.w presetMgmt_init 0x28106000) at 0x280934cc |
| `0x28093f08` | appBgModelCache_tick | H | tick listener "appBackgroundModelCache" (class 3): every 5th tick, when 0x28185321 (app started) is set and 0x2818f839 (paused) is clear, 0x2813b398(index 0x2818f858++) ... |
| `0x280a7950` | ctrl_apply | H | kind 2 (non-MIDI): threshold crossing per mode (0 toggle, 1 off-at-once / on-after-delay, 2 on-after-delay / off-at-once) with queue +0xac; MIDI kind 2 sets enabled = ... |
| `0x280c87b8` | midiIO_rxDin | H | identity request F0 7E 7F 06 01 F7 (length 6) -> 17-byte reply on USB out 0x281b8860; drops FE; omni ignores ch 16 while 0x281b8910 |
| `0x280c89e8` | midiIO_rxUsb | H | USB input callback, the same body as 0x280c87b8 except PC accepted when setting 12 is 2 or 3 and clock events use port 0 |
| `0x280d9c34` | snapshot_recordParam | H | (model, ctlIdx, value5): update the current record's entry for controller-assignment ctlIdx (unless Discard) or append a new entry to all 8 records; count model+0x16d5 ... |
| `0x280d9fa4` | snapshot_coreListener | H | model+0 listener: preset load 1/5 suspend, 1/6 resume + backup; 2/0xd clears recall flag; kind 5 bypass events store block on/off (ignored while recalling or source 4) ... |
| `0x280f7cf0` | evq_post | H | (kind, data, size): queues {kind, copy} on the event container 0x281db354 dispatch queue |
| `0x280f7d64` | evq_task | H | task 30: waits +0x2c, pops items, calls the handler (+0x14 = 0x280f8004), frees the item |
| `0x280f823c` | evq_subscribe | H | (fn, ctx): adds a listener; fn(ctx, payload) runs in task 30 for kinds 0 and 2 |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x28104c44` | presetEvent_wrap | H | wraps a 20-byte preset event in a core-style record (code 0xD3C8, +8 = copy in a 10-entry ring 0x281e3e7c) |
| `0x28104c9c` | presetEvent_unwrap | H | (record, out ptr): true when the record is a wrapped preset event |
| `0x28114a1c` | core_ctx | H | ir_title CTX_FN (thunk 0x281474c0) |
| `0x28118c88` | appDspFlow_setInputSelect | H | (appDsp, flow, i, v): flow+0x2D + i*0x150 = v, root inputSelect.i; dsp_state_refresh \[fork\] |
| `0x28119378` | appDspFlow_removeFromPath | H | finds the record's row; deletes it (28116ddc); if it was the last block on the lower row also 28118f2c; looper type 0x16 special-cased (uncork/recork or batch end/begin) |
| `0x2811f078` | appDsp_setElementEnabled | H | (appDsp, element, on): element +0x20 bit 0 = on; sends the DSP bypass parameter as !on |
| `0x28125a2c` | appDsp_canPlace | H | (appDsp, dsp, replaced element or -1, desc, &ok): type limits then 0x2811de44 with the replaced block's cost; only caller coreInt_canPlaceDesc 0x2813ec30 (model set / ... |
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
| `0x2813a7ec` | helixCore_getBlockBypassed | H | (h, pos, out): 1 when bypassed (bit 0 == 0) |
| `0x2813a894` | helixCore_setBlockBypassed | H | (h, pos, bypassed): 1 = off; notice 0x1105 {pos, bypassed} |
| `0x2813aab8` | core_getParam | H | RE-CHECK: (h, pos, query, out): sel -2 at dsp*20+10 -> split params (0x2813a990), at +19 -> merge params (0x2813da34); else decode, adapt, dsp_model_lock, 0x2813ee40 ... |
| `0x2813abdc` | helixCore_setParam | H | RE-CHECK: (h, pos, query{sel, paramIdx, ...}, packed5). sel -2 on pos dsp*20+10 / +19 = split / merge model params (setSplitParam / setMergeParam, notices 0x1506 / ... |
| `0x2813ae68` | helixCore_setGlobalDspSetting | H | (h, id, packed5): known as dsp_param_send; ready check, dsp_model_lock, helixCoreInt_setGlobalDspSetting 0x2813c5e0, notice 0x1909 {id, value} (0x2813bb54); callers ... |
| `0x2813af5c` | helixCore_getPresetTempo | H | (h, out5): copies core+0x126e (preset tempo, packed {tag, u32}) under the lock; caller preset_serializeRest 0x280fba40 |
| `0x2813b398` | helixCore_preloadSweepLocked | H | (h, arg): dsp_model_lock around helixCoreExt_preloadSweep 0x281470a8; caller background model cache task 0x28093f08 |
| `0x2813b3dc` | core_notifyPresetReset | H | (core): meters off / on (0x2814e028, 0x2814d634, meter_enablePath both DSPs), listener slot 1 code 0x0301, and editor_postNotice(0x4102, record) |
| `0x2813b43c` | core_notifyDspLoaded | H | end of each DSP load: meter_enablePath(core, dsp, 1), 0x2814d634(core, 1), slot 2 code 0x0402 (re-enables meters after preset load) |
| `0x2813b5f0` | core_notifyDspFlowState | H | (core, dsp): 0x2814c450, meter_enablePath(dsp), slot 4 code 0x0904 {+8 u8 dsp} |
| `0x2813bbd8` | core_notifyMeterLevel | H | notice 0x280C (category 12): kind, output id, level, flag level > -1.0; every level move |
| `0x2813bc4c` | core_notifyMeterOver | M | (core, kind, id, rec, value): slot 11 code 0x290c, flag = value > rec+0x10 (threshold); caller meter_onValue 0x2814bd60 |
| `0x2813bcc0` | core_notifyMeter0d | M | (core, x, rec, value): slot 12, code low byte 0x0d with event 0x2d or 0x2e chosen by rec+0xe; payload rec+4 / +0x10 / +0x14 and value+0x44; caller 0x2814bf60 |
| `0x2813c494` | core_create | H | (libObj, outHandle): only one core: core = 0x284e03c0, memset 0x5398, creates the core mutex at core+8, then under it: +0 handle 0, +4 libObj, +0x10 state 0, appDsp ... |
| `0x2813c5e0` | coreInt_setGlobalSetting | H | (core, settingId, value5): id 14 Tempo Select -> +0x1268 (u8); 15 Global BPM -> +0x1269; 16 Preset BPM -> +0x126e; after any of the three sends DSP sub 0x84 with the ... |
| `0x2813cbc8` | core_irTableStore | H | (core, entry 0x5c): copies the entry into the IR table core+0xa98 at the slot with the same block index, else the first free (-1); -0x13 when all 4 are used (confirms ui ... |
| `0x2813cd50` | coreInt_irTableFollowMove | H | (core, fromPos, toPos): when a block moves, converts both positions to block indices (p - 1 - 2*(p/10)) and rewrites the IR-table entry that held the old index; caller ... |
| `0x2813d3c4` | coreInt_setSplitParam | H | (core, dsp, query{.., paramIdx, kind}, value5): appDsp_setParamLocked on the split element, model 0 (confirms core_dsp name) |
| `0x2813d548` | coreInt_setJoinParam | H | join twin of 0x2813d3c4 (confirms core_dsp name helixCoreInt_setMergeParam) |
| `0x2813d660` | coreInt_getBlockBypassed | H | (core, decoded pos, out): out = 1 when element +0x20 bit 0 is clear (block bypassed) |
| `0x2813d720` | coreInt_setElementBypassed | H | (core, addr, bypassed): 1 = off; returns 1 when the state changed (then Auto Impedance rerun if setting 127 == 1) |
| `0x2813e63c` | dsp_model_lock | H | (handle): handle 0 -> v_mutex_lock(core+8); a non-zero handle locks address 8 (bogus); the mutex is the kernel's recursive mutex {owner TCB, count} (0x100891e8), no ... |
| `0x2813e654` | core_unlock | H | FINDINGS |
| `0x2813e670` | coreLib_initApplyOrder | H | fills the 20-word table 0x284e0350 with the preset-apply position order 0, 9, 11..18, 10, 19, 1..8 (the decompiler shows 8-byte stores as pairs); the unit dump holds ... |
| `0x2813e878` | coreInt_modelFitsAddr | H | (core, addr, modelRef, err): model placement code(s) from 0x281245c0 checked with 0x2813e800, both models for a dual ref |
| `0x2813ec30` | coreInt_canPlaceDesc | H | (core, addr, desc, err): block: only one looper (type 0x16, -0x131), then type rules and cost check via 0x28125a2c (move_paste_caller_a, -> appDsp_checkCostFits ... |
| `0x2813ee40` | coreInt_getParam | H | (core, addr, query{model -2 A / -3 B, paramIdx, kind}, out5): appDsp_getParam (cached values, no DSP read) packed as {tag, u32}; the read side used by core_getParam ... |
| `0x2813eff0` | coreInt_buildCabIr | H | (core, desc, modelSel, addr, muteRoots): reads the 4 cab params, synthesizes a 0x400-sample IR (0x281552dc) into core+0x3298 {n=0x400, samples}, sends it as a tag-6 ... |
| `0x2813f3f4` | helixCoreInt_setBlockParam | H | query sel -3 on a dual-block element (type 6) = second model's parameter; -2 = first model |
| `0x281401d8` | coreInt_buildDspDump | H | (core, dsp, out 0x16a9): \[0\] flow state byte (flow+1), then 20 edit records of 0x122 indexed by position (input A, 16 blocks, output A, B input + split, B output + ... |
| `0x28140654` | coreInt_buildDspChangeReq | H | (core, addr, desc, out 0x1dc): request for appDsp_applyBlockChange: {-1, element kind, dsp, row, col (0x2813eaa0), enable (0 for the looper), type, symbol A, symbol B} |
| `0x28140800` | coreInt_setSplit | H | (core, dsp, posAddr, desc): replaces the split model when different (0x28140654 + appDsp_applyBlockChange, element from flow +0x544, desc copied to core+0x10b0), then ... |
| `0x28140ac8` | coreInt_setJoin | M | join twin of 0x28140800: core+0x1158 desc, core+0x1154 element, core+0x1204\[dsp\], core+0x1234 kind 5 (or 1), post row via flow +0xabc/+0xab8 \[read once, not every ... |
| `0x281410f4` | core_modelDescFromRecord | H | record model fields -> descriptor; unknown preset id -> -302 (free id: 0x2813e408 gives -21) |
| `0x28141264` | coreInt_recordToAddrDesc | H | (pos, record, outAddr, outDesc): position -> addr (block kind 6, kind 7 when the model is a looper 0x281275c8) and descriptor (core_modelDescFromRecord) |
| `0x28141adc` | coreInt_looperStop | H | sets the current looper's DirectStop (0xF94) else PendingState (0xF81) to int 1; called by core_applyDspRecords before the looper is removed or replaced |
| `0x28143150` | coreInt_resetDspPath | H | (core, dsp, keepLooper): root mute, appDspFlow_clearAll(appDsp, flow, !keepLooper), unmute (time in core+0x5334 +0x1c); re-reads the DSP's input/output elements into ... |
| `0x281434dc` | coreInt_init | H | (core): appDsp_init(core+0x505c, 2 DSPs), tuner_init(dspIf core+0x5068, core+0x42e0, cb 0x2813c10d), 32 empty block records, looper -1, inputs/outputs/splits/merges from ... |
| `0x28143960` | coreInt_valueToPacked | H | 8-byte value {u8 tag, pad, u32} -> packed 5-byte {u8 tag, u32}; tags 1 byte, 2 int, 3 float; others give 0; 9 callers (UI, snapshots, core_stepParam) |
| `0x281439b4` | coreInt_valueFromPacked | H | packed 5-byte {tag, u32} -> 8-byte {tag, pad, u32}; tag 1 widens the byte; 10 callers |
| `0x28143b30` | coreInt_commitElementChange | H | (core, elemRef, desc, req, keep): appDsp_applyBlockChange(core+0x505c, req, keep), appDsp_updateAutoImpedance, stores the new element index in the core record selected ... |
| `0x28143c40` | coreInt_setBlockModel | H | (core, elemRef, desc, force): the model set / swap for one block (desc+0x3c must be 1); skips when not forced and the element already holds the same model(s) and ... |
| `0x28143fd4` | coreInt_setBlockModelA | H | tail call to 0x28143c40; caller 0x281388c8 (HelixCore set-model API) |
| `0x28143fdc` | coreInt_setBlockModelB | H | tail call to 0x28143c40; caller 0x28138aa4 (second HelixCore set-model API) |
| `0x28144f50` | coreInt_applyPositionRecord | H | (core, elemRef, rec 0x122): applies one preset-format position record: type 8 none; 0/1 input/output source/dest (0x28141758 / 0x281418e0) + params; 2/3 split/join ... |
| `0x28146c14` | core_applyDspRecords | H | the first failing position record (e.g. -0x13 over the cap) ends the DSP's load: earlier records stay applied, later ones are skipped, root unmuted, error returned |
| `0x281474d8` | veneer_dsp_model_lock | H | b.w 0x2813e63c (core lock); used by hdi_PresetManagement.c and ctrl_apply 0x280a7950 |
| `0x281474dc` | veneer_dsp_model_unlock | H | b.w 0x2813e654 (core unlock) |
| `0x28147640` | core_reloadJoinDefaults | H | join element holds its model -> all join parameters back to DB defaults (written); else loads HD2_AppDSPFlowJoin |
| `0x28147dc8` | core_setBlockAtPosition | H | (handle, position, entry record): ready checks, decode, core_entryTypeFits (kind vs position, else -0x12F), core lock, 0x281411f4 (needs apply? looper rule core+0xA94 -> ... |
| `0x28147e94` | core_setBlockAtPositionNotifyPath | H | as 0x28147dc8 but snapshots core.splitPos/joinPos (core+0x11FC..0x1208) before, notifies 0xF05 (0x2813b980, position) instead of 0xA05, and sends 0x704 split-moved ... |
| `0x28148030` | core_updateAutoImpedance | H | (handle): ready check, core lock, appDsp_updateAutoImpedance 0x28124e24. Caller app notice fan-out 0x2809016c (app task) |
| `0x28148088` | core_redirectToSyncSelect | H | (handle, position, paramRef, out changed): only for model params (paramRef+8 == 0); position -> element (0x2813e18c), core lock, 0x2814714c. 18 callers ... |
| `0x28148154` | core_sendTempoBracket | H | (handle, on): ready check, core lock, appDsp_sendTempoBracket (sub 0x10) to DSP 0 then 1. Existing name tap_tempo_pitch_bracket; callers snapshot recall, ctrl_apply ... |
| `0x281481d0` | core_sendTapEvent | H | (handle): ready check, core lock, appDsp_sendSub11 (sub 0x11) to DSP 0 then 1; only caller tapTempo_onTap 0x280dd7c8 (confirms verify/dspflow M -> H for the body) |
| `0x281483d0` | core_setBlockBypassed | H | (h, pos, bypassed, source): same sense as 0x2813a894 |
| `0x2814849c` | core_setSplitBypassed | H | (handle, dsp < 2, bypassed, source): core lock, sets the split element core+0x10AC+dsp*0x54 on = !bypassed through appDsp_setBlockBypass, notice 0x1205 (0x2813b5a4) |
| `0x28148908` | coreExt_assignModelCommon | H | hidden body (r3 = fromEditor) shared by 0x28148a84 / 0x28148a8c: record -> desc -> load the user default (dual: modelListModel_readUserDefault, else 0x28126f0c) into an ... |
| `0x28148a84` | block_assignModel | H | movs r3,#0 ; b.w 0x28148908 (UI variant). Callers modelListView_enterMode / stepModel, app_280925e8 |
| `0x28148a8c` | core_assignModelFromEditor | H | movs r3,#1 ; b.w 0x28148908. Callers edcmd28_setBlockModel 0x280f255c (USB worker task) and the inspector model knob app_28091f38 |
| `0x28148f08` | coreExt_isIoOptionAvailable | H | input sources 1/4/5 (Multi, Variax, Variax Magnetics) unavailable while any path input uses 13 (S/PDIF) and the reverse |
| `0x2814a3dc` | core_toggleTempoSync | H | (handle, position, paramRef): core lock, 0x2814a238, core_notifyParamChanged; caller fsPedalEditView_280bb1e4 |
| `0x2814a620` | core_sendSub12BothDsps | H | (handle, v): appDsp_sendSub12 to DSP 0 then 1; NO ready check and NO core lock; caller preset rebuild 0x28106fe8 (0 before, 1 after per verify/dspflow) |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit ... |
| `0x2814a9a4` | core_formatParamValue | H | (handle, position, paramRef, packedValue, buf, len): core lock + 0x2814a8ac; caller 0x2807ccc4 (controller assign view) |
| `0x2814aa58` | coreExt_resetParamToDefault | H | (core, element, paramRef, outPacked): default from the parameter record (0x28122308) or, for a block's Mic (0x805), the harness default (0x2811f244) ... |
| `0x2814aca8` | core_resetParamToDefault | H | (handle, position, paramRef): core lock, 0x2814aa58, core_notifyParamChanged; no static callers (pointer or unused) |
| `0x2814ad70` | core_stepParam | H | re-checked: (core, element, paramRef, delta, outPacked, accel): current value (0x2813ee40), param record, setting_step (step+clamp, misnamed) ... |
| `0x2814ae34` | hook_irNamFilterSite | H | bl 0x28122a48 inside core_stepParam (4-byte BL) |
| `0x2814b134` | core_adjustParam | H | re-checked: (handle, position, paramRef, delta, accel): core lock, old value, core_stepParam, notify (core_notifyParamChanged) only if the packed value changed. Callers ... |
| `0x2814b360` | core_stepGivenValue | H | steps a caller-held value (Controller Assign min/max) and posts 0x1406 with it when it differs from the live value |
| `0x2814b464` | core_loadModelDefault | H | (0x34 desc, out entry record): user default record for the model (dual: readUserDefault(idA, idB), else 0x28126f0c(idA)) |
| `0x2814b488` | core_saveModelDefault | H | (0x34 desc, entry record): writeUserDefault (dual) or 0x28126f88, then hdi_PresetManagement_28104bd4(idA, idB, dual) persists it; no static callers |
| `0x2814b4d0` | core_clearModelDefault | H | (0x34 desc): 0x281271f0 / 0x28127180, then hdi_PresetManagement_28104c0c; no static callers |
| `0x2814babc` | mlist_refreshForBlock | H | lock + 0x2814b604 |
| `0x2814bd60` | meter_onValue | H | I/O level meter callback, called inside the DSP receive task (1000cc74 -> 1000fcd4); takes dsp_model_lock whenever the level moved |
| `0x2814d634` | meter_enableFixed | M | (core, on): subscribes / unsubscribes the four fixed meter records at core+0x4b81.. (stride 0x60, two subscriptions each) and per-DSP sets via 0x2814d498 / 0x2814d564 ... |
| `0x28175a08` | g_listenerMutex | H |  |
| `0x28180398` | g_commandCenter | H | Command Center model (getter 0x280928bc): +0 preset-event handler 0x280a257d, +4 tick listener (0x280a10e0 ext-amp pulse timers +0x20/+0x24), +0x38 MIDI out channel ... |
| `0x28180750` | g_controllersModel | H | Controller-assignment model (getter 0x280928ac): +0 preset-event handler ptr (0x280a9aa9), +4 mutex, +0xc+8*src list head per source (20), +0xac+8*src 2nd list ... |
| `0x28185240` | g_currentLayerIndex | H | current layer index byte (switch in 0x2809016c: 1, 5, 6, 8, 9, 11, 12) |
| `0x281855bc` | g_fsStompModel | H | fsStompModel object (0x1880 B, ends 0x28186e3c), returned by app_280928d4: +0 notify handler ptr (0x280bfe2d), +4 mutex, +0xc/+0x10 pending-assign callback/ctx, +0x14 ... |
| `0x2818c104` | g_sfModel | H | signal-flow model (0x118 B): +0 change callback, +4 tick listener, +0x20 reselect countdown, +0x21/+0x23 split/merge column per path, +0x25 row B in use, +0x2b split ... |
| `0x2818dbdc` | g_snapshotModel | H | snapshot model object, 0x1a48 B, returned by app_280928c4; +0 listener fn 0x280d9fa5, +4 mutex, +0xc 8 snapshot records of 0x2d4, +0x16ac u8\[40\] per-position 'bypass ... |
| `0x2818f838` | appBgModelCache_done | H | 1 once the preload sweep finished; gates editor 0x56 (dump: 1) |
| `0x281db354` | g_eventContainer | H | helix-common hd_container: +8 init flag, +9 started, +0xc dispatch queue, +0x40 allocator |
| `0x284c9460` | helixCore_registryMutex | H | mutex used by libInit / create / muteAll; byte +8 = library state (0 none, 1 starting, 2 ready); every API entry returns -0x2c unless it is 2 |
| `0x284e0350` | coreApplyOrder | H | 20 positions in preset-apply order: 0, 9, 11..18, 10, 19, 1..8 (input A, output A, row-B blocks, split, join, row-A blocks); read from the unit SDRAM dump |
| `0x284e03c0` | core_object | H | the single HelixCore object (0x5398 bytes), pointer at 0x284e5758; created by 0x2813c494 |
| `0x284e5758` | helixCore_ptr | H | holds the HelixCore core pointer; 0x284e03c0 on this image |
| `0x284e66f8` | g_coreHandle | H | u32 core handle (instance id, 0 on the unit) returned by current_preset() |
