# feat(simulation): the bounded escape reads walls, backs off and lets one of two give way (Lab #244)

*Pull request [SMB-M87/Kinetra#190](https://github.com/SMB-M87/Kinetra/pull/190), merged 2026-12-04 from `feat/bounded-escape-walls`.*

## Problem
`SteerAvoidance::bounded_escape` (#188, #189) does not let i4sim's Improved variant converge over step sizes (Kinetra-Lab#244). In a trace at 4320x2400, more than three quarters of the remaining waiting are windows where the escape is active and the mover stands:
- A mover flat against a wall at exactly the clearance of a parked neighbor. The only side along that neighbor runs into the wall; `steer()` does not see the wall, picks that side, and the app's border removes the move (11 s).
- Two movers of 155 and 113 mm head-on in a 240 mm corridor; each turns to its own wall and stands (18 s).

Passing walls as thin fixed boxes failed in Lab: a mover flush along a wall (0.001 mm) lies within that wall's 2 mm clearance and the escape fights it.

Goals, all behind `bounded_escape`, with `SteerAvoidance::escape` and every existing golden bit for bit unchanged: (1) back off where every side is closed; (2) optional walls that only decide which side is closed; (3) a deterministic, order-independent tie-break for two movers head-on.

## Decisions
| Decision | Choice | Why |
| --- | --- | --- |
| API for walls | Trailing `std::span<const Segment> walls = {}` on both `steer()` and `steer_forces()` overloads | Every existing call compiles unchanged; a parameter before `settings` would make `steer(a, t, obs, {})` ambiguous |
| What a wall does | Only closes a side: the agent's AABB swept along the side hits a wall before the end of the met obstacle's face. No clearance, no push; touching or flush is no hit | A mover flush along a wall steers bit for bit as without it (tested) |
| Side closed by a neighbor | Geometrically (sweep into another obstacle's widened bounds before the end of the face) plus the escape: neither speeds the agent along the side nor leaves it moving along it by more than the standing guard; within the bounds the old `> 0` test also holds | The slide leaves a rounding rest (1e-6) along a closed side; `keep_clear` skips an obstacle already headed into, so at 200 steps/s the escape drove a mover 0.6 mm into a block at the clearance |
| Back off | Whole escape straight away from the face, cut only by `keep_clear` against other obstacles | Cut at the edge it only brakes: head-on movers crept to a stand at the clearance over seconds |
| Tie-break | Against a non-fixed neighbor faster than `travel_speed`: lexicographically smaller (pos.x, pos.y, vel.x, vel.y) backs off; the other aims for its desired velocity less the part that closes in faster than the yielder moves away, cut at the edge (reciprocal share) | No identity needed, antisymmetric, so independent of processing order. A standing or fixed neighbor is backed off from, so an idle neighbor never deadlocks the agent |

## Test plan
| Goal or scenario | Check | Level |
| --- | --- | --- |
| Wall + parked neighbor (side of goal runs into the wall) | Without walls never passes; with walls free within 20 ms, never closer than 2 mm, at its goal, at 200/400/800/1600 steps/s | `kinetra_convergence` |
| Wall + parked neighbor + block above (every side closed) | Without walls stands; with walls backs off > 50 mm within 20 ms, never closer than 2 mm | `kinetra_convergence` |
| Head-on, 155 and 113 mm, 240 mm corridor | Without walls never pass; with walls pass within 3 s (2.0 to 2.1 s), never closer than 2 mm, B at its goal, A (smaller x) gives way; Jacobi with swapped order bit for bit identical; sequential in both orders the same mover yields | `kinetra_convergence` |
| Flush along a wall, no neighbor (0 and 0.001 mm off) | Bit for bit as without walls, reaches goal | `kinetra_convergence` |
| Contract | `escape` ignores walls bit for bit; overloads and `steer_forces` agree; nonfinite wall throws; the smaller position backs off at the cap, the other does not | `kinetra_behavior` |

## What and why
`steer()` and `steer_forces()` take optional walls. In `bounded_escape`'s avoidance the chosen side is skipped when closed (wall, other neighbor, or no movement along it), then the other side; when both are closed the agent backs off, or, against a moving neighbor that also may be closed in, only the lexicographically smaller one backs off and the other follows its goal without closing in. Docs: `docs/engine/navigation.md` (contract and measured why), `src/simulation/README.md`, `tests/README.md`, the `///` on `SteerAvoidance::bounded_escape`, `steer()` and `SteerForces`.

Part of Kinetra-Lab#244; the Lab side (i4sim pointer and passing its borders as walls) follows.

## Verification
- `cmake --build --preset dev` for `kinetra_tests kinetra_convergence_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_reciprocal_steering_tests kinetra_polygon_tests kinetra_weighted_navigation_tests`; `ctest --preset dev -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 257/257 passed (impact-table row for `steering.h`/`steering.cpp`).
- The existing bounded-escape tests (out of the clearance, i4sim dumps, standing where neighbors close every way out, same path at 200 and 1600) pass unchanged; the default escape's goldens are untouched.
- `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run --Werror` clean.
- Pending: CI on Ubuntu and Windows (public header: Full).

## Review notes
- Without walls the bounded escape also changes where every side is closed by neighbors: it now backs off instead of standing (the "stands where neighbors close every way out" test still holds: the back off is cut to zero there).
- A dead end against a fixed obstacle now backs off to the edge of the look ahead along the desired velocity and returns, a slow oscillation, where it stood before.
- After giving way, the yielder in the test re-enters the corridor slowly: the test's wall constraint stops it at the corridor's end, and `steer()` is local steering, not path planning.
- The lexicographic order holds while two movers move along a corridor; across a diagonal approach it may flip as they move, which only matters when both are closed in.

---
_Generated by [Claude Code](https://claude.ai/code)_
