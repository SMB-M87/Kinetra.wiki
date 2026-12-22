# feat(simulation): the game search reports what it saw, and searches without pruning

*Pull request [SMB-M87/Kinetra#698](https://github.com/SMB-M87/Kinetra/pull/698), merged 2026-12-22 from `feat/695-search-report`.*

## Problem

`AlphaBetaSearch` gives the best move and its line. A lesson on game-tree search, first the Reversi lab (SMB-M87/Kinetra-Lab#1300), also needs what the search saw: a value per root move, what pruning saved, and whether the result is proven. Callers of today, such as Dotio's pursuit search, must get exactly what they got.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Root values | A setting, `root_values`, off by default. On, every root move is searched with an open window | Alpha-beta gives only a bound for a root move that is not the best. Exact values cost extra positions, so only a caller that asks pays for them |
| Without pruning | `prune = false`: plain minimax, with neither windows nor the table | Every position alpha-beta visits is then also visited by minimax, so its count is never lower at the same depth. With a table on both sides that is not guaranteed |
| Ordering | A game may define `move_rank(state, move)` (`RankedGame`); higher goes first, the table's move before all, ties in the game's own order | The result keeps breaking ties by the game's own order, so ranks change counts and never the value or the best move |
| Search to the end | `max_depth = no_depth_limit`, still by iterative deepening; `solved` says whether the value is proven | When the budget runs out there is still a move from the last complete depth. The price is the shallower iterations |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Root values equal brute-force minimax, also when a budget stops the search | `root values equal plain minimax for every root move`, `root values belong to the last completed depth` | unit |
| Unpruned and pruned agree, unpruned never visits fewer | `a search without pruning agrees with alpha-beta and visits no fewer positions` | unit |
| The counts mean what they say | `the counts tell what a small tree's search skipped and remembered`, counted by hand | unit |
| Ordering changes counts, never results | `a game's move ranks change the counts and never the result` | unit |
| Proven only when searched to the end | `a search without a depth limit proves the result only when it reaches the end` | unit |
| Today's callers unchanged | The existing search and pursuit tests, unchanged in their expectations, and a comparison with `main` (below) | unit |

## What and why

Closes #695

What a reader must learn, for the wiki page on searching a game:

- **`root_values`** (setting and result): the value of every root move at the last completed depth, in the game's move order. It shows how close the alternatives were. It costs extra positions, so under a budget the search may get less deep.
- **`cut_branches`**: moves never looked at because an earlier move already decided the position. **`table_hits`**: positions answered from the table. Like `nodes`, both count over all iterations, an abandoned one included.
- **`prune = false`**: plain minimax, for an opponent or to show what pruning saves. It uses no table, so the difference in `nodes` is what pruning and the table save together.
- **`move_rank`**: a game with a cheap guess at its good moves gets more cut-offs. The rank is from the view of the side to move.
- **`no_depth_limit`**: search until the game is solved or the budget is spent. `solved` true means the value is the game's proven result; false means an estimate from `depth`.
- **Limits a caller must know** (measured by the reviewer):
  - In a game that can repeat a position, `no_depth_limit` is a poor choice: every exact table hit replays its line without counting it, so `node_budget` does not bound the work (100,000 nodes with a 24-bit table took 24 s). Give such a game a real `max_depth`.
  - The recursion is as deep as the search, so a very long forced line can use up the stack (a single-move chain overflowed 1 MB). The same advice holds.
  - The first iteration always completes, whatever the budget. With `prune = false` and a `depth_cost` of 0 for most moves, that is a full minimax of a whole round, and a small `max_depth` does not help.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`)

| Command | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev --target kinetra_game_search_tests kinetra_monte_carlo_search_tests kinetra_pursuit_game_tests` | passed | no warnings |
| `ctest --preset dev-fast -R '^kinetra_(game_search\|monte_carlo_search\|pursuit_game):'` | passed | 51 of 51 with the 7 cases of the tester session (run by it on `6ce9f3c1`; 44 of 44 before) |
| Default searches against `main`'s header: value, line, depth, solved and nodes, hashed over 3000 random games and tic-tac-toe at several budgets and table sizes | passed | same hash (throwaway program, not in the repository) |
| Clang `-fsyntax-only` with the strict warnings on the three test files | passed | |
| `clang-format --dry-run --Werror` on both changed files | passed | |
| `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` | passed | |
| `python3 -B -m unittest discover -s tools/tests` | passed | 721 tests |
| Dotio's seeded tests in Kinetra-Lab `cb06081` with this head in `external/Kinetra`: `ctest -R '^kinetra_dotio:'`, Release | passed | 118 of 118, run by the reviewer session; CI's `lab` job only builds Lab |
| Pull request gate on `6ce9f3c1` | passed | Linux, both Windows builds, web, Lab build, record, CodeQL |

## Review notes

The new members come last in `AlphaBetaSettings` and `AlphaBetaResult`, so existing brace initialization keeps its meaning.

### For the next worker

- For SMB-M87/Kinetra-Lab#1302: `prune = false` ignores `table_bits` and `move_rank`; give such an opponent a small `max_depth`.
- Compare counts at the same completed `depth`, not under the same budget: a budget stops both searches at about the same count.
- Left for a next pull request, so the approved head does not move: the ranks test can build its game with `random_ranked_dag`, and the review checklist gains the check the reviewer proposes (run a Lab test that a Kinetra goal names in Lab, on the branch).

Sessions: [worker](https://claude.ai/code/session_01PNJvEmMXatJTpnqDaH4Ahr) · [tester](https://claude.ai/code/session_01PNJvEkLAxYA2U8xpReC3Kp) · [orchestrator](https://claude.ai/code/session_01PNJvEnoreKrCVfgNo11T2L)

Effort: 25.9k tokens written (≈ 40 pages) · 7.0M read · $2.91 at 2026-12 prices, 02:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmMXatJTpnqDaH4Ahr","role":"worker","written":25864,"read":6986019,"usd":2.91022002,"model":"opus","at":"2026-12-22T02:40:05Z"} -->

https://claude.ai/code/session_01PNJvEmMXatJTpnqDaH4Ahr

---
_Generated by [Claude Code](https://claude.ai/code)_
