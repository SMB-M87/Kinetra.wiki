# perf(simulation): compute blocked departures directly, and no route past an endless reservation, with a margin per node

*Pull request [SMB-M87/Kinetra#844](https://github.com/SMB-M87/Kinetra/pull/844), merged 2026-12-23 from `perf/reservation-intervals`.*

## Problem

i4sim's planner (SMB-M87/Kinetra-Lab#246, step 6a) plans a route in space and time for every mover. On its largest floor that took 5.1 s of planning beside 3.1 s of simulation, with only one plan per goal; the budget allows about 1 s. In a profile, 97 % of the planning was `blocked_interval`: a golden-section search over the departure time that built a Minkowski sum on the heap at every step.

The same work showed a bug: `plan_route` returned a route with an infinite arrival when a standing reservation blocks a move forever.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to find the blocked departures | Directly, exact for rounded corners. The conflicting pairs of travelled time and reserved time form a convex set, so the first and last departure lie at a support point of the grown shape or on one of the four edges of that rectangle | No search, no iteration limit, and no approximation of the corners |
| Rounding to the careful side | Half a `time_tolerance` at both ends | Stays within the documented "at most `time_tolerance`" |
| The grown shape of two shapes | Built once per pair in a search, in a private overload | It was two thirds of what was left; the public interface stays the same |
| `reserve` rebuilding its index | Not changed | At most 16 % of planning after this change, and it would need another interface |
| A margin per node | `RouteRequest::node_margins`, optional; an edge takes the smaller margin of its two nodes | i4sim keeps clearance and braking distance between moving movers, but parked movers stand 5 mm apart, so a parking place needs a smaller margin than the road. One margin for a whole route cannot say that |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Same departures as before | The old search as oracle: random polygons, segments and points with and without a radius; moving, standing, endless, waiting and parallel cases | `kinetra_reservations` |
| Rounded corners are not squared off | A place just outside the rounded clearance is free, just inside is not | `kinetra_reservations` |
| No route past an endless reservation | One edge with a box standing on it; with a way around, that way is taken | `kinetra_reservations` |
| A margin per node | A mover leaves a tight place and keeps the wide margin beyond it; equal margins give the route of the shape's own margin; a wrong count, negative and non-finite margins are refused | `kinetra_reservations` |

## What and why

Part of SMB-M87/Kinetra-Lab#246. A fix, the faster computation, the tester's tests and a fix for them:

1. **fix:** a move whose blocked departures never end is no longer taken. A route with an infinite arrival becomes no route.
2. **perf:** `blocked_departures`, `safe_intervals` and `plan_route` compute the blocked departures directly.
3. **fixes, from the tester's findings:** the sum of two shapes needs no fixed number of corners any more (as a `ConvexShape` it could need more than 128 and then threw), and its edges keep the direction of the input shapes, so corners that nearly coincide hide no conflict.
4. **feat:** `RouteRequest::node_margins`. When it is empty, the default, the shape's own margin counts everywhere, as before.

**What changes in results:**

- The infinite arrivals of commit 1 are gone.
- The ends of a blocked interval move by less than `time_tolerance` (1 ms by default), because the old search rounded by a varying amount.
- A route can arrive much earlier, because the old rounding closed gaps about as short as the tolerance. In 1,600 random dense routes, 95 arrive more than 2 ms earlier (up to 7.8 s) and none later. With a tolerance of 1 µs, old and new arrive at the same time in all of them, within 3 ns.

| `8640x4800`, 120 s, one plan per goal, best of three, alternating | Before | After |
| --- | --- | --- |
| Planning, 522 plans | 5.13 s | 0.34 s |
| Longest planning in one tick | 157 ms | 6 ms |

Plans, failures and their reasons were counted the same before and after.

## Verification

Risk level: Full (public header `reservations.h`). This is a train step, so the local run is the build evidence:

- On `f8d312b1`: `cmake --build --preset dev --target kinetra_reservations_tests` without warnings; `ctest --preset dev-fast -R '^kinetra_reservations'`: 33 of 33. The same 33 pass in the `headless` and `asan` presets.
- On `0d4c635b`, before the last fix: the oracle test with 200,000 trials and another seed, outside the repository: no difference. The committed test runs 3,000.
- Also on `0d4c635b`: two mutations, both caught: a corner radius 10 % too small fails three tests, and removing the infinite-departure check fails its test.
- On `f8d312b1`: Clang syntax check with `-Werror` on `reservations.cpp`, clang-format 23.1.5, `check_docs.py`, `check_comments.py`, `check_copies.py`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 8 of 799 fail on `0d4c635b`, and the same 8 fail on the base. They compare `SMB-M87/Kinetra` with the lower-case URL of this session's clone.
- On `d598e5a3`, outside the repository: 2.16 million random departures with nearly coinciding corners against `conflicts`, none missed; the oracle test with 100,000 trials: no difference; `8640x4800` with one plan per goal takes 0.32 to 0.37 s of planning, against 0.29 to 0.41 s before the last fix (three runs each).
- On `f8d312b1`: a single `safe_intervals` far from every reservation takes 0.07 µs with 100, 1,000 and 2,001 reserved shapes (0.06 µs on the base).
- Taking the larger margin on an edge instead of the smaller one fails the test for leaving a tight place.
- Not run: the graphics and Windows builds.

## Review notes

- The part to check is `blocked_interval` with `line_inside`: whether the four edges and two support points cover every extreme, also when both movers drive in parallel. Then `grown_shape`: whether merging the edges is right for points, segments and parallel edges.
- `ReservationTable` now has a friend, `detail::SafeIntervalSearch`, so that one search can share the grown shapes while queries stay `const` and safe from several threads.

### For the next worker

- The page to update after the train: `Engine-simulation-reservations`, section *When is it safe?*. Its last sentence still describes a search for the lowest point.
- The same page needs `node_margins`: it replaces `shape.margin`, and an edge takes the smaller margin of its two nodes over its whole length, which matters on a map with a sight range.
- If planning must become cheaper still, `reserve` rebuilding the index is the next part.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkQ8LQk5YYzHbQj7bs) · [tester](https://claude.ai/code/session_01PNJvEkYpxeJoVGgDnsAk4w) · [reviewer](https://claude.ai/code/session_01PNJvEotr4gjqv4XXsdKmrJ) · [manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEkQ8LQk5YYzHbQj7bs

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
