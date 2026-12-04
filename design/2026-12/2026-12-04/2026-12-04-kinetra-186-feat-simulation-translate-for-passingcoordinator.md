# feat(simulation): translate for PassingCoordinator and RouteFollower (floating origin)

*Pull request [SMB-M87/Kinetra#186](https://github.com/SMB-M87/Kinetra/pull/186), merged 2026-12-04 from `feat/translate-passing-route`.*

## Problem

Step 9 of [Kinetra-Lab#244](https://github.com/SMB-M87/Kinetra-Lab/issues/244) (Optimization 2, [D8: precision far from the origin](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#d8-precision-far-from-the-origin)). Demo's Terrain is to rebase its origin by whole chunks of 32 units mid-run; every point the simulation keeps then moves by `offset = old origin − new origin`. Lab's [#414](https://github.com/SMB-M87/Kinetra-Lab/pull/414) moves Demo's own points at `arrange()` and lists the gap: the passing plans' lanes are world points that `PassingCoordinator` keeps, and a `RouteFollower`'s goal and waypoints are too (#414 works around it with `head_for` + `drop_route`, which costs a replan).

Goals: both parts move their points with `translate(offset)`; a move in any phase of a plan, with exact values, gives every later result bit for bit as a run in the moved frame from the start. Non-goal: `World::shift_origin` — `World` rebuilds its fixed index itself when a fixed body changes, so the caller just moves its bodies.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What moves | Coordinator: every lane entry and exit, every reserved space `Aabb` (min and max), every hold of every active plan. Follower: goal and waypoints | These are the only world points either keeps; ids, mover indices, wait and progress counters (`best_remaining`, `progress_at`, `waiting`, `waiting_since`, `intruded_at`), retry delays, `next_plan_` and the step count are counts, indices or differences of points |
| Plans | `translate` ends no plan and reports no event | A rebase changes no situation; ending plans would change behavior |
| Rounding | One addition per axis, so each point rounds at most once; an exact sum is exact | Bit-for-bit commutation with `step()` on an exact grid |
| Zero | `offset == 0` is an early return; also a single zero component leaves that axis alone | −0 + 0 is +0; a rebase along one axis (the common chunk step, e.g. (32, 0)) must not touch the other axis's bits. Found in self-review, fixed in 29be1c8 |
| Invalid input | Nonfinite offset throws `std::invalid_argument` before any change; nothing else throws | The repository's validation rule; overflow to infinity is the caller's range to keep |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Coordinator moved in every phase equals a run in the moved frame | `a coordinator moved in any phase of a plan runs on as one in the moved frame`: a host on a 1/512 grid, reference R in frame +O from step 0 with O = (1024·32, −3·32), candidate C k steps in the null frame, `translate(O)`, then movers + O. Events (kind, plan, movers, outcome, lanes bitwise), `target()` per mover and `plans()` compared right after the move and after every later step. Scenes: head-on; a crossing mover (waiter, resume, crossing); a creeping mover (wait times out → obstructed → retry delay → re-forms after exactly 30 steps); two parallel pairs whose second plan forms around the first's reserved space. k before formation, approaching, waiting (hold active), crossing, just after the obstructed end; each phase is asserted at k | Targeted |
| Zero offset is a bitwise no-op, also with −0 | A plan with a −0 lane coordinate (world check forces that candidate), `translate` with (0,0), (−0,−0), (−0,0): state and the next 20 steps equal an untouched copy; a rebase (32, 0) keeps the −0 y | Targeted |
| NaN and ±inf throw and change nothing | Three nonfinite offsets, state compared bitwise | Targeted |
| Inexact offset: ≤ ½ ulp per point | Offset (0.1, −0.001) during a wait: every lane point and the hold against the exact double sum | Targeted |
| Follower moved mid-trip equals a trip in the moved frame | Moved at ticks 0, 1, 7, 30, 52 of an L-shaped trip with replans every 4 ticks: goal, route, `replan_in`, targets and `arrive` bitwise per tick; `replan` under both goal policies and a failed replan | Targeted |
| Follower edge cases | Idle follower: no-op; `head_for` without route: only the goal moves, replan stays due; zero, one-axis, nonfinite and inexact offsets | Targeted |
| Public API links for an outside consumer | `tests/consumer/main.cpp` translates both | Full (CI) |

## What and why

Adds `PassingCoordinator::translate(Vec2)` and `RouteFollower::translate(Vec2)` for a floating origin, with the contract in `///` and a new *Moving the origin* section in [navigation](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/navigation.md#moving-the-origin); `src/simulation/README.md` gains the invariant, `tests/README.md` the test map. Part of SMB-M87/Kinetra-Lab#244 (step 9); Demo's use of it follows in Lab.

## Verification

- `cmake --build --preset dev` (all targets, no warnings) and `ctest --preset dev`: 100 % of 860 tests passed, on the final head.
- External consumer, headless: `cmake -S tests/consumer -B <scratch>/build-consumer -G Ninja -DKINETRA_SOURCE=$PWD -DCONSUMER_GRAPHICS=OFF && cmake --build … && ./consumer`: exit 0.
- `python3 tools/check_docs.py`: all links resolve; `clang-format` on every changed file.
- Mutations, each reverted: not moving holds, resetting retry delays, not moving the reserved space and dropping the zero early return each fail the new coordinator cases (the space and retry scenes were added because the first scenes did not catch those two); `point + offset` without the per-axis rule fails the one-axis case.
- CI on Ubuntu and Windows: see the checks of this pull request.

## Review notes

- The commutation holds only when every moved value is exact *and* the pre-move arithmetic gives the same points in both frames; the `///` says so ("as on a grid coarse enough that no coordinate rounds in either frame"). Off such a grid a point computed in the null frame and moved can differ by a rounding from one computed out there — that is what the floating origin avoids, not a property `translate` can promise.
- The exact host keeps its scenes at x ∈ [−32, 0], so the rebase lands below 32,768 where floats step by 1/512, and drives along one axis at a time so braking points stay on the grid.
- Self-review finding: a single zero component turned −0 into +0 on that axis; fixed in the same pull request (29be1c8) with a test.
- Existing tests are untouched apart from the two file headers; every existing case runs as before.

https://claude.ai/code/session_01PNJvEnLena8zd9P1PZfC9v

---
_Generated by [Claude Code](https://claude.ai/code)_
