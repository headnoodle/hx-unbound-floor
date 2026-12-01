# Editing screens

This note is for feature authors who want to change or add to the Floor's editing screens: the 6-knob parameter
panel at the bottom of every layer screen, the map of every view, layer and overlay, the block inspector, Bypass
Assign, the Menu, the confirmation panel and the footswitch edit screen, and the places to hook a feature in. It
applies to firmware 3.80.0 only; all addresses are in Entry 0 (the ARM main program, Thumb code: add 1 to call one).
The render task, node lists, navigation calls, widgets and the home grid are in [ui.md](ui.md); the core object
behind the parameters is in [helixcore.md](helixcore.md); footswitch records are in
[footswitches.md](footswitches.md), Controller Assign and Command Center in [controllers.md](controllers.md), text
and fonts in [fonts.md](fonts.md), picture numbers in [pictures.md](pictures.md).

Everything here was read offline. The panel layout and the Menu screen were also **emulated**: the stock panel
paint was run on the stock code in an emulator and every widget position, font and colour below was seen drawn.

## At a glance

How the editing screens reach each other (knob = a knob press):

```mermaid
flowchart TD
    M["Menu, layer 2"]
    M -->|"knob 1"| BA["Bypass Assign, home + layer 12"]
    M -->|"knob 2"| CA["Controller Assign, home + layer 11"]
    M -->|"knob 3"| CC["Command Center, view 2 + layer 6"]
    M -->|"knob 5"| GEQ["Global EQ, view 7 + layer 8"]
    M -->|"knob 6"| GS["Global Settings, view 3 + layer 4"]
    BI["block inspector, home + layer 1"] -->|"hold a knob"| CA
    BI -->|"custom label"| SV["save view + layer 3"]
    BA -->|"knob 5"| SV
    PV["performance view, overlay 0"] -->|"hold a footswitch"| BI
    PE["parameter edit, overlay 2"] -->|"FS7 BACK"| PK["block picker, overlay 1"]
    PE -->|"FS12 EXIT"| PV
```

## Key facts

### The shared 6-knob panel

- **What it is.** [verified offline, emulated] One set of widgets, shared by every layer, drawn by the shared layer
  paint `0x28090090` through the panel paint `0x280cc764` (only widgets that are dirty and visible). It has no
  source file of its own: code `0x280cc6bc..0x280ce7f0`, data `0x281b8900..0x281b9a70`, built once by app init
  through `0x280ce260`. A black rectangle `0x281b8de4` (0,0) 800x240 is painted once, at the first layer paint.
- **Page bar.** [verified offline, emulated] A grey line `0x281b8914` at (0,350), 800x1, colour `979797` (`b1b1b1`
  on some screens), and a white mark `0x281b8930` at y 350, 2 px high, 800 / pages wide, at x = page x width.
  `0x280cdf6c(n)` sets the page count (stored at `0x281b97bc`; under 2 gives a full-width mark), `0x280cdfc4(i)` the
  page. Line colour / visible `0x280cd420` / `0x280cd42c`, mark colour / visible `0x280cd438` / `0x280cd444`.
- **Title bar.** [verified offline, emulated] All at y 359.
  - Icon A `0x281b899c` at x 25 (anchor 1): picture `0x280ccd78`, visible `0x280ccd54`.
  - Title 1 `0x281b8acc` at x 50, font 3, white: text `0x280cd274` (up to 64 bytes), colour `0x280cd290`, font
    `0x280cd2a8`, visible `0x280cd250`.
  - Title 2 `0x281b8afc`: text `0x280cd30c`, colour `0x280cd328`, visible `0x280cd2e8`; placed 11 px after title 1
    (`0x280cd34c`) or after icon B (`0x280cd398`).
  - Icon B `0x281b89c0` (picture `0x280ccd9c`, visible `0x280cce18`; after title 1 `0x280ccda8`, after title 2
    `0x280ccde0`) and icon C `0x281b89e4` (picture `0x280cce3c`, visible `0x280cce48`, after title 2 `0x280cce6c`),
    anchor 0.
  - A third label `0x281b8b2c` and icon `0x281b8a08` are the message slot (below).
- **The six knob columns.** [verified offline, emulated] Column k (0..5) is centred at x = 65 + 134k (65, 199, 333,
  467, 601, 735). Top to bottom:

| Part | Widget | Position | Look | Setters |
|---|---|---|---|---|
| value label | `0x281b8ff0` + `0x30`k | (x, 398), anchor 1 (top centre) | font 0, grey `979797` by default; the block inspector sets the category colour | text `0x280cde30(k, str)`, colour `0x280cde4c`, font `0x280cde64` |
| icon | `0x281b8e28` + `0x24`k | (x, 395), anchor 1 | picture `0x15a`, hidden | picture `0x280ccea4(k, pic)`, visible `0x280cdf3c(k, on)` |
| bar | `0x281b9200` + `0x5c`k | (x, 425), anchor 1, 118x4 | fill `6b6b6b`, track `4d4d4d`, thumb `979797` 4x4 | value `0x280cd8c4(k, float in r1)` |
| name label | `0x281b8b5c` + `0x30`k | (x, 457), anchor 4 (centre) | font 3, white | text `0x280cd804(k, str)`, colour `0x280cd88c`, font `0x280cd8a8` |

  - So the **value is on top** (y 398) and the **name below** (y 457). The global-setting knobs show the same:
    `0x280ab4ac` puts the setting's value text on the y 398 label and its long label on the y 457 label.
  - `0x280cd804` switches the name to font 0 when the text holds a `\n`, for two-line names.
  - The icon takes the value's place on button-like knobs (Action panel, OK / Cancel, the Menu).
  - Bar extras: fill `0x280cd954`, track `0x280cd96c`, both `0x280cd924`, thumb `0x280cd93c`; controller min / max
    markers `0x280cd8dc` / `0x280cd8f4` (clamped to 0..1), markers on `0x280cd90c`.
  - Show or hide a whole column (value, bar, name) with `0x280cde7c(k, on)`; bar and value only with
    `0x280cdeec(k, on)`.
