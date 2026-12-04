# fix(simulation): the bounded escape slides instead of standing and shares the correction

*Pull request [SMB-M87/Kinetra#189](https://github.com/SMB-M87/Kinetra/pull/189), merged 2026-12-04 from `fix/bounded-escape-freeze`.*

Step of *Optimization 2* (SMB-M87/Kinetra-Lab#244), after #188. It fixes the two faults that made `SteerAvoidance::bounded_escape` wait more than the escape in i4sim's Improved profile, and more the finer the step. The default escape keeps every result bit for bit.

## Problem

In i4sim, at every step the bounded escape waited longer than the plain escape, and the gap grew with finer steps: at 1600 steps per second, 303 against 5.5 goal-hours, and 23 to 38 of 150 runs ended with stuck movers. There were two causes:

1. **It froze within the clearance.** A mover within a neighbor's clearance (gap under 2 mm; SAFETY STOP allows down to 0.05 mm) had seek and the escape cut along their whole line, to the share just before an edge that already lay behind it. That share was zero. In i4sim (4320x2400, seed 1, 1600 st/s, t = 225.7 s), a mover lay flat against the wall `y = 0` between a standing neighbor 1.969 mm to its left and a parked one 0.05 mm to its right, with its goal past the left neighbor. Its acceleration was (0, 0), and it stood for seconds. The repro here reproduces this: the mover never moves.
2. **A period-2 dance.** Each of two movers within each other's clearance corrected as if the other kept the velocity it had the update before. Both overshot the edge together, both saw the way clear, and both turned back, so the acceleration changed sign every update at a·dt (i4sim t = 139.4 s, movers 4 and 8). In three such crossings here, the bounded escape turned back 121 to 1,255 times, more the finer the step.

While fixing these, two more step-dependent waits showed up, which the coordinator's time-to-pass test would catch:

3. **Coasting at the edge.** From a standstill, the look ahead runs along the desired velocity. The escape ends once the mover is faster than `travel_speed`. After that, seek is cut at the edge, and the mover coasts along the obstacle at the speed that last update gave it: 43 mm/s at 1600 st/s, faster at 200. Two movers that start head-on, 2 mm apart, reached their goals after 2.4 s at 200 st/s and 3.2 s at 1600.
4. **Drift along a neighbor that holds the goal.** In i4sim's traced chatter scene (#188), the bounded escape did not rest as #188 described. It slid along the neighbor at 55 mm/s, as fast at every step, which is why #188's "same place" check passed.

**Goals:**
- Never freeze while a way is free.
- Document and test the wedged case.
- No sign change of the acceleration between updates in a crossing.
- The same time to pass at 200, 400, 800 and 1600 st/s.
- #188's tests still pass: corner, no turn-back, 200 vs 1600 path, powers of two.
- The default stays bit for bit.

**Non-goals:**
- Turning the bounded escape on in Lab.
- The other steering functions.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Within widened bounds | An update loses only the part that closes in on the nearest face, and keeps the rest (`slide_along_faces`). The escape there aims away and along: first the side the mover moves along faster than `travel_speed`, else the target's side of the obstacle, else the escape's side. If a third body closes that side, it takes the other. | Cutting the whole line stopped the mover. `steer()` does not see walls, and the escape's side, kept relative to the goal, pointed into the wall in the i4sim scene. The target's side as seen from the agent would flip each update for an agent level with its target, so it is taken from the obstacle's center. |
| **Dance against moving neighbors (item 2): which option** | **RVO's reciprocal share.** Against a non-`fixed` obstacle, every test (cut, slide, edge) uses `2·v' − v`, so each mover takes half of the correction. | Tested both ways. Without the reciprocal share, the crossings still turn back 2 to 24 times at 200 st/s, and the head-on paths of the convergence test part by 7 mm between 200 and 1600 (limit 5.5). With it: 0 turn-backs and 3.2 mm. The other option, a neighbor velocity that does not depend on its last reaction, cannot be built in `steer()`: a `Body` holds only its current velocity. A neighbor that does not steer leaves the agent half the remaining correction each update, which still closes in on the edge without crossing it. |
| Cut at an edge keeps the part along it | Seek: cut, then the rest projected onto the edge (both ways), then cut again. Escape: only the part that speeds it up along the edge. | Without this, a mover beside a neighbor could not speed up or turn along it, and it kept the speed it reached the edge with, which depends on the step. If the escape also slid backward along a cone side, it turned movers back (1 to 4 turn-backs per scene). The edge is the face the look ahead just reaches at the horizon, or the relative velocity when it grazes a corner first. |
| Around a blocked goal (item 3) | An obstacle that the desired velocity's look ahead meets, while the agent's own is clear, is passed along the face the agent lies in front of, at `max_speed`. The aim keeps the agent's velocity toward the face. Within one look ahead of the end of a still obstacle's face, it holds its speed. | Without this, the coasting above. Using the entry face of the look ahead instead flipped between two faces at a corner. Turning the toward-face part away made seek turn it back once the goal cleared, again and again at that boundary (up to 49 turn-backs). Speeding up just before a corner gave one turn-back in the grazing scenes. |
| Goal within an obstacle's widened bounds (item 4) | That obstacle is never passed around. From outside its bounds, its escape only stops the closing-in. From inside, the mover still leaves. | The goal cannot be reached past it. The escape away and along slid the mover along the face, away from its goal. In i4sim's own dump of case 1, the goal lies under the neighbor 1.969 mm away, and resting there kept the mover in that neighbor's way. |
| Escape cut within the clearance | It stops only the closing-in, and keeps the escape's part along the face whole. | In the dump, the neighbor creeps closer at 0.026 mm/s. Cutting the escape along its whole line shrank it to that creep, and the mover stood. |
| Default | Unchanged | Same structure. Compared on 2,000,000 random scenes against `main`. |

How an update decides, under `bounded_escape`:

```mermaid
flowchart TD
    A[look ahead along own velocity, or desired below travel_speed] -->|meets obstacle| B{agent within its widened bounds?}
    A -->|clear| C[look ahead along desired, skipping obstacles that hold the goal]
    C -->|clear| S[seek: slide along faces, cut at first edge, slide along it, cut again]
    C -->|meets| R[around: along the facing face at max_speed, keep velocity toward it]
    B -->|no, goal within its bounds| G[stop closing in]
    B -->|no| E[escape away + along, cut at exit, forward along edge]
    B -->|yes| I[escape away + along the chosen side; slide along faces; other side if closed]
    R --> K[keep_clear against every obstacle, reciprocal against movers]
    E --> K
    I --> K
    G --> K
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Case 1 from i4sim's dump | `i4sim's mover within the clearance of the neighbor on its goal leaves it`: the exact state of tick 361,120 (three neighbors, goal under the left one), velocities converted to 200 to 1600 st/s. Over 0.5 s it comes free within 20 ms (measured 10 to 11), never gets closer to either neighbor in whose clearance it starts, gets no cut from SAFETY STOP, and rises over the neighbor. | Targeted |
| Case 2 from i4sim's dump | `i4sim's two dancing movers stop turning back between updates and pass`: movers 4 and 8 of tick 27,880, with the third mover and mover 4's wall, at 200 to 1600 st/s. After the first 20 ms (the first correction of the velocities the dance left them), there are 0 turn-backs in a second; they keep more than 1.7 mm apart (1.77 at the start); mover 4 ends below mover 8. | Targeted |
| Case 1: never freeze while a way is free | `kinetra_convergence`: `the bounded escape leaves the clearance between two neighbors instead of standing`. The i4sim scene: 113 mm movers, a standing neighbor at a 1.969 mm gap, a parked one at 0.05 mm, the wall as i4sim's border stop, desired velocity (−399.7, 16.2). Both neighbor orders, 200 to 1600 st/s. It comes free within 20 ms (measured 10 to 11.3), never gets closer to either neighbor, gets no cut from SAFETY STOP, rises over the standing neighbor and passes it. | Targeted |
| Wedged | `the bounded escape stands where neighbors within the clearance close every way out`: neighbors on four sides within the clearance. Acceleration is exactly zero at every update, and the position does not change. | Targeted |
| Case 2: no dance, they pass | `two movers within each other's clearance pass without turning back between updates`: three crossings of i4sim movers that stand 0.5 to 2 mm apart (head-on, diagonal, side by side), 200 to 1600 st/s. Zero updates where either acceleration turns against the one before (both beyond a quarter of the cap). They pass, arrive, and never get closer than their start. The escape turns back more than 50 times in each. | Targeted |
| Waiting does not grow with a finer step | `the bounded escape takes no longer to pass or to leave the clearance at a finer step`: time to pass within 10 ms of 200 st/s's at 400, 800 and 1600 (measured: 6 ms apart at most). Time for case 1 to come free within 5 ms (measured 1.3). | Targeted |
| #188's tests | Unchanged and passing: corner (both orders), no turn-back (traced chatter and the four passing scenes), path at 200 vs 1600 within 5.5 mm (now 1.1 to 3.2), powers of two | Targeted |
| The cuts and new parts | `kinetra_behavior`: the escape's away part is cut to a share while its part along the face is kept; seek is cut toward the box and kept along the edge; the way around a blocked goal (at the cap; held near the end of the face); the stop before a goal within the bounds. #188's two cut tests are rewritten for the slide; the first one's original target now leads to a way around. | Targeted |
| Powers of two | `kinetra_scaling_motion` and `_relative`: also the slide between two boxes, the way around, and the goal within | Targeted |
| Default unchanged | `steer_forces` (every field and the encounter) plus `steer`, built from `main` and from this branch, on 2,000,000 random scenes (scales 2^-4 to 2^8, 0 to 3 obstacles of every shape, turned, fixed and moving, both tolerance modes, exact relaxation, rectangular clearance, separation): hash `4e322c21e92781c7` from both | Full |

## What and why

- **`steering.cpp`**:
  - New: `tested_velocity` (the reciprocal share); `slide_along_faces`; `edge_direction`, `slid_along_edge`, `ahead_along_edge` and `line_cut` inside `keep_clear`; `chosen_side`, `facing_face` and `around_velocity`.
  - The bounded branch moved out of `steer_validated` into `bounded_avoidance`.
  - `look_ahead` is a lambda, so it can run a second time along the desired velocity.
  - The default path computes the same expressions in the same order.
- **`steering.h`**: the contract of `bounded_escape`, and what `SteerForces::avoidance` and `encounter` say under it.
- **Tests**: as in the plan.
- **Docs**:
  - `docs/engine/navigation.md`: the contract, why each part is there, and the measurements.
  - `src/simulation/README.md`: the design notes.
  - `tests/README.md`.

Part of SMB-M87/Kinetra-Lab#244. Does not close it.

## Verification

GCC 13.3, `dev` preset.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` (every target, `KINETRA_WARNINGS`) | passed, no warnings |
| `ctest --preset dev -j4 -LE soak` | passed, 872 of 872 |
| Default bit for bit: 2,000,000 random scenes, `main` against this branch | identical hash |
| `clang-format --dry-run --Werror` on the changed sources | passed |
| `python3 tools/check_docs.py`; `check_copies.py --term 'bounded escape' --term bounded_escape` | passed; every hit was read and is current |
| CI (Ubuntu, Windows GCC and Clang, consumer) | see the checks |

Measurements (scratch programs, not committed), on i4sim movers at 200 / 400 / 800 / 1600 st/s:

| Scene | Before (bounded escape on `main`) | After |
| --- | --- | --- |
| Case 1, i4sim's dump | never moves (in i4sim: 7.6 s) | free after 10 / 10 / 11 / 11 ms, waits over the neighbor that stands on its goal |
| Case 2, i4sim's dump: turn-backs in the second after the first 20 ms | 178 / 367 / 701 / 1,341 | 0 everywhere; they pass each other |
| Case 1 with the goal beyond the neighbor | never moves | free after 10 / 10 / 11 / 11 ms, over the standing neighbor |
| Crossing head-on, 2 mm apart: turn-backs, time to pass | 139 / 269 / 470 / 984; 0.56 s | 0 everywhere; 0.29 / 0.29 / 0.29 / 0.28 s |
| Crossing diagonally, 1 mm apart | 145 / 221 / 585 / 1,175; 0.33 to 0.35 s | 0; 0.135 to 0.136 s |
| Crossing side by side, 0.5 mm apart | 121 / 325 / 613 / 1,255; 0.68 to 0.69 s | 0; 0.237 to 0.240 s |
| Passing scenes of #188, path 200 vs 1600 | 3.2 to 5.0 mm | 1.1 to 3.2 mm, clearance ≥ 2.0 mm against bodies that do not steer |
| Traced chatter (goal inside a fixed neighbor's clearance) | drifts along the neighbor at 55 mm/s | rests at x = 6.98, 2 mm from it, at every step |

## Review notes

- **Beyond the brief**, each needed for the time-to-pass goal and the existing tests:
  - the slide along an edge;
  - the way around a blocked goal;
  - the stop before a goal within the clearance.

  They are all part of `bounded_escape` alone.
- **Choice for item 2:** the reciprocal share (see *Decisions*).
- **i4sim's dumps** (from the Lab worker, on Kinetra 326e10a with Lab's `feat/bounded-escape`): both cases are tests with the exact state. The tests stand in for i4sim's border step with a velocity clamp toward the wall, and leave out priority steering's collision force, which is zero at these gaps. Case 1 in the dump differs from the brief: the goal lies under the neighbor, not beyond it. That led to the two refinements in the last fix commit.
- **steer() does not see walls.** Case 1 passes because the target lies on the free side of the standing neighbor. A target exactly level with that neighbor's center falls back to the escape's side, which can point into a wall that only the caller knows about.
- **Limits:**
  - Out of the clearance in case 1, the paths at 200 and 1600 st/s round the far corner differently. A second later they are up to 28 mm apart, though they come free at the same time.
  - The escape answers the obstacle met first alone. The cut of every other obstacle stops only an update that turns into its look ahead, not one that already heads into it. In case 1's dump, once over the neighbor and making for its goal, the mover came within 1.66 mm of it at 200 st/s and 1.88 mm at 400, and SAFETY STOP cut one move beside the fixed mover beyond it at 200. At 800 and 1600, neither happens. The test checks the first 0.5 s, the way out.
  - The case 1 test stands in for i4sim's border step with a clamp on the velocity toward the wall.
- **Merge order:** this one only. A Lab pull request can then switch i4sim's Improved profile over and measure the goal-hours again.

https://claude.ai/code/session_01PNJvEpyeoiZKYwbfk5LiSF

---
_Generated by [Claude Code](https://claude.ai/code)_
