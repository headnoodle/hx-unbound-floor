# Editing screens

This note is for feature authors who want to change or add to the Floor's editing screens: the 6-knob parameter
panel at the bottom of every layer screen, the map of every view, layer and overlay, the block inspector, Bypass
Assign, Controller Assign, the Menu, the confirmation panel, the save, setlist, Command Center and tuner
inspectors, the footswitch block picker and edit screens, and the places to hook a feature in. It
applies to firmware 3.80.0 only; all addresses are in Entry 0 (the ARM main program, Thumb code: add 1 to call one).
The render task, node lists, navigation calls, widgets and the home grid are in [ui.md](ui.md); the core object
behind the parameters is in [helixcore.md](helixcore.md); footswitch records are in
[footswitches.md](footswitches.md), Controller Assign and Command Center in [controllers.md](controllers.md), text
and fonts in [fonts.md](fonts.md), picture numbers in [pictures.md](pictures.md).

Everything here was read offline except where a claim is tagged [inferred]. The panel layout and the Menu screen
were also **emulated**: the stock panel paint was run on the stock code in an emulator and every widget position,
font and colour below was seen drawn. The UI tick (event class 3) is 10 ms ([ui.md](ui.md)), so N ticks are a
little over N / 100 s.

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
    PK -->|"item switch"| PE
    PK -->|"FS12"| PV
    GS -->|"Preferences knob 6"| CF["confirmation panel, layer 9 popup"]
    BI -->|"ACTION + Home"| CF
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
    `0x280ab4ac` puts the setting's value text on the y 398 label and its long label on the y 457 label; it
    measures at most 17 bytes of the value in font 0 and drops the last character until it fits 130 px.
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
  - **A gain-reduction meter.** [verified offline] The block inspector turns it on for models whose info has a
    gain-reduction meter (`0x2814e0f8`: category type 5 with a count above 0). The core's meter record
    (`core+0x4a7c`, filled by `0x2814e2f0`) finds the model's DSP gain output by name (one GainEvent output, or a
    Low / Mid / High trio for the 3-band compressor, which gives three bars) and keeps its min and max (`+0x4a8c` /
    `+0x4a90`, read by `0x2814e04c`). The inspector maps -min = 18 / 30 / 42 / 90 to range 1..4. In the model
    database those minimums are -18, -30, -42 (compressors) and -90 (gates), all with max 0, so the range is the
    meter's floor.
  - **Bar math** [verified offline]: the inspector's meter notice (`0x280aeda0`, code from `0x280af416`) takes the
    record's value `+0xc`, max `+0x10` and min `+0x14`: fraction = (value - min) / (max - min), capped at 1 and set
    to 0 below 0.025; the bar shows 1 - fraction (one bar per band for the 3-band compressor). So the bar is linear
    in the DSP's value between min and max.
  - The scale pictures `0x20f..0x212` (260 x 13) are linear scales from -18, -30, -42 or -90 up to 0, with no unit
    printed, and the model database gives these outputs no unit. A negative range ending at 0 fits a gain in dB,
    but neither the pictures nor the code name the unit [inferred: dB; open question 4].
  - Input blocks use mode 6, range 4 (the input gate's meter); Output blocks mode 2.
- **Temporary messages.** [verified offline] `0x280cd194(text, ms)` hides titles 1 and 2 and their icons, shows the
  text in the message label with its icon, and sets `0x281b97dc` to ms / 10 + 1 ticks. The panel's tick listener (node
  `0x281b97c0`, handler `0x280cc74c`) decrements it on every 10 ms tick while it is non-zero; at zero it calls
  `0x280cc6bc`, which clears it and puts the title back. The stock code uses it for "DSP Full!" (2 s), the
  model-defaults messages (1 s) and the controller errors. `0x280cd240` ends a message early; `0x280cceb8` tells
  whether one is up. `0x280cced8(text)` / `0x280cd09c` take over and restore the title for longer (flag `0x281b8913`;
  the title setters ignore calls while it is set). The editor session uses them: its begin-session command
  (`0x280ee1ec`, through `0x28091edc`) shows a "transferring data, please wait" message and its end-session command
  restores the title (`0x28091ee0` -> `0x280cd09c`).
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
  data `0x281854a0`, node `0x281855b8`, key listener "perfV-sw"; 1 footswitch block picker, `0x280bc2f8` /
  `0x28185344` / `0x28185430` (below); 2 parameter edit, `0x280bb4cc` / `0x28185434` / `0x28185498`.
- **Overlay 3 means "back".** Nothing registers an overlay 3: `0x2818a328` holds the previous overlay node, which
  the nav switch stores when overlay 0 or 1 replaces a different overlay, and asking for overlay 3 shows it again.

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
    title 2 mark stereo and the legacy cab variants. While the name's width (font 3) plus the widths of the two
    other title widgets is over 789 px, `0x280abe2c` shortens the name by one character and ends it with "...".
  - Knob k shows parameter page x 6 + k: the value text from the core (`0x2814a834`, see
    [helixcore.md](helixcore.md)) in the category colour, in [brackets] when a controller owns it (`0x280a80fc`),
    min / max markers on the bar for non-snapshot controllers, the name in white.
  - Knob actions: turn = step the parameter (`0x280ab060` -> `core_adjustParam`, with detent).
  - Press and release = back to the default: `0x2814aca8`, called from the block inspector's code at
    `0x280b143e`.
  - For parameters with an alternate form (info flag `+0x2b`) the press and release instead calls `0x2814a3dc` (at
    `0x280b0d92`; the footswitch parameter edit overlay calls it at `0x280bb2e2`): `0x2814a238` finds the knob
    parameter's tempo-sync companion (`0x28124218`) and writes the logical NOT of its bool, so the press switches
    the parameter between a time value and note sync. The lookup reads the parameter's "sync" meta value: 1 gives
    the companions TempoSync1 / SyncSelect1, 2 gives TempoSync2 / SyncSelect2 (symbol numbers `0xc3` / `0xa0`
    and `0x22c` / `0x22b` in the model database).
  - **Press and turn** (after 3 counts) = assign the parameter to Snapshots (`0x280a8d68` / `0x280a83dc`, source
    19), then step; **hold** = Controller Assign (layer 11, the parameter index in its data `+0x42`); BYPASS held +
    knob press = remove the parameter's controller (`0x280a8cd4` / `0x280a9454`).
  - Keys 6 / 7 turn pages (`0x280afcd0` / `0x280afde4`); at the first / last page of a dual block they move to the
    other half (not on the input B / output B positions). Releasing one while the other is held, on home, steps the
    block's model (7 next, 6 previous, `0x280925e8`). The joystick wheel changes the model (`0x28091f38`) exactly in
    the cases where the home view does not move the cursor (setting 104, see [ui.md](ui.md)). ACTION released on
    home opens mode 1 (`0x2809290c(0)`), in the browser's favourites list mode 5.
  - **ACTION + Home** switches Preset Spillover: Home released while ACTION is held opens the confirmation panel
    with kind 5 (remove path 2, confirm turns spillover on) when setting 128 is 0, or kind 6 (confirm turns it off
    and reloads the preset) when it is 1.
