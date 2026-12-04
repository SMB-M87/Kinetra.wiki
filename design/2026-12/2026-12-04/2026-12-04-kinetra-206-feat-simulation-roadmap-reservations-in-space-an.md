# feat(simulation): roadmap, reservations in space and time, and SIPP

*Pull request [SMB-M87/Kinetra#206](https://github.com/SMB-M87/Kinetra/pull/206), merged 2026-12-04 from `feat/reservations-sipp`.*

## Problem

Step 8 of [Optimization 4](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-planning-assignment) (SMB-M87/Kinetra-Lab#246): i4sim is to plan moving movers in continuous space and time against reservations of their exact boxes (D1), by prioritized SIPP on a roadmap. That needs three engine mechanisms: a roadmap of positions and clear straight moves, a reservation table of convex trajectories with exact conflict tests, and SIPP over both. New API that nothing uses yet, so no switch.

Non-goals: priorities, the clearance, braking margin and horizon, which places are nodes and when to replan (Lab's step 9); windowed CBS (step 10).

## Decisions

The design settled the placement (Kinetra navigation, a new `reservations.h` on `geometry.h`, [Kinetra and Lab](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-planning-assignment#kinetra-and-lab)) and the model (D1: the box grown by clearance and braking distance, swept over an interval; conflicts by exact geometry after a broad phase). Choices made in this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Any-angle roadmap | `grid_roadmap(grid, half_extents, places, sight_range)`: besides the neighbor moves, every two nodes within `sight_range` whose straight move is clear (`WeightedGrid::clear` on the footprint, grown by a clearance if the caller wants one) are joined; zero keeps neighbor moves only | The user's decision for Optimization 5 (Theta* the default in i4sim): SIPP plans the same straight routes. The range bounds each node's edges and the work to the nodes near it; nodes are bucketed by cell, and the edge set does not depend on order |
| Headers | `roadmap.h` (`Roadmap`, `grid_roadmap`) and `reservations.h` (`ReservationTable`, `plan_route`) | The roadmap depends only on `WeightedGrid`; CBS (step 10) will search the same roadmap |
| Shape | `PlanningShape`: a `ConvexShape` about the reference position plus a margin; conflict when the distance is below clearance + both margins | Generic for any shape that does not turn; i4sim's boxes are four corners |
| Exact pair test | GJK `distance()` of one shape swept along the pair's relative motion (a Minkowski sum with a segment) against the other | One distance query per pair, exact for polygons up to rounding |
| Blocked departures of an edge | Per reservation one open interval: golden-section search for the least distance over the departure, then bisections where it crosses the gap; the gap raised by how fast the distance can change over the time tolerance (`2|v| + |v_b|` per second) | The least distance over the common time is convex in the departure (both positions affine), so the interval is exact up to the tolerance, and a conflict shorter than the tolerance is not missed; every reported end is a safe departure. Tens of GJK calls per conflicting pair, one for a pair the whole-motion sweep rejects |
| Broad phase | A `SpatialGrid` over the reservations' swept bounds (cells as large as the largest bounds, rebuilt on every change) for queries; an `OverlapSweep` for all pairs in `conflicts()` | `SweptNeighbors` takes avoidance agents, not segments; the same sweep underlies it |
| Times | `double` seconds; a standing segment may last forever (a parked mover) | A long run keeps its precision; forever-standing needs no horizon |
| SIPP goal | Reached only in a safe interval without end | A mover that arrives where a reservation passes later would be hit while it stands |
| Own reservations | Count like any other; the caller releases them before replanning | As the design's "a replan removes the mover's own reservations, plans, and reserves again" |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No two planned trajectories within the clearance | Six random roadmaps (every other any-angle) with five boxes each, prioritized (starts reserved first, each route and goal reserved after): `conflicts()` empty; every pair of segments by `time_of_impact`; positions sampled every 5 ms with `distance()` | Targeted |
| Blocked departures exact | 60 random pairs (moving, standing, standing forever; moves and node presence): every departure that `time_of_impact` finds conflicting, sampled every 4 ms, is blocked; every departure well inside a blocked interval conflicts with the gap plus the tolerance's slack | Targeted |
| SIPP optimal | 12 random roadmaps with three slow movers reserved: SIPP's arrival against an A* over (node, time) at a 20 ms step, every wait and move checked by `time_of_impact`; equal within one step, at least three of them delayed by the reservations | Targeted |
| Constructed branches | Waiting for a standing reservation (arrival 2.6 analytically); a goal a passer crosses later; a conflict shorter than the time tolerance; a reservation's first and last instant; unsafe start, sealed goal, expansion limit | Targeted |
| Roadmap | Clear cells only, no diagonal past a blocked side cell, place links, a place on a blocked cell without edges | Targeted |
| Any-angle roadmap | Edges within the sight range and clear, none beyond it or through a blocked cell, a place in sight; SIPP's route on it a single straight edge of length √5; half the fleets and a third of the SIPP comparisons on any-angle roadmaps | Targeted |
| Deterministic, scale | The same plans twice; at twice the scale bit for bit; translated within rounding | Targeted |

`time_of_impact` takes no rounded boxes, so the tests use it on a polygon: the box grown by the gap through a 28-gon, inside the rounded box for "certainly within" and around it for "certainly clear", with a touching distance of 10^-6.

## What and why

`include/kinetra/simulation/roadmap.h`, `reservations.h`, their sources, the `time_of_impact` fix in `geometry.cpp`, the suite `kinetra_reservations_tests`, and the module README (section *Planning in space and time*, diagram, header table), test map and impact table rows. Part of SMB-M87/Kinetra-Lab#246 (step 8); the issue stays open.

## Verification

- `cmake --build --preset dev --target kinetra_reservations_tests && ctest --preset dev -R '^kinetra_reservations:'`: 14 of 14 pass (2.9 s in Debug), warning-free under `KINETRA_WARNINGS`.
- `python3 -B -m unittest discover -s tools/tests -p 'test_*.py'`: OK after the build (the impact test reads the build's dependencies; CI's first run on `95bba1f` failed it, as the suite also reaches the broad phase, avoidance and grid rows, now named there). `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run -Werror` on the new files: clean.
- Mutations, each restored afterwards:
  - SIPP ignoring blocked departures fails *waits for a standing reservation*, *prioritized fleets* and *SIPP within one fine step*;
  - the goal accepted in a bounded interval fails *a goal the mover cannot hold* and *SIPP within one fine step*;
  - the gap not raised by the slope over the tolerance fails *a conflict shorter than the time tolerance*;
  - a reservation's first or last instant left unblocked (each end separately) fails *blocks its first and its last instant*;
  - the sight range made strict fails *an any-angle roadmap*; sight edges without the clear test fail it and *SIPP within one fine step*.
- Not measured: planning time on i4sim's floors, also with the sight range; step 9 measures it against D9's gate.
- The `time_of_impact` fix: its new case fails on the old code (`REQUIRE(hit.has_value())`) and passes now. Every suite of the impact table's row for `geometry.cpp` (the guarantee and steering suites among them), without `slow`: `ctest --preset dev -R '<that row's regex>' -LE slow -j8`, 881 of 881 pass; `ctest --preset dev -R '^kinetra_avoidance_guarantee_property:'` (`slow`): 8 of 8 pass.
- `main` merged in (#205); no conflicts.
- The pull request's CI gate: `linux` red on `95bba1f` (impact table, fixed in `82365a0`); green on `ea0d7fe` (linux, windows UCRT64 and CLANG64, checks, changes).

## Review notes

- Own diff read against `main`: the contracts match the code; infinite ends occur only for standing segments, where the offset is constant, so no `0 * inf`; the search copies a record before `reach` grows the record list.
- **Fixed here, found by the reservation tests:** `time_of_impact` returned `std::nullopt` for a pair that came within the touching distance but not within half of it before `seconds`, since its step aims at half the touching distance and it gave up once a step passed the end; its contract promised `std::nullopt` only when they do not come that close. Where that step would pass `seconds`, it now advances only as far as the bound keeps the pair beyond the touching distance itself, and returns `std::nullopt` only when that reaches past the end. Results change only from `std::nullopt` to a time, and only where the old step ran past the end; every step before is the same. Its one caller is `World::step` with `RotationalSweep::on`, which is off by default and in Lab only behind Demo's `rotational_sweep` bench switch, so no recording changes. The contract text now says what it returns: a time within the touching distance, no later than the first contact. Test: *time of impact reports a pair that comes within the touching distance only near the end* (two circles with an exact time of 0.5, and the boxes the reservation tests found); it fails on the old code.
- External consumer not extended; CI builds it against the new headers.

https://claude.ai/code/session_01PNJvEkS1CGsjHTJZtKtaqc

---
_Generated by [Claude Code](https://claude.ai/code)_
