# feat(experiment): paired statistics for comparing builds over seeds

*Pull request [SMB-M87/Kinetra#161](https://github.com/SMB-M87/Kinetra/pull/161), merged 2026-12-03 from `feat/experiment-statistics`.*

Step 2 of the plan of [Optimization 1](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (SMB-M87/Kinetra-Lab#243). The design and its decisions D1–D15, settled with the user on 2026-12-03, are in that document; this pull request carries them out for the statistics. Steps 3 (`ProgressWindows`) and 4 (the runner) follow as their own pull requests.

## Problem

Lab's recordings ask *did anything change?*; an optimization changes results on purpose and needs *is it better, with confidence?* The answer is a paired comparison of a candidate with a baseline over seeds and scenarios. Its mathematics belongs in Kinetra: Lab holds no mathematics (`tools/math_check`), and #248's search will call the same functions (D2).

Goals, each proved in the test plan:

- The paired statistics of the design: a bootstrap interval (paired, stratified by scenario, percentile, from a fixed seed, D3), `d_z`, the rule of three, equivalence (two one-sided tests) and Holm's correction (D14).
- Their values match reference values computed outside Kinetra.
- The same seed gives the same interval, to the bit.
- Zero variance, one pair, too few pairs and empty input give defined results.

Non-goals: the runner (step 4), the verdict over tiers and margins, `runs.csv` and `report.md` (Lab, steps 5 and 6).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the statistics live (D2 left `simulation/statistics.h` or a new library open) | A new headless target `Kinetra::Experiment`, layer `include/kinetra/experiment/`; step 4 adds the runner to it | Statistics are not simulation; the runner joins them, so the target the design names exists from the start. It links nothing: it includes only the header-only `random.h` |
| Pooling over scenarios | The statistic is the mean of the scenarios' mean differences, each scenario weighing the same; a resample draws within each scenario | The design's "scenario-stratified mean difference"; with every scenario run on the same seeds it equals the mean of all pairs |
| Reproducibility | The order of draws and sums is part of `stratified_bootstrap()`'s contract: one `std::mt19937`, `uniform_index()` per draw, resample by stratum by draw | A report is reproducible to the digit (D3), and an independent implementation can check it |
| Percentile | Linear interpolation between order statistics (numpy's default quantile) | A known definition that a reader can recompute |
| Too few pairs | `minimum_pairs` (default 10, the design's): below it in any stratum there is an estimate but no interval and no p-value | A few pairs resampled give an interval far too narrow |
| Holm and intervals | `holm_adjusted()` for p-values, and `holm_levels()`: the level each candidate's interval is taken at, `alpha / (m - k + 1)` until the first hypothesis kept, whose level the rest share | Intervals that agree with Holm's decisions; the bootstrap's p-value (`bootstrap_p_value()`) feeds both |
| Equivalence | `equivalent(interval, margin)`: the interval within `[-margin, margin]`, bounds included; the caller takes the interval at `1 - 2·alpha` | With margin zero an A/A interval of zero width at zero is equivalent, as i4sim's first tier (no margin, D4) needs |
| What is undefined | Absent (`std::optional`), never zero: `d_z` without spread, a relative change against a zero baseline, a correlation of a side that does not vary | A report shows "–", not a false zero |
| Extra helpers | `describe()` (n, mean, sd, median, min, max) and `summarize_pairs()` (means, mean difference, `d_z`, relative change, higher/equal/lower, correlation within pairs) | The columns of the design's `summary.csv` and `comparison.csv`, which Lab may not compute itself |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Values match an independent computation | `kinetra_statistics`: every function against constants from [tests/statistics_reference.py](tests/statistics_reference.py), which uses numpy for descriptions and its own MT19937 (checked against the standard's 10,000th value and numpy's generator), `uniform_index()` in float32 and quantile for the bootstrap | Contract |
| Stratification | Two floors of 10 and 13 pairs against the reference; the estimate differs from the mean of all 23 | Contract |
| Same seed, same interval | Two bootstraps with seed 5489 equal bit for bit; seed 2026 differs | Contract |
| Zero variance, one pair, too few, empty | Zero-width intervals; A/A at zero: `[0, 0]`, p = 1, equivalent at margin 0; nine pairs and one pair: estimate but no interval, unless `minimum_pairs` is 1; no strata and an empty stratum: no estimate | Contract |
| Invalid input | Nonfinite values, mismatched spans, zero resamples, confidence 0, 1 or NaN, negative margin, p outside [0, 1] throw | Contract |
| Public target works from outside | Consumer links `Kinetra::Experiment` and checks an interval above zero | Consumer |
| Nothing existing changes | Every suite on GCC (`ci` preset) and Clang, warnings as errors | Full |

## What and why

`Kinetra::Experiment` with [statistics.h](include/kinetra/experiment/statistics.h): the paired statistics Lab's harness (`kinetra_bench`, step 5 on) and #248 need, with `///` contracts and the module guide [src/experiment/README.md](src/experiment/README.md). Architecture, conventions (a fourth layer), the README, the test map, the targeted-test table and the consumer follow. Purely additive: no existing file changes behavior.

Refs SMB-M87/Kinetra-Lab#243

## Verification

| Command | Result |
| --- | --- |
| `python3 tests/statistics_reference.py` | Prints the constants the suite pins; its generator checks pass |
| `cmake --preset ci && cmake --build build-ci && ctest --preset ci` (GCC 13, warnings as errors, graphics on offscreen Mesa) | 782/782 passed |
| Clang 18, Release, `KINETRA_WARNINGS_AS_ERRORS=ON`, headless, `ctest` | 688/688 passed |
| External consumer with `CONSUMER_GRAPHICS=ON` | Builds, exits 0 |
| `tools/check_docs.py`, `tools/check_test_input.py`, `unittest discover -s tools/tests`, clang-format `--dry-run --Werror` on all sources | Clean |
| CI on this pull request (Ubuntu, MSYS2 GCC and Clang) | Pending at push |

Mutations, each run and restored (the suite back at 19/19): the quantile without interpolation fails *strata resample apart…*; strata weighted by size fails five bootstrap cases; Bonferroni instead of Holm fails *Holm adjusts…*; Holm's levels that never stop fail *Holm's levels stop…*; an ignored seed fails *the same seed…* and the reference case; no minimum of pairs fails *too few pairs…*; strict equivalence bounds fail the equivalence and A/A cases; a one-sided p-value fails the zero-heavy and noise case.

## Review notes

- **Bit for bit across platforms.** The bootstrap uses only `+`, `/`, sorting and `uniform_index()` (raw MT19937 bits, float32 products), so it is exact on every toolchain; the suite still compares with a relative 1e-12, as `std::log` in `log_ratios()` and `std::sqrt`'s neighbors may differ between C libraries. The header says so.
- **Holm intervals are the usual approximation.** Exactly Holm-compatible simultaneous intervals (Strassburger–Bretz) are wider for rejected hypotheses; `holm_levels()` gives intervals that agree with Holm's decisions, which is what the verdict reads.
- **The p-value can be 0** with 10,000 resamples on the same side; Holm handles it, and a report should print `< 1e-4`.
- **One file in the new layer.** The conventions ask for two files per topic; step 4 adds the runner's header to `experiment/`.

https://claude.ai/code/session_01PNJvEoV1brhpAphge38CTK

---
_Generated by [Claude Code](https://claude.ai/code)_
