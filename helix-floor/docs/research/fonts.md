# Fonts and text

This note covers how the Floor's main program draws text on the 800 x 480 screen: where the fonts live, the five
fonts, the glyph format, the measure and draw calls, the label widgets, the rules for drawing text safely from a
feature, and how to add glyphs or more than 128 of them. It applies to firmware 3.80.0 only. All addresses are in
Entry 0 (the ARM main program); code addresses are Thumb (even, add 1 to call). The picture store that holds the
fonts is described in [pictures.md](pictures.md); widgets and the render task are in [ui.md](ui.md). The footswitch
scribble strips are not drawn with these fonts: their text goes to the panel MCU ([footswitches.md](footswitches.md)).
Most facts were checked by running the stock code in an emulator against the stock store, comparing each frame pixel
for pixel with a model built from the store files alone (no differences).

Terms: a **glyph** is the picture of one character; **tracking** is the fixed number of blank pixels a font adds
after each glyph; **keyed** is the draw call's last argument: 0 draws each glyph's whole cell, 1 draws only the ink.

## At a glance

```mermaid
flowchart TD
    E8[Entry 8: 5 font records and 5 glyph tables of 128 slots] --> I[boot: graphics init 0x2808afc0]
    I --> RT[RAM tables at 0x2971b950, 0x604 bytes per font]
    S[string, font id, colour, anchor, keyed] --> DT[draw text 0x2808c760]
    DT --> MT[measure 0x2808c4d0 for the anchor]
    DT --> G[per character: width, height, item from the RAM table]
    G --> O[open the Entry 9 item 0x2808af14]
    O --> K{keyed}
    K -->|0| BM[tinted blit 0x2808cccc: black cell plus ink]
    K -->|1| BK[keyed blit 0x2808ce7c: ink only]
```

## Key facts

### Where the fonts live

- **In the picture store, not the program.** [verified offline, emulated] Entry 8 holds five font records (records
  718..722, type 1) and five glyph tables of `0x600` bytes at `0xccc8..0xeac8`; Entry 9 holds one pixel item per
  glyph (items 718..1092, 375 items, 371,204 bytes).
- **Font record.** [verified offline] `+0x10` = 1 (font), `+0x14` = tracking (extra pixels after each glyph),
  `+0x28` = glyph slot count (`0x80`), `+0x2c` = offset of the glyph table in Entry 8.
- **Glyph table.** [verified offline] One 12-byte entry per byte value 0..127: `{width, height, Entry 9 item}`, width
  first; an empty slot is `{0, 0, 0xffffffff}`. The slot is the character code.
- **Boot load.** [verified offline, emulated] Graphics init `0x2808afc0` finds the five font names
  (`0x2808b16c`) and writes their record indexes to five words at `0x2808b11c` (stock 718, 719, 721, 720, 722,
  directly followed by other data in the code segment). For each font it stores the tracking at
  `0x2971b950 + 0x604 * id` and copies up to `0x80` glyph entries (`0x2808b3b4`, which accepts only a type 1 record)
  after it. The RAM tables equal Entry 8's byte for byte; the next object starts at `0x2971d764`.