- **Input block** (`0x280ad910`) [verified offline]. The source byte (`0x28139a24`, path byte `+0x2d`) uses the
  browser's input numbering (0 None, 1 Multi, 2 Guitar, 3 Aux, 4 Variax, 5 Variax Magnetics, 6 Mic, ...).
  - Pages: None 1 with no knobs, Multi 4, Variax 4, every other source 1.
  - Page 0: knobs 1..3 = block parameters 0..2; for Multi and Guitar, knob 4 = Guitar In-Z (setting 30) and knob 5
    = Guitar Pad (setting 134); knob 6 is always hidden. Title meter mode 6, range 4 (the input gate's meter): set
    full while the input's enable flag is clear, metered (`0x2814e554`) while it is set.
  - Pages 1..3 (Multi, Variax): the Variax settings, from a per-preset or a global table chosen by setting 33
    Variax Settings (0 = per preset). Page 1 Variax Settings, Model, Volume Knob, Tone Knob, Lock Control, Tuning;
    page 2 the six string tunings (string 6 first); page 3 the six string levels. Tables of six u16 setting IDs,
    per preset / global: `0x280b1a4c` / `0x280b1a28` (page 1), `0x280b1a64` / `0x280b1a40` (page 2), `0x280b1a58` /
    `0x280b1a34` (page 3).
- **Output block** (`0x280ad634`) [verified offline]. The byte (`0x28139bb0`, path byte `+0x2cd`) uses the
  browser's output numbering (0 None, 1 Multi, 2..4 Path 2A / 2B / 2A+B, 5 1/4", 6 XLR, 7 Send 1/2, 8 Send 3/4,
  9 Digital, 10.. USB).
  - Multi and Digital get 5 pages, every other output 1. Page 0: block parameters 0..1 on knobs 1..2, knobs 3..6
    hidden. Title meter mode 2 (two bars).
  - Pages 1..4 are the L6 Link settings: 1 Powercab (Remote, setting `0xfa`, then mode, voicing, speaker and mic
    choices), 2 the rest of the Powercab settings (mic distance, User IR, cuts, Flat Level, Color), 3 DT amp (DT
    Remote `0x144`, select, channel, topology, power amp, tube config), 4 DT reverb, mix, boost, feedback cap and
    B+ voltage (five knobs; the table's sixth entry is not used). The tables `0x280b1950`, `0x280b19bc`,
    `0x280b1878`, `0x280b18e4` are u16[3][3][6], indexed Remote x 18 + Select x 6 + knob, so the IDs follow the
    current Remote and Select values (Remote 2 gives the global IDs); the Flat Level ID moves with the Powercab mode
    value when it is 1..4. What each setting does is in [peripherals.md](peripherals.md).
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
`0x2809ed38`, `+0x3c` change callback `0x2809ecc4`, `+0x40` mode (0 main, 1 Action, 2 clear-all confirm), `+0x41`
page, `+0x45` ACTION armed. Build `0x2809e49c(data, full)`. On show it sets inspector mode 0 and the stock layout.
The change callback rebuilds on changes of the selected block (5 / `0xa`, 5 / `0x11`) and on selection changes
(3 / `0x13`), and goes back to the block inspector layer on 5 / `0xe` or preset-manager message 1 / 6.

- **Main**: knob 1 Switch (None, the 12 footswitches, the EXP toe switch, EXP pedals 1..3, Variax volume and tone;
  table `0x2809f718`); knob 2 Type Latching / Momentary for a footswitch, or Position (%) for a pedal; knob 3 Wait
  (ms) and knob 5 Behavior (Toggle, Heel Down, Toe Down; `0x2809f70c`) for a pedal; knob 4 MIDI In CC or Off (not
  for the looper). Knob 5's icon (`0x146`) opens the custom label (save view + layer 3); knob 6 (`0x136` / `0x137`)
  starts learn (below). Input, Output, Merge and empty blocks are greyed.
  - **Wait**: the app adds 20 to the entry's counter per 10 ms tick, so a wait of N takes effect after about N / 2
    ms, not N ms ([controllers.md](controllers.md)). The knob's maximum is 1000 ms [verified on a unit: 1000 fired
    after about 500 ms].
  - **MIDI In CC**: the assigned CC bypasses the block for values 0..63 and turns it on for 64..127
    ([controllers.md](controllers.md)).
- **Learn** (knob 6, key `0x11` in `0x2809ed38`) [verified offline]. In mode 0, when not learning and a real block
  is selected (not input A, output A / B or a separate input B), it arms two learns at once: the controller
  model's (`0x280a80cc`: callback `0x2809f038`; `+0x2558` = 1 active, `+0x2559` = 2 meaning Bypass Assign) and
  the footswitch model's (`0x280be60c`: callback `0x2809f054`, `+0x14` = 1). A second knob 6 press, ACTION or a
  selection change (3 / `0x13`) stops both. Whichever control arrives first is taken:
  - a footswitch (performance view `0x280b7a04`): the footswitch model's learn makes it a stomp-mode switch for
    the block (`0x280bfc8c`), or shows one of three refusal messages (too many assignments, and two cases where
    the switch cannot take this block or the looper); a switch in another mode cancels;
  - an expression pedal move (`0x28090144`), a Variax volume or tone knob (`0x280a98e0`, sources 4 / 5) or a MIDI
    CC on the receive channel (`0x280c8720`, source 18): all through `0x280a9110` / `0x280a8730` (bypass
    assignment). CC 0..3, 32 and 49..81 are refused with a "reserved for global functions" message.
  - Controller Assign's learn uses the same controller-model path with `+0x2559` = 0; `0x280a9110` refuses a
    footswitch (sources 6..17) that the footswitch model already owns.
- **ACTION** toggles mode 1: knob 1 clears this block's assignment, knob 2 asks to clear all (mode 2: knob 1
  cancel, knob 6 clear all).

