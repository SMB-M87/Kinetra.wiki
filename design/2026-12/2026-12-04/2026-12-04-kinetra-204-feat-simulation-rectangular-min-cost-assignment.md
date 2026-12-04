# feat(simulation): rectangular min-cost assignment by the Hungarian method

*Pull request [SMB-M87/Kinetra#204](https://github.com/SMB-M87/Kinetra/pull/204), merged 2026-12-04 from `feat/hungarian-assignment`.*

## Problem

Step 5 of [Optimization 4](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-planning-assignment) (SMB-M87/Kinetra-Lab#246): i4sim is to hand out work (products to free movers) and parking (movers to places) as one optimization each instead of greedily (D6, D7), and #247 assigns formation slots the same way. That needs a general solver in the engine: rectangular min-cost assignment with excluded pairs and a tie-break that is the same on every platform. New API that nothing uses yet, so no switch.

Non-goals: the costs, the place pool and when to solve; those are Lab's rules in steps 6 and 7.

## Decisions

The design settled the placement (a new `assignment.h` in Kinetra, [Kinetra and Lab](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-planning-assignment#kinetra-and-lab)) and the method (the Hungarian method; min-cost flow gives the same with unit capacities). Choices made in this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Algorithm | Shortest augmenting paths with potentials (Kuhn-Munkres, O(min² · max)), the wider side transposed | Rectangular without padding to a square |
| Excluded pairs | `excluded_pair` (+infinity); internally the cost is the pair (excluded count, cost), ordered lexicographically | Keeps as many pairs as the allowed ones permit, then the least cost, exactly; a big-M stand-in would swallow real costs or lose to them |
| Tie-break | Each Dijkstra step takes the lowest column among equal distances; only additions, subtractions and comparisons in a fixed order | The same assignment on every platform; an all-equal matrix gives row i column i |
| Result | `Assignment{column_of_row, row_of_column, pairs, cost}`, `Assignment::none` for leftovers | Both directions are what a caller needs (mover to product and back) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Optimal | Every size from 1×1 to 8×8, three matrices each, against a brute-force search over every assignment: real costs, integer costs with many tied optima | Targeted |
| Excluded pairs | The same sweep with 30 % and 60 % excluded pairs: none assigned, the most pairs kept, then the least cost; a constructed case where the cheapest pair would cost a second pair | Targeted |
| Rectangular and leftovers | 1×3, 3×1, all excluded, 0×3 | Targeted |
| Fixed tie-break | All-equal square, wide and tall matrices pinned | Targeted |
| Large matrices | 100×100 and 100×120 with 5 % excluded: valid, full, no improving exchange of two pairs or move to a free column | Targeted |
| Invalid input | Wrong size, NaN, negative infinity throw | Targeted |
| 100×100 within 5 ms | Measured once in Release (tests use no wall clock, per the rules for tests) | Measurement |

## What and why

`include/kinetra/simulation/assignment.h` with `min_cost_assignment`, `src/simulation/assignment.cpp`, the suite `kinetra_assignment_tests`, and the module README, test map and impact table rows. Part of SMB-M87/Kinetra-Lab#246 (step 5); the issue stays open.

## Verification

- `cmake --build --preset dev --target kinetra_assignment_tests && ctest --preset dev -R '^kinetra_assignment:'`: 8 of 8 pass (2.7 s in Debug), warning-free under `KINETRA_WARNINGS`.
- `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py`: OK. `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run -Werror` on the new files: clean.
- Mutations, each restored afterwards:
  - the tie-break taking the last equal column (`<=`) fails *tied optima give a fixed assignment*;
  - an excluded pair as a finite cost of 10^6 fails *excluded pairs are never assigned and the most pairs are kept* and *rows or columns left over are none*.
- Time, `g++ -O3 -DNDEBUG` (CMake's Release flags), uniform costs in [0, 1000), 50 matrices each:

  | Size | 100×100 | 100×150 | 150×100 | 200×200 |
  | --- | --- | --- | --- | --- |
  | Best / worst ms | 0.33 / 0.70 | 0.15 / 0.37 | 0.14 / 0.25 | 1.7 / 4.0 |

- The pull request's CI gate: green on `a95e8b5`; pending on the merge of `main`.

## Review notes

- Own diff read against `main`: the contract matches the code; `unreached` stays far from overflow (the excluded count of a reduced cost is bounded by the matrix size); the size product is checked for overflow before it is compared.
- Independent of SMB-M87/Kinetra#203 (step 2), which merged first; both added rows at the same places in `CMakeLists.txt`, the test map, the impact table and the module README, so `main` was merged in with both sides kept. After the merge: `kinetra_graph` and `kinetra_assignment` 21 of 21 pass, the impact table test and the docs check pass.
- External consumer not extended; CI builds it against the new header.

https://claude.ai/code/session_01PNJvEq3h95rrXLQ1U6AVTj

---
_Generated by [Claude Code](https://claude.ai/code)_
