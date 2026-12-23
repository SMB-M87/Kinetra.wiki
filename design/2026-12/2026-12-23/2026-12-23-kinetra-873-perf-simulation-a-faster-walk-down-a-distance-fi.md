# perf(simulation): a faster walk down a distance field, with the same results

*Pull request [SMB-M87/Kinetra#873](https://github.com/SMB-M87/Kinetra/pull/873), merged 2026-12-23 from `perf/247-distance-field-walk`.*

## Problem

An agent of Demo on a flow field walks down it every tick (`DistanceField::walk`). Every step worked out the same things again: the descent of its own cell and of up to four cells around it, each with several look-ups of whether two cells are joined (a division per look-up), plus a binary search of the goals for each of those cells and three more for a goal within the step.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Whether two cells are joined | All four links in the byte per cell that held two of them | No extra memory, and marching gets faster too: it asks the same question for every neighbour |
| Where the goals are | Two more bits of that byte: a goal is in this cell, a goal is in this cell or one of the eight around it | The goals are searched only beside a goal; no extra memory |
| The descent of a cell | Worked out for every reachable cell at the end of marching | On a field of 45 by 29 it adds about 10 µs to a build and takes about 24 ns off each step of a walk, so it pays from about 450 steps; Demo takes 6000 to 9000 per field. The whole build stays shorter than before, so a field that is hardly walked is no loss |
| Not a table filled on demand | A plain table, written only while the field is built | The class is used through `const` and may be read from several threads; filling on demand would need atomics and a copy constructor of its own to save at most those 10 µs |
| Memory | 8 bytes per cell more (17 to 25), 10 kB for Demo's field | The links and the goal bits alone, without the descents, give 13.8 to 6.1 µs per tick; the descents bring it to 3.9 |
| Same results | Bit for bit, also on a grid one cell wide | See *Review notes* for that grid |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Walks and directions stay the same, bit for bit | A durable test against a plain walk that works out every slope, link and goal on the spot from the grid and the travel times; it passes on the old code and on the new | Unit |
| The same, over many more grids | A throw-away harness that hashes times, directions and walks | Once |
| Demo behaves the same | `runs.csv` of both engines | Once |

## What and why

Part of SMB-M87/Kinetra-Lab#247.

A walk down a distance field takes 28 to 29 % of the time it took, a direction 30 %, and building a field takes 2 to 12 % less. The public functions and their results do not change.

Best of seven, old and new alternately, Release, on a shared machine of four cores:

| Measure | Before | After |
| --- | --- | --- |
| Walks in Demo's Rally, seed 201, timed inside Demo | 15.3 µs per tick | 4.4 µs per tick |
| Walks in Demo's Bottleneck, seed 201, timed inside Demo | 4.9 µs per tick | 1.4 µs per tick |
| The same walks replayed alone, Rally | 13.5 µs per tick, 149 ns per step | 3.8 µs per tick, 42 ns per step |
| The same walks replayed alone, Bottleneck | 4.2 µs per tick, 142 ns per step | 1.2 µs per tick, 41 ns per step |
| `direction`, replayed on Rally's positions | 115 ns | 35 ns |
| Build of one field, inside Demo, Rally / Bottleneck | 268 / 265 µs | 236 / 246 µs |
| Build of a random weighted grid of 20², 45², 100², 300² cells | 43, 342, 2025, 19214 µs | 39, 322, 1951, 18781 µs |
| Whole run of a minute (7200 ticks) in Rally / Bottleneck | 1091 / 307 ms | 1000 / 258 ms |

An earlier trial reported 27 to 30 µs per tick before and 11 to 14 after in Rally, for 33 to 45 µs more per field built. Those absolute times were not seen again here.

## Verification

Risk level: Full (the verify skill's table: `include/kinetra/**`; the header changes only in its private part)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_distance_field_tests`, `ctest --preset dev -R '^kinetra_distance_field:'` | passed, 40 of 40 on 1e75ed04, the tester's three among them |
| The new test on the old implementation | same walks and directions |
| Mutations of the implementation | six of nine fail the new test, a seventh (no rounding margin at a corner) fails an existing one; the other two change no result in any test: they loosen when a diagonal cell counts, where both ways around a corner are open or closed together and a closed corner has no descent to add |
| Hash harness, 24000 random grids (weights to 10000, blocked to 45 %, walls with one gap, six half extents, up to 40 goals, also at the edge, beside walls, outside and unreachable; starts in and off the grid) | equal before and after: times `d43f68be82053d29`, directions `be7979e152c6bd8a`, walks `78ef58386a8c4f3d` |
| Demo at Lab `ef4fe327` against 52c1443f and this branch, seed 201 of `flow-fields-rally.json` and `flow-fields-bottleneck.json`, both variants | `runs.csv` equal without `elapsed_ms` and `ticks_per_second` |
| Clang with the pitfalls' warnings as errors on both `.cpp` files, clang-format, `check_comments.py`, `check_docs.py`, `check_copies.py` | passed; `check_docs.py` without the wiki checks (no `origin/wiki` in this clone) |
| `python3 -B -m unittest discover -s tools/tests` | 8 of 799 fail, the same 8 on `origin/main`: this clone's remote is spelled `kinetra`, and `test_check_docs.py` expects `Kinetra` |

## Review notes

- A grid one cell wide has a fault on `main` (SMB-M87/Kinetra#878) that this change keeps, because it promises identical results: the cell above also counts as the cell to the right, so on a column the travel times are too short (0.71 per cell instead of 1) and a walk leaves the grid sideways. A row is right. `march` keeps it with `upward` and `downward`, `blended` with `width_ > 1`; without those three the column behaves as a row, so the repair is to delete them and add a test. The new test uses grids at least two cells wide, so it does not pin the fault.
- Tested by a tester session (three tests, no fault from this change) and approved by a reviewer session on 1e75ed04.

### For the next worker

- The plain walk in `tests/distance_field_tests.cpp` (`PlainDescent`) is the reference: a later change to how a walk goes changes it there too.
- After the merge Lab only needs its pointer moved; Demo needs no change.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnCYrrNt5sEFfJS8aF) (a step subagent of it) · [tester](https://claude.ai/code/session_01PNJvEmC4aJSJaRVKpvJkjB) · [reviewer](https://claude.ai/code/session_01PNJvEpCQzEDUCd28LnzpdG) · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 145k tokens written (≈ 223 pages) · 23.9 M read · $14.25 at 2026-12 prices, 05:39 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnCYrrNt5sEFfJS8aF","role":"manager","model":"opus","step_model":"opus","written":145239,"read":23902188,"usd":14.25075338,"at":"2026-12-23T05:39:22Z"} -->

https://claude.ai/code/session_01PNJvEnCYrrNt5sEFfJS8aF


---
_Generated by [Claude Code](https://claude.ai/code)_