### Confirmation panel (layer 9)

- **Layer 9** [verified offline]: the kind byte `+0x1c` (`0x280d870c`) picks the question: 0 copy a snapshot, 1 swap
  two snapshots, 2 swap two footswitches' assignments, 3 swap the up and down footswitches, 4 clear all favourites,
  5 remove path 2 to allow preset spillover, 6 the preset must be reloaded. Knob 1 cancels, knob 6 confirms (key
  listener `0x280d8594`). Its tick `0x280d854c` counts `+0x10` down from 400 (a little over 4 s) and at zero
  closes the popup (nav bit `0x4000`, `0x28092d9c`) and ends any message. Besides the normal layer request it can
  be shown as a popup over the current layer (`0x28092d4c`, nav bit `0x2000`); the Global Settings Preset
  Spillover knob does this.
- **Its handler** `0x280d8894` [verified offline]:
  - Show: registers the key listener (`+0x20`, `0x280d8594`, class 1) and the tick (`+0x3c`, `0x280d854c`, class
    3), sets the countdown to 400, hides all six knob columns, sets title icon `0x20d` and title 1 to the question
    (snapshot numbers from `+0xc` / `+0xd`, shown counting from 1), puts icon `0x15a` on knob 1 and `0x13a` on
    knob 6, and ends any message.
  - Show while already up: rebuilds only the title (kind 6 then asks to reload for the path 2 change).
  - Hide: removes both listeners.

### Controller Assign (layer 11)

[verified offline] Data `0x281806d0`: `+0x40` mode (0 main, 1 Action, 2 clear-all confirm), `+0x42` parameter
index, `+0x43` source, `+0x44` CC number, `+0x48` page, `+0x4b` set when the block has assignable content. Build
`0x280a5ee4`, key listener `0x280a6520`.

- **Page 0** (`0x2807c860`, `0x2807ccc4`): knob 1 Parameter (the parameter's name as the value); knob 2 Controller
  (source 0..19 named by `0x280a7930` from `0x280aaff0`: None, EXP Pedal 1..3, Variax Volume / Tone, Footswitch
  1..12, MIDI CC, Snapshots; the bar is source / 19); knob 3 the CC number for MIDI CC, or Latching / Momentary for
  a footswitch; knobs 4 / 5 Min / Max Value (hidden for None and Snapshots); knob 6 learn (icon `0x135`, `0x138`
  while learning; a press starts or stops it, `0x280a806c` / `0x280a80e8`).
- **Page 1** (`0x2807d45c`, sources 4..18 only; keys 6 / 7 switch): knob 1 Snapshot Control On / Off.
- **ACTION** toggles mode 1 and stops learn: knob 1 clears this block's controllers (icon `0x11e` / `0x11f`), knob 2
  asks to clear all (mode 2, icon `0x113` / `0x114`); mode 2: knob 1 cancel, knob 6 clear all (`0x280a968c`).
- **Page count** (`0x280a5ee4`) [verified offline]: an assignment has 1 page when its source is below 4 (None, EXP
  1..3) or 19 (Snapshots), else 2 (the Snapshot Control page). For a dual block the bar adds the other half's
  pages for the matching parameter (found with `0x280926dc`, `0x28148088` and `0x280a80fc`; kept at `+0x49`), and
  on half B the mark is moved on by half A's pages (`+0x48` = page). An empty block gives count 0 (a full-width
  mark). That descriptor byte 0 is the "has a second model" test is [inferred] (open question 2).

### Save, setlist, Command Center and tuner inspectors

- **Save inspector (layer 3).** [verified offline] Builder `0x280cec00` with the common part `0x280ce94c`; the kind
  is the save view's byte `+0x3d`.
  - 0 save: title Replace, knob 4 Setlist (1..8), knob 5 Destination (the preset, numbered by setting 27), title 2
    "setlist > preset: name"; knob 1 cancel (`0x15a`), knobs 2 / 3 icons `0x130` / `0x134`, knob 6 save (`0x154`).
  - 1 footswitch custom label, 2 snapshot name: knob 4 icon `0x148` / `0x149` (custom text present or not), knob 5
    Switch LED colour (`0x280ce8c8`, bar = colour / 11, hidden for strip 12), knob 6 OK (`0x13a`).
  - 3 preset rename and 4 setlist rename: icons only. 5 / 6: remove the custom footswitch label / snapshot name
    (knob 1 cancel, knob 6 OK).
- **Setlist inspector (layer 5).** [verified offline] Mode = setlist view `0x2818ad84` byte `+0x6c`; builder
  `0x280d05e4`, keys `0x280d0824`, knobs `0x280d02ac`.
  - Mode 0: knob 1 renames the setlist (save kind 4).
  - Mode 1: knob 1 renames the setlist, knob 3 turn moves the preset up or down in the setlist (`0x2810484c`), knob
    4 renames the preset (kind 3), knob 5 Select Snapshot (a turn steps it), knob 6 names the snapshot (kind 2).
    ACTION goes to mode 2: knob 1 copies the snapshot, knob 2 pastes it (mode 4, the copy question: knob 1 cancel,
    knob 6 copy, `0x280d9570`).
  - Its init `0x280d0adc` also builds three grey readouts at x 200, y 400 / 425 / 450: CC32, PC and CC69.
- **Command Center inspector (layer 6).** [verified offline for the layout] Knob 1 Command (the type); the next
  knobs are that command's fields, named by the command model (`0x280a2b84`), six per page for the instant slots
  (below 6) or five for footswitch slots, where knob 6 is the custom-label icon (`0x146` / `0x147`); CC Toggle
  types show Initial Val and Toggle Val. Builders: `0x280a02f4` main, `0x280a05c0` Action panel, `0x280a070c`
  dispatch and the "clear all Command Center assignments" question.
  - **Action panel** `0x280a05c0` [verified offline for the icons]: no page bar; the title icon by the command type
    (`+5`, table `0x280a06dc`); knobs 1..5 show icons, knob 6 is hidden. The icons depend on the slot record's bytes
    `+6`, `+7`, `+8` and the command model's tests `0x280a16f4` / `0x280a19b0`: knob 1 `0x12c` (`+6` = 0) or
    `0x12b`, knob 2 `0x128` / `0x127`, knob 3 `0x13f`, `0x13e` or `0x13b`, knob 4 `0x11d` (`+6` = 0) or `0x11c`,
    knob 5 `0x112` / `0x111`. What the three slot bytes mean is [inferred: not traced].
