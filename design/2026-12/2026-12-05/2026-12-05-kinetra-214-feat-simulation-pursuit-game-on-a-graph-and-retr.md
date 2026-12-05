# feat(simulation): pursuit game on a graph and retrograde analysis

*Pull request [SMB-M87/Kinetra#214](https://github.com/SMB-M87/Kinetra/pull/214), merged 2026-12-05 from `feat/pursuit-retrograde`.*

Step 3 of [Optimization 6](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning) (SMB-M87/Kinetra-Lab#248). Step 2 (#213, alpha-beta) has merged; this pull request is against `main`.

## Problem

Dotio's pursuers are to search an abstract game on the grid's cells ([D3](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d3-the-abstract-game)), and Dotio's capture gap measures a policy against the exact capture value from a retrograde analysis ([D7](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d7-retrograde-analysis)). The design puts both in Kinetra as graph mathematics without a game rule: `pursuit_game.h` beside `graph.h`, and `retrograde.h`. New API that nothing uses yet, so no switch.

Goals (the step's acceptance): retrograde equal to exhaustive minimax on small graphs; alpha-beta at full depth equal to retrograde; with capture at distance zero, one pursuer catches on a tree and not on a cycle of four; the evaluation the same on an isomorphic graph.

Non-goals: the window, sight rows, groups, weights' values and arenas (Lab, steps 6 and 8); MCTS (step 4); a cache of distance rows (until a profile asks for it).

## Decisions

The design settled the game (D3), the retrograde analysis (D7) and their place in Kinetra. Choices made in this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Board | Vertices `0 .. n − 1` and links as `graph.h`'s `DirectedEdge`, each joining both ways; adjacency sorted, repeats and self-links dropped; exits marked by the caller | `plan_route`'s links are symmetric; results depend only on the set of links, as in `graph.h` |
| Speeds | Per pursuer in quarters of the evader's speed, 1 to 16; ⌊(r + 1)q/4⌋ − ⌊rq/4⌋ moves in round r; the rounds until the pattern repeats (4 / gcd(4, speeds), at most four) form a cycle of steps, and a state's `step` is its place in it | The design's "rounded to quarters, spread evenly (Bresenham)"; one integer holds who moves and the round's phase, and the next step is always `step + 1` |
| Capture | `std::function<bool(pursuer, evader)>`; empty captures on the same vertex | Dotio's sight test is the caller's rule; the default is the classical game |
| Value | Capture −(C − p) after p moves, C = `capture_value` (2^32 by default), clamped at −1 past C; the move count is in the state and the hash | `SearchGame` asks it of a game that rewards an early end; full-depth alpha-beta's value is then −(C − d) with d the table's |
| Evaluation | w_t × territory + w_e × exits + w_d × Σ min(distance, cap), weights not negative and checked against `game_value_limit`; territory where d_e × q_i < 4 × d_i for every pursuer | The design's terms in integers; non-negative weights keep every capture below every position that goes on. "Within 8 cells" read as each distance capped at 8 (`distance_cap`) |
| Move order | A pursuer's vertex nearest the evader first, the evader's farthest from its nearest pursuer first, ties by vertex; staying is the move to its own vertex | The design's ordering; the table's move comes first through `AlphaBetaSearch` |
| Interchangeable pursuers | The hash sorts the vertices of pursuers of equal speed where the evader moves, and only there | Within a round one may have moved and the other not |
| Numbering | `index` = step + Σ vertex × stride, pursuers unsorted: `cycle_length() × n^(k + 1)` states; predecessors are the previous mover's linked vertices | A plain mixed radix and an exact inverse; measured below to fit the design's arenas, at twice the states sorting would give |
| Retrograde API | `retrograde_analysis(game)` over a `RetrogradeGame` concept (`state_count`, `attacker_won`, `attacker_to_move`, `successors`, `predecessors`; repeats allowed), returns `std::vector<std::uint16_t>` with `retrograde_never`; header-only | Generic over any numbered game; two bytes per state as the design keeps it; predecessors from the game, so no reverse graph of some 100 million moves is stored |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Retrograde equals exhaustive minimax | 300 random numbered games with cycles and repeated moves, and 42 small graphs (one or two pursuers, seven speed sets, a second capture test): every state's value equal to minimax by layers (depth 0, 1, 2, … until no layer changes), which takes moves from `moves()` and `apply()`, not from the numbering | Targeted |
| The numbering is consistent | `index(state_at(i)) == i`; successors and predecessors each other's inverse on 20 graphs | Targeted |
| Full-depth alpha-beta equals retrograde | From every round's start on 10 small graphs (five speed sets), unlimited budget, depth the longest capture plus one round: value −(C − d) where the table says d, at least 0 where it says never; both cases met | Targeted |
| Classical facts | Capture at distance zero, equal speed: every state finite on 50 random trees, 2L moves from one end of a path of L links; every uncaptured evader's state never on cycles of four to eight; always caught at double speed and on a triangle | Targeted |
| Isomorphic graph | 30 graphs relabeled, links reversed and reordered: evaluation parts and value equal on 40 states each, retrograde tables equal | Targeted |
| Rounds, evaluation, hash, order | The cycle for six speed sets; territory, exits and distance on a path at equal and double speed, capped and unreachable; the hash of interchangeable pursuers, of other speeds, within a round and with the move count; both sides' move order | Targeted |
| Invalid input | Constructor, `start`, `apply`, `index`, `state_at`, an overflowing state count; a numbered game out of range, without successors, and a value past two bytes | Targeted |

## What and why

- `include/kinetra/simulation/pursuit_game.h`, `src/simulation/pursuit_game.cpp`: `PursuitGame`, `PursuitRules`, `PursuitWeights`, `PursuitState`, `PursuitEvaluation`; a `SearchGame`, `DepthCostGame` and `RetrogradeGame`.
- `include/kinetra/simulation/retrograde.h`: `RetrogradeGame`, `retrograde_analysis`, `retrograde_never`.
- `tests/pursuit_game_tests.cpp` (`kinetra_pursuit_game`, 14 cases); a *Pursuit game and retrograde analysis* section with a diagram in the simulation README, the responsibility map row, the test map and the impact table (the suite also on the `graph.h` and `game_search.h` rows, which it exercises).

Part of SMB-M87/Kinetra-Lab#248 (step 3); the issue stays open.

## Verification

- `cmake --build --preset dev --target kinetra_pursuit_game_tests kinetra_game_search_tests kinetra_graph_tests && ctest --preset dev -R '^kinetra_(pursuit_game|game_search|graph):'`: 37 of 37 pass (the new suite in 0.8 s, Debug), warning-free under `KINETRA_WARNINGS` (GCC), also after merging `main` (#212, #213).
- `clang++ -std=c++20 -fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the new `.cpp` files: clean. `clang-tidy -p build-dev` on them: no findings. `clang-format --dry-run` on the new files: clean.
- `python3 tools/check_docs.py`: all links resolve. `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py`: OK.
- Mutations, each restored afterwards:
  - a defender's state resolved at its first successor fails both retrograde-equality cases, alpha-beta equality and both classical facts;
  - territory ties counted for the evader fails the evaluation case;
  - predecessors taken from the next step fails the inverse check, retrograde equality, alpha-beta equality and the tree case;
  - the hash sorting pursuers at every step fails the hash case;
  - a capture value without the move count fails alpha-beta equality and the capture-value case.
- Measurement for the numbering decision (`-O2`, scratch program): a 16 × 16 grid with 37 % walls, eight neighbors without corner cutting, 158 free cells. One pursuer: 49,928 states, under 0.01 s; two pursuers: 11,832,936 states in 1.69 s, longest capture 57 moves; about eight bytes per state during the solve (value, count, queue).
- The pull request's CI gate on `1468dd8`: [run 47460197606](https://github.com/SMB-M87/Kinetra/actions/runs/47460197606) green (changes, linux, windows UCRT64 and CLANG64, checks).

## Review notes

- Own diff read against `main`. Every numbered state is a legal position, including unsorted ones, so the table is exact without a canonical form; `state_at` and `index` validate, the `SearchGame` members trust states from `start`, `apply` and `state_at` (as their comment says), and `apply` checks the move against the adjacency.
- `AlphaBetaResult::solved` is conservative here: a refuted pursuer move whose line reached the horizon marks the iteration, so a forced capture is rarely reported as solved while an escape exists elsewhere in the tree; the value is still exact at full depth, which is what the test checks. Lab searches by budget, so deepening not stopping early costs nothing there.
- Ordering moves and evaluating each run a breadth-first search per piece over the whole graph. On a 25 × 25 window with a budget of 2,000 positions that is the cost the design's review names; a cache of distance rows per window is the remedy if step 8's speed gate asks for it.
- The default weights (4, 16, 1) and distance cap (8) are the design's starting values; Lab owns and tunes them.
- External consumer not extended; CI builds it against the new headers.
- The links to the design point at its wiki page, as #213 and the simulation README do; that page appears once Kinetra-Lab's design pull request (Lab #462) merges and `wiki-history` publishes it.

https://claude.ai/code/session_01PNJvEmhUPEQqsK7kdnKwtd

---
_Generated by [Claude Code](https://claude.ai/code)_
