# feat(simulation): box moves from i4sim: clear_box_move, swept_path_overlaps, box_body

*Pull request [SMB-M87/Kinetra#142](https://github.com/SMB-M87/Kinetra/pull/142), merged 2026-12-02 from `feat/i4sim-mechanisms-2`.*

## What and why

The second slice of i4sim's rule-free mechanisms in Kinetra: the moves of axis-aligned boxes, made general, with i4sim's tolerances as arguments. Refs #123. Refs SMB-M87/Kinetra-Lab#241 (step 3 of i4sim's lane). Kinetra only and additive; Lab adopts it in a follow-up.

Three free functions join [`kinetra/simulation/physics.h`](https://github.com/SMB-M87/Kinetra/blob/feat/i4sim-mechanisms-2/include/kinetra/simulation/physics.h), next to `swept_box_overlaps` and `swept_box_bounds`:

| In Kinetra | From i4sim | What it returns |
| --- | --- | --- |
| `clear_box_move(offset, move, extent, gap, flush)` | `clear_move` (`safety_stop.cpp`) | The part of a move that keeps an axis-aligned box at least `gap` from an axis-aligned obstacle, sliding along it; `flush` is the depth inside touching that still counts as flush. Both were i4sim constants (0.05 or 0.001 mm gap, 0.001 mm flush) |
| `swept_path_overlaps(from, path, extent, other)` | `crosses_region` (`make_way.cpp`), the loops in `Goals::parking_conflict` (`goals.cpp`) and `Traffic::refuge_clear` (`traffic.cpp`) | Whether a box swept from `from` through each point of `path` overlaps another box: `swept_box_overlaps` per leg |
| `box_body(area)` | `box_over` (`traffic.cpp`) | The box `Body` over an `Aabb` |

Nothing existing changes: `physics.h` gains three declarations, `physics.cpp` their definitions.

## Problem

i4sim's motion holds three hand-written box mechanisms without a game rule:

- `clear_move` (`labs/i4sim/src/simulation/safety_stop.cpp`): SAFETY STOP's cut of a move against one obstacle, a slab test of the move against the obstacle grown by a gap, which cuts only the axis entered last so the mover slides along. Its flush tolerance of 0.001 mm is a constant of the file; the gap is already an argument.
- A box swept along a polyline: `crosses_region` in `make_way.cpp`, the same loop written out in `Goals::parking_conflict` and, per leg, in `Traffic::refuge_clear`.
- `box_over` (`traffic.cpp`): a box `Body` over an `Aabb`.

They are engine topics (collision and spatial queries), so by the [engine-or-application rule](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application) they belong in Kinetra, made general first, with i4sim's values as arguments. This is the engine half of step 3 of i4sim's lane ([decisions](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)); the first slice, the broad phase, merged in #140.

Goals:

- The three exist in Kinetra under general names, with `///` contracts, each returning the bits i4sim's own code returns.
- No unit-bound value in them: the gap and the flush tolerance are arguments.
- Engine tests of each branch of the contracts, edges and invalid input, under translation and at another scale.
- Additive: Lab keeps building at this pointer; Lab adopts in a follow-up with every golden line and the standard sweep unchanged.

Non-goals: the other mechanisms of step 3 (*Remaining slices*), any change in Lab, and SAFETY STOP's own loop over neighbors and borders, which decides what to ask and holds i4sim's policy (its rounds, the corner fallback, the blocker it reports).

## Decisions

No open load-bearing decision: the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions) settled that these move "generic with parameters, tested translated and at another scale". The choices below are the author's, inside that decision.

| Decision | Choice | Why |
| --- | --- | --- |
| Which mechanisms form the second slice | `clear_move`, the box swept along a polyline and `box_over` | Slice 1 named them as the box moves: they need `math.h` and `physics.h` only. The routes on a `WeightedGrid` (slice 3 of #140's list) use the swept path |
| Where they live | `physics.h` and `physics.cpp`, beside `swept_box_overlaps` and `swept_box_bounds` | They are the same kind of query on the same footprint, an axis-aligned box. No new header or target |
| Names | `clear_box_move`, `swept_path_overlaps`, `box_body` | `box` says the footprint is axis-aligned, as in `swept_box_overlaps`; `swept_path_overlaps` reads as that function over a path. No mover, border, pocket or refuge in the engine |
| `clear_box_move`'s tolerances | `gap` and `flush` are arguments, in world units, in that order after i4sim's four | i4sim keeps 0.05 mm to a mover and 0.001 mm to a border, and counts 0.001 mm inside as flush; another world's rounding is another size |
| `clear_box_move` on invalid input | `std::invalid_argument` for a nonfinite argument and a negative extent, gap or flush | Kinetra's rule for public entry points. One branch-free finite test of the eight values (`all_finite`) and four comparisons; i4sim's values never throw, so no result changes. A negative `flush` or `gap` would quietly widen or shrink the region |
| `swept_path_overlaps` and `box_body` on invalid input | Not validated, as `swept_box_overlaps`, `bounds` and `local_extents` | `swept_path_overlaps` is that function over legs and runs per mover, leg and obstacle; `box_body` only copies the area's center and half extents. Both contracts say what invalid input gives |
| `swept_path_overlaps` on an empty path | False | No leg, so nothing is crossed, as i4sim's three loops return. A caller that wants the box where it stands calls `swept_box_overlaps(from, from, …)` |
| `box_body`'s shape | `Shape::box`; i4sim's `box_over` left the default circle | A body named a box should be one for `collide`, `bounds` and `validate`. i4sim reads it only through `swept_box_overlaps`, which uses position and half extents, so no result changes |
| `refuge_clear` | Not a Kinetra function: Lab keeps its per-leg index query and uses `swept_box_bounds` for the area and `swept_path_overlaps` for the exits | Which movers to ask (an index, without the mover itself) and which zones to skip are i4sim's; the area is `swept_box_bounds` with the same bits |

```mermaid
flowchart TD
    A["clear_box_move(offset, move, extent, gap, flush)"] --> L["per axis, the region the center may not enter:<br/>extent + gap, or as close as the box is<br/>when it is closer but no deeper than flush"]
    L --> I{"inside it on both axes?"}
    I -- "yes, as after a contact" --> O["cut the approaching component<br/>on the axis it overlaps least"]
    I -- no --> S{"does the move enter it?"}
    S -- "no, or only touches its edge" --> K["the move unchanged"]
    S -- yes --> C["cut the component of the axis it enters last<br/>at the point of entry; keep the other"]
```

*Takeaway:* a cut never turns the box: each component is the move's own or a share of it, so a box that meets an obstacle slides along it.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A move that never enters the gap, passes a corner, ends at the gap's edge or touches its corner is kept, with the same bits | `kinetra_box_moves`, constructed cases | Full |
| A head-on move stops at the gap, also one that would pass through | Constructed cases on x and y | Full |
| The axis entered last is cut and the other kept; on a tie y is cut | Constructed cases with dyadic values, so the tie stays one in the second frame | Full |
| A box beside the obstacle keeps the gap on the axis it overlaps | Constructed cases | Full |
| A box inside the gap, or up to `flush` inside touching, comes no closer but leaves; deeper, or without the tolerance, the gap counts | Constructed cases at `flush / 2`, at `flush` exactly, at `2 flush`, and with `flush = 0` | Full |
| A box inside on both axes stops approaching on the axis it overlaps least, x on a tie, and keeps a move away | Constructed cases | Full |
| The cut move never crosses the region the box started outside of; each component is a share of the move | A seeded run of 4,000 scenes, each in both frames | Full |
| Invalid input throws; zero extent, gap and flush do not | Each of the eight values nonfinite, each sign negative | Full |
| `box_body` covers its area | The bits of center and half extents, `validate()`, `swept_box_overlaps()` inside, touching and entering | Full |
| `swept_path_overlaps` is `swept_box_overlaps` over each leg | A hit on the first leg and on a later leg only, a path around a box whose bounds cover it, along its edge, a leg of no length, an empty path, a seeded run against the loop | Full |
| Each case fails when its rule is left out | A mutation per branch of the three contracts | Full |
| Translation and another scale | Every case at `{{0, 0}, 1}` and `{{-4000, 2500}, 250}` | Full |
| `clear_box_move` with i4sim's flush returns i4sim's bits | 20,000,000 random cases against a copy of `clear_move`, flush bands and zero components included | Reported under *Verification* |
| An outside project can use the functions | `tests/consumer/main.cpp` | Full (CI) |
| Lab's adoption changes no result | A trial adoption on Lab `main`, local only and not pushed: i4sim's goldens, pressure lines, its suites and the standard sweep with `--events` against its recording | Reported under *Verification* |

## Verification

Local, Ubuntu 24.04, GCC 13, at `3402f23` unless noted; the head, `04d13c8`, changes one comment of `clear_box_move` and was built and run under `dev` again (`kinetra_box_moves` and `kinetra_behavior` passed):

| Command | Result | Note |
| --- | --- | --- |
| `cmake --preset dev && cmake --build --preset dev` | passed | No warning under `KINETRA_WARNINGS` |
| `ctest --preset dev` | passed | 631 of 631 cases; `kinetra_box_moves` 14 cases, 38,064 assertions |
| `xvfb-run -a cmake --workflow --preset ci` | passed | Release, `KINETRA_WARNINGS_AS_ERRORS`, offscreen graphics cases: 659 of 659 |
| clang 18 with libc++, Release, `KINETRA_WARNINGS` and `KINETRA_WARNINGS_AS_ERRORS`, headless | passed | 571 of 571; a stand-in for CI's MSYS2 CLANG64 job |
| `clang-format --dry-run --Werror` (23.1.5, CI's pinned version) on every changed `.h` and `.cpp` | passed | |
| `python3 tools/check_docs.py` | passed | All links resolve in 40 Markdown files |
| `python3 tools/check_copies.py --term 'swept_box_overlaps' --term 'do not validate' --term 'physics.h'` | passed | Every hit read: each is the existing text or this change's; the root README's module table names a selection of headers and stays as it is |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, `./consumer` | passed | Exit 0, with the new box-move check |
| i4sim's `clear_move` against `clear_box_move(…, 0.001f)`, 20,000,000 seeded cases (gaps 0.05 and 0.001 mm, offsets in and around the flush band, zero components) | 0 differ | Compared with `memcmp` on the results, built with `-O2` against this branch's library |
| Pull request CI | pending | |

**The new cases detect a failure.** 22 mutations of `physics.cpp`, one per branch of the three contracts, each built and run against `kinetra_box_moves`; every one fails at least one case, on the case meant for it:

| Mutation | Failing case |
| --- | --- |
| `flush` ignored; the flush band's edge made exclusive | *… takes a box up to flush inside touching as flush* |
| The "no closer than it is" rule without its upper bound | Six cases, *… keeps a move that never comes within the gap* and *… stops a head-on move* among them |
| The "no closer than it is" rule removed | *… inside the gap lets the box come no closer but leave along it*, *… up to flush …* |
| Inside on both axes: the tie to y; cut also when moving away; cut the other axis | *… inside on both axes stops approaching on the axis it overlaps least* |
| Slab tie to x | *… meets the corner on both axes at once cuts y*, and three more |
| A move that touches the region's edge counted as entering (`>` for `>=`) | *… keeps a move that never comes within the gap* (the case through the gap's corner; the first run had no such case and this mutation survived, so the case was added) |
| A step of zero on one axis ignored | *… keeps a move that never comes within the gap* |
| The whole move cut instead of one axis | Five cases |
| No finite check; no sign check on `extent.x`, `extent.y`, `gap` or `flush` (five mutations) | *… rejects nonfinite input and a negative extent, gap or flush* |
| `swept_path_overlaps` starts at `path[0]`; does not advance `from`; tests the bounds of each leg instead of the sweep | *a swept path overlaps a box exactly when one of its legs does*, and the seeded run |
| An empty path tests the box where it stands | *an empty swept path overlaps nothing*, and the seeded run |
| `box_body` leaves the default shape | *a box body covers its area* |

**Lab's adoption changes no result (trial, local, not pushed).** On Lab `main` at `35392787`, Release, headless (`KINETRA_LAB_BUILD_RUNTIME=OFF`), `-DKINETRA_SOURCE_DIR=<this branch at 3402f23>`, with the adoption below (21 lines in, 101 out):

| Check | Result |
| --- | --- |
| `kinetra_i4sim_golden_tests` | 12 of 12 |
| `kinetra_i4sim_pressure_tests` | 20 of 20 |
| `kinetra_i4sim_tests`, `kinetra_i4sim_contact_tests`, `kinetra_i4sim_sweep_tests` and the arguments cases | 173 of 173 |
| `kinetra_i4sim_controller_tests` | 57 of 57 |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output <dir> --events --recorded labs/i4sim/sweeps/standard.recording.csv` | 400 runs, ending in `Every run equals the recording` (wall time 117.3 s on 4 threads, with other builds running beside it, so no measure of speed) |

With `KINETRA_LAB_WARNINGS=ON` and the runtime off, the trial build stops at `labs/i4sim/src/main.cpp` (`frames` and `running` set but not used): that file is unchanged by the adoption and Lab's `headless` preset turns those warnings off. Built with `-k 0`, the four changed i4sim sources compile without a warning.

Not run: the `ci` and `graphics` presets and the Windows presets locally (CI runs them); Lab's graphics suite, motion benchmark and the sweep's time against a baseline build, and its Debug and Windows builds (Lab's adoption pull request runs them).

## Review notes

The author's review of the final diff against `main`, by the workflow's review and the review checklist:

- **Bits.** `clear_box_move` is i4sim's code with the constant replaced by an argument and a validation in front; the 20,000,000-case comparison and the standard sweep against its recording show the same bits. `swept_path_overlaps` is i4sim's loop. `box_body` sets the shape, which i4sim never reads.
- **A branch per contract clause** (rules for tests): the dyadic scenes keep each tie and edge exact in the second frame, so the tie cases and the edge of the flush band hold under translation and scale; the mutation table shows each clause has its case.
- **Validation cost.** The check runs per obstacle in SAFETY STOP's loop; it is one branch-free finite test and four comparisons. Measured only as part of the sweep's run, not on its own (*Remaining limits*).
- **Names.** No mover, border, pocket or refuge in the header, the source or the suite. The simulation guide names i4sim as where the functions come from and what its tolerances are, as it does for the broad phase.
- **An overload in a suite.** `broad_phase_tests.cpp` has a local `box_body(frame, …)` of four arguments; with `using namespace kinetra` the two are overloads of different arity and resolve as before (the suite builds and passes unchanged).
- **Docs.** The simulation guide (a *Box moves* concept, the structure diagram, the header table, a section with its flow, the validation invariant, the test table), the math and physics contract page, the `Body` summary's list of functions that do not validate, the test map, the targeted-tests table and the consumer.

Remaining limits:

- `clear_box_move` handles one obstacle. Several take a loop of the caller's, which i4sim repeats until nothing changes, since a cut can turn the move toward an obstacle tested before; that loop and its corner fallback hold i4sim's choices and stay in Lab.
- `swept_path_overlaps` tests one box. A caller with many asks a `SpatialGrid` per leg over `swept_box_bounds`, as `refuge_clear` does.
- The validation's cost in SAFETY STOP was not measured apart; Lab's motion benchmark against its baseline is the measurement, in the adoption pull request.

Merge order: this pull request first; Lab's adoption follows the pointer. Not merged by the author: the coordinating session verifies and merges.

## Lab's adoption

One Lab pull request, after this one merges and the pointer has moved (or at this branch's head while it is in review). It is independent of slice 1's adoption (`broad_phase.h`) and can land before or after it. The trial above did exactly this, on Lab `main` at `35392787`:

1. **Pointer.** `external/Kinetra` at the merge commit of this pull request.
2. **`labs/i4sim/src/simulation/safety_stop.cpp`.** Delete `clear_move` with its comment, and `#include <utility>`. Keep `flush_mm = 0.001f` and add to its comment that it is `kinetra::clear_box_move`'s `flush`. In `safe_move`'s `keep_clear`, `clear_move(offset, wanted, extent, gap)` becomes `clear_box_move(offset, wanted, extent, gap, flush_mm)`.
3. **`labs/i4sim/src/simulation/traffic.cpp`.** Delete `box_over`; its two calls (`exit_free`, `protect_exits`) and the one in `refuge_clear` become `box_body`. `Traffic::refuge_clear` becomes:
   ```cpp
   const auto &m = fleet.movers[mover];
   const auto extent = m.body.half_extents + clearance;
   Vec2 from = m.body.position;
   for (auto to : route) {
       for (auto other : index.query(swept_box_bounds(from, to, extent)))
           if (other != mover && swept_box_overlaps(from, to, extent, fleet.movers[other].body))
               return false;
       from = to;
   }
   for (std::size_t k = 0; k < zones_.size(); ++k)
       if (k != j && zones_[k].exit &&
           swept_path_overlaps(m.body.position, route, extent, box_body(zones_[k].exit->area)))
           return false;
   return true;
   ```
   The area of each leg is `swept_box_bounds` with the bits of the hand-written one; the result is the same boolean, since the old loop stopped after the first leg with a hit and any hit made it false.
4. **`labs/i4sim/src/simulation/make_way.cpp`.** Delete `crosses_region`; its three calls (`crosses_route`, twice in `can_leave_region`) become `swept_path_overlaps` with the same arguments.
5. **`labs/i4sim/src/simulation/goals.cpp`.** In `Goals::parking_conflict`, the loop over `other.route` becomes `if (swept_path_overlaps(other.body.position, other.route, other.body.half_extents + clearance, parked)) return true;`.
6. **Docs.** `labs/i4sim/README.md`, the SAFETY STOP paragraph (*DEBUG → MOTION → SAFETY STOP*): one sentence that Kinetra's `clear_box_move` cuts the move for one obstacle with that gap and a 0.001 mm flush tolerance, and that i4sim repeats it over the neighbors and borders until nothing changes. No line of `tools/math_check/allowlist.txt` names these files; the adoption removes mathematics from `labs/i4sim/src`.
7. **Verification.** Every golden and pressure line unchanged, i4sim's suites, and the standard sweep with `--events --recorded labs/i4sim/sweeps/standard.recording.csv` ending in `Every run equals the recording`; the motion benchmark against its baseline, which the trial did not run.

Behavior that differs from i4sim's own code, none of it reachable from i4sim: `clear_box_move` throws for a nonfinite argument or a negative extent, gap or flush, where `clear_move` returned whatever its arithmetic gave; `box_body` is a `Shape::box`, where `box_over` was a default circle that only `swept_box_overlaps` read.

## Remaining slices

In order, each a Kinetra pull request with Lab's adoption after it:

1. **Routes on a `WeightedGrid`**: the route refinement for a rectangular footprint (`routing.cpp`: `shortest_clear_path` and `refine_route`, with the node cap of 256, the clearance and the corner margin of 3 mm as arguments) and `fitting_goal` (`simulation.cpp`). Needs `weighted_grid.h` and the swept box of this slice.
2. **`Navigation`'s index cell derived from its resolution** (#122): `recover_route` plans in units of a quarter cell only to stay within `Navigation`'s query budget. This one changes how `Navigation` indexes, so it needs its own look at Demo's and Dotio's recordings, and i4sim dropping its scaling may be a replacement with a new recording.
3. **Presentation**: `LabelStack` (`world_view.cpp`), labels moved up until they are clear of the earlier ones, with its pixel sizes as arguments, and the menu rows that write through a setter (`controller.cpp`). They need the view and runtime layers and, for a drawn result, the graphics suite.

---
_Generated by [Claude Code](https://claude.ai/code)_
