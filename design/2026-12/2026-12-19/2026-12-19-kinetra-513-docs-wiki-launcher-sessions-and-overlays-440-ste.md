# docs(wiki): launcher, sessions and overlays (#440 step 9)

*Pull request [SMB-M87/Kinetra#513](https://github.com/SMB-M87/Kinetra/pull/513), merged 2026-12-19 from `docs/440-9-launcher-overlays`.*

## What and why

Part of #440, step 9 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the launcher, sessions and overlays. `Engine-launcher-overlays` is the one home of their contracts and now answers the step's three newcomer questions from the page alone; `Engine-media` keeps only where each GIF is shown, what makes it stale and how to refresh it. The 18 raw comment files of the step (1,191 comments) and their 16 blocks in `raw/names.md` are gone. The step had no `.docs-baseline` lines left to remove.

## Decisions

- **Structure.** *Launcher* is split into *The menu*, *Pages*, *Geometry*, *Errors on the menu*, *The session host*, *Previews*, *Refresh*, *The loop* (with the frame's order as a numbered list) and *Throws and edge cases*. *Settings overlay* gains *Input*, *Layout* and *Throws and edge cases*; *Debug menu, help and text* gains *Rows as data*, *Steering through rows*, *Layer sets*, *The panel*, *Throws and edge cases* and *Drawing kit, help and text* (with a drawing contract: which functions draw inside the caller's frame). The H2 headings stay, so every link into the page still resolves.
- **Ownership** is stated once per overlay: *Who owns the values* (settings), the first paragraph of *Rows as data* (debug menu), *What it shows, and where it reads it* (inspector).
- **Tables (decision 6).** The settings *Layout* table, the `DebugEntry`, steering and layer-set tables became bullet lists. Table rows: `Engine-launcher-overlays` 32 of 257 lines (12 %), `Engine-media` 7 of 39 (18 %). No paragraph or list item on either page is over 1,000 characters.
- **GIFs (decision 5).** `ui-launcher`, `ui-settings`, `ui-debug-menu`, `ui-debug-layers` and `ui-inspector` are embedded in the sections they show, each with the caption that was its row in `Engine-media`'s *Files* table; that table became a list of where each is shown. No new captures.
- **Raw files, what went where** (everything not listed as dropped is on the page):
  - `inc/runtime/launcher.h`, `src/runtime/launcher.cpp`: *Launcher*. The grid rule and why three columns only for three cards, the 9/16 card height, focus and overlay rules and why a resting pointer does not hover, the pointer settled after `show_configurations` and why, the error panel taking the pointer and why the real pointer is tracked, `took_click`, the host's transitions and why the preview goes first, the 16:9 preview viewport, a failing preview factory and why it is not asked again, refresh and its clamping, the frame's order, why the clock resets on a transition, sound priority, theme restore by exception, the 500 ms title refresh and why, the web loop on the heap and why, and every throw.
  - `inc/runtime/settings_view.h`, `src/runtime/settings_view.cpp`: *Settings overlay*. Borrowing and lifetimes, `on_press` timing and why (the browser's file picker), what `on_press` must not do, wrapping by code points and why, the measured width and why, the slider formula and the twentieth step, Ctrl on release and why, focus loss and why, a click frame taking the click alone and why, the 228 x 440 scale and why, every layout number, explain cards, and every throw.
  - `inc/runtime/debug_menu.h`, `inc/view/debug_menu.h`: *Rows as data* and *The panel*. Every row field, kinds, folds, choices, the four-decimal rounding and why, `debug_rate`'s overflow-free doubling, the setter's copy semantics, ids, typed numbers (seven digits and why, Enter only and why, the label kept and why), `keys_captured`, scale and why, every constant and point function, and every throw.
  - `inc/view/debug_steer.h`: *Steering through rows*. Rows, names and why they live in the application's table, the summary line, `log_swaps` record fields and rules, and the `out_of_range` of a bad index.
  - `inc/runtime/error_view.h`, `src/runtime/error_view.cpp`, `inc/runtime/hud_text.h`: *HUD text and errors*. Sizes and why, colors and why, wrapping rules, cut mark, the panel's placement and keep-clear rule and why, one line per notch and why, fractional scroll and why, whole pixels and why, throws.
  - `inc/runtime/inspector_view.h`, `src/runtime/inspector_view.cpp`, `inc/view/inspector.h`, `inc/runtime/inspector_layout.h`: *Agent inspector*. The snapshot model, typed values and why, the row helpers and their ranges, the view's columns and inward alignment and why, lock, reset, explain, and the area with its middle-of-window bound and why.
  - `inc/runtime/help_view.h`: *Drawing kit, help and text*, **Help** (every default).
  - `inc/runtime/debug_shapes.h`, `inc/view/debug_arrow.h`, `inc/view/modal_pause.h`: *Presentation helpers* (outlines, routes, trails, labels with their throws and defaults, arrows with their geometry, styles, the shortest-length rule and why, `ModalPause`'s frame contract).
  - Dropped as restating the code: private members and helpers of `LaunchMenu`, `SessionHost`, `LauncherLoop`, `SettingsOverlay`, `DebugMenu` and `InspectorView` (`paths_`, `real_pointer_`, `dragging_`, `control_armed_`, `part_at`, `panel_rect`, column widths), single-field descriptions such as "Whether the panel shows", and the `namespace` lines.
- **Diagram fix.** The *The loop* state diagram lacked the `initial` selection; `[*] --> Running` is added.
- **Audit (term b).** A sonnet subagent read the condensed raw (113 kB) and the pages: 158.9k tokens, 12 items, none wrong. All 12 were added: the arrow geometry and style defaults, label padding defaults, help origins and card, a drawing contract (which functions draw inside the caller's frame, what is borrowed for the call), `SwitchablePipeline`, a choice row without a valued heading and the empty id without a prefix, the inspector's left edge with the menu hidden, `close_bounds` and a nonfinite `first_line`, an empty inspector row and `explain` when it does not fit, `lines_below` and `error_lines` bounds, the `MenuLayout` guarantees and `default_configuration` without configurations, and `DebugFolds`' open section and the card id form.

## Verification

Risk level: Docs (docs-only, `wiki` branch).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki9` (from `main` at `64a5095`): "All links resolve in 57 wiki pages".
- `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams checked against the code:
  - *Pages* flowchart (5 nodes): the `LaunchEntry` rules of `include/kinetra/runtime/launcher.h` (a card starts, opens a page or informs); unchanged.
  - *The loop* state diagram (3 states): `LauncherLoop::frame` in `src/runtime/launcher.cpp`; the `initial` transition was missing and is added.
- **Newcomer check (term c).** A sonnet subagent with the wiki only used 78.6k tokens and answered all three questions correctly. Of its gaps, four are answered in the second commit: who owns the debug flag (the sentence was ambiguous), which values the debug menu changes (Demo's UPS and MOTION rows), where `UiAction::menu` is defined (link to *Actions*), and how an application picks the selected object. The rest were outside the questions.

## Review notes

### For the next worker

- Step 10 (UI kit and view helpers): *Presentation helpers* at the end of `Engine-launcher-overlays` holds view helpers that are not overlays (`zoom`, `RateCounter`, `ScopedCameraShift`, `Trail`, `LabelStack`, debug shapes and arrows, `ModalPause`). I added the contracts of this step's raw (`debug_shapes.h`, `debug_arrow.h`, `modal_pause.h`) there; whether they move to an `Engine-ui` or view-helpers page is yours. The *Drawing kit* bullet (`ui/draw.h`, `overlay_theme`) is the UI kit's too.
- The page is now 77 kB (was 51 kB). The audit's list was short this time (12, none already on the page) because the raw was read before writing.
- The raw test blocks of `raw/names.md` for `debug_steer_tests`, `launcher_tests` and `settings_view_tests` are step 11's and stay.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmkXCRQD5wfjUqVdya) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)
Effort: 81.8k tokens written (≈ 126 pages) · 10.6M read · $5.27 at 2026-12 prices, 03:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmkXCRQD5wfjUqVdya","role":"worker","model":"opus","written":81839,"read":10610712,"usd":5.26957926,"at":"2026-12-19T03:01:16Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
