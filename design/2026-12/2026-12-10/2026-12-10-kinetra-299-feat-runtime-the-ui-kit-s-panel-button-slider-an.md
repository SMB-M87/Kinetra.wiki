# feat(runtime): the UI kit's panel, button, slider and list

*Pull request [SMB-M87/Kinetra#299](https://github.com/SMB-M87/Kinetra/pull/299), merged 2026-12-10 from `feat/701-ui-widgets`.*

Step K2, merge after #296. Step K2 of the [UI kit plan](https://github.com/SMB-M87/Kinetra/pull/290) (SMB-M87/Kinetra-Lab#701): panel, button, slider and list on K1's theme, layout and `draw_frame`. The plan's decisions hold (immediate mode over a per-frame `ui::Frame`, Q1–Q7); below only the choices this step made inside them.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Drawing and testing | `ui::Frame(input, theme, scale, state, Runtime * = nullptr)`: without a runtime a widget draws nothing but still answers input and registers its card | One code path for drawing and picking, tested window-free with `SyntheticInput` like `settings_view_tests` |
| What lasts between frames | `FrameState{active}` (the widget the left button went down on) and `ListState{selected, scroll, focused}`, both owned by the caller | The plan's "widgets keep no state except where the caller owns it" |
| Widget ids | Hash of (label, card), plus the n-th repeat of that pair this frame | No id stack to push and pop; ids stay stable while the call order does |
| When a button acts | On the frame the left button goes down on it, not on release; a press dragged onto it never | Same as today's overlays (`input.clicked`), so K4 moves them without a behavior change |
| Slider | Press sets the value from the pointer across the bar; the drag keeps it while held, beyond the bar too; wheel one step per notch (1/20 of the range without steps); value always clamped and on a step | A drag must not drop when the pointer leaves a thin bar |
| List keys and wheel | Up/Down only while focused (a press on the list focuses it, a press elsewhere clears it) and scroll to keep the selection in view; the wheel scrolls the view only, within the items | Two lists on one screen must not both take the arrows; a wheel that moved the selection would fight the keys |
| Explain registry | `view/ui/explain.h`: `ExplainEntry{rect, card}` in drawing order; an empty card is still recorded | Registration only, per the plan; K6 looks up, and `unexplained` needs widgets without a card |

## What and why

The kit's first widgets, so K3 (text field, card, legend, bar, tag) and K8 (the launcher's sections) build on them.

- `include/kinetra/runtime/ui/frame.h`: `ui::Frame`, `FrameState`, `WidgetId`, `Frame::id`, `hovered`, `activate`, `explain`, `explained()`.
- `include/kinetra/runtime/ui/widgets.h` + `src/runtime/ui/widgets.cpp`: `panel` (returns its content rect), `button`, `slider` with `SliderRange`, `list` with `ListState`, and `visible_rows`/`list_row`, the one row layout for drawing and picking.
- `include/kinetra/view/ui/explain.h`: `ExplainEntry`, `ExplainRegistry`.
- New `tests/ui_widgets_tests.cpp` (`kinetra_ui_widgets`), and a `kinetra_engine_graphics` case that the widgets draw in their theme's roles.
- Impact table: the new suite in its rows, and `kinetra_ui_layout` added to the simulation row, which `test_impact_table` asked for since K1 (it failed on #296's head).

Part of SMB-M87/Kinetra-Lab#701.

## Verification

- `cmake --build --preset dev --target kinetra_ui_widgets_tests kinetra_ui_layout_tests kinetra_settings_view_tests kinetra_launcher_tests kinetra_presentation_tests` and `ctest --preset dev-fast -R '^kinetra_(ui_layout|ui_widgets|launcher|presentation|settings_view):'`: 156 of 156 passed (with the review round's two cases).
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 35 of 35 passed (rerun on the merge with main), with the new widget case (panel surface and title bar, a button's fill and border unlit and lit, the slider filled to half, the selected list row banded).
- Failure evidence: with the list's scroll-into-view on Down removed and the button never lit, `a list selects by click and by keys, and keeps the selection in view` and the graphics case's lit-button checks fail.
- clang-format 23.1.5 `--dry-run --Werror` on every changed `*.h`/`*.cpp`; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `widgets.cpp` and `ui_widgets_tests.cpp`.
- `python3 -B tools/check_test_input.py` (new on main): the widget drawing case gets its `Input` from `SyntheticInput`.
- `python3 -B -m unittest discover -s tools/tests` (180 OK), `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`.

## Review notes

- No overlay uses the widgets yet (K4), so no pixel of today's screens changes.
- `list` returns true also when it moves a selection past the end back onto the last item: the caller's value changed.
- The list draws whole rows only (no clipping), so `scroll` stays a whole number.
- Overlapping widgets: in drawing order the earlier widget takes a press, and one drawn on top of it is then not `hovered`, so the bottom one wins. None overlap in K2; K4's overlays may, and should then call the top widget first or not overlap.
- Review round 1: a press in the same poll as the previous release now releases `active` (03ca7e2); the slider's text has the decimals that make its step whole, `ui::slider_text` (9d3b510).
- For the next worker: main now runs `tools/check_test_input.py`; a test, graphics cases too, takes its `Input` from `SyntheticInput::next_frame()`.
- For the next worker (earlier): call widgets in drawing order on one `Frame` per frame and keep one `FrameState` per screen; click a list row through `ui::list_row`, as `DebugMenu::row_point` does. K3's text field needs keyboard focus: `ListState::focused` is the pattern (caller-owned, set by a press on it); consider moving it into `FrameState` once two widget kinds need it.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFUXd5XxsoARr3hTki) · [worker, merge with main](https://claude.ai/code/session_01X7aQDFegpPUU11eBwzyVKF) · [manager](https://claude.ai/code/session_01X7aQDF46CT5fPVzJyAQjRW) · [orchestrator](https://claude.ai/code/session_01X7aQDFAccaDtdNFbv2vsiB)

Effort: 14.1k tokens written (≈ 22 pages) · 6.0M read · $2.11 at 2026-12 prices, 06:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFegpPUU11eBwzyVKF","role":"worker","written":14056,"read":6040743,"usd":2.11,"at":"2026-12-10T06:19:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
