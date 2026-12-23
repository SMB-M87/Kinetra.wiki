# feat(engine): the third engine train, three engine steps

*Pull request [SMB-M87/Kinetra#851](https://github.com/SMB-M87/Kinetra/pull/851), merged 2026-12-23 from `integration/engine-next-2`.*

## What and why

The third engine train: three engine steps, each tested and reviewed in its own pull request, together in one CI run.

| Issue | Step | What it does |
| --- | --- | --- |
| SMB-M87/Kinetra-Lab#492 | #836 | `grid_length`: the length of a grid of `n` cells that counts back to exactly `n` |
| SMB-M87/Kinetra-Lab#246 | #844 | `plan_route` computes blocked departures directly (5.13 s of planning became 0.34 s on i4sim's largest floor), returns no route past an endless reservation, and takes a margin per node |
| #828 | #833 | Under the avoidance guarantee, an agent pressed against a hard constraint keeps its motion along it |

Closes #828
Part of SMB-M87/Kinetra-Lab#246
Part of SMB-M87/Kinetra-Lab#492

## Decisions

**The progress limit of the guarantee's property test** (b5bca4b4, then 7da81812). `windows (CLANG64)` failed on 4ac1ed9d: one crowd moved at 0.0951 of its top speed on average, where the test asked every crowd for more than 0.1. No crowd came within the clearance.

- **Why that crowd:** libc++ draws other random numbers than libstdc++, so that job runs crowds of its own. Clang with libc++ on Linux gives the same 0.0951, and 0.1003 with `main`'s `avoidance.cpp`.
- **#833 is not slower:** over 60 crowds at a step of 1/20 the average share went from 0.185 to 0.214 (paired difference 0.029, standard error 0.009).
- **Why 0.1 for each crowd sat in the tail:** only at a step of 1/20, see the first two rows.

| Step, library | Crowds | Lowest | Mean | Standard deviation | At or below 0.1 |
| --- | --- | --- | --- | --- | --- |
| 1/20, libstdc++ | 120 | 0.079 | 0.218 | 0.068 | 2 |
| 1/20, libc++ | 60 | 0.086 | 0.211 | 0.060 | 1 |
| 1/60, both | 24 | 0.334 | 0.464 | 0.073 | 0 |
| 1/240, both | 24 | 0.468 | 0.647 | 0.060 | 0 |
| 1/1000, both | 24 | 0.642 | 0.735 | 0.045 | 0 |

These crowds have one scale and seeds of their own. The reviewer's 160 other crowds at 1/60 go down to 0.209, still above that step's limit of 0.15 for one crowd; no case of theirs, at any step, failed.

**Chosen:** a limit per step size for the four crowds of a case together, 0.11, 0.3, 0.5 and 0.6, and half of it for each crowd. What it catches, for crowds whose agents want only a part of their speed (`world_step`, libstdc++):

| Part of the speed | 0.1 for each crowd (before) | Now |
| --- | --- | --- |
| 0.7 | passes at every step | fails at 1/240 and 1/1000 |
| 0.5 | passes at every step | fails at 1/60, 1/240 and 1/1000 |
| 0.35 | fails at 1/20, by one crowd of 0.086 | passes at 1/20 (0.127 together), fails at the other three |
| 0.2 | fails at 1/20 | fails at every step |

- **Rejected:** 0.1 for the four crowds together, the same at every step (b5bca4b4). It passed the crowds that want 0.2 of their speed.
- **What it does not catch:** `main` before #833, which passes in both forms, and an agent that brakes fully at every conflict (at every step, the reviewer's run). The sliding is guarded by #833's unit tests.

## Verification

Risk level: Full (the steps change `include/kinetra/**`)

| Check | Result |
| --- | --- |
| Kinetra `main` | at 69a6189c, merged in with b678157c |
| `cmake --build --preset ci` (warnings as errors), `ctest --preset ci`, graphics included, with #836 and #844 in | 3036 of 3036 passed |
| The same with #833 in | the build failed on a shadowed name in `avoidance.cpp`; 4ac1ed9d renames it, and the machine code of the file is the same before and after |
| `ci` preset with 4ac1ed9d, graphics included, merged locally with `integration/shadows-826`, which goes to `main` next | 3068 of 3068 passed |
| `asan` preset on that same merge, before the test change, the touched suites and their neighbors (72 test programs, without the runtime's and the presentation one) | 1834 of 1835 passed; the last, a long case of `kinetra_rolling_body_property`, still runs |
| `kinetra_avoidance_guarantee_property_tests` with 7da81812, GCC with libstdc++ and Clang with libc++, and GCC with `main`'s `avoidance.cpp` | 9 of 9 cases passed on each |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, all passed (1 skipped) |
| `clang-format`, `check_docs.py`, `check_comments.py`, `check_copies.py` | passed |
| Windows, web, Lab and the external consumer | CI on 7da81812: passed |

Each step's own evidence, tester and reviewer are in its pull request.

## Review notes

- **Lines no step's review covered**, read by a [reviewer](https://claude.ai/code/session_01PNJvEnfX6Lgqv8HJnXXGhf) of their own, no findings: the line in `pr-review/checklist.md` of 836599cf, which the review of SMB-M87/Kinetra-Lab#1479 proposed, and the renamed parameter in `avoidance.cpp` of 4ac1ed9d.
- **A test changed after it failed:** see *Decisions*, for the reviewer to judge.
- **What a caller can notice:** a route can arrive earlier, and a route with an infinite arrival is now no route (#844). With the guarantee on, agents slide along walls where they stood still, and `bound_by` names who holds the agent (#833). `WeightedGrid` accepts every length of exactly 100,000 cells (#836).

### For the next worker

- A train step gets light CI only, so a warning reaches the train unless the step builds with the `ci` preset, which makes warnings errors.
- `windows (CLANG64)` draws other random numbers than GCC's library. With `libc++-dev` installed, `clang++ -stdlib=libc++` on Linux gives the same figure as that job.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpe7ZFiayjy77r5RLv), after [the one before](https://claude.ai/code/session_01PNJvEnGGbeDTtnQaGw1GUP) · testers and reviewers of the steps: in each step's pull request · [reviewer](https://claude.ai/code/session_01PNJvEnfX6Lgqv8HJnXXGhf) of this pull request · [orchestrator](https://claude.ai/code/session_01PNJvEkk9qneYkSgmESGVPo)

Effort: 44.3k tokens written (≈ 68 pages) · 14.0M read · $4.97 at 2026-12 prices, 03:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpe7ZFiayjy77r5RLv","role":"manager","written":44305,"read":14007994,"usd":4.97,"model":"opus","at":"2026-12-23T03:18:58Z"} -->

https://claude.ai/code/session_01PNJvEpe7ZFiayjy77r5RLv

---
_Generated by [Claude Code](https://claude.ai/code)_
