# feat(simulation): label a grid's open cells by connected area

*Pull request [SMB-M87/Kinetra#929](https://github.com/SMB-M87/Kinetra/pull/929), merged 2026-12-23 from `feat/1642-grid-areas`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Name and place | `GridAreas` in `simulation/grid_areas.h`, beside `WeightedGrid` | Kinetra has no such query: `graph.h` finds strongly connected components of a directed graph, and `DistanceField::reachable` answers for given goals only |
| What joins two cells | A shared side between open cells, never a corner | `path` and `clear` do not let a body with a size through a corner between blocked cells |
| Numbers | `0` to `count() - 1`, rising with each area's lowest cell; `-1` for a blocked cell or a point off the grid | The same grid always gives the same numbers, and a caller can index its groups with them |
| The area of a position | The area of the cell that `WeightedGrid::cell` names, also on an edge or a corner | Needs no special case: a body with a size that stands on the edge of a blocked cell is already refused by `clear`, and open cells that share an edge or an all-open corner have the same area |
| How small a body may be | The contract holds when each half extent is above 4 × `float` epsilon × the floor's length on that axis (0.00005 on a floor of 100) | Below that, rounding can lose the body's size and `clear` itself lets it through a corner. A label cannot repair that without joining areas over corners |
| Own snapshot | None: the object is a copy of the answer, so build it again when blocked cells change | One pass over the cells: 0.2 ms for 100x100, 24 ms for the largest grid of a million cells (one `-O2` run on a shared machine) |

## What and why

`GridAreas` labels the open cells of a `WeightedGrid` by connected area, so a caller can tell in constant time that a body can never get from one place to another, instead of flooding the grid for every pair.

The contract: when two positions have different areas, or one has none (`-1`), `WeightedGrid::path` is empty and `clear` is false for a body of the size above, under both `RouteTies`. The same area promises nothing: an opening may be too narrow. A position that is not finite has no area; `clear` still throws for it, as before.

Part of SMB-M87/Kinetra-Lab#1642

## Verification

Risk level: Full (verify skill step 2: a public header under `include/kinetra/**` and `CMakeLists.txt`; the impact table's rows *public headers* and *build* say the same).

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_grid_areas_tests kinetra_weighted_navigation_tests` | passed, no warnings |
| `ctest --preset dev-fast -R '^kinetra_(grid_areas\|weighted_navigation):'` | 134 of 134 passed, 22 of them new |
| The new suite with AddressSanitizer and UndefinedBehaviorSanitizer (GCC, `-O1`) | passed |
| Clang syntax check of both new `.cpp` files with the warnings of the worker pitfalls as errors | passed |
| `clang-format --dry-run --Werror` on the three new files | passed |
| `python3 -B -m unittest discover -s tools/tests` | 808 run, 1 skipped, passed in a clone whose `origin` is spelled `SMB-M87/Kinetra`. In my checkout, whose `origin` is spelled `SMB-M87/kinetra`, 8 `test_check_docs` cases fail on that spelling; they fail there without this change too |
| `python3 -B tools/check_docs.py` | passed; it skipped the wiki checks, because this checkout has no `origin/wiki` |
| `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py --base origin/main` | passed |

- The random tests draw positions on edges and corners, one `float` step beside them, in cell centers and off the floor, with bodies from the smallest allowed size to 0.6 of a cell.
- Five deliberate faults in the flood and the lookup (wrapping over the left or right side, no step up, a diagonal step, no right border) each made at least one more test fail.
- A separate search over 6.6 million pairs without a shared area, with half extents as a multiple of epsilon × the floor's length: `clear` was wrongly true for 24 pairs at 1 ×, and for none at 1.5, 2 and 4 ×. The bound of 4 follows from adding up the roundings in `touches` and `cell`, which gives 3.25.

## Review notes

- Below the size limit, `path` with `RouteTies::index` still keeps the contract, even for a point, because its steps check the cells themselves. `clear`, and `path` with `RouteTies::travel` from a wall's edge, do not. Both sides are tested.
- `GridAreas::area(Vec2)` repeats the lookup of `WeightedGrid::cell`, as `DistanceField` does, so it needs no reference to the grid. A test compares the two on random positions, edges included.
- The impact table lists the new suite in the rows of `random.h`, `distance_field.h` and `weighted_grid.h`, which it exercises.

### For the next worker

- In Lab, keep a `GridAreas` member in `FloorPlan` (it can be made empty) and assign `GridAreas(grid_)` after the last `block_area` call and again in `FloorPlan::restore_state`.
- Group goals and movers by `area(position)` in vectors of `count()` lists. Check for `-1` before indexing: such a mover or goal has no route at all.
- Lab's movers are far above the size limit. A query with half extents of zero is not covered by the contract for `clear`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpZVVnebXe3Xji6xBJ) · [tester](https://claude.ai/code/session_01PNJvEnCC35AWh7inGCYQtB) · [orchestrator](https://claude.ai/code/session_01PNJvEoeWMLKER6iKSxocsH)

Effort: 141.2k tokens written (≈ 217 pages) · 19.9M read · $10.02 at 2026-12 prices, 20:41 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpZVVnebXe3Xji6xBJ","role":"manager","written":141244,"read":19882659,"usd":10.02,"model":"opus","at":"2026-12-23T20:41:28Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
