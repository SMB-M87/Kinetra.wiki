# feat(simulation): SteerAvoidance::bounded_escape replaces the edge avoidance (Lab #244, step 8)

*Pull request [SMB-M87/Kinetra#188](https://github.com/SMB-M87/Kinetra/pull/188), merged 2026-12-04 from `feat/steer-bounded-escape`.*

Step 8 of *Optimization 2: the numerical foundation* (SMB-M87/Kinetra-Lab#244), after #187. It replaces `SteerAvoidance::edge` (#185) with a bounded escape, behind the same setting. The default, the unbounded escape, keeps every result bit for bit.

## Problem

- **The chatter.** `steer()`'s escape aims at top speed away from the obstacle its look ahead meets first. At i4sim's default step of 200 steps per second, one update moves the velocity 120 mm/s. That is more than the approach needs, so the velocity overshoots the edge of the look ahead, seek turns it back, and the mover chatters (Kinetra-Lab#411: 827 of 1,364 waiting mover-seconds).
- **Why `edge` failed.** `SteerAvoidance::edge` (#185) turned the desired velocity onto the edge of the velocity obstacle of the obstacle met first, and of that obstacle alone. In i4sim it steered movers straight into the corner a second neighbor formed, where they stood: waiting ×11.

**Goals:**
- The escape, including its look ahead and its choice of obstacle, with each update's change of velocity bounded at what just clears the widened bounds, so that one update does not overshoot the edge.
- No turn back between updates beside a fixed neighbor.
- No steering into a corner.
- The same path at 200 and 1600 steps per second.
- Scaling by powers of two bit for bit.
- The default unchanged.
- `edge` removed.

**Non-goals:** turning it on in Lab; `priority_steer`, `tangent_steer` and `reciprocal_steer`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Setting | `SteerAvoidance { escape, bounded_escape }`, default `escape`; `edge` removed | No one uses `edge`: Lab's switch for it was removed. The enum keeps its name and its default |
| The update | The velocity after an update is `limited(velocity + acceleration · Steering::step, max_speed)`, as `integrate_velocity` gives it. `step` must be positive under `bounded_escape` (it throws otherwise). `reciprocal_steer` passes its `dt` | The bound is per update, so it needs the update's length. `step` is the field `Relaxation::exact` already reads |
| Cut the escape | On a hit, the escape's acceleration is cut to the share at which the velocity after the update just clears the met obstacle: its ray misses the widened bounds within `lookahead`. On or inside the bounds, where every ray meets them, the share at which it no longer closes in on their nearest face. The escape stays whole where the agent's own velocity is clear already (a look ahead along the desired velocity below `travel_speed`) or where the whole update does not clear it | The coordinator's rule. Inside the bounds, "just clear" does not exist. Without the face rule, the escape there would push away at 400 mm/s and chatter at the clearance instead |
| **Cut seek too** (beyond the brief) | Without a hit, seek and separation are cut to the share at which the velocity after the update still clears every obstacle's look ahead | Measured: with only the escape cut, seek steps a whole capped update back into the cone after each cut escape, and the mover runs half a step inside the edge. That bias grows with the step: paths at 200 and 1600 steps per second came 14 to 100 mm apart (escape: 4.0 to 7.2 mm), and the clearance dropped to 1.1 mm. With seek cut as well: 3.2 to 5.0 mm, and the clearance held at 2.00 mm. No update crosses the edge in either direction |
| No steering into a corner | The escape is also cut for every other obstacle that it would carry the velocity into (the same test as for seek) | The escape answers the obstacle met first alone, just as `edge` did. In the corner case it turned away from one neighbor into the other. Now it stands instead |
| How a share is found | Halving [0, 1] 24 times (`clear_share`) | Along a line of velocities, those that meet an obstacle's look ahead form one interval, because the velocities whose ray meets a convex box within the horizon form a convex set (the same holds for "closes in on a face"). The shares are pure numbers, so the result scales bit for bit. Cost: one more look ahead per obstacle per update, and 24 for each obstacle whose edge the update would cross |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No turn back beside a fixed neighbor | `kinetra_convergence`: `the bounded escape never turns back between updates beside a fixed neighbor, where the escape does`. i4sim's traced episode: 11 mm short of a goal that lies in a fixed neighbor's widened bounds, 9 mm ahead, at 54 mm/s. The escape turns back 199 times in a second at 200 steps per second; the bounded escape 0 at 200, 400, 800 and 1600 and rests ≥ 1.99 mm from the neighbor. The four passing scenes have no across-side reversal at any step | Targeted |
| The corner case | `the bounded escape does not steer into a corner between two neighbors`: i4sim's scene (8640x4800, seed 32, tick 23,531): 138.5 mm movers, desired velocity (263, 302) mm/s, a standing neighbor 0.19 mm above over its full width, a parked one to the lower right at offset (−138.549805, 138.499023), i.e. x-gap 0.05 mm and 0.001 mm inside touching on y. Both neighbor orders, at 200 and 1600, over 0.2 s: the bounded escape never comes closer to either, and SAFETY STOP (`clear_box_move`, gap 0.05, flush 0.001, `FlushExit::at_touch`) cuts none of its moves. With the parked one listed first, the escape runs into the neighbor above and gets cut | Targeted |
| Convergence 200 vs 1600 | `the bounded escape takes the same path at 200 and at 1600 steps per second`: the passing scenes within 5.5 mm every 1/200 s (measured 3.2 to 5.0), clearance ≥ 1.99 mm against a body that does not steer. In front of the fixed neighbor it rests in the same place at every step (within 0.01 mm), where the escape's ends lie more than 5 mm apart | Targeted |
| The cuts themselves | `kinetra_behavior`: the escape is cut along itself to a share in (0.05, 0.95), after which the look ahead just misses (and meets at 0.999 of it); seek is cut where the whole update would turn into a box's look ahead; two head-on movers are mirrored; validation (unknown value, zero `step`) and overloads agree | Targeted |
| Powers of two | `kinetra_scaling_motion` and `_relative`: a fixed box, a turned box, a moving circle, inside the widened bounds, and a seek cut, each cut, plus two agents head-on over 120 updates, at 2^-2, 2^3, 2^10 bit for bit | Targeted |
| Default unchanged | Every suite; `steer_forces` under the default from `main` against this branch on 2,000,000 random scenes | Full |

## What and why

- **`steering.h`**: `SteerAvoidance::bounded_escape` in place of `edge`, with its contract. `Steering::step` is also read by `bounded_escape`. `travel_speed` is read again under every avoidance. `SteerForces` describes the cut parts.
- **`steering.cpp`**: a refactor commit first moves the look ahead into `widened_extent()` and `looks_into()` (results unchanged). Then `edge_velocity`, `velocity_obstacle_edge`, `onto_half_plane` and `squared_distance_to_ray` go. In their place come `heads_into()` (look ahead outside the bounds, closing in on the nearest face inside), `clear_share()` (halving), `escape_share()` and `keep_clear()`, and `nearest_face()`, which is split out of `ray_box`.
- **Tests**: the edge cases are replaced as in the plan. **Docs**: `docs/engine/navigation.md` (the contract, why seek is cut, the measurements), `src/simulation/README.md` (why bounded, why seek too, why not the velocity-obstacle edge; the defaults invariant), `tests/README.md`.

Part of SMB-M87/Kinetra-Lab#244 (step 8). Does not close it.

## Verification

GCC 13.3, `dev` preset.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` (every target, `KINETRA_WARNINGS`) | passed, no warnings |
| `ctest --preset dev -j4 -LE soak` | passed, 864 of 864 |
| The steering row of `tools/verify/impact.md` (`^kinetra_(behavior\|convergence\|polygons\|reciprocal_steering\|scaling_motion\|scaling_motion_relative\|weighted_navigation):`) | passed |
| Default bit for bit: `steer_forces` (seek, separation, avoidance, acceleration, desired, encounter) built from `main` and from this branch, on 2,000,000 random scenes (scales 2^-4 to 2^8, 0 to 3 obstacles of every shape, turned, fixed and moving, both tolerance modes, exact relaxation, rectangular clearance) | identical |
| `clang-format --dry-run --Werror` on the changed sources | passed |
| `python3 tools/check_docs.py`; `check_copies.py --term 'edge avoidance' --term SteerAvoidance::edge` | passed; one intended mention, the README's note on why `edge` went |
| CI (Ubuntu, Windows GCC and Clang, consumer) | see the checks |

Measurements behind the decisions (scratch program, not committed). Largest distance between the paths at 200 and 1600 steps per second, in mm, and the smallest clearance at 200:

| Scene | Escape | Escape cut alone | Bounded escape (this) |
| --- | --- | --- | --- |
| Frontal, fixed box | 4.8 | 36.0, clearance 1.42 | 4.5, clearance 2.00 |
| Grazing, fixed box | 7.2 | 99.7, clearance 1.42 | 3.6, clearance 2.00 |
| Grazing, standing body | 6.5 | 13.9, clearance 1.52 | 3.2, clearance 2.00 |
| Head-on, both steering | 4.0 | 3.9, clearance 1.11 | 5.0, clearance 1.66 |

## Review notes

- **Beyond the brief: seek is cut too.** The brief bounded only the avoidance. With that alone, the convergence goal fails by a factor of 7 to 14 against the escape (table above), so seek is bounded at the same edge. Both cuts are the same rule: no update carries the velocity across the edge of a look ahead.
- **The corner case is the coordinator's scene from i4sim.** With the neighbor above listed first, both the escape and the bounded escape move away down and left. With the parked one listed first, the escape turns up into the neighbor above (contact, cut by SAFETY STOP), and the bounded escape stands. The edge avoidance went right at full speed, into the parked one.
- **Limits.**
  - In a corner, the bounded escape closes in on neither neighbor, but it can stand: it does not search for another way out.
  - The look ahead and the escape velocity are still the escape's. On the grazing fixed box it takes the long way over the top at every step, as the escape does.
  - The test of seek's update sees an obstacle only if the velocity at the update's end heads into it. A cone crossed within one update is not seen, but one update's change is far smaller than a look ahead.
  - Two movers that both steer can still come to 1.66 mm of the 2 mm clearance at 200 steps per second.
- **Merge order:** #187 has merged; this one next, then a Lab pull request can add the switch.

https://claude.ai/code/session_01PNJvEpDLJU71nMoBriz5Xf

---
_Generated by [Claude Code](https://claude.ai/code)_
