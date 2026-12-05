# feat(simulation): alpha-beta game search with iterative deepening

*Pull request [SMB-M87/Kinetra#213](https://github.com/SMB-M87/Kinetra/pull/213), merged 2026-12-05 from `feat/alpha-beta-search`.*

## Problem

Step 2 of [Optimization 6](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning) (SMB-M87/Kinetra-Lab#248): Dotio's pursuers are to decide where to go by searching one game against a player who evades as well as it can (D1), deterministic per seed (D2). That needs a generic game search in the engine: minimax with alpha-beta and iterative deepening, a transposition table with Zobrist keys from a fixed seed, a node budget (never a clock) and the principal variation. New API that nothing uses yet, so no switch. Step 3 (the pursuit game on a graph) and Lab's Dotio steps build on it.

Non-goals: the pursuit game, its evaluation and weights (step 3 and Lab), MCTS (step 4), budgets and strength levels (Lab).

## Decisions

The design settled the placement (a new `game_search.h` in Kinetra), the method and the means of determinism ([D1](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d1-search-method), [D2](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d2-determinism)). Choices made in this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Game interface | A `SearchGame` concept: `State`, `Move`, `maximizing`, `moves` (fixed order), `apply`, `terminal_value`, `evaluate`, `hash`; header-only templates | Generic over the game without virtual calls; the side to move is per position, so several pursuers can move in a row |
| Rounds | Optional `depth_cost(state, move)` (`DepthCostGame`); without it each move costs 1 | Iterative deepening *by whole rounds*, as the design asks, where a round has a varying number of moves |
| Values | `GameValue` = `std::int64_t`, strictly inside ±2^60, checked | Integers round alike everywhere; the limits serve as the search's infinities |
| Ties | A move earlier in the game's order than the best is searched with the window widened by one toward the best value | With integers that separates "equal" from "worse", so at every exact position the move is the first best in order, exactly as plain minimax that keeps its first best |
| Transposition table | 2^`table_bits` (default 16) entries keyed by position *and* depth, always replace, cleared per search by a generation count; a value counts only at its own depth; the entry one step shallower orders moves | Every iteration equals plain minimax to its depth; a position met at two depths keeps both entries, so the principal variation through a transposition can be followed in the table |
| Budget | `node_budget` counts visited positions over all iterations; an iteration that would exceed it is abandoned; the first depth always completes | Deterministic at any budget, and a result always has a move |
| Solved | When no line of an iteration reached the horizon, deepening stops (`solved`) | The value and move are then the game's own; deeper iterations would only spend budget |
| Zobrist keys | `ZobristKeys(count, seed = zobrist_seed)` from the raw draws of `std::mt19937_64` | The standard fixes that sequence, so keys are the same on every platform |
| Reuse | `AlphaBetaSearch<Game>` keeps its table between searches; `alpha_beta_search` for one search | Lab searches per decision; the table (2 MiB at 16 bits) is allocated once and cleared in constant time |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Equal to plain minimax (value and move) | 300 seeded random trees with ties (values −5..5) and sides drawn per position, depths 1 to 7: value and the whole principal variation equal to plain minimax keeping its first best move | Targeted |
| Transpositions and rounds | 200 random graphs where positions are met along lines of different lengths, half with moves of depth cost 0: value and line equal; with a table of two entries the value and move stay and the line is a prefix | Targeted |
| Known values of small games | Nim (every heap triple up to 3, 4, 5): value by the exclusive or, the one winning move from 1, 2, 4; tic-tac-toe a draw solved (under 20,000 positions; plain minimax visits 549,946), a win at once, O's forced edge against opposite corners, a corner answered on an edge loses | Targeted |
| The same result twice | Value, line, depth, solved and node count equal from one object twice and from a fresh one, at budgets 50, 400 and unlimited | Targeted |
| A budget stops at the last complete depth | A budget of exactly depth d's positions, and one short of depth d + 1, gives depth d with the result of a search to depth d; budget 0 still completes depth 1 | Targeted |
| Invalid input | `max_depth` 0, `table_bits` 25, a position that goes on without moves, a value at the limit | Targeted |

## What and why

`include/kinetra/simulation/game_search.h` (header-only: `SearchGame`, `DepthCostGame`, `AlphaBetaSettings`, `AlphaBetaResult`, `AlphaBetaSearch`, `alpha_beta_search`, `ZobristKeys`), the suite `kinetra_game_search_tests`, a *Game search* section with a diagram in the simulation README, the responsibility map row in the architecture, and the test map and impact table rows. Part of SMB-M87/Kinetra-Lab#248 (step 2); the issue stays open.

## Verification

- `cmake --build --preset dev --target kinetra_game_search_tests && ctest --preset dev -R '^kinetra_game_search:'`: 10 of 10 pass (2.7 s in Debug), warning-free under `KINETRA_WARNINGS` (GCC); `clang++ -fsyntax-only` with the same warning set and `-Werror`: clean. `clang-tidy -p build-dev tests/game_search_tests.cpp`: no findings.
- `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py`: OK. `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run -Werror` on the new files: clean.
- Mutations, each restored afterwards:
  - no widened window for earlier moves fails both minimax-equality cases;
  - an exact entry one step shallower taken as the value fails both minimax-equality cases;
  - the budget applied to the first depth fails *a node budget stops at the last complete depth*;
  - the table's move not tried first changes no result (only the node count), as intended.
- Nodes to solve tic-tac-toe from the empty board over all nine iterations: 43,356 without a table (`table_bits` 0), 8,905 with 2^16 entries.
- The pull request's CI gate: pending.

## Review notes

- Own diff read against `main`: the fail-soft bounds stay valid with the widened windows (a widened child's value is only taken as a tie when it is at least the best, which the window proves exactly); entries are stored only for completed positions, never in an abandoned iteration; the table's move index is checked against the move count, so a hash collision cannot index out of range.
- The principal variation follows the table where a transposition gave a value; a replaced entry ends it early, as its contract says. With 2^16 entries and the design's budgets of 2,000 to 20,000 positions that is rare.
- A game whose value rewards an early end must keep the move count in its state and hash (the contract says so): the table's values are per position and depth. Step 3's capture value −(C − p) does that.
- External consumer not extended; CI builds it against the new header.

---
_Generated by [Claude Code](https://claude.ai/code)_
