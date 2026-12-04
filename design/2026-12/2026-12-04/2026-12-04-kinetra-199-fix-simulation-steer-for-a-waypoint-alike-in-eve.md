# fix(simulation): steer for a waypoint alike in every order of the obstacles

*Pull request [SMB-M87/Kinetra#199](https://github.com/SMB-M87/Kinetra/pull/199), merged 2026-12-04 from `fix/steer-waypoint-order-independent`.*

## Problem
Kinetra #198 added `Steering::final_target`. With `final_target = false` under `SteerAvoidance::bounded_escape`, `steer()` moves a waypoint that lies within an obstacle's widened bounds to `stop_radius` past a face, and a look-ahead hit on that obstacle does not count. Since then i4sim's metamorphic test "movers in reverse order keep every pressure scenario" fails (pressure-lane-intrusion, 200 steps/s, goals (1900,800), (500,800), (1330,636)): the movers arrive after 5.800 / 4.875 / 2.340 s in the normal order and after 6.890 / 4.850 / 2.340 s in reverse order, on paths up to 439 mm apart. Before #198 the test passed.

The cause is order dependence. i4sim's exact state before tick 267, where the runs part, gives mover 0, heading east for a passing target, desired (1.95903623, 0.402711987) with neighbors [1, 2] and (1.95868111, 0.404436141) with [2, 1]. Rebuilt in a test with the target (1329, 650), main reproduces both values bit for bit: the target lies within the widened bounds of both neighbors, and is moved out of one after the other.
- `clear_waypoint()` moved the waypoint out of one obstacle after the other, in the order given. Where two bounds hold it, the result depended on that order (the new unit test's scene ends at a different point per order).
- The look-ahead skip read the moved point, so it followed that order too.
- A permutation property test (3 crowded i4sim-sized movers, all 6 orders, 20,000 scenes) found that `bounded_escape` as a whole depends on the order: `slide_along_faces()` (projections in turn), `line_cut()` (one cut after another) and the first of equal look-ahead hits. With `final_target = false`, 29% of the scenes differed bit for bit after the waypoint fix alone, and 25% with `final_target = true`.

Goals: with `bounded_escape`, for a waypoint (`final_target = false`) and for the trip's end, every order of the obstacles gives the same result, bit for bit, at 200, 400, 800 and 1600 steps/s. Non-goal: changing the default. `SteerAvoidance::escape` stays bit for bit as on main. `bounded_escape` is off everywhere on Lab main, so no Lab recording or golden changes (the coordinator's decision).

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| Moving the waypoint | Of the four faces of every bounds that hold the waypoint, the point clear of every obstacle's bounds with the shortest move. On an equal move the lexicographically smaller point (x before y, as in `gives_way()`). Where none is clear, the shortest move | Reads the set of bounds, not their order. With two bounds that each cover the other's near face, the point clear of both is reachable, and the old single pass could leave it inside one |
| Look-ahead skip | Exactly the obstacles whose bounds hold the waypoint as given (`holds(obstacle, extent, waypoint_given)`), still only for hits no sooner than the distance to the moved point | The coordinator's brief; the old test (moved point within the bounds + 2 × `stop_radius`) depended on the moved point, and so on the order |
| Other bounded_escape branches | Under `bounded_escape`, `steer()` takes the obstacles and their goals in a fixed order (`canonically_before()`: position, velocity, angle, half extents, radius, goal, shape, motion, vertices; −0 before +0) through a vector of pointers. `Encounter::neighbor` is mapped back to the caller's index | One fix covers every branch that loops in order (slides, cuts, ties), and so do branches added later. No copies of a `Body`; an index and a pointer vector only when there are two or more obstacles |
| Scope of the fixed order | All of `bounded_escape`, whatever `final_target` says | The coordinator's decision: with `final_target = true` the escape was order-dependent too (25% of crowded scenes). `bounded_escape` is off on Lab main, so no Lab recording or golden changes. No existing `bounded_escape` test relied on a non-canonical order: all passed unchanged |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| Two obstacles whose bounds both hold the waypoint | `simulation_tests`: both orders give the same `SteerForces` bit for bit; it aims for (2.55, 1), past the west face of the south box, clear of both; it comes to rest there in either order | Targeted |
| Every branch, every order | `simulation_tests`: 2000 crowded scenes of 3 i4sim-sized movers (fixed or moving, with and without goals, the waypoint within one or anywhere), all 6 orders, half with `final_target = false` and half with true: `acceleration`, `desired`, `seek`, `avoidance` and the encounter (mapped to the obstacle) are the same bits | Targeted |
| i4sim's mover 0 before tick 267 | `convergence_tests`: the rebuilt state (target (1329, 650)) gives the same `desired` and `acceleration` bits for [1, 2] and [2, 1], for `final_target` false and true; on main it gives i4sim's two different desired velocities bit for bit | Targeted |
| #198's scene, and two holders, at 200/400/800/1600 steps/s | `convergence_tests`: mover 8 with mover 9 plus 1 or 2 more parked neighbors (one of which holds the waypoint too) passes the waypoint and reaches its goal on the same path bit for bit, for every order (2 resp. 6), at least 2 mm from every neighbor, uncut by the stop | Targeted |
| #198's own scene unchanged | Existing test; the passed/arrived times, closest gap and end position are the same bits as on main (compared) | Targeted |

## What and why
- `clear_waypoint()` reads the set of bounds that hold the waypoint (`past_face()`, `holds()`).
- The look-ahead skip reads exactly that set.
- `steer_in_fixed_order()` makes every `bounded_escape` branch independent of the order.
- Docs: the contract on `Steering::final_target`, `steer()` and `SteerForces::encounter`, navigation.md (the why, with i4sim's evidence), the simulation README and the test map.

## Verification
- `cmake --build --preset dev --target kinetra_reciprocal_steering_tests kinetra_polygon_tests kinetra_weighted_navigation_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_tests kinetra_convergence_tests`: warning-free.
- `ctest --preset dev -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 277/277 passed.
- Failure evidence: on main's `steering.cpp` the new tests fail (two-holder and permutation scenes: 20 of 64 and 3037 of 10006 assertions; i4sim's mover 0: 4 of 8, reproducing i4sim's values exactly).
- `python3 tools/check_docs.py`: all links resolve.
- Public header changed, so Full: the CI gate on Ubuntu and Windows is pending.
- Not run here: the i4sim metamorphic test itself (Lab). Its exact parting state is reproduced and fixed in `convergence_tests`.

## Review notes
- The own diff has been reviewed. `canonically_before()` keys every `Body` field that `steer()` reads (position, velocity, angle, motion, extents, radius, shape, vertices), plus the goal. Obstacles that are equal on every key are interchangeable, so a tie in `stable_sort` changes nothing.
- The fixed order allocates three small vectors per `steer()` call. That happens only under `bounded_escape` with two or more obstacles.
- Under `bounded_escape`, `SteerForces::encounter` on a tie of hits is now the first one in the fixed order, not in the caller's order. Its index is still the caller's.
- Separation is not the source: `separation_radius` is 0 in i4sim's settings. Under `bounded_escape` it is summed in the fixed order too. `escape` keeps the caller's order.

https://claude.ai/code/session_01PNJvEmnv4LSiEJpWPCdkJQ

---
_Generated by [Claude Code](https://claude.ai/code)_
