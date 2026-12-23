# feat(simulation): give the cells of a weighted grid that a segment crosses

*Pull request [SMB-M87/Kinetra#866](https://github.com/SMB-M87/Kinetra/pull/866), merged 2026-12-23 from `feat/492-segment-cells`.*

## Problem

i4sim's floor editor draws a wall by dragging and needs every cell under the line between two pointer positions. Lab samples that line and skips a cell where the line only cuts its corner. The engine's `segment_grid` walks a line cell by cell, but only tells where it is blocked.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Place and name | `std::vector<int> WeightedGrid::crossed_cells(Vec2 start, Vec2 end) const`, beside `cell(position)` | The grid's own rule decides which cell holds an end. Only `WeightedGrid` has cells that may differ in width and height, and Lab's `floor_cell` already is `WeightedGrid::cell`. A free function would need a second rule for the same border |
| Result | Cell ids from start to end, each once; cells outside the grid are left out, so the result may be empty | The ids fit `block`, `center` and `blocked` directly |
| Which cells | Those whose inside the segment enters, plus the ones that hold the start and the end by `cell()`, also where the segment only touches them | An end always lies in the result when it lies on the grid |
| Exactly through a corner | One diagonal step. The two cells beside the corner are only touched and are left out | It is the same in both directions and does not favour a side. A wall drawn this way still closes for `path()`, which never cuts the corner of a blocked cell |
| Along a border | The cells toward +x or +y, which own the border by `cell()`. Along the far border of the grid: none | One rule for points and segments |
| Length zero | The cell that holds the point, or none | |
| Neighbours | Consecutive cells always differ by at most one column and one row | Holds outside the grid too: the segment enters and leaves the grid once |
| Rounding | A border lies at `float(index) * cell_size`, as in `clear` and `borders`. The side of a corner is decided by `orient2d`, which is exact | Start and end swapped give exactly the reversed list. `cell()` divides instead, so on inexact cell sizes a border may differ from it by one rounding; the walk still ends in the cell that `cell()` names |
| Work | At most `width + height + 2` steps after the first cell, whatever the length of the segment | Everything beyond a side of the grid counts as one row or column |
| Invalid input | `std::invalid_argument` for an end that is not finite, as in `segment_grid` and `clear` | |
| `segment_grid` | Left alone | It returns a time along the segment, steps in rounded times, treats outside as blocked and stops at a cell beside a corner. Sharing the walk would change its results or add a second mode |

**Why it always ends in the right cell.** `cell()` never decreases along an axis. So the walk knows beforehand how many columns and rows it must go, and the corner test only decides their order. When the last column is reached only rows remain, and the reverse.

`WeightedGrid::cell` now uses the same two small helpers. Its results are unchanged.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each direction, a cut corner, an exact corner, a border, an end on a border, length zero, ends outside, one cell, cells that are not square, ends at the largest float, ends that are not finite | Cases by hand | `kinetra_weighted_navigation_tests` |
| The right cells, no more and no less | 90,000 random draws on half units over three grids, each cell compared with a separate segment-against-rectangle test; exact, without a tolerance. Draws along an axis are skipped and left to the cases by hand | `kinetra_weighted_navigation_tests` |
| Cell sizes and ends that are not exact in `float` | 20,000 random segments, a quarter of them far outside, with a tolerance for touching of 2^-22 of the longest side of the grid | `kinetra_weighted_navigation_tests` |
| Order, neighbours, both ends, start and end swapped | In both random tests | `kinetra_weighted_navigation_tests` |

## What and why

Adds `WeightedGrid::crossed_cells` to the public header `weighted_grid.h`. Nothing in the engine calls it yet: Lab's `FloorDraft::draw_walls_to` changes to it in its own pull request.

Part of SMB-M87/Kinetra-Lab#492

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`; the impact table's row alone gives Targeted). Kinetra has no `verify_impact.py`, so the commands come from the `weighted_grid.h` row of `tools/verify/impact.md`.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --parallel 2 --target <the 14 targets of the weighted_grid.h row>` | Passed, no warnings |
| `ctest --preset dev-fast -j2 -R '<the regex of that row>'` on c58ffa97 | Passed, 453 tests |
| `ctest --preset dev-fast -j2 -R '^kinetra_weighted_navigation:'` on 0c732842, which only changes two expressions in the tests | Passed, 104 tests |
| 12 faults put into the source by hand, one at a time | Each fails at least one test; each of the ten new tests failed at least once |
| `clang-format --dry-run -Werror`; `clang++ -fsyntax-only` with the warnings as errors on both `.cpp` files (on c58ffa97) | Passed |
| `clang-tidy -p build-dev` on both `.cpp` files | No findings on the changed lines; it does find some in older code |
| `check_docs.py`; `check_comments.py --base origin/main`; `check_copies.py --base origin/main`; `python3 -B -m unittest discover -s tools/tests` | Passed |
| One-off program, not in the repository, `g++ -O2`: `cell` against its old formula for 20 million points on and around the borders | No difference |
| The same program: a segment across 1000 x 1000 cells, and across 100,000 x 10 | 0.02 ms and 1 ms per call |
| Lab's step 2 on this engine (0c732842), with its call to the function: i4sim, launcher and menu, dev | Passed, 784 tests, and pressure 21 |
| The tester's 8 tests (a5fe762f) | Passed, no findings |
| CI on a5fe762f: linux, web, lab and both Windows builds | Green |
| The sanitizer and coverage builds | Not run locally |

## Review notes

### For the next worker

- In Lab, the loop in `draw_walls_to` becomes one over `grid_of(recorded()).crossed_cells(grip_->last, position)`, with the same test against `grip_->target`. `samples_per_cell` goes. The first cell is the one the pointer was in.
- It throws for an end that is not finite, where `floor_cell` gives nothing.
- For the writer: the page on weighted grids can say, beside `cell(position)`, which cells a line crosses and what happens at a corner and on a border.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [tester](https://claude.ai/code/session_01PNJvEnpLfWjNFBw4udqgkw) · [reviewer](https://claude.ai/code/session_01PNJvEq1FZAPvjVcUGEsMRW) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 840.6k tokens written (≈ 1293 pages) · 139.9M read · $73.93 at 2026-12 prices, 05:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp3NGTCstn8VVv3f2q","role":"manager","written":840625,"read":139856699,"usd":73.93,"model":"opus","at":"2026-12-23T05:33:30Z"} -->

https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q

---
_Generated by [Claude Code](https://claude.ai/code)_