- **Glyph pixels.** [verified offline, emulated with the stock stream code] Entry 9 is read into a 16 MiB RAM window
  at boot ([pictures.md](pictures.md)), and every glyph's pixels are served from that window: no text draw reads a
  pixel byte from the eMMC. A text draw costs 0 to 2 four-sector item-table reads, when its glyphs' `{length,
  offset}` pairs lie outside the current 2 KiB table window (for example, font 3 text right after font 0 text: 2;
  the same text again: 0).

### The five fonts

[verified offline, emulated] Font ids are what a label stores at `+0x18` and what the draw call takes.

| Id | Name | Record | Glyphs | Cell height | Tracking | Widths |
|---|---|---|---|---|---|---|
| 0 | `10_regularFont` | 718 | 91: `0x20..0x7a` | 23 | 2 | 2..17 |
| 1 | `13_boldFont` | 719 | 90 (no backquote) | 30 | 2 | 4..23 |
| 2 | `23_boldFont` | 721 | 14: `0`-`9`, `A`-`D` (preset numbers) | 50 | 6 | |
| 3 | `13_lightFont` | 720 | 90 (no backquote) | 30 | 2 | 2..22 |
| 4 | `23_lightFont` | 722 | 90 (no backquote) | 50 | 5 | 3..36 |

- Every glyph of a font is the full cell height; the baseline is implied by the bitmaps (below row 17 in font 0,
  row 23 in fonts 1 / 3, row 40 in fonts 2 / 4). There are no glyphs below `0x20` or above `0x7a`. No kerning and no
  styles: bold, light and size are separate fonts, and the advance is glyph width + tracking.
- [verified offline] Stock code sets font 0 most (34 constant calls), then 3 (15), 4 (8) and 2 (4); font 1 comes
  through text lists, whose selected row uses a second font.

### Glyph format

- [verified offline, emulated] RGB555 little-endian (`R << 10 | G << 5 | B`), rows from the top, width pixels a row,
  no padding, length = width x height x 2. Only two values occur: `0x0000` background and white ink (`0x7fff` in
  fonts 0, 1 and 3, `0xffff` with bit 15 set in fonts 2 and 4). The glyphs are 1-bit: no anti-aliasing, no alpha.
- **Bit 15 on the screen.** [verified offline] uiDisplay_init sets up the LCD controller (`0x10003360`) with bpp
  code 4, the LPC43xx 16-bpp 1:5:5:5 mode, in which bit 15 is the controller's intensity bit. [inferred] In NXP's
  TFT pin mapping that bit drives the lowest of six data bits of all three colours, so a pixel with bit 15 set is at
  most 1/64 brighter, and only if those lines are wired.

### Measuring

- **`0x2808c4d0(&wh, str, len, font)`** returns the line count. [verified offline, emulated] It uses up to `len`
  bytes of the string. Width = per line the sum of (glyph width + tracking) over the glyphs the font has, minus one
  tracking; the widest line wins. Height = per line the tallest glyph, summed. `\n` and `\r` each end a line.
  Characters the font lacks are skipped. Example, "Hello World": 99 x 23 in font 0, 134 x 30 in font 1, 123 x 30 in
  font 3, 222 x 50 in font 4.
- `0x2808c598` measures a spread label (see below): spread + the first and / or last glyph width, by anchor.

### Drawing

- **`0x2808c760(fb, str, maxLen, x, y, font, rgb24, anchor, keyed)`**, 9 arguments: `fb, str, maxLen, x` in
  registers, `y, font, rgb24, anchor, keyed` on the stack; returns the measured width. [verified offline, emulated]
  - Anchors (`0x2808cab4`): 0 / 1 / 2 top left / centre / right, 3 / 4 / 5 middle, 6 / 7 / 8 bottom. The vertical
    anchor applies to the whole text block, the horizontal one to each line's own width.
  - maxLen picks the mode: 1 draws one glyph (`0x2808c6c8`, anchored by its own size); 2 or more draws the whole
    string up to its NUL. Pass exactly the text to draw.
  - Per character: the glyph's `{width, height, item}`, the item opened with `0x2808af14`, a blit at the pen
    position, then the pen advances width + tracking.
- **Cost.** [verified offline, emulated, instruction counts] Per glyph: one item-table seek and 8-byte read, one
  pixel seek, one row copy from the RAM window per glyph row, and the blit. That is about 2,250 instructions a glyph
  in font 0 ("Hello World": 24,800), 2,960 in font 3, 5,040 in font 4 ("The quick brown fox": 95,800) and 5,760 in
  font 2, plus the 0 to 2 small eMMC reads above. For scale, the 800 x 350 boot splash picture takes about 170,000.
- **Keyed 0** (the mode stock text uses: label paint `0x2808de84` is the only stock caller of the draw call found,
  and it passes 0). [verified offline, emulated]
  `0x2808cccc` copies each glyph row into the frame, black included, then ANDs every pixel with the colour packed to
  RGB555 (`0xRRGGBB` becomes `(R >> 3) << 10 | (G >> 3) << 5 | B >> 3`). Result: a black box per glyph cell with the
  ink in the exact colour; the tracking gaps between cells are left as they were.
- **Keyed 1.** [verified offline, emulated] `0x2808ce7c` reads each row into the scratch line `0x28177ae4` and writes
  only the non-zero pixels, ANDed with the colour: text over any background, no boxes. No stock text uses it; use it
  for text over pictures.
- **White.** [verified offline, emulated] Colour exactly `0xffffff` skips the AND and copies the glyph as stored, so
  fonts 2 and 4 put `0xffff` (bit 15 set) into the frame, as stock white text does.
- **No blending.** [verified offline] AND is exact for 1-bit glyphs; grey glyph pixels would be ANDed bit by bit,
  not mixed. Colour glyphs draw as stored only with colour `0xffffff`.
- **Truncation is the caller's job.** A label with its own buffer keeps size - 1 characters (`0x2808df40`, emulated:
  a buffer of 6 keeps 5 characters). [verified offline] The inspector's setting view `0x280ab4ac` measures a value
  text in font 0, using at most its first 17 bytes, and drops the last character while the width exceeds 130 px.
  The inspector title `0x280abe2c` measures an IR name in font 3 and, while the name's width plus the widths of two
  other title widgets (`0x280cd2d4`, `0x280cd2c0`) exceed 789 px, ends the name with "..." and shortens it by one
  character per pass.

### Widgets

- **Text label**, `0x30` bytes (layout in [ui.md](ui.md)) [verified offline, emulated]: setters re-measure and mark
  the node dirty; label paint `0x2808de84` draws (keyed 0) when the node is dirty and the label visible, and keeps
  the drawn box in the node for the next erase (`0x2808de50`). `+0x28` (s16) is the spread width, 0 for normal text.
- **Spread labels** (`+0x28` set) use `0x2808c92c`: glyph i is placed at an even share of the spread width, and each
  glyph is anchored again by its own size. Always opaque.
- **Text list** (`0x2808e43c`): one label per row, with a normal and a selected font; `0x2808e3f4` swaps the two
  fonts when the selection moves.

### Drawing text from a feature

- **Where.** [verified offline] From a paint on the GUI render task (it has the frame pointer), under the widget lock
  (`0x2808ee38` / `0x2808ee44`), with an 8-byte aligned stack at the call (repo rule). Or use a label widget in a
  view the feature owns.
- **Layout.** Measure first with `0x2808c4d0`; clear the old box (`0x2808cfd8` fill, `0x2808d170` clear) before
  drawing changed text.
- **Rules for safe text drawing.** [verified offline, emulated]
  - Pass a font id that has a loaded table: 0..4 in stock (5 as well once a sixth font is added, see below). The
    label and draw calls take the id as given.
  - Use printable ASCII `0x20..0x7a` that the font has (font 2: digits and `A`-`D` only). Centred and right-aligned
    text lines up only when every character has a glyph.
  - Break lines with single `\n` characters: one `\n` between lines, no `\r`, no blank lines.
  - Pass a NUL-terminated string holding exactly the text to draw, with a maxLen of 2 or more; shorten it beforehand.
  - Keep the whole text block inside 0..799 x 0..479: text cut by the left, right or top edge draws shifted (same
    blitters as pictures).
  - Use keyed 1 over pictures; with fonts 2 / 4, use colour `0xffffff` only where bit 15 in the frame is acceptable.

### Adding glyphs

- **Free slots, data only.** [verified offline] Slots `0x01..0x1f` except `0x0a` / `0x0d` (29) and `0x7b..0x7f` (5)
  are empty in every font, plus the backquote in fonts 1, 3 and 4; font 2 uses only 14 slots. To add a glyph, write
  `{width, height, item}` into the font's Entry 8 table (record `+0x2c`) and add the pixels as a new Entry 9 item
  ([pictures.md](pictures.md) has the item table and the room left). Use `0x7fff` ink on `0x0000` for text that takes
  a colour; any height works (the line height follows the tallest glyph). Replacing a font's look under the same id
  needs no code change.
- **Room.** [verified offline] Entry 8 has 5,432 bytes free (452 more 12-byte glyph entries), Entry 9
  1,897,156 bytes. A glyph costs width x height x 2 bytes plus an 8-byte item entry. A whole 90-glyph font is about
  36 KB at 23 px, 60-66 KB at 30 px and 175 KB at 50 px.
- **More than 128 glyphs** (accented letters at `0x80..0xff`, for example). [verified offline, emulated] This needs a
  code patch, which worked in the emulator: font 0 was given a 256-slot table with a new glyph at `0xe9`, and
  "Caf\xe9 ok" measured (69 x 23) and drew correctly, the other fonts unchanged. The patch:
  - moves the five RAM tables to a free SDRAM area, by changing the table base held by the four glyph accessors
    (`0x2808ae90`, `0x2808aec0`, `0x2808aedc`, `0x2808af00`) and by graphics init (`0x2808b104`);
  - widens each font's RAM table from `0x604` to `0xc04` bytes, in the same four accessors and graphics init's loop
    (`0x2808b072`);
  - raises the number of glyph entries loaded per font from `0x80` to `0x100` (`0x2808b05e`);
  - in Entry 8, sets the font record's slot count (`+0x28`) to `0x100` and points `+0x2c` at a new `0xc00`-byte
    table appended to the entry (Entry 8 grows to 63,176 bytes). Fonts left at `0x80` keep loading 128 entries, and
    zeroed upper entries read as absent.
  The emulation put the tables at `0x29900000`, which the repo's RAM picture store also uses: pick an area against
  the repo's other SDRAM users ([memory.md](memory.md)). Text typed on the unit or sent by HX Edit stays ASCII, so
  this helps only strings a feature supplies.
- **A sixth font.** [inferred: the patch sites are verified offline; that these changes are enough is untested]
  Graphics init does the five name lookups one after another
  (`0x2808b00a..0x2808b048`), each storing a record index into the array `0x2808b11c` (address held in the literal
  `0x2808b0fc`), then its table loop runs from the array to array + 0x14 (`0x2808b04c`). So a sixth font needs:
  - a type 1 font record in Entry 8 (a new record, or an unused picture record turned into one) with its glyph
    table, as for the 256-glyph patch above; no name is needed;
  - the index array moved to a free place with room for six words (change the literal `0x2808b0fc`), its word 5
    filled in advance with the new record index (graphics init writes only words 0..4);
  - the loop end at `0x2808b04c` raised from 0x14 to 0x18;
  - room for a sixth RAM table: it would start at `0x2971d764`, where the next object lies, so move the tables as in
    the 256-glyph patch.
  The Entry 8 header's font count is not read by the firmware ([pictures.md](pictures.md)), so it needs no change
  for the code, but should be kept true.
- **Anti-aliased text** needs a feature blitter that reads the frame and blends; the stock blitters cannot.

## Hook points

- `0x2808c760` (draw text) and `0x2808c4d0` (measure): what feature code calls.
- `0x2808afc0` (graphics init): where font tables are loaded; the patch sites for more glyphs are inside it.
- `0x2808de84` (label paint): the only stock caller of the draw call found.

## Open questions

1. Whether the LCD shows `0xffff` (bit 15 set) differently from `0x7fff`. The difference is at most 1/64 of full
   brightness and exists only if the intensity data lines are wired (see Glyph format). The board schematic, or a
   photo of white text in font 4 next to white text in font 3 on a unit, settles it.
2. Whether the sixth-font recipe is complete. Emulate graphics init and a draw in font 5 with the four changes, or
   build it for a unit and draw a test string in font 5 from a feature: the text should appear and fonts 0..4 stay
   as before.

## Addresses

The addresses this note uses (**M** = inferred). The full high-confidence lists are in [addresses/](addresses/).

| Address | Name | | What |
|---|---|---|---|
| `0x2808ae90` | font_glyphExists | H | one of the four glyph accessors (table stride 0x604): whether the font has a glyph for that byte |
| `0x2808aec0` | font_glyphImage | H | (byte, font) -> Entry 9 item index |
| `0x2808aedc` | font_glyphSize | H | (&{w,h}, byte, font) |
| `0x2808af00` | font_tracking | H | (font) -> extra px after each glyph (2,2,6,2,5) |
| `0x2808af14` | gfx_imageOpen | H | thunk of 0x2808b5a4: (index, &stream, &size) |
| `0x2808afc0` | graphics_init | H | boot: opens Entry 8 (sector 0x130e9) and Entry 9 (0x1327c, two streams), looks up the 5 font names, copies each font's tracking + min(0x80, record word 10) glyph entries to 0x2971b950 + 0x604*id |
| `0x2808b05e` | (patch point) glyph count | H | mov.w r2, #0x80: glyphs loaded per font; 0x100 works with the stride and base changes |
| `0x2808b072` | (patch point) table stride | H | addw r5, #0x604 in graphics_init; with movw #0x604 in 0x2808ae90/aec0/aedc/af00 and literals 0x2808aebc/aed8/aefc/af10 (base), 0x2808b104 (base+4) |
| `0x2808b11c` | g_fontRecordIndex | H | 5 words in the code segment: font id -> Entry 8 record (stock 718,719,721,720,722); followed directly by a string (no room); literal 0x2808b0fc |
| `0x2808b16c` | gfxMeta_findByName | H | name -> record index; reads name pairs {offset, length} 32 at a time, length must be < 0x60 |
| `0x2808b3b4` | gfxMeta_readFontTable | H | (record, dst, max): requires record word 4 == 1; reads min(max, word 10) x 12 bytes from Entry 8 offset word 11 |
| `0x2808c4d0` | gfx_measureText | H | (&wh, str, len, font) -> lines: min(strlen,len) bytes; width = sum(w + tracking) - tracking over present glyphs, widest line; height = sum of tallest glyph per line; each \n or \r ends a line |
| `0x2808c598` | gfx_measureTextSpread | H | (&wh, str, spread, font, anchor): w = spread + first and/or last glyph width by anchor, h = tallest glyph |
| `0x2808c6c8` | gfx_drawGlyph | H | one-byte path of gfx_drawText: anchors the glyph itself, opaque or keyed blit |
| `0x2808c760` | gfx_drawText | H | (fb, str, maxLen, x, y, font, rgb24, anchor, keyed) -> width; maxLen only picks 0/1/more (2+ draws to the NUL); missing glyph advances by tracking only; \r\n or blank line makes it read text from address 0 |
| `0x2808c92c` | gfx_drawTextSpread | H | glyph i at x - dx(spread) + (int)(i*spread/(n-1) + 0.5), each glyph anchored again by its own size; always opaque |
| `0x2808cab4` | gfx_anchorOffset | H | anchor 0..8: dx 0 / w/2 (1,4,7) / w (2,5,8); dy 0 / h/2 (3,4,5) / h (6,7,8) |
| `0x2808cccc` | blit_masked | H | opaque blit: reads each clipped row straight into the frame, then ANDs with the RGB555 colour unless colour == 0xffffff; rows read sequentially, so left/right/top clipping shows the wrong pixels |
| `0x2808ce7c` | gfx_blitImageKeyed | H | keyed blit: row into scratch 0x28177ae4, writes non-zero pixels (ANDed with the colour unless 0xffffff); same sequential-read clipping |
| `0x2808cfd8` | gfx_fillRect | H | (fb, x, y, w, h, rgb24, anchor) |
| `0x2808d170` | gfx_clearRect | H | (fb, x, y, w, h, anchor) black |
| `0x2808de50` | label_erase | H | (fb, _, label) |
| `0x2808de84` | label_paint | H | draws when node\[+0x24\]==1 and visible: gfx_drawText keyed 0 (or spread variant when s16 +0x28 != 0), then records the drawn box in the node (+0x10 w, h, x, y) |
| `0x2808df40` | label_setText | H | with an own buffer copies at most size-1 chars, then re-measures and marks dirty |
| `0x2808e3f4` | textList_select | H | restores the old row's normal font (+0x18), gives the new row the selected font (+0x19) |
| `0x2808e43c` | textList_init | H | list {count, selected, x, y, row step, anchor, u8 font, u8 selected font, colour, labels*, nodes*, buffers**, buffer size}: one label per row |
| `0x2808ee38` | gui_lock | H | mutex 0x28178e6c |
| `0x2808ee44` | gui_unlock | H |  |
| `0x280ab4ac` | editInsp_showSetting | H | (view, k, settingId, withName) shows a global setting on knob k: value text on the value label (trimmed to 130 px), long label on the name label; greys per I/O rules |
| `0x280abe2c` | editInsp_buildTitle | H | for block category 0x0F reads the Index parameter and shows ir_slotName (0x2809b92c, its only caller) as the title, or the empty text if ir_slotUsed is 0 |
| `0x280cd2c0` | panel_title1_getPos | H | (&xy) |
| `0x280cd2d4` | panel_title1_getSize | H | (&wh) |
| `0x28177ae4` | g_blitLineScratch | M | keyed blit's row buffer; next referenced object at 0x28178e6c (5000 B, enough for 800 px) |
| `0x2971b950` | g_fontTables | H | per font id (stride 0x604): tracking word, then 128 x {width, height, Entry 9 item} (item -1 = none); next object at 0x2971d764 |
