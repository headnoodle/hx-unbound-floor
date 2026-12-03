# Global Settings: store, records, saving, resets, the category grid

- **Covers:** the settings stores and record layout, limits, saving, resets, the spare IDs, the Global Settings grid and
  page tables.
- **Read when:** adding a setting, a settings page or a category, or keeping a feature's options.
- **Related:** [storage.md](storage.md), [editor_protocol.md](editor_protocol.md), [screens.md](screens.md),
  [peripherals.md](peripherals.md).

How firmware 3.80.0 keeps, shows, saves and resets Global Settings, and how its Global Settings screen is built. The
repo's settings framework (PR #38 in this repository) is built on these facts; FINDINGS 2026-11-12 has the first
part (`GET_VALUE`, the label tables, the spare IDs).


## At a glance

A boot, as far as Global Settings go:

```mermaid
flowchart TD
    boot["boot"] --> st{"boot state bit 8?<br/>(an install's first boot, or the<br/>footswitch reset: state 0x100)"}
    st -->|yes| del["0x280fa758 deletes Globals files 0-2, 4-7<br/>(file 1 is the main store)"]
    st -->|no| init
    del --> init["settings init 0x28151320:<br/>limits 0x2814ea2c for every record<br/>(value = default)"]
    init --> load{"reset bit set?"}
    load -->|no| rd["read Globals file 1:<br/>type and value of each record"]
    load -->|yes| apply
    rd --> apply["apply every setting (0x280faa4c)"]
    apply --> clr["clear the store state 0x284e80a0..ab<br/>at 0x281514a4 (dirty bytes included)"]
    clr --> run["running"]
    run -->|"a setting changes: setter 0x2814f448<br/>marks dirty"| save["save worker writes Globals file 1"]
    run -->|"Restore Global Settings"| rst["limits for every record again<br/>(defaults in RAM, nothing deleted)"]
```

A knob turn on a settings page:

```mermaid
sequenceDiagram
    participant K as knob event (class 2)
    participant T as turn 0x280c3b08
    participant S as slot to ID 0x280c2cd8
    participant V as step 0x28150cb0 / setter
    participant P as repaint 0x280c31f8
    K->>T: knob, delta
    T->>S: category, page, slot
    S-->>T: setting ID (0x17e: empty, nothing happens)
    T->>V: (ID, delta, 1), clamped to min..max
    V->>V: store the value, mark the store dirty
    V-->>P: "setting changed" message (ID)
    P->>P: repaint the slot showing that ID
```

## Key facts

- **Stores** [verified offline]: IDs `0..0x88` live in the main store at `0x284e80ac`, one 40-byte record each; IDs
  `0x96..0xa4` (`0x284e66fc`), `0xbe..0xcb` (`0x284e6990`; both with 44-byte records: `+0` the DSP parameter id the
  setting drives, `+4` the typed value, `+0x20` min, `+0x24` max, `+0x28` default) and `0xfa..0x17d` are three more
  stores. [storage.md](storage.md) says what each set holds and which Globals file keeps it;
  [editor_protocol.md](editor_protocol.md) maps the Global EQ.
- **A main-store record** [verified offline, and in use by the settings framework on a unit]: `+4` the ID, then four
  `{type byte, u32}` pairs: `+8` the value, `+0x10` min, `+0x18` max, `+0x20` default. Ints are type 2, bools type 1.
- **ID 0x38 (56)** [verified offline] is the Variax "Model Mag Mode", held per preset only (no global twin; firmware
  default 0; [peripherals.md](peripherals.md)). It is not one of the spare IDs, which start at 57.
- **Some settings' readers** [verified offline]: 0x7F (127) Auto Impedance is 0 "First Block" or 1 "First Enabled"
  (value text `0x28095640`); the automatic input-impedance pass runs only while 0x1E (Guitar In-Z) is 0 (Auto)
  (dsp_flow.md). 0x41 (65, Tap Tempo Pitch) gates the DSP tempo bracket, sub-message 0x10 (`0x28125af4`): the
  opening call (value 1) is sent only when 0x41 reads 1 (Transparent); the closing call (value 0) is always sent
  (dsp_messages.md).
- **Limits** [verified offline]: `0x2814ea2c(record)` fills a record's type, min, max and default and sets the value to
  the default. No other source of limits was found: the boot calls it for every record (`0x28151320`, call sites
  `0x2815139a`, `0x281513e2`, `0x2815155e`, `0x2815165e`, `0x28151704`), and "Restore Global Settings" calls it through
  `0x28150efc` (main store) and `0x281512d4` (IDs `0xfa..`). The page draws use a copy (`0x28150be8`).
- **Loading** [verified offline]: the boot reads Globals file 1 (the main store) with `0x280fa8e8(1)`; the decoder
  `0x280fa79c` writes each record's type and value by position, and takes no lock. After loading the boot *applies*
  every setting (`0x280faa4c` -> `0x28150914`) but does not save anything.
