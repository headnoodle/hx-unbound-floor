# DSP flow: blocks, slots, routing and limits on the ARM

How the Floor's ARM main program (firmware 3.80.0, Entry 0) turns the blocks of a preset into DSP slots, routing and
messages: the HelixCore and appDsp layers, the per-DSP flow data, the 16 fx records, the routing state and the
block-move engine, and the rules that decide whether a block fits (type limits and the DSP cost cap). ARM addresses
are Thumb code addresses: even, add 1 to call. The messages themselves are in [dsp_messages.md](dsp_messages.md), the
DSP side in [dsp_core.md](dsp_core.md), the model database and the slot budgets in [model_db.md](model_db.md).
Function names are ours. The layouts were cross-checked on a unit on 2026-12-01 (see "Live cross-check" below); those
facts are marked [verified on a unit]. "Emulated" means the stock code was run in an emulator over a memory image
read from that unit.

Terms used below:
- **Harness**: the wrapper class a block is loaded as (mono fx, stereo fx, cab, amp, looper ...). The DSP graph's
  `fx.i` slot loads the harness class, and the harness's own sub-slots (`modelSlot`, `ampSlot`, `cabSlot`) load the
  block's model classes.
- **Fx record**: the ARM's per-block record in the flow data, one per `fx.i` slot (below).
- **Table 1**: the main program's model table at `0x2813520c`, one row `{symbol, model, cost}` per model; the DSP
  cost of a block comes from it.
- **Move op, split op, join op**: the op argument of the block-move engine `0x2811af58` and of the split and join
  editors `0x2811aa04` / `0x2811a3f4`. The same numbers mean different things in each, so the note always says which.

## At a glance

One DSP's routing rows. Path A is the pre, upper and post rows together (8 columns); path B is the lower row
(8 positions). The picture is flow state 1, split and join both on [verified offline: read and emulated]; the other
states are in "Routing state, split and join" below.

```mermaid
flowchart LR
    IN["input"] --> PRE["pre row: pre.n"]
    PRE --> SPLIT{"split"}
    SPLIT --> UP["upper row: upper.n"]
    SPLIT --> LOW["lower row: lower.n, path B"]
    UP --> JOIN{"join"}
    LOW --> JOIN
    JOIN --> POST["post row: post.n"]
    POST --> OUT["output"]
    FX["fx.0 .. fx.15 harness slots"] -.->|"type 0x23 binds a position to the object"| UP
```

## Key facts

- **Layers.** [verified offline] UI and USB editor -> HelixCore (core object, pointer at `0x284e5758`) -> appDsp
  (embedded at core+`0x505C`) -> the DSP interface wrappers `0x28116710..0x2811684c` -> the kernel's DSP manager. The
  HelixCore holds 32 blocks (core+`0x14`, `0x54` bytes each, index row x 8 + column, rows 1A, 1B, 2A, 2B); each
  block names its appDsp element. HelixCore itself (the core object, its lock and the entries) is in
  [helixcore.md](helixcore.md). Path 1 runs on DSP 0 and path 2 on DSP 1 (root graphs `HD2_AppDSP0` /
  `HD2_AppDSP1`, with the input elements `HD2_AppDSPFlow1Input` / `HD2_AppDSPFlow2Input`). appDsp's first words are
  [0] the flow data, [1] the element container, [3] the DSP interface [verified on a unit]. The wrapper `0x2811684c`
  is a veneer to the parameter-record reader `0x10010da8` and drops its first argument [verified offline].
