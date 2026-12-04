# feat(simulation): pass a waypoint within a neighbor's widened bounds under the bounded escape

*Pull request [SMB-M87/Kinetra#198](https://github.com/SMB-M87/Kinetra/pull/198), merged 2026-12-04 from `fix/steer-waypoint-within-neighbor`.*

## Problem
In i4sim (Kinetra-Lab#244 step 11, test-environment, seed 1, 200 steps per second, t = 289.3–294.4 s) mover 8 stood still for about 5 s, 34 mm from the parked mover 9. Its route's next waypoint (840, 600) was the target `steer()` took, and that waypoint lay inside the widened bounds of 9. Under `bounded_escape`, a target inside an obstacle's widened bounds is not passed: the agent stands at the edge, or steps out of the way (#193/#196). That rule is right for the trip's end but wrong for a waypoint on the way. The run at 1600 steps per second still waited 191.6 s per goal-hour, against a target of about 21.

**Goals:**
- Under `bounded_escape`, a waypoint on the way that lies inside a neighbor's widened bounds is passed: the agent goes around the neighbor to the nearest free point and then drives on, keeping the clearance.
- The trip's end keeps the behavior of #193/#196.
- The defaults stay bit for bit.

**Non-goals:** the route follower in Lab, and `SteerAvoidance::escape`.

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| Signal | `bool Steering::final_target{true}`, read only with `bounded_escape` | `Steering` has no arrival mode to reuse. A defaulted field is the smallest signal; the default keeps every result bit for bit. |
| What a waypoint inside the bounds does | `steer()` moves it to `stop_radius` past the face of those bounds it lies nearest, once per obstacle in their order, and steers for that point as for any target | The existing rules (around a blocking obstacle, cut at the edge) then apply as they are. Dropping only the stop rule left a point inside the bounds, and the "around" logic chose its side from the obstacle's centre, so the agent went away from the waypoint. |
| Look ahead toward the moved point | A hit on an obstacle the point was moved out of does not count when the agent meets it no sooner than it reaches the point | A ray toward a point just outside a face meets that face behind the point, so the agent went around the face instead of stopping at the point. The unit test fails without this exception. |
| Passing the waypoint | Left to the caller: a `route_target` that sees the next waypoint, or a reach at least as deep as the waypoint lies inside the bounds | `steer` knows only one target. |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| i4sim 8/9: waypoint (840, 600) inside parked 9, then a goal beyond 9, at 200/400/800/1600 steps/s | The mover passes the waypoint (within 40 mm) in ≤ 1.5 s and reaches the goal in ≤ 3.5 s. Gap ≥ clearance (2 mm), and SAFETY STOP cuts no move. | `kinetra_convergence` |
| The same scene with `final_target` true | The mover never passes and stays at the edge, x ≤ 713; gap ≥ clearance | `kinetra_convergence` |
| Unit test: waypoint inside a fixed box | `desired` aims for the moved point. From three starts, including one beside the box, the agent comes to rest within `stop_radius` of the point and stays outside the clearance. The trip's end still stands. `escape` ignores the flag, bit for bit; the default is `true`. | `kinetra_behavior` |
| Existing tests (#193/#196 included, default `final_target`) | Unchanged and green | targeted suites |

## What and why
- New field `Steering::final_target` (default `true`).
- When it is `false` under `bounded_escape`, `steer()` moves a waypoint that lies inside an obstacle's widened bounds to the nearest point past their edge. It then goes there around the obstacle, so it no longer waits at the edge until the route is replanned.
- The `///` contracts on `Steering`, `SteerAvoidance::bounded_escape` and `steer()` are updated, as are the module README (the why and "Defaults keep results"), the navigation contract page and the evidence.
- To use this, Lab must pass `final_target = false` for every waypoint except the last.

## Verification
- `cmake --preset dev && cmake --build build-dev --target kinetra_reciprocal_steering_tests kinetra_polygon_tests kinetra_weighted_navigation_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_tests kinetra_convergence_tests`: no warnings.
- `ctest -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 273/273 passed.
- i4sim scene: passes the waypoint in 0.929–0.930 s and reaches the goal in 2.936–2.953 s at 200–1600 steps/s; smallest gap 2.007–2.062 mm.
- Failure evidence: with the look-ahead exception turned off, the unit test fails (it does not come to rest at the point). With `final_target` true, the i4sim mover never passes.
- `python3 tools/check_docs.py` OK; clang-format clean.
- Still to come: the CI gate on Ubuntu and Windows. The goal-hour measurement in Lab needs the Lab change.

## Review notes
- Default path: the only change is that `if (looks_into(...) && hit < nearest)` is split into `continue`s with the same meaning, so the result is bit for bit the same.
- Limit: when several obstacles overlap around a waypoint, the point is moved once per obstacle in their order. It can end up inside an earlier one again; the agent then gets as close as that edge allows.
- Limit: with `stop_radius` 0 the point lies only a few float steps outside the edge, and the look-ahead exception rests on rounding there.

---
_Generated by [Claude Code](https://claude.ai/code)_
