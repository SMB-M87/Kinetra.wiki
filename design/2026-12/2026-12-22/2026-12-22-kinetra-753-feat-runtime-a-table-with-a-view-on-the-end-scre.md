# feat(runtime): a table with a view on the end screen, and a tree in rows

*Pull request [SMB-M87/Kinetra#753](https://github.com/SMB-M87/Kinetra/pull/753), merged 2026-12-22 from `feat/lab-1206-end-card-table`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The table | A fourth end screen section, `ui::EndTable`: a label, rows of cells, a row may be `dim`. The first column takes the room that is left, the later ones are as wide as their widest cell and end at their right edge | Numbers stay whole on a narrow card; a name that does not fit is cut with "..." |
| The view | `EndTable::view` is the `EndView` a series already has. The caller draws in `EndScreenLayout::views[i]` after `ui::end_screen()` | One way to supply a drawing, not two |
| Where the view stands | Right of the table, below it on a card narrower than `narrow_width` | The end card chosen for Evo |
| Short height | The view gives way first: it shrinks to the height that is left, down to the height of a series' plot, then goes and leaves the table the full width. It gets only the height that is left when every section fits without it; with two tables the later view waits until the earlier one is whole. Then the existing rule drops sections from the first that does not fit. On a card with a table, a higher card never takes away a section or a view | The table has priority; on a phone on its side the view stays beside the table at a lower height instead of vanishing |
| The tree | `ui::tree_rows()`, headless, in `view/ui/tree_rows.h`: places as rectangles, one row per generation. It draws nothing | The caller chooses lines, dots and colors |
| A tree over its limits | Per row: marked branches first, then the most descendants, then the lowest index. More generations than rows: the first generation and the last ones; a node hangs under its nearest shown ancestor, and `generation` shows the gap. The rows follow the branches shown, so a deep branch left out for width leaves no empty rows; first nodes stand as far apart as the widest row asks | The founder and the newest generation of the branches shown stay in sight, and a marked branch goes first; what a mark means is the application's |
| Bounded width without crossing lines | Children stand centred beneath their parent in their parents' order; `ui::spaced()` in `view/ui/layout.h` then keeps them one column apart within the limit, by the least squared shift | Layout mathematics stands next to `rows()` and `columns()`; pool adjacent violators, linear in the row |

## What and why

Part of SMB-M87/Kinetra-Lab#1206

A run of Evo is to end on Kinetra's end card, with a ladder table and a family tree. The card had figures, a graph with a view, and notes, but no table, and Kinetra had no layout for a tree. Both are mechanisms without a game rule, so they are added here first. The change is additive: an end screen without a table is laid out exactly as before.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`, `src/runtime/**` and `CMakeLists.txt`)

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target <targets>`, the targets of the impact table's `dev` rows *view* and *runtime* | passed, no warnings (GCC) |
| `ctest --preset dev-fast -R '^kinetra_(actions\|behavior\|control\|debug_steer\|episodes\|failure_artifacts\|file_dialog\|label_stack\|launcher\|layer_set\|mesh\|motion\|particles\|presentation\|record\|scene_camera\|settings_view\|sound\|synthetic_input\|ui_explain\|ui_layout\|ui_touch_controls\|ui_tree_rows\|ui_widgets\|view_switch):'` | 1199 passed, 0 failed, with `main` merged in |
| The dev rows of the impact table that name the end card, the tree or `ui/layout.h`, on the last head (`main` at e9b66b01 merged in; the tree's tests now run in the suite `kinetra_ui_layout`) | 1291 passed, 0 failed |
| `cmake --build --preset graphics --target kinetra_engine_runtime_tests kinetra_scene_drawing_tests`, then `ctest --preset graphics -R '^kinetra_(engine\|scene)_graphics:'` | 248 passed, 0 failed (offscreen, llvmpipe) |
| `clang-format --dry-run --Werror` (23.1.5) on the changed `*.h` and `*.cpp` | passed |
| `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on each changed `*.cpp` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 790 run, 0 failed, 1 skipped, in a clone whose remote is spelled `SMB-M87/Kinetra` (see Review notes) |
| `python3 -B tools/check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main` | passed |

Tests per goal:

- **Fits at 360, 390, 412 and 1280 wide and on a phone on its side (844 x 390):** no part overlaps another or leaves the card, and all three buttons keep their full height. On the phone on its side a press on each button is taken.
- **The table before its view:** every height from 700 down to 60 in steps of 3, on a narrow and a wide card. No section or view goes on a higher card: every height from 90 to 1400 in steps of 2, with a series, notes or a second table around the table.
- **Unchanged without a table:** every rectangle of the layout against numbers recorded from `main` before the change, at three sizes. A one-off comparison of 1,526,400 random layouts without a table, before `main` was merged in, gave the same bits as `main`'s code.
- **The tree:** order, centring, marks, a wide generation, more generations than rows, a single node, an empty tree, several first nodes at any limit of columns, a deep branch left out for width, 2000 nodes moved and at another scale, and refused parents.
- **Drawing:** a graphics test reads the accent bar, the cells and the view's fill from the frame.

Not run: the Windows builds and Lab against this branch; CI does both.

## Review notes

- SMB-M87/Kinetra#731 (a press on `?` above the end screen) is untouched: no input code changed.
- In a clone whose remote is spelled `SMB-M87/kinetra`, eight tests of `test_check_docs.py` fail on that spelling. They pass with the usual spelling, so this change does not cause them.

### For the next worker

- After `ui::end_screen()`, call `ui::tree_rows(layout.views[i], nodes)` and draw a line from each place's cell centre to that of `places[*place.above]`. Follow `EndScreenState::opacity()` for the fade.
- A node must come after its parent, as births by rising id do; else `tree_rows` throws `std::invalid_argument`.
- `tree_rows` reads every node at each call: keep the places while the rectangle stays the same.
- `layout.tables[i].table` is the table alone, for its explain card.
- `narrow_width` is compared in screen pixels: multiply it by `frame.scale()`, as Dotio does. With the default, a 600 by 1200 window at density 2 leaves the table's names no room to spare.
- The notes of a card with a hint can disappear at some heights, also on `main`: #757.
- `EndRow` stays one row: at 360 wide its three buttons must fit beside each other, or the caller lays out its own.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoX38qbzNgJAhyBoDD) · [tester](https://claude.ai/code/session_01PNJvEmeRLcwGQpTbeTwZWX) · [reviewer](https://claude.ai/code/session_01PNJvEnWcZcEKeDV2MtQFrg) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: 419.4k tokens written (≈ 645 pages) · 71.4M read · $36.44 at 2026-12 prices, 11:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoX38qbzNgJAhyBoDD","role":"manager","written":419449,"read":71423288,"usd":36.44,"model":"opus","at":"2026-12-22T11:00:54Z"} -->

https://claude.ai/code/session_01PNJvEoX38qbzNgJAhyBoDD

---
_Generated by [Claude Code](https://claude.ai/code)_
