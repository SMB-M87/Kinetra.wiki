# perf(simulation): a faster reservation search and a table that can be kept, with the same routes

*Pull request [SMB-M87/Kinetra#894](https://github.com/SMB-M87/Kinetra/pull/894), merged 2026-12-23 from `perf/246-reservation-search`.*

## Problem

i4sim's planner keeps every mover's route as reservations and plans one route at a time (step 6 of SMB-M87/Kinetra-Lab#246, plan in SMB-M87/Kinetra-Lab#1428). On the largest floor it takes most of a tick's time beside the simulation, and three things in the engine cause that: the route search works out for every edge it sees when that edge is free (187 edges per search, 24 to 25 needed), a table is built anew for every plan because an owner cannot be left out of a question, and every question looks at reservations of all times.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| When an edge is asked | A move waits in the queue at the earliest arrival its distance allows; its place, and then its edge, are worked out only when it is next | The waiting key is never above the true one, so the order in which places are settled stays the same |
| Same routes | Bit for bit, ties included: estimate, node, interval, arrival, then the order in which moves were made | A faster search may not change a plan |
| A kept table | `reserve` and `release` change only the cells of their own reservations; equal shapes are stored once | Before, each call rebuilt the whole index |
| Leaving something out | `ReservationFilter` per question: `ignored_owners`, one flag per owner number (owners past its end count), and `ended_before` (a reservation that ends exactly then still counts) | One table then serves every mover; the default leaves out nothing, so existing calls keep their meaning |
| Which reservations get the exact check | Only those whose time can hold the departure asked for, and again when the departure moves later | The answer is the same first free departure |
| Who is in conflict | `conflicting_owners(owner, filter)`: each other owner once, in rising order, whatever the table's history. It names the same pairs as `conflicts()`, whichever of the two owners is asked | The caller had to ask pair by pair, or for all pairs. Both questions measure a pair in one place and one order, so rounding cannot make them differ |
| What the filter means for the owner asked about | `ignored_owners` leaves out only the *other* owners: a question about an owner whose own flag is set is answered as if it were not. `ended_before` counts for both sides: what the owner itself held before the bound is left out too | i4sim's planner sets the flag of the mover it asks about, because one set of flags serves its route question and this one, and a conflict in the past is of no use to it |
| How far and how late a reservation may lie | **New limit:** points of a segment and of a shape within 1e38 (`max_planning_coordinate`), finite times within 1e300 s (`max_planning_time`); beyond that `reserve` and `conflicts(shape, segment)` throw `std::invalid_argument` before anything changes. A move shorter than 1e-70 s counts as standing at its start, as a move of no duration already did | A shape beyond the limit is refused by `safe_intervals`, `blocked_departures` and `plan_route` too, since they check the shape in the same way. Within these limits the difference of any two reservations fits a `float`, and of any two times a `double`, so what the table accepts can always be compared. Before, two accepted reservations could make every later `conflicts()` throw |
| Extending a roadmap for one question | `Roadmap::remove_last_node()` takes the last node and its edges away; `std::out_of_range` on an empty roadmap | A caller can add a start and a goal and take them away again without a copy |
| A reservation beyond the grid's limits | **Behaviour change:** it is accepted and compared with every question, instead of `std::invalid_argument` "Spatial bounds exceed grid limits" | The old refusal came after the table had changed: the refused reservation stayed in, every later `reserve` threw too, and questions elsewhere found nothing reserved until the owner was released (tried on `origin/main`). The one caller, the planner on Lab's `integration/optimisation-geometry-planning`, does not catch it. Such a reservation now gives the right answer. Points beyond the limit above or not finite, an end before the start, a missing time and a move without end are still refused with `std::invalid_argument`, before anything changes |
| The size of a cell | Each reservation lies in cells of its own size class (a power of four, at least its extent), in at most 2 x 2 of them; a question looks at the classes in use, and goes through a class whole when that costs less than looking up cells | Neither answers nor speed depend on the order of reserving. Before, the first reservation set the size for all: after a small first one, every question compared all long moves |
| What a search keeps per edge | The reservations near it, and the blocked times measured so far; once all are measured, a later arrival there is placed at once. When a place is reached earlier than its first arrival, its edges ask anew | Each edge asks the table once per search. Before, it asked again at every arrival, which made roadmaps with many edges per place slower than `main` |
| Overlap without clearance or margin | **Behaviour change:** reservations that overlap or touch are in conflict for `conflicts()`, `conflicts(shape, segment)` and `conflicting_owners`, also when clearance and margins are all 0 | A caller asks who is in the way, and an empty answer for two movers on one spot reads as "nobody"; `safe_intervals` and the planner already call that spot taken. Nothing changes where a clearance or a margin is above 0, as in i4sim |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Routes stay the same | Against a plain eager search written in the test, on random scenes: ties on whole coordinates and times, a margin per node, an expansion cap | Unit |
| A kept table | After each of 120 random changes: it holds exactly the claims given, and answers like a new table | Unit |
| The filter | Each question against a table without those reservations | Unit |
| `conflicting_owners` | Against all pairs of `conflicts()` | Unit |
| `remove_last_node` | The roadmap before the nodes were added, and adding them again | Unit |
| Very long and very distant reservations | Known answers, in all 120 orders of reserving, and after a release | Unit |
| Many edges per place | Against the plain eager search, on roadmaps where every place is reached many times, with a goal that comes free and one that does not | Unit |
| Reservations of every size | 901 reservations in five orders, three of them after a very small, a point-like or a very long first one that is released: the blocked times are those of each reservation alone, joined | Unit |
| Overlap without clearance or margin | Known answers from all three questions, for discs and boxes | Unit |
| Two equally late moves; leaving at the very edge of a blocked time | Known answers | Unit |
| A goal so far away that its distance swallows the arrival times | A known floor with the goal at 10 to 1e30, and 4,000 random ones to 1e30: no segment of a route is in conflict with the table | Unit |
| Refused input | The table stays as it was | Unit |
| The limits | Reservations at the limits, and moves of 1e-310 s: every question answers, and `conflicting_owners` agrees with `conflicts()`; one step beyond a limit is refused | Unit |
| The owner asked about is ignored by the filter | Known answers, with its own ended reservations left out | Unit |
| Speed | Instruction counts against `main`, by hand. No test in the suite counts work: the public contract shows no counter, and one only for a test was not added | Once, by hand |
| i4sim plans the same | Lab's plan-only tests and a comparison of every plan | Once, in Lab |

## What and why

Part of SMB-M87/Kinetra-Lab#246.

The reservation search and table become faster without changing any route, and gain what a planner needs to keep one table: a filter per question, the owners in conflict with one owner, and a roadmap whose last node can be taken away.

Measured on a shared machine by instruction counts (callgrind), i4sim's planner on the floor `8640x4800`, seed 1, 120 s, with Lab's side of the study (one kept table; not in this pull request):

| Inclusive, millions of instructions | Before | After |
| --- | --- | --- |
| The planner, `Planning::update` | 15034 | 2687 |
| Of which `plan_route` | 10522 | 1909 |

At ba31424e the first commit alone, without a change in Lab, brought the planner to 7053. Times on this machine were too noisy to quote precisely; the study saw the planner's time fall to about a quarter.

## Verification

Risk level: Full (the verify skill's table: `include/kinetra/**` and `CMakeLists.txt`)

On 5f496db0, `main` at 3ee2150a merged in (no conflict, no file changed on both sides): the reservation tests pass, 59 of 59 in `dev` and in `ci`; `check_docs.py`, `check_copies.py`, the tools' tests and clang-format are clean; every check of CI is green, both Windows jobs included.

On 7b2f84e8, the repair of the review's second round; it changes `src/simulation/reservations.cpp` and `tests/reservations_tests.cpp`:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_reservations_tests`, `ctest --preset dev-fast -R '^kinetra_reservations:'` | passed without a warning, 59 of 59; the 2 new tests failed before the repair |
| The same target in the `ci` preset, `ctest --test-dir build-ci -R '^kinetra_reservations:'` | passed without a warning, 59 of 59 |
| clang-format 23.1.5 and `clang++ -std=c++23 -fsyntax-only` with the warnings below, on both files | passed |
| `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --root . --base origin/main`, `check_test_input.py` | passed |
| The 24,000 and the 10,000 questions below, `main` (7d9b383c) against this branch | output equal byte for byte |
| 9,000 random routes with goals to 1e37, start times to 1e17 either way and speeds from 1e-20 to 1e20, against a copy that leaves out nothing by time | equal, bit for bit |
| Every plan of i4sim, five floors, seeds 1 to 3, 60 s, as below | equal bit for bit |
| i4sim's planner, and the reviewer's benchmark on reach 2 and 3, goal free | 2684 (was 2687) and 358 and 1429 million instructions (unchanged) |
| The repair without the new first arrival, and without asking anew | both found by the new tests |

Not run on 7b2f84e8: `clang-tidy`, Lab's plan-only tests, the sanitizers, and what CI runs.

On 18b304cb, which has `main` at 58122c9a merged in. The rows marked * ran on the commit before its last amendment, which differs in one line of a test (`reserve` on a vector):

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_reservations_tests`, `ctest --preset dev-fast -R '^kinetra_reservations:'` | passed without a warning, 57 of 57, the tester's 8 unchanged |
| The same target in the `ci` preset, `ctest -R '^kinetra_reservations:'` in `build-ci` | passed without a warning, 57 of 57 |
| clang-format 23.1.5 `--dry-run --Werror` on the changed C++ files | passed |
| `clang++ -std=c++23 -fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Werror` on the changed sources and tests * | passed |
| `clang-tidy` on the changed C++ files * | no finding in changed lines of `src/` and `include/`; three older ones in `roadmap.cpp`; in the test file, style findings such as an optional read after `REQUIRE` |
| `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`, `python3 tools/check_comments.py --root . --base origin/main`, `python3 tools/check_test_input.py` * | passed |
| `python3 -B -m unittest discover -s tools/tests`, on the merge 010431ab | passed, 799 with 1 skipped |
| 24,000 route and place questions on 6,000 random scenes, and 10,000 on 2,500 scenes with many edges, long plans and places on one spot, `main` (7d9b383c) against this branch * | output equal byte for byte |
| 15,000 random tables with reservations at and near the limits, every question, with the address and undefined-behaviour sanitizers * | nothing thrown, no sanitizer report, `conflicting_owners` and `conflicts()` agree on every pair |
| Every plan of i4sim, five floors, seeds 1 to 3, 60 s, Kinetra 3228e312 with Lab before the study against this branch with the study's Lab * | equal bit for bit |
| Lab's 24 plan-only tests (`kinetra_i4sim_tests -sf='*plan_only_tests*'`, `headless` preset, the study's Lab branch) with this branch in `external/Kinetra` * | passed, 24 of 24 |
| 19 mutations of the repairs, one at a time | 18 fail; one only does work twice and changes no answer. Two others lived at first and led to the tests on two equally late moves and on the edge of a blocked time |

### Speed against `main`

The reviewer's benchmark, on `main` at 7d9b383c, the reviewed head 497d5206 and this branch. The routes' hashes are equal on all three. Instructions in millions (callgrind, one plan or 4000 questions); times are medians of 3 on one core of a shared, busy machine, so only their order of size counts, and were taken before the last fix, which changes the instructions by less than 1 %.

| Scene | `main` | 497d5206 | This branch | Time in ms, in the same order |
| --- | --- | --- | --- | --- |
| 20x20 places, 80 movers, reach 3, goal free | 2457 | 3451 | 1429 | 874 / 1203 / 679 |
| The same, goal taken | 2554 | 3789 | 1691 | 921 / 1768 / 851 |
| Reach 2, goal free | 767 | 736 | 358 | 208 / 197 / 149 |
| The same, goal taken | 791 | 874 | 456 | 214 / 251 / 170 |
| 20x20 places, 40 movers, reach 1, goal free | 2.9 | 0.3 | 0.2 | 1.5 / 0.2 / 0.2 |
| The same, goal taken | 79 | 47 | 34 | 27 / 14 / 15 |
| 40x40 places, 160 movers, reach 1, goal free | 19.5 | 2.1 | 2.0 | 4.0 / 0.4 / 0.5 |
| The same, goal taken | 312 | 101 | 80 | 115 / 42 / 42 |
| 4000 long moves after a small first one, places and departures | 31.3 | 477.6 | 30.3 | 2.8 + 6.1 / 106 + 114 / 3.0 + 6.5 |
| The same after a long first one | 31.3 | 28.6 | 30.0 | 2.8 + 6.2 / 3.1 + 6.6 / 3.0 + 6.3 |
| 64 margins | 5.4 | 5.3 | 5.7 | 1.2 / 1.3 / 1.4 |
| 512 margins | 7.1 | 10.9 | 7.2 | 1.6 / 3.4 / 2.0 |
| 4000 margins | 19.4 | 274.1 | 19.8 | 5.4 / 96.7 / 6.3 |

Two scenes of the author's: long questions among 4000 small parked movers take 309 against 294 on `main` (+5 %, the largest loss found), and 312 against 635 when one long reservation lies among them. i4sim's planner went from 2620 to 2687 (+2.5 %) by the repairs.

Not run: the full `dev` and `ci` suites, the `asan` preset and Windows (CI), the rest of Lab's suites (Lab's own step). CI's `lab` job can fail on its time limit alone (#900, 480 s), which is not from this branch.

### Which mutation each new test catches

- **Route against a plain search:** the time window without the move's duration or cut short at the end, a departure moved only once, ties in reverse, a later arrival taken without queueing again, the larger margin on an edge, the cap off by one, the stay at the last place ignored, a goal that cannot be held.
- **Kept table:** a stale index after a release, a cell left behind, a shape given away while in use, shapes shared that differ in margin, radius or points.
- **Filter:** ignored for places, for edges or for `conflicts`; the bound inclusive; only flag 1 read; owners past the flags left out.
- **Owners in conflict:** no order, duplicates, filter or margin dropped, own ended reservations counted.
- **Last node:** edge count, neighbours, or the empty roadmap forgotten.
- **Very long and distant:** left out of a question, refused, or a very wide question that asks no one.
- **A goal far away:** an earlier arrival that leaves its place's first arrival or its edges as they were.
- **Refused input:** checking while adding.
- **The limits:** a point, a coordinate, a shape or a time left unchecked, a limit set too high, an endless stay refused, a very short move taken as a move.
- **The owner asked about:** its own flag heeded, its own ended reservations counted.
- **Many edges per place:** what was not measured yet forgotten, blocked times lost between two arrivals, half a list taken as the whole, reservations dropped too early.
- **Every size and order:** a reservation missing in one of its cells, or found by its first cell only.
- **Overlap:** not counted without clearance or margin.
- **Two equally late moves:** the first one offered never replaces the one worked out first.
- **The edge of a blocked time:** its first instant counted as blocked.
- **Wider than a float:** bounds beyond `float` spread over billions of cells (found by the random tables at the limits, before the push).

## Review notes

- A tester session added 8 tests at 9b045ee7; its two findings are repaired in bd567f95 and 497d5206.
- The commits follow the study's five patches. Changed while bringing them over: the search's loop is split into `run` and `settle_next`; the time window's slack follows the departure as it moves; `conflicting_owners` returns sorted owners. Together they cost 2 % of the planner's instructions against the study (2559 to 2615).
- The review's findings are repaired in 684e1887 (speed, and the room for shapes in a question) and 26100ad8 (overlap). 18b304cb repairs a fault of 684e1887 itself. The second round's finding, a route through a reservation with a goal about 1e17 away, is repaired in 7b2f84e8.
- A question that sweeps over distances near 1e12 has the rounding of `float` coordinates there (about 1e5); a standing shape that far away is answered right.
- From times of about 1e12 s on, a `double` no longer resolves the time tolerance of 0.001 s, and a route can touch a reservation by one rounding step of the clock. `main` gives the same routes there, bit for bit; left as it is.
- The table keeps the empty cells it once used until it is emptied or cleared, so its memory follows the area visited, not the number of changes.

### For the next worker

- Lab's side is on the local branch `study/246-6b-speed` (not pushed): keep one `ReservationTable`, pass a `ReservationFilter`, use `conflicting_owners` for displaced plans and `remove_last_node` for the start and goal. A filter holds a span: the flags must outlive the call.
- `EagerSearch` in `tests/reservation_table_tests.cpp` is the reference for routes. A change that is meant to alter routes, such as another heuristic, changes it there too.
- The wiki page `engine/fleets/Engine-simulation-reservations.md` does not name the filter, the owners in conflict, the limits, overlap without clearance or the last node yet; that is the writer's at the merge. It should say there what the *Decisions* rows on the filter, on the limits and on overlap say.

Sessions: [manager 3](https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA) · [manager 4](https://claude.ai/code/session_01PNJvEpx3ppsQApc7WixfPR) · [tester](https://claude.ai/code/session_01PNJvEpERY3j7aoAnBQa8UR) · [reviewer](https://claude.ai/code/session_01PNJvEnvaiMQLwuoCTX8ZZv) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: 203.1k tokens written (≈ 312 pages) · 36.2M read · $25.59 at 2026-12 prices, 17:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpx3ppsQApc7WixfPR","role":"manager","written":203124,"read":36235326,"usd":25.59,"model":"opus","at":"2026-12-23T17:18:00Z"} -->

https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA

---
_Generated by [Claude Code](https://claude.ai/code)_
