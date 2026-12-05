# feat(simulation): Monte Carlo tree search over SearchGame

*Pull request [SMB-M87/Kinetra#215](https://github.com/SMB-M87/Kinetra/pull/215), merged 2026-12-05 from `feat/mcts-search`.*

## Problem

Step 4 of [Optimization 6](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning) (SMB-M87/Kinetra-Lab#248): a group of three or four pursuers has a tree too wide for alpha-beta to search two rounds deep, so there it searches by Monte Carlo tree search ([D1](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d1-search-method)), with an iteration budget and a random stream of its own seeded from the world's seed and a tag ([D2](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d2-determinism)). This adds a generic UCT over the `SearchGame` concept of `game_search.h` (#213). New API that nothing uses yet.

Goals (the design's acceptance for step 4): with enough iterations it converges to the minimax move on small trees; one seed gives the same result.

Non-goals: the pursuit game, its greedy playout and its reward mapping (step 3 and Lab), budgets, noise and strength levels (Lab), the alpha-beta threshold against MCTS (step 9).

## Decisions

The design settled the method (UCT, an expansion by a short playout and an evaluation, the most visited move with ties by order) and the means of determinism. Choices made in this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Place | A new header `monte_carlo_search.h` beside `game_search.h`, header-only templates over `SearchGame` | Same game interface as alpha-beta, so Lab writes the game once; a header of its own keeps `game_search.h` to one method |
| Random stream | `search(game, root, std::mt19937 &random)`: the caller's generator, one `uniform_index()` per playout move | No random state in the engine (as `random.h`); Lab seeds a stream from the seed and a tag (D2), which shifts no other feature's draws; `uniform_index` is the same on every standard library |
| Playout policy | Optional `playout_move(state, moves)` (`PlayoutGame`), deterministic; without it a uniform draw | The design's playout is a greedy step with ties by order; a game with it draws nothing |
| Rewards | Values map linearly between `reward_low` and `reward_high` (clamped), or by the game's optional `reward(value)` (`RewardGame`), checked to lie in [0, 1] | UCT needs rewards in [0, 1]; the design maps Dotio's value by rank among capture and territory bounds, which a linear map cannot |
| Playout length | `playout_depth` in steps of depth, counted by `depth_cost` as alpha-beta does | "Two rounds" of a game whose rounds have several moves |
| Expansion and ties | The next untried move in the game's order; ties of UCT scores and of visits to the earliest move | Every choice of the tree is fixed by the game, as in alpha-beta |
| Logarithm | `detail::visit_log`: ln N from `frexp`, a series and ln 2, IEEE arithmetic alone; exactly 0 for 1 | `std::log` may differ in the last bit between glibc and Windows' C runtime and could tip a comparison of two scores; `std::sqrt` is correctly rounded |
| Result | Every root move with its visits and mean reward, the index of the most visited, the most visited line, the root's mean reward, iterations and node count | Dotio adds noise to each root move's value before it chooses (D6); the line helps debugging |
| Tree | One node per iteration at most, kept in vectors reused between searches; no transpositions (`hash` unused) | Memory bounded by the budget; a plain tree keeps the visit statistics exact |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Converges to the minimax move | 120 seeded random trees of two to four levels, sides drawn per position, values −5..5 with ties: at 20,000 iterations the most visited move has the root's minimax value (alpha-beta solved to the end), with evaluation at the new position and with random playouts to the end | Targeted |
| Not by mean reward | A tree where one move's replies average 3 but its minimax value is −5: the other move wins and gets over ten times the visits | Targeted |
| A known game | Nim from heaps 1, 2, 4: the one winning move for either side by random playouts | Targeted |
| The same per seed | Results equal (visits, rewards, line, nodes) and the generator in the same state afterwards, from a reused object and a fresh one; another seed differs | Targeted |
| Draws only where it says | A playout draws (generator moves); with `playout_move` it draws nothing and plays the game's move | Targeted |
| Playout length and rewards | `depth_cost` counted; evaluation where it stands at depth 0; clamping; the game's own `reward` | Targeted |
| Budget and ties | Root visits equal the iterations, at most one position per iteration; ties of scores and of visits to the earliest move | Targeted |
| Invalid input | Iterations 0, exploration negative, infinite or NaN, empty or out-of-limit reward range, a position that goes on without moves, a value at the limit, a playout index out of range, a reward above 1 | Targeted |

## What and why

`include/kinetra/simulation/monte_carlo_search.h` (header-only: `PlayoutGame`, `RewardGame`, `MonteCarloSettings`, `MonteCarloMove`, `MonteCarloResult`, `MonteCarloSearch`, `monte_carlo_search`, `detail::visit_log`), the suite `kinetra_monte_carlo_search_tests`, an MCTS part with a diagram in the simulation README's *Game search*, the architecture's responsibility row, the test map, and an impact table row of its own; the rows of `game_search.h` and `random.h`, which the header includes, name the new suite too. Part of SMB-M87/Kinetra-Lab#248 (step 4); the issue stays open.

## Verification

- After merging `main` (#214): `cmake --build --preset dev --target kinetra_monte_carlo_search_tests kinetra_game_search_tests kinetra_pursuit_game_tests && ctest --preset dev -R '^kinetra_(game_search|monte_carlo_search|pursuit_game):'`: 36 of 36 pass (12 new, 3 s in Debug), warning-free under `KINETRA_WARNINGS` (GCC). `clang++ -fsyntax-only -Werror` with the same warning set: clean. `clang-tidy -p build-dev --header-filter='.*monte_carlo_search.*' tests/monte_carlo_search_tests.cpp`: no findings.
- `python3 tools/check_docs.py`: all links resolve. `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py`: OK. `clang-format` on the new files: applied.
- Mutations, each restored afterwards:
  - the minimizer's score as the mean, not one minus it, fails the random trees, the misleading tree and Nim;
  - no exploration bonus fails the random trees and Nim;
  - playouts always taking the first move fail the seed and draw cases;
  - the depth cost ignored fails the playout-length case;
  - ties of scores or of visits to the latest move fail the tie case.
- The pull request's CI gate: pending.

## Review notes

- Own diff read against `main`: `add_node` may reallocate the node vector, so `iterate` holds indices, never references, across it; every child has a visit before UCT reads it (added and backed up in one iteration), so no division by zero; the root's reward is a mean over the budget's iterations, which is at least 1.
- Rewards are summed in iteration order in `double`; with `+ − × ÷`, `std::sqrt` and `visit_log` the scores round alike on every C library on Kinetra's x86-64 builds, which do not fuse multiply-adds.
- Convergence is the design's acceptance, not a guarantee at a small budget: at 20,000 iterations every one of the 240 searches chose a minimax move; Lab's budgets of 5,000 and 20,000 are measured in step 9.
- External consumer not extended; CI builds the new header through the test.

https://claude.ai/code/session_01PNJvEkoay2bnXhmwRqTkGG

---
_Generated by [Claude Code](https://claude.ai/code)_