- **Tuner inspector (layer 7).** [verified offline] Build `0x280de194`, knob listener `0x280de9d0` (steps and
  clamps). Page 0: Input (0..15), Output (0..9), Reference (425..455 Hz), Type (0..2), Trails and Offsets (off /
  on); page 1: the six string offsets (-25..+25). Map `0x280dee8c`, names `0x280dedcc`, limits `0x280dee5c` (min) /
  `0x280dee2c` (max).

### Footswitch block picker (overlay 1)

[verified offline] Handler `0x280bc2f8`, data `0x28185344` (`0xec` bytes, init `0x280bc3a8`).

- **Show**: all rings off, a 40 ms wait, then it asks for the home view + block inspector layer, adds the key
  listener `0x280bbba4`, sets the strips (`0x280bc1e4`: FS12 EXIT / HOLD TO SAVE+EXIT, the EXP strip EXP 1, plus
  EXP 2 when `0x280b4078` says so) and builds the list (`0x280bbd8c`: u32 items at `+0x38`, count at `+0x34`).
  Hide removes the listener and turns the rings off.
- **List**: every non-empty block of path 1 then path 2 (only the path in use under Preset Spillover), then per
  path input A (unless None), input B or the split, output A, output B or the merge. Ten items per page, on
  FS7..FS11 then FS1..FS5 (order `0x280bc3c8`); FS6 MORE... turns the page (`+0xe8`). A strip shows the block's or
  favourite's name, or Input 1A, Split 1, Mixer 2 and so on; the ring takes the category colour, lit when the
  block is on.
- **Keys**: pressing an item's switch selects that block (`0x281043ec`) and opens overlay 2 (and layer 1 if it is
  not up); FS12 released goes back to overlay 0; FS12 held saves the preset (`0x28104618`) and goes back to
  overlay 0. The change callback `+0x1c` (`0x280bbb1c`) asks for overlay 3 (the previous overlay) on
  preset-manager message 1 / 6.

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
  page byte (`+0x62`), so the panel knobs, handled by the block inspector, work on the same six parameters: the
  block picker always brings up home + layer 1 before it opens overlay 2. The EXP pedal sweeps the selected
  parameter (or setting, for I/O blocks).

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
- **Input / Output block knobs.** [verified offline] Their knob maps are plain u16 setting-ID tables in the image
  (`0x280b1a28..0x280b1a6f`, `0x280b1878..0x280b1a27`): a feature can put other settings on those knobs by editing
  them, keeping to six knobs per page and the stock page counts.
- **Long title messages.** [verified offline] `0x280cced8(text)` / `0x280cd09c`; the editor session uses the same
  pair, so a feature must expect HX Edit to restore the title when a session ends.
- **A new Menu entry.** [verified offline] Knob 4: in `0x280c7994`'s icon loop (which skips index 3) add
  `0x280ccea4(3, picture)` and `0x280cdf3c(3, 1)`, and add a case for key `0xf` (knob 4 press) in `0x280c7928`.
- **A new editing screen.** A new layer (the pool has 9 free) with the shared paint, driven through the panel
  setters, is simpler than a new block-inspector mode. The nav calls take only layers 1..12, so show and hide it
  with the layer state call (`0x2808a8b4`), and add your listeners on show and remove them on hide.
  - The render task paints only the first shown layer in registration order, and the nav switch hides the current
    layer node (`0x2818523c`) before showing another [verified offline]. A layer registered after the stock ones is
    therefore not drawn while a stock layer is still shown: hide the node in `0x2818523c` first, then show yours.
  - Storing your node in `0x2818523c` (index byte `0x28185240` left at a value the fan-out ignores) should let the
    next stock navigation hide it through its handler [inferred: untested, open question 6].

## Open questions

1. **What the unit shows** (unit, look only). On an IR block's inspector: the value above the name, the IR name in
   title 2 and the slot knob's value text; on the Menu, an empty knob 4. On an Input block with source Multi:
   Guitar In-Z on knob 4, Guitar Pad on knob 5 and four pages. On a delay, pressing and releasing the Time knob
   switches between a time value and a note value.
2. **Controller Assign's dual-block test** (open): that `0x280a5ee4` reads the block descriptor's byte 0 as "has a
   second model". A read of who writes that byte (or a dual block's descriptor in an emulated build) settles it.
3. **What the Command Center Action panel's slot bytes `+6` / `+7` / `+8` mean** (open): a read of the command
   model's writers of those bytes and of the tests `0x280a16f4` / `0x280a19b0`.
4. **The unit of the gain-reduction meter** (host): neither the firmware nor its pictures name it; Line 6's
   documentation or HX Edit's meter shows whether the -18 .. 0 style scales are dB.
5. **Not read in full** (open): overlay 0's data `0x281854a0` and app init `0x280933bc` (known here from their
   registrations). Static reads; no other question depends on them.
