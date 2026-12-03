# Floor research index

Notes on the Helix Floor's firmware 3.80.0 (`Helix_Floor_v3.80.0_0x7d01f5efb.hxf`), one per part of the system, for
anyone writing a feature. They carry addresses, sizes, layouts and what things do in our own words, never Line 6 code
or data (see [CONTRIBUTING.md](../../../CONTRIBUTING.md)). The dated log of experiments stays in
[FINDINGS.md](../FINDINGS.md).

**Start here:** [MAP.md](MAP.md) says, for each kind of feature, which note sections to read, which hook points, free
IDs and free memory to use, which stock traps to avoid and which questions are still open. [UNKNOWNS.md](UNKNOWNS.md)
lists every open question (with what it blocks and how to check it) and indexes the inferred claims.

| Note | Covers |
|---|---|
| [MAP.md](MAP.md) | start here: each kind of feature work, with the sections, hooks, free resources, traps and open questions that apply |
| [UNKNOWNS.md](UNKNOWNS.md) | every open question (`U-<AREA>-n`: what it blocks, how to check it) and an index of the inferred claims |
| [memory.md](memory.md) | segments, stacks, free RAM (incl. the segment-1 tail, checked on a unit), the boot state word, running from RAM |
| [global_settings.md](global_settings.md) | the settings store, records and limits, saving, resets, the category grid and page tables |
| [editor_protocol.md](editor_protocol.md) | the USB editor protocol: transport, framing, the command table, free command IDs, IR commands |
| [storage.md](storage.md) | the eMMC map, the fixed-slot stores, IR files, presets and IRs, what each reset wipes |
| [dsp_messages.md](dsp_messages.md) | ARM -> DSP messages, the resource cache, the IR load / clear path on both sides, slot bounds |
| [dsp_flow.md](dsp_flow.md) | the ARM's flow layer: slots, routing rows, the 16 fx slots, block placement rules, the cost cap, input impedance |
| [dsp_core.md](dsp_core.md) | the DSP side: the external code, the message loop and handlers, heaps, the SDRAM map, the event queue |
| [ui.md](ui.md) | render loop and buffer flip, views and layers, events and key codes, widgets, the knob step, the model browser |
| [footswitches.md](footswitches.md) | per-preset footswitch functions, labels and colours, the press chain, LED rings and scribble strips |
| [controllers.md](controllers.md) | controller assignments, expression pedals, the Command Center |
| [midi.md](midi.md) | MIDI ports, input path and settings, the CC map, Program Change, sending |
| [snapshots.md](snapshots.md) | snapshots, tempo and tap, the looper's entry points |
| [tuner_meters.md](tuner_meters.md) | the tuner's note and cents, the I/O level meters |
| [panel.md](panel.md) | the front-panel MCU (Entry 3): the link to the main program, LED ring modes, buttons, touch pads and encoders, the scribble-strip displays |
| [pictures.md](pictures.md) | the picture store (Entries 8 / 9): format, loading, capacity, adding pictures |
| [fonts.md](fonts.md) | the five fonts, the glyph format, drawing and measuring text, adding glyphs |
| [preset_format.md](preset_format.md) | the preset file and editor blob: container, every section and key, raw presets, unknown keys and models |
| [model_db.md](model_db.md) | the model database (Entry 4) and graph library (Entry 5): layouts, budgets, headroom, adding a model |
| [peripherals.md](peripherals.md) | L6 Link (Powercab, DT), Variax, Global EQ, digital audio I/O, favorites, the tempo screen |
| [helixcore.md](helixcore.md) | the HelixCore engine: the core object and block records, the lock and notice pattern, applying presets, setting models and parameters |
| [preset_load_save.md](preset_load_save.md) | every preset load and save path, their order, locks and file writes, the "edited" flag, three stock issues to avoid |
| [screens.md](screens.md) | the shared 6-knob panel, every view / layer / overlay, the block inspector, the Menu, Bypass Assign, the footswitch edit screen |
| [kernel.md](kernel.md) | the RTOS: 10 us tick, scheduler, tasks, locks, timers, interrupts, where to run feature code |
| [m0_usb.md](m0_usb.md) | the M0 core: USB audio / MIDI / editor pipe, the inter-core mailboxes, what a feature can use |
| [update_and_boot.md](update_and_boot.md) | how an install writes and commits a partition, the boot header check, boot failures, Entry 0 and Entry 1, rules for builds |
| [addresses/](addresses/) | the full high-confidence address lists per area: an index, not re-checked entry by entry |

## How to read them

- Addresses are firmware 3.80.0. Main-program (Entry 0) addresses are Thumb code addresses: even, add 1 to call.
  DSP addresses (Entry 2) say which SHARC address space they are in.
- Every claim is tagged, as the [ROADMAP](../../../ROADMAP.md) asks:
  - **[verified on a unit]**: tested on a Helix Floor (which test is named);
  - **[verified offline]**: read directly from the code (disassembly, decompiler, emulation);
  - **[inferred]**: a strong inference from the code and how it is used, not checked further.
  Guesses are left out.
- The offline material comes from mapping the main program and the DSP code (Ghidra and capstone), re-reading each
  entry and running many of the functions in an emulator (unicorn) with chosen inputs (2026-12-01; "emulated" in a
  tag). The address lists were not re-checked entry by entry; the facts in the notes' text were.
- Function names are ours. Many begin with the name of the source file the firmware's own error messages give for
  that code (e.g. `appGlobalParams_…`); they are labels for finding things, not Line 6's function names.
- Each note's table lists the addresses its text uses (**H** high confidence, **M** inferred); the full
  high-confidence lists are in [addresses/](addresses/). Diagrams are Mermaid (GitHub draws them).
