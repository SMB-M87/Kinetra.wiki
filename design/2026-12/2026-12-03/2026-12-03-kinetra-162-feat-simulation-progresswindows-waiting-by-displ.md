# feat(simulation): ProgressWindows, waiting by displacement over windows of time

*Pull request [SMB-M87/Kinetra#162](https://github.com/SMB-M87/Kinetra/pull/162), merged 2026-12-03 from `feat/progress-windows`.*

Step 3 of the plan of [Optimization 1](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (SMB-M87/Kinetra-Lab#243). Independent of step 2 (#161): based on `main`, merge in either order.

## Problem

i4sim's `waiting_for_progress()` reads one step's speed. Under Original a mover in a standoff alternates between -80 and 160 mm/s at 200 steps per second while it stands within 1 mm, and never counts as waiting; at the default step the measure misses six sevenths of Original's standing still ([measure](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-i4sim-convergence-checks#why-the-waiting-grows-under-original-the-measure)). A measure that changes with the step cannot judge #244's numerical work. The design replaces it by net displacement over fixed windows of simulated time ([the waiting measure](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#the-waiting-measure)), as a Kinetra mechanism beside `StallDetector`, since all three labs measure waiting or being stuck (D2).

Goals:

- `kinetra::ProgressWindows`: per agent, tumbling windows of T s of simulated time; a window waits when the agent expected progress at every tick of it under one destination and ends it within a distance of where it started it (D7: T = 0.1 s and 1 mm, as the caller's settings).
- It reads no velocity and no step: a body oscillating in place waits at 200, 400, 800, 1600 and 3200 steps per second alike; a body at 11 mm/s never does.
- A goal change ends the window it falls in.

Non-goals: i4sim's, Demo's and Dotio's use of it, and removing `waiting_for_progress()` (Lab, steps 7 and 12; D8 keeps both for now).

## Decisions

The design's decisions D2 (in Kinetra, beside `StallDetector`) and D7 (0.1 s, 1 mm, tumbling, the boundary on the first tick at or after `k·T`) apply. Choices within them:

| Decision | Choice | Why |
| --- | --- | --- |
| The lab's rule | One flag per agent and tick, `expects_progress`, set by the caller (i4sim: an active goal, not held, beyond the arrival distance) | Mechanisms carry no game rule; the conditions are each lab's |
| Goal change | A destination per sample; a window in which it differs from the opening one does not count. A change on the tick that closes a window belongs to the next window | The motion up to the closing tick happened under the old goal; the close reads only the position |
| Time | `now` in seconds, non-decreasing, given as `tick / rate`; a time within 1e-9 windows of a boundary counts as on it | `60 / 200 / 0.1` is `2.9999999999999996`: without the tolerance a boundary slips a tick at most rates (the same device as `TickClock`) |
| Partial windows | A window already open when an agent's observation begins (the first observation off a boundary, an index that joins mid-window) does not count | Its start position is not the window's |
| Threshold | Displacement at or below the distance counts | "Within v·T" |
| Results | Per agent: waiting windows and the current run of them (for the inspector's current and total wait); in total: windows and agent-seconds, kept when an agent leaves | What i4sim's columns and inspector rows read |
| Agents that come and go | As `StallDetector`: indices are span positions; a shorter span ends the indices it leaves out | One convention for both mechanisms |

## Test plan

Every case but the invalid-input one runs in two world frames: millimeters at the origin, and 250 units per millimeter at (-4000, 2500).

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Oscillation in place waits at every step | A body jumping 0.8 mm every tick (160 to 2,560 mm/s per tick) for 10 s at 200, 400, 800, 1600, 3200 steps/s: 100 of 100 windows, 10 agent-seconds | Contract |
| 11 mm/s never waits | 0 windows at each rate; 9 mm/s: 100 | Contract |
| A step that does not divide T | 144 steps/s (14 or 15 ticks a window): the same three results | Contract |
| Boundaries on their tick | A standing body: the count rises exactly on every `rate / 10`-th tick at each rate, through 2 s | Contract |
| Threshold inclusive | 1.0 per window waits, 1.25 does not | Contract |
| A goal change ends the window | Change at 0.55 s: 99 windows, current run 94, at each rate; a change on the closing tick at 0.6 s: 100 | Contract |
| Expected progress at every tick | False on one inner tick, or on a window's opening tick: 99 | Contract |
| Partial windows | Observation from 0.05 s: 99; an agent absent from 2.05 to 3.05 s: 69 for its index, total 189 | Contract |
| Copies, `clear()`, invalid input | A copy runs on alone; `clear()` resets; nonfinite or decreasing input throws and the next window still counts | Contract |
| Public header works from outside | Consumer: a body standing 0.2 s waits two windows | Consumer |
| Nothing existing changes | Every suite on GCC (`ci`) and Clang, warnings as errors | Full |

## What and why

[progress_windows.h](include/kinetra/simulation/progress_windows.h) with its `///` contract, the implementation, `kinetra_progress_windows_tests`, a section [Waiting by displacement](docs/engine/navigation.md#waiting-by-displacement) on the contract page, and the simulation guide, test map, targeted-test table, README and consumer. Additive: nothing existing changes behavior.

Refs SMB-M87/Kinetra-Lab#243

## Verification

| Command | Result |
| --- | --- |
| `cmake --preset ci && cmake --build build-ci && ctest --preset ci` (GCC 13, warnings as errors, graphics on offscreen Mesa) | 775/775 passed |
| Clang 18, Release, `KINETRA_WARNINGS_AS_ERRORS=ON`, headless, `ctest` | 681/681 passed |
| External consumer with `CONSUMER_GRAPHICS=ON` | Builds, exits 0 |
| `tools/check_docs.py`, `tools/check_test_input.py`, clang-format `--dry-run --Werror` on all sources | Clean |
| CI on this pull request (Ubuntu, MSYS2 GCC and Clang) | Pending at push |

Mutations, each run and restored (12/12 again after): no boundary tolerance fails the boundary case, the threshold case and the closing-tick goal change; checking the goal at the close fails the closing-tick case; counting partial windows fails the late-start and leave-and-return cases; ignoring the goal fails *a goal change ends the window*; a strict threshold fails the threshold case; not checking the opening tick fails the expected-progress case; a current run that never resets fails the threshold and goal-change cases.

## Review notes

- **A step longer than the window** closes one window per observation, so the windows it skips are not seen; no lab steps that coarsely (i4sim's coarsest is 0.005 s). Not documented as a promise beyond "closes at the first observation at or after its end".
- **Float positions far from the origin.** The distance compares `float` positions; at 2^20 mm from the origin a float's spacing is 0.06 mm against the 1 mm threshold. The translated frame of the tests is at 4,000 units.
- Lab adopts it in step 7, beside `waiting_for_progress()` (D8).

---
_Generated by [Claude Code](https://claude.ai/code)_
