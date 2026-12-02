# feat(simulation): routes of a box among boxes from i4sim: route_around_boxes, shortest_clear_path, fitting_point

*Pull request [SMB-M87/Kinetra#143](https://github.com/SMB-M87/Kinetra/pull/143), merged 2026-12-02 from `feat/i4sim-mechanisms-3`.*

## What and why

The third slice of i4sim's rule-free mechanisms in Kinetra: routes of an axis-aligned box on a `WeightedGrid` among other boxes, made general, with i4sim's tuning values as options. Refs #123. Refs SMB-M87/Kinetra-Lab#241 (step 3 of i4sim's lane). Kinetra only and additive; Lab adopts it in a follow-up.

A new header, [`kinetra/simulation/box_route.h`](https://github.com/SMB-M87/Kinetra/blob/feat/i4sim-mechanisms-3/include/kinetra/simulation/box_route.h), with `src/simulation/box_route.cpp`, and one accessor on `WeightedGrid`:

| In Kinetra | From i4sim | What it returns |
| --- | --- | --- |
| `route_around_boxes(grid, start, route, obstacles, options)`, `BoxRouteOptions` | `refine_route` (`labs/i4sim/src/simulation/routing.cpp`) | The route as it is when each leg is clear of the grid and of every box grown by the clearance; otherwise the shortest clear path through the waypoints and the clear corners of the boxes near the route, or none. The clearance (2 mm), the corner margin (3 mm) and the node limit (256) are options |
| `shortest_clear_path(nodes, clear)` | `shortest_clear_path` (same file) | Dijkstra over the dense graph of the nodes, from the first to the second, along edges the caller's test accepts |
| `fitting_point(grid, target, half_extents)` | `fitting_goal` (`labs/i4sim/src/simulation/simulation.cpp`) | The point of the target's cell nearest to it where the box stands clear, or none |
| `WeightedGrid::cell_size()` | `FloorPlan::cell_size()` and `Blueprint::cell_size`, passed beside the grid | The cell size the grid was built with, with its bits |

Nothing existing changes behavior: `WeightedGrid` gains one accessor, `Kinetra::Simulation` one source file.

## Problem

i4sim plans its movers' routes on Kinetra's `WeightedGrid`, which knows the walls but not the movers that stand on it. Two hand-written mechanisms without a game rule close that gap in Lab:

- `refine_route` with its `shortest_clear_path` (`labs/i4sim/src/simulation/routing.cpp:13-98` on Lab `main` at `0659c80`): when a grid route runs into a stationary mover, a visibility graph of the route's waypoints and the corners of the movers near it, searched by Dijkstra. Its clearance (`clearance`, 2 mm), corner margin (`Vec2{3, 3}`) and node cap (`256`) are literals or i4sim constants; it reads the cell size from the floor plan.
- `fitting_goal` (`simulation.cpp:21-45`): the point of a cell nearest to a manual goal where the mover fits, used by `send_manual`. It takes the cell size beside the grid.

They are engine topics (navigation on the engine's own grid), so by the [engine-or-application rule](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application) they belong in Kinetra, made general first, with i4sim's values as arguments. This is the engine half of step 3 of i4sim's lane ([decisions](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)); slices 1 (#140, the broad phase) and 2 (#142, box moves) have merged.

Goals:

- The two mechanisms exist in Kinetra under general names, with `///` contracts, each returning the bits i4sim's own code returns.
- No unit-bound value in them: the clearance, the corner margin and the node limit are options; the cell size is the grid's.
- Engine tests of each branch of the contracts, edges and invalid input, under translation and at another scale.
- Additive: Lab keeps building at this pointer; Lab adopts in a follow-up with every golden line and the standard sweep unchanged.

Non-goals: the other mechanisms of step 3 (*Remaining slices*), any change in Lab, and i4sim's policy around the refinement: which movers count as obstacles (stationary, held or without progress), when a route is refined (`require_departure`, the own parking place, no progress), what an empty refinement means (the plain grid route, or no departure), and `recover_route`'s `Navigation` detour.

## Decisions

No open load-bearing decision: the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions) settled that these move "generic with parameters, tested translated and at another scale". The choices below are the author's, inside that decision.

| Decision | Choice | Why |
| --- | --- | --- |
| Where they live | A new header `kinetra/simulation/box_route.h`, with `box_route.cpp`, in `Kinetra::Simulation` | The refinement needs `WeightedGrid` and `swept_box_overlaps` (`physics.h`); `weighted_grid.h` includes only `math.h` and stands alone, so it stays that way. One concept, routes of a box among boxes, in one place, as the broad phase in #140. No new target |
| Names | `route_around_boxes`, `BoxRouteOptions`, `shortest_clear_path`, `fitting_point` | `box` says the footprint and the obstacles are axis-aligned boxes, as in `swept_box_overlaps`; "refine" said what i4sim does with a grid route, "around boxes" says what the result goes around. `fitting_point`, not goal: the engine has no goals. No mover, parking or floor in the engine |
| i4sim's values | `BoxRouteOptions{half_extents, clearance, corner_margin, max_nodes}`, in world units; `max_nodes` defaults to 256, the others to zero | The clearance and the margin depend on the caller's unit, so they have no default but zero. The node limit bounds the cost of an O(n²) search and has no unit; 256 is a sane default for another caller. Lab passes all four explicitly |
| The cell size | `WeightedGrid::cell_size()`, a new accessor, read by `route_around_boxes` (its "near" test) and `fitting_point` | i4sim passed the blueprint's cell size beside the grid that was built from it, which a caller can pass wrong. The grid holds it with the same bits |
| `fitting_point`'s cell | The cell of `target`, which it computes | i4sim passed `grid.cell(target)` beside the target. Outside the grid, nonfinite or blocked gives none, where i4sim's `grid.center(-1)` would throw; i4sim checks the cell first and never reaches that |
| `shortest_clear_path` public | Yes, with a `std::function` test; `route_around_boxes` calls the same template with its own lambda | A caller with obstacles of another kind (circles, a `CollisionGrid`) can use the search alone. The template keeps a `std::function` out of the refinement's inner loop |
| The node limit's place | Checked after each near obstacle's corners are added, as in i4sim; the waypoints alone are not counted | A check before the first obstacle would return none for a long obstructed route without near obstacles, which i4sim searches. The contract says so, and that the search costs n² |
| Obstacles | `std::span<const Body *const>`, of which the position and half extents are read and nothing is validated | i4sim's callers hold pointers into the fleet; a span of bodies would copy each mover per call. As `swept_box_overlaps`, the function each obstacle goes through, it does not validate them |
| Validation | `std::invalid_argument` for a nonfinite start, waypoint or node, and for nonfinite or negative half extents, clearance or margin, before any work | Kinetra's rule for public entry points. A nonfinite waypoint after an obstructed leg would otherwise reach the graph unchecked. i4sim's values never throw, so no result changes |

```mermaid
flowchart TD
    R["route_around_boxes(grid, start, route, obstacles, options)"] --> C{"each leg from start clear of<br/>the grid and of every box grown by clearance?"}
    C -- yes --> K["the route as it is"]
    C -- no --> N["nodes: start, last waypoint, every waypoint,<br/>and the clear corners of each box near the route"]
    N --> L{"more than max_nodes?"}
    L -- yes --> E["no route"]
    L -- no --> D["shortest_clear_path(nodes, the same edge test)"]
    D --> P["the shortest clear path, or no route"]
```

*Takeaway:* a route that is clear comes back with its bits, so a caller can ask about every route and pays for the search only where a box stands in the way.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `fitting_point` returns the target where the box fits, with its bits | `kinetra_box_route`, constructed cases | Full |
| A box in the way of one side moves along one axis; of two, along both; the target's x is kept on a tie | Constructed cases with dyadic values, so the tie stays one in the second frame | Full |
| A box wider than the cell is centered on that axis, and fits nowhere with both neighbors blocked | Constructed case | Full |
| None outside the grid, in a blocked cell, for a nonfinite target; invalid half extents throw | Constructed cases | Full |
| `shortest_clear_path` is the shortest path along accepted edges; the first of two equal ways is kept; no path; fewer than two nodes; nonfinite nodes throw; no edge asked into the start or again once nothing shorter exists | Constructed cases; 200 seeded scenes against Floyd-Warshall in double | Full |
| `route_around_boxes` returns a clear route with its bits, also an empty one | A box beside the route at exactly the clearance (touching is clear) | Full |
| A route through a box goes around through the corners of the shorter side, the corners at `half + other + margin` | Constructed case, the expected corners exact in both frames | Full |
| A box closer than the clearance is gone around; without clearance the route stays | Constructed case | Full |
| Corners the grid blocks are left out; none left gives none | Walls under and over the box | Full |
| A route the grid blocks is shortened through its own waypoints | Constructed case without obstacles | Full |
| Only a near box adds corners; corners above `max_nodes` give none, at the limit a route | A box just inside and just outside its reach; limits 6, 7 and 9 | Full |
| Invalid start, waypoint (after an obstructed leg too) and options throw; zero options are valid | Each option nonfinite and negative on each axis | Full |
| Every edge of a refined route is clear and it ends at the goal | 150 seeded scenes of grid routes among boxes per frame | Full |
| Each case fails when its rule is left out | A mutation per branch of the three contracts | Full |
| Translation and another scale | Every scene in a frame of one cell per unit at the grid's corner and one of 250 units per cell moved by (5, 3) cells | Full |
| `WeightedGrid::cell_size()` keeps the constructor's bits | `kinetra_weighted_navigation` | Full |
| The functions return i4sim's bits | A copy of i4sim's `refine_route` and `fitting_goal` against them over seeded scenes of i4sim's sizes | Reported under *Verification* |
| An outside project can use the header | `tests/consumer/main.cpp` | Full (CI) |
| Lab's adoption changes no result | A trial adoption on Lab `main`, local only and not pushed: goldens, pressure lines, i4sim's suites and the standard sweep with `--events` against its recording | Reported under *Verification* |

## Verification

Local, Ubuntu 24.04, GCC 13, at `24a82a2` (the head), unless noted:

| Command | Result | Note |
| --- | --- | --- |
| `cmake --preset dev && cmake --build --preset dev` | passed | No warning under `KINETRA_WARNINGS` |
| `ctest --preset dev` | passed | 651 of 651 cases; `kinetra_box_route` 19 cases, 2,458 assertions |
| `xvfb-run -a cmake --workflow --preset ci` | passed | Release, `KINETRA_WARNINGS_AS_ERRORS`, offscreen graphics cases: 679 of 679 |
| clang 18 with libc++, Release, `KINETRA_WARNINGS` and `KINETRA_WARNINGS_AS_ERRORS`, headless | passed | 591 of 591; a stand-in for CI's MSYS2 CLANG64 job |
| `clang-format --dry-run --Werror` (23.1.5, CI's pinned version) on every changed `.h` and `.cpp` | passed | |
| `python3 tools/check_docs.py` | passed | All links resolve in 40 Markdown files |
| `python3 tools/check_test_input.py` | passed | |
| `python3 tools/check_copies.py --term 'weighted_grid.h' --term 'WeightedGrid' --term 'Clearance envelope'` | passed | Every hit read: each is the existing text or this change's; the root README's module table names a selection of headers and stays as it is. Without terms: nothing removed is still named | |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, `./consumer` | passed | Exit 0, with the new route check |
| i4sim's `refine_route` and `fitting_goal`, copied from Lab `main` at `0659c80`, against `route_around_boxes` (with `{half, {2, 2}, {3, 3}, 256}`) and `fitting_point`, 20,000 seeded floors (cells of 50 to 400 mm, up to 15% blocked, up to 30 movers of 50 to 350 mm half size) | 0 differ | 87,699 grid routes, 63,942 of them obstructed (13,440 refined, 50,502 without a route); 346,645 fitting points, 23,354 of them moved. Compared with `memcmp`, built with `-O2` against this branch's library |
| Pull request CI | pending | |

**The new cases detect a failure.** 25 mutations of `box_route.cpp`, one per branch of the three contracts, each built and run against `kinetra_box_route`:

| Mutation | Failing case |
| --- | --- |
| `fitting_point`: always the cell's center; the tie to the later point (`<=`); no check of the half extents | *… moves along the one axis …*, *… takes the target's x before its y on a tie*, *… rejects nonfinite or negative half extents* |
| `shortest_clear_path`: a later path of equal length wins (`<=`); the edge test asked before the improvement; no finite check | *… keeps the path found first of two of equal length* (added after this mutation passed the first run), *… asks only about edges that would improve …*, *… rejects nonfinite nodes* |
| `route_around_boxes`: always searching; no clearance; no corner margin; "near" without the cell's reach; no node limit; the limit at `>=`; corners not tested for clearance; the waypoints left out of the nodes; only the last leg deciding whether the route is obstructed | *… returned as it is*, *… closer than the clearance …*, *… on the side where the grid leaves room*, *only a box near the route adds corners …*, *… shortened through its own waypoints*, and the seeded run |
| No check of the points, of all options, of the clearance, of the margin, or of a negative y | *a route around boxes rejects nonfinite points and invalid options* |

Four mutations pass every case, and none can change a result: the wider-than-the-cell test at `>=` (a box exactly as wide as the cell clamps to the center either way); edges into the start and no `visited` test (the start and every settled node have their final cost, so no edge improves on it); and leaving out the check that a clamped point is in the target's cell, a guard kept from i4sim against a clamp that rounds onto the next cell's edge, which no case of the comparison above reached.

**Lab's adoption changes no result (trial, local, not pushed).** On Lab `main` at `0659c80`, Release, headless (`KINETRA_LAB_BUILD_RUNTIME=OFF`), `-DKINETRA_SOURCE_DIR=<this branch at 47819f9>` (the later commits add tests and docs only), with the adoption below (18 lines in, 111 out):

| Check | Result |
| --- | --- |
| `kinetra_i4sim_golden_tests` | 12 of 12 |
| `kinetra_i4sim_pressure_tests` | 20 of 20 |
| `ctest -R 'i4sim\|lab'`: i4sim's simulation, contact, controller and sweep suites, the arguments cases and Lab's own | 276 of 276 |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output <dir> --events --recorded labs/i4sim/sweeps/standard.recording.csv` | 400 runs, ending in `Every run equals the recording` (wall time 138.6 s on 4 threads, with a differential run beside it, so no measure of speed) |

Not run: the `ci` workflow's Windows presets locally (CI runs them); Lab's graphics suite, motion benchmark and the sweep's time against a baseline build, and its Debug and Windows builds (Lab's adoption pull request runs them).

## Review notes

The author's review of the final diff against `main`, by the workflow's review and the review checklist:

- **Bits.** `route_around_boxes`, `shortest_clear_path` and `fitting_point` are i4sim's code with the constants replaced by options, the cell size read from the grid and a validation in front; the sum `half + clearance` is computed once instead of per edge, which is the same value. The seeded comparison and the standard sweep against its recording show the same bits.
- **A branch per contract clause** (rules for tests): the scenes use dyadic values, so each corner, clamp and tie is exact in the frame at 250 units per cell; the mutation table shows each clause has its case, and the one tie that had none got one.
- **Translation on a grid.** A `WeightedGrid` has its corner at (0, 0), so the second frame moves the scene by whole cells inside a larger grid instead of to negative coordinates; a cell the scene blocks outside the grid in the first frame is outside, which counts as blocked, so both frames read the same.
- **Names.** No mover, parking, aisle or floor in the header, the source or the suite. The simulation guide names i4sim as where the functions come from and what its values are, as for the broad phase and the box moves.
- **Validation cost.** One pass over the waypoints and three finite tests per call, against a refinement that tests O(n²) edges; `fitting_point` adds one finite test to four clearance queries.
- **Docs.** The simulation guide (a *Box route* concept, the structure diagram, the header table, a section with its flow, the validation invariant, the test table), the navigation contract (`cell_size()` and the three functions), the test map, the targeted-tests table and the consumer.

Remaining limits:

- `route_around_boxes` takes axis-aligned boxes only, as `swept_box_overlaps`; a rotated box or a circle needs a caller's own edge test with `shortest_clear_path`.
- The node limit counts the waypoints but checks only after an obstacle's corners: a long route the grid alone obstructs is searched over all its waypoints. i4sim's routes are short; the contract states it.
- The search is Dijkstra on a dense graph, O(n²) edge tests; fine up to a few hundred nodes, which is what the limit is for.

Merge order: this pull request first; Lab's adoption follows the pointer. Not merged by the author: the coordinating session verifies and merges.

## Lab's adoption

One Lab pull request, after this one merges and the pointer has moved (or at this branch's head while it is in review). It is independent of the adoptions of slices 1 and 2 and can land before or after them. The trial above did exactly this, on Lab `main` at `0659c80`:

1. **Pointer.** `external/Kinetra` at the merge commit of this pull request.
2. **`labs/i4sim/src/simulation/routing.cpp`.** Add `#include <kinetra/simulation/box_route.h>`. Delete `shortest_clear_path` and the body of `refine_route`, with their comments. In the anonymous namespace add the two values that were literals:
   ```cpp
   /// How far beyond touching a stationary mover a refined route passes its corners, in
   /// millimeters on each axis: kinetra::BoxRouteOptions::corner_margin.
   constexpr Vec2 corner_margin{3, 3};
   /// The most nodes a route refinement searches: kinetra::BoxRouteOptions::max_nodes. Keeps
   /// pathological dense blueprints from creating an unbounded graph.
   constexpr std::size_t refine_nodes = 256;
   ```
   and keep `refine_route` as the one call its two callers (`grid_route`, `clearance_route`) make:
   ```cpp
   /// Refines a route around rectangular footprints, or returns an empty route: the grid's
   /// waypoints keep the route's way through the floor, and the corners of the movers near it
   /// let it enter a tight aisle that a cell center or a circular recovery envelope cannot fit.
   std::vector<Vec2> refine_route(const FloorPlan &floor, const Mover &m, const std::vector<Vec2> &route,
                                  std::span<const Body *const> obstacles) {
       return route_around_boxes(floor.grid(), m.body.position, route, obstacles,
                                 {m.body.half_extents, clearance, corner_margin, refine_nodes});
   }
   ```
   `<algorithm>` and `<limits>` stay (`std::none_of`, `std::min`, `std::max`).
3. **`labs/i4sim/src/simulation/simulation.cpp`.** Add `#include <kinetra/simulation/box_route.h>`. Delete `fitting_goal` and the anonymous namespace around it. In `Simulation::send_manual`, `fitting_goal(grid, blueprint_.cell_size, cell, target, m.body.half_extents)` becomes `fitting_point(grid, target, m.body.half_extents)`, with a comment that it is the point of the target's cell nearest to it where the mover fits, so a mover in the way only of a wall or a blocked neighbor on one side moves along one axis. The blocked check before it stays: it gives `GoalRejection::blocked`, where `fitting_point` alone would give `no_room`. `FloorPlan` builds its grid from `blueprint.cell_size`, so `grid.cell_size()` has the bits `fitting_goal` was passed.
4. **Docs.** `docs/factory-simulation-architecture.md`, the paragraph on refined parking routes (*"Parking routes whose cell-center approach crosses a stationary mover are refined …"*): one sentence that Kinetra's `route_around_boxes` does the refinement, with i4sim's 2 mm clearance, 3 mm corner margin and 256-node limit as its options. No line of `tools/math_check/allowlist.txt` names these files; the adoption removes mathematics from `labs/i4sim/src`.
5. **Verification.** Every golden and pressure line unchanged, i4sim's suites, and the standard sweep with `--events --recorded labs/i4sim/sweeps/standard.recording.csv` ending in `Every run equals the recording`; the motion benchmark against its baseline, which the trial did not run.

Behavior that differs from i4sim's own code, none of it reachable from i4sim: `route_around_boxes` throws for a nonfinite start or waypoint and for nonfinite or negative sizes, where `refine_route` returned whatever its arithmetic gave; `fitting_point` gives none for a target outside the grid or in a blocked cell, where `fitting_goal` was only called for a free cell.

## Remaining slices

In order, each a Kinetra pull request with Lab's adoption after it:

1. **`Navigation`'s index cell derived from its resolution** (#122): `recover_route` plans in units of a quarter cell only to stay within `Navigation`'s query budget. This one changes how `Navigation` indexes, so it needs its own look at Demo's and Dotio's recordings, and i4sim dropping its scaling may be a replacement with a new recording.
2. **Presentation**: `LabelStack` (`world_view.cpp`), labels moved up until they are clear of the earlier ones, with its pixel sizes as arguments, and the menu rows that write through a setter (`controller.cpp`). They need the view and runtime layers and, for a drawn result, the graphics suite.

---
_Generated by [Claude Code](https://claude.ai/code)_
