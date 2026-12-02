# feat(runtime): row points of the debug menu and the settings panel, and Kinetra's tests on them

*Pull request [SMB-M87/Kinetra#145](https://github.com/SMB-M87/Kinetra/pull/145), merged 2026-12-02 from `feat/panel-row-points`.*

## Problem

A test or a tool that clicks a row of the debug menu or the settings panel works out where that row is on screen by copying the panel's layout: the settings panel's `viewport / 2 + (point - half_extent()) * scale(viewport)` in `tests/settings_view_tests.cpp:79` and `:262`, its draw-side twin `viewport / 2 - half_extent() * scale` in `tests/runtime_tests.cpp:1021`, the debug menu's `origin + Vec2{x, row_top(row) + row_height / 2} * scale` in `tests/launcher_tests.cpp:469-482` and `:601`, `tests/runtime_tests.cpp:944` and `:972`, and the debug menu's place below the toolbar, `Vec2{8, 32}`, in `tests/settings_view_tests.cpp:446` and `:462`. Kinetra-Lab copies the same in its capture tool (`tools/capture/src/stage.cpp`, `tools/capture/src/tour/tour.cpp`) and in the tests of every lab. Each copy breaks silently, or clicks the wrong row, when the layout changes. This is the second step of #124, the engine half of Lab's capture lane ([design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-capture-tool)).

**Goals**

1. `DebugMenu::row_point(viewport, row)` and `SettingsOverlay::row_point(viewport, row)` give the screen point at which a click acts on a row, from the one mapping that drawing and picking use.
2. No test in Kinetra copies the layout of either panel to reach a screen point: they use the row points, the panel-to-screen mapping and the published place of the debug menu, with `SyntheticInput` (#138).
3. Kinetra-Lab still builds and passes its tests at this commit, so the pointer pull request goes green.

**Non-goals.** Lab's tests and capture tool on the row points ([Kinetra-Lab#240](https://github.com/SMB-M87/Kinetra-Lab/issues/240), the third step of #124); the toolbar buttons (SETTINGS, DEBUG), which are not panel rows; menu rows through a setter (#123).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Shape of the row point | `row_point(viewport, row)`, plus an overload `row_point(viewport, row, x)` for a part of the row at panel x `x` (a stepper or zoom button) | The design's signature for the common click; the overload covers the buttons without a test computing the row's middle itself |
| Points that are not rows | `screen_point(viewport, point)` on both panels: panel pixels to logical window pixels, for the action row, the title bar, band edges and pixel probes | The same mapping `update()` and `draw()` now use, so a point a test gives is the point the panel draws and picks; without it the action-row and band tests would keep a copy |
| Where the settings panel puts the debug menu | `SettingsOverlay::debug_menu_origin`, public, was a constant in `settings_view.cpp` | A test or a tool that has no `update_debug()` frame behind it places a `DebugMenu` there instead of writing `{8, 32}` |
| Where on a row | Debug menu: half way down, at `label_left(0)`, which is on the label part of every row whatever its depth. Settings panel: the middle of the click band (`row_y + 4`) at the label's left edge | A click there runs the row's action on every row kind; on a settings zoom row it does nothing, which the header says |
| Rows past the end | Debug menu: no check, the point lies below the panel (the menu does not know its rows). Settings panel: `std::out_of_range`, like `row_y()` | Each follows what its panel knows |

The mapping is unchanged in value: the debug menu's `origin + point * scale`, the settings panel's `viewport / 2 + (point - half) * scale`. Drawing the settings panel now goes through that form instead of `origin + point * scale` with `origin = viewport / 2 - half * scale`; the two are the same number whenever the arithmetic is exact, as at the 1280 × 800 scale of 2, and differ at most in the last bit before pixel snapping otherwise.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A debug menu row point clicks its row, at every depth, at the default and a fixed origin, in a large and a small viewport | New case in `launcher_tests.cpp`: a click at `row_point` of each row runs that row's action only | Targeted, `kinetra_launcher` |
| The `x` overload hits the stepper buttons | Stepper case clicks through `row_point(viewport, row, x)` | Targeted |
| A settings row point flips its toggle and opens its section, before and after a section above it expanded, in all four layouts | New case in `settings_view_tests.cpp` | Targeted, `kinetra_settings_view` |
| Settings `row_point` rejects an invalid row | `std::out_of_range` case | Targeted |
| `debug_menu_origin` is where `update_debug()` puts the menu | The existing check `origin == {8, 32}` gains the constant | Targeted |
| Drawing and `screen_point` agree | The draw cases in `runtime_tests.cpp` probe pixels at `screen_point` | Graphics, `kinetra_engine_graphics` |
| No mirror left | `git grep` over `tests/` for `half_extent() *`, `row_top(`, `* DebugMenu::scale`, `* SettingsOverlay::scale`, `{8, 32}` | Review |
| Lab still builds and passes | Lab clone with `external/Kinetra` at this branch: configure, build, `ctest` | Full (local), then CI |
| Every platform | Pull request CI: Ubuntu and both Windows toolchains | Full |

## What and why

`DebugMenu` and `SettingsOverlay` now give the screen point of a row themselves: `row_point(viewport, row)` where a click acts on the row, `row_point(viewport, row, x)` at a part of it (a stepper or zoom button), and `screen_point(viewport, point)` for any panel point. `SettingsOverlay::debug_menu_origin` publishes where `update_debug()` puts the debug menu. Both panels draw and pick through the same mapping, so a point a test or a tool takes from them is the point the panel draws and acts on. Kinetra's tests drop their copies of the layout (the `row_middle` and `click` helpers, the `at` lambdas of the draw cases, `{8, 32}`), and a test rule in [testing](https://github.com/SMB-M87/Kinetra/blob/main/docs/testing.md#rules-for-tests) keeps it so. The second step of #124; the third, Lab's tests and capture tool on `SyntheticInput` and the row points, is [Kinetra-Lab#240](https://github.com/SMB-M87/Kinetra-Lab/issues/240).

Refs #124 (the issue stays open for its third step).

## Verification

Kinetra, at the head of this branch:

- `cmake --preset graphics && cmake --build --preset graphics -j8`: no warnings; `ctest --preset graphics -j8`: 692 of 692 passed, the graphics suite included.
- Failure evidence: with `DebugMenu::row_point` moved onto the `[-]` button (`decrease_left + 1`) and `SettingsOverlay::row_point` moved below the band (`row_y + band_below + 1`), 8 cases fail: both new launcher cases, both new settings cases, and the help-section, zoom-button, zoom-limit and toggle cases that now click through `row_point`. Restored, all pass.
- `python3 tools/check_docs.py`: all links resolve. `python3 tools/check_test_input.py`: no test makes or fills an `Input`. `clang-format --dry-run --Werror` on the changed files: clean.
- `python3 tools/check_copies.py --term 'row_y()' --term '(8, 32)' --term 'click a row'`: the remaining hits name `row_y()` and `(8, 32)` where both still hold.
- Mirrors: `git grep -E 'half_extent\(\) \*|\* DebugMenu::scale|\* SettingsOverlay::scale|row_middle|\.origin\(' -- tests` finds only checks of the mapping itself: the scale that fits 22 rows in a 540-pixel window, how far a row point moves when a help section opens, and that `update_debug()` puts the menu at `(8, 32)`. `row_top(` remains only in the draw case's pixel probes inside a row (a mark, a button, the swatch), given in panel pixels and mapped by `screen_point`.

Kinetra-Lab at `fe53b51` (its `main`) with `external/Kinetra` at this branch (`50cd3a0`):

- `cmake --preset graphics && cmake --build --preset graphics -j4`: 206 steps, no errors, no warnings.
- `ctest --preset graphics -j4`: 635 of 635 passed (622 unit, 60 graphics with the `kinetra_smoke:*` runs, 15 soak).
- Lab's tests and capture tool still copy the panels (`tools/capture/src/stage.cpp`, `tools/capture/src/tour/tour.cpp`, the presentation tests of Demo, Dotio and i4sim, `launcher/tests/runtime_tests.cpp`), through `row_y()`, `actions_y()`, `half_extent()`, `row_top()` and `scale()`, which all stay; nothing there breaks. Moving them to the row points is [Kinetra-Lab#240](https://github.com/SMB-M87/Kinetra-Lab/issues/240).

CI on `50cd3a0`: `checks` passed, with `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes` all green.

## Review notes

- Own review of the final diff against `main` with the review checklist: the module README's suite table, `tests/README.md` and the contract page carry the new cases; `check_copies.py` finds only `row_y()` and `(8, 32)` still named where they are still true.
- No capture changes: the debug menu's drawing computes the same expression as before. The settings panel now draws with `viewport / 2 + (point - half) * scale` instead of `(viewport / 2 - half * scale) + point * scale`; a scratch program compared both after `snapped()`'s rounding for panel points from -4 to 400 on a quarter-pixel grid, half heights from 40 to 200 in steps of 0.5 and the viewports 960 × 540 (the clips' size, an inexact scale), 1920 × 1080, 1280 × 800, 1280 × 720, 640 × 480 and 800 × 600: 0 of 6 228 684 points differ.
- `label_x` in `settings_view_tests.cpp` (60) stays: it is a point on every label used for clicks across the band, not a copy of the panel's mapping.

https://claude.ai/code/session_01PNJvEntzxeX5KGstLtuBwc

---
_Generated by [Claude Code](https://claude.ai/code)_
