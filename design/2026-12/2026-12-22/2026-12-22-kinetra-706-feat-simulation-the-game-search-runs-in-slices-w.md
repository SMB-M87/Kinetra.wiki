# feat(simulation): the game search runs in slices, with the same result

*Pull request [SMB-M87/Kinetra#706](https://github.com/SMB-M87/Kinetra/pull/706), merged 2026-12-22 from `feat/702-sliced-search`.*

## Problem

A game on the web build has one thread, so a deep search that runs in one call holds the frame. The Reversi lab (SMB-M87/Kinetra-Lab#1300) needs an opponent that thinks over several frames and still plays the move it would play when it thinks in one go. Any search game can use this.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a search stops halfway | The recursion becomes a loop over a stack the search object keeps, one frame per move deep | The state of a halfway search is then plain data. A thread or a coroutine would add machinery the web build cannot use or tests cannot control |
| One engine | `search` is `start` and one `advance` without a limit | There is no second path that could differ, so equality holds by construction and the tests guard it |
| Unit of a slice | Positions, the same count as `nodes`; never time | A slice is the same work on every machine, and the caller chooses how much fits its frame |
| The result halfway | The value, line, depth, `solved` and root values of the last completed depth, with the counts so far | A caller can play from it at any moment. Before depth 1 completes, `depth` is 0 and the line is empty |
| The game's lifetime | The search keeps a pointer to the game until it is done; `start` refuses a temporary at compile time | Copying a game with its tables at every start is waste, and the compiler catches the easy mistake |
| A game that throws | The exception reaches the caller of `advance`; the search is then done, with the last completed depth | No search is left half changed, and the object can start again |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Sliced equals uninterrupted: value, line, root values and counts, with and without pruning, with a budget and to the end | `a sliced search equals the uninterrupted one for every slice size` (1, 2, 7 and 64 positions) | unit |
| The result at any moment is the last completed depth, and is defined before the first | `a sliced search reports the last completed depth at any moment` | unit |
| An abandoned search leaves nothing behind | `an abandoned search leaves nothing behind for the next one` | unit |
| Nothing started, a slice of 0, a finished search, a root that has ended | `a search without work is done` | unit |
| A game that throws halfway | `a game that throws ends its sliced search at the last completed depth`, `wherever a game throws, its search ends at the last completed depth and can start again` | unit |
| `start` and `search` accept a root out of the search's own `result()`: a move, or the whole line | `a search can start from a move read out of its own result`, `a search can start from the whole line of its own result`, also run with AddressSanitizer | unit |
| A move whose copy throws while a depth is recorded | `a move whose copy throws never leaves a result of two depths` | unit |
| A `start` that cannot copy its root | `a start whose root cannot be copied leaves no result of the search before it` | unit |
| Slices of changing size, searches that take turns, a copied search, a start that replaces a running one | The tester's other six cases in `tests/game_search_tests.cpp` | unit |
| Today's single call unchanged | The existing search and pursuit tests, unchanged in their expectations, a comparison with `main`'s header, and Dotio's tests in Lab (below) | unit |

## What and why

Closes #702

What a reader must learn, for the module's README and the wiki page on searching a game:

```text
frame 1            frame 2            frame 3
start(game, root)
advance(3000)      advance(3000)      advance(3000) -> true
|--d1--|--d2--|--d3 ...|... d3 --|--d4 ...|... d4 --|
               ^                 ^                  ^
   result(): depth 2     result(): depth 3    result(): depth 4, done()
```

- **`start(game, root)`** sets the search up, and drops one that was still running. The game must live, unchanged, until the search is done.
- **`advance(n)`** visits at most `n` positions and returns `done()`. It uses the whole slice unless the search ends in it, so a search of `N` positions takes `N / n` calls, rounded up. A slice of 0 does nothing. A root that has ended needs no call: `start` finishes it, with the game's value, `depth` 0 and an empty line, so `done()` tells it from a search that has only begun.
- **`result()`** may be read at any moment: the last completed depth, with `nodes`, `cut_branches` and `table_hits` so far. Before the first depth completes, `depth` is 0, the line is empty and there is no move to play yet. It is a reference that the next `advance`, `start` or `search` changes; copy it to keep it. Passing a move or the line out of it to the next `start` is safe.
- **`done()`** is also true for an object that never started: there is no work left.
- **A halfway search can be copied or moved**, and goes on where it was. After a move, the old object may only be assigned to or destroyed: its `done()` can still say false.
- **`node_budget` and a slice are different limits:** the budget decides how deep the search gets and so what it plays; the slice only decides when it pauses.
- **A slice counts positions, not time.** A game with a slow `evaluate` needs a smaller slice. Replaying a line from the table is not counted, so the advice of SMB-M87/Kinetra#698 stays: give a game that can repeat a position a real `max_depth`.
- **The stack limit of SMB-M87/Kinetra#698 is gone:** the depth of a search no longer uses the call stack. A forced line of 20,000 moves crashed `main`'s header with a 1 MB stack and now completes. Memory is the limit that stays: every move deep keeps the rest of its line, so that search peaks at 773 MB (198 MB at 10,000 moves, measured by the tester; `main` with a large enough stack uses the same). A game with very long forced lines still needs a real `max_depth`, above all on the web.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`)

| Command | Result | Note |
| --- | --- | --- |
| `cmake --build --preset dev --target kinetra_game_search_tests kinetra_monte_carlo_search_tests kinetra_pursuit_game_tests` | passed | no warnings |
| `ctest --preset dev-fast -R '^kinetra_(game_search\|monte_carlo_search\|pursuit_game):'` | passed | 67 of 67, with the 7 cases of the tester session and the 4 of the review's findings |
| The single call against `main`'s header: value, line, depth, `solved`, root values and all counts, over 144,144 searches of 3003 games with every setting | passed | 0 differ, with GCC and with Clang (throwaway program, not in the repository) |
| Speed of the single call against `main`, tic-tac-toe to the end, `-O2`, best of 7 | measured | GCC: 1.31 ms against 1.27 ms, without pruning 73 ms against 67 ms; Clang: 1.10 against 1.30, 66 against 64 |
| Clang `-fsyntax-only` with the strict warnings on the three test files | passed | |
| `clang-format --dry-run --Werror` on both changed files | passed | |
| `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` | passed | |
| `python3 -B -m unittest discover -s tools/tests` | passed | 721 tests |
| Dotio's seeded tests in Kinetra-Lab `b06f520` with this head in `external/Kinetra`: `ctest -R '^kinetra_dotio:'`, Release | passed | 118 of 118, with the header of `8973234d` |
| The new and the sliced cases of `kinetra_game_search_tests` with `-fsanitize=address,undefined` | passed | before the fixes, the first of the review's four cases reported a use after free and the others failed |
| Pull request gate on `8973234d` | passed | Linux, both Windows builds, web, Lab build, record, CodeQL |

## Review notes

Taken along from SMB-M87/Kinetra#698: the ranks test builds its game with `random_ranked_dag`, and the review checklist gains the check on Lab tests that a Kinetra goal names. It also gains the check this review proposed, on arguments taken out of an object's own reference.

### For the next worker

- For SMB-M87/Kinetra-Lab#1305: keep the game and the `AlphaBetaSearch` side by side where neither moves while a search runs, because the search points to the game.
- Do not play from `result()` while `depth` is 0.
- Assertions per position made the slice test take 17 s; collecting them into one check per search, on smaller games, took it to 0.2 s.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnCRg4Z7gUThWsGqfE) · [tester](https://claude.ai/code/session_01PNJvEn74iABzk9ZvqVtfkY) · [reviewer](https://claude.ai/code/session_01PNJvEprTiHSpJTbNwoUjqY) · [orchestrator](https://claude.ai/code/session_01PNJvEnoreKrCVfgNo11T2L)

Effort: 55.2k tokens written (≈ 85 pages) · 18.2M read · $6.29 at 2026-12 prices, 05:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnCRg4Z7gUThWsGqfE","role":"worker","written":55166,"read":18232204,"usd":6.28566274,"model":"opus","at":"2026-12-22T05:07:55Z"} -->

https://claude.ai/code/session_01PNJvEnCRg4Z7gUThWsGqfE

---
_Generated by [Claude Code](https://claude.ai/code)_
