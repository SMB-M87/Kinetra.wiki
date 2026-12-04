# feat(simulation): any-angle routes (Theta*) on WeightedGrid and Navigation

*Pull request [SMB-M87/Kinetra#208](https://github.com/SMB-M87/Kinetra/pull/208), merged 2026-12-04 from `feat/theta-star`.*

Step 8 of the [Optimization 5 design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing) (Kinetra-Lab#247, D5): Theta* on `WeightedGrid` and `Navigation`. New API that nothing uses yet; step 9 in Lab adopts it.

## Problem
The labs plan eight-neighbor A*, so routes turn at cell corners and zigzag on diagonals that are not a multiple of 45°. D5 settles Theta* in all three labs, in i4sim with a lane-aware sight test: a leg counts as in sight only when it is clear for the footprint and enters no cell beside a place it does not end at. That rule is Lab's; Kinetra provides the planner, the footprint sight test and a hook for it.

Goals (the design's acceptance for step 8): paths no longer than A*'s and every leg clear on random grids; equal to A* where every leg is a grid move; deterministic. Non-goals: switching any caller, Lazy Theta*, the lane rule itself.

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| API on `WeightedGrid` | `any_angle_path(start, goal, AnyAngleOptions{half_extents, clearance, forbidden})` beside `path()` | New entry point, no switch; `path()` and `search()` unchanged |
| Sight test | `clear(from, to, half_extents + clearance)` and no overlapped cell with `forbidden(cell, from, to)` true | Reuses the grid's exact swept-box test (`touches`, shared with `clear()`); the hook gets the leg, so a rule like "a place it does not end at" can look at `to` |
| What the hook vetoes | Only legs in sight; moves to a neighboring cell stay `path()`'s moves | A route must still be able to pass beside a place by grid moves; with every cell forbidden the result is exactly `path()`'s route |
| Leg cost | A neighbor move as in `path()`; a leg in sight its length in each crossed cell times (1 + weight) | Weights still price a route (design); without weights the cost is the length, bit for bit as A* |
| Ties | A leg in sight wins a tie with the moves it replaces (relative 1e-9) | Otherwise a straight run keeps a waypoint at every cell center |
| `Navigation` | `any_angle_path(start, goal)`: same departure, goal replacement and string pulling as `path()`; legs in sight by `clear()` (swept circle), also straight from `start` | Shares `plan()` with `path()`, whose A* is unchanged bit for bit |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| Never longer than A*, every leg clear, deterministic (WeightedGrid) | 200 random 24×16 grids × point and 2×1.5 footprint × clearance 0 and 1: length ≤ `path()`, every leg `clear` for the footprint, legs past a cell `clear` for the grown footprint, same result twice, most routes strictly shorter | Targeted |
| Equal to A* where every leg is a grid move | 100 random grids, with and without weights, `forbidden` taking every cell: result `==` `path()` | Targeted |
| The hook | 100 random weighted grids with a tenth of the cells forbidden: legs in sight are clear on the grid with those cells blocked; a hand case where the leg ending at the goal may pass the forbidden cell and one where it may not | Targeted |
| Open floor in one leg; invalid input | Hand cases | Targeted |
| Navigation | 60 random scenes of circles and turned boxes: every leg clear, deterministic, same end as `path()`, ≤ 1.01 × `path()` and strictly shorter in more than 5; departure from inside the envelope, occupied and NaN goals as `path()` | Targeted |

## What and why
- `WeightedGrid::any_angle_path` and `AnyAngleOptions`; the expansion of `path()`/`search()` gets a shortcut parameter (A* passes none) and `clear()`'s swept cell loop moves into a private `touches` (refactor commit, no behavior change).
- `Navigation::any_angle_path`; `path()` and it share `plan()`.
- Docs: contract page (navigation.md), module README, test map.

Part of Kinetra-Lab#247 (step 8 of 10); does not close it.

## Verification
- `cmake --build --preset dev --target kinetra_route_follower_tests kinetra_box_route_tests kinetra_polygon_tests kinetra_weighted_navigation_tests kinetra_navigation_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_reservations_tests` (warnings on): clean.
- `ctest --preset dev -R '^kinetra_(box_route|navigation|polygons|reservations|route_follower|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 200/200 passed (the union of the impact table's `weighted_grid.h` and `navigation.h` rows).
- After the refactor commit alone, `kinetra_weighted_navigation`, `kinetra_navigation` and `kinetra_reservations` passed unchanged.
- After merging main (#207): the same targets plus `kinetra_path_smoothing_tests`, `ctest` with `path_smoothing` added to the regex: 211/211 passed.
- `python3 tools/check_docs.py`: all links resolve. clang-format clean on the changed files.
- Public headers changed, so Full: CI's gate on Ubuntu and Windows.
- Failure evidence: the hand case for the hook first failed with 9 and then 5 waypoints where one was expected, which showed the tie rule was missing (a straight run kept every cell center); the Navigation comparison failed at ≤ A* (below).

## Review notes
- **Navigation is not always shorter than `path()`.** `path()` string-pulls its grid route, and Theta*, which picks its corners among grid points, loses that by up to 0.1 % on 2 of 60 random scenes (shorter on 9, equal on the rest). The contract says so and the test bounds it at 1 %; on `WeightedGrid`, where `path()` does not pull, "never longer" holds and is tested.
- **Touching.** A leg in sight follows `clear()`, where touching is permitted: a point footprint may pass exactly through the corner between two diagonal blocked cells on a long leg, as `route_target` shortcuts already may. Grid moves keep A*'s side-cell rule (a shortcut to a neighbor cell is never taken).
- **Cost.** Theta* adds one swept test per relaxation, along the leg from the predecessor; the weighted traversal runs only when a weight is nonzero. Not measured; step 9 measures in the labs.
- The scaling relations of the contract page list `WeightedGrid` and `Navigation` routes; Theta*'s new tolerance is relative, but the scaling suites do not run `any_angle_path` yet.
- Main (with #207, path smoothing) is merged into the branch; the one conflict, the test paragraph of navigation.md, keeps both sides.

https://claude.ai/code/session_01PNJvEoFprBT8ChYP4isgDT

---
_Generated by [Claude Code](https://claude.ai/code)_
