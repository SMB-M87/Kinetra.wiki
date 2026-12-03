# feat(experiment): run an experiment's matrix on a pool of threads

*Pull request [SMB-M87/Kinetra#163](https://github.com/SMB-M87/Kinetra/pull/163), merged 2026-12-03 from `feat/experiment-runner`.*

Step 4 of the plan of [Optimization 1](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#plan-in-pull-requests) (SMB-M87/Kinetra-Lab#243). Built on #161 (merged), whose `Kinetra::Experiment` library it adds to; based on `main`.

## Problem

Kinetra-Lab's i4sim sweep (`labs/i4sim/tests/sweep.cpp`, `sweep_runs` and `run_sweep`) runs modes × floors × seeds on every hardware thread with results independent of the thread count. The harness of the design needs that runner for all three labs, and a runner without a game rule is a mechanism, so it belongs in Kinetra (D2): [where it lives](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-test-foundation#where-it-lives).

Goals:

- `kinetra::Experiment` and its runner, moved out of i4sim's sweep without i4sim: a matrix of variants × scenarios × seeds, a filter, the runs in matrix order, and a pool of threads.
- Results do not depend on the thread count, and come back in matrix order.
- A throwing run is reported after every thread has stopped.

Non-goals: Lab's use of it (step 5, which converts the sweep and keeps `runs.csv` unchanged), reading experiment files, writing `runs.csv`, replay commands and event logs (Lab: file formats and command lines).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Names | `Experiment` (variants, scenarios, seeds), `ExperimentRun`, `ExperimentFilter`, `experiment_runs()`, `run_experiment()`, `run_parallel()`, `default_jobs()` in `kinetra/experiment/runner.h` | The design's words: a variant is what is compared, a scenario what a run is played on; i4sim's modes and floors map onto them |
| What a run is | A callable of the `ExperimentRun`, its result any movable type; `run_parallel(count, jobs, task)` underneath for callers without a matrix (#248's search) | The runner knows no lab and no result type |
| Order | Variant, scenario, seed, each in the experiment's order, the filter's order ignored | i4sim's order (mode, floor, seed), so step 5 changes no `runs.csv` line |
| Which error leaves | The stop flag is read before a run is taken, never after, so every run taken runs; the error of the lowest index that threw is rethrown after all threads joined | i4sim's runner checks after taking, so a taken run could be skipped and a later run's error reported, depending on the threads. Now the error is deterministic when runs throw deterministically |
| Invalid input | `std::invalid_argument`: empty lists, empty or duplicate names, duplicate seeds, unknown filter values, zero jobs | i4sim threw `std::runtime_error` for its filter and clamped jobs to 1; step 5 adapts its messages. A duplicate would break the pairing by scenario and seed |
| Threads | `Kinetra::Experiment` links `Threads::Threads` privately | What `std::thread` needs on every platform; the consumer shows it reaches an outside project |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Matrix order | 2 variants × 2 scenarios × seeds `{5, 3}`: the eight runs in i4sim's sweep test order | Contract |
| Filters | By one value of each list, by one list, two variants in reverse order (matrix order kept); unknown values throw | Contract |
| Results independent of threads, in matrix order | 60 runs whose work shrinks along the matrix (later runs finish first), each value unique to its run: equal to the direct computation on 1 thread, and equal on 2, 3, 8, 64 and 200 threads | Contract |
| Every run once | 37 counters on 1, 4 and 100 threads; zero runs call nothing | Contract |
| A throwing run after every thread stopped | Run 5 of 200 throws on 1, 2 and 8 threads: its error leaves, and every run that started had ended; on one thread no run after it started | Contract |
| First error in order | Runs 9 (slow) and 12 (fast) throw: "run 9" on 1, 3 and 16 threads, 20 times each | Contract |
| Public target from outside | Consumer: 2 × 1 × 3 on two threads, seeds in matrix order | Consumer |
| Data races | `runner_tests` under GCC's ThreadSanitizer, 3 runs | Manual |
| Nothing existing changes | Every suite on GCC (`ci`) and Clang, warnings as errors | Full |

## What and why

[runner.h](include/kinetra/experiment/runner.h) and its implementation, `kinetra_runner_tests`, the module guide [src/experiment/README.md](src/experiment/README.md) (runner, invariants, the stop-flag pitfall), README, architecture, test map, targeted tests and consumer. Additive: Lab's sweep is untouched until step 5.

Refs SMB-M87/Kinetra-Lab#243

## Verification

| Command | Result |
| --- | --- |
| `cmake --preset ci && cmake --build build-ci && ctest --preset ci` (GCC 13, warnings as errors, graphics on offscreen Mesa) | 790/790 passed |
| Clang 18, Release, `KINETRA_WARNINGS_AS_ERRORS=ON`, headless, `ctest` | 696/696 passed |
| `kinetra_runner_tests` 60 times beside four busy test processes | 60/60 passed |
| `g++ -fsanitize=thread` build of `runner_tests.cpp` + `runner.cpp`, 3 runs | 8/8 passed, no warning |
| External consumer with `CONSUMER_GRAPHICS=ON` | Builds, exits 0 |
| `tools/check_docs.py`, `tools/check_test_input.py`, clang-format `--dry-run --Werror` on all sources | Clean |
| CI on this pull request (Ubuntu, MSYS2 GCC and Clang) | Pending at push |

Mutations, each run and restored (8/8 after): results stored in completion order fail *results do not depend on the number of threads*; a failure that does not stop the pool fails *a throwing run is reported…*; the last error instead of the first fails both error cases; zero jobs accepted fails its case; detached threads instead of joins fail three cases.

## Review notes

- **A flaky bound removed before pushing.** A first version bounded how many runs start after a failure on several threads; that depends on the scheduler (it failed 2 of 6 runs). The bound now holds only on one thread, where it is exact.
- **Results of the other runs are lost when one throws**, as in i4sim's sweep: the error is the report. A caller that wants partial results catches inside its run.
- **i4sim's `run_sweep` keeps its own copy until step 5** moves it onto this runner; the two differ only in the stop-flag order and the exception type.

---
_Generated by [Claude Code](https://claude.ai/code)_
