# feat(simulation): SteerAvoidance::edge, steer()'s avoidance without the limit cycle (Lab #244, step 8)

*Pull request [SMB-M87/Kinetra#185](https://github.com/SMB-M87/Kinetra/pull/185), merged 2026-12-04 from `feat/steer-edge-avoidance`.*

Step 8 of *Optimization 2: the numerical foundation* (SMB-M87/Kinetra-Lab#244), the Kinetra half of the fix for Improved's waiting gap that Kinetra-Lab#411 diagnosed. A Lab pull request adds the switch to `NumericsSettings`; this one adds the mechanism, off by default.

## Problem

i4sim's Improved profile waits 298 % more and moves 2.1 % fewer products at 200 than at 1600 steps per second (Kinetra-Lab#411). The cause is `steer()`'s avoidance, `src/simulation/steering.cpp`:

- It switches on when a ray along the mover's velocity meets a neighbor's box widened by the clearance, and then aims for a fixed escape velocity at top speed (400 mm/s), in place of seek.
- At 200 steps per second the acceleration cap moves the velocity 120 mm/s per update, more than the 30–60 mm/s of the approach. The velocity overshoots the edge of the ray test, the hit is gone, seek turns the mover back, and the hit returns: a limit cycle every 2–3 updates. At 1600 (15 mm/s per update) the mover slides along the edge.
- Measured in Lab: 827 against 46 waiting mover-seconds in this chatter, more than the whole gap.

**Goals:** an avoidance whose result is continuous across the hit/miss edge of its ray test, so that no update overshoots it; behind a Kinetra setting whose default keeps every result bit for bit; tests for a frontal and a grazing approach, no reversal of the avoidance side between updates beside a standing neighbor, the same path at 200 and 1600 steps per second, and power-of-two scaling. **Non-goals:** turning it on in Lab (the Lab pull request and its measurements); `priority_steer`, `tangent_steer` and `reciprocal_steer`, which do not use this avoidance.

## Decisions

The coordinator chose option (a), projecting the seek velocity onto the edge of the neighbor's velocity obstacle, over (b), limiting the velocity change per update. How (a) is built, each choice measured on four i4sim-sized encounters (120 mm boxes, 400 mm/s, 24,000 mm/s², 0.16 s look ahead, 2 mm clearance) at 200 to 3200 steps per second:

| Decision | Choice | Why |
| --- | --- | --- |
| Setting | `Steering::avoidance`, `enum class SteerAvoidance { escape, edge }`, default `escape` | An enum names both behaviors and leaves room; `escape` is today's code path, unchanged |
| What the look ahead follows | The desired velocity (seek's), not the agent's own; `travel_speed` is not read | The escape's ray follows the velocity it turns, which is what lets an update carry it across the edge. A ray on the desired velocity depends on the positions alone |
| Which edge | The velocity obstacle as an untruncated cone over the widened box; its two legs. Inside the widened box, the half-plane of velocities that do not close in on the nearest face (the cone's limit at the face) | The truncated cone's cap is "slower, so that the box is not reached within the horizon": nearest-point projection onto it stopped a mover in front of a fixed box for good (measured). The look ahead still decides when avoidance starts |
| Leg | The leg nearer to the desired velocity relative to the obstacle; tie to the escape's passing side | Choosing by a velocity that contains the agent's own made a follower behind a leader flip legs every update (measured: ±cap bang-bang for 12 updates at 1600) |
| Onto the edge | The desired velocity turned onto the leg's half-plane, at the desired speed | The nearest point on a leg lying nearly across the desired direction is a crawl (21 % of the speed); the moment the mover rounds the leg's corner then turned a 1 mm lead into 5.5 mm at 400 steps per second |
| Moving neighbors | Reciprocal half share, as RVO: test `2 desired − velocity`, aim for the mean of that turned onto the edge and the own velocity. Fixed bodies take the whole correction | With the whole correction, two movers that steer around each other react to each other's velocity of the update before and swing between on and off every update at 200 steps per second (measured: 17 encounters for one pass). The mean is the full share relaxed over twice `response_time`, so it is step-independent; its fixed point lies on the edge whether the neighbor steers or not |
| Separation | Added to the edge seek as without a hit | The escape replaces separation; keeping it makes the acceleration continuous where the hit begins |

**Behavior of `SteerAvoidance::edge`, for the Lab switch:** once the look ahead along the desired velocity meets a neighbor within `lookahead`, the mover seeks the velocity on the near leg of that neighbor's velocity obstacle instead of the desired one, at the desired speed, sharing the correction half and half with a moving neighbor. The velocity aimed for equals the desired one at the edge of the ray test, so the mover slides along the edge at every step instead of chattering.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Default unchanged | Every existing suite, unchanged, bit for bit (`ctest --preset dev`, 853 cases) | Full |
| Setting validated, overloads agree | `steering avoids by an escape velocity by default and validates its avoidance` (`kinetra_behavior`) | Targeted |
| Continuous across the edge | `edge avoidance is continuous across the edge of its ray test, where the escape jumps`: a box 0.0001 above or below the ray changes the edge's acceleration by 0.0007, the escape's by 12 (the whole cap) | Targeted |
| Frontal and grazing approach | `edge avoidance turns toward the nearer leg, and head-on toward the escape's side`; integrated in `edge avoidance passes each scene in one encounter at the default step, where the escape chatters` (`kinetra_convergence`): frontal and grazing on a fixed box, grazing a standing body, two movers head-on, at 200 steps per second — one encounter, no reversal, clearance kept (≥ 1.9 mm of 2), arrival; the escape starts its encounter 73 to 216 times | Targeted |
| No reversal between updates | `edge avoidance never turns back to the other side between updates at any step`: the four scenes at 200, 400, 800 and 1600 steps per second | Targeted |
| Same path at 200 and 1600 | `edge avoidance takes the same path at 200 and at 1600 steps per second`: within 2.5 mm every 1/200 s (measured 1.1–1.8 mm); the escape 4.0–7.2 mm | Targeted |
| Two steering movers head-on | `edge avoidance lets two movers head-on pass on their own sides, mirrored` | Targeted |
| Power-of-two scaling | `edge avoidance scales bit for bit, alone and integrated` (`kinetra_scaling_motion` and `_relative`): legs of a fixed box, a turned box, a moving circle, inside the widened bounds, and two agents head-on over 120 updates | Targeted |

## What and why

- **`SteerAvoidance` and `Steering::avoidance`** (`include/kinetra/simulation/steering.h`), with the `///` contracts of `Steering`, `SteerForces` and `reciprocal_steer()` updated.
- **`steer_validated()`** (`src/simulation/steering.cpp`): with `edge` the look ahead tests the desired velocity (or `2 desired − velocity` against a moving obstacle), and on a hit `edge_velocity()` picks the leg (`velocity_obstacle_edge()`) and turns the tested velocity onto its half-plane (`onto_half_plane()`). The escape path is the same code as before.
- **Tests** as in the plan. **Docs:** `docs/engine/navigation.md` (the two avoidances, the chatter, `SteerForces`, verification), `src/simulation/README.md` (how it works, the defaults invariant, the test table), `tests/README.md`.

Part of SMB-M87/Kinetra-Lab#244 (step 8). Does not close it.

## Verification

GCC 13.3, `dev` preset.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` (every target, `KINETRA_WARNINGS`) | passed, no warnings |
| `ctest --preset dev` | passed, 853 of 853 |
| `ctest --preset dev -R '^kinetra_(behavior\|convergence\|polygons\|reciprocal_steering\|scaling_motion\|scaling_motion_relative\|weighted_navigation):'` (the steering row of `tools/verify/impact.md`) | passed, 243 of 243 |
| `clang-format --dry-run -Werror` on the changed sources | passed |
| `python3 tools/check_docs.py` | passed |
| `python3 tools/check_copies.py --term 'travel_speed' --term 'escape velocity'` | every hit is current text; `reciprocal_steer`'s list of unused avoidance settings gained `avoidance` |
| CI (Ubuntu, Windows GCC and Clang, consumer) | see the checks |

Measurements behind the decisions (scratch program, not committed; largest distance to 3200 steps per second over the run, mm):

| Encounter | Escape at 200 / 400 / 800 / 1600 | Edge at 200 / 400 / 800 / 1600 |
| --- | --- | --- |
| Frontal, fixed box | 4.9 / 1.7 / 1.6 / 0.5 | 1.3 / 1.1 / 0.3 / 0.3 |
| Grazing, fixed box | 7.6 / 1.2 / 1.2 / 0.5 | 1.2 / 0.7 / 0.3 / 0.1 |
| Head-on, both steering | 4.1 / 1.6 / 0.7 / 0.6 | 1.5 / 0.9 / 0.3 / 0.2 |
| Grazing, standing body | 6.8 / 3.1 / 0.8 / 0.3 | 1.8 / 1.0 / 0.3 / 0.2 |

## Review notes

- **Found while measuring and fixed before the tests:** the truncated cone's cap (stops in front of a fixed box), the full share against a steering neighbor (on/off every update), the leg chosen from the tested velocity (leg flips behind a leader), and the nearest point on the leg (crawl, then a large lead at the corner). Each is a row of *Decisions*.
- **Limits.** Like the escape, the edge avoidance answers only the obstacle its look ahead meets first; it can aim into a second one. Its start is still decided by `lookahead`, so the first update of an encounter turns from seek to the edge at once; that happens once per encounter, as the distance closes. Against a moving body that does not steer, the mean with the own velocity settles at up to `1 / cos` of the turn above the desired speed, within `max_speed`.
- **Whether it closes Improved's gap** is measured by the Lab pull request with the switch on; this pull request proves the mechanism on the encounters above.
- **Merge order:** this one first, then the Lab pull request that records the pointer and adds the switch.

---
_Generated by [Claude Code](https://claude.ai/code)_