6. **A new editing screen** (build): the hook point above is untested design advice; a build on a unit settles it.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2807c860` | ctrlAssign_buildMain | H | knob 1 "Parameter", knob 2 "Controller" (source/19), knob 3 "CC#" (MIDI CC) or "Type" Latching/Momentary (footswitch) |
| `0x2807ccc4` | ctrlAssign_buildMinMax | H | knobs 4/5 "Min Value" / "Max Value" (hidden for None, Snapshots); knob 6 learn icon 0x135 / 0x138 |
| `0x2807d45c` | ctrlAssignInsp_paintSnapshotControl | H | Snapshot\nControl knob: On when the controller entry's flag (+0x40 kind 0, +0x32 kind 1) is 0, Off when 1; only for sources 4..18 |
| `0x2808a8b4` | layer_setState | H | (node, bit, on): layer pool 0x281737d0..+0x210 |
| `0x2808f724` | app_applyNav | H | view/layer/overlay switching from request mask 0x2818f830 |
| `0x28090090` | layer_commonPaint | H | shared layer paint: draws the 6-knob parameter panel (0x280cc764) unless 0x28114aa0(); extra labels when the save view is up |
| `0x280925e8` | app_stepBlockModel | H | (dir) page-key chord on home: next (0x28149acc) / previous (0x2814a1a0) model for the selected block; before the first clears it (0x281392f4) |
| `0x28092d4c` | app_showConfirmPopup | H | nav bit 0x2000: show layer 9 over the current layer (previous kept) |
| `0x28092d9c` | app_closeConfirmPopup | H | nav bit 0x4000: close layer 9, restore the previous layer |
| `0x280933bc` | app_init | H | app init: registers the 8 views, 12 layers and 3 overlays and their listeners; calls presetMgmt_init through 0x28104274 at 0x280934cc |
| `0x2809e49c` | bypassAssignInspView | H | shows kind-2 fields Position (+0x31 %), Wait (+0x32 ms), Behavior (+0x36; names 0x2809f70c Toggle/Heel Down/Toe Down) |
| `0x2809ecc4` | bypassAssign_onChange | H | data +0x3c change callback: rebuild on 5/0xa, 5/0x11, 3/0x13 for the selected block; back to layer 1 on 5/0xe or message 1/6 |
| `0x2809ed38` | bypassAssign_onKey | H | knob 6 arms controller learn for bypass (0x280a80cc) and the footswitch pending assign (0x280be60c) together; again cancels both |
| `0x2809f070` | bypassAssign_onKnob | H | knob 1 source, knob 2 type/position, knob 3 wait, knob 4 MIDI CC, knob 5 behaviour |
| `0x2809f570` | bypassAssign_layerHandler | H | layer 12 handler (b 0x2809f574): show sets mode 0, inspector mode 0, resets the panel layout, builds; hide stops learn |
| `0x2809f630` | bypassAssign_init | H | zeroes 0x48 B, +0x3c = 0x2809ecc4, +0x42 = 1 |
| `0x2809f70c` | bypassAssign_behaviourNames | H | u32\[3\] string pointers indexed by kind-2 entry +0x36: 0 Toggle, 1 Heel Down, 2 Toe Down |
| `0x2809f718` | tbl_bypassSourceNames | H | u32\[19\] None, FS1..FS12, EXP Toe, EXP Pedal 1-3, Variax Vol, Variax Tone |
| `0x280a02f4` | ccInsp_buildCommand | H | knob 1 "Command", further knobs = command fields from the CC model; 6 per page (instant slots) or 5 (footswitch slots, knob 6 custom-label icon 0x146/0x147); "Initial Val" / "Toggle Val" |
| `0x280a05c0` | ccInsp_buildAction | H | Command Center Action panel: no page bar, title icon by command type, icons on knobs 1..5 from slot bytes +6 / +7 / +8, knob 6 hidden |
| `0x280a0abc` | ccInsp_layerHandler | H | layer 6: encoder 0x2809fea4, keys 0x280a07b4, builders 0x280a09f8 / 0x280a070c |
| `0x280a5ee4` | ctrlAssign_build | H | layer 11 (data 0x281806d0): mode 0 -> 0x2807c860 / 0x2807ccc4 (page 0) or 0x2807d45c (page 1); mode 1 icons 0x11e/0x11f, 0x113/0x114; mode 2 "Clear all controllers?" |
| `0x280a6520` | ctrlAssign_onKey | H | ACTION toggles mode 1 (stops learn); 6/7 switch page 0/1 (page 1 only for sources 4..18); mode 1 knob 1 clear block, knob 2 -> mode 2; knob 6 learn start/stop or clear all (mode 2) |
| `0x280a6d6c` | ctrlAssign_layerHandler | H | layer 11 handler: listeners 0x280a6c84 (encoder) / 0x280a6520 (keys), learn callback 0x280a64f0, builds via 0x280a5ca0 / 0x280a5ee4 |
| `0x280a7930` | ctrl_sourceName | H | (src) -> name from 0x280aaff0: None, EXP Pedal 1-3, Variax Vol/Tone, Footswitch 1-12, MIDI CC, Snapshots |
| `0x280a806c` | ctrl_learnActive | H | Returns learn-armed byte +0x2558; 0x280a80e8 clears it |
| `0x280a80cc` | ctrlModel_startLearn | H | (model, cb, ctx, block): +0x2550 cb, +0x2554 ctx, +0x2558 = 1 active, +0x2559 = 2 (bypass assign), +0x2560 block |
| `0x280a80fc` | ctrl_findParamEntry | H | (ctrlModel, position, modelB, -, paramWord, paramByte, *index): first used kind-0 entry matching; returns entry (model+0x14C+0x48*i) or 0 |
| `0x280a83dc` | ctrl_assignSetting | H | (model, src, cc#, target, settingId u16) assign/replace a global-setting entry (kind 1); src 0 = unassign |
| `0x280a8730` | ctrl_assignBypass | H | (model, src, cc#, block, threshold %, u16) assign a block-bypass entry (kind 2); src 0 = remove; seeds state from current pedal position |
| `0x280a8d68` | ctrl_assignParam | H | (model, src, cc#, block, sel, param, flag u8, half) assign/replace a block-parameter entry (kind 0); min/max seeded from the param limits (0x2814a834); errors with "Too many controller assignments!"; notifies editor + snapshots |
| `0x280a9110` | ctrlModel_learnFrom | H | (model, source, value): if learning takes the source (footswitch 6..17 refused when the footswitch model owns it) by mode +0x2559: 0 controller assign, 1 snapshot, 2 bypass assign; then calls the callback |
| `0x280aaff0` | ctrl_sourceNames | H | Controller source ids: 0 None, 1-3 EXP Pedal 1-3, 4 Variax Vol, 5 Variax Tone, 6-17 Footswitch 1-12, 18 MIDI CC, 19 Snapshots (u32 string ptrs) |
| `0x280ab060` | editInsp_knobTurned | H | (view, knob, delta, accel) -> 0x2814b134 for block params |
| `0x280ab4ac` | editInsp_showSetting | H | (view, k, settingId, withName) shows a global setting on knob k: value text on the value label (trimmed to 130 px), long label on the name label; greys per I/O rules |
| `0x280ab950` | editInsp_setMode | H | (view, mode) +0x60 = mode, redraws the home title; mode 3 arms a 300-tick timeout |
| `0x280ab970` | editInsp_prepareFsAssign | H | (view, fs) +0xa6 fs, +0xa7 Replace(0)/Merge(1), +0xa8 Latching/Momentary from the fs model; called from the performance overlay (0x280b7fd8) |
| `0x280abe2c` | editInsp_buildTitle | H | for block category 0x0F reads the Index parameter and shows ir_slotName (0x2809b92c, its only caller) as the title, or the empty text if ir_slotUsed is 0 |
| `0x280ac17a` | hook_titleCategoryName | H | BL 0x280cd274 (title 1) with the category name |
| `0x280ac1b4` | hook_titleModelName | H | BL 0x280cd30c (title 2) with r0 = sb = model / IR name buffer (64 B) |
| `0x280acb44` | editInsp_buildActionPanel | H | mode 1: 2 pages; knobs Copy, Paste, Clear, Clear all, Snapshot Bypass (On/Off value), Favourite; page 2 model defaults |
| `0x280ad17c` | editInsp_showParam | H | (view, k, paramIndex, desc, withName): value text (brackets when a controller owns it), bar, markers, colours, name; rebuilds the title for IR slot params |
| `0x280ad36c` | hook_knobValueBracketed | H | BL 0x280cde30 with r0 = knob, r1 = bracketed value text (sp+0x60), r5 = desc, \[sp+0xa4\] = param index |
| `0x280ad4c8` | hook_knobValuePlain | H | BL 0x280cde30 with r0 = knob, r1 = value text (r7 = sp+0x4c, 17 B), r5 = desc, \[sp+0xa4\] = param index |
| `0x280ad634` | editInsp_buildOutput | H | Output block panel: 5 pages for Multi (1) or Digital (9) outputs, else 1; page 0 params 0-1; pages 1-4 L6 Link Powercab / DT settings, index Remote*18 + Select*6 + k; title meter mode 2 |
| `0x280ad910` | editInsp_buildInput | H | Input block panel: pages by input source (None 1/no knobs, Multi 4, Guitar 1, Variax 4, others 1); page 0 knobs 1-3 params 0-2, knob 4 setting 30 Guitar In-Z and knob 5 setting 134 Guitar Pad (Multi, Guitar); pages 1-3 Variax tables by setting 33; ... |
| `0x280adca8` | editInsp_build | H | (view, full) switch on mode 0..5; mode 0: pages, title, 6 knobs, title meter by HelixCoreMetering_2814e0f8; ends with a layer redraw |
| `0x280ae688` | editInsp_onTick | H | +0x9c countdown -> rebuild; +0xa0 countdown -> leave mode 3 |
| `0x280ae6d8` | editInsp_onKnob | H | edit inspector knob handler: turns, snapshot-assign step, Snapshot Bypass knob, favourite reorder, joystick model change |
| `0x280aed2c` | editInsp_onSettingChange | H | Variax setting change on input page 1 -> 0x280ab4ac |
| `0x280aeda0` | editInsp_onCoreChange | H | core/preset notifications: preset load, block/model changes (page 0, knobs hidden 20 ticks), kind 6 param change -> 0x280ad17c for that knob, kind 9 setting -> 0x280ab4ac |
| `0x280afcd0` | editInsp_pagePrev | H | previous page (mirror of 0x280afde4); CC 81 <= 63 |
| `0x280afde4` | editInsp_pageNext | H | next parameter page of the selected block (other model of a dual block at the end; model step with +0x93 on view 0); called by CC 81 >= 64 |
| `0x280afffc` | editInsp_onKey | H | class 1: hold 12..17 Controller Assign; release 12..17 reset/toggle, with BYPASS held remove the controller; ACTION modes; mode 1..5 knob-press actions; 6/7 pages; Home with ACTION held -> confirm 5/6 |
| `0x280b1740` | editInsp_layerHandler | H | layer 1 handler (b 0x280b1744): show registers encoder/key/tick listeners, refreshes the browser availability, builds the panel; hide removes them |
| `0x280b1858` | editInsp_init | H | zeroes the 0xac-byte data, +0x58 = 0x280aeda0, +0x5c = 0x280aed2c |
| `0x280b1878` | tbl_outputL6Page3 | H | u16\[3\]\[3\]\[6\]: DT Remote 0x144, DT Select, Channel, Topology, Power Amp, Tube Config |
| `0x280b18e4` | tbl_outputL6Page4 | H | u16\[3\]\[3\]\[6\]: Reverb, Rev Mix, 12AX7 Boost, Feedbk Cap, B+ Voltage, 0x17e (unused 6th) |
| `0x280b1950` | tbl_outputL6Page1 | H | u16\[3 Remote\]\[3 Select\]\[6\]: Powercab Remote, Mode, Flat Voicing, Speaker Select, Type, DI mic (per-preset or global ids) |
| `0x280b19bc` | tbl_outputL6Page2 | H | u16\[3\]\[3\]\[6\]: Mic Dist, User IR, Low Cut, Hi Cut, Flat Level (+Powercab Mode 1..4 by mask 0x1001001), Color |
| `0x280b1a28` | tbl_inputVariaxP1Global | H | u16\[6\] 0x21..0x26 (Variax Settings, Global Model, Volume, Tone, Lock, Tuning); preset version 0x280b1a4c (0x21, 0x2d..0x31) |
| `0x280b1a34` | tbl_inputVariaxLevelsGlobal | H | u16\[6\] Global String Level 6..1 (0x6e..0x69); preset version 0x280b1a58 (0x74..0x6f) |
| `0x280b1a40` | tbl_inputVariaxStringsGlobal | H | u16\[6\] Global String 6..1 (0x2c..0x27); preset version 0x280b1a64 (0x37..0x32) |
| `0x280b4078` | expToe_getState | H | Returns byte +0x41 of perform view 0x281854a0 = EXP toe state (1 EXP 1, 2 EXP 2, 0 external EXP 2 present); +0x42 previous |
| `0x280b7a04` | fsPerf_doSwitch | H | (view, fs): commits a pending assignment if armed, then dispatches on the switch function type (table 0x28185324): type-1 index jump at 0x280b7a70 'subs r3,#1; cmp #0x13; bhi return; ldr pc,\[table 0x280b7a7c + 4*(type-1)\]'; type 2 (stomp) -> 0x280b6320 |
| `0x280b7fd8` | fsPerf_onKey | H | footswitch view keys: 0x20+k contact, 0x14+k touch of FS k+1 (press flag +0x77+k), hold 0x14..0x18 / 0x1a..0x1e touch-select, 0x19/0x1f excluded |
| `0x280b90d0` | perfView_overlayHandler | H | overlay 0 (data 0x281854a0, 0x118 B): footswitch performance view; key listener "perfV-sw" |
| `0x280b92a8` | fsPedalEdit_onPedal | H | class 6: the EXP pedal sets the selected parameter (or setting for I/O blocks) |
| `0x280b986c` | fsPedalEdit_step | H | (data, dir) steps the selected parameter via core_adjustParam (no detent) or a setting |
| `0x280b9c80` | fsPedalEdit_showParam | H | (data, fs) strip title = name, line 0 = value, line 1 bar 20 + 88*value px; selected: EXP strip 12 = value, ring lit in category colour |
| `0x280bb1e4` | fsPedalEdit_onKey | H | FS1-6 select parameter (hold: alternate form), FS7 back to overlay 1, FS8/9 page, FS10/11 value -/+ (hold repeats), FS12 exit, hold FS12 save + exit |
| `0x280bb4cc` | fsPedalEditView_handler | H | overlay 2 (node 0x28185498): registers its own class 1/6/3 listeners; while current, app_onPedal skips ctrl_apply |
| `0x280bbb1c` | fsBlockPick_onChange | H | data +0x1c: preset-manager message 1/6 -> overlay 3 (back to the previous overlay) |
| `0x280bbba4` | fsBlockPick_onKey | H | FS6 press = next page; item press = select block + overlay 2 (+ layer 1); FS12 release = overlay 0; FS12 hold = save preset + overlay 0 |
| `0x280bbd8c` | fsBlockPick_build | H | item list (+0x38, count +0x34): blocks of path 1/2 (active path only under spillover), inputs, split/Input B, outputs, merge/Output B; 10 per page on FS7-11 then FS1-5 (order 0x280bc3c8) |
| `0x280bc2f8` | fsBlockPick_overlayHandler | H | overlay 1 show: rings off, 40 ms, view 0 + layer 1, key listener 0x280bbba4, strips 0x280bc1e4, list 0x280bbd8c; hide removes listener, rings off |
| `0x280bc3a8` | fsBlockPick_init | H | zeroes 0xec B; +0x1c = 0x280bbb1d, +0x2c = 0x280bc199 |
| `0x280be60c` | fsStompModel_startLearn | H | (model, cb, ctx, block): +0xc cb, +0x10 ctx, +0x14 = 1, +0x18 block; 0x280be604 stops |
| `0x280bfc8c` | fsStomp_commitPendingAssign | H | (model, fs): on the next switch press, assigns the pending block (0x280bf734) and calls cb(ctx); returns -0x1e looper switch, -0x22 looper to populated switch, -0x1f full (messages shown by 0x280b7a04) |
| `0x280c2a14` | globalEQInsp_handler | H | layer 8 show/hide: registers encoder (0x280c235c) and button (0x280c27b8) listeners, sets up panel, reads on/off |
| `0x280c2aa0` | globalEQInsp_init | H | clears the 0x50 B inspector struct and sets its change callback 0x280c2608 |
| `0x280c2b04` | globalEQView_paint | H | repaints only the on-icon |
| `0x280c2c0c` | globalEQView_init | H | view 7 (Global EQ): static image 0x1b0, title, on-icon 0x1af |
| `0x280c3d24` | globalSettings_pageLayerHandler | H | layer 4 (data 0x281887fc) |
| `0x280c40b0` | globalSettings_menuPaint | H | view 3 paint |
| `0x280c4130` | globalSettings_menuHandler | H | view 3 handler (data 0x2818884c) |
| `0x280c7928` | menu_onKey | H | knob press 1 Bypass Assign, 2 Controller Assign, 3 Command Center, 5 Global EQ, 6 Global Settings |
| `0x280c7994` | menu_layerHandler | H | layer 2 (Menu): title "Menu", icon 0x1bb, knob icons 0x121 0x123 0x122 - 0x125 0x126, knob 4 hidden |
| `0x280c7a78` | menu_init | H | zeroes 0x24 B at 0x28188e54 |
| `0x280c8720` | midiIn_onCC | H | CC on the receive channel (setting 9, or 16 = omni): CC 4..31, 33..48, 82..127 -> controller value or learn; others -> global CC functions, or "This MIDI CC# is reserved..." while learning |
| `0x280cc6bc` | panel_endMessageNow | H | clears the message ticks, shows titles 1/2 and icon A (B/C if their flags 0x281b9564/5), hides title 3 and the message icon, re-shows the layer, asks for a layer redraw |
| `0x280cc74c` | panel_onTick | H | class-3 listener: if ticks 0x281b97dc != 0, decrement; at 0 tail-call 0x280cc6bc |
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
| `0x280cced8` | panel_showTitleMessage | H | (text) title takeover; caller: thunk 0x28091edc from editor begin-session 0xFF ("Transferring data -- please wait..."); end-session 0xFE restores via 0x28091ee0 -> 0x280cd09c |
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
| `0x280ce260` | panel_init | H | app init: builds all panel widgets (positions in screens.md), registers the tick listener 0x281b97c0 |
| `0x280ce8c8` | insp_colourKnobPaint | H | shows the footswitch (kind 1) or snapshot (kind 2) colour on knob 5: bar = index / 11, text = colour name (0x280bdee4) |
| `0x280ce94c` | saveInsp_buildCommon | H | common icons: knob 1 cancel 0x15a, 2 0x130, 3 0x134, 6 save 0x154 / OK 0x13a; knob 4 icon 0x148/0x149 for kinds 1/2 |
| `0x280cec00` | saveInsp_build | H | layer 3 builder by save-view kind +0x3d: 0 save (Setlist / Destination knobs 4/5), 1/2 custom label / snapshot name (Switch LED knob 5), 5/6 remove-custom confirms (renamed from saveRename_paint) |
| `0x280cf364` | saveInsp_layerHandler | H | layer 3: encoder 0x280ceea4, keys 0x280cf024, builder 0x280cec00 (custom label / snapshot name removal prompts) |
| `0x280d02ac` | setlistInsp_onKnob | H | knob 3 moves the preset within the setlist (0x2810484c, setting 28); knob 5 steps the snapshot |
| `0x280d05e4` | setlistInsp_build | H | layer 5 by setlist-view mode +0x6c: 0 rename; 1 rename / move preset / rename preset / Select Snapshot / snapshot name; 2 copy-paste snapshot; 4 confirm copy |
| `0x280d0824` | setlistInsp_onKey | H | knob presses per mode (save kinds 4 setlist, 3 preset, 2 snapshot name; snapshot copy 0x280d9570); ACTION -> mode 2 / back to 1 |
| `0x280d09e8` | setlistInsp_layerHandler | H | layer 5: listeners "slinsV-enc" 0x280d02ac and "slinsV-sw" 0x280d0824, title icon 0x1aa, builder 0x280d05e4 |
| `0x280d0adc` | setlistInsp_init | H | layer 5 init (0x164 B): readout labels "CC32", "PC", "CC69" at x 200, y 400/425/450, grey 808080 |
| `0x280d854c` | confirm_onTick | H | +0x10 countdown (400); at <= 0 closes the popup (0x28092d9c) and ends any message |
| `0x280d8594` | confirm_onKey | H | layer 9: knob 6 performs kind +0x1c: 0 copy snapshot + select, 1 swap + select, 2 swap footswitches, 3 toggle setting 117, 4 clear favourites, 5 setting 128 = 1, 6 setting 128 = 0 + reload preset; knob 1 cancel |
| `0x280d870c` | confirm_setKind | H | (data, kind) +0x1c |
| `0x280d8894` | confirm_handler | H | layer 9 handler: show registers keys 0x280d8594 and tick 0x280d854c (400), builds the question from the kind and snapshot numbers; hide removes both listeners |
| `0x280d9570` | snapshot_copy | H | (model, dst, src, full) dst,src<8 -> copyRecord, notify 0x44115 {src,dst}; used by 'Copy Snapshot' (0x280d8594 case 0, full=1) and select |
| `0x280ddf4c` | tempoInsp_handler | H | layer 10 handler entry: runs the body 0x280ddf50 when r0 is 0; show / hide registers buttons 0x280ddcdc, knobs 0x280ddedc, tick 0x280ddac4; knobs 3..6 = settings 13, 76, 14, 15/16 |
| `0x280de194` | tunerInsp_build | H | page map 0x280dee8c: page 0 Input, Output, Reference, Type, Trails, Offsets; page 1 Offset String 6..1; names 0x280dedcc |
| `0x280de9d0` | tunerInsp_onKnob | H | steps the item, clamped to min 0x280dee5c / max 0x280dee2c tables (Reference 425..455, offsets -25..25) |
| `0x280dea60` | tunerInsp_layerHandler | H | layer 7: encoder 0x280de9d0, keys 0x280de930, title "Tuner" grey 808080, icon 0x203, 2 pages; pushes tuner settings to the core on show |
| `0x280ee1ec` | usbSvc_cmdBeginSession | H | pseudo-cmd 0xFF: exclusive mode (svc2->1, svc6->2) |
| `0x281043e8` | core_selectedBlock | H | (&half) -> block id (thunk 0x28105668) |
| `0x281043ec` | select_block | H | (pos, row): stores the selection and posts preset-manager message {3, 0x13, new pos, old pos, row, old row} |
| `0x28104618` | preset_saveToSlot | H | 0x281071ac then event 0x0301 |
| `0x2810484c` | preset_swapUi | H | setlist view: 0x281057bc swaps entries, rewrites the setlist file and moves the current pair to the target; event 0x0901 |
| `0x28124218` | core_findSyncCompanion | H | (core, param, &tempoSync, &syncSelect): meta "sync" 1 -> TempoSync1 / SyncSelect1; 2 -> TempoSync2 / SyncSelect2 |
| `0x28139a24` | helixCore_getPathInput | H | (h, pos input A/B, out): dsp_model_lock, 0x2813d238 -> appDspFlow_28118da0(flow\[dsp\], row & 1, out) (the path input source); -0x12d if pos is not an input; 29 callers (inspector, model list, controller assign, fs pedal edit) |
| `0x28139bb0` | helixCore_getPathOutput | H | (h, pos output A/B, out): 0x2813d2d4 -> appDspFlow_281195b8; -0x12d if not an output |
| `0x28148088` | core_redirectToSyncSelect | H | (handle, position, paramRef, out changed): only for model params (paramRef+8 == 0); position -> element (0x2813e18c), core lock, 0x2814714c. 18 callers (editInsp_knobTurned, ctrl_apply, snapshot recall, MIDI CC) |
| `0x2814a238` | coreExt_toggleTempoSync | H | (core, element, paramRef, outRef, outVal): finds the parameter's TempoSync companion (0x28124218), writes its logical NOT with appDsp_setParamLocked |
| `0x2814a3dc` | core_toggleTempoSync | H | (handle, position, paramRef): core lock, 0x2814a238, notifies; called at 0x280b0d92 (block inspector knob press) and 0x280bb2e2 (parameter edit overlay) |
| `0x2814a834` | core_getParamInfo | H | (handle, position, paramRef, outPacked, fmtBuf, fmtLen): input B -> split info, output B -> join info, else 0x2814a770(...,1,1). 10 callers (editInsp, fsPedalEdit, fsStomp, ctrl assign, MIDI) |
| `0x2814aca8` | core_resetParamToDefault | H | (handle, position, paramRef): core lock, 0x2814aa58, notifies; called at 0x280b143e (block inspector knob press and release) |
| `0x2814e04c` | coreMeter_getRange | H | (preset, pos, &min, &max) from +0x4a8c/+0x4a90; the inspector maps -min 18/30/42/90 to range 1..4 |
| `0x2814e0f8` | core_modelHasGainMeter | H | (preset id) true when the model's info has a gain-reduction meter (type 5, count > 0) |
| `0x2814e2f0` | coreMeter_setupForBlock | H | fills core meter record +0x4a7c: finds DSP output "GainEvent" (0xe6) or Low/Mid/High (0x3e1/0x3df/0x3e0); copies min/max to +0x4a8c/+0x4a90; +0x4a8a = three bars |
| `0x281802c0` | g_bypassAssignInsp | H | layer 12 data 0x48 B: +0x40 mode, +0x41 page, +0x45 ACTION armed |
| `0x2818523c` | g_currentLayerNode | H |  |
| `0x28185241` | g_navViewIndex | H | current navigation view index (0 = home), byte +1 of 0x28185240; tested by the BYPASS-hold Global EQ toggle |
| `0x28185254` | g_editInsp | H | block inspector data, 0xac bytes (layout in screens.md) |
| `0x28185434` | g_fsPedalEdit | H | overlay 2 data: +0x58 last pedal value, +0x5c selected FS, +0x5d page, +0x5e page count, +0x60 shown |
| `0x281854a0` | g_fsPerformView | H | footswitch overlay data (0x118 B): +0x3c shown, +0x40 footswitch mode, +0x41 toe state, +0x44 current preset, +0x4c first preset of the bank, +0x65 TAP BPM countdown, +0x6b pressed\[12\], +0x77 touched\[12\], +0xb0 stomp count, +0xb4..+0xbe setting bytes |
| `0x28188e54` | g_menuLayer | H | layer 2 data: +4 shown, +8 key listener |
| `0x28188e78` | g_menuLayerNode | H | layer 2 node variable (nav switch 0x2808f724 case 2) |
| `0x2818a328` | g_prevOverlayNode | H | applyNav stores the outgoing overlay node here when overlay 0 or 1 replaces another; nav overlay 3 = show it again |
| `0x281b8913` | g_panelTitleTaken | H | u8 flag set while the editor session (or another caller of 0x280cced8) holds the title |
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
