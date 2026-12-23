# feat(simulation): pure pursuit keeps a waypoint until the way on is clear

*Pull request [SMB-M87/Kinetra#890](https://github.com/SMB-M87/Kinetra/pull/890), merged 2026-12-23 from `fix/1561-pursuit-keeps-needed-waypoint`.*

## Problem

`kinetra::pursuit_target` drops a waypoint once it lies within the look-ahead and the walker is past it in the direction of the next leg. It never asks whether the walker can reach that leg. A walker beside a wall, whose route first steps back to get around it, loses that step at once and pushes against the wall: Dotio's enemies do this (SMB-M87/Kinetra-Lab#1561).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the walker learns what is clear | An overload of `pursuit_target` and of `pursuit` that takes the `ClearTest` which `shortcut` and `smooth_path` already use | A call without the test is unchanged: its result stays the same bit for bit (Demo uses it) |
| When a passed waypoint is dropped | When the way from the walker to the *next waypoint* is clear, or when the waypoint moves past it (next row) | After the drop the walker heads straight for a point it can reach |
| What happens to a passed waypoint whose way on is blocked | It moves to the nearest point of the route, on any leg that starts within the look-ahead along the route, that lies within the look-ahead of the body and that the body can reach. Without such a point it stays | Left where it was, it can hold the walker: the look-ahead then ends at the walker itself. Moving it along its first leg only (the first version of this change) held bodies on dense curves, up to 1,486 of 2,444 trips |
| When the body can reach a point | When the way to it is clear, or when the body stands on it (within 1/1024 of the look-ahead) | A body that touches a wall gets "blocked" for every way, its own position included |
| What happens when the route comes back to the body within the look-ahead | The part in between is skipped: the walker goes on from the place where the route is back at it. This needs a later leg that passes within 1/64 of the look-ahead of the body, and a way there that it can reach | Otherwise the look-ahead ends around the body itself, and the body stands still or swings there for good. Plain pursuit does, and still does. A rule for the exact spot is not enough, because a moving body steps over it |

Where every way is clear, both overloads agree bit for bit, with two exceptions: a route that comes back to the body within the look-ahead, where the overload with a clear test skips the loop (0.03 % of 3.3 million random calls); and a route whose points lie closer together than 1/64 of the look-ahead, where a waypoint just ahead can go a little early. The reviewer measured the second: with points 1 unit apart and a look-ahead of 100, the target differed in 439 of 14,114 calls on Catmull-Rom curves and 13 of 13,554 on fillets, by at most 0.62 units; with points 10 or 50 units apart it never did.

The clear test runs for a passed waypoint, for the points a blocked one could move to, and for a place where the route is back at the body. An update in the middle of a leg costs no clear test.

**Each case makes progress, or has a named limit**

| Case | What the walker does |
| --- | --- |
| The waypoint is not passed | It heads for the point one look-ahead along the route |
| Passed, the way on is clear | The waypoint goes |
| Passed, the way on is blocked | The waypoint moves to the nearest point of the route that the body can reach. Without such a point it stays, and the walker heads back to it |
| The route comes back to the body within the look-ahead, also to a waypoint the body stands on | The loop in between is skipped |
| The same, with a longer loop | The loop is walked: the look-ahead runs around it ahead of the body |
| The same, with a wall between the body and the way back | The loop is walked; it leads around that wall |
| A body with momentum, or with steps longer than the distance to the look-ahead point | As above. A body that swings around the spot also comes to the side where the loop is closed, and there the loop is skipped. Exception, measured by the reviewer: a mover that always takes a full step of 3 or 7.3 units, however near its target is, was lost in 158 of 57,600 trips through narrow hairpins, small loops and dense circles (plain pursuit 31,649); movers that slow down or have momentum lost none |
| The rest of the route is shorter than the look-ahead | It heads straight for the goal and stays there |
| The body's own place is blocked for the clear test | Limit 2 |
| A wall lies between the body and the look-ahead point | Limits 1 and 3 |

**Three limits, for every caller**

1. **The look-ahead must be shorter than the walls are thick.** The look-ahead point itself is not tested, so with a longer one it can lie behind a wall, and the body is pressed against that wall, as with plain pursuit. With cells of 100, a look-ahead of 250 lost 19 of 896 random trips (plain pursuit 166) and one of 400 lost 421 of 896 (plain 450).
2. **The clear test must be narrower than the narrowest passage on the route.** The width of the test decides, not that of the body. A test as wide as the passage blocks every way there, also from the body's own place, and only a point within 1/1024 of the look-ahead still counts as reached. Cells of 100, six kinds of movement, lost with the clear test (plain pursuit loses none of these):

   | Body, half width | Clear test, half width | Look-ahead 30 | 50 | 100 |
   | --- | --- | --- | --- | --- |
   | 20 | 50 | 81 of 3,948 | 14 of 4,110 | 24 of 3,918 |
   | 50 | 50 | 7 of 4,152 | 1 of 4,014 | 0 of 4,056 |
   | 45 | 49.5 | 0 of 3,960 | 0 of 4,038 | 0 of 3,846 |

3. **A walker that is pushed off its line after a waypoint went needs a new plan.** The clear test answers for where the walker stands now. Pushed behind a wall, it can stay there; only the caller can plan again (SMB-M87/Kinetra-Lab#1626 is such a case).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The waypoint around a wall stays, and goes once the way on is clear | `pure pursuit with a clear test keeps a waypoint until the way to the next one is clear` | dev |
| Where every way is clear, both overloads agree bit for bit | `pure pursuit where every way is clear is pure pursuit without a clear test, bit for bit` (random routes that do not come back to the body) | dev |
| The exception: a route that comes back to the body | `pursuit with a clear test never aims at the body itself before the goal`; `pursuit with a clear test skips a loop only where the look-ahead comes back to the body`: a longer loop and a loop around a thin wall stay | dev |
| A moving body is never held where the route turns back | `a moving body on a route that turns back arrives with a clear test, however it moves`: four kinds of movement, look-aheads of 50 to 250, 2,016 trips; the same trips without the test must lose some | dev |
| A waypoint goes only when it is passed and the way on is clear; a moved one lies on the route, no farther from the body | `pursuit drops a passed waypoint when the way on is clear, and only then`, on all seven methods | dev |
| A leg that grazes a wall does not hold the walker | `a body beside a leg that grazes a wall goes on along the leg` | dev |
| Dense curves hold no body | `a body in open space around one corner arrives on every smooth curve with a clear test`; `a clear test never keeps a body from a goal it reaches without one, on any smoothing` (look-ahead of one cell) | dev |
| A body that touches the walls of its corridor | `a body with no room to spare and with momentum arrives with a clear test` (look-ahead of one cell) | dev |
| The scaling the module promises | `pursuit with a clear test scales by a power of two, bit for bit` | dev |
| Bodies with a radius arrive in random walls, on shortcut and fillet routes | `a body that pursues a smoothed route with a clear test never stays behind a wall`; the same trips without the test must lose some | dev |

## What and why

Part of SMB-M87/Kinetra-Lab#1561

The engine half: a caller can now have a waypoint kept until the way on is clear. Lab's half passes Dotio's grid and the enemy's footprint, and merges after this one.

## Verification

Risk level: Full (`tools/verify/impact.md`: a public header). On `e8782b81`, which has `main` `58122c9a` taken in, unless a row says otherwise.

| Check | Result |
| --- | --- |
| Every headless test of Kinetra, `dev`, soak and slow included | 2,961 selected: 2,954 passed, the 7 Mosquitto tests skipped (not installed) |
| `asan`: `kinetra_path_smoothing` and `kinetra_route_follower` | 53 of 53 |
| `graphics`: `^kinetra_(engine\|scene)_graphics:` | 401 of 401 |
| Walks over open ground that turn back, look-ahead 20 to 250, six kinds of movement, one to 13 units a step | 0 of 150,000 lost; plain pursuit loses 9,144 |
| One to three joined trips in random walls, look-ahead 30 to 100, clear test narrower than the passage | 0 of 47,310 lost; plain pursuit loses 1,626 |
| 20,272 single trips, look-ahead 50 and 100, four kinds of movement, seven sizes of body and curve | 0 lost; plain pursuit loses 21 |
| Plain `pursuit_target` against the version before this pull request, 5 million random routes | equal bit for bit |
| Six mutants of the loop rule: no loop skipped, no limit on its length, no clear test, no slack at its end, the first leg counted, a wider tolerance | each fails at least one test |
| clang-format 23.1.5, `check_docs.py`, `check_comments.py`, `check_copies.py` | nothing found |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, 1 skipped, none failed |
| clang-tidy on `path_smoothing.cpp` and its tests | nothing on the changed lines of the source; one warning on them in the tests (`path_smoothing_tests.cpp:1010`, an enum larger than needed). Kinetra has no tidy gate |

A commit of its own (`a9924f6a`) makes `fillet_cut` use Kinetra's `atan2`, `cos` and `sin` instead of the standard library's, which round differently per platform. After it, Lab's recorded Dotio, Demo and Evo results stayed equal (1,486 of 1,486 headless tests).

Not run locally: Windows, the consumer build and the other suites under the sanitizers. CI covers those.

## Review notes

`pursuit_target` is split into small functions that both overloads share: `passes`, `drop_before` and `look_ahead`. Only the overload with a clear test calls `move_to_body` and `skip_loop`.

The rule for a passed waypoint has had three versions. The tester found that the first held bodies on dense curves (`9027b58b`, repaired in `8aebac11`). The reviewer found that the second could hold a body where the route comes back to it; `665385d1` replaces its rule for the exact spot with the one for a loop.

### For the next worker

Limit 2 can be removed with one more condition: let a body whose own place is blocked count as on the route within 1/32 of the look-ahead. In a trial, the trips in that table then lost none. It is left out because no caller in the two repositories needs it, and because it lets a waypoint go without a clear way.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkbonht58W5q25EkGX) · [tester](https://claude.ai/code/session_01PNJvEoA6K8Ug267E2PpcRb) · [reviewer](https://claude.ai/code/session_01PNJvEmGj7qF63M9Tca6DP5) · [manager](https://claude.ai/code/session_01PNJvEnT7xg5CywpPYRkZrG)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEkbonht58W5q25EkGX

Effort: 123.5k tokens written (≈ 190 pages) · 36.3M read · $18.99 at 2026-12 prices, 08:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkbonht58W5q25EkGX","role":"manager","model":"opus","step_model":"opus","written":123533,"read":36268610,"usd":18.99203464,"at":"2026-12-23T08:50:10Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
