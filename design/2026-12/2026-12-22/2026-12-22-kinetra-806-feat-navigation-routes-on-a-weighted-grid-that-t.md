# feat(navigation): routes on a weighted grid that turn with the grid

*Pull request [SMB-M87/Kinetra#806](https://github.com/SMB-M87/Kinetra/pull/806), merged 2026-12-22 from `feat/lab-380-route-ties`.*

## Problem

`WeightedGrid::path` breaks ties by coordinate. A point on a cell's edge belongs to the cell towards +x or +y, and routes of equal cost follow the cell's index. So a turned grid does not give the turned route: in Kinetra-Lab's i4sim, whose scenarios start their movers on an edge, a turned floor sends a head-on pair past each other on the other side, 200 mm away. The far border shows the same edge: a point at x = 0 is in the grid, a point at x = width is not.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a caller asks for it | A last argument `RouteTies ties = RouteTies::index` on `path` and `clear`, and a field `ties` in `GridRouteOptions` for `route_target`; `RouteTies::travel` is the new rule | Every existing call keeps its result; a route found by travel can also be checked and followed by travel |
| Its own search | `path_by_travel` stands beside the search by index, whose code is the base's again | The ends and the ties need another search; the default is unchanged because its code is |
| An end on an edge or a corner | One search from every open cell that touches the start to every open cell that touches the goal | Turns with the grid, finds every route that the index finds, and none costs more. The last leg is charged for the cell it ends in; a leg along the seam between two cells for the cheaper one |
| Routes of equal cost | The parent further to the right of the line from start to goal, then the one further along it; on one straight line with the start, the start itself | It keeps its value when the grid turns; the cell's index does not |
| What counts as equal | Costs within four roundings (`float`) of the grid's longest side, computed in `double`; the estimate is two of those below the distance | Rounded centers and ends must not decide a tie, and every cell on a shortest route opens before the goal |
| Edges | With `RouteTies::travel`, `clear` accepts a point on the far border or on the edge of a blocked cell, as long as the point touches an open cell and the sweep overlaps nothing | The turned image of a point at x = 0; by index such a point belongs to the cell towards +x or +y |

"Right" is towards +y for travel along +x: the right hand when y points down.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A turned grid gives the turned route | 3,000 random grids, turned by a quarter, a half and three quarters: ends inside cells, on edges, corners and the border, blocked cells beside them, weights, half extents, cells that are not square; 1,800 more with cells of 1.2, 0.1 and 33.3 | unit |
| The rule itself | Named cases (along an edge both ways, a corner whose cells are blocked one by one, a blocked neighbour, the far border); 6,000 routes on open floors of 43 by 24 cells, none passes left | unit |
| Cost stays the lowest | 200 random scenes with ends inside cells, with and without weights; 6,000 with a footprint of 60 and ends on edges in cells of 200: no route by index lost, none longer; 4,000 weighted grids with ends on edges: none dearer; the review's example | unit |
| A route by travel can be followed | `route_target` to the far border and to a blocked cell's edge | unit |
| Extreme cell sizes | 3e19 and 1e-24 | unit |
| The default is unchanged | The existing tests; its search is the base's code | unit, diff |

## What and why

Adds `RouteTies::travel` to `WeightedGrid::path`, `clear` and `route_target`: ties are broken by the direction of travel, so a grid turned by quarter turns gives the turned route exactly. The default stays by index.

Part of SMB-M87/Kinetra-Lab#380: Lab puts i4sim's two `path` calls on this option behind a switch that is off by default.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target <the 14 targets of the rows of weighted_grid.cpp and navigation.cpp>` | passed, no warnings |
| `ctest --preset dev -R '<the rows' regexes>'` on 2f9a59da | 370 of 370 passed, the tester's 5 and seven new ones included |
| Mutations: estimate above the distance; no tolerance; one start cell; `clear` by index; a last leg charged for any touching cell; `clear` without the open cell; no leg from the center of an edge goal's own cell | each fails the new tests that guard it |
| clang-format on the changed files; Clang syntax check with `-Wconversion -Wshadow` | passed |
| `check_docs.py`, `check_copies.py` and `check_comments.py` with `--base origin/integration/engine-small` | passed, 0 stale copies |
| `python3 -m unittest discover -s tools/tests` | not run again since the first head, because no tool changed; on the first head 799 passed |
| The review's measurements again, once, outside the tests | open 43 by 24 and 24 by 43 floors, cells of 200, 1.2 and 33.3: 0 of 71,952 routes pass left; turned grids with cells of 200, 1.2, 0.1, 33.3 and 7.77: 0 of 13,945 differ; footprint 60 with ends on edges: 0 routes only by index, 93 only by travel, 0 of 4,063 longer, 869 shorter; 5,846 routes followed with `route_target`, none stuck |
| Time per route on a 43 by 24 floor with a footprint, once, `-O2` | 28.5 µs by travel, 34.7 µs by index |
| CI | light checks only here; the engine train's full run covers it |

Tried once in Kinetra-Lab, not committed: both `path` calls of i4sim with `RouteTies::travel`, on Lab's `integration/i4sim-fixes`, whose engine commit is older than this branch's base. These figures are from an earlier version of this branch; the Lab step measures them again on 2f9a59da.

| Relation (farthest apart) | Result |
| --- | --- |
| Head-on pairs, quarter and half turn | 0.000 mm, was 200 mm; all checks pass |
| Lane intrusion and lane stop, quarter turn | at most 1.697 mm; all checks pass |
| Lane intrusion and lane stop, half turn | at most 1.185 mm, except lane intrusion under Improved: 463 mm from tick 307, which is SMB-M87/Kinetra-Lab#546 |
| "three quarter turns keep every pressure scenario of square movers" | with the option always on, the same lane intrusion run fails with the same 463 mm; it passes with the default |

## Review notes

- The review of 1346b757 found that the first version let the rounded estimate decide ties, lost routes with a footprint and ends on edges, did not turn with cells such as 1.2, and returned routes that `route_target` could not finish. 90f28055 replaces that search.
- The tolerance is a fixed length that grows with the grid and can add up along a route: about 0.004 mm on a floor of i4sim's size, but 4% of the cost on 100,000 by 2 cells with a weight of 0.04.
- Past a cell with a weight of about 1e18 a normal step no longer raises the cost, so travel finds no route where the index does.
- A route in a narrow place can still miss a goal inside its last cell, as by index: that cell's center does not offer the goal, because a goal that is the rounded center would then get a second waypoint.
- With weights, the tolerance does not grow with the weight: a tie between ends that are not exact in `float`, inside very heavy cells, can still go by rounding.
- After the merge the wiki page *Engine-navigation-grids* needs the option.

### For the next worker

- Opposing movers now keep right by their routes, so i4sim's head-on scenarios form no passing plans with the option on. A test that counts plans needs starts away from an edge.
- i4sim calls `clear` before `path` in `unchecked_clearance_route`: pass `RouteTies::travel` to both, and set `ties` in the options of `route_target`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoPEak4MfEbHdtvxLq) · [tester](https://claude.ai/code/session_01PNJvEoBFmMdJYqrUaVnozt) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
