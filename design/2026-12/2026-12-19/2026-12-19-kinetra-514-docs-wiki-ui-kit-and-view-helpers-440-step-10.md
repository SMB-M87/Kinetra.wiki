# docs(wiki): UI kit and view helpers (#440 step 10)

*Pull request [SMB-M87/Kinetra#514](https://github.com/SMB-M87/Kinetra/pull/514), merged 2026-12-19 from `docs/440-10-ui-kit`.*

## What and why

Part of #440, step 10 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the UI kit and view helpers. A new page `Engine-ui` (*UI kit and view helpers*) holds the kit's contracts: frame, theme and calm mode, drawing, text and the UI font, layout and placement, widgets, time controls, grips, minimap, picture cards, end screen, explain mode, colors for every vision, camera, and the drawing view helpers. It has a class diagram of the kit and a flow diagram of explain mode. The runtime module page's UI-kit bullets are now short file lists that link to it (decision 2). The 31 raw files of the step (1,108 comments) and their `raw/names.md` blocks are gone.

## Decisions

**Page layout.** The kit needs more than one section, so it gets its own page `engine/Engine-ui.md`, with a sidebar line, a link from `Home` and `Engine`, and the Engine count set to 12. From `Engine-launcher-overlays`, the *Text* bullet, the *UI kit's drawing* bullet and the drawing helpers of *Presentation helpers* (outlines, a body's lines, trails, labels, debug arrows) moved to `Engine-ui`. The session glue (`RateCounter`, a session's frame, `ModalPause`, menu rows) stays under *Presentation helpers* and links across. *Layer sets* stays where it is, next to the debug menu. `zoom` and `ScopedCameraShift` merged into the new *Camera* section. The GIFs stay on their own sections, and *Picture cards* links to the launcher's GIF (decision 5).

**Per raw file: what moved where, and what was dropped (term a)**

- `runtime/bitmap_text.h`, `runtime/font.h` → *Text and the UI font*: units, cap height, baseline, fallback, UTF-8 decoding, kerning precondition, glyph table units, effects defaults, bitmap cell. Dropped: `detail::glyph_quads`, which is internal and sits in `detail`.
- `runtime/overlay_style.h` → *Drawing*, under "The old overlay style". Dropped: the per-color doc lines, which only name the palette roles that *Theme* lists.
- `view/ui/theme.h`, `view/accessibility.h` → *Theme, motion and calm mode*: roles, metrics with the defaults of both `Metrics` and Calm, icons, Calm's pick and why Okabe-Ito with cyan, motion, WCAG threshold, `theme_for`, `overlay_theme`.
- `runtime/ui/draw.h`, `src/runtime/ui/draw.cpp` → *Drawing*. Covers draw order and snapping, plus the reasons for the border ring, the half-in half-out shadow, square corners, the segment length and the top-rounded convex polygon.
- `view/ui/layout.h`, `view/ui/placement.h` → *Layout and placement*, including the half-open `contains`, `fill`, the outline pairing and its reason, the placement round trip, snap units and throws.
- `runtime/ui/frame.h` → *Frame*. Dropped: the FNV-1a constants (code); the separator's reason is kept.
- `runtime/ui/widgets.h`, `src/runtime/ui/widgets.cpp` → *Widgets*, including the text field and `wrap_text`, with every edge case of slider, list, legend, named bar and tag. The pixel units of the sizing helpers and the order of typed text before keys (and why) are there too. Dropped: the local UTF-8 helper lines, which restate the code.
- `runtime/ui/time_controls.h`, `.cpp` → *Time controls*.
- `runtime/ui/grip.h`, `.cpp` → *Grips and title buttons*, with the module page's suggested card texts moved here.
- `runtime/ui/minimap.h`, `.cpp` → *Minimap*, with the reasons for the slack and the scale axis.
- `runtime/ui/cards.h`, `.cpp` → *Picture cards and the card overlay*.
- `runtime/ui/end_screen.h`, `.cpp` → *End screen*: lock and its reason, fingers, press order, layout priorities.
- `view/ui/explain.h`, `runtime/ui/explain_mode.h`, `.cpp` → *Explain mode*, with the new *Adding an explanation* steps, the indicator and the card placement.
- `view/color_vision.h` → *Colors for every vision*: the model and severity, with why full severity; OKLab and why; the calibration of `distinct_distance`. Dropped: the matrix values (code).
- `view/camera.h`, `view/zoom_control.h` → *Camera*, with the defaults and throws.
- `view/trail.h`, `view/label_stack.h` → *View helpers*, with the throws, thread safety, and exact bits and their reason.
- `view/layer_set.h` → `Engine-launcher-overlays` *Layer sets*, which already held it. The three missing points were added there.

**The audit (term b).** A subagent read all 1,108 comments against the pages before deletion and listed 24 contracts it could not find. 23 were added: the unit of the `*_height` helpers, `Metrics` defaults, the `Camera2D` defaults, `held` up to the frame before the release, the empty layout parts, null and empty results, the `none` button, `snapped_drop` units, the reasons for `draw_top_rounded` and for the list band, and three on layer sets. One was not added: `glyph_quads`, which is `detail`. Audit: 145k tokens (Agent total).

## Verification

Risk level: Docs (verify skill's step-2 table: wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main`): all links resolve in 58 wiki pages, with the diagram and table checks passing.
- `python3 -B tools/check_docs.py`: passed. `python3 -B -m unittest discover -s tools/tests`: 525 tests OK.
- No `.docs-baseline` line belonged to this step. Every paragraph on `Engine-ui` is under 1,000 characters (script check).
- Diagrams: *The kit at a glance* (9 nodes) checked against `include/kinetra/runtime/ui/frame.h`'s members (`input_`, `theme_`, `state_`, `runtime_`, `explained_`) and the `Frame &` signatures of `runtime/ui/*.h`. *Explain mode* (6 nodes) checked against `view/ui/explain.h` and `runtime/ui/explain_mode.h`.
- Newcomer check (term c): an Agent on sonnet, 82k tokens. Q1 and Q3 were answered fully. Q2 was partly answered: the page did not say whether a colour-vision mode exists at run time. Fixed in the third commit, which says there is no such setting and how the colors are kept safe. Also from the check: *Adding an explanation* became a heading, and placement now links to grips.

## Review notes

### For the next worker

- Step 11 (tests): the test blocks of `raw/names.md` are untouched. `Engine-ui` *Tests* names the UI suites (`kinetra_ui_layout`, `kinetra_ui_widgets`, `kinetra_ui_explain`, `kinetra_presentation`, `kinetra_label_stack`, `kinetra_layer_set`) and links to `Tools-tests#test-map`. Keep that link, or point it at the per-module suites you make.
- Compacting the raw files to one line per comment block (`re` over `## Line` entries) cut the reading by about 45 %. It's worth copying.
- Rename candidates: none. Missing picture: none of the GIFs shows the widgets or explain mode. A capture of explain mode (the border, the `?` badge and a card) would explain it faster than the text does.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmbvXBH3eHsfo1ipFy) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)
Effort: 48.9k tokens written (≈ 75 pages) · 11.8M read · $5.21 at 2026-12 prices, 03:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmbvXBH3eHsfo1ipFy","role":"worker","model":"opus","written":48886,"read":11817816,"usd":5.20665298,"at":"2026-12-19T03:12:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