- **Title-bar meter.** [verified offline] Three 2-px bars `0x281b9630` + `0x5c`i at x 672 (anchor 1), y 368 / 373 /
  378, 250 wide, green `1b661a` / `43ff40`, with a scale picture `0x281b9518` at (664,355).
  - Mode `0x280cda90(mode, range)`: 0 off, 1 one bar, 2 two bars (Input / Output blocks, mono or stereo), 4..6 three
    bars 252 wide at x 668 with scale picture `0x20f..0x212` for range 1..4.
  - Values `0x280cd984(i, float)`; style `0x280cd99c`: 3 red, 1 and 2 yellow, 6 grey, anything else green.
  - The block inspector picks the mode from the core's metering call (`0x2814e0f8`) and maps the meter's range
    18 / 30 / 42 / 90 to 1..4 [inferred: that the range is in dB].
- **Temporary messages.** [verified offline] `0x280cd194(text, ms)` hides titles 1 and 2 and their icons, shows the
  text in the message label with its icon, and sets `0x281b97dc` to ms / 10 + 1 ticks. The panel's tick listener
  (node `0x281b97c0`, handler `0x280cc74c`) counts down and calls `0x280cc6bc`, which puts the title back
  [inferred: the countdown is not read in full]. The stock code uses it for "DSP Full!" (2 s), the model-defaults
  messages (1 s) and the controller errors. `0x280cd240` ends a message early; `0x280cceb8` tells whether one is up.
  `0x280cced8(text)` / `0x280cd09c` take over and restore the title for longer (flag `0x281b8913`; the title setters
  ignore calls while it is set) [inferred: no stock caller found].
- **Whole-panel calls.** [verified offline] Hide everything `0x280ccc68`, mark everything dirty `0x280ccba4`,
  re-apply the stock colours and fonts `0x280ce02c`, re-apply the stock positions too `0x280cd450` (layers 11, 12 and
  the Global Settings page use it).

### Node map

[verified offline: app init `0x280933bc`'s registrations and the nav switch in `0x2808f724`] Views 0 (home) and 1
(model browser) are in [ui.md](ui.md).

| View | Screen | Paint | Handler | Data | Init |
|---|---|---|---|---|---|
| 2 | Command Center | `0x280a53e0` | `0x280a5464` | `0x281805b0` | `0x280a55f0` |
| 3 | Global Settings menu | `0x280c40b0` | `0x280c4130` | `0x2818884c` | |
| 4 | setlist | `0x280d12b8` | `0x280d1390` | `0x2818ad84` | `0x280d15cc` |
| 5 | save / rename | `0x280cfb68` | `0x280cfc60` | `0x2818a380` | `0x280cff68` |
| 6 | tuner | `0x280dfaf8` | `0x280dfc6c` | `0x2818f73c` | `0x280dfe74` |
| 7 | Global EQ | `0x280c2b04` | `0x280c2b38` | `0x28188710` | `0x280c2c0c` |

Every layer has the paint `0x28090090`:

| Layer | Screen | Handler | Data | Node variable | Init |
|---|---|---|---|---|---|
| 1 | block inspector | `0x280b1740` | `0x28185254` | `0x28185300` | `0x280b1858` |
| 2 | Menu | `0x280c7994` | `0x28188e54` | `0x28188e78` | `0x280c7a78` |
| 3 | save inspector | `0x280cf364` | `0x2818a330` | `0x2818a37c` | `0x280cf3e0` |
| 4 | Global Settings page | `0x280c3d24` | `0x281887fc` | `0x28188848` | `0x280c3da0` |
| 5 | setlist inspector | `0x280d09e8` | `0x2818ac1c` | `0x2818ad80` | `0x280d0adc` |
| 6 | Command Center inspector | `0x280a0abc` | `0x2818034c` | `0x28180394` | `0x280a0b60` |
| 7 | tuner inspector | `0x280dea60` | `0x2818f6c8` | `0x2818f738` | `0x280debe0` |
| 8 | Global EQ inspector | `0x280c2a14` | `0x281886bc` | `0x2818870c` | `0x280c2aa0` |
| 9 | confirmation panel | `0x280d8894` | `0x28180674` | `0x281806cc` | `0x280d8c50` |
| 10 | tempo | `0x280ddf4c` | `0x2818f644` | `0x2818f6a4` | `0x280de17c` |
| 11 | Controller Assign | `0x280a6d6c` | `0x281806d0` | `0x28180748` | `0x280a6e5c` |
| 12 | Bypass Assign | `0x2809f570` | `0x281802c0` | `0x28180308` | `0x2809f630` |

- **Popups.** Opening layer 2 or 10 leaves the nav switch's "previous layer" alone (every other layer overwrites
  it), so the Menu and the tempo screen act as popups over the layer that was up.
- **Overlays** (no paint; they drive the footswitch strips and rings): 0 performance view, handler `0x280b90d0`,
  data `0x281854a0`, node `0x281855b8`, key listener "perfV-sw"; 1 block picker, `0x280bc2f8` / `0x28185344` /
  `0x28185430` [inferred from its strings: Input .. Mixer names, "MORE...", "HOLD TO SAVE+EXIT"]; 2 parameter edit,
  `0x280bb4cc` / `0x28185434` / `0x28185498`. The nav switch also reads an overlay 3 node variable `0x2818a328` that
  nothing registers [inferred: no store to it found].

### Menu (layer 2)

[verified offline, emulated] Title "Menu" with icon `0x1bb`, a one-page bar, and knob icons on knobs 1, 2, 3, 5 and
6 (`0x121`, `0x123`, `0x122`, `0x125`, `0x126`). The key listener `0x280c7928` acts on knob presses: 1 Bypass Assign
(home + layer 12), 2 Controller Assign (home + layer 11), 3 Command Center (view 2 + layer 6), 5 Global EQ (view 7 +
layer 8), 6 Global Settings (view 3 + layer 4). **Knob 4 is free**: the handler's icon loop skips it and the key
listener has no case for it. Data `0x28188e54`: `+4` shown, `+8` key listener.

