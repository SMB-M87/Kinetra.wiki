# feat(simulation): RouteFollower keeps a mover's trip along a route

*Pull request [SMB-M87/Kinetra#139](https://github.com/SMB-M87/Kinetra/pull/139), merged 2026-12-01 from `feat/route-follower`.*

## Problem

Every lab keeps a route, a replan timer and an arrival by hand around the stateless `route_target` (`navigation.h`): Demo twice (`Agent::advance_navigation` in `labs/demo/src/world/agent.cpp`, the player's walk in `Scene::steer_player` and `Scene::walk_to`), Dotio in its `Route` with `steering_point` and `follow_target` (`labs/dotio/src/ai/state.cpp`), i4sim in `MotionStep::follow_route` (`labs/i4sim/src/simulation/motion_step.cpp`). The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions) decided on one `kinetra::RouteFollower` that holds the route, the replan timer and the arrival, with the `route_target` policy and the planner as parameters. This is the Kinetra half of step 1 of Demo's lane (SMB-M87/Kinetra-Lab#239) and the first engine addition of #122.

Goals:

- One class keeps a mover's trip (goal, waypoints ahead, time to the next plan, arrival) and holds no rule of an application.
- Demo's two followers can move onto it with the same bits; Dotio's and i4sim's rules fit its parameters, for their later replacements.
- It is public, header-only, documented, and usable by an external consumer.

Non-goals: moving Demo, Dotio or i4sim onto it (Lab's steps, after this merge and the pointer), and the other additions of #122 (stable handles, sleeping bodies, rotated obstacles in avoidance, `steer` with `avoid_collisions`).

## Decisions

The program's decision (a class, chosen over a `RouteState` struct with free functions; planner and target policy as parameters) was settled with the user on 2026-11-30. The shape of the API below is **the author's choice, not yet seen by the user**; it was made so that all three labs fit.

| Decision | Choice | Why |
| --- | --- | --- |
| Planner and target policy | Callables passed with each call, checked by the concepts `RoutePlanner` (`(position, goal) -> std::vector<Vec2>`, empty for no route) and `RouteTargetPolicy` (`(position, std::vector<Vec2>& route) -> Vec2`, erases the waypoints passed) | The follower stores no reference to a `Navigation` or grid, so it is a value type that depends only on `math.h`. Demo passes `Navigation::path` and `route_target`, Dotio its grid search and its reach rule, i4sim `plan_route` and its swept-box rule. Chosen over a follower templated on, or bound to, one planner |
| Arrival | Its own call, `arrive(position)`, which the caller makes before or after `advance()` | Demo's two followers differ in exactly this order: an agent checks arrival first and plans and steers no more in that tick, the player steers by the route and then arrives. One fixed order changes Demo's bits. `arrival_distance` zero never arrives, for i4sim (arrival also needs a low speed) and Dotio (the route's end is its arrival). Chosen over an order flag in the settings |
| Goal after a successful replan | Setting `ReplanGoal`: `kept` or `route_end` | Demo's agent moves its goal to the end of each new route (`goal_ = route_.back()`), the player keeps the goal of its first plan. `follow()` always takes the route's end, as both do at the start |
| Route after a failed replan | Setting `FailedReplan`: `drops_route` or `keeps_route` | Demo replaces the route with the empty plan and targets its own position; Dotio and i4sim keep the old route |
| Replan time | A `float` counted down by subtracting `dt`; a plan when it is zero or less; every plan restarts it at `replan_interval`; infinity allowed | The same arithmetic as Demo's `replan_in_ -= dt`, so the plan falls in the same tick. Seconds or ticks alike. i4sim replans only once a mover is blocked: it calls `advance(position, dt, target)` without a planner and `replan()` when `replan_due()` and its own condition hold. Dotio replans when its target changes cell: infinite interval and `replan()` |
| Starting a trip | Three ways: `follow(position, destination, planner)` plans now and reports failure (the player's `walk_to`), `follow(route)` takes a route the caller planned (Demo's wander legs, Dotio's shelter search), `head_for(goal)` leaves the plan to the next `advance()` and keeps the old waypoints until then (`Agent::retarget`) | Each exists in Lab today |
| Empty route while following | Allowed; `advance()` then returns the mover's own position and does not call the policy | Demo's "failed plans target the current pose", and what `route_target` returns for an empty route |
| `drop_route()` | Forgets the waypoints, keeps goal and time | Demo's dormant agents "preserve goals and timers but discard routes" |
| Settings | `RouteFollowerSettings`, no defaults, fixed at construction, validated | As `StallObservation`: the values are the application's |
| Errors | `std::invalid_argument` for invalid settings, a nonfinite position, goal or waypoint (also one a planner returns) and a negative or nonfinite `dt`, before anything changes; a planner's exception passes through, also before anything changes | The module's rule of validation at the boundary |
| Placement | `include/kinetra/simulation/route_follower.h`, header-only, in `Kinetra::Simulation` | The planner and policy are template parameters; no SDL or OpenGL |

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Following: follow(position, destination, planner) finds a route
    Idle --> Following: follow(route) / head_for(goal)
    Following --> Following: advance() counts the replan time down, plans at zero, returns the target
    Following --> Following: replan() / invalidate() / drop_route()
    Following --> Idle: arrive(position) within the arrival distance
    Following --> Idle: stop() / follow() without a route
```

A follower has a goal exactly while it follows; without one it has no route.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The contract of every call: three starts, replan time, target policy and empty route, both goal and both failed-plan policies, `invalidate`, `replan`, `advance` without a planner, infinite interval, arrival (strict, never at zero), `stop`, `drop_route`, copies | `kinetra_route_follower`, at two world scales, the second at a translated origin | Full |
| Invalid settings and input throw and change nothing; a throwing planner changes nothing | `kinetra_route_follower`: "invalid settings are rejected", "invalid input and a throwing planner change nothing" | Full |
| Demo's two followers fit with the same bits | Two cases that write each follower by hand as Demo does and compare target, goal and route with a `RouteFollower` in every tick, on a real `Navigation` with `route_target`, around a wall, with replans on the way; the agent's goal lies inside the wall so each replan moves it | Full |
| Usable from outside the repository | `tests/consumer/main.cpp` plans, replans and arrives with a planner and a policy of its own | Full |
| Warning-free on GCC and Clang, Ubuntu and Windows | The pull request's CI | Full |

## What and why

Adds `kinetra::RouteFollower` (`include/kinetra/simulation/route_follower.h`): one mover's trip along a route, with its goal, the waypoints ahead, the time until the next plan and the arrival. The planner and the target policy are the caller's callables, and `RouteFollowerSettings` says what a replan does to the goal and what a failed one does to the route, so the class holds no application rule and all three labs can use it. With its tests (`tests/route_follower_tests.cpp`, 21 cases), the consumer check, and the documentation: a *Route following* section in `docs/engine/navigation.md`, the simulation module README, the test maps and the architecture's list of header-only utilities.

Part of #122 (its `RouteFollower` item; the issue stays open for the others) and of SMB-M87/Kinetra-Lab#239, whose Lab half moves Demo's two followers onto it after this merges and the pointer moves.

## Verification

Local, Ubuntu 24.04, GCC 13.3, on `6545ad0` (branch `feat/route-follower`, from `main` at `1bd5404`):

- `cmake --preset dev && cmake --build build-dev`: no warnings under `KINETRA_WARNINGS`.
- `ctest --test-dir build-dev -j8`: 570 of 570 passed, the 21 `kinetra_route_follower` cases among them (2362 assertions).
- `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer`: exit 0.
- `cmake --workflow --preset ci` (Release, `-O3`, warnings as errors, graphics tests with software OpenGL): exit 0, 597 of 597 passed. `cmake --build --preset headless` without warnings and `ctest --preset headless`: 510 of 510.
- `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `tests/route_follower_tests.cpp` and `tests/consumer/main.cpp`: clean.
- `clang-format --dry-run -Werror` on the three C++ files, `git diff --check`, `python3 tools/check_docs.py` (all links resolve in 40 Markdown files): clean.
- Failure evidence: four one-token mutations of the header each fail the suite and were reverted: plan at `< 0` instead of `<= 0` (3 cases fail), arrival at `<=` (2), the `ReplanGoal` test inverted (2), the `FailedReplan` test inverted (1).

The pull request's CI on Ubuntu and Windows (GCC and Clang) decides the Full level. Its first run, on `5c26775`, failed in the `linux` job's full build: GCC 13 at `-O3` reported `-Warray-bounds` on `vector::erase(begin())` in the test's `Reach` policy, a false positive that warnings as errors turn into a failure. The first local verification had built Debug only. `6545ad0` fixes it in the test; the failure was reproduced locally with the `ci` preset before the fix.

## Review notes

- **For the user, before the merge:** the API shape in *Decisions* is the author's choice. The three that carry most are arrival as a separate `arrive()` call, the two replan policies as settings, and the planner and policy as per-call callables instead of stored references.
- The comparison with Demo is against followers written by hand in the test after Lab's code as of Lab `main` on 2026-12-01, not against Demo itself. Demo's own characterization (Lab's safety net) is the proof for the Lab step. An agent's follower does not cover its steering wander or its holding point: `Agent` keeps those, and reads `goal()` before `arrive()` when it holds on arrival.
- Found in review and fixed: `advance()` first subtracted the time and then planned, so a throwing planner left the time changed; it now commits the time after the plan. Float comparisons with integer literals in the tests warned under Clang's `-Wconversion`; they are float literals now. After the first CI run: the test policy `Reach` no longer calls `erase(begin())` (see *Verification*); the header did not change.
- Dotio and i4sim are not moved in this stack, and their rules change with a new recording when they are; this change only shows that their planner, waypoint rule and replan condition fit the parameters.
- Erasing passed waypoints from the front of a `std::vector` is linear in the route length, as `route_target` already does; Dotio's `Route` uses a cursor. Routes are short, so it is left.
- **Merge order:** this pull request touches the same lines as #138 (`SyntheticInput`) in `docs/architecture.md` and `docs/testing.md` (a trial merge reports conflicts in exactly those two files; `CMakeLists.txt`, `tests/README.md` and `tests/consumer/main.cpp` merge cleanly). Whichever merges second merges `main` first and keeps both names in each list. `main` had not moved when this branch was pushed.
- No media changes: nothing a capture shows changes.

https://claude.ai/code/session_01X7aQDDDCapYhzaEWiDf3wp

---
_Generated by [Claude Code](https://claude.ai/code)_
