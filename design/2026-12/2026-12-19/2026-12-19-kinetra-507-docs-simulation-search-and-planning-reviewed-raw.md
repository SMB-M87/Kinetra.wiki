# docs(simulation): search and planning reviewed, raw comments placed (#440 step 3)

*Pull request [SMB-M87/Kinetra#507](https://github.com/SMB-M87/Kinetra/pull/507), merged 2026-12-19 from `docs/440-3-simulation-search`.*

## What and why

Part of #440, step 3 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the search-and-planning sections of `Engine-simulation`, reviewed, with the removed comments of their headers and sources put on the page.

- *Game search* opens with when an application uses exact alpha-beta and when Monte Carlo, and what each guarantees. It gains the `SearchGame` contract as a list, `ZobristKeys`, both searches' settings and results with their defaults, and what a root that has ended returns.
- *Planning in space and time*: units, `Roadmap` and `grid_roadmap` contracts, segments, shapes and settings, closed safe intervals against open blocked departures, the request and the planned route, and who reserves what.
- *Routes of a box among boxes*: `fitting_point`, `shortest_clear_path` and `route_around_boxes` with their options.
- *Cycles of waits*: component numbering and grouping, what the graph holds, and that breaking a cycle is the caller's.
- *Assignment*: matrix layout, result fields, rounding and the tie rule.
- *Pursuit game and retrograde analysis*: constants and defaults, the state, the cycle length, the `RetrogradeGame` concept, the result's encoding and memory, and the numbered state space. A stale sentence ("ordering and evaluating cost a breadth-first search per piece; caching is left until a profile asks") contradicted the distance table and is gone.
- Each of the six sections ends in a *Throws and edge cases* list, as in #506.
- 15 raw files (778 comments) and their 13 blocks in `raw/names.md` are deleted. `.docs-baseline` held no line of this step.

## Decisions

Per raw file, what moved where. "Restates the code" means a getter, a field that repeats its name, a count, or a loop's mechanics; those were dropped.

| Raw file | Moved to | Dropped, and why |
| --- | --- | --- |
| `assignment.h` (28), `assignment.cpp` (17) | *Assignment*: layout, `excluded_pair`, result fields, ties, rounding, throws, transposed solve | The 1-based indices, `owner`/`previous` arrays and the path shift (internals). The cost pair stood there already |
| `box_route.h` (65), `box_route.cpp` (18) | *Routes of a box among boxes*: all three functions, options with defaults, units, thread safety, throws, the clamped-coordinate rule | The internal `shortest_path` template that skips the node check (an implementation choice behind the public contract) |
| `game_search.h` (110) | *Game search*: concepts, value limits, Zobrist keys, settings, result, table policy, root ended, throws, threads | `Entry`, `Outcome`, `Frame` and the deque (internals). The golden-ratio slot hash |
| `monte_carlo_search.h` (96) | *Game search*: settings and results with defaults, playout to the end, reward order, 2^24 draw limit, `visit_log`'s exactness, throws | The series terms and mantissa steps of `visit_log` (its contract is named); `Node` layout; the ±2^60 overflow note (follows from the value limit) |
| `graph.h` (42), `graph.cpp` (18) | *Cycles of waits*: reverse topological numbering, members and offsets, `waits`/`holders`, throws | Tarjan's `order`/`low` and frame mechanics; the counting sort's steps (its effect, a result by the edge set, stood there) |
| `pursuit_game.h` (122), `pursuit_game.cpp` (32) | *Pursuit game*: constants, weights, capture value, state, cycle length, territory comparison, move order, table, numbering, throws | Private members (CSR, strides, `closes_`), `table_distance` (test helper), splitmix64 and key counts (hash internals) |
| `reservations.h` (103), `reservations.cpp` (41) | *Planning in space and time*: units, shapes (64 points), segments, intervals, settings and defaults, request and route, conflicts' order, the 50,000-cell scan, cell size, lazy intervals, tie order, throws, threads | `Point`, `SegmentMotion`, `swept_bounds`, the golden-section and bisection steps (their why stood there) |
| `retrograde.h` (45) | *Pursuit game and retrograde analysis*: the `RetrogradeGame` concept, result encoding, memory, limits and throws | The queue's local types and loop notes |
| `roadmap.h` (34), `roadmap.cpp` (7) | *Planning in space and time*: numbering, idempotent edges, the clearance kept, throws | "Each cell links forward to four neighbors" (loop mechanics) |

**Added after the audit** (a subagent listed what it could not find on the page; second commit). All 11 points held. Ten went in; one is dropped with its reason:

- `reservations`: `reserve` adds to the owner's earlier reservations and `reservations()` keeps the order; `conflicts()` order and owners; cells sized so each bound lies in at most four; the full SIPP tie order; intervals and departures computed lazily. All → *Planning in space and time*
- `pursuit_game`: the territory includes the evader's own vertex; `evaluation()` for any state → *Pursuit game*
- `game_search`: the generation wrap erases for real; `ZobristKeys` copies and threads → *Game search*
- `monte_carlo_search`: a playout to the game's end takes the terminal value; rewards summed in iteration order → *Game search*
- Dropped: `box_route.cpp`'s template without `std::function`, an implementation detail with no effect on a caller

The newcomer check said the page did not say how a cycle of waits is broken. The third commit says it is the caller's, as `WaitForGraph` holds no rule. Its "replan or back off" are examples, not something Kinetra does.

Paragraphs over 1,000 characters in this step's sections, *Box moves* included, are split at sentence boundaries. Five long lines remain on the page, all in later steps' sections.

## Verification

Risk level: Docs (wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main` at `64a5095`): all links resolve in 57 wiki pages, with no diagram or table failure.
- `python3 -B tools/check_docs.py`: pass. `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams checked against the code:
  - *Structure*, *Search and planning* (12 nodes) against the `#include` lines of the ten headers it draws: correct, unchanged.
  - *Game search*, alpha-beta (8) against `include/kinetra/simulation/game_search.h` (`search`, `visit`): budget check, terminal and horizon in that order, table at `(hash, depth)`, the shallower entry orders moves. Correct; the root-ended shortcut, which it does not draw, is now in the text.
  - *Game search*, Monte Carlo (6) against `include/kinetra/simulation/monte_carlo_search.h`: correct.
  - *Pursuit game* (6) against `include/kinetra/simulation/retrograde.h` (the solve) and `src/simulation/pursuit_game.cpp` (predecessors): correct.
- Audit subagent: 117k tokens, 11 points, 10 added.
- Newcomer check (Agent, sonnet, wiki only): questions 1 and 2 "answered"; question 3 "partly", only because its grep cut the line short before the state count's exponent, which stands on the page. It took 3 tool calls and **81k tokens**.

## Review notes

Size: 1 page (`Engine-simulation`), plus `raw/names.md`. 121 lines added and 16 removed on the page; 15 raw files consumed (778 comments).

### For the next worker

- Step 4 (math and physics): *Box moves* sits in this step's list but its contracts come from `physics.h`, which is yours. Its paragraphs are split but its raw is untouched. Step 2's note stands: `ChunkCache` has two homes (`Engine-math-physics` *Collision and queries* and *Chunks around a view*), so keep one.
- Condense first, with a regex over `## Line N` blocks that groups lines by their `Before:` line. Here that came to 65 kB for 778 comments; read it in two pieces.
- Run the audit subagent on sonnet, with the condensed file and the `names.md` blocks you cut out (save them before you delete). It cost 117k tokens and found 11 real gaps, mostly orderings and "which side owns this".
- The newcomer check stays near 80k at 3 tool calls. It greps long lines and can misread a cut line as missing, so check a "partly" before acting on it.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEo4pZR5ZHUEU7UXUvK) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
