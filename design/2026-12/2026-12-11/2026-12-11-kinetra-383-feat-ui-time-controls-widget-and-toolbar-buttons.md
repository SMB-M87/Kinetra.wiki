# feat(ui): time controls widget and toolbar buttons

*Pull request [SMB-M87/Kinetra#383](https://github.com/SMB-M87/Kinetra/pull/383), merged 2026-12-11 from `feat/728-time-controls-widget`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the widget lives | A new `include/kinetra/runtime/ui/time_controls.h`: `ui::time_controls(frame, rect, time, cards)` applies a press to the `TimeControl&` and returns which button (`ui::TimeButton`); `ui::apply(button, time)`, `ui::time_button_rects(rect, gap)` and `ui::draw_time_button(...)` are the pieces it is made of | The plan allowed "returns what was pressed or applies it": doing both keeps one call for the common use and still tells the caller what happened. The toolbar has no `ui::Frame` (its `update()` and `draw()` are separate phases), so it draws from the same `draw_time_button` and applies with the same `apply`, and the two look and act alike. `time_controls()` repeats `button()`'s press logic (hovered, `point.started`, `activate`) instead of calling `button()`, because `button()` draws only text and these buttons draw icons |
| Labels | The buttons show icons (pause, play, step: new `ui::Icon` values, 5×7 bitmaps in the default theme) and `TimeControl::speed_label()` (`1x`, `1/2x`, ...); only the explain card ids are parameters (`ui::TimeControlCards`, and `pause_button`, `step_button`, `speed_button` in `SettingsCards`) | No text of the buttons is the application's: the plan's "labels" reduce to the cards Lab supplies. The decided `×¼` is `1/4x`, because the fonts draw ASCII and `speed_label()` already exists |
| Toolbar place | Fixed cells after the DEBUG cell, whether DEBUG shows or not: pause/play 112–136, one tick 136–160, slow motion 160–200 (`pause_button_right`, `step_button_right`, `time_controls_right`) | A button that never moves is easier to hit and to test, and Lab already places its guide button at a fixed `debug_button_right`, leaving the DEBUG gap; with debug mode off the row shows that gap (screenshot below) |
| Opt-in | `SettingsOverlay`'s constructor takes a borrowed `TimeControl *time = nullptr` as its last argument; without it the toolbar is unchanged | No Lab code changes or breaks in this step; step 3 passes each lab's `TimeControl` |
| Input | A press on a time cell applies it and makes `update()` return true on that frame only, without setting the modal state | The press is not also a click in the world, and the debug menu keeps showing |

## What and why

Part of SMB-M87/Kinetra-Lab#728 (step 2 of the plan in SMB-M87/Kinetra-Lab#869): the buttons that pause and play, run one tick and cycle slow motion, as a UI-kit widget and on Kinetra's toolbar after SETTINGS and DEBUG, the place decided with the user on 2026-12-11. A tap presses them as a click does, so they are the touch path. Also fixes the step-1 doc gaps the plan names: "Four small pieces" is now five, the `presentation_tests.cpp` row names `ModalPause` and `TimeControl`, and `docs/engine/runtime.md` points to `TimeControl`.

Checked by eye in a frame read back from the graphics test (640×480, debug mode off): from the left SETTINGS with its gear, the empty DEBUG cell, pause (two bars), one tick (triangle and bar) and `1x`, all in the toolbar's control frame. Nothing shows in any lab until step 3 passes a `TimeControl`, so there is no release video for this step.

## Verification

- `cmake --build --preset dev` for the runtime and view rows of `tools/verify/impact.md`; `ctest --preset dev-fast -R '^kinetra_(actions|behavior|label_stack|launcher|layer_set|presentation|settings_view|sound|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_tour|ui_widgets):'`: 453 of 453 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`; `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 48 of 48 passed, including the new toolbar case (the cells drawn, the row ending at `time_controls_right`, pause turning to play).
- New window-free cases: `ui_widgets_tests.cpp` (layout of the three rects, a click and a finger tap applied once per press, the gap pressing nothing, `apply()`), `settings_view_tests.cpp` (clicks and a tap on each cell, a press beside the row, the open panel, an overlay without a `TimeControl`, the explain cards).
- clang-format 23.1.5 `--dry-run --Werror` on every changed `*.h` and `*.cpp`; `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the changed sources and tests.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: clean.
- Lab: no theme there sets its own `icons`, and the new constructor argument and `SettingsCards` members have defaults, so Lab builds unchanged (checked by code search; CI's `lab` job runs the build).

## Review notes

- `SettingsOverlay::update()` now also returns true on the frame a time control is pressed; its doc says so.
- The toolbar draws at scale 1 like SETTINGS and DEBUG; the widget scales with its `Frame`.

**For the next worker** (step 3, Lab):
- The widget's call: `kinetra::ui::time_controls(frame, rect, time, cards)` (header `kinetra/runtime/ui/time_controls.h`). On the toolbar, pass the lab's `TimeControl*` as the fourth argument of `SettingsOverlay` (`SettingsOverlay(rows, &debug, leave, &time)`) and the three card ids in `SettingsCards::pause_button`, `step_button`, `speed_button`.
- The toolbar row now ends at `SettingsOverlay::time_controls_right` (200). Lab's guide button (`kinetra_lab::guide.h`, at `debug_button_right`) and Evo's hand row (`evo/hand.h`, which static_asserts against these constants) sit on the cells 112–160 now taken: move them to start at `time_controls_right`, and update their layout checks and explain tests.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmrnUJaTrCsqwTfXJj) · [manager](https://claude.ai/code/session_01PNJvEpacj1YCrrdbLYhfpc)

Effort: 47.2k tokens written (≈ 73 pages) · 13.3M read · $4.64 at 2026-12 prices, 20:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmrnUJaTrCsqwTfXJj","role":"worker","written":47171,"read":13339424,"usd":4.64325602,"at":"2026-12-11T20:59:28Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
