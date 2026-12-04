# feat(simulation): bounded escape steps out of the way of a neighbor given its goal

*Pull request [SMB-M87/Kinetra#196](https://github.com/SMB-M87/Kinetra/pull/196), merged 2026-12-04 from `fix/bounded-escape-goal-yield`.*

## Problem

Kinetra-Lab#244 step 11 turns on `SteerAvoidance::bounded_escape` in i4sim (Kinetra `main` d4695eba, with #193). #193 lets the goal-within branch of `bounded_avoidance()` relax to v = 0 when the agent's goal lies within a neighbor's widened bounds. That now deadlocks and blocks the adoption: at 1600 steps/s i4sim waits 211.6 s per goal-hour, against about 21 with the earlier bounded escape and about 5.5 with the plain escape.

Trace (test-environment, seed 1, 200 steps/s, t = 584.4 to 600 s): mover 8 at (856.02, 725.46), half 77.5, wants (802.5, 877.5), which lies within mover 9. Mover 9 at (870.44, 882.50), half 77.5, wants north to (870, 473), and mover 8 is in its way. Both stand until the run ends: 8 waits at the edge of 9, and 9's sides and its way back are closed.

**Goals.** Under `bounded_escape`, A (with its goal inside B) steps aside out of B's way instead of standing, B passes, and then A reaches its goal within bounded time at 200/400/800/1600 steps/s. The two stay put only where A cannot move (walls, other neighbors) or B could not get away anyway. The result is deterministic and does not depend on which agent steers first.
**Non-goals.** The default `escape` and every golden stay bit for bit the same. So does `bounded_escape` without the new argument. `avoid_collisions`/`reciprocal_steer` (#245) are untouched.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What steer() learns about the neighbor | An optional `std::span<const Vec2> goals` on `steer`/`steer_forces`: empty, or one target per obstacle (its position if it heads nowhere). Validated: size and finiteness | The smallest addition, and it matches `walls`. A target is better than a desired velocity: it tells whether B's goal lies within A (then B cannot get past A either) and whether A lies before or past that goal. A desired velocity does neither. |
| Behavior with an unknown goal | **Stand, as before** (bit for bit). Stepping perpendicular to A→B by default was dropped | Tried first. It breaks the existing test *i4sim's two dancing movers ... come to rest*: B stands 7 mm from its own goal inside A, and A stepped aside into a wall that steer() was not given, so it never came to rest (8 to 10 reversals). Without a goal, steer() cannot tell a B parked on its goal from a B that A is blocking. Also, a lane along the A→B line turns with A as it steps aside, so A never leaves that lane. |
| B's lane | The widened bounds swept from B toward its goal. A steps aside only when it is ahead of B and short of B's goal, that goal lies outside A's widened bounds, no wall closes B's way to A, and B is not `Motion::fixed` | B needs this lane, and only when B can get past A at all |
| Direction | Across the lane to the nearer side (the side A lies on from the lane's middle), as far as the half width. The other side if a wall (`wall_closes`) or another neighbor (`neighbor_closes`) closes the near one. Stands if both are closed. Never toward B's face | The lane turns as B moves. Without that last cut, A closed in on B's face to 0.006 mm within the clearance at 400 steps/s. |
| Tie-break on the middle of the lane | The lexicographically smaller direction (x before y) for the agent that `gives_way()` (#190), the other direction for the other agent | Deterministic, needs no identity, and two agents in each other's lane step apart |
| Both sides beside the agent closed | Lead ahead along the lane first: one straight line to a point outside the lane, up to `lead_steps` = 8 equal parts of the remaining way to B's goal. Shortest lead first, near side before far side within the same lead | In i4sim's dumped state the wall x = 720 closes the west of mover 8 and parked mover 10 closes its east. Sideways alone it kept standing. |
| Speed | At most `max_speed`, and at most √(2·`max_acceleration`·remaining distance), so A stops where it leaves the lane | At `max_speed`, the look ahead of 8 met mover 10 first, and the escape from 10 carried it along that face, away from both goals |
| Order of the look ahead (only with `goals`) | First along the desired velocity at moving neighbors that hold the goal; only after that the agent's own look ahead | Otherwise another neighbor wins as soon as A steps aside along its face, and A does not stop at the lane edge |
| Moving faster than `travel_speed` | When the agent's own look ahead is clear, the bounded escape also looks along the desired velocity at moving neighbors that hold the goal (only when `goals` is given). It answers them until it is out of the lane, then stands | Otherwise, once the agent is past `travel_speed` while stepping aside, its look ahead along its sideways velocity is clear, and seek turns it back into the lane |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The reconstructed pair 8/9 in a crossing with walls (310 mm arms, too narrow for two; a 172 mm west-east arm; the south arm is a dead end), wall stop plus SAFETY STOP (`clear_box_move`), at 200/400/800/1600 | Without goals both stand (neither arrives). With goals: B arrives (~2.18 s), A arrives after it (~3.02 s, ≤ 4 s), both within 1 mm, gap never below the clearance, and the same end state bit for bit whichever moves first | `kinetra_convergence` |
| i4sim's dumped state (tick 116,880: positions, velocities, walls and neighbors 4/6/7/10 in i4sim's order), at 200/400/800/1600 | Without goals neither arrives. With goals: B ≤ 3 s (2.24–2.29 s), A after B and ≤ 6 s (3.8–4.1 s), gap to B and 10 never below the clearance | `kinetra_convergence` |
| Stands where stepping aside frees nothing | Bit for bit equal to no goals for: walls along both sides, B's goal within A or short of A, B's goal = B's position, a wall across B's way, fixed B. With only east open, A goes east (the farther side). Invalid goals throw | `kinetra_convergence` |
| Existing bounded-escape tests, including the crossing from #193, tick 2905 and the dancing movers | Unchanged and green | `kinetra_convergence` and the steering row |

## What and why

`steer()`/`steer_forces()` take an optional `goals` (the neighbors' targets). Given those goals, the bounded escape steps out of B's lane when the agent's goal lies within B and B's way runs through the agent (`step_aside()` in `src/simulation/steering.cpp`). B then passes, and the agent goes to its goal afterwards. Without goals, nothing changes. The contract is in `steering.h` (`SteerAvoidance::bounded_escape`, `steer`, `SteerForces::avoidance`), the module README (*Why the neighbor's goal*) and `docs/engine/navigation.md` (*A goal within the clearance* and its *Why*). For Lab: i4sim passes each neighbor's current waypoint as `goals` to start using it.

## Verification

- `cmake --build --preset dev --target kinetra_reciprocal_steering_tests kinetra_polygon_tests kinetra_weighted_navigation_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_tests kinetra_convergence_tests`: no warnings
- `ctest --preset dev -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 271/271 passed
- `python3 tools/check_docs.py`: all links resolve
- The new test fails without the change: the `blind` run (no goals, i.e. the old behavior) has neither mover arrive. That is checked in the test itself.
- Public header changed, so the level is Full: the CI gate on Ubuntu and Windows is still pending.

## Review notes

- B's acceleration into the wall (+0.6 before `constrain_borders`, the reported y +0.000488 after it) is harmless. It is the existing back off (#190) "straight away from the face where everything is closed": B's sides and its way back are closed, and A stands. Borders absorb it, and it ends as soon as A is out of the way (B then follows its desired velocity north; checked on the dumped state).
- After stepping out, A in the dumped state takes the long way round mover 10 back to its goal: B, as it passes, momentarily closes the west side, and the existing around logic keeps to the side it chose. A still arrives within 4.1 s. That is existing behavior and not part of this PR.
- `step_aside` skips a B that is `Motion::fixed`. Lab must pass a waiting mover with a goal as a non-fixed body.

- Unknown intent stands, unlike the brief's suggestion (see *Decisions*): it would break the required dancing-movers test, and the A→B lane does not converge.
- Not checked: whether B can get away beyond A along its own route (other neighbors further along). steer() only sees B's next goal, and the wall check covers B's way only as far as A. If B cannot get further after all, A has stepped aside once and stands beside the lane. It does not wander.
- With `goals`, an agent moving faster than `travel_speed` toward a goal held by a moving neighbor now stands at the edge where it used to slide along under seek. That matches what it already did below `travel_speed`. Without `goals` this is bit for bit unchanged.
- No conflict with #245 step 5: only the bounded-escape branch of `steer()` and the `steer`/`steer_forces` signatures change, not `avoid_collisions`/`reciprocal_steer`.

https://claude.ai/code/session_01PNJvEkypdEKicdFYbW6Ejv

---
_Generated by [Claude Code](https://claude.ai/code)_
