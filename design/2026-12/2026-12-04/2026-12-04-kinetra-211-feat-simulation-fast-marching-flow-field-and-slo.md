# feat(simulation): fast marching flow field and slot velocity tracking

*Pull request [SMB-M87/Kinetra#211](https://github.com/SMB-M87/Kinetra/pull/211), merged 2026-12-04 from `feat/fast-marching`.*

Optimization 5, step 10 of the [paths design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#plan-in-pull-requests) (SMB-M87/Kinetra-Lab#247). New API that nothing uses yet; no switch. Independent of step 3 (#209).

## What and why

- **`DistanceField`** (`distance_field.h`): fast marching on a `WeightedGrid` from one goal ([D7](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#d7-flow-fields)). It solves the eikonal equation |∇T| = 1 + weight on the cell centers, first-order upwind over the four side neighbors, cells settled in order of time with ties by the lower id, in double. Along a row or column of equal weights T is `path()`'s route cost exactly; elsewhere it follows the straight line where the eight-neighbor route zigzags. A footprint (half extents) limits the cells and moves as in `path()`. The field is a snapshot of the grid.
- **`direction(position)`**: the descent −∇T as a flow field. It blends the per-cell upwind descents bilinearly over the four nearest centers that the position's cell joins, and points straight at the goal inside the goal's cell. Two rules keep it safe. First, a component towards a cell the position's cell does not join is dropped; where that happens, or the blend cancels out, the cell's own descent decides. Second, a cell's descent points diagonally only at a lower corner cell it joins. Without the first rule the blend cut wall corners into blocked cells. Without the second, two cells on a ridge pointed at each other and a descent circled.
- **`track_slot`** (`slot_tracking.h`): slot velocity tracking ([D8](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing#d8-fleets-slots)). The result is the slot's velocity plus a gain times the offset, capped at the top speed. Assigning agents to slots stays the caller's job, with `min_cost_assignment` (#204).
- **Where `track_slot` lives:** the design names `steering.h`. Another session is working in `steering.cpp`, so the function is in its own small `slot_tracking.h`/`.cpp`. It can move there later if that is wanted.

Docs: rows and a *Flow fields and slot tracking* section in `src/simulation/README.md`, a contract section in `docs/engine/navigation.md`, the test map and two impact rows. The `weighted_grid.h` row also runs `kinetra_distance_field`.

## Verification

Level: Full (new public headers and CMake). Run locally on Ubuntu, `dev` preset:

- `cmake --build --preset dev --target kinetra_distance_field_tests kinetra_slot_tracking_tests kinetra_weighted_navigation_tests`: builds with no warnings (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion`).
- `ctest --preset dev -R '^kinetra_(distance_field|slot_tracking):'`: 16/16 passed.
- `python3 tools/check_docs.py`: all links resolve. `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py`: OK.
- A wider sweep, run outside the repository: the same test file at 400 to 600 seeds with 0 to 30 % blocked cells passed every check. The largest mean difference from Dijkstra on equal weights was 3.9 %; the test's bound is 5 %.
- Failure evidence for the descent test. Before the keep-out rule: 1571 failed assertions, blends cutting into a blocked corner cell. Before the ridge rule: 2, a descent going back and forth between two cells on a ridge. After both: 0.
- CI's gate on Ubuntu and Windows: pending on this head.

Acceptance from step 10:

| Goal | Check |
| --- | --- |
| Travel times equal Dijkstra's along the axes | Square and 0.5 × 2 cells with equal weights: every cell on the row and column through the goal equals eight-neighbor Dijkstra bit for bit |
| Within the first-order error of Dijkstra's | Point source on 101 × 101: T − r is between 0 and 0.5 (1 + ln(1 + r)) (largest 1.31), and within the octile factor of Dijkstra. 40 random grids (25 % blocked, weighted and unweighted, rectangular cells): the same reachable cells; T ≤ the side-move route; T ≥ D₈ / 1.0825 − one cell; mean relative difference < 5 % with equal weights |
| Descent reaches the goal | 20 random grids, goal off-center: from every reachable cell center and an off-center point in it, steps of 0.1 cell reach the goal without entering a blocked cell |
| Slot tracking converges | A slot on a circle (2 u/s, cap 3 u/s): within 0.01 after 20 s. A slot of steady velocity: the offset decays as exp(−gain t). A slot that stops: reached. The cap holds |
| Deterministic | Two fields from the same grid and goal: times and directions equal bit for bit; `track_slot` bit for bit |

## Review notes

- Weighted grids are compared with brackets, not a tolerance. An eight-neighbor diagonal move skips the weights of its side cells, where the eikonal equation does not, so the two models differ by more than discretization there. The tolerance check is used only with equal weights.
- The upper relative bound against D₈ around dense obstacles is not a fixed number of cells: the four-point stencil is forced along the axes in narrow passages. That is why the test bounds T by the side-move route, which is exact, instead.
- Only `CMakeLists.txt`, `tests/README.md`, `src/simulation/README.md` and `tools/verify/impact.md` overlap with #209. A conflict there keeps both sides.
- Merge order: none required. Lab's step 11 (flow fields in Demo) and step 12 (Fleet's slots) build on this.

---
_Generated by [Claude Code](https://claude.ai/code)_