- **HelixCore block record** (core+`0x14` + i x `0x54`). [verified offline; the values match a unit read] +`0x00`
  element index (-1 when empty), +`0x04` 1 for a two-model (dual) block, +`0x08` / +`0x0C` model symbols A and B
  (B is -1 on a single-model block, `0x2f2` = none when empty), +`0x10` the preset's model id of model A, +`0x14`
  the preset's model id of model B (-1 on a single-model block), +`0x18` browser category of model A (`0x12` =
  looper), +`0x40` element kind (1 block, 0 empty; 2..5 split, join, input, output in the records of the same form),
  +`0x44` block type (the preset's body key 9), +`0x48` / +`0x4C` symbols A and B again, +`0x50` the linked
  favourite index (-1 none). The full record, the rest of the core object and how HelixCore applies presets, sets
  models and posts change notices are in [helixcore.md](helixcore.md).
- **Element table.** [verified on a unit] [appDsp+4] + `0x24` + i x 4, 76 entries: 0..5 are DSP 0's input, input,
  output, output, split, join; 6..11 the same for DSP 1; from 12 the blocks in path order. An element has its DSP
  index at +4 and its kind at +5 (1 block, 2 split, 3 join, 4 input, 5 output); a block's element is its fx record.
  `0x28124d90` finds the element at a `{dsp, row, position}` (-1 when the position is empty) [verified offline].
- **Flow data.** [verified offline; every field below also verified on a unit] appDsp's flow data holds one
  `0xB424`-byte record per DSP, set up by `0x281252ac` -> `0x28119ca4(appDsp, flow, dsp, root slot, 13)`, then
  global fields from +`0x16848` (the amp-type list, below; the DSP count 2 at +`0x16878`; the per-DSP `0x0F`
  refcounts at +`0x1687A`). Per DSP:
  - +`0x000` the DSP index (byte); +`0x001` the routing state (byte, 0..4, below) [verified offline];
  - +`0x004` / +`0x154` input elements, +`0x2A4` / +`0x3F4` outputs, +`0x544` split, +`0x6A0` join, in the slots
    `input.1`, `input.0`, `output.1`, `output.0`, `split`, `join`;
  - routing rows: +`0x7F8` pre, +`0x89C` upper, +`0x940` post, +`0x9E4` lower: a head word (the flow pointer), then
    8 entries of `0x14` bytes `{slot node, fx record (0 = empty), row head, disable*.n parameter id, flags}`; flags
    bit 0 occupied, bit 1 enabled, bit 2 bound by `0x23` (a used position reads 7);
  - +`0xA88` the DSP cost total, +`0xA8C` the root mute nesting counter, +`0xA90..` the type counters (below);
  - row sizes: +`0xAB8` pre, +`0xAC0` upper, +`0xABC` post (pre + upper + post = 8). They count path A's columns,
    not blocks: a preset with 7 blocks on the upper row reads 0 / 8 / 0. A block keeps its column, and column c is
    `pre.c` when c < pre, else `upper.(c - pre)`, else `post.(c - pre - upper)` [verified offline: emulated];
  - +`0xAC4` the number of normal fx records (13), +`0xAC8` the root slot (the node pointer of slot id 0),
    +`0xACC..+0xAEC` the parameter ids of the root's parameters (next item);
  - +`0xAF0` + i x `0x9F4`: fx records 0..12; records 13..15 at +`0x8C54`, +`0x9648`, +`0xA03C`; the looper record
    at +`0xAA30`.
- **Root parameters.** [verified offline: Entry 4 names; the ids also read on a unit] The flow holds the root
  parameters' ids, not their values: +`0xACC` mute `0x26`, +`0xAD0` muteOutput (`0x2C` on DSP 0, `0x31` on DSP 1),
  +`0xAD4` muteRampTimeMS `0x27`, +`0xAD8` / +`0xADC` inputSelect.0 / .1 (`0x22` / `0x23`), +`0xAE0` / +`0xAE4`
  outputSelect.0 / .1 (`0x25` / `0x24`), +`0xAE8` splitToLower `0x21`, +`0xAEC` joinToLower (`0x2F` on DSP 0,
  `0x33` on DSP 1). The routing positions' `disable*.n` are root parameters too. The values the ARM last sent are
  cached in the flow, so a RAM read gives them without asking the DSP: inputSelect.i at +`0x2D` + i x `0x150` (the
  path's input source; on the unit DSP 0 read 1 and 0), outputSelect.i at +`0x2CD` + i x `0x150` (1 and 0),
  splitToLower at +`0x69C`, joinToLower at +`0x7F4` [verified offline; the select values verified on a unit]. The
  setters send only on a change: `0x28118c88` inputSelect, `0x28118dcc` outputSelect, `0x281195e4` splitToLower,
  `0x28119618` joinToLower.
- **Fx record fields.** [verified on a unit] +`0x04` DSP index and +`0x05` kind 1 (the element header), +`0x20`
  bit 0 = 1 while the block is on (the bypassed delay of the test preset read 0, the six other blocks 1;
  `0x2811f078(appDsp, element, on)` sets it to `on` and sends the DSP's bypass parameter as the inverse [verified
  offline]), +`0x24`
  flags (bit 0 in use, bit 1 bound to a position, bit 2 stereo harness, below), +`0x28` block type (1 mono fx, 8
  stereo fx, `0x11` amp, `0x20` dual cab / IR), +`0x2C` harness class symbol, +`0x30` the `fx.i` slot node, +`0x34`
  the sub-slot node, +`0x44` cost, +`0x48` Auto impedance index, +`0x54` / +`0x70` the sub-slots' model symbols
  (`0x1C` bytes each), +`0x9F0` the row entry holding it. Unused records 0..12 keep `HD2_AppFxHarnessMono` with the
  mono null model loaded from init; unused records 13..15 have class `0x2f2` (none) and no sub-slot; the looper
  record holds the looper harness.
- **Stereo harness flag** (record +`0x24` bit 2). [verified offline; seen on the stereo fx and dual cab records of a
  unit] `0x2811f2cc` sets it when it loads a stereo harness: fx block types 1..`0xE` and `0x17..0x1E` whose model is
  in the option list of `HD2_AppFxHarnessStereo`'s `modelSlot`, block type `0x15`, and block type `0x20`. That list is
  copied once at init by `0x28124464` (to `0x282c61d8`, count at `0x282c69ac`, at most 250) and tested by
  `0x28124584`. The only reader found, `0x2811fe78`, uses the flag to load the stereo null model (`0x9AC`) instead of
  the mono one (`0xEA`) when the block is released.
- **Slot nodes.** [verified offline; the layout verified on a unit] The kernel keeps a pool of `0x200` slot nodes
  per DSP at ctx+`0x480`, `0x28` bytes each: context, slot id, parent, group, model, first child, subscriptions,
  next sibling, generation, flags. The slot id is the pool index, set once by `0x100105a4`; free nodes are on a list
  from ctx+`0x5480` (link at node+`0x1C`, context and flags 0), used nodes have flags 3. Slot handles in the flow
  data (rows, record +`0x30` / +`0x34`, +`0xAC8`) are node pointers. The DSP's matching table is `slot_obj[1024]`
  ([dsp_core.md](dsp_core.md)). A node's group is its Entry 4 group record (`0x1000d070`): `{1, meta offset, name,
  group index, member index (1-based), option count, option list, default model}` (`0x10010c9c`, 183 records). The
  options are the classes the slot can load (`0x10010d18`); `0x1000d1f8` finds an option by class name and
  `0x1000d78c` loads it (`0x1000caf8`, see [dsp_messages.md](dsp_messages.md)).
- **Root graph members.** [verified on a unit] The member order differs per DSP. DSP 0: ids 1..2 inputs, 3..10
  pre, 11 split, 12..19 lower, 20 `output.1`, 21..28 upper, 29 join, 30..37 post, 38 `output.0`, 39 tuner, 40..55
  `fx.0..fx.15`, 56 looper, 57..64 parameter modulators. DSP 1 starts with `fx.0..fx.15` (ids 1..16) and the looper
  (17). Their groups are Entry 4 groups 54..117 (DSP 0) and 118..182 (DSP 1).
- **What each fx slot accepts** [verified offline, read from the stock model database; the 4 / 8 options also seen
  on a unit]:
  - `fx.0..fx.12`: 4 harness classes: `HD2_AppFxHarnessMono`, `HD2_AppFxHarnessStereo`, `HD2_AppCabHarnessSingle`,
    `HD2_AppCabIRHarnessDual`;
  - `fx.13..fx.15`: those 4 plus `HD2_AppCabHarnessDual`, `HD2_AppAmpHarness`, `HD2_AppAmpCabHarness` and
    `HD2_AppAmpCabIRHarness`;
  - `looper`: `HD2_AppLooperHarness` only.
  The reason is the slot budgets in Blob 0: a normal `fx` member allows exactly the first 4 classes' memory, a big one
  all 8 ([model_db.md](model_db.md)).
- **Record allocation** `0x28117b2c`. [verified offline: read in full; the placement verified on a unit]
  - Block types `0x10` (dual cab), `0x11` (amp), `0x12` (amp + cab) and `0x21` (amp + cab IR) take the first free
    record of 13, 14, 15. When all three are used, the first of them that holds a block of a type a normal record can
    take (types 1..`0xF`, `0x13`, `0x14`, `0x15`, `0x17`, `0x18`, `0x1F`, `0x20`) is emptied: that block moves to
    the first free record of 0..12 (its state copied, reloaded, its position disabled, re-bound with `0x23` and
    enabled again, its element entry re-pointed) and the big record is used. With no such block, or no free normal
    record, the allocator returns 0 and the add fails with -0x13.
  - Every other type takes the first free record of 0..12, then 13..15. The looper always gets the looper record.
  - A new record gets +`0x24` bit 0, +`0x05` = 1, +`0x04` = the DSP index, and its two sub-slot model areas cleared.
  - On the unit, the amp of a 7-block preset sat in record 13 and the six other blocks in records 0..5 in path order.
  - Records 13..15 sit at fixed offsets after record 12, so the 13 (the immediate at `0x28125342`) can be lowered but
    not raised without moving them; the DSP graph also has only `fx.0..fx.15`. [verified offline]
- **NAM.** [verified offline] The repo's NAM block is an amp (type `0x11`, `HD2_AppAmpHarness`), so it can only
  use records 13..15 and counts against the 2-amp limit: at most 2 NAM blocks per DSP, and 3 big blocks of any kind.
- **Loading a block** `0x2811f2cc(appDsp, record, {type, model, model})`. [verified offline] Picks the harness and
  sub-slot names by block type; loads the harness class into `fx.i` if it changed; loads each model class into its
  sub-slot (`modelSlot`, or `ampSlot` / `cabSlot`) and copies the parameter defaults from Entry 4; sets the mics, the
  tempo-sync links and the bypass mode; stores the block's cost (record +`0x44`, `0x28134fb4`) and its Auto impedance
  index (record +`0x48`, below).
- **Placing a block.** [verified offline] `0x28116eb8(flow, record, row, position)` disables the old position
  (`disable*.n` = 1), binds the new one to the record's `fx.i` slot with type `0x23`, enables it and stores the row
  entry at record +`0x9F0`. The ARM writes nothing for `fx.i` itself, only the position's `disable*.n`.
  - On the DSP [verified offline in Entry 2] ([dsp_core.md](dsp_core.md)): `0x23` binds the empty routing position to
    the `fx.i` object, and the position runs that object with the position's own buffers. `fx.i`'s own member of the
    root graph carries a condition that stays false on stock, so the object runs once, at the position.
  - `disable*.n` is a root parameter that sets (1) or clears (0) the root's condition bit for that position; the
    position runs while its bit is clear [verified offline in Entry 2]. It is the position's enable, not the block's
    bypass: a bypassed block's position still reads enabled [verified on a unit].
- **Inserting a block** `0x281188ec(appDsp, flow, row, position, desc, &record)`. [verified offline] A looper
  (type `0x16`) gets the looper record, any other type 1..`0x21` a record from the allocator; then `0x2811f2cc`
  loads it. The target position must be empty (an occupied one releases the record again and returns -0x13). Then
  the `0x23` bind, the row entry, record +`0x24` bit 1, `disable*.n` = 0, the tempo-sync fields reset, and
  `0x2811d474` registers the element.
- **Clearing a DSP** `0x28118440(appDsp, flow, releaseLooper)`. [verified offline; the 0 / 8 / 0 reset state seen
  on a unit] Removes every in-use record (0..12 and 13..15, through `0x28120464`), the looper record only when
  releaseLooper is set and it holds a looper, re-sends the root elements' parameters (`0x2811829c` [inferred: not
  read in full]), sets the row
  sizes to pre 0, upper 8, post 0 and the routing state to 0. `0x28116ddc` deletes one block: disable its position,
  reset its tempo-sync fields, detach, release [verified offline].
- **releaseBlock** `0x28116af8`. [verified offline] Flushes the send port unless it is corked, removes the element
  from appDsp's element table (`0x2811d4c4`), loads the null model (`HD2_AppNullModelMono` / `...Stereo`) into each
  model sub-slot of IR and cab-unit blocks (types `0x13..0x15`, `0x1F..0x21`; `0x2811fe78`), and clears the record's
  in-use bit (record +`0x24` bit 0).
- **Root mute.** [verified offline] `0x28119af8` counts nesting at flow+`0xA8C`: the first mute sets the root's
  muteOutput (+`0xAD0`) and mute (+`0xACC`) to 1, the last unmute sets them to 0. `0x28119bbc` does the same and
  waits 11 ms after the first mute. Bulk preset updates (`0x28125fa4`) also mute the roots, cork both send ports and
  raise sub `0x0F` for their length. `0x28119ca4` sets the counter to 1 and unmutes through `0x28119bbc` unless
  `0x28093018` returns non-zero; an idle unit read 0 on both DSPs after boot [verified on a unit].
- **Amp-type list.** [verified offline; one entry seen on a unit] A global 4-entry list at flow+`0x16848..0x16854`
  holds the appDsp element indices of the amp-type blocks (types `0x11`, `0x12`, `0x21`) of both DSPs, with its count
  at +`0x1685C`. The add (`0x28125c80`, inline) and the replace (`0x2811ff2c`, through the append helper
  `0x28125040`) append to it; `0x281250d4` removes an entry and closes the gap [inferred: not read in full]; appDsp
  init clears it; a 5th entry fails with -0x13. With one amp in the preset it read
  `[0xE, 0, 0, 0]`, count 1, 0xE being the amp's element.

## Routing state, split and join

[verified offline: read, and the transitions emulated on the unit's memory image unless marked]

```mermaid
stateDiagram-v2
    S0: 0 no path B
    S1: 1 split and join
    S2: 2 split, join removed
    S3: 3 join, split removed
    S4: 4 split and join removed
    S0 --> S1: move op 3, first block to the lower row
    S1 --> S0: last lower block moved up
    S2 --> S0: last lower block moved up
    S3 --> S0: last lower block moved up
    S4 --> S0: last lower block moved up
    S1 --> S2: join op 3, join removed
    S2 --> S1: join op 2, join restored
    S1 --> S3: split op 3, split removed
    S3 --> S1: split op 2, split restored
    S2 --> S4: split op 3, split removed
    S4 --> S2: split op 2, split restored
    S3 --> S4: join op 3, join removed
    S4 --> S3: join op 2, join restored