- **Saving** [verified offline]: the setter `0x2814f448` marks the main store dirty (it writes the state bytes
  `0x284e80a4..0x284e80a6` and `0x284e80aa`); the deferred save then writes Globals file 1 (storage.md). The boot's
  settings init clears `0x284e80a0..0x284e80ab` near its end (`0x281514a4`), so anything marked dirty during the
  boot is forgotten unless marked again after that point. [verified on a unit: the DSP meter's settings and the
  settings framework's live test, FINDINGS 2026-12-01] Restarts keep values, a spare ID's included.
- **Resets** [verified offline]: an install's first boot (boot state `0x100`, see [memory.md](memory.md)) calls
  `0x280fa758` from the app's task set-up (`0x28093368`), which deletes Globals files 0-2 and 4-7 before the
  settings are loaded; every Global Setting starts at its default. [verified on a unit: FINDINGS 2026-12-01,
  "Settings and resets"] Global Settings were back at their defaults after an install. The repo's settings framework is the exception: it
  keeps its own settings (spare IDs) across an install ([storage.md](storage.md)); every stock setting still resets. The power-on footswitch
  "reset Global Settings" has the same boot state (a reset function that erases the settings, not a check). The menu's "Restore Global Settings" resets the records in RAM through the limits function
  (`0x280c3838`, its restore action) and deletes nothing.
- **Spare IDs** [verified offline]: 57..63, 74, 118..125, 129..132 have empty labels, no stock reader or writer was
  found for them, and they take the setter's plain path (FINDINGS 2026-11-12); a value set on one is saved and
  restored like any other.
- **Editor backup and restore keep the spare IDs** [verified offline]: the editor's Globals backup (command 0x55,
  `0x280f42f0`) sends all 0x89 main records, spare IDs included, and the restore (0x56, `0x280fad4c`) stores each
  `{id: value}` by its id (`0x280fac64`), then applies every main setting again except 34 and 45. A restore must
  carry only IDs that belong to each set; a set that fails to decode resets the main store to its defaults.
- **The screen is two parts** [verified offline]: view 3, a **3 x 2 grid of category icons** with a label under each
  (data block `0x2818884c`, 0x55c bytes, packed: view 3's node pointer follows it at `0x28188da8`), and layer 4, the
  **knob panel** below the divider at y 350 (data `0x281887fc`): category icon and title at the top left, a page bar,
  six knob slots.
- **Category state** [verified offline]: the current category is only the grid's byte `+5` (RAM, not saved); the panel
  copies it to its `+0xa` on every paint and keeps the page at `+0xb`. The joystick moves a cursor (`+8` column, `+9`
  row) through a cell -> category map (`0x280c4450`, 6 = "no cell"), stopping at the edges.
- **Pages** [verified offline]: each category has a table of u16 setting IDs, six per page, `0x17e` = empty slot. Every
  user reads it through its own literal (Preferences' table `0x280c3e8c` at `0x280c2d64`, `0x280c353c`, `0x280c3824`,
  `0x280c3d14`; the other categories likewise, three or four literals each); the
  page counts are a u32[6] at `0x280c3e74`. Four functions switch on the category with a six-case jump table each:
  slot -> ID `0x280c2cd8`, knob turn `0x280c3b08`, knob press (reset to default) `0x280c3738`, and the repaint after a
  setting changes `0x280c31f8`; a category past 5 gets empty slots and inert knobs.
- **The page tables** [verified offline, emulated]: Ins/Outs `0x280c3e2c` (4 pages), Preferences `0x280c3e8c` (2),
  MIDI/Tempo `0x280c3e5c` (2), Footswitches `0x280c3e20` (1), EXP Pedals `0x280c3e14` (1) and Displays `0x280c3e08`
  (1). A feature can add settings without a new page in Ins/Outs (5 free slots, all on its last page), Preferences
  (4), Displays (2) and MIDI/Tempo (1); Footswitches and EXP Pedals are full. Ins/Outs also shows IDs from the 0x96..
  store (150..164).
- **Selection look** [verified offline]: a category's grid icon is a dim / lit picture pair (indexes in u32[6] arrays at
  `0x280835e8` / `0x28083600`) and its label turns from `0x666666` to white; there is no frame. The knob panel's icon
  and title come from u32[6] arrays at `0x280c3ea4` (picture indexes) and `0x280c3ebc` (text pointers); the title is set
  by `0x280cd274(text)` (at most 64 bytes) on every page paint.
- **Unused stock pictures** [verified offline]: no code reaches the "Info" set (grid 690 / 691, 35 x 38; panel 435,
  28 x 29). Every picture index in the main program is a literal, a table word or a stored field, never computed;
  the grid tables `0x280835e8` / `0x28083600` list the other setup pairs but skip 690 / 691; and a scan of every
  data word and instruction immediate finds these numbers only as unrelated model ids, unreferenced data and two
  assert line numbers. A seventh "Info" category was left out. The settings framework draws its padlock over them.

## Open questions

Open questions for this area are in [UNKNOWNS.md](UNKNOWNS.md#global_settings) (U-GS-1).
