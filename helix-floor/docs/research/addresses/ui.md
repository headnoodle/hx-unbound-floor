# Address index: UI (incl. the Global Settings screen)

Every **high-confidence** address found for this part of firmware 3.80.0 ([ui.md](../ui.md) explain it). An index from the mapping and verification passes of 2026-12-01, **not re-checked entry by entry**: use it to find things, and verify an entry before you build on it. Names are ours (see the [index](../README.md)).

| Address | Name | | What |
|---|---|---|---|
| `0x100057d4` | gpdma_buildCopyList | H | (list, maxBytes, dst, src, bytes): LPC43xx LLI chain, 0xfff words per descriptor, 32-bit, src+dst increment, IRQ on last |
| `0x10005864` | gpdma_startCopy | H | (list): programs ch7 from the first descriptor (the render task's post-flip copy) |
| `0x100058d4` | gpdma_buildFillList | H | (list, maxBytes, dst, bytes): same with fixed source 0x10081b84 (no src increment) |
| `0x10005958` | gpdma_startFill | H | (list, value): stores value at 0x10081b84, programs ch7 (0x400021e0) from the first descriptor, config 0xc001; polls only if ch7 has no callback |
| `0x2807d45c` | ctrlAssignInsp_paintSnapshotControl | H | Snapshot\nControl knob: On when the controller entry's flag (+0x40 kind 0, +0x32 kind 1) is 0, Off when 1; only for sources 4..18 |
| `0x280804a0` | bon_onClass5 | H | BON factory-test class 5 listener (only class-5 listener found); reports over MIDI |
| `0x28083660` | g_gsCategoryNames | H | 6 x char\[0x12\] |
| `0x28089820` | uiDisplay_dmaDoneCb | H | GPDMA ch7 completion callback: gives sem 0x2817300c |
| `0x28089844` | uiDisplay_panelSendTask | H | task 2, the ring / strip sender: waits on sem 0x281752fc; sends dirty ring records as type 3 (12 bytes) and dirty strip records whole as type 2 to the panel MCU |
| `0x28089e60` | uiDisplay_renderTask | H | GUI paint loop: waits sem 0x281752e8, paints first visible layer node (list 0x281739e0) and view node (list 0x28175908) into back buffer, flips |
| `0x2808a010` | uiDisplay_backBufferNoLock | H | returns 0x285a3f50 + 0xbb800*\[0x28173654\] |
| `0x2808a02c` | uiDisplay_lockBackBuffer | H | takes mutex 0x2817590c, returns back buffer address |
| `0x2808a054` | uiDisplay_unlockBackBuffer | H | gives mutex 0x2817590c |
| `0x2808a060` | ui_requestRedraw | H | (view, layer): ORs \[0x28175304\]/\[0x281752f0\], signals render sem |
| `0x2808a0ac` | ui_requestRedrawAll | H | sets both request bytes |
| `0x2808a0e0` | uiDisplay_clearBackBuffer | H | Under mutex 0x2817590c starts GPDMA ch7 with the fill list 0x28173014+0x320*idx (source = fixed word 0x10081b84 set to 0, no src increment), waits for sem 0x2817300c (ch7 done callback 0x28089820): the whole back buffer (0xbb800 B) becomes black. ... |
| `0x2808a130` | uiDisplay_setLedRingValue | H | (see the note) |
| `0x2808a17c` | uiDisplay_setLedRingColor | H | (fs<12, 0x00BBGGRR): stores R,G at +8 and B at +0xa of the ring record, marks dirty, signals the strip task (sem 0x281752fc) |
| `0x2808a1d8` | uiDisplay_setLedRingMode | H | (fs<12, m): m 0->code 1 (off), 1->2 (lit), 2->6, 3->10 at record +1, marks dirty, signals |
| `0x2808a264` | uiDisplay_stripBlank | H | sets strip flag 0x40 (panel: clear the strip first); if already pending it drops the field bits 0xbe, so the strip is blanked |
| `0x2808a420` | uiDisplay_setStripText | H | (strip 0..12, text): worker 0x2808a426 copies up to 21 bytes to record +8 (keep titles to 20 characters plus NUL), sets flag 2, signals; line text 0x2808a524 / 0x2808a52a |
| `0x2808a524` | uiDisplay_setStripLine | H | checked entry (strip <= 12) of 0x2808a52a |
| `0x2808a52a` | uiDisplay_setStripLine_nocheck | H | (see the note) |
| `0x2808a854` | view_setState | H | (node, bit, on): view pool 0x28175308..+0x600; calls node->handler(bit,on,data) |
| `0x2808a8b4` | layer_setState | H | (node, bit, on): layer pool 0x281737d0..+0x210 |
| `0x2808a914` | overlay_setState | H | (see the note) |
| `0x2808a974` | view_register | H | (paint, handler, data): takes a 0x18-byte node from the view pool, fills it and appends it to the view list 0x28175908 |
| `0x2808a9d0` | layer_register | H | (paint, handler, data) -> list 0x281739e0 |
| `0x2808aa2c` | overlay_register | H | (handler, data) -> 0x14-byte node {state, handler, data, prev, next} appended to list 0x281737a0; pool gives 15 nodes |
| `0x2808aa94` | uiDisplay_init | H | LCD 800x480 init, buffers, node pools, creates strip task and render task (prio 0x14) |
| `0x2808ad58` | ui_familyLedColour | H | (UI block family id, lit) -> pointer to 3 colour bytes R,G,B in 0x2808ae40..0x2808ae8f; not the browser category or the flow block type |
| `0x2808ae90` | font_glyphExists | H | one of the four glyph accessors (table stride 0x604): whether the font has a glyph for that byte |
| `0x2808aec0` | font_glyphImage | H | (byte, font) -> Entry 9 item index |
| `0x2808aedc` | font_glyphSize | H | (&{w,h}, byte, font) |
| `0x2808af00` | font_tracking | H | (font) -> extra px after each glyph (2,2,6,2,5) |
| `0x2808af14` | gfx_imageOpen | H | thunk of 0x2808b5a4: (index, &stream, &size) |
| `0x2808af3c` | gfx_imageInfo | H | Record of index; if type (+0x10) is 0: item = +0x24, w = +0x14, h = +0x18 |
| `0x2808afc0` | graphics_init | H | boot: opens Entry 8 (sector 0x130e9) and Entry 9 (0x1327c, two streams), looks up the 5 font names, copies each font's tracking + min(0x80, record word 10) glyph entries to 0x2971b950 + 0x604*id |
| `0x2808b16c` | gfxMeta_findByName | H | name -> record index; reads name pairs {offset, length} 32 at a time, length must be < 0x60 |
| `0x2808b28c` | gfxMeta_open | H | reads Entry 8's 0x24-byte header (magic 0x5b21255e): name table, name count, record offset, record count, font-table offset |
| `0x2808b31c` | gfxMeta_lookupName | H | argument check, then gfxMeta_findByName; callers: graphics_init (5 font names) and app_main (3 boot picture names, calls at 0x2811534a, 0x28115444, 0x28115bb8) |
| `0x2808b334` | gfxMeta_readRecord | H | (index, out) reads the 48-byte record at records + 0x30*index (index < record count) |
| `0x2808b3b4` | gfxMeta_readFontTable | H | (record, dst, max): requires record word 4 == 1; reads min(max, word 10) x 12 bytes from Entry 8 offset word 11 |
| `0x2808b498` | gfxRes_open | H | Entry 9 header (magic 0x2a5f3b5e): item count, item table, data offset; two stream objects |
| `0x2808b528` | gfxRes_seek | H | seeks the pixel stream under the store mutex (+0x1c) and releases it before the caller reads |
| `0x2808b5a4` | gfxRes_openItem | H | (index, &stream, &len): index < header count, reads {len, off} at table + 8*index, seeks the pixel stream to off |
| `0x2808b668` | ui_postEvent | H | synchronous dispatch to listeners of event class; drops classes 1,2,6 while \[0x28177adc\] |
| `0x2808b6c0` | ui_scanDetectInputs | H | Every 10 ms tick (gated by byte 0x28175ad8 set by 0x2808c2b0): reads 4 GPIO inputs (GPIO0\[10\], GPIO1\[8\], GPIO7\[4\], GPIO6\[28\]); ... |
| `0x2808b788` | ui_panelCommTask | H | uiEvent.c task prio 0x41: reads uiComm 0x10002754, posts type-1 messages as events |
| `0x2808b7e0` | ui_scanFootswitches | H | 13 switches, posts class 1 codes 0x20+k (1 press,2 rel,3 rel-before-hold,5 hold) |
| `0x2808b8c0` | ui_inputScanTick | H | 10 ms: footswitch scan 0x2808b7e0, detect inputs 0x2808b6c0, volume pot (0x100065f4 / 1023 -> class 4 code 0), expression pedals (class 6) |
| `0x2808bca0` | ui_keyEvent | H | (code, down): press/hold/release state machine, posts class 1 |
| `0x2808bdc8` | ui_readPedal | H | (pedal 0..2, float*) raw 10-bit ADC; before boot-ready raw/1023; after: 4-sample average, running min/max auto-range, v=(clamp(raw,1.1*min,0.95*max)-lo)/(hi-lo); invert for pedal 0 and for polarity flag; EXP2 without jack reads the onboard pedal |
| `0x2808c034` | ui_isKeyDown | H | bit 'code' of 0x28175ad0; footswitch scan writes word 0x28175ad4 (codes 0x20+k) |
| `0x2808c05c` | ui_setOutput | H | (id, v): id 0x2d.. -> GPIO output (id-0x2d) via table 0x10006570/74; 0x39 -> 3 bits on outputs 12..14; 0x3a -> GPIO5\[15\] (inverted) |
| `0x2808c0a4` | ui_setLed | H | key code -> LED id: 0->0, 1->1, 2->4, 3->2, 4->5, 5->3, 8->6, 0x1f->0xb; called from setting_set ids 0..5, 8, 0x1f |
| `0x2808c1a4` | ui_addListener | H | (listener): name "unknown", list 0x281759d0 + 8*class |
| `0x2808c1e4` | ui_addListenerNamed | H | (listener, name) |
| `0x2808c248` | ui_removeListener | H |  |
| `0x2808c268` | ui_lockListeners | H | mutex 0x28175a08 |
| `0x2808c274` | ui_unlockListeners | H |  |
| `0x2808c2b0` | ui_initDetectInputs | H | resolves the 4 DSP param ids of 0x2808c4a0 (dspSlot_findParam), sets gate 0x28175ad8, first scan |
| `0x2808c32c` | uiEvent_init | H | creates scan task (0x2808b8c0, prio 0x3b) and comm task (0x2808b788, prio 0x41) |
| `0x2808c4d0` | gfx_measureText | H | (&wh, str, len, font) -> lines: min(strlen,len) bytes; width = sum(w + tracking) - tracking over present glyphs, widest line; height = sum of tallest glyph per line; each \n or \r ends a line |
| `0x2808c598` | gfx_measureTextSpread | H | (&wh, str, spread, font, anchor): w = spread + first and/or last glyph width by anchor, h = tallest glyph |
| `0x2808c6c8` | gfx_drawGlyph | H | one-byte path of gfx_drawText: anchors the glyph itself, opaque or keyed blit |
| `0x2808c760` | gfx_drawText | H | (fb, str, maxLen, x, y, font, rgb24, anchor, keyed) -> width; maxLen only picks 0/1/more (2+ draws to the NUL); missing glyph advances by tracking only; \r\n or blank line makes it read text from address 0 |
| `0x2808c92c` | gfx_drawTextSpread | H | glyph i at x - dx(spread) + (int)(i*spread/(n-1) + 0.5), each glyph anchored again by its own size; always opaque |
| `0x2808cab4` | gfx_anchorOffset | H | anchor 0..8: dx 0 / w/2 (1,4,7) / w (2,5,8); dy 0 / h/2 (3,4,5) / h (6,7,8) |
| `0x2808cb10` | gfx_copyRect | H | (fb, srcFb, x, y, w, h, anchor) |
| `0x2808cbec` | blit | H | Copies w x 2 bytes per row, h rows, from the stream into the 800-px RGB555 frame; edge clipping shortens rows without skipping source pixels |
| `0x2808cccc` | blit_masked | H | opaque blit: reads each clipped row straight into the frame, then ANDs with the RGB555 colour unless colour == 0xffffff; rows read sequentially, so left/right/top clipping shows the wrong pixels |
| `0x2808ce7c` | gfx_blitImageKeyed | H | keyed blit: row into scratch 0x28177ae4, writes non-zero pixels (ANDed with the colour unless 0xffffff); same sequential-read clipping |
| `0x2808cfd8` | gfx_fillRect | H | (fb, x, y, w, h, rgb24, anchor) |
| `0x2808d170` | gfx_clearRect | H | (fb, x, y, w, h, anchor) black |
| `0x2808d1a0` | slider_updateDirty | H | recompute the dirty rectangle (bar + thumb, anchor) from x,y,w,h,thumb size |
| `0x2808d2b4` | slider_paint | H | (fb, _, s): unipolar: +0xc colour left of thumb, thumb +0x1c, +0x10 colour right; bipolar (+9): +0x10 colour between centre and thumb, +0xc outside |
| `0x2808d8f8` | slider_setValue | H | (s, float 0..1 passed in r1) -> thumb x = x - anchor + value*(w - thumbW) |
| `0x2808d9b8` | slider_setMarkersVisible | H | +0x3c |
| `0x2808db28` | slider_setPos | H | (s, x, y) |
| `0x2808db84` | slider_setBipolar | H | +9: fill from centre |
| `0x2808dbec` | slider_setSize | H | (s, w, h) |
| `0x2808dc4c` | slider_setColors | H | +0xc and +0x10 |
| `0x2808dc90` | slider_setFillColor | H | +0xc |
| `0x2808dcc0` | slider_setTrackColor | H | +0x10 |
| `0x2808dcf0` | slider_setThumbSize | H | +0x20/+0x24 |
| `0x2808dd50` | slider_setThumbColor | H | +0x1c |
| `0x2808dd80` | slider_setAnchor | H | +8 |
| `0x2808ddb8` | slider_setVisible | H | (s, v) +0x3d; hiding also clears markers +0x3c |
| `0x2808ddf8` | slider_init | H | (s 0x5c, dirty 0x28): zero, visible=1 |
| `0x2808de24` | label_invalidate | H |  |
| `0x2808de50` | label_erase | H | (fb, _, label) |
| `0x2808de84` | label_paint | H | draws when node\[+0x24\]==1 and visible: gfx_drawText keyed 0 (or spread variant when s16 +0x28 != 0), then records the drawn box in the node (+0x10 w, h, x, y) |
| `0x2808df40` | label_setText | H | with an own buffer copies at most size-1 chars, then re-measures and marks dirty |
| `0x2808e008` | label_setPos | H |  |
| `0x2808e080` | label_setColor | H | rgb24 |
| `0x2808e0b0` | label_setFont | H | font 0..4 |
| `0x2808e140` | label_setAnchor | H | u8 anchor at +0x20, dirty |
| `0x2808e198` | label_setBuffer | H | (label, buf, size): +0x24 buffer, +4 size |
| `0x2808e1b0` | label_setVisible | H |  |
| `0x2808e200` | label_init | H | (label 0x30, dirty 0x28) |
| `0x2808e22c` | textList_eraseAll | H |  |
| `0x2808e27c` | textList_paintAll | H |  |
| `0x2808e2cc` | textList_invalidateAll | H |  |
| `0x2808e314` | textList_setAllVisible | H |  |
| `0x2808e360` | textList_setItemVisible | H |  |
| `0x2808e390` | textList_setItemText | H |  |
| `0x2808e3c4` | textList_setItemColor | H |  |
| `0x2808e3f4` | textList_select | H | restores the old row's normal font (+0x18), gives the new row the selected font (+0x19) |
| `0x2808e43c` | textList_init | H | list {count, selected, x, y, row step, anchor, u8 font, u8 selected font, colour, labels*, nodes*, buffers**, buffer size}: one label per row |
| `0x2808e4c4` | image_invalidate | H |  |
| `0x2808e4e0` | image_erase | H | (fb, _, img) |
| `0x2808e56c` | image_widget_paint | H | image_lookup(widget +4) then blit (tint -1) or blit_masked; w/h from the widget, item length unused |
| `0x2808e604` | image_setImage | H | Picture widget: resolves record -> widget +4 = item (+0x24), +0x14/+0x18 = w/h; marks dirty |
| `0x2808e678` | image_setPos | H |  |
| `0x2808e6f4` | image_setAnchor | H |  |
| `0x2808e744` | image_setVisible | H |  |
| `0x2808e768` | image_getPos | H |  |
| `0x2808e778` | image_getSize | H |  |
| `0x2808e788` | image_isVisible | H |  |
| `0x2808e78c` | image_init | H | (img 0x24, dirty 0x28) |
| `0x2808e7bc` | imageList_eraseAll | H |  |
| `0x2808e810` | imageList_paintAll | H |  |
| `0x2808e864` | imageList_invalidateAll | H |  |
| `0x2808e8ac` | imageList_setItemImage | H |  |
| `0x2808e8c8` | imageList_setAllVisible | H |  |
| `0x2808e910` | imageList_setItemVisible | H |  |
| `0x2808e940` | imageList_select | H |  |
| `0x2808e988` | imageList_init | H |  |
| `0x2808e9ec` | rect_invalidate | H |  |
| `0x2808ea08` | rect_erase | H |  |
| `0x2808ea38` | rect_paint | H |  |
| `0x2808ea84` | rect_setColor | H |  |
| `0x2808eab4` | rect_setPos | H |  |
| `0x2808eb24` | rect_setSize | H |  |
| `0x2808eb98` | rect_setAnchor | H |  |
| `0x2808ebe8` | rect_setVisible | H |  |
| `0x2808ec30` | rect_init | H | (rect 0x1c, dirty) |
| `0x2808ec58` | dirty_setRect | H | (dirty, x, y, w, h, anchor, visible, merge) |
| `0x2808edc8` | dirty_clear | H |  |
| `0x2808eddc` | dirty_eraseOld | H | fills black over the old rect if dirty |
| `0x2808ee28` | dirty_mark | H |  |
| `0x2808ee38` | gui_lock | H | mutex 0x28178e6c |
| `0x2808ee44` | gui_unlock | H |  |
| `0x2808f724` | app_applyNav | H | view/layer/overlay switching from request mask 0x2818f830 |
| `0x2808fe30` | app_onVolumePot | H | app-tk class 4 listener: code 0 -> global param 0x9d (157) = float (type 3) |
| `0x2808fe58` | app_onTick | H | class-3 listener: walks the 20 timed-bypass queues at 0x281807fc (controller model +0xac), adds 20 to entry +0x34 per 10 ms tick; at +0x32: mode 0 toggles the block, modes 1 and 2 bypass it |
| `0x2808ff54` | app_task | H | task 27, prio 59: created with entry 0 by app_taskSetup, entry set by app_init; runs app_postWork items |
| `0x2808ffbc` | app_onJoystickTurn | H | app-ew class 2 listener: only code 7; if byte 0x28188dac set, sets 0x28188dad (read by editInsp knob listener and home view) |
| `0x28090090` | layer_commonPaint | H | shared layer paint: draws the 6-knob parameter panel (0x280cc764) unless 0x28114aa0(); extra labels when the save view is up |
| `0x280900d8` | app_onPedal | H | Class 6 listener: pedal code 0..2 -> src code+1; learn armed -> ctrl_learnFire(model,src,4); else ctrl_apply(model,src,0,value); then pedal-position popup on perform view (code<2) |
| `0x280919d8` | app_keyListener | H | app key listener: press 1 Menu, 2 Home, 3 next amp-family block, 4 arms BYPASS (0x2818030c), 18 setlist, 19 joystick held; release 0 Save unless BYPASS armed; a key 4 hold toggles Global EQ on the home view when no knob was pressed |
| `0x280925e8` | app_stepBlockModel | H | (dir) page-key chord on home: next (0x28149acc) / previous (0x2814a1a0) model for the selected block; before the first clears it (0x281392f4) |
| `0x28092934` | app_isOverlay | H | (n 0..2) current overlay \[0x28185238\] == overlay node n (\[0x281855b8\], \[0x28185430\], \[0x28185498\]) |
| `0x28092998` | app_reshowView | H | mask bit 0 |
| `0x280929f8` | app_reshowLayer | H | mask bit 1 |
| `0x28092b04` | app_requestReset | H | ORs 0x100000 into nav mask 0x2818f830 and queues the nav work item |
| `0x28092b54` | app_requestView | H | (viewIdx 0..7) |
| `0x28092bac` | app_requestLayer | H | (layerIdx 1..12) |
| `0x28092c04` | app_requestOverlay | H | (overlayIdx 0..3) |
| `0x28092d4c` | app_showConfirmPopup | H | nav bit 0x2000: show layer 9 over the current layer (previous kept) |
| `0x28092d9c` | app_closeConfirmPopup | H | nav bit 0x4000: close layer 9, restore the previous layer |
| `0x280931fc` | app_taskSetup | H | creates the app task, ir_init 0x2809c1a8, modelListModel_init 0x28126dd4, globals_init, variax init |
| `0x280933bc` | app_init | H | app init: registers the 8 views, 12 layers and 3 overlays and their listeners; calls presetMgmt_init through 0x28104274 at 0x280934cc |
| `0x28093ed0` | g_spilloverLiveDsp | H | DSP (0/1) the Spillover preset is live on; read by 0x28091e88, flipped by 0x28091e94 from preset_load |
| `0x280941c0` | globalSettings_valueText | H | FINDINGS: (id, value, out, size) |
| `0x2809b790` | ir_setSlotHeader | H | (slot, hdr): copies 0x6c B into RAM table, rescans presence |
| `0x2809b824` | ir_clearAll | H | DSP msg 0xf1 per slot, reformat store |
| `0x2809b8dc` | ir_slotUsed | H | (slot0) -> file present |
| `0x2809b918` | ir_lengthForClass | H | only caller 0x280eea2c discards the result |
| `0x2809b92c` | ir_slotName | H | (slot0, &ptr) -> 0x2818f8c8 + slot0*0x70 |
| `0x2809b958` | ir_copySlotHeader | H | (slot0, out 0x6c) |
| `0x2809b98c` | ir_renameSlot | H | (slot0, name) writes file, posts edit event 0x801 |
| `0x2809ba84` | ir_slotIdString | H | (slot1) -> record+0x49 (0 -> default) |
| `0x2809baa0` | ir_findSlotById | H | (idString) -> slot1 or -1 |
| `0x2809bb74` | ir_deleteSlot | H | (slot0) |
| `0x2809bc5c` | ir_readSlotData | H | (slot0, hdr, samples) |
| `0x2809bdb0` | ir_readSlotHeaderFile | H |  |
| `0x2809be54` | ir_sendSlotToDsps | H | DSP msg 0xf0 to both DSPs |
| `0x2809bf18` | irStore_write | H | emulated import: copy 1 first (seq 1), MD5 correct; wrong checksum -> raise -3, nothing written, returns 0 |
| `0x2809c0d0` | ir_loadAll | H | boot: fills RAM table 0x2818f8c0 (128 x 0x70) |
| `0x2809c1a8` | ir_init | H | emulated on a fake eMMC: rjfs_init + boot loop; every occupied IR file is rewritten each boot (seq +1, other copy) and sent to both DSPs |
| `0x2809c250` | ir_reformat | H | ir_clearAll, restore from the msgpack store, ir_boot_load_all |
| `0x2809caec` | midiClk_postStart | H | (port 0/1): ring 0x28196948 record {port, kind 0}; called by the MIDI-in handlers for FA and FB |
| `0x2809cb50` | midiClk_postStop | H | (port): ring record kind 2; called for FC |
| `0x2809e49c` | bypassAssignInspView | H | shows kind-2 fields Position (+0x31 %), Wait (+0x32 ms), Behavior (+0x36; names 0x2809f70c Toggle/Heel Down/Toe Down) |
| `0x2809ecc4` | bypassAssign_onChange | H | data +0x3c change callback: rebuild on 5/0xa, 5/0x11, 3/0x13 for the selected block; back to layer 1 on 5/0xe or message 1/6 |
| `0x2809f070` | bypassAssign_onKnob | H | knob 1 source, knob 2 type/position, knob 3 wait, knob 4 MIDI CC, knob 5 behaviour |
| `0x2809f570` | bypassAssign_layerHandler | H | layer 12 handler (b 0x2809f574): show sets mode 0, inspector mode 0, resets the panel layout, builds; hide stops learn |
| `0x2809f630` | bypassAssign_init | H | zeroes 0x48 B, +0x3c = 0x2809ecc4, +0x42 = 1 |
| `0x2809f70c` | bypassAssign_behaviourNames | H | u32\[3\] string pointers indexed by kind-2 entry +0x36: 0 Toggle, 1 Heel Down, 2 Toe Down |
| `0x2809f718` | tbl_bypassSourceNames | H | u32\[19\] None, FS1..FS12, EXP Toe, EXP Pedal 1-3, Variax Vol, Variax Tone |
| `0x280a05c0` | ccInsp_buildAction | H | Command Center Action panel: no page bar, title icon by command type, icons on knobs 1..5 from slot bytes +6 / +7 / +8, knob 6 hidden |
| `0x280a0abc` | ccInsp_layerHandler | H | layer 6: encoder 0x2809fea4, keys 0x280a07b4, builders 0x280a09f8 / 0x280a070c |
| `0x280a5ee4` | ctrlAssign_build | H | layer 11 (data 0x281806d0): mode 0 -> 0x2807c860 / 0x2807ccc4 (page 0) or 0x2807d45c (page 1); mode 1 icons 0x11e/0x11f, 0x113/0x114; mode 2 "Clear all controllers?" |
| `0x280a6520` | ctrlAssign_onKey | H | ACTION toggles mode 1 (stops learn); 6/7 switch page 0/1 (page 1 only for sources 4..18); mode 1 knob 1 clear block, knob 2 -> mode 2; knob 6 learn start/stop or clear all (mode 2) |
| `0x280a6d6c` | ctrlAssign_layerHandler | H | layer 11 handler: listeners 0x280a6c84 (encoder) / 0x280a6520 (keys), learn callback 0x280a64f0, builds via 0x280a5ca0 / 0x280a5ee4 |
| `0x280ab060` | editInsp_knobTurned | H | (view, knob, delta, accel) -> 0x2814b134 for block params |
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
| `0x280ae990` | editInsp_settingToKnob | H | (view, settingId, &k) finds which knob of the current page shows a setting (I/O blocks) |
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
| `0x280b91c8` | perfView_init | H | zeroes 0x118 B, mode bytes, tick listener 0x280b712c |
| `0x280b92a8` | fsPedalEdit_onPedal | H | class 6: the EXP pedal sets the selected parameter (or setting for I/O blocks) |
| `0x280b986c` | fsPedalEdit_step | H | (data, dir) steps the selected parameter via core_adjustParam (no detent) or a setting |
| `0x280b9c80` | fsPedalEdit_showParam | H | (data, fs) strip title = name, line 0 = value, line 1 bar 20 + 88*value px; selected: EXP strip 12 = value, ring lit in category colour |
| `0x280ba0f8` | fsPedalEdit_select | H | (data, fs) selects a parameter, lights its ring |
| `0x280ba700` | fsPedalEdit_refresh | H | redraws all six parameter strips and the page strips |
| `0x280bb1e4` | fsPedalEdit_onKey | H | FS1-6 select parameter (hold: alternate form), FS7 back to overlay 1, FS8/9 page, FS10/11 value -/+ (hold repeats), FS12 exit, hold FS12 save + exit |
| `0x280bb4cc` | fsPedalEditView_handler | H | overlay 2 (node 0x28185498): registers its own class 1/6/3 listeners; while current, app_onPedal skips ctrl_apply |
| `0x280bb8f4` | fsPedalEdit_init | H | init of the overlay 2 data 0x28185434 |
| `0x280bbb1c` | fsBlockPick_onChange | H | data +0x1c: preset-manager message 1/6 -> overlay 3 (back to the previous overlay) |
| `0x280bbd8c` | fsBlockPick_build | H | item list (+0x38, count +0x34): blocks of path 1/2 (active path only under spillover), inputs, split/Input B, outputs, merge/Output B; 10 per page on FS7-11 then FS1-5 (order 0x280bc3c8) |
| `0x280bc2f8` | fsBlockPick_overlayHandler | H | overlay 1 show: rings off, 40 ms, view 0 + layer 1, key listener 0x280bbba4, strips 0x280bc1e4, list 0x280bbd8c; hide removes listener, rings off |
| `0x280bc3a8` | fsBlockPick_init | H | zeroes 0xec B; +0x1c = 0x280bbb1d, +0x2c = 0x280bc199 |
| `0x280c235c` | globalEQInsp_onEncoder | H | knob turn (mode 0, knob<=6) -> 0x280c236e: setting_step on the page's ID and write via 0x28150914 source 1 |
| `0x280c2cd8` | globalSettings_slotToId | H | (insp, slot) -> setting ID from page tables |
| `0x280c2da4` | globalSettings_paintSlot | H | FINDINGS |
| `0x280c36bc` | gsPage_onKnobPress | H | GS page knob press: reset setting (0x28150930); ID 128 -> confirm kind 6 popup; ID 15 -> 16 unless Tempo Select = 2; 14/15 ignored while 0x2818a32c |
| `0x280c3838` | gsInsp_onKey | H | GS inspector class 1: press+release 6/7 page left/right (bounded by g_gsPageCounts), 5 toggles mode +0x44 (factory-reset page) |
| `0x280c3b16` | gsPage_onKnobTurn | H | GS page knob turn: step (0x28150cb0); ID 128 up from 0 -> confirm kind 5, down from 1 -> kind 6; same tempo rules |
| `0x280c3d24` | globalSettings_pageLayerHandler | H | layer 4 (data 0x281887fc) |
| `0x280c3e74` | g_gsPageCounts | H | u32\[6\] {4,2,2,1,1,1}: the GS inspector key listener stops page-right there (via literal 0x280c3b00) |
| `0x280c3e8c` | g_gsPrefsTable | H | Preferences IDs (2 pages) |
| `0x280c3ea4` | g_gsInspectorIcons | H | u32\[6\] {381,477,447,427,418,397}: inspector header icons (paint 0x280c2ee8, 0x280c312c); grid icons come from 0x280c4258's own tables |
| `0x280c40b0` | globalSettings_menuPaint | H | view 3 paint |
| `0x280c4130` | globalSettings_menuHandler | H | view 3 handler (data 0x2818884c) |
| `0x280c4258` | globalSettings_menuInit | H | 6 categories, firmware version label |
| `0x280c7928` | menu_onKey | H | knob press 1 Bypass Assign, 2 Controller Assign, 3 Command Center, 5 Global EQ, 6 Global Settings |
| `0x280c7994` | menu_layerHandler | H | layer 2 (Menu): title "Menu", icon 0x1bb, knob icons 0x121 0x123 0x122 - 0x125 0x126, knob 4 hidden |
| `0x280c7a78` | menu_init | H | zeroes 0x24 B at 0x28188e54 |
| `0x280c8dec` | modelListView_drawSplitTypes | H | mode 3: 4 rows "Split Y / Split A/B / Split Crossover / Split Dynamic" |
| `0x280c8edc` | modelListView_drawInputSources | H | (see the note) |
| `0x280c8fd0` | modelListView_drawOutputs | H | mode 5: 13 output destinations (None, Multi, Path 2A, 2B, 2A+B, 1/4", XLR, Send 1/2, 3/4, Digital, USB 1/2, 3/4, 5/6) from 0x28084f94 |
| `0x280c921c` | modelListView_syncFromBlock | H | reads block desc, sets cat/sub/idx/scroll |
| `0x280c9374` | modelListView_updateCatArrows | H | category column arrows (+0xe4 up if scroll>0, +0x108 down unless scroll 11, or 10 when a DSP has +0xa9c set); hidden in modes 3..5 |
| `0x280c9420` | modelListView_updateModelArrows | H | model column arrows (+0x174, +0x198) in mode 2 from scroll +0x49 and item count |
| `0x280c9490` | modelListView_drawCategories | H |  |
| `0x280c9658` | modelListView_drawSubcategories | H |  |
| `0x280c9798` | modelListView_drawModels | H | 8 rows: name 0x2814786c, white/grey by 0x28147b34 |
| `0x280c992c` | modelListView_drawFavorites | H |  |
| `0x280c9acc` | modelListView_layout | H | per-mode column visibility + redraw |
| `0x280c9d78` | modelListView_onCoreNotify | H | core notification: kind 7 -> input index (mode 4), kind 8 -> output index (mode 5), kind 5/sub 0xb -> split type (mode 3, pid 0x101/0x100/0x102/0x233 -> 0..3), 5/0xa model change |
| `0x280ca004` | modelListView_enterMode | H | (view, mode 0..7) |
| `0x280ca710` | modelListView_stepCategory | H | (view, dir) |
| `0x280ca8f8` | modelListView_stepSubcategory | H | (view, dir) |
| `0x280caa00` | modelListView_stepModel | H | (view, dir): next available item, assigns it via 0x28148a84 |
| `0x280cace8` | modelListView_stepFavorite | H |  |
| `0x280cae70` | modelListView_stepSplitType | H | mode 3 step: index +0x54 0..3 -> split pid {0x101 Y, 0x100 A/B, 0x102 Crossover, 0x233 Dynamic} via 0x28139f94 |
| `0x280caf38` | modelListView_stepInputSource | H | mode 4 step over table 0x280cc698 (0..16), skips unavailable (0x28148fd4), sets via 0x28139ac0 |
| `0x280cb054` | modelListView_stepOutput | H | mode 5 step over table 0x280cc6ac (0..12); Path 2A/2B/2A+B need 0x28091eac()==0 (or 0x280d1ac4); others via 0x28147b58; sets via 0x28139c4c |
| `0x280cb230` | modelListView_onKey | H | class 1: 8/9 up/down, 10/11 left/right, 19 press, 3 Amp |
| `0x280cb748` | modelListView_onKnob | H | class 2 code 7 (joystick encoder) |
| `0x280cb81c` | modelListView_setFavoriteIndex | H |  |
| `0x280cb84c` | modelListView_paint | H | model browser (view 1) paint |
| `0x280cba0c` | modelListView_handler | H | model browser (view 1) show / hide handler |
| `0x280cc1bc` | modelListView_init | H | (data = 0x28188eb8, literal 0x280936dc): zero 0x142c bytes, build rects/images/lists, register core-notify 0x280c9d78 |
| `0x280cc698` | tbl_browserInputMap | H | u8\[17\] identity: browser input list position = input source byte (0 None, 1 Multi, 2 Guitar, 3 Aux, 4 Variax, 5 Variax Magnetics, 6 Mic, ...) |
| `0x280cc6ac` | tbl_browserOutputMap | H | u8\[13\] identity: 0 None, 1 Multi, 2-4 Path 2A/2B/2A+B, 5 1/4", 6 XLR, 7 Send 1/2, 8 Send 3/4, 9 Digital, 10-12 USB |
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
| `0x280cd2c0` | panel_title1_getPos | H | (&xy) |
| `0x280cd2d4` | panel_title1_getSize | H | (&wh) |
| `0x280cd2e8` | panel_title2_setVisible | H | (on) title 2 label 0x281b8afc |
| `0x280cd30c` | panel_title2_setText | H | (str) max 64 |
| `0x280cd328` | panel_title2_setColor | H | (rgb24) |
| `0x280cd334` | panel_title2_setPos | H | (x, y) |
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
| `0x280cf364` | saveInsp_layerHandler | H | layer 3: encoder 0x280ceea4, keys 0x280cf024, builder 0x280cec00 (custom label / snapshot name removal prompts) |
| `0x280d02ac` | setlistInsp_onKnob | H | knob 3 moves the preset within the setlist (0x2810484c, setting 28); knob 5 steps the snapshot |
| `0x280d05e4` | setlistInsp_build | H | layer 5 by setlist-view mode +0x6c: 0 rename; 1 rename / move preset / rename preset / Select Snapshot / snapshot name; 2 copy-paste snapshot; 4 confirm copy |
| `0x280d0824` | setlistInsp_onKey | H | knob presses per mode (save kinds 4 setlist, 3 preset, 2 snapshot name; snapshot copy 0x280d9570); ACTION -> mode 2 / back to 1 |
| `0x280d09e8` | setlistInsp_layerHandler | H | layer 5: listeners "slinsV-enc" 0x280d02ac and "slinsV-sw" 0x280d0824, title icon 0x1aa, builder 0x280d05e4 |
| `0x280d1ac4` | sfModel_hasInputB | H | (model, path) grid +0x27+path |
| `0x280d1ad4` | sfModel_hasOutputB | H | (model, path) grid +0x29+path |
| `0x280d5ef4` | homeView_refresh | H | FINDINGS |
| `0x280d6be8` | homeView_paint | H | view 0 (signalFlowView) |
| `0x280d735c` | homeView_handler | H | home view (view 0) handler as registered: skips a null argument, else continues in its body 0x280d7360 |
| `0x280d78e8` | tbl_sfColumnX | H | u32\[9\] 61 + 85k: line x per split / merge column (0x280d78c4 / 0x280d78a0 when split and merge share a column) |
| `0x280d854c` | confirm_onTick | H | +0x10 countdown (400); at <= 0 closes the popup (0x28092d9c) and ends any message |
| `0x280d870c` | confirm_setKind | H | (data, kind) +0x1c |
| `0x280de194` | tunerInsp_build | H | page map 0x280dee8c: page 0 Input, Output, Reference, Type, Trails, Offsets; page 1 Offset String 6..1; names 0x280dedcc |
| `0x280de9d0` | tunerInsp_onKnob | H | steps the item, clamped to min 0x280dee5c / max 0x280dee2c tables (Reference 425..455, offsets -25..25) |
| `0x280dea60` | tunerInsp_layerHandler | H | layer 7: encoder 0x280de9d0, keys 0x280de930, title "Tuner" grey 808080, icon 0x203, 2 pages; pushes tuner settings to the core on show |
| `0x280f8250` | ui_blockTypeInfo | H | (type 0..25, out 0x2c) |
| `0x280f827c` | ui_categoryInfo | H | (cat 0..18, out 0x2c): name, colours, icons |
| `0x280f835c` | g_blockTypeInfo | H | 26 x 0x2c |
| `0x280f87d4` | g_categoryInfo | H | 19 x 0x2c |
| `0x281043e8` | core_selectedBlock | H | (&half) -> block id (thunk 0x28105668) |
| `0x2810d07c` | finalTest_menuOnKey | H | key listener of the factory final test's first view (press only): keys 8 / 9 move over 9 items, 19 runs one |
| `0x2810d388` | finalTest_init | H | factory final-test UI, run instead of the app at boot mode 4: header, 9 UI Test items, 5 test views |
| `0x281114c8` | clkTracker_stateIdle | H | F8 -> running; FA/FB -> emits 0; FC -> emits 1; event 7 -> emits 2 |
| `0x28111564` | clkTracker_stateRunning | H | F8 -> 25e6/interval tenths BPM, 18.0..300.0, smoothed, emits 4 on change; FA/FB emits 0; FC -> idle + emits 1; 500 ms check without F8 -> emits 3, idle |
| `0x28114a1c` | current_preset | H | returns the HelixCore handle (0) stored at 0x284e66f8; thunk 0x281474c0 |
| `0x28114c64` | boot_mode_get | H | word 0x282c574c: bit 0x2 -> 1, 0x4 -> 2, 0x8 -> 3, 0x10 -> 4, 0x40 -> 6, 0x8000 -> 7, else 0 (normal app) |
| `0x28122a48` | setting_step | H | (ctx, meta, cur{u8 kind,u32 v}, delta, out, layoutB, detent): kind 1 bool (sign of delta), 2 int (+delta, or delta*range/50 if range>0x80, clamp), 3 float (unit-class step 0x28121614); arg6 selects meta layout (1: kind +0xc, min +0x14, max +0x18; ... |
| `0x28124218` | core_findSyncCompanion | H | (core, param, &tempoSync, &syncSelect): meta "sync" 1 -> TempoSync1 / SyncSelect1; 2 -> TempoSync2 / SyncSelect2 |
| `0x28126bdc` | modelListModel_categoryName | H | table 0x28134030 |
| `0x28126c20` | modelListModel_subcategoryName | H | table 0x281344cc |
| `0x28126c70` | modelListModel_itemPtr | H | (cat, sub, idx, &ptr) |
| `0x28126cac` | modelListModel_itemName | H | copies item+0xe |
| `0x28126d38` | modelListModel_btypeOfUnlisted | H | (nameIndex, &btype): block type for 9 models not in any browser list (table 0x2812e1bc stride 0x44: Vintage Digital x2, Line 6 2204 Mod, Poly Sustain, Glitch Delay x2, Shuffling Looper x2, 12-String); used by 0x2813e408 when pid->item is null |
| `0x28126db8` | modelListModel_subcategoryCount | H | table 0x28134480 |
| `0x28126dc4` | modelListModel_itemCount | H | table 0x28134350 |
| `0x28126dd4` | modelListModel_init | H | sets up the user-model-default stores A (0x1a0d0d, 0x640) and B (0x2a377e, 0x488), builds B's per-id table 0x283c6ae8 (ids 0..0x340), rebuilds a store when empty or on reset bits 13 / 18 |
| `0x281272c0` | modelListModel_findItem | H | model -> (cat, sub, idx) |
| `0x28134030` | g_mlCategoryNames | H | 19 x 26 |
| `0x28134220` | g_mlItemLists | H | ptr\[76\] |
| `0x28134350` | g_mlItemCounts | H | u32\[76\] |
| `0x28134480` | g_mlSubcategoryCounts | H | u32\[19\] |
| `0x281344cc` | g_mlSubcategoryNames | H | 19 x 4 x 26 |
| `0x2813aab8` | core_getParam | H | (h, pos, query, out): sel -2 at a DSP's split position (DSP x 20 + 10) reads split parameters (0x2813a990), at its join position (+19) join parameters (0x2813da34); otherwise decode, dsp_model_lock, coreInt_getParam 0x2813ee40 |
| `0x2813ba7c` | core_notifyParamChanged | H | (core, pos, query9, value5): listener slot 6 (core+0x42b8) code 0x1406, record {+0 handle, +4 code, +8 pos, +0xc 9-byte param query, +0x15 5-byte packed value}; returns 0 when the slot is empty; ... |
| `0x2813cbc8` | core_irTableStore | H | (core, entry 0x5c): copies the entry into the IR table core+0xa98 at the slot with the same block id, else the first free (-1); -0x13 when all 4 are used |
| `0x2813cc14` | core_irEntryFillIds | H | (core, entry): identity strings of slot A (+0xc) into +0x14 and, if count +0x58 >= 2, slot B (+0x10) into +0x35 (0x2809ba84); no DSP traffic |
| `0x2813d05c` | core_getBlockModelInfo | H | 0x50 B: +0xc pid, +0x14 cat, +0x15 sub |
| `0x2813e63c` | dsp_model_lock | H | (handle): handle 0 -> v_mutex_lock(core+8); a non-zero handle locks address 8 (bogus); the mutex is the kernel's recursive mutex {owner TCB, count} (0x100891e8), no timeout; ... |
| `0x2813e654` | dsp_model_unlock | H | (handle): releases the core mutex at core+8 taken by dsp_model_lock 0x2813e63c |
| `0x2813e6f4` | core_buildPidItemTable | H | boot: preset id (<0x341) -> browser item pointer table (0x2813e7a8 literal) over all lists; later lists overwrite |
| `0x2814781c` | mlist_itemCount | H | HelixCoreExtensions |
| `0x28147848` | mlist_subCount | H |  |
| `0x2814786c` | mlist_itemName | H |  |
| `0x28147914` | mlist_subName | H |  |
| `0x28147ae4` | mlist_catAvailable | H |  |
| `0x28147b04` | mlist_subAvailable | H |  |
| `0x28147b34` | mlist_itemAvailable | H | item+0x28 |
| `0x28147b58` | mlist_outputAvailable | H | (core, outIdx, &ok): 7 (Send 1/2) ok iff (DSP0/DSP1 +0xab4) & 0x13 == 0; 8 (Send 3/4) iff & 0x2c == 0; others always ok |
| `0x28147b7c` | mlist_itemToModelDesc | H | 0x34 descriptor |
| `0x28148a84` | block_assignModel | H | movs r3,#0 ; b.w 0x28148908 (UI variant). Callers modelListView_enterMode / stepModel, app_280925e8 |
| `0x28148a94` | block_recordToDesc | H |  |
| `0x28148ccc` | block_desc_get | H | ed: input B position -> split desc, output B -> join desc, else decode + remap (0x2813e578) + core lock + helixCoreInt_getElementDesc + coreExt_descToPublicDesc |
| `0x2814ad70` | core_stepParam | H | (core, element, paramRef, delta, outPacked, accel): current value (0x2813ee40), parameter record, then setting_step 0x28122a48 (step and clamp) |
| `0x2814ae34` | hook_irNamFilterSite | H | bl 0x28122a48 inside core_stepParam (4-byte BL) |
| `0x2814b134` | core_adjustParam | H | (handle, position, paramRef, delta, accel): core lock, old value, core_stepParam, notifies only if the packed value changed |
| `0x2814b604` | mlist_updateAvailability | H | writes item+0x28 and 0x284e6660 per block |
| `0x2814babc` | mlist_refreshForBlock | H | lock + 0x2814b604 |
| `0x2814bb30` | mlist_initAvailability | H | boot (app init 0x28093962): all items available, sub bits for non-empty lists, item+0x2c = DSP cost (block_cost_get) |
| `0x2814e04c` | coreMeter_getRange | H | (preset, pos, &min, &max) from +0x4a8c/+0x4a90; the inspector maps -min 18/30/42/90 to range 1..4 |
| `0x2814e0f8` | core_modelHasGainMeter | H | (preset id) true when the model's info has a gain-reduction meter (type 5, count > 0) |
| `0x2814e2f0` | coreMeter_setupForBlock | H | fills core meter record +0x4a7c: finds DSP output "GainEvent" (0xe6) or Low/Mid/High (0x3e1/0x3df/0x3e0); copies min/max to +0x4a8c/+0x4a90; +0x4a8a = three bars |
| `0x28173654` | g_backBufferIndex | H |  |
| `0x281737a0` | g_overlayList | H | head of the overlay node list (overlay_register) |
| `0x281739e0` | g_layerList | H |  |
| `0x281752e8` | g_renderSem | H |  |
| `0x281752f0` | g_redrawLayersReq | H |  |
| `0x28175304` | g_redrawViewsReq | H |  |
| `0x28175308` | g_viewPool | H | pool gives 63 nodes (0x28175310..0x281758f8), layers 21 (0x281737d8..), overlays 15 (0x28173668..) |
| `0x28175908` | g_viewList | H |  |
| `0x281759d0` | g_listenerLists | H | 7 x 8 B list heads |
| `0x28175a08` | g_listenerMutex | H | UI listener mutex: taken by ui_postEvent 0x2808b668 (listeners run in the posting task) and by the app task while it runs app_postWork items |
| `0x28177adc` | g_inputBlocked | H | drops classes 1,2,6 in ui_postEvent |
| `0x28178e6c` | g_guiMutex | H | gui_lock: the widget code's mutex |
| `0x281802c0` | g_bypassAssignInsp | H | layer 12 data 0x48 B: +0x40 mode, +0x41 page, +0x45 ACTION armed |
| `0x28185238` | g_currentOverlayNode | H | current overlay node, compared by app_isOverlay / app_onPedal |
| `0x2818523c` | g_currentLayerNode | H |  |
| `0x28185244` | g_currentViewNode | H |  |
| `0x28185254` | g_editInsp | H | block inspector data, 0xac bytes (layout in screens.md) |
| `0x28185434` | g_fsPedalEdit | H | overlay 2 data: +0x58 last pedal value, +0x5c selected FS, +0x5d page, +0x5e page count, +0x60 shown |
| `0x28188e54` | g_menuLayer | H | layer 2 data: +4 shown, +8 key listener |
| `0x28188e78` | g_menuLayerNode | H | layer 2 node variable (nav switch 0x2808f724 case 2) |
| `0x28188eb8` | g_modelListView | H | view data struct |
| `0x2818a328` | g_prevOverlayNode | H | applyNav stores the outgoing overlay node here when overlay 0 or 1 replaces another; nav overlay 3 = show it again |
| `0x2818a32c` | g_midiClockExternal | H | 1 while incoming MIDI clock drives the tempo: set by the start and tempo listeners, cleared by the stop and clock-lost listeners; read by 0x2809305c |
| `0x2818a32e` | g_navRequestedLayer | H |  |
| `0x2818c21c` | g_homeView | H | home view data, 0x19bc bytes (layout in ui.md) |
| `0x2818f830` | g_navRequestMask | H |  |
| `0x2818f8b8` | g_irMutex | H | IR table mutex |
| `0x2818f8c0` | g_irTable | H | 128 x 0x70: +0 ch,+1 lenClass,+4 checksum,+8 name\[64\],+0x49 id\[33\],+0x6c present |
| `0x28195624` | g_midiClockRx | H | clock receiver: +0 init, +1 started, +4+8k listener list k (0 start, 1 stop, 2 lost, 3 tempo), +0x24 / +0x24c tracker for port 0 / 1, +0x4ec / +0x4f4 their mutexes, +0x700 / +0xb08 task run flags |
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
| `0x282c574c` | g_bootStateWord | H | built at boot from footswitches held at power-on: low bits boot mode (FS1 /3, FS2 /0x40, FS4 /0x11, FS7 without FS8 /5), high bits reset requests (storage.md) |
| `0x284e6660` | g_mlAvailability | H | u32\[path*19+cat\] subcategory bitmask |
| `0x285a3f50` | g_framebuffer0 | H | second at 0x2865f750 |
| `0x2971b950` | g_fontTables | H | per font id (stride 0x604): tracking word, then 128 x {width, height, Entry 9 item} (item -1 = none); next object at 0x2971d764 |