```

- **The state byte** flow+`0x001`: 0 no path B (sizes 0 / 8 / 0, path A is the upper row only, pre and post can't be
  used, no lower blocks, splitToLower and joinToLower 0); 1 split and join on (the picture at the top); 2 the join
  removed; 3 the split removed; 4 both removed (the lower row has its own input and output). Moving the last
  lower-row block up (move op 2) returns to state 0 from any state. A saved preset stores this byte as its path
  key 21; a load does not read it back but rebuilds the routing from the position records
  ([preset_format.md](preset_format.md)).
- **First split** (move op 3 in state 0, below): the block's column c becomes the split point: pre = c, upper = 8 - c,
  columns 0..c-1 re-bound onto pre, the rest onto `upper.0..`, the block bound to `lower.c`. Then inputSelect.1 = 0,
  outputSelect.1 = 0, splitToLower = 1, joinToLower = 1, the split and join elements' +`0x20` bit 0 set, state 1. So
  the split sits after column c-1 and the join after the last upper column.
- **Removing the split** (`0x2811aa04`, split op 3): pre is merged into upper, the split is disabled, splitToLower = 0
  and inputSelect.1 takes inputSelect.0's cached value: the lower row then has its own input, starting as a copy of
  path A's. Restoring it (split op 2): the split enabled, splitToLower = 1, inputSelect.1 = 0.
- **Removing the join** (`0x2811a3f4`, join op 3): post is merged into upper, the join disabled, joinToLower = 0 and
  outputSelect.1 takes outputSelect.0's cached value: the lower row goes to its own output. Restoring it (join op 2):
  joinToLower = 1, outputSelect.1 = 0.
- **Moving the split or join** (`0x2811aa04` / `0x2811a3f4`, split / join ops 0 and 1): one column earlier or later,
  so pre (or post) loses or gains a column and one block crosses. Refused at pre 0 / upper 0 or while that element is
  removed. What splitToLower and joinToLower do inside the DSP is read from their names [inferred].
- **Removing the last lower block** (`0x28118f2c`): pre and post blocks re-bound onto upper (all 8 columns), sizes
  0 / 8 / 0, splitToLower and joinToLower set to 0 (only if they were 1), state 0. inputSelect.1 and outputSelect.1
  are left as they are. On DSP 1 it also calls `0x28118eb8` [inferred: not read].

## Moving blocks

`0x2811af58(appDsp, position {dsp, row, index}, flow, record, op)` makes one step per call; the callers repeat it.
Rows are 0 pre, 1 upper, 2 lower, 3 post. Unless the app is busy (`0x28093018`), it mutes the roots first (11 ms
wait on the first mute) and unmutes at the end. It runs no type check and no cost check: a move inside one DSP keeps
the same records, so the total does not change. [verified offline: read and emulated]

- **Move op 0 / move op 1: one column earlier / later.** An empty target: `0x28116eb8` (disable the old position,
  bind, enable the new). An occupied target: a swap (`0x28117868`): both positions disabled and re-bound crosswise
  (two `0x23`), sub `0x0F` raised, both blocks reloaded in place with their parameter values restored, sub `0x0F`
  lowered, both positions enabled.
- **Crossing a row end.** A step into pre needs the split, a step into post the join (else -4, nothing changes). From
  `upper.0` into pre: if the last pre column is empty the block goes there and the sizes stay; if it is occupied (or
  pre has no column) the block takes a new pre column, the upper blocks shift one column left, pre + 1 and upper - 1
  (emulated 3 / 5 / 0 -> 4 / 4 / 0). From `post.0` into upper, and from the last pre or upper column forwards, it
  works the same way: the sizes move by one only when the neighbouring end column is occupied (emulated 4 / 4 / 0 ->
  4 / 3 / 1).
- **The lower row** is plain 0..7 with no spill: move op 0 at `lower.0`, move op 1 at `lower.7`, move op 0 at
  `pre.0` and move op 1 at the last post column return -4.
- **Move op 2: lower row -> path A, same column.** Only for a lower-row block, and only while path A has fewer than 8
  occupied positions (else -4). If the target column is occupied, the nearest free position in that row is used and
  the blocks between shift one place (`0x28117080` left, `0x28117338` right); a full row borrows a column from its
  neighbour [inferred: read, not emulated]. The last lower block leaving ends path B (`0x28118f2c`, above).
- **Move op 3: path A -> lower row, same column.** Refused for a lower-row block. In state 0 it makes the first split
  (above). Otherwise the target is `lower.(column)`; occupied -> the nearest free lower position, shifting the blocks
  between; a full lower row -> -4.
- **Callers** [verified offline: call sites]: `0x2814412c` moves inside a row (move op 0 / 1 repeated); `0x28146148`
  move op 0 / 1 steps, then move op 2 or 3 for a row change; `0x28144bc0` the first lower-row block (move op 3);
  `0x28141df4` between rows (move op 3 / 2); `0x28145b0c` re-creates the block (save, remove, re-apply through
  `0x28144f50`), which is how a block reaches the other DSP: that add runs the normal type and cost checks on the
  target DSP [inferred: from the call graph].

## Type limits and the cost cap

- **Type rules** `0x2811d8d4`. [verified offline] Per DSP: at most 2 amps, 2 legacy cab units and 2 cab / IR units;
  at most 1 looper across both DSPs; returns and FX loops need their I/O to be unused. Aware of the block being
  replaced. The counters (`0x2811c808`): +`0xA90` cab / IR units (types `0x13`, `0x1F`, `0x21` count 1; `0x14`,
  `0x15`, `0x20` count 2), +`0xA94` legacy cabs (`0x0F` 1, `0x10` 2, `0x12` 1), +`0xA98` amps (`0x11`, `0x12`,
  `0x21`), +`0xA9C` loopers, +`0xAA0` polyphonic pitch models, +`0xAA4` sends, +`0xAA8` returns, +`0xAB4` FX loops.
  On the unit, one dual cab and one amp read cab / IR units 2, legacy cabs 0, amps 1, the rest 0 [verified on a
  unit]. The model browser's availability pass `0x2814b604` applies the same rules per category and adds one
  polyphonic pitch model per DSP.
- **Cost.** [verified offline] A DSP's cost is 1500 plus the cost of every in-use record and the looper
  (`0x2811ce6c`, stored at flow+`0xA88`); a block's cost comes from Table 1 (`0x2813520c`) through `0x28134fb4`. On
  the unit, DSP 0 read 7884 = 1500 + the seven in-use records' +`0x44` costs, and the empty DSP 1 read 1500 [verified
  on a unit]. Table 1 (`0x337` rows `{symbol, model, cost}`) ships unsorted; `0x28134c84` sorts it by symbol
  (called through `0x28134d84` from `0x28137b04`; that this runs at boot is [inferred]) and the cost getter
  `0x28134e30` binary-searches it, so a tool reading costs from the image must sort it first.
- **The 9000 test** is `0x28135070` (the constant occurs once in the program). The callers found are the browser
  availability pass `0x2814b604` and `0x2811de44(appDsp, flow, replaced record or 0, desc, &fits)`: total plus the new
  cost minus the replaced block's cost <= 9000. [verified offline: read and emulated] The two callers of `0x2811de44`
  found are:
  - **adding a block** `0x28125c80(appDsp, {dsp, row, position}, desc, &element)`: type limits (failure: -0x20 for a
    looper, else -0x13), then the cost check (failure -0x13), then the root mute (`0x2811d024`) and sub `0x0F`
    raised, the insert, a state refresh, the amp-type list update, sub `0x0F` and the root mute released. Emulated on
    the unit's flow (DSP 0 at 7884): a 1200 block fails with -0x13 before any message, a 35 block reaches the
    insert, the same 1200 block on DSP 1 (1500) reaches the insert, a second amp fails with -0x13;
  - **the place pre-check** `0x28125a2c(appDsp, dsp, replaced element or -1, desc, &ok)`: type limits, then the cost
    check with the replaced block's cost. The only caller found is HelixCore's `0x2813ec30`, used by the set-model
    calls `0x281388c8` / `0x28138aa4`, by the browser and paste (through `0x281411f4`) and by path operations `0x2E` /
    `0x2F`.
- **Replacing a block** `0x2811ff2c(appDsp, element, desc, keep)` checks the type limits (replace-aware), then mutes
  the roots, reloads in place and updates the amp-type list; the cost is checked before it, by the pre-check
  (emulated: a replace to 9049 went through). **Rule for feature code:** anything that sets a model into an occupied
  position through `0x28143c40` / `0x2811ff2c` calls `0x2813ec30` (or `0x28125a2c`) first.
- **The change dispatcher** `0x28120fbc(appDsp, request, withParams)` [verified offline: read in full and emulated]:
  kind 1 a block: an element already at `{dsp, row, position}` -> replace (`0x2811ff2c`, the looper through
  `0x281198e8`), none -> add (`0x28125c80`); then the parameters (`0x2812088c`) and the bypass. Kinds 2 split and 3
  join (`0x281195e4` / `0x28119618` plus the model), 4 input (`0x281251d0`), 5 output (`0x28125510`).
- **Preset load.** [verified offline: read; the add emulated; also seen on a unit in FINDINGS' 2026-11-12 tests]
  - `0x280fe4e0` -> `0x28137f30` -> `0x28146c14` first clears the DSP (`0x28143150` -> `0x28118440`, the total back
    to 1500), then applies every position record: `0x28144f50` (the position-record applier,
    [helixcore.md](helixcore.md)) -> `0x28143c40` -> `0x28143b30` -> `0x28120fbc`. With no element there, each block
    takes the add path, so the type limits and the cap apply, summed in record order (input, output, path B blocks,
    split, join, path A blocks).
  - `0x28146c14` stops at the first failing record: earlier records stay, later ones are skipped, the roots are
    unmuted and the error returned.
  - The raw, normal and legacy parsers in `0x280fe4e0` then fail the same way; the preset is reset to defaults
    (`0x280fe314`), the bulk update ends and `0x280fe4e0` returns the reset's result (0), not the error. If the slot
    had no raw cache, `0x28106d8c` writes one from the (default) live state. The stored file is not rewritten.
  - So a stored preset over 9000 on a DSP (for example saved by a build with a higher cap or higher block costs)
    loads on stock 3.80.0 as a default preset (FINDINGS 2026-11-06 differs: it says a preset load runs no budget
    check).
- **Cost in the editor.** [verified offline; the value verified on a unit in the live cross-check] The editor's
  current-preset command `0x17` (`0x280f4d54`) replies key `0x53` = `[cost, 0]`: the first word is
  `0x2813a960(preset, 0)`, DSP 0's cost (7884 on that unit, the same as flow+`0xA88`); the second is a literal 0,
  not DSP 1's cost.

## Auto input impedance

- **Per model.** [verified offline: emulated over the whole model table] `0x28135080` gives each model an index for
  the Auto input impedance, stored at record +`0x48`. 832 of the 863 models give 8 (the default); the others,
  counting mono / stereo variants: 6 models give 1 (10k), 4 give 2 (22k), 8 give 5 (90k), 6 give 6 (136k) and 7 give
  7 (230k). They are fuzz, distortion, wah, chorus, flanger, phaser and delay models, plus one amp. No model gives 3
  (32k) or 4 (70k). On the unit all seven blocks of the test preset held 8 [verified on a unit].
- **Which block.** [verified offline] Global setting `0x7F` (Auto Impedance) chooses: 0 "First Block", 1 "First
  Enabled" (value names through `0x28095640`). `0x2811964c(appDsp, flow, &index)` picks one row per DSP: the first
  row, in the order pre, upper, lower, post, that has a bound position. It scans only that row (pre, upper and post up
  to their sizes, lower all 8). First Block takes that row's first block; First Enabled its first block whose
  record +`0x20` bit 0 is set (on). If that row has no such block, the DSP gives no result; later rows are not
  looked at.
- **Applying it.** [verified offline] `0x28124e24` runs `0x2811964c` on DSP 0, then DSP 1, and stops at the first
  result; with none the index stays 8. It runs only while global setting `0x1E` (Guitar In-Z) is 0 (Auto) and the app
  is not busy (`0x28093018`); if the value differs from the applied one (`0x281506a0`) it mutes the roots, calls
  `0x2814f3b0` and unmutes. `0x28124f30`, called on preset load, is the same without the busy early-out (while busy
  it sets the value without the mute). `0x2814f3b0` maps 0..8 to Auto, 10k, 22k, 32k, 70k, 90k, 136k, 230k, 1M Ohm
  and sets output `0x39` to 8 - index.

## Live cross-check (2026-12-01)

A read-only pass on a unit running a NAM build of 3.80.0, idle, with a stock preset of 7 blocks on path 1A only: a mono
fx, a mono drive, an amp, a mono EQ, a dual cab, a bypassed stereo delay and a stereo reverb (path 1B and path 2
empty). The preset's edit buffer, the HelixCore and flow data (SDRAM from `0x284c0000`) and both DSP contexts were read
and decoded offline. Every layout above matched, and no field was contradicted:

- the flow records `0xB424` apart with the DSP index at +0, 13 normal records, the root slot = node 0 = ctx+`0x250`;
- the element offsets and slots, the 7 blocks on `upper.0..6` in preset order (`upper.7`, pre, post and lower
  empty), row sizes 0 / 8 / 0 on both DSPs;
- the record placement (amp in record 13, others in 0..5), the harness classes per block type and the sub-slot
  models matching the preset one for one (the dual cab with two children in `modelSlot2` / `modelSlot1`);
- cost 7884 on DSP 0 and 1500 on DSP 1, root mute counter 0, both `0x0F` refcounts 0, type counters as listed;
- the node pools: 81 nodes in use on DSP 0 (ids 0..80) and 80 on DSP 1, parents and children forming root ->
  `fx.N` -> sub-slot, groups and models matching Entry 4;
- both send ports uncorked and the resource caches nearly full of preloaded classes
  ([dsp_messages.md](dsp_messages.md)).

The same memory image was used for the emulated runs in this note (adds, replaces and moves on DSP 0's flow, with
every message to the DSPs stubbed).

## Open questions

1. Records 14 and 15 and the looper record in use, and a split preset's state on a unit (read-only). Select a stock
   preset with blocks on path 1B, a looper, two amps and a legacy dual cab (type `0x10`) on path 1, so that all three
   big records are needed. Read SDRAM `0x284c0000`, `0xB8000` bytes, as for the live cross-check, and decode DSP 0's
   flow (appDsp's first word, appDsp = core+`0x505C`):
   - state byte flow+`0x001` (expect 1) and the sizes +`0xAB8` / +`0xAC0` / +`0xABC` (pre = the split column);
   - lower-row entries +`0x9E4` + 4 + i x `0x14`; records 13..15 at +`0x8C54` / +`0x9648` / +`0xA03C` (+`0x24`
     bit 0 set, +`0x28` the types `0x11`, `0x11`, `0x10` in some order); the looper record +`0xAA30` (+`0x24` bit 0,
     +`0x28` = `0x16`);
   - splitToLower +`0x69C` and joinToLower +`0x7F4` (expect 1 / 1); inputSelect.1 +`0x17D` and outputSelect.1
     +`0x41D` (expect 0 in state 1);
   - the amp-type list +`0x16848..` and its count +`0x1685C` (expect 2).
   State 1 with 1 / 1 confirms the routing-state section; the three big records used confirm the allocator; an
   amp-type block in a record 0..12 would contradict it.
2. What splitToLower and joinToLower do on the DSP (read from their names). Root parameters reach the graph through
   the root's parameter map, either as a condition bit that switches members on and off or as a member's own
   parameter ([dsp_core.md](dsp_core.md)). Which of the two these use, and which members they switch, settles it: a
   read of the root class's parameter map and member conditions in Entry 2.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x1000caf8` | dspSlot_instantiate | H | also ctx+0xA4A4 += 1 per class load (load counter; never read) |