### Block inspector (layer 1)

[verified offline unless tagged] Data `0x28185254`, `0xac` bytes, zeroed by `0x280b1858`. On show the handler adds
its listeners, refreshes the browser availability and builds the panel; on hide it removes them.

- **Data.** `+4` encoder listener (`0x280ae6d8`), `+0x20` key listener (`0x280afffc`), `+0x3c` tick (`0x280ae688`),
  `+0x58` core-change callback `0x280aeda0`, `+0x5c` setting-change callback `0x280aed2c`; `+0x60` mode, `+0x61`
  Action-panel page, `+0x62` page, `+0x63` page count, `+0x64` last page sent to the editor (event `0x411c`);
  `+0x68` / `+0x6c` the copied block's bypass controller and snapshot bypass, `+0x70` / `+0x78` copied Guitar In-Z /
  Pad; `+0x80 + k` knob k pressed, `+0x88 + k` turn counts while pressed; `+0x90` BYPASS held, `+0x92` ACTION held,
  `+0x93` / `+0x94` page keys held; `+0x9c` ticks the knobs stay hidden (20 after a model change); `+0xa0` the mode-3
  timeout; `+0xa4` reshow flag; `+0xa6` footswitch, `+0xa7` 0 Replace / 1 Merge, `+0xa8` 0 Latching / 1 Momentary.
- **Build.** `0x280ab950(view, mode)` sets the mode (mode 3 arms a 300-tick, 3 s timeout); `0x280adca8(view, full)`
  builds for the mode; `0x280ad17c` refreshes one knob; `0x280abe2c` builds the title.
- **Mode 0, parameters.** Pages of six; the count covers the parameters of both halves of a dual block.
  - Title 1: the category name (or Input, Output, Split, Merge), font 1, category colour (the bypassed colour when
    off), icon A the category picture. Title 2: the model name (or favourite name, split type, Mixer, None), white,
    `808080` when bypassed. Icon B after title 1 marks Amp+Cab, IR Dual A / B and category `0xb`; icons B / C after
    title 2 mark stereo and the legacy cab variants. Title 2 is shortened with "..." to fit 789 px.
  - Knob k shows parameter page x 6 + k: the value text from the core (`0x2814a834`, see
    [helixcore.md](helixcore.md)) in the category colour, in [brackets] when a controller owns it (`0x280a80fc`),
    min / max markers on the bar for non-snapshot controllers, the name in white.
  - Knob actions: turn = step the parameter (`0x280ab060` -> `core_adjustParam`, with detent); press and release =
    back to the default (`0x2814aca8`), or for parameters with an alternate form (info flag `+0x2b`) `0x2814a3dc`
    [inferred: switches between ms and note sync]; **press and turn** (after 3 counts) = assign the parameter to
    Snapshots (`0x280a8d68` / `0x280a83dc`, source 19), then step; **hold** = Controller Assign (layer 11, the
    parameter index in its data `+0x42`); BYPASS held + knob press = remove the parameter's controller
    (`0x280a8cd4` / `0x280a9454`).
  - Keys 6 / 7 turn pages; at the first / last page they move to the other half of a dual block [inferred:
    `0x280afcd0` / `0x280afde4` not re-read]. The joystick wheel changes the model (`0x28091f38`), depending on
    setting 104. ACTION released on home opens mode 1 [inferred: the view test `0x2809290c`], in the browser's
    favourites mode 5. Home released while ACTION is held opens the confirmation panel, kind 5 or 6 by setting 128
    Preset Spillover [inferred: what the chord is for].
- **Input and Output blocks.** [inferred: builders `0x280ad910` / `0x280ad634` not read in full] Input page 0 puts
  Guitar In-Z (setting 30) and Guitar Pad (134) on knobs 5 and 6 for guitar sources; pages 1..3 hold Variax settings
  from tables chosen by setting 33. Output pages 1..4 hold Floor settings from `0xfa` on.
- **Mode 1, Action panel** (`0x280acb44`, 2 pages, icons on the knobs). Page 1: knob 1 Copy block, 2 Paste (greyed
  or refused with "DSP Full!" when the DSP or slot rules fail), 3 Clear block, 4 Clear all blocks (mode 2), 5 turn =
  Snapshot Bypass on / off, 6 Save favourite (browser + mode 4). Page 2: knob 1 restore model defaults, 2 save model
  defaults. The title shows the move hint and the joystick moves the block.
- **Mode 2** "Clear all blocks?": knob 1 cancel (icon `0x15a`), knob 6 confirm (icon `0x13a`).
- **Mode 3, footswitch bypass assign**: entered by holding a footswitch in the performance overlay (`0x280b7fd8` ->
  `0x280ab970`). Knob 3 Replace / Merge, knob 4 Latching / Momentary, knob 5 custom label (save view + layer 3),
  knob 6 assign, knob 1 cancel; greyed when the block already is the target; closes itself after 3 s without input.
- **Mode 4, save favourite**: knob 5 replace the selected one, 6 save new, 1 cancel. **Mode 5, favourite edit**
  (from the browser): knob 1 delete, 2 clear all favourites (confirmation kind 4), 3 turn = move it, 4 rename.
- **The IR / NAM slot.** The slot is parameter 0 (and 6 for slot B of IR Dual). Its knob shows the core's value
  text like any other parameter; **the IR's name goes in title 2**: Single shows its slot, Dual shows slot A on
  page 0, slot B on page 1 and both after that; an unused slot reads `<EMPTY>`. A change of the slot parameter
  rebuilds the title (`0x280ad37c..0x280ad3a8`). The category-15 tests are at `0x280ac164` (title build) and
  `0x280ad37c` (knob change); the name branches are `0x280ac3e6` / `0x280ac400` (Dual) and `0x280ac918` /
  `0x280ac932` (Single). A NAM block in another category takes none of these paths until it is added to them.

