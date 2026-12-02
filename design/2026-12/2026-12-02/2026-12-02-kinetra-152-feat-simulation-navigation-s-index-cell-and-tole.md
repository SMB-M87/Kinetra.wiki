# feat(simulation): Navigation's index cell and tolerances from its resolution

*Pull request [SMB-M87/Kinetra#152](https://github.com/SMB-M87/Kinetra/pull/152), merged 2026-12-02 from `feat/navigation-index-cell`.*

## Problem

`Navigation` kept its obstacles in a `SpatialGrid` with a fixed cell of four world units (`navigation.h`: `kinetra::SpatialGrid index{4};`). `SpatialGrid` rejects a box or query that spans more than 100,000 of its cells, so in a scene measured in millimeters a single sweep across a modest floor, or one obstacle box, throws `std::invalid_argument` ("Spatial bounds exceed grid limits"). Kinetra-Lab's i4sim works around it: `recover_route` (`labs/i4sim/src/simulation/routing.cpp:110`) divides every obstacle, the area, the start and the goal by a quarter of the smaller cell dimension, plans with `Navigation(1, radius / scale)`, and multiplies the route back, "to stay within Navigation's spatial query budget" ([Lab #241](https://github.com/SMB-M87/Kinetra-Lab/issues/241), step 3 of i4sim's split; [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)).

The index cell was not the only length in world units. Inside `path()`, a start within the clearance envelope departs 2 world units, A* skips a stale entry by a margin of 0.0001, and `clear_body` treats a sweep as parallel to a box edge below a cross product of 0.000001. Planned directly in millimeters, i4sim would depart 2 mm instead of the half cell it departs now in quarter cells.

**Goals.** `Navigation` plans a scene in any unit the same way: with the resolution and radius scaled alike, the same route in those units, translated or not. No query of `path()` within the rebuilt area exceeds the index's limits, also for the settings that widen it most. Every existing result stays bit for bit at the default resolution of one world unit, which Demo uses, and at the resolution of one that i4sim's workaround uses.

**Non-goals.** `route_target`'s lookahead of two world units (only Demo uses it, at resolution 1). i4sim's adoption, which is Lab's ([Lab's adoption](#labs-adoption)).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the index cell comes from | Four grid steps (`4 × resolution`), larger only when a sweep across the rebuilt area, grown by the radius on both sides, would span more than 300 cells along an axis | The issue asks for the cell from the resolution; at resolution 1 it is the old 4. The review checklist asks to size a spatial grid's cells from the widest query that runs on it: a single row of 262,143 grid points or a radius of 700 grid steps exceeds 100,000 cells at four steps. (300 + 4)² = 92,416 keeps a margin under `SpatialGrid`'s documented 100,000 |
| The other world-unit values in `path()` | In grid steps: departure 2 steps, stale-score margin 0.0001 steps, parallel threshold 0.000001 squared steps | Without them a scene in millimeters departs 2 mm and i4sim could not drop its scaling without changing its routes. At resolution 1 each is the same float (`2 × 1`, `0.0001f × 1`, `0.000001f × 1 × 1`) |
| A parameter instead of a derived cell | Not added | The cell changes only how fast a query runs: `SpatialGrid::query` returns exactly the boxes that overlap the area, sorted, at every cell size, so no caller has a reason to choose it |
| When the index is rebuilt | In `rebuild()`, into a new `SpatialGrid` before any member changes, then moved in | Its cell depends on the area. It also fixes a gap in the documented contract: a body the index rejected used to throw after the area, size and geometry were already replaced |

**Why no result changes at resolution 1.** The cell size affects only which cells a query visits; `query` tests each candidate box against the area and returns the sorted unique ids, so `clear()` and `can_depart()` see the same boxes in the same order. The three tolerances are multiplied by `1.0f`. Demo's areas (the active view plus 24 units, at most 262,144 grid points) are far below 1,200 units on their larger side, where the area rule would start to grow the cell, and i4sim's quarter-cell areas are about 100 by 60.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The same route at another scale and translated: A* around a box, an occupied goal beyond it, a start inside the envelope | `navigation_tests.cpp` "a route around a box is the same at every scale and away from the origin", frames ×1 at the origin, ×1024 at (-8192, 4096) and ×1/64 at (3, -2); fails before the change (the ×1024 rebuild throws) | Targeted |
| The departure from inside the envelope is two grid steps at every scale | "a start inside the envelope departs two grid steps at every scale"; fails before (2 instead of 1 at resolution 0.5) | Targeted |
| An index that keeps cells (more than 32 bodies) | "a route through a gap in a wall of many posts is the same at every scale" | Targeted |
| The widest queries: one row of 262,143 points, a radius of 700 grid steps | "a sweep along a long, narrow area fits the obstacle index", "a sweep with a clearance of many grid steps fits the obstacle index"; both throw before | Targeted |
| A body the index rejects keeps the previous snapshot | "a rebuild with a body the obstacle index rejects throws and keeps the previous snapshot"; fails before | Targeted |
| No recorded result changes in Lab with the pointer on this branch | Lab's full ctest (Demo characterizations, Dotio fingerprints, i4sim goldens and pressure lines), i4sim's `--events` sweep against `standard.recording.csv`, captures before and after | Lab, local |
| Every platform | Pull request CI: Ubuntu, Windows GCC and Clang | Full |

## What and why

`Navigation` now measures every length inside the planner in grid steps: the obstacle index has a cell of four steps (more where the widest sweep would span too many cells), a start inside the envelope departs two steps, and the two tolerances of `path()` scale with the step. A scene in millimeters plans like one in meters, so i4sim can plan its recovery routes in millimeters and drop its quarter-cell scaling. At the default resolution every value is the one it was. The index is now rebuilt before the snapshot changes, so a rejected body keeps the previous snapshot, as the contract says.

Closes #122: the last of the engine additions it lists; the others merged earlier (`RouteFollower`, stable handles, sleeping bodies, rotated obstacles in reciprocal avoidance, `reciprocal_steer`, `ContactTracker`).

## Verification

**Kinetra, locally** (`dev` preset, GCC, warnings on):

- `cmake --build --preset dev`: no warnings. `ctest --preset dev -j8`: 717 of 717 passed.
- The new cases failed on the code before the change, each for the reason it targets: the ×1024 frame threw "Spatial bounds exceed grid limits" in `rebuild`; the departure was 2 instead of 1 at resolution 0.5; the long row and the radius of 700 steps threw from `SpatialGrid`; after a rejected rebuild `path()` returned another route (the new size with the old caches).
- `clang-format --dry-run --Werror` on the changed sources; `python3 tools/check_docs.py`: all links resolve.

**Kinetra-Lab main (`7b576d8`) with `external/Kinetra` on this branch**, `release` preset, built locally, no Lab file changed:

| Check | Pointer on `1b68782` (main) | Pointer on `f5fa47e` (this branch) |
| --- | --- | --- |
| `ctest --preset release -j8`: Demo characterizations, Dotio fingerprints, i4sim goldens, pressure lines, soak cases | recorded values | 580 of 580 passed |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output DIR --events --recorded labs/i4sim/sweeps/standard.recording.csv` (400 runs) | recorded | "Every run equals the recording" |
| `kinetra_capture` for every Demo, i4sim and shared-UI scene (34 scenes, 4,756 PNG files), SHA-256 of each file | 4,756 files | 4,756 files, every one identical |

The first commit alone (`88e3e59`) gave the same: 580 passed, the sweep equal to the recording. **No recorded result changes with the pointer update.**

**CI** on `f5fa47e`: `changes`, `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `checks` passed.

## Lab's adoption

This pull request changes no Lab result by itself (see *Verification*). i4sim's adoption is a **replacement with a new recording**, in Kinetra-Lab after the pointer moves:

1. In `labs/i4sim/src/simulation/routing.cpp`, `recover_route` plans in millimeters and drops its scaling:

   ```cpp
   const float radius = std::max(m.body.half_extents.x, m.body.half_extents.y) + 3;
   // Plan in millimeters at a quarter of the smaller cell dimension.
   Navigation navigation(std::min(floor.cell_size().x, floor.cell_size().y) / 4, radius);
   navigation.rebuild({{0, 0}, floor.dimension()}, obstacles);
   auto route = navigation.path(m.body.position, m.destination);
   ```

   The grid is the same (a quarter cell per step), the departure is still half a cell, the index cell a cell.
2. `docs/factory-simulation-architecture.md:264` ("converts millimeter geometry into units of one planner resolution ... within the planner's spatial query budget") says that recovery plans in millimeters at a quarter of the smaller cell dimension.
3. Record anew what changes, below, and look again at the relief golden's scenario.

**What a trial adoption changes** (the diff of step 1 on Lab main `7b576d8` with the pointer on `f5fa47e`, release build, not pushed). The routes are the same up to the float rounding of planning in millimeters instead of quarter cells; a mover that recovers then drives a slightly different route, and the factory diverges from there. Only the profile with route recovery changes:

| Check | Before (recorded) | After the trial adoption |
| --- | --- | --- |
| i4sim tests (`ctest -R i4sim`, 272) | 272 passed | 270 passed, 2 failed |
| Golden "the coordinated factory reproduces its recorded summary" | `distance_mm=25235.108 trajectory=c4f4f3985adc7a04` | `distance_mm=25234.484 trajectory=f7f9510f81d3ef90` (ticks, completed 5, collisions 0, interactions 35 equal) |
| Golden "a factory under the relief policies reproduces its recorded summary" | at least one `make_way_started` event | none: `REQUIRE(count(events, EventKind::make_way_started) >= 1)` fails, so the scenario no longer exercises making way and needs another seed or layout, not only a new summary |
| Sweep, 7 of 8 profiles (350 runs) | recorded | equal |
| Sweep, `reciprocal-relief` | 50 runs recorded | 48 of 50 runs differ, 267 values in all (1680x960+ 9, 3840x2400 10, 4320x2400 10, 8640x4800 10, test-environment 9) |
| `reciprocal-relief` products, mean (min-max) | 50.9 (15-114) | 51.1 (15-114) |
| `reciprocal-relief` safety stops / stop seconds | 1439 / 7.8 | 1526 / 8.2 |
| `reciprocal-relief` stuck movers | 1 | 5 |
| Contacts, every profile | 0 (4154 with no SAFETY STOP) | the same |
| i4sim captures (12 scenes) | recorded | identical |

The adoption therefore needs the user's approval of a new recording (`standard.recording.csv` and the coordinated factory's summary) and a new relief scenario. Until then, i4sim can keep its scaling: it plans with `Navigation(1, radius / scale)`, which this change leaves bit for bit as it was.

