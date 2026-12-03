# test(simulation): power-of-two scaling, bit for bit, and the constants that break it

*Pull request [SMB-M87/Kinetra#164](https://github.com/SMB-M87/Kinetra/pull/164), merged 2026-12-03 from `test/power-of-two-scaling`.*

## What and why

Step 10 of the optimization track's test foundation, Kinetra half (part of SMB-M87/Kinetra-Lab#243; decision D13 of the [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#d13-which-metamorphic-relations-are-exact-gates)): **power-of-two scaling** as an exact metamorphic relation. A scene with every length and speed times 2^k, time unchanged, must give every position, length and speed times 2^k and every time, fraction, angle and choice unchanged, bit for bit, because floating point multiplies, adds, divides and takes square roots exactly under such a factor.

Tests and documentation only; no engine code changes, so no behavior, recording or golden changes.

- `tests/scaling_bodies_tests.cpp` (`kinetra_scaling_bodies`): vector geometry, contacts of every shape pair, translation sweeps of every mover, an impulse and integration, `World::step` with circles, boxes and polygons meeting under gravity, the broad phases (`SpatialGrid` with its cell scaled and kept, `OverlapSweep`, `WideQuery`, `BoundsCache`), raster queries, `clear_box_move` and `swept_path_overlaps`.
- `tests/scaling_motion_tests.cpp` (`kinetra_scaling_motion`): a walk planned by `Navigation`, followed by `RouteFollower` and steered by `steer`; `steer_forces` and its encounter; boxes routed on a `WeightedGrid` (`path`, `route_target`, `fitting_point`, `route_around_boxes`) and steered by `priority_steer` with borders; one `avoid_collisions` decision for circles, rectangles and turned shapes, with `first_contact`; the passing functions and `PassingCoordinator` (plans form, cross and complete); `StallDetector` (opposing, stationary and oscillating causes, `pushing_neighbors`, `clearing_direction`) and `ProgressWindows`.
- Each runs at 2^-2, 2^3 and 2^10 and compares bits (`tests/scaling.h`).
- **Findings.** Every absolute constant in world units that breaks the relation gets a constructed case in which it alone decides, marked `doctest::should_fail()`: the relation as it should hold. A later change that makes the constant a parameter scales it in the case and drops the mark.
- `src/simulation/README.md` gets a *Power-of-two scaling* section with the relation, what a caller scales, and the table of constants; `tests/README.md` lists the two suites.

### The constants that do not scale

| Constant | Where | Unit | Finding case |
| --- | --- | --- | --- |
| Contact slop 0.001 (also `World`'s resting slop) | `physics.cpp:12`, used by `resolve_contact`, `collide_grid`, `World::step` | length | yes |
| Bounce threshold 0.5 | `physics.cpp:299` `resolve` | speed | yes |
| Coincident centers 0.000001 | `physics.cpp:65,80` | length | – |
| Clip depth 0.00001 | `physics.cpp:154,268` | length | – |
| Sweep rebuild floor `max(1, …)` | `physics.cpp:727` | length | – |
| Closing floor `max(1, …)` | `physics.cpp:1046` | speed | – |
| Parallel ray 0.000001 | `steering.cpp:17` | speed | – |
| Travel speed floor 0.00001 | `steering.cpp:86` | speed | yes |
| Overlap push: grows within 10 units, 0.01 coincident | `priority_steering.cpp:135` (`priority_steer`, `overlap_recovery`) | length | yes |
| `tangent_steer`: a push in world units added to a unit direction, 0.00001 guards, slowing radius ≥ 0.01 | `priority_steering.cpp:344–357` | length | yes |
| Avoidance `epsilon` 10^-6 (and its square) | `avoidance.cpp:24`, used at 42, 66–67, 89, 98, 109, 117, 174–175, 401–403, 626 (its use at 366 is unitless) | speed | yes, two |
| Feasibility 0.00001 | `avoidance.cpp:653` | speed | – |
| `route_target` lookahead 2 on a `Navigation` | `navigation.cpp:362` | length | yes |

Validation limits (radii, half extents, polygon edges ≥ 0.0001, polygon area ≥ 10^-8) only refuse a scene scaled down far enough; they change no accepted result. Already scale-free: `Navigation`'s internals (grid steps since #152), `WeightedGrid`, box routes, passing, the passing coordinator, the stall detector, progress windows, make-way, right of way, traffic, chunks, clocks. `World`'s and `SpatialGrid`'s cell (default 4) is a constructor parameter, not a constant: scaled, `World` steps at 2^10; kept, a large world throws ("Spatial bounds exceed grid limits").

Two observations beyond the list:
- **Avoidance at large units.** The candidates on the speed and acceleration discs are accepted within 10^-6 velocity units; at speeds of thousands of units per second (millimeters) their float rounding exceeds that, so acceptance turns on rounding. A reciprocal crowd at 2^-2 and at 2^3 already parts from the one at 2^0 for this reason alone (zeroing that one use makes it exact).
- **Turning bodies in `World`.** A box or polygon set turning by an off-center impact is no longer swept; its contacts go through the correction passes and so through the slop. The `World` case therefore meets with circles, a face-on box and fixed polygons.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev -j8`: 794/794 passed, no warnings (`KINETRA_WARNINGS`).
- The two suites also in `release` (GCC 13, -O3) and in a Clang Release build (-O3, warnings on): 9/9 and 13/13 cases.
- Clang first failed the vector-geometry case: from literals it folded the base run at compile time, fusing a product and a sum into one rounding, while the scaled run rounds twice at run time. Both runs now go through `opaque()` (a volatile read) in `tests/scaling.h`; the README states this for anyone writing such a comparison.
- `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run --Werror` on the new files: clean.
- **Mutations** (each applied alone, the suite rebuilt, then restored). Every finding flips when its constant is neutralized: slop 0, bounce threshold 0, travel floor 0, overlap-push range 0, lookahead 0, the disc tolerance at `avoidance.cpp:42` 0, all solver uses of `epsilon` 0, `tangent_steer`'s push divided by its safety radius. Every positive case fails when one length or speed of its mechanism is replaced by an unscaled literal: the circle contact radius sum, the circle sweep gap, the bounce threshold at 2, `clear_box_move`'s gap, `Navigation`'s departure distance, `steer`'s clearance, `priority_steer`'s prediction reach and stopping speed, `avoid_collisions`' clearance for circles, axis rectangles and shapes, the passing gap, the coordinator's formation range, the stall excursion, `ProgressWindows`' distance. Not caught: the stall detector's lookahead (its scene decides nothing by it; the excursion mutation covers the detector).
- Pending: the pull request's CI on Ubuntu and Windows (GCC, Clang).

## Review notes

- Self-reviewed against the review checklist. Test names avoid `^` for the Windows runners.
- The `should_fail` cases are a new kind of case in Kinetra. They pin, executably, which constant breaks the relation and where; if an unrelated change makes one pass by accident, the case fails and asks for a look.
- What the Lab half needs is in the hand-over to the coordinator: scale every length and speed parameter, including `World(cell_size)`, `Navigation(resolution, radius)`, `AvoidanceSettings`, `Steering`, `PrioritySteering::push_acceleration`, gravity and i4sim's gap, flush and clearances; expect exactness to stop at the constants above.

---
_Generated by [Claude Code](https://claude.ai/code)_