### Bypass Assign (layer 12)

[verified offline] Data `0x281802c0`, `0x48` bytes: `+4` encoder listener `0x2809f070`, `+0x20` key listener
`0x2809ed38`, `+0x3c` learn callback `0x2809ecc4`, `+0x40` mode (0 main, 1 Action, 2 clear-all confirm), `+0x41`
page, `+0x45` ACTION armed. Build `0x2809e49c(data, full)`. On show it sets inspector mode 0 and the stock layout.

- **Main**: knob 1 Switch (None, the 12 footswitches, the EXP toe switch, EXP pedals 1..3, Variax volume and tone;
  table `0x2809f718`); knob 2 Type Latching / Momentary for a footswitch, or Position (%) for a pedal; knob 3 Wait
  (ms) and knob 5 Behavior (Toggle, Heel Down, Toe Down; `0x2809f70c`) for a pedal; knob 4 MIDI In CC or Off (not for
  the looper). Knob 5's icon (`0x146`) opens the custom label (save view + layer 3); knob 6 (`0x136` / `0x137`)
  starts learn: the next switch, pedal, Variax knob or MIDI CC is taken [inferred for the callback's details].
  Input, Output, Merge and empty blocks are greyed.
- **ACTION** toggles mode 1: knob 1 clears this block's assignment, knob 2 asks to clear all (mode 2: knob 1
  cancel, knob 6 clear all).

### Confirmation panel (layer 9) and other inspectors

- **Layer 9** [verified offline]: the kind byte `+0x1c` (`0x280d870c`) picks the question: 0 copy a snapshot, 1 swap
  two snapshots, 2 swap two footswitches' assignments, 3 swap the up and down footswitches, 4 clear all favourites,
  5 remove path 2 to allow preset spillover, 6 the preset must be reloaded. Knob 1 cancels, knob 6 confirms (key
  listener `0x280d8594`); it times out after 4 s (tick `0x280d854c`) [inferred: tick not read in full].
- [inferred: knob contents not read] Controller Assign (layer 11, build `0x280a5ee4`) has Bypass Assign's three-mode
  shape with "Clear all controllers?"; the Command Center inspector asks to clear all its assignments
  (`0x280a070c`); the save inspector (builder `0x280cec00`) handles custom labels and snapshot-name removal; the
  tuner inspector has Reference and Offsets pages.

### Footswitch parameter edit (overlay 2)

