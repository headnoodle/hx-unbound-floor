# Floor research: task map

Where to look before building a Helix Floor feature on firmware 3.80.0. Each section below is one kind of change: the
note sections to read, the hook points and free resources to use, the rules and stock traps, and the open questions
that could change the plan ([UNKNOWNS.md](UNKNOWNS.md), IDs `U-<AREA>-n`). The notes hold the facts and their
confidence tags; this page only points at them, so check the tag in the note before relying on a fact. The rules that
apply to every feature and a glossary are at the end.

| I want to ... | Section |
|---|---|
| add a global setting, a settings page or a category | [Global settings](#global-settings) |
| draw something, or add or change a view, layer or overlay | [Screens, views, layers, overlays](#screens-views-layers-overlays) |
| change how a knob steps a value, or the model browser | [Knobs, parameters, model browser](#knobs-parameters-model-browser) |
| add a footswitch function, or change LED rings or scribble strips | [Footswitches, LED rings, scribble strips](#footswitches-led-rings-scribble-strips) |
| drive a target from a pedal, snapshot or tempo, or read the tuner or meters | [Controllers, snapshots, tempo, tuner, meters](#controllers-snapshots-tempo-tuner-meters) |
| add an editor (USB) command or write a host tool | [Editor (USB) commands](#editor-usb-commands) |
| send new data to a DSP or change DSP code | [DSP messages and DSP code](#dsp-messages-and-dsp-code) |
| add a DSP model, or change block placement and DSP cost | [Models, block placement, DSP cost](#models-block-placement-dsp-cost) |
| keep feature data on the eMMC | [Storing data on the eMMC](#storing-data-on-the-emmc) |
| load, save, build or edit presets | [Presets: load, save, format](#presets-load-save-format) |
| receive or send MIDI | [MIDI](#midi) |
| control a Powercab, DT amp or Variax | [L6 Link and Variax](#l6-link-and-variax) |
| add pictures, glyphs or a font | [Pictures and fonts](#pictures-and-fonts) |
| decide where feature code runs: tasks, timers, locks, free RAM | [Running feature code](#running-feature-code) |
| make an image that installs and boots | [Installable and bootable images](#installable-and-bootable-images) |

## Global settings

- **Read:** [global_settings.md, Key facts](global_settings.md#key-facts) (stores, record layout, limits, saving,
  resets, spare IDs, the category grid and page tables); [storage.md, What the stores hold](storage.md#what-the-stores-hold)
  (which Globals file keeps each set, appGlobalParams); [editor_protocol.md, Command groups](editor_protocol.md#command-groups)
  (globals get / set, backup 0x55, restore 0x56); [screens.md, The shared 6-knob panel](screens.md#the-shared-6-knob-panel).
- **Hooks:** setter `0x2814f448` (stores the value, marks the store dirty), write call `0x28150914` (with a source),
  step `0x28150cb0`; the four category switches: slot -> ID `0x280c2cd8`, knob turn `0x280c3b08`, knob press
  `0x280c3738`, repaint `0x280c31f8`; page tables (u16 IDs, six per page, `0x17e` = empty) and page counts
  `0x280c3e74`; limits `0x2814ea2c`.
- **Free:** spare IDs 57..63, 74, 118..125, 129..132 (saved, restored and carried by the editor backup); page slots:
  Ins/Outs 5, Preferences 4, Displays 2, MIDI/Tempo 1 (Footswitches and EXP Pedals are full); the unused "Info"
  pictures 690 / 691 (grid) and 435 (panel) for a seventh category.
- **Rules and traps:** limits come only from `0x2814ea2c`, at boot and on Restore Global Settings; anything marked
  dirty before the boot's clear at `0x281514a4` is forgotten; an install's first boot deletes Globals files 0-2 and
  4-7 ([global_settings.md](global_settings.md#key-facts)), and how the settings framework keeps its values across an
  install is in [storage.md](storage.md#what-the-stores-hold); a restore must carry only IDs that belong to each set.
- **Unknowns:** [U-GS-1](UNKNOWNS.md#u-gs-1) (HX Edit's own backup file and the spare IDs).

## Screens, views, layers, overlays

- **Read:** [ui.md, Screen, render task, views](ui.md#screen-render-task-views) (render task, buffer flip, node
  pools, the eight views); [ui.md, Drawing and widgets](ui.md#drawing-and-widgets);
  [ui.md, Repaints and recipes](ui.md#repaints-and-recipes); [screens.md, Node map](screens.md#node-map);
  [screens.md, The shared 6-knob panel](screens.md#the-shared-6-knob-panel); [screens.md, Menu (layer 2)](screens.md#menu-layer-2);
  [screens.md, Hook points](screens.md#hook-points); [fonts.md, Drawing text from a feature](fonts.md#drawing-text-from-a-feature);
  [pictures.md, Loading and drawing](pictures.md#loading-and-drawing).
- **Hooks:** register a view `0x2808a974`, layer `0x2808a9d0`, overlay `0x2808aa2c`; show / hide `0x2808a854` /
  `0x2808a8b4` / `0x2808a914`; wrap a node's paint pointer (node+4) to draw over a view; shared layer paint
  `0x28090090`; repaint `0x2808a060(view, layer)` / `0x2808a0ac()`; a global key or knob listener with `0x2808c1a4`
  (from a hook at the end of app init `0x280933bc`); short messages `0x280cd194(text, ms)`; the yes / no popup
  `0x28092d4c` / `0x28092d9c`; a Menu entry on knob 4 (`0x280c7994`, `0x280c7928`); block inspector value text and
  titles ([screens.md](screens.md#hook-points)); home grid data `0x2818c104` ([ui.md](ui.md#hook-points)).
- **Free:** 55 views, 9 layers and 12 overlays left in the node pools; Menu knob 4; a free knob column on a layer.
- **Rules and traps:** both buffers hold the same picture when a paint starts, but after a view change the screen
  starts black, so drawn-over content must draw itself again; the render task paints only the first shown node in
  registration order, so hide the node in `0x2818523c` before showing a feature layer; hold the GUI mutex while
  touching widgets; the render task must not wait for the HelixCore lock ([kernel.md](kernel.md#where-to-run-feature-code));
  an HX Edit session takes over and later restores the title ([editor_protocol.md](editor_protocol.md#key-facts),
  session lock); under Preset Spillover only the path in `0x28093ed0` is shown and edited.
- **Unknowns:** [U-UI-4](UNKNOWNS.md#u-ui-4), [U-SCR-6](UNKNOWNS.md#u-scr-6) (untested screen recipes),
  [U-SCR-1](UNKNOWNS.md#u-scr-1) (what the unit shows), [U-SCR-5](UNKNOWNS.md#u-scr-5), [U-FONT-1](UNKNOWNS.md#u-font-1).

## Knobs, parameters, model browser

- **Read:** [ui.md, The knob step and the filter hook](ui.md#the-knob-step-and-the-filter-hook) (the knob path,
  `setting_step` arguments, the detent, the hook frame and the stack-argument rule);
  [helixcore.md, The lock and the calling pattern](helixcore.md#the-lock-and-the-calling-pattern);
  [helixcore.md, Parameters, bypass, IR, tempo and selection](helixcore.md#parameters-bypass-ir-tempo-and-selection);
  [screens.md, Block inspector (layer 1)](screens.md#block-inspector-layer-1); [ui.md, Other screens](ui.md#other-screens)
  (the model browser and its hook); [dsp_flow.md, Type limits and the cost cap](dsp_flow.md#type-limits-and-the-cost-cap)
  (the browser's availability pass).
- **Hooks:** the call to `setting_step` at `0x2814ae34` inside `core_stepParam` (the repo's IR / NAM filter patches
  the 8-byte window at `0x2814ae30`); value text sites `0x280ad36c` / `0x280ad4c8` and title 2 at `0x280ac1b4`
  ([screens.md](screens.md#hook-points)); the browser hook at `0x2814baea`; model column look `0x280c9798` /
  `0x2814786c`; swapping a model ([helixcore.md](helixcore.md#hook-points)).
- **Rules and traps:** the detent counter `0x282c61d4` is shared by all knobs (one step per 4 counts), so a wrapper
  that calls `setting_step` again must pass detent 0; a wrapper that pushes must copy the three stack arguments; do not
  take the IR mutex there (the core lock is held); a BL from there cannot reach the local-SRAM caves, so jump through
  an SDRAM relay; editor, preset and snapshot changes take other paths and are not filtered.
- **Unknowns:** [U-UI-4](UNKNOWNS.md#u-ui-4) (browser hiding and knob-step advice not built),
  [U-SCR-2](UNKNOWNS.md#u-scr-2), [U-UI-7](UNKNOWNS.md#u-ui-7).

## Footswitches, LED rings, scribble strips

- **Read:** [footswitches.md](footswitches.md#key-facts) (The model, Functions and footswitch modes, Pressing,
  touching, holding, Painting); [footswitches.md, Hook points](footswitches.md#hook-points);
  [panel.md, LED rings (type 3)](panel.md#led-rings-type-3); [panel.md, Scribble strips (type 2)](panel.md#scribble-strips-type-2);
  [panel.md, Hook points](panel.md#hook-points); [ui.md, Panel MCU: LED rings and scribble strips](ui.md#panel-mcu-led-rings-and-scribble-strips);
  [ui.md, Input](ui.md#input) (event classes and codes).
- **Hooks:** assign a block `0x280bf734`; saved label / colour / momentary setters and the editor commands 0x38..0x3E;
  temporary text and colour `0x2808a420`, `0x2808a524`, `0x2808a17c` with mode `0x2808a1d8`; the strip style setters
  ([panel.md](panel.md#hook-points)); a new switch action through an unused type at `0x28185324 + 4 + 2*fs` and the
  dispatch at `0x280b7a74`; a class-1 listener to watch every switch and touch event.
- **Free:** unused switch types (for example 0x15) and the do-nothing entries for 0xb / 0xc; the strip icon slots,
  the inverted flag, font 4 and blink modes 6 / 10 (suggestions, see [panel.md](panel.md#hook-points)).
- **Rules and traps:** stock code repaints on every refresh, so re-apply after `0x280b41cc` / `0x280b6238`, and
  `0x280b5b38` rewrites the function table; the stomp painter counts stomp switches (view +0xb0); the TAP ring (ring
  11) belongs to task 29 while its flash flag is set (call `0x280dd73c` first); style setters take effect only with the
  next text or icon setter for the same strip; send ring numbers 0..11 only; the hold time, key scan and touch
  threshold are fixed in the panel image.
- **Unknowns:** [U-FS-1](UNKNOWNS.md#u-fs-1), [U-PNL-3](UNKNOWNS.md#u-pnl-3), [U-UI-3](UNKNOWNS.md#u-ui-3) (blink
  period), [U-PNL-1](UNKNOWNS.md#u-pnl-1), [U-UI-2](UNKNOWNS.md#u-ui-2) (touch codes), [U-FS-2](UNKNOWNS.md#u-fs-2),
  [U-UI-7](UNKNOWNS.md#u-ui-7) (colour family), [U-PNL-2](UNKNOWNS.md#u-pnl-2) (brightness).

## Controllers, snapshots, tempo, tuner, meters

- **Read:** [controllers.md, Key facts](controllers.md#key-facts), [Expression pedals](controllers.md#expression-pedals),
  [Command Center](controllers.md#command-center), [Hook points](controllers.md#hook-points);
  [snapshots.md, Key facts](snapshots.md#key-facts), [Tempo](snapshots.md#tempo), [Looper](snapshots.md#looper),
  [Hook points](snapshots.md#hook-points); [tuner_meters.md, Tuner](tuner_meters.md#tuner),
  [I/O level meters](tuner_meters.md#io-level-meters), [Hook points](tuner_meters.md#hook-points);
  [helixcore.md, Notices](helixcore.md#notices).
- **Hooks:** `ctrl_apply 0x280a7950` drives any assigned target; assignment creators `0x280a8d68` / `0x280a83dc` /
  `0x280a8730`; a class-6 listener sees every pedal value; a virtual pedal `0x2808c140`; Command Center slot
  `0x280a2020`; snapshot recall `0x280db1ec(0x2818dbdc, n)`; tempo through `0x28150914` inside the bracket
  `0x28148154`; tuner `0x2813afbc` / `0x2813b048`; meter floats at +0x5c / +0xa8 and `0x2814c1a8`.
- **Rules and traps:** a bypass wait is stored as twice the wanted ms; do not hold the snapshot model mutex when
  recalling; the core keeps one tuner callback (a feature's replaces the overlay's); the tuner overlay turns every
  meter off, and meters a feature subscribed must be re-enabled after each preset load; pedal calibration changes are
  RAM only.
- **Unknowns:** [U-CTL-1](UNKNOWNS.md#u-ctl-1), [U-SNAP-1](UNKNOWNS.md#u-snap-1), [U-TUN-1](UNKNOWNS.md#u-tun-1),
  [U-CORE-2](UNKNOWNS.md#u-core-2), [U-SCR-3](UNKNOWNS.md#u-scr-3), [U-SCR-4](UNKNOWNS.md#u-scr-4).

## Editor (USB) commands

- **Read:** [editor_protocol.md, Key facts](editor_protocol.md#key-facts) (layers, framing, the stream layer and
  heartbeats, services, async commands, one piece per sync request, free ids, the session lock, the repo precedent,
  adding a command); [editor_protocol.md, Command groups](editor_protocol.md#command-groups);
  [m0_usb.md, Inter-core mailboxes and channels](m0_usb.md#inter-core-mailboxes-and-channels);
  [kernel.md, Where to run feature code](kernel.md#where-to-run-feature-code).
- **Hooks:** the registration chain at `0x280ee594`; register `0x280ee19c(id, &{validator, sync, async})`; reply
  helpers `0x280ed960`, `0x280edbc4`, `0x280edac0`; async completion `0x280edcf8`; the command table `0x281c927c`.
- **Free:** command ids 0x13, 0x1D, 0x1F, 0x20, 0x26, 0x2C, 0x36, 0x37 (the repo uses 0x4F-0x52); put a
  sub-operation key in the params so later features need no new id.
- **Rules and traps:** a sync request must fit one piece (512 bytes on the editor service, 1024 on the librarian),
  and the validator sees only the first piece; long work goes to the Requests worker (task 31); a host must read the
  notify stream, set HBREQ in its SYN, and send 0xFE after every 0xFF; do not go past id 0x7B; for a live test write
  the handler words before the validator word.
- **Unknowns:** [U-ED-1](UNKNOWNS.md#u-ed-1), [U-ED-2](UNKNOWNS.md#u-ed-2), [U-ED-3](UNKNOWNS.md#u-ed-3).

## DSP messages and DSP code

- **Read:** [dsp_messages.md, Key facts](dsp_messages.md#key-facts) (layers, framing, what each type does);
  [The resource cache](dsp_messages.md#the-resource-cache); [Type 0x21 sub-commands](dsp_messages.md#type-0x21-sub-commands);
  [The IR path](dsp_messages.md#the-ir-path) (slot bounds, and what a NAM-load message would need);
  [dsp_core.md, Handlers for the types the ARM sends](dsp_core.md#handlers-for-the-types-the-arm-sends);
  [The host link](dsp_core.md#the-host-link); [The link between the two DSPs](dsp_core.md#the-link-between-the-two-dsps);
  [Rendering and the block calling convention](dsp_core.md#rendering-and-the-block-calling-convention);
  [Class hook functions](dsp_core.md#class-hook-functions); [Heaps](dsp_core.md#heaps);
  [Class registry and the parameter map](dsp_core.md#class-registry-and-the-parameter-map); [DSP SDRAM map](dsp_core.md#dsp-sdram-map).
- **Hooks:** the app wrappers `0x28116710..0x2811684c` into the DSP manager; the IR sender `0x2809be54` (both DSPs,
  same locks); a new branch in the DSP's type 0x21 handler (unknown subs answer -3, so a new sub such as 0xF2 is free).
- **Free memory:** `DM 0x2F4202..0x2FFFFF` (48,638 words, a candidate until [U-DSP-1](UNKNOWNS.md#u-dsp-1) is
  checked); `DM 0x30DAC0..` is unused on stock (the repo's NAM build moves heap H5 there); SDRAM above `0x135DF30` if
  the part is 128 MB ([U-DSP-2](UNKNOWNS.md#u-dsp-2)).
- **Rules and traps:** the resource cache is ARM-managed and compacted, so a feature cannot keep data there; data
  past the `0x1000`-word value buffer must be chunked; IR slots stop at 127 on both sides; the DSP's reply write waits
  for ever while its outgoing ring is full and neither side has time-outs, so keep the ARM's DSP receive path free of
  blocking; a new primitive id needs a free record inside the first 202 (nothing can be appended); never send an
  audio (type 1) link frame to DSP 0, which has no audio receive ring: a return path from DSP 1 needs a new frame type.
  Custom ISA kernels: keep register-relative offsets within the stock range (a large one reads 0 on the chip), wrap
  any `FLUSH CACHE` in MODE2 CADIS as stock does (a bare one froze the unit), and budget external-port DMA at about
  27 cycles a word, not a bus rate ([dsp_core.md, Running custom ISA code on the
  DSP](dsp_core.md#running-custom-isa-code-on-the-dsp)); the simulator shows none of these.
- **Unknowns:** [U-DSP-1](UNKNOWNS.md#u-dsp-1), [U-DSP-2](UNKNOWNS.md#u-dsp-2), [U-DSP-4](UNKNOWNS.md#u-dsp-4) .. [U-DSP-10](UNKNOWNS.md#u-dsp-10), [U-MSG-1](UNKNOWNS.md#u-msg-1),
  [U-MSG-2](UNKNOWNS.md#u-msg-2), [U-MDB-2](UNKNOWNS.md#u-mdb-2).

## Models, block placement, DSP cost

- **Read:** [model_db.md, Entry 4: the model database](model_db.md#entry-4-the-model-database);
  [Entry 5: the graph library](model_db.md#entry-5-the-graph-library); [Root graphs and fx slot budgets](model_db.md#root-graphs-and-fx-slot-budgets);
  [Counts and headroom](model_db.md#counts-and-headroom); [How to add a model](model_db.md#how-to-add-a-model);
  [dsp_flow.md, Key facts](dsp_flow.md#key-facts) (the fx records); [Type limits and the cost cap](dsp_flow.md#type-limits-and-the-cost-cap);
  [helixcore.md, Setting or swapping a block's model](helixcore.md#setting-or-swapping-a-blocks-model);
  [preset_format.md, Unknown keys, unknown models and over-budget paths](preset_format.md#unknown-keys-unknown-models-and-over-budget-paths-stock-380).
- **Hooks:** `0x281388c8` sets a model with every check and notice; the place pre-check `0x2813ec30`; the cost test
  `0x28135070`; Table 1 `0x2813520c`.
- **Free:** Entry 4 211,980 bytes, Entry 5 3,513,292 bytes; Blob 0 99,124 spare words once the object heap is moved
  (29 models with the repo's cloning); 31 unused registry ids (`0x50` among them).
- **Rules and traps:** only append to Entries 4 and 5 and follow the rules in How to add a model; per DSP at most 2
  amps, 2 legacy cabs and 2 cab / IR units, one looper across both DSPs; each DSP's cost stays at or below 9000 in a
  preset meant for stock firmware; Table 1 ships unsorted; anything that sets a model into an occupied position calls
  the pre-check first; on stock firmware a preset with an unknown model loads as an empty preset.
- **Unknowns:** [U-MDB-1](UNKNOWNS.md#u-mdb-1), [U-MDB-2](UNKNOWNS.md#u-mdb-2), [U-MDB-3](UNKNOWNS.md#u-mdb-3),
  [U-FLOW-1](UNKNOWNS.md#u-flow-1), [U-FLOW-2](UNKNOWNS.md#u-flow-2), [U-ED-2](UNKNOWNS.md#u-ed-2).

## Storing data on the eMMC

- **Read:** [storage.md, Key facts](storage.md#key-facts) (the store mechanism and its calls, the eMMC map, the
  unused range, the registry); [What the stores hold](storage.md#what-the-stores-hold);
  [Boot resets](storage.md#boot-resets); [The power-cut fault in the repair path](storage.md#the-power-cut-fault-in-the-repair-path);
  [update_and_boot.md, For builds and recovery](update_and_boot.md#for-builds-and-recovery).
- **Hooks:** store set-up `0x2811268c` (or `0x281125ec` with a cache of your own); open `0x28112020`, read, write,
  seek, close / commit, delete ([storage.md](storage.md#key-facts)); the registry `0x280ea374`.
- **Free:** eMMC sectors `0x3b7607..0x3fffff` (about 145 MiB, read as zeros); not sectors `0x1927c..0x1cfbc` (partly
  written by a test build), and sector `0x400000` and up is the repo's picture store.
- **Rules and traps:** a store has no data checksum (add your own); a zeroed range is a valid empty store; load a new
  store at boot after the reset handler, because a factory IR restore runs late (inferred); any reset that restores IRs wipes all
  128 slots, NAM captures included; the repair path has a power-cut fault (the fix is shown in emulation only); read-scan
  the range before the first write; every build entry must fit its partition.
- **Unknowns:** [U-STO-1](UNKNOWNS.md#u-sto-1) .. [U-STO-6](UNKNOWNS.md#u-sto-6).

## Presets: load, save, format

- **Read:** [preset_format.md, The container](preset_format.md#the-container), [The sections](preset_format.md#the-sections),
  [Unknown keys, unknown models and over-budget paths](preset_format.md#unknown-keys-unknown-models-and-over-budget-paths-stock-380);
  [preset_load_save.md, Entry points](preset_load_save.md#entry-points), [Locks and bookkeeping](preset_load_save.md#locks-and-bookkeeping-0x28106e50),
  [Saving](preset_load_save.md#saving), [When files are written](preset_load_save.md#when-files-are-written),
  [The "edited" flag](preset_load_save.md#the-edited-flag), [Stock issues](preset_load_save.md#stock-issues-a-feature-or-editor-should-not-trigger),
  [Hook points](preset_load_save.md#hook-points); [helixcore.md, Applying a preset to a DSP](helixcore.md#applying-a-preset-to-a-dsp).
- **Hooks:** `preset_load 0x28104484(setlist, preset)`; save with `0x280dbd18` then `0x28104618`; the section
  writers and readers in [preset_format.md, Hook points](preset_format.md#hook-points).
- **Rules and traps:** the three stock issues (outputs muted after a failed load with a pending MIDI snapshot, the
  save-as lock order, librarian swap then "save to current"); do not add keys; a preset file written by any other path
  needs that slot's raw cache deleted; "load failed" does not report parse errors; there is no undo in the firmware.
- **Unknowns:** [U-PLS-1](UNKNOWNS.md#u-pls-1), [U-PLS-2](UNKNOWNS.md#u-pls-2), [U-PLS-3](UNKNOWNS.md#u-pls-3).

## MIDI

- **Read:** [midi.md, Ports and objects](midi.md#ports-and-objects), [Input](midi.md#input), [Output](midi.md#output),
  [Clock in](midi.md#clock-in), [Hook points](midi.md#hook-points); [snapshots.md, Tempo](snapshots.md#tempo);
  [m0_usb.md, USB MIDI both ways](m0_usb.md#usb-midi-both-ways).
- **Hooks:** the CC map's table at `0x280c7dac` or a catch in `0x280c8720`; send with `0x280c8c18`, `0x281111ac` /
  `0x281111ec` or `0x28111040` (SysEx); a clock listener `0x2809cc18(3, cb, node)`; the clock BPM ring `0x28195684`;
  each port's clock tracker state ([ui.md](ui.md#hook-points)).
- **Rules and traps:** MIDI handling runs in the receiving task (22 for DIN, 4 for USB) with the MIDI mutex held:
  defer UI work with `app_postWork`; the MIDI mutex comes first in the lock order.
- **Unknowns:** [U-MIDI-1](UNKNOWNS.md#u-midi-1), [U-SNAP-1](UNKNOWNS.md#u-snap-1), [U-UI-6](UNKNOWNS.md#u-ui-6).

## L6 Link and Variax

- **Read:** [peripherals.md, L6 Link](peripherals.md#l6-link), [Powercab Plus over L6 Link](peripherals.md#powercab-plus-over-l6-link),
  [DT25 / DT50 over L6 Link](peripherals.md#dt25--dt50-over-l6-link), [Variax](peripherals.md#variax),
  [Variax on DSP 0](peripherals.md#variax-on-dsp-0), [Hook points](peripherals.md#hook-points);
  [dsp_core.md, Digital output (S/PDIF / AES3)](dsp_core.md#digital-output-spdif--aes3).
- **Hooks:** wrap the app callback slot `0x28082680` to see every unit report; push settings with `0x280c44fc` /
  `0x280c5480`; send any Line 6 SysEx with `0x1000777c`; the unit list at `0x28082540`; a Powercab's master volume
  is class `01` idx `09`; Variax sends through `0x281111ac(0x28196e0c, ...)`.
- **Rules and traps:** a setting write with source `0x10` is taken as coming from a unit and is not sent back, so a
  feature uses another source; the link carries about 12,000 bytes a second; keep each command-5 block within
  `0x100` words; read the receive buffer with the message length; with Remote Off nothing is sent; a cab's knob does
  not move after a remote volume write.
- **Unknowns:** [U-PER-1](UNKNOWNS.md#u-per-1), [U-PER-2](UNKNOWNS.md#u-per-2), [U-PER-4](UNKNOWNS.md#u-per-4) .. [U-PER-7](UNKNOWNS.md#u-per-7),
  [U-DSP-8](UNKNOWNS.md#u-dsp-8), [U-CORE-1](UNKNOWNS.md#u-core-1).

## Pictures and fonts

- **Read:** [pictures.md, Format](pictures.md#format), [Loading and drawing](pictures.md#loading-and-drawing),
  [Capacity](pictures.md#capacity), [Adding pictures](pictures.md#adding-pictures), [Hook points](pictures.md#hook-points);
  [fonts.md, Glyph format](fonts.md#glyph-format), [Drawing text from a feature](fonts.md#drawing-text-from-a-feature),
  [Adding glyphs](fonts.md#adding-glyphs), [Hook points](fonts.md#hook-points).
- **Hooks:** open an item `0x2808af14`; the stock widget's record-to-item step `0x2808e604`; name lookup
  `0x2808b31c`; draw text `0x2808c760`, measure `0x2808c4d0`; graphics init `0x2808afc0`.
- **Free:** Entry 8 5,432 bytes (113 records), Entry 9 1,897,156 bytes; glyph slots `0x01..0x1f` except `0x0a` /
  `0x0d`, and `0x7b..0x7f`; unused stock pictures can be overwritten at the same size.
- **Rules and traps:** every entry must fit its partition (an oversized picture entry has overwritten user data);
  the pixel window is a fixed 16 MiB and the font tables follow it.
- **Unknowns:** [U-PIC-1](UNKNOWNS.md#u-pic-1), [U-PIC-2](UNKNOWNS.md#u-pic-2), [U-PIC-3](UNKNOWNS.md#u-pic-3),
  [U-FONT-1](UNKNOWNS.md#u-font-1), [U-FONT-2](UNKNOWNS.md#u-font-2).

## Running feature code

- **Read:** [kernel.md, Where to run feature code](kernel.md#where-to-run-feature-code);
  [What is safe from where](kernel.md#what-is-safe-from-where) (who holds which lock, the lock order);
  [Waiting and locking](kernel.md#waiting-and-locking); [Timers and deferred work](kernel.md#timers-and-deferred-work);
  [The tasks](kernel.md#the-tasks); [Faults and the log](kernel.md#faults-and-the-log);
  [memory.md, Key facts](memory.md#key-facts) and [Running a build from RAM](memory.md#running-a-build-from-ram);
  [m0_usb.md, What a feature could use](m0_usb.md#what-a-feature-could-use);
  [helixcore.md, Which task calls what](helixcore.md#which-task-calls-what).
- **Hooks:** `app_postWork 0x28092fac`; an app event queue listener `0x280f823c`; task create `0x10088cb4` and start
  `0x100896cc`; sleep `0x1008971c`; micros `0x10009bcc`; a software timer `0x10009b9c`; TIMER2 / TIMER3 through
  `0x10009ab4` and `0x10009934`; the log `0x28109430`.
- **Free:** 3 task slots; the segment-1 tail `0x1008ba38..0x10092000`; SDRAM `0x29900000..0x2a000000`; M0 RAM
  `0x20009970..0x2000be00` (static read); TIMER2 and TIMER3; IPC channel 5; one M0 thread slot.
- **Rules and traps:** take locks in the order MIDI, listener, preset, HelixCore, DSP manager / port; no wait has a
  time-out and there is no priority inheritance or time slicing; never block in a DSP receive callback or a
  TaskManager job; keep interrupt handlers and critical sections well under 10 us; no FPU in a feature's interrupt
  handler; a task priority never above 65; leave `0x10089a38..0x1008ba38` (the DSP link frame buffers) alone; a fault
  is a silent freeze and there is no watchdog, so check progress through the log ring or memory read-backs.
- **Unknowns:** [U-KER-1](UNKNOWNS.md#u-ker-1), [U-KER-2](UNKNOWNS.md#u-ker-2), [U-M0-6](UNKNOWNS.md#u-m0-6),
  [U-M0-7](UNKNOWNS.md#u-m0-7), [U-MEM-1](UNKNOWNS.md#u-mem-1).

## Installable and bootable images

- **Read:** [update_and_boot.md](update_and_boot.md#key-facts) (The partition header, How an install writes a
  partition, What the boot checks, A boot failure, Which copy runs);
  [For builds and recovery](update_and_boot.md#for-builds-and-recovery); [storage.md, Key facts](storage.md#key-facts)
  (partition caveats); [memory.md, Key facts](memory.md#key-facts) (the boot state word);
  [panel.md, Chip and image](panel.md#chip-and-image) (the panel image's version word);
  [pictures.md, Capacity](pictures.md#capacity).
- **Rules and traps:** keep Entry 1 stock (the fallback copy); every partition header keeps Entry 0's version word;
  Entry 0's image stays at or under `0x400000` bytes and its internal CRC is correct; every entry fits its partition;
  a changed panel image gets a new version word; the power-on reset combinations and factory modes erase user data
  and are never used as checks.
- **Unknowns:** [U-BOOT-1](UNKNOWNS.md#u-boot-1) .. [U-BOOT-4](UNKNOWNS.md#u-boot-4), [U-PIC-1](UNKNOWNS.md#u-pic-1),
  [U-PIC-2](UNKNOWNS.md#u-pic-2), [U-MEM-1](UNKNOWNS.md#u-mem-1).

## Rules for every feature

- Addresses are firmware 3.80.0. Main-program code addresses are Thumb: even, add 1 to call.
- Check the confidence tag of a fact in its note: [verified on a unit], [verified offline] or inferred; the inferred
  claims are indexed in [UNKNOWNS.md](UNKNOWNS.md#tier-2-believed-not-confirmed).
- Lock order: MIDI, listener, preset, HelixCore, DSP manager / port ([kernel.md](kernel.md#what-is-safe-from-where)).
- Run short work through `app_postWork`; never block in DSP receive callbacks, TaskManager jobs or interrupt handlers
  ([kernel.md](kernel.md#where-to-run-feature-code)).
- Write settings with a source other than `0x10` when the change should reach linked units
  ([peripherals.md](peripherals.md#l6-link)).
- Keep each DSP's cost at or below 9000 in presets meant for stock firmware, and call the place pre-check before
  setting a model ([dsp_flow.md](dsp_flow.md#type-limits-and-the-cost-cap)).
- Every build entry fits its partition, Entry 1 stays stock, every header keeps Entry 0's version word
  ([update_and_boot.md](update_and_boot.md#for-builds-and-recovery)).
- The power-on reset combinations, demo mode and the factory modes erase user data: never use them as checks
  ([memory.md](memory.md#key-facts)).
- A fault freezes the M4 with no watchdog: test risky code from RAM first ([memory.md](memory.md#running-a-build-from-ram)).

## Glossary

- **Entry n**: an entry of the `.hxf` update file and its eMMC partition. Entry 0: the main program (M4 app and
  kernel, plus the M0 image); Entry 1: a second copy of the main program, the fallback; Entry 2: the DSP program both
  SHARCs boot; Entry 3: the front-panel MCU image; Entry 4: the model database; Entry 5: the graph library; Entry 8:
  the picture index; Entry 9: the picture pixels (fonts included); Entries 10-14: factory images
  ([storage.md](storage.md#key-facts)).
- **Segments of Entry 0** (FINDINGS, "Main program (Entry 0)"): seg0 `0x10000000` (local SRAM bank 0: reset code and
  drivers), seg1 `0x10088a30` (the RTOS; its free tail is in [memory.md](memory.md#key-facts)), seg2 `0x28000000`
  (SDRAM: the app), seg3 `0x20000000` (the M0 image, [m0_usb.md](m0_usb.md)).
- **Thumb +1**: main-program code addresses are written even; a call or a function pointer adds 1.
- **ARM, M4, M0, DSP**: the main processor's Cortex-M4 core runs the app and kernel (the "ARM" in the notes); its
  Cortex-M0 core runs USB ([m0_usb.md](m0_usb.md)); two ADI SHARC DSPs (DSP 0 and DSP 1) run Entry 2
  ([dsp_core.md](dsp_core.md)); the front panel has its own MCU ([panel.md](panel.md)).
- **SHARC address spaces**: `sw:` short-word addresses of the VISA code; `DM` normal-word (32-bit) data addresses,
  SDRAM from `DM 0x200000`; `PM` program memory; an ISA code address P is `sw:` 0x100000 + 3 x (P - 0x80000)
  ([dsp_core.md](dsp_core.md)).
- **HelixCore, core lock**: the engine object between the UI and the DSPs and its recursive lock `dsp_model_lock`
  ([helixcore.md](helixcore.md)); **appDsp, flow, fx record**: the ARM's per-DSP block layer ([dsp_flow.md](dsp_flow.md)).
- **Stores**: the fixed-slot eMMC file stores (`rJFS` in the firmware's file names); the registry holds 0 Globals,
  1 IR, 2 Presets, 3 Raw Presets, 4 Factory Presets, 5 Setlists, 6 Factory Setlists; Globals file 1 is the main
  settings store and file 3 the setlist names ([storage.md](storage.md#key-facts)).
- **Views, layers, overlays**: the three kinds of UI node; a view is a full screen, a layer the editing screen with
  the 6-knob panel, an overlay drives the scribble strips and LEDs ([ui.md](ui.md#screen-render-task-views)).
- **Source**: the number every setting write carries; `0x10` means "from a linked unit"
  ([peripherals.md](peripherals.md)); 5 is the editor ([editor_protocol.md](editor_protocol.md#command-groups)).