| `0x1000d070` | dspSlot_getGroupRecord | H | returns the slot's Entry 4 group record (node+0xc index) |
| `0x1000d1f8` | dspSlot_findClassOption | H | index of the group option whose model word 2 == symbol; -0x15 if absent |
| `0x1000d78c` | dspSlot_loadClass | H | group(node+0xc) option i -> model -> instantiate |
| `0x100105a4` | dspCtx_init | H | sets node ids 0..0x1ff, free list at ctx+0x5480, cork 0, cache init at ctx+0x5484 |
| `0x10010c9c` | dspMeta_getGroupRecord | H | Group record by group index: group table + i*32, i < 183 |
| `0x10010d18` | dspMeta_getGroupOption | H | option i of a group record (count +0x14, list +0x18): a model index |
| `0x10010da8` | dspMeta_getParamRecord | H | Parameter record m\[11\] + i*32, i < m\[7\] |
| `0x28093018` | app_isBusy | H | returns byte 0x2818a325; a MIDI Program Change and the CCs that hand work to the app task are dropped on arrival while it is set |
| `0x28095640` | gsStrings_autoImpedance | H | setting 0x7F value strings: 0 "First Block", 1 "First Enabled" (string fn in appGlobalParamStringsTrio.c) |
| `0x280f4d54` | edcmd17_getCurrentPreset | H | sync: setlist, preset, name, ..., key 0x53 = \[cost total of DSP 0 (flow+0xA88, 1500 + blocks), literal 0\]; the cost is read under dsp_model_lock |
| `0x280fe314` | preset_resetDefaults | H | clears both DSPs (Spillover: the live one), selection 1 (or 0x15), settings push, FS/controller/CC/snapshot defaults, default I/O |
| `0x280fe4e0` | presetFile_applyStored | H | a DSP section that fails in all three parsers -> 0x280fe314 (defaults), bulk end, returns 0x280fe314's result (0 on success), not the error (disasm 0x280fea20) |
| `0x28106d8c` | presetFile_loadStored | H | result 0 + no raw cache -> writes raw cache; 1 -> rewrite file + raw; <0 + raw -> delete raw, retry; <0 without raw -> nothing |
| `0x28116710` | appDspIf_getRootSlot | H | -> 1000e1ac |
| `0x2811684c` | appDspIf_getParamRecord | H | veneer 0x28156740 -> 0x10010da8 (drops the first argument) |
| `0x28116af8` | appDspFlow_releaseBlock | H | flush port if not corked; unregister element (2811d4c4); for IR/cab-unit btypes 0x13-15,0x1f-21 load HD2_AppNullModelMono/Stereo into each model sub-slot (2811fe78); clear rec+0x24 bit0 |
| `0x28116ddc` | appDspFlow_deleteBlock | H | disable its position, reset tempo-sync fields, detach, releaseBlock |
| `0x28116eb8` | appDspFlow_attachToPosition | H | (flow,rec,row,pos): disable old position (disable*.n=1), bind new position via 0x23, enable it (disable*.n=0), rec+0x9f0=entry |
| `0x28117080` | appDspFlow_shiftRowLeft | M | shifts bound positions one place towards the start of a row (counterpart of 0x28117338) |
| `0x28117338` | appDspFlow_shiftRowRight | H | (appDsp, flow, srcRow, dstRow, srcLast, dstLast, n): moves n bound positions one place towards the row end |
| `0x28117868` | appDspFlow_swapBlocks | H | disables both positions, binds them crosswise with 0x23, raises sub 0x0F, reloads both blocks (0x28116b64), lowers sub 0x0F, enables both |
| `0x28117b2c` | appDspFlow_allocFxRecord | H | btypes 0x10/0x11/0x12/0x21: first free of 13,14,15; all used -> first of 13,14,15 holding a small-capable btype (1..0xF, 0x13-0x15, 0x17, 0x18, 0x1F, 0x20) is moved to the first free record 0..n-1 (state copied, reloaded, re-bound) and taken; none -> 0. ... |
| `0x2811829c` | appDspFlow_resetRootElements | M | re-sends the input, output, split and join elements' parameters; called by clearAll 0x28118440 |
| `0x28118440` | appDspFlow_clearAll | H | (appDsp, flow, releaseLooper): remove every in-use record (0x28120464), the looper only if releaseLooper and it holds 0x16; 0x2811829c; sizes 0/8/0; flow+1 = 0 |
| `0x281188ec` | appDspFlow_insertBlock | H | (appDsp, flow, row, pos, desc, &rec): looper -> looper record, else allocator; loadBlock; occupied position -> release, -0x13; 0x23 bind, row entry, rec+0x24 bit 1, flags 7; disable*.n = 0; tempo-sync fields reset; 0x2811d474 |
| `0x28118c88` | appDspFlow_setInputSelect | H | (appDsp, flow, i, v): caches v at flow+0x2D + i*0x150, sends root inputSelect.i on a change, then refreshes the DSP state |
| `0x28118dcc` | appDspFlow_setOutputSelect | H | (appDsp, flow, i, v <= 12): caches v at flow+0x2CD + i*0x150 and sends root outputSelect.i |
| `0x28118f2c` | appDspFlow_endPathB | H | ends path B: all path-A blocks onto upper (sizes 0/8/0), splitToLower / joinToLower = 0 if set, on DSP 1 also 0x28118eb8, state 0 |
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
| `0x2811d4c4` | appDsp_unregisterElement | H | element table slot \[*rec\] = 0 if it points at rec |
| `0x2811d8d4` | appDsp_checkTypeLimits | H | replace-aware: amps<=2, legacy cab units<=2, cab units<=2 per DSP; looper <=1 over both DSPs; returns/FX loops exclusive I/O masks |
| `0x2811de44` | appDsp_checkCostFits | H | (appDsp, flow, replaced record or 0, desc, &fits): fits = flow+0xA88 + cost(desc) - replaced+0x44 <= 9000 (0x28135070); emulated 7884+1200 -> 0, 7884+35 -> 1 |
| `0x2811f078` | appDsp_setElementEnabled | H | (appDsp, element, on): element +0x20 bit 0 = on; sends the DSP bypass parameter as !on |
| `0x2811f2cc` | appDsp_loadBlock | H | (added) fills the block-parameter list: node+0x60+0x1c*sel = count, entries 0x28 bytes at node+0x97c+0x28*(sel+i) {symbol, ?, value {tag,u32}, min, max, default}: Trails (symbol 0xffff3000, bool) for types 8..0xE, Mic (0x805, int 0..15) for 0xF, 0x10 (A and ... |
| `0x2811fe78` | appDsp_nullCabIrModels | H | uses record +0x24 bit 2 to pick the stereo null model 0x9AC instead of the mono 0xEA |
| `0x2811ff2c` | appDsp_replaceBlock | H | (appDsp, elem, desc, keep): type limits (replace-aware) but NO cost check, root mute, reload in place, amp list update (0x28125040 / 0x281250d4); emulated 9049 reached the reload |
| `0x28120464` | appDsp_removeBlockElement | H | element -> fx record; 281187bc, 28119378 (remove from path), dsp_state_refresh, 281250d4, Auto impedance 28124e24 |
| `0x28120fbc` | appDsp_applyBlockChange | H | (appDsp, req, withParams): kind 1 block: existing element at {dsp,row,pos} (0x28124d90) -> replace 0x2811ff2c (looper 0x281198e8), none -> add 0x28125c80; then params (0x2812088c) and bypass; ... |
| `0x28124464` | appDsp_initStereoModelList | H | once: copies HD2_AppFxHarnessStereo's modelSlot (0x914) options (max 250) as {model index, name symbol} to 0x282c61d8, count 0x282c69ac; called from appDsp_init and 0x280931fc |
| `0x28124584` | appDsp_isStereoFxModel | H | symbol in the list at 0x282c61d8 -> 1 |
| `0x28124d90` | appDsp_findElementAt | H | (appDsp, {dsp,row}, pos) -> element index of the record at that row position or -1 (via 0x281188a8: rows 0 pre, 1 upper, 2 lower, 3 post) |
| `0x28124e24` | appDsp_updateAutoImpedance | H | only when global setting 0x1E == 0 and app_isBusy 0x28093018 is 0; 0x2811964c per DSP, DSP 0 first, stops at the first hit; applies a changed value under the root mute |
| `0x28124f30` | appDsp_updateAutoImpedanceOnLoad | H | twin of 0x28124e24 without the busy early-out (called after key 5 on preset load); when busy it sets the value without the root mute |
| `0x28125040` | appDsp_ampListAppend | H | appends an element index to the amp-type list (+0x16848..), count +0x1685C; at most 4 entries (-0x13); caller 0x2811ff2c |
| `0x281250d4` | appDsp_ampListRemove | M | removes an element from the amp-type list (+0x16848..+0x16854) with compaction, count +0x1685C - 1; callers replace and remove |
| `0x281252ac` | appDsp_init | H | 13 fx slots per DSP (mov.w sb,#0xd at 28125342) |
| `0x28125a2c` | appDsp_canPlace | H | (appDsp, dsp, replaced element or -1, desc, &ok): type limits, then 0x2811de44 with the replaced block's cost; caller found: 0x2813ec30 |
| `0x28125c80` | appDsp_addBlock | H | (appDsp, req{dsp,row,pos}, desc, &elem): type limits (fail: -0x20 looper, else -0x13), cost check 0x2811de44 (fail -0x13), root mute 0x2811d024 + sub 0x0F, insertBlock 0x281188ec, dsp_state_refresh, amp-type list (btypes 0x11/0x12/0x21) append, sub 0x0F and ... |
| `0x28125fa4` | appDsp_bulkUpdate | H | begin's early returns after setHold(1) leave both ports corked, roots muted and sub 0x0F raised; the caller 280fdeb4 ignores begin's result and always runs end, which uncorks |
| `0x28134c84` | modelTab_sort | H | sorts Table 1 (0x2813520c, 0x337 rows {symbol, model, cost}) by symbol; called through 0x28134d84 from 0x28137b04; the cost getter 0x28134e30 relies on it |
| `0x28134d84` | modelTab_sortAll | H | calls the sort 0x28134c84; caller found: 0x28137b04 |
| `0x28134e30` | modelTab_getCost | H | binary search |
| `0x28134fb4` | modelTab_getBlockCost | H | 1 or 2 models |
| `0x28135070` | modelTab_costFits | H | <= 9000 |
| `0x28135080` | modelTab_getAutoImpedance | H | (model) -> Auto input impedance index 1..8 (8 = default) |
| `0x28137b04` | helixCore_libInit | H | (name1, name2): ref-counted library start (count 0x284c945c); state byte 0x284c9460+8 goes 0 -> 1 -> 2; ... |
| `0x28137f30` | helixCore_loadDspFromPreset | H | preset-load step between 0x280fe4e0 and 0x28146c14: applies a preset's DSP position records |
| `0x281388c8` | helixCore_setBlockModel | H | (h, pos, modelRecord9): the set / swap-model entry. 0x28141264 builds element ref + 0x50-B descriptor from the record; ... |
| `0x28138aa4` | helixCore_setBlockModelForced | H | identical to 0x281388c8 but calls 0x28143fdc (force 1: reloads even when the same model is there); caller found: 0x28148a8c |
| `0x2813a960` | helixCore_getDspCost | H | (preset, dsp, &err): dsp_model_lock, 2813ceb0 -> 281259d8, unlock |
| `0x2813ec30` | coreInt_canPlaceDesc | H | (core, addr, desc, err): for a block: one looper only (type 0x16, else -0x131), then the type rules and the cost check (total + new - replaced <= 9000) through appDsp_canPlace 0x28125a2c |
| `0x281411f4` | coreInt_canPasteRecord | H | (core, addr, editRecord, err): block record -> descriptor -> 0x2813ec30; looper record only if no other looper (-0x131) |
| `0x28141df4` | coreInt_moveBlockBetweenRows | H | (core, srcElem, dstElem, outRemap\[40\]): same DSP only (-0x23 otherwise or when src empty / src==dst); ... |
| `0x28143150` | coreInt_resetDspPath | H | (core, dsp, keepLooper): root mute, appDspFlow_clearAll(appDsp, flow, !keepLooper), unmute (time in core+0x5334 +0x1c); ... |
| `0x28143b30` | coreInt_commitElementChange | H | (core, elemRef, desc, req, keep): appDsp_applyBlockChange(core+0x505c, req, keep), appDsp_updateAutoImpedance, stores the new element index in the core record selected by ref kind (0/2 inputs +0xe0c, 1/3 outputs +0xf5c, 4 split +0x10ac, 5 merge +0x1154, 6/7 ... |
| `0x28143c40` | coreInt_setBlockModel | H | (core, elemRef, desc, force): the model set / swap for one block (desc+0x3c must be 1); skips when not forced and the element already holds the same model(s) and desc+0x4c == -1; builds an appDsp request (0x28140654); ... |
| `0x2814412c` | coreInt_moveBlockInRow | H | (core, src, dst): moves a block along its row one step at a time (appDspFlow_applyRouting op 0 / 1) until it reaches dst's column; ... |
| `0x28144bc0` | coreInt_addFirstLowerRowBlock | H | (core, elemRef row B, record): used when a block goes onto row B while the DSP has no split (flow state 0): adds the block in the same column of row A (or saves the block already there with 0x2813f9ec), routing op 3 moves it to the lower row (creates the ... |
| `0x28144f50` | coreInt_applyPositionRecord | H | (core, elemRef, rec 0x122): applies one preset-format position record: type 8 none; 0/1 input/output source/dest (0x28141758 / 0x281418e0) + params; 2/3 split/join (0x28142b0c / 0x281426a8); 4/5 split/merge parts; ... |
| `0x28145b0c` | coreInt_moveBlockByRecreate | H | (core, src, dst): move across rows or DSPs: lone row-B block moving inside row B shifts by routing; ... |
| `0x28146148` | coreInt_moveBlockGeneric | H | (core, src, dst): different DSP -> 0x28145b0c; same DSP: column steps (op 0/1), row change by op 2/3 + routing sync, then moves the core record and calls 0x2813c3b0 for the destination; caller 0x28146928 only (looper move) |
| `0x28146c14` | core_applyDspRecords | H | the first failing position record (e.g. -0x13 over the cap) ends the DSP's load: earlier records stay applied, later ones are skipped, root unmuted, error returned |
| `0x2814b604` | mlist_updateAvailability | H | writes item+0x28 and 0x284e6660 per block |
| `0x2814f3b0` | appGlobal_setInputImpedance | H | 0 Auto (recompute), 1..8 -> ui_setOutput(0x39, 8-v); names Auto/10k/22k/32k/70k/90k/136k/230k/1M at 0x28099c.. |
| `0x284e5758` | helixCore_ptr | H | holds the HelixCore core pointer; 0x284e03c0 on this image |