[verified offline] Data `0x28185434`: `+0x58` last pedal value, `+0x5c` selected switch (0..5), `+0x5d` page (kept
equal to the inspector's), `+0x5e` page count, `+0x60` shown. On show (`0x280bb4cc`) it adds a key listener
`0x280bb1e4`, an EXP-pedal listener (class 6) `0x280b92a8` and an auto-repeat tick `0x280b9bb4`.

- **Switches.** FS1..FS6 are the page's six parameters: strip title = name, line 0 = value, line 1 = a bar 20 + 88 x
  value px (`0x280b9c80`); the selected one has its ring lit in the category colour and its value copied to the EXP
  strip. Pressing FS1..6 selects; holding toggles the alternate form (`0x2814a3dc`). FS7 BACK (to overlay 1), FS8 /
  FS9 page (or the other half of a dual block at the ends), FS10 VALUE- and FS11 VALUE+ (`0x280b986c`, no detent;
  holding repeats), FS12 EXIT (back to overlay 0); holding FS12 ("HOLD TO SAVE+EXIT") saves the preset and exits.
- **Knobs and pedal.** The overlay adds no knob listener of its own; it copies its page into the block inspector's
  page byte (`+0x62`), so the panel knobs, handled by the block inspector, work on the same six parameters
  [inferred: that layer 1 is up underneath]. The EXP pedal sweeps the selected parameter (or setting, for I/O
  blocks).

## Hook points

- **Knob value text in the block inspector.** [verified offline] Two calls to `0x280cde30` in `0x280ad17c`:
  `0x280ad36c` (bracketed text, r1 = sp+0x60) and `0x280ad4c8` (plain text, r1 = r7 = sp+0x4c;
  keep replacement text to 16 characters). At both, r0 = knob, r5 = the block descriptor (`+0xc` category, `+0xd`
  subcategory), `[sp+0xa4]` = parameter index; get the block id with `0x281043e8` (r8 is reused on the bracket
  path). Change the string, then make the call. Both sites run on full builds and on every core parameter
  notification (kind 6 sub `0x14` -> `0x280aeda0` -> `0x280ad17c`). For a NAM slot name, test the category and
  parameter index here as the IR test at `0x280ad37c` does.
- **Title text.** [verified offline] Title 2 is set at `0x280ac1b4` (call to `0x280cd30c`, r0 = sb = the name;
  keep names to 63 characters), title 1 at `0x280ac17a`; IR names at the sites in the block inspector
  section.
- **Extra drawing on a layer screen.** [verified offline] Wrap the shared layer paint `0x28090090` through the node's
  paint pointer, as for views (see [ui.md](ui.md)), or use the panel setters. A free knob column takes
  `0x280cde7c(k, 1)`, `0x280cde30`, `0x280cd804` and `0x280cd8c4`. Short messages: `0x280cd194(text, ms)`. Title
  meter: `0x280cda90` + `0x280cd984`. Hold the GUI mutex while touching widgets.
- **A new Menu entry.** [verified offline] Knob 4: in `0x280c7994`'s icon loop (which skips index 3) add
  `0x280ccea4(3, picture)` and `0x280cdf3c(3, 1)`, and add a case for key `0xf` (knob 4 press) in `0x280c7928`.
- **A new editing screen.** [inferred] A new layer (the pool has 9 free) with the shared paint, driven through the
  panel setters, is simpler than a new block-inspector mode. The nav calls take only layers 1..12, so show and
  hide it with the layer state call (`0x2808a8b4`), and add your listeners on show and remove them on hide.

## Open questions

1. What the unit shows: value above the name, an empty Menu knob 4, the IR name in the title and the slot knob's
   value text. One look at the block inspector on an IR block and at the Menu.
2. The Input and Output block knob maps (`0x280ad910` / `0x280ad634`). A static read.
3. Controller Assign's knob contents (`0x280a5ee4`) and the save, setlist, Command Center and tuner inspector knob
   maps. Static reads.
4. Overlay 1 (block picker) in full, and whether anything ever uses the overlay 3 node `0x2818a328`. A static read
   of `0x280bc2f8` and a search for stores to `0x2818a328`.
5. The panel tick body `0x280cc74c` and who uses the long title takeover `0x280cced8`. A static read.
6. What the title meter's range values 18 / 30 / 42 / 90 are (dB is likely). A read of `0x2814e0f8`.
7. What the ACTION + Home chord in the block inspector is for. A live try with ACTION held on the home screen.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2808a8b4` | layer_setState | H | (node, bit, on): layer pool 0x281737d0..+0x210 |
| `0x2808f724` | app_applyNav | H | view/layer/overlay switching from request mask 0x2818f830 |
| `0x28090090` | layer_commonPaint | H | shared layer paint: draws the 6-knob parameter panel (0x280cc764) unless 0x28114aa0(); extra labels when the save view is up |
| `0x280933bc` | app_init2 | M | bl 0x28104274 (b.w presetMgmt_init 0x28106000) at 0x280934cc confirmed |
| `0x2809e49c` | bypassAssign_build | H | (data, full) mode 0 knobs Switch/Type or Position/Wait/MIDI In/Behavior, icons 0x146, 0x136/0x137; mode 1 icons 0x116/0x117, 0x10d/0x10e; mode 2 confirm |
| `0x2809ecc4` | bypassAssign_onLearn | M | data +0x3c callback (learn result); not read in full |
| `0x2809ed38` | bypassAssign_onKey | H | ACTION toggles mode 1; knob 1 clear / cancel; knob 2 -> clear-all confirm; knob 5 custom label; knob 6 learn or clear all |
| `0x2809f070` | bypassAssign_onKnob | H | knob 1 source, knob 2 type/position, knob 3 wait, knob 4 MIDI CC, knob 5 behaviour |
| `0x2809f570` | bypassAssign_layerHandler | H | layer 12 handler (b 0x2809f574): show sets mode 0, inspector mode 0, resets the panel layout, builds; hide stops learn |
| `0x2809f630` | bypassAssign_init | H | zeroes 0x48 B, +0x3c = 0x2809ecc4, +0x42 = 1 |
| `0x2809f70c` | tbl_bypassBehaviour | H | u32\[3\] Toggle, Heel Down, Toe Down |
| `0x2809f718` | tbl_bypassSourceNames | H | u32\[19\] None, FS1..FS12, EXP Toe, EXP Pedal 1-3, Variax Vol, Variax Tone |
| `0x280a0abc` | ccInsp_layerHandler | H | layer 6: encoder 0x2809fea4, keys 0x280a07b4, builders 0x280a09f8 / 0x280a070c |
| `0x280a5ee4` | ctrlAssign_build | M | layer 11 panel: modes main / Action (icons 0x11e/0x11f, 0x113/0x114) / "Clear all controllers?"; knob contents not read |
| `0x280a6d6c` | ctrlAssign_layerHandler | H | layer 11 handler: listeners 0x280a6c84 (encoder) / 0x280a6520 (keys), learn callback 0x280a64f0, builds via 0x280a5ca0 / 0x280a5ee4 |
| `0x280a80fc` | ctrl_findParam | H | (model, block, half, -, param, flag, &idx) -> entry ptr of a kind-0 assignment or 0; 0x280a8184 same for setting id, 0x280a81e8 / 0x280a8254 for bypass (non-MIDI / MIDI) |
| `0x280a83dc` | ctrl_assignSetting | H | (model, src, cc#, target, settingId u16) assign/replace a global-setting entry (kind 1); src 0 = unassign |
| `0x280a8d68` | ctrl_assignParam | H | (model, src, cc#, block, sel, param, flag u8, half) assign/replace a block-parameter entry (kind 0); min/max seeded from the param limits (0x2814a834); errors with "Too ... |
| `0x280ab060` | editInsp_knobTurned | H | (view, knob, delta, accel) -> 0x2814b134 for block params |
| `0x280ab4ac` | editInsp_showSetting | H | (view, k, settingId, withName) shows a global setting on knob k: value text on the value label (trimmed to 130 px), long label on the name label; greys per I/O rules |
| `0x280ab950` | editInsp_setMode | H | (view, mode) +0x60 = mode, redraws the home title; mode 3 arms a 300-tick timeout |
| `0x280ab970` | editInsp_prepareFsAssign | H | (view, fs) +0xa6 fs, +0xa7 Replace(0)/Merge(1), +0xa8 Latching/Momentary from the fs model; called from the performance overlay (0x280b7fd8) |
| `0x280abe2c` | editInsp_buildTitle | H | (desc, typeInfo) title 1 category name/colour, icon A, title 2 model/favourite/split/IR name (trimmed to 789 px), icons B/C; learn / assign texts |
| `0x280ac17a` | hook_titleCategoryName | H | BL 0x280cd274 (title 1) with the category name |
| `0x280ac1b4` | hook_titleModelName | H | BL 0x280cd30c (title 2) with r0 = sb = model / IR name buffer (64 B) |
| `0x280acb44` | editInsp_buildActionPanel | H | mode 1: 2 pages; knobs Copy, Paste, Clear, Clear all, Snapshot Bypass (On/Off value), Favourite; page 2 model defaults |
| `0x280ad17c` | editInsp_showParam | H | (view, k, paramIndex, desc, withName): value text (brackets when a controller owns it), bar, markers, colours, name; rebuilds the title for IR slot params |
| `0x280ad36c` | hook_knobValueBracketed | H | BL 0x280cde30 with r0 = knob, r1 = bracketed value text (sp+0x60), r5 = desc, \[sp+0xa4\] = param index |
| `0x280ad4c8` | hook_knobValuePlain | H | BL 0x280cde30 with r0 = knob, r1 = value text (r7 = sp+0x4c, 17 B), r5 = desc, \[sp+0xa4\] = param index |
| `0x280ad634` | editInsp_buildOutput | M | output-block panel (HelixCoreExtensions_28148548 true); settings from tables by page; not read in full |
| `0x280ad910` | editInsp_buildInput | M | input-block panel (HelixCoreExtensions_28148528 true); sets the input meter; not read in full |
| `0x280adca8` | editInsp_build | H | (view, full) switch on mode 0..5; mode 0: pages, title, 6 knobs, title meter by HelixCoreMetering_2814e0f8; ends with a layer redraw |
| `0x280ae688` | editInsp_onTick | H | +0x9c countdown -> rebuild; +0xa0 countdown -> leave mode 3 |
| `0x280ae6d8` | editInsp_onKnob | H | mode 0: turn (press+turn after 3 counts = snapshot-assign step); mode 1 knob 5 snapshot bypass; mode 3 knobs 3/4; mode 5 knob 3 reorder favourite; code 7 joystick model ... |
| `0x280aed2c` | editInsp_onSettingChange | H | Variax setting change on input page 1 -> 0x280ab4ac |
| `0x280aeda0` | editInsp_onCoreChange | H | core/preset notifications: preset load, block/model changes (page 0, knobs hidden 20 ticks), kind 6 param change -> 0x280ad17c for that knob, kind 9 setting -> 0x280ab4ac |
| `0x280afcd0` | editInsp_pageLeft | H | release of key 6 in the inspector: page +0x62 - 1 (or other block at page 0); with 7 held: chord |
| `0x280afde4` | editInsp_pageRight | H | release of key 7: page + 1 while < pageCount-1 (+0x63) |
| `0x280afffc` | editInsp_onKey | H | class 1: hold 12..17 Controller Assign; release 12..17 reset/toggle, with BYPASS held remove the controller; ACTION modes; mode 1..5 knob-press actions; 6/7 pages; Home ... |
| `0x280b1740` | editInsp_layerHandler | H | layer 1 handler (b 0x280b1744): show registers encoder/key/tick listeners, refreshes the browser availability, builds the panel; hide removes them |
| `0x280b1858` | editInsp_init | H | zeroes the 0xac-byte data, +0x58 = 0x280aeda0, +0x5c = 0x280aed2c |
| `0x280b7fd8` | fsPerf_onKey | H | 'perfV-sw' class-1 listener (ctx 0x281854a0): press (value 1) of code 0x20+k (k<12) sets pressed\[k\] (view+0x6b+k) and calls 0x280b7a04(view, k) once; release (value 2) ... |
| `0x280b90d0` | perfView_overlayHandler | H | overlay 0 (data 0x281854a0, 0x118 B): footswitch performance view; key listener "perfV-sw" |
| `0x280b92a8` | fsPedalEdit_onPedal | H | class 6: the EXP pedal sets the selected parameter (or setting for I/O blocks) |
| `0x280b986c` | fsPedalEdit_step | H | (data, dir) steps the selected parameter via core_adjustParam (no detent) or a setting |
| `0x280b9c80` | fsPedalEdit_showParam | H | (data, fs) strip title = name, line 0 = value, line 1 bar 20 + 88*value px; selected: EXP strip 12 = value, ring lit in category colour |
| `0x280bb1e4` | fsPedalEdit_onKey | H | FS1-6 select parameter (hold: alternate form), FS7 back to overlay 1, FS8/9 page, FS10/11 value -/+ (hold repeats), FS12 exit, hold FS12 save + exit |
| `0x280bb4cc` | fsPedalEdit_overlayHandler | H | overlay 2 show: listeners keys 0x280bb1e4, EXP 0x280b92a8, tick 0x280b9bb4; strips 6..11 BACK, page, page, VALUE-, VALUE+, EXIT; rings off; hide restores |
| `0x280bc2f8` | fsBlockPick_overlayHandler | M | overlay 1 (data 0x28185344): footswitch block picker (Input/Split/Output/Mixer names, MORE..., HOLD TO SAVE+EXIT); not read |
| `0x280c2a14` | globalEQInsp_handler | H | layer 8 show/hide: registers encoder (0x280c235c) and button (0x280c27b8) listeners, sets up panel, reads on/off |
| `0x280c2aa0` | globalEQInsp_init | H | clears the 0x50 B inspector struct and sets its change callback 0x280c2608 |
| `0x280c2b04` | globalEQView_paint | H | repaints only the on-icon |
| `0x280c2c0c` | globalEQView_init | H | view 2: static image 0x1b0, "Global EQ" title, on-icon 0x1af at (0x307,0xf) |
| `0x280c3d24` | globalSettings_pageLayerHandler | H | layer 4 (data 0x281887fc) |
| `0x280c40b0` | globalSettings_menuPaint | H | view 3 paint |
| `0x280c4130` | globalSettings_menuHandler | H | view 3 handler (data 0x2818884c) |
| `0x280c7928` | menu_onKey | H | knob press 1 Bypass Assign, 2 Controller Assign, 3 Command Center, 5 Global EQ, 6 Global Settings |
| `0x280c7994` | menu_layerHandler | H | layer 2 (Menu): title "Menu", icon 0x1bb, knob icons 0x121 0x123 0x122 - 0x125 0x126, knob 4 hidden |
| `0x280c7a78` | menu_init | H | zeroes 0x24 B at 0x28188e54 |
| `0x280cc6bc` | panel_endMessageNow | H | clears the message ticks, shows titles 1/2 and icon A (B/C if their flags 0x281b9564/5), hides title 3 and the message icon, re-shows the layer, asks for a layer redraw |
| `0x280cc74c` | panel_onTick | M | class-3 listener of the panel (node 0x281b97c0): counts the message ticks 0x281b97dc down and calls 0x280cc6bc at zero; body not read in full |
| `0x280cc764` | panel_paint | H | paints the panel: knob icons, title icons, page bar, titles, names, values, bars, title meter; only dirty+visible widgets |
| `0x280ccba4` | panel_invalidateAll | H | marks every panel widget dirty |
| `0x280ccc68` | panel_hideAll | H | hides the three meter bars, the meter picture, title icons, all knob labels, bars and knob icons |
| `0x280ccd54` | panel_titleIcon_setVisible | H | (on) icon A 0x281b899c at (25,359) anchor 1; ignored while a message is up |
| `0x280ccd78` | panel_titleIcon_setImage | H | (picture) icon A; ignored while a message is up |
| `0x280ccd9c` | panel_titleIconB_setImage | H | (picture) icon B 0x281b89c0 |
| `0x280ccda8` | panel_titleIconB_afterTitle1 | H | moves icon B 11 px after the end of title 1 |
| `0x280ccde0` | panel_titleIconB_afterTitle2 | H | moves icon B 11 px after the end of title 2 |
| `0x280cce18` | panel_titleIconB_setVisible | H | (on); ignored while a message is up |
| `0x280cce3c` | panel_titleIconC_setImage | H | (picture) icon C 0x281b89e4 |
| `0x280cce48` | panel_titleIconC_setVisible | H | (on); ignored while a message is up |
| `0x280cce6c` | panel_titleIconC_afterTitle2 | H | moves icon C 11 px after title 2 |
| `0x280ccea4` | panel_knobIcon_setImage | H | (k, picture) icon 0x281b8e28+0x24k at (65+134k, 395) anchor 1 |
| `0x280cceb8` | panel_isMessageUp | H | true while 0x281b8913 or the message ticks 0x281b97dc are set |
| `0x280cced8` | panel_showTitleMessage | M | (text) saves the title widgets, shows text in title 1 at (50,359) font 3, sets 0x281b8913; no direct caller found |
| `0x280cd09c` | panel_restoreTitle | H | undoes 0x280cced8: restores the saved title widgets and icons, clears 0x281b8913 |
| `0x280cd194` | panel_flashMessage | H | (text, ms): hides titles 1/2 and icons, shows text in title 3 with icon 0x281b8a08, message ticks = ms/10 + 1 |
| `0x280cd240` | panel_endMessage | H | if a message is up, restores the title (also via 0x280cc6bc) and re-shows the layer |
| `0x280cd250` | panel_title1_setVisible | H | (on) title 1 label 0x281b8acc at (50,359) |
| `0x280cd274` | panel_title1_setText | H | (str) max 64 |
| `0x280cd290` | panel_title1_setColor | H | (rgb24) |
| `0x280cd2a8` | panel_title1_setFont | H | (font 0..4) |
| `0x280cd2e8` | panel_title2_setVisible | H | (on) title 2 label 0x281b8afc |
| `0x280cd30c` | panel_title2_setText | H | (str) max 64 |
| `0x280cd328` | panel_title2_setColor | H | (rgb24) |
| `0x280cd34c` | panel_title2_afterTitle1 | H | title 2 x = end of title 1 + 11, or (50,359) when title 1 is hidden |
| `0x280cd398` | panel_title2_place | H | after icon B when its flag is set, else as 0x280cd34c |
| `0x280cd420` | pageBar_setLineColor | H | (rgb24) grey line rect 0x281b8914 (0,350) 800x1 |
| `0x280cd42c` | pageBar_setLineVisible | H | (on) |
| `0x280cd438` | pageBar_setMarkColor | H | (rgb24) page mark rect 0x281b8930, 2 px high |
| `0x280cd444` | pageBar_setMarkVisible | H | (on) |
| `0x280cd450` | panel_resetLayout | H | re-applies every stock position, font, colour and anchor of the panel (used by layers 11, 12 and GS) |
| `0x280cd804` | knobName_setText | H | (k, str): name label 0x281b8b5c+0x30k at (65+134k,457) anchor 4; font 0 if str has '\n', else font 3 |
| `0x280cd88c` | knobName_setColor | H | (k, rgb24) |
| `0x280cd8a8` | knobName_setFont | H | (k, font) |
| `0x280cd8c4` | knobBar_setValue | H | (k, float 0..1 in r1) bar 0x281b9200+0x5c k |
| `0x280cd8dc` | knobBar_setMinMarker | H | (k, float) slider +0x34, clamped 0..1 |
| `0x280cd8f4` | knobBar_setMaxMarker | H | (k, float) slider +0x38, clamped 0..1 |
| `0x280cd90c` | knobBar_setMarkers | H | (k, on) slider marker flag |
| `0x280cd924` | knobBar_setColors | H | (k, rgb24) fill and track |
| `0x280cd93c` | knobBar_setThumbColor | H | (k, rgb24) |
| `0x280cd954` | knobBar_setFillColor | H | (k, rgb24) slider +0xc |
| `0x280cd96c` | knobBar_setTrackColor | H | (k, rgb24) slider +0x10 |
| `0x280cd984` | titleMeter_setValue | H | (i 0..2, float) meter bar 0x281b9630+0x5c i |
| `0x280cd99c` | titleMeter_setStyle | H | (style) colours: 3 red 660000/ff0000, 1-2 yellow ead82f/64590e, 6 grey 808080/3c3c3c, else green 1b661a/43ff40 |
| `0x280cda90` | titleMeter_setMode | H | (mode 0..6, range) thunk of 0x280cda96: 0 off, 1 one bar, 2 two bars, 4-6 three bars at x 668 w 252 with scale picture 0x20f..0x212 |
| `0x280cde30` | knobValue_setText | H | (k, str): value label 0x281b8ff0+0x30k at (65+134k,398) anchor 1, font 0 |
| `0x280cde4c` | knobValue_setColor | H | (k, rgb24) the block inspector uses the category colour |
| `0x280cde64` | knobValue_setFont | H | (k, font) |
| `0x280cde7c` | knob_setVisible | H | (k, on) value label, bar and name label |
| `0x280cdeec` | knob_setBarValueVisible | H | (k, on) bar and value label only |
| `0x280cdf3c` | knobIcon_setVisible | H | (k, on) |
| `0x280cdf6c` | pageBar_setCount | H | (n) stores n at 0x281b97bc; mark width 800/n (800 when n < 2) |
| `0x280cdfc4` | pageBar_setIndex | H | (i) mark x = i * width; full width when count < 2 or i >= count |
| `0x280ce02c` | panel_resetStyle | H | re-applies colours/fonts of the page bar, titles, names, bars and values, hides knob icons |
| `0x280ce260` | panel_init | H | app init: builds all panel widgets (positions in findings.txt part 2), registers the tick listener 0x281b97c0 |
| `0x280cec00` | saveRename_paint | M | Save/Rename dialog: New Preset, Remove custom snapshot name / footswitch label prompts |
| `0x280cf364` | saveInsp_layerHandler | H | layer 3: encoder 0x280ceea4, keys 0x280cf024, builder 0x280cec00 (custom label / snapshot name removal prompts) |
| `0x280d09e8` | setlistInsp_layerHandler | H | layer 5: listeners "slinsV-enc" 0x280d02ac and "slinsV-sw" 0x280d0824, title icon 0x1aa, builder 0x280d05e4 |
| `0x280d0adc` | midiReadout_init | M | builds the CC32 / PC / CC69 readout labels |
| `0x280d854c` | confirm_onTick | M | layer 9 tick (timeout +0x10 = 400 ticks set on show); not read in full |
| `0x280d8594` | confirm_onKey | H | layer 9 keys: knob 1 cancel, knob 6 performs kind +0x1c (copy/swap snapshots, swap footswitches, clear favourites, spillover / path 2) |
| `0x280d870c` | confirm_setKind | H | (data, kind) +0x1c |
| `0x280d8894` | sfConfirm_handler | M | layer 9 handler (data 0x28180674): confirm panel for "Copy Snapshot" / "Swap all assignments on footswitches"; performs 0x280d9570 / 0x280d9680 / 0x280bcb90 |
| `0x280dea60` | tunerInsp_layerHandler | H | layer 7: encoder 0x280de9d0, keys 0x280de930, title "Tuner" grey 808080, icon 0x203, 2 pages; pushes tuner settings to the core on show |
| `0x281043e8` | core_selectedBlock | H | (&half) -> block id (thunk 0x28105668) |
| `0x2814a3dc` | core_toggleTempoSync | H | (handle, position, paramRef): core lock, 0x2814a238, core_notifyParamChanged; caller fsPedalEditView_280bb1e4 |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit ... |
| `0x2814aca8` | core_resetParamToDefault | H | (handle, position, paramRef): core lock, 0x2814aa58, core_notifyParamChanged; no static callers (pointer or unused) |
| `0x281802c0` | g_bypassAssignInsp | H | layer 12 data 0x48 B: +0x40 mode, +0x41 page, +0x45 ACTION armed |
| `0x28185254` | g_editInsp | H | block inspector data 0xac B (layout in findings.txt part 3) |
| `0x28185434` | g_fsPedalEdit | H | overlay 2 data: +0x58 last pedal value, +0x5c selected FS, +0x5d page, +0x5e page count, +0x60 shown |
| `0x281854a0` | g_fsPerformView | M | footswitch overlay 0 data (0x118 B, app_28092844): +0x1c listener (class 3 tick, handler 0x280b6e60), +0x38 notice handler 0x280b712c, +0x40 footswitch mode, +0x41 EXP ... |
| `0x28188e54` | g_menuLayer | H | layer 2 data: +4 shown, +8 key listener |
| `0x28188e78` | g_menuLayerNode | H | layer 2 node variable (nav switch 0x2808f724 case 2) |
| `0x2818a328` | g_overlay3Node | M | overlay 3 node variable read by 0x2808f724; no registration stores it |
| `0x281b8912` | g_panelTitleTaken | H | u8: title owned by 0x280cced8; the title setters ignore calls while set |
| `0x281b8914` | g_pageBarLine | H | rect (0,350) 800x1 grey |
| `0x281b8930` | g_pageBarMark | H | rect y 350, 2 px, white, width 800/pages |
| `0x281b899c` | g_panelTitleIconA | H | image (25,359) anchor 1 |
| `0x281b8acc` | g_panelTitle1 | H | label (50,359) font 3 white; labels 0x281b8afc title 2, 0x281b8b2c message title |
| `0x281b8b5c` | g_panelKnobNames | H | 6 labels x 0x30 at (65+134k, 457) anchor 4 font 3 white |
| `0x281b8de4` | g_panelTopCover | H | rect (0,0) 800x240 black, painted once at the first layer paint |
| `0x281b8e28` | g_panelKnobIcons | H | 6 images x 0x24 at (65+134k, 395) anchor 1, default picture 0x15a, hidden |
| `0x281b8ff0` | g_panelKnobValues | H | 6 labels x 0x30 at (65+134k, 398) anchor 1 font 0 979797 |
| `0x281b9200` | g_panelKnobBars | H | 6 sliders x 0x5c at (65+134k, 425) anchor 1 118x4 |
| `0x281b9518` | g_panelMeterScale | H | image (664,355) anchor 1, pictures 0x20f..0x212 |
| `0x281b9630` | g_panelMeterBars | H | 3 sliders x 0x5c at x 672 anchor 1, y 368/373/378, 250x2 |
| `0x281b97dc` | g_panelMessageTicks | H | u32 ticks left of a 0x280cd194 message |
