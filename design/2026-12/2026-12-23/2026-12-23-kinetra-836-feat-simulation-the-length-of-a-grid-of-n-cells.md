# feat(simulation): the length of a grid of n cells

*Pull request [SMB-M87/Kinetra#836](https://github.com/SMB-M87/Kinetra/pull/836), merged 2026-12-23 from `feat/492-grid-length`.*

## Problem

An editor that resizes a floor to `n` cells needs the length of `n` cells. `n * cell_size` rounds, and in about one case in twenty the grid then counts `n - 1` cells. i4sim's floor editor corrects this itself with `std::nextafter`; that is engine mathematics (SMB-M87/Kinetra-Lab#1472, step 2b).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Place and name | `grid_length(int cells, float cell_size)` beside `grid_cell` in `collision_grid.h` | `grid_cell` is the way back: both divide by the cell size and round down |
| Contract | `length / cell_size`, as floats, is at least `n` and less than `n + 1` | `floor` then gives exactly `n`, which is how `WeightedGrid` and `grid_cell` count |
| Correction | One float up, only when the product counts too few | One step is always enough, see below |
| End of the range | `max_grid_length_cells`, 2^23; more is refused | Up to there the contract is proven. From 2^23 + 2049 cells at the latest, some cell sizes have no such length at all |
| Invalid input | `std::invalid_argument`, as in the rest of the header: a cell size that is not finite and positive, a negative count, a length beyond `float` | 0 cells is valid and gives 0 |
| `WeightedGrid`'s limit of 100,000 cells per axis | It counts whole cells, as the grid itself does | The tester found that the unrounded quotient refused some lengths of exactly 100,000 cells |

**Why one step is enough.** Let `x` be the rounded product.

- The product is off by at most half a step between floats. If `x` counts too few cells it lies below `n * cell_size`, so the next float lies at or above it, and its quotient cannot round below `n`.
- That next float exceeds `n * cell_size` by less than one step, which is at most `n / 2^23` cells. For `n` up to 2^23 the quotient therefore stays below `n + 1`, also after rounding.
- A product too small for a normal float is exact, so tiny cell sizes follow the same rule.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Counting back gives `n` | 10 cell sizes from the smallest float to 1e30, each with 10 counts up to 2^23; 200,000 random pairs, of which more than 1,000 need the correction | `kinetra_tests` |
| Invalid input and both ends of the range | Exceptions for each refusal; one cell of the largest float is still valid | `kinetra_tests` |

## What and why

Adds `grid_length` and `max_grid_length_cells` to the public header `collision_grid.h`. `WeightedGrid` now accepts every length of exactly 100,000 cells. Nothing in the engine calls `grid_length` yet: Lab's `resize_floor` changes to `grid_length` in its own pull request, before this train goes to `main`.

Part of SMB-M87/Kinetra-Lab#492

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`; the impact table's row alone gives Targeted).

| Check | Result |
| --- | --- |
| `cmake --build --preset dev -j2 --target <the 12 targets of the collision_grid.h row>` | Passed, no warnings |
| `ctest --preset dev-fast -R '<the regex of that row>'` | Passed, 450 tests |
| `clang++ -fsyntax-only` with the warnings as errors on `simulation_tests.cpp`; clang-format | Passed |
| `check_docs.py`, `check_comments.py`, `check_copies.py --base origin/integration/engine-next-2`; `python3 -B -m unittest discover -s tools/tests` | Passed |
| One-off program, not in the repository, `g++ -O2`: the same formula for every float cell size in [1, 2) with 17 counts up to 2^23, 300 million random pairs and 60 million with tiny cell sizes | No count wrong |
| After the tester, on 4daac8e8: the targets and tests of the `collision_grid` and `weighted_grid` rows, `dev`; clang-format, `check_comments.py`, `check_copies.py` | Passed, no warnings, 619 tests |
| Lab built on this engine | Not run locally |

## Review notes

### For the next worker

- `grid_length` pairs with a count that rounds **down** (`WeightedGrid`, `grid_cell`). `CellGrid` rounds **up**, so it can count one cell more: on a corrected length, and on an uncorrected one whose quotient rounds above `n` (about 6% of a sample).
- The far border of `WeightedGrid` is `width * cell_size`, in `cell` and in `clear`: one float short of a corrected length. Whole cell sizes such as i4sim's 240 never need the correction.
- In Lab, `length_of(columns, floor.cell_size.x)` becomes `kinetra::grid_length(...)`. It throws where `length_of` did not, but `resize_floor` already refuses counts outside 1 to 10,000.

Sessions: [manager, this step by its subagent](https://claude.ai/code/session_01PNJvEp3NGTCstn8VVv3f2q) · [tester](https://claude.ai/code/session_01PNJvEmwr5mxdhE5KrGF3iA) · [reviewer](https://claude.ai/code/session_01PNJvEnoMPE8VZfhRdW5SGK) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: 86k tokens written (≈ 132 pages) · 9.0M read · $6.09 at 2026-12 prices, 00:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp3NGTCstn8VVv3f2q","role":"worker","model":"opus","step_model":"opus","written":86004,"read":8975050,"usd":6.09031112,"at":"2026-12-23T00:59:04Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
