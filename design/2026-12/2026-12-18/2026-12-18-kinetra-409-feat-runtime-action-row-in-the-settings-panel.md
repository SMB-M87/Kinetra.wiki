# feat(runtime): action row in the settings panel

*Pull request [SMB-M87/Kinetra#409](https://github.com/SMB-M87/Kinetra/pull/409), merged 2026-12-18 from `feat/lab-937-settings-action-row`.*

## Problem

Kinetra-Lab wants MY DATA (EXPORT, IMPORT, DATA FOLDER) in the settings panel of every lab instead of a card on the launcher's list (step 3b of the plan in SMB-M87/Kinetra-Lab#950). The panel had only zoom, toggle and help rows, none of which is a button with an action, and its rows took no keyboard or gamepad. On the web, IMPORT must open the browser's file picker, which a browser allows only during the input that asked for it, so the press must reach the host in the frame of the click.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a press reaches the host | `ActionRow::on_press`, called inside `SettingsOverlay::update()` in the frame of the press | A request flag read later could be a frame late; a callback runs in the input's own frame, as the file picker needs |
| What is clickable | Only the button, from `action_left` (12) to `action_right(i)`; the text never | The text "only informs" (the step's wording) |
| Where the text goes | Beside the button when it fits on one line, else wrapped below it across the panel (from x 12 to 196), at spaces and inside a word wider than a line | A data folder's path has no spaces and must stay inside the panel |
| Width of text | Measured as the wider of the UI font and the bitmap font | `update()` has no Runtime, so layout cannot ask which font draws; the wider one fits either |
| Keyboard and gamepad | Focus over all rows: up/down (arrows, pad), wraps, none at each opening; confirm (Enter, Space, A) acts as a click on the label; left/right zoom a focused zoom row | The step asks for focus and Enter on the action row; a focus that skipped the other rows would be odd, and it costs nothing more |
| Breaking change | None: `SettingsRow` gains a fourth alternative | Lab's two `std::visit`s over `SettingsRow` (`labs/shared/include/kinetra_lab/settings.h`) use generic lambdas with `requires { row.label; }`, and `ActionRow` has `label` and `card` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A pointer press is reported once, in its frame | `an action row reports a pointer press once, in the frame of the click` (both edges of the button, a held press, the text not a button, closed panel not a button; large and tiny viewport) | unit |
| Keyboard and gamepad press once, in their frame | `an action row reports a confirm on its focus once, in the frame of the key` (Enter, Space, pad A; held key is one press) | unit |
| Focus wraps, resets, works every row | `the keyboard focus wraps, starts from none on each opening and works every row` | unit |
| Layout of a panel with the row | `an action row lays out like a row, and its text wrapped below pushes later rows down` | unit |
| The informing text wraps inside the panel | `an informing line wraps inside the panel and keeps all its text` (a Linux and a Windows path, one long word, spaces) | unit |
| Invalid rows | `invalid action rows are rejected` | unit |
| Explain mode | `an action row registers its button and its text with its card` | unit |
| Drawn as laid out | `an action row draws its button and its informing text inside the panel` | graphics |

## What and why

Part of SMB-M87/Kinetra-Lab#937

Adds `kinetra::ActionRow` to the settings panel: a labelled button that calls `on_press` once in the frame of its press (pointer, or keyboard and gamepad focus with confirm), with an optional informing text beside or under it. Docs: `docs/engine/launcher-overlays.md#settings-overlay`.

API for Lab:

```cpp
kinetra::ActionRow{.label = "IMPORT", .on_press = [&] { open_file_picker(); }, .info = "", .card = "lab.settings.import"}
```

## Verification

Code block, runtime row of the impact table (Full):
- `cmake --build --preset dev --target kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests`; `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):'`: 235/235 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`; `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 50/50 passed.
- clang-format `--dry-run --Werror` on the changed files; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `settings_view.cpp` and `settings_view_tests.cpp`: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: pass.

## Review notes

- `SettingsOverlay::scale()` still fits a 228 x 315 panel ("the tallest Lab panel"). Three more rows (54 panel pixels, more with a wrapped path) may make Lab's tallest panel overflow small viewports; Lab's step should check that, and a Kinetra follow-up may then derive the scale from the panel's rows.
- The action row's focus is only over the rows; LAUNCHER, RESUME and EXIT are not focusable yet.
- Tester (ae0d31d, [findings](https://github.com/SMB-M87/Kinetra/pull/409#issuecomment-7824825471)): no defect. A gamepad alone cannot open the panel: `UiAction::settings` binds only Ctrl, and `Key` has no Start button to bind (only `pad_a`, `pad_b` and the pad), so the panel's gamepad focus works once it is open by Ctrl or pointer. Mapping a Start button is a follow-up outside step 3b. The focused button is drawn lit, as under the pointer, not pressed (0d94611 names it so).

### For the next worker

- Lab's `with_cards()` gives an `ActionRow` its card from its `label` like any row, so `settings_row("EXPORT")` finds it too.
- `on_press` runs inside `update()`: do not rebuild the overlay's rows from it (the overlay holds them while it runs the callback).

Sessions: [worker](https://claude.ai/code/session_01PNJvEn2tSJtHgTuJE55Ryq) · [tester](https://claude.ai/code/session_01PNJvEnPmYc2DXPRxis8z8g) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 40.4k tokens written (≈ 62 pages) · 15.2M read · $4.93 at 2026-12 prices, 00:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn2tSJtHgTuJE55Ryq","role":"worker","written":40414,"read":15227597,"usd":4.93360652,"at":"2026-12-18T00:01:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