## Review notes

- **A second rule for the cell.** The issue asks for the cell from the resolution; the review checklist's "size a spatial grid's cells from the widest query that runs on it" showed that four steps alone still throw for a single row of 262,143 points or a radius of 700 steps. The cell now also covers that query, which costs one `SpatialGrid` construction per rebuild (the old index reused its range buffer); a rebuild does a clearance test per grid point and per link, which dominates.
- **A fixed bug.** `rebuild` rebuilt the index after replacing the area, the size and the geometry, so a body the index rejected left `path()` indexing the old caches with the new size. The new test shows it.
- **Kinetra's own tests at resolution 0.5.** Their departure is now one world unit instead of two, and every existing case passes unchanged, among them `route_follower_tests` (frames ×1 and ×64, resolution 0.5), tick for tick.
- **Left in world units:** `route_target`'s lookahead of two world units, which the contract states and only Demo uses (resolution 1). A `clear()` far beyond the rebuilt area can still exceed the index; the header says so.
- **Merge order:** this pull request alone; the `lab-pointer` workflow then moves Lab's pointer, a pointer-only change with every result unchanged. i4sim's adoption follows separately, after the user approves its new recording.

https://claude.ai/code/session_01PNJvEnUkCYDfG7NB5WFTWS

---
_Generated by [Claude Code](https://claude.ai/code)_
