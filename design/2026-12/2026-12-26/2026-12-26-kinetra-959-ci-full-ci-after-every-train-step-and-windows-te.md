# ci: full CI after every train step, and Windows tests four at a time (#955)

*Pull request [SMB-M87/Kinetra#959](https://github.com/SMB-M87/Kinetra/pull/959), merged 2026-12-26 from `ci/955-train-step-full-ci`.*

## Problem

Part B of the issue for Kinetra: a train's full CI result is known only at its end, and a pull request's run takes a median of 25.9 minutes. Windows sets that length in 19 of the last 20 full runs. Its builds take about 0.6 minutes (99 % and 97 % of the compiles come from the cache); 17 of its 22 minutes are the native tests, which ran one at a time.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where Windows gets its time back | The tests of CI's presets (`headless`, `ci`, `gles3`, `windows-*`) run four at a time, as Lab's do | The machine has four cores. The number of jobs stays the same, so nothing waits longer for a runner |
| Tests that open the runtime's window | On Windows they run alone (`RUN_SERIAL`) | They read the keyboard focus, and four windows on one desktop take it from each other: the first parallel run on CLANG64 failed one of them |
| Splitting Windows over parallel jobs | Not here; Lab does it | Only needed if four at a time does not get under 15 minutes |
| A compiler cache kept for pull requests | Not here; Lab does it | Pull requests already restore `main`'s cache with 95 to 99 % hits, so at most half a minute is left to win, and every saved cache pushes others out |
| The full run of a train | Every push to `integration/**`, compared with `main`; a newer step does not cancel it | The issue's decision 2: red is found per step. Comparing with the step before would skip the builds after a docs-only step |
| Its gate's name | `checks (train)`, not `checks` | The run tests the branch without `main`'s newer changes, so it must not satisfy the check `main` requires. `merge_pr.py` leaves out that whole run once `checks` is there |
| How the train's pull request reads it | `changes` looks for the run of the push of the same head, a job `train` waits for it, and `checks` passes on its result | Only when the merge commit holds exactly the head's files, no Lab pull request belongs to this one or to the last step, the run started within the hour, and the train does not change `ci.yml`, `train_run.py` or `lab_ref.py`. In every other case, an unreadable answer included, it builds as before |
| The skills' lines on trains | Changed here: `orchestrate` (merge train) and `verify` (train step) | Decided by orchestrator 32 at 11:00 UTC on 26 December: the skill text must say what `ci.yml` does from the same merge |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A step's merge starts the full run and a later one does not cancel it | `test_ci_concurrency.py`, `test_ci_train_step.py` | Full |
| The train builds nothing when that run exists, and is red when that run is red | `test_ci_train_step.py`, `test_train_run.py` | Full |
| A train behind `main`, from a fork, paired with Lab or without a run builds | the same | Full |
| A run older than an hour is not read | `test_train_run.py` | Full |
| A train that changes `ci.yml`, `train_run.py` or `lab_ref.py` builds | `test_workflow_hardening.py`, `test_ci_train_step.py` | Full |
| The runtime's window tests run alone on Windows | `test_alone_tests.py`, and both Windows jobs | Full |
| The same tests run, only at the same time | test counts of parallel and serial runs | Full |

## What and why

Part of SMB-M87/Kinetra#955 (decisions 2 and 4). Lab gets its own pull request after this one, and uses `tools/train_run.py` from here. No test, suite, platform or time limit changes.

## Verification

Risk level: Full (impact table, area `ci` and `tools`).

- `python3 -B -m unittest discover -s tools/tests` on `f0b48b9b`: 847 tests, OK (1 skipped)
- `python3 -B tools/check_comments.py`, `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`: OK
- actionlint 1.7.12 on the workflows: no findings
- `cmake --preset P && cmake --build --preset P`, then `ctest --preset P` on 4 cores, 0 failures in every run (on `25c1ff10`; since then only the Windows build changed):

| Preset | Tests | Parallel (s) | `-j 1` (s) |
| --- | --- | --- | --- |
| `ci` | 3615 | 127, 127, 136 | 306 |
| `headless` | 2613 | 36, 38 | 140 |
| `gles3` | 459 | 65 | not run |

- 348 tests that use clocks, ports or temporary files: 20 times each with `-j 8`, 0 failures. The 7 Mosquitto tests: 25 times in parallel, 0 failures.

**CI durations** (minutes, from the Actions API)

| | Before, median of 20 (range) | [This pull request](https://github.com/SMB-M87/Kinetra/actions/runs/51938341774), `f0b48b9b` | [The same commit as a train's push](https://github.com/SMB-M87/Kinetra/actions/runs/51938527953) |
| --- | --- | --- | --- |
| `windows (UCRT64)` | 22.4 (max 29.1) | 13.5 | 13.4 |
| `windows (CLANG64)` | 21.4 (max 27.4) | 9.6 | 10.0 |
| `linux` | 11.8 (max 15.3) | 7.0 | 5.8 |
| `web` | 9.1 (max 12.8) | 11.8 | 9.8 |
| `lab` | 8.6 (max 12.0) | 14.1 | 14.3 |
| Whole run | 25.9 (19.2 to 42.6) | 15.4 | 17.6, of which 3.0 waiting for a runner for the last job |

Both runs are green. `lab` was the longest job in both: 84 % of its compiles missed the cache, because `main` last saved it before today's merges in Lab. With its median time Windows sets the length again, at 13.5 minutes. So the whole run is at the goal of 15 minutes, not far below it.

The push went to `integration/955-check`, a branch made for this check: its full run started by itself, compared with `main`, and its gate is named `checks (train)`.

Not verified yet: a real train's pull request that reads such a run. The first train after the merge shows it.

## Review notes

Tester: 134k tokens (Agent total), 3 findings, all fixed in `a949dd0d`.

Reviewer: ready to merge on `f0b48b9b`, four points of round 1 fixed. Its proposed checklist line (compare what another run built and its age, not only the head) is not added: this is the only gate that reads another run, and its tests hold both.

SMB-M87/Kinetra#387 stays open: it asks whether both Windows toolchains must run on every pull request, and nothing here changes that. Its reason weakens, as Windows now takes about half the time.

### For the next worker

- The proxy refuses `actions/caches`, so how full the cache store is could not be read.
- Tests that compare measured times are the first to look at if a parallel run turns red: `tests/solid_scene_tests.cpp:2709`, `tests/mqtt_broker_tests.cpp:1294`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn4ontisnWaAyQaYis) · tester: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEkoBAbUA2RNAX5XemX)

Effort: 192.9k tokens written (≈ 297 pages) · 38.2M read · $18.78 at 2026-12 prices, 11:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn4ontisnWaAyQaYis","role":"worker","written":192863,"read":38182375,"usd":18.78,"model":"opus","at":"2026-12-26T11:24:00Z"} -->

https://claude.ai/code/session_01PNJvEn4ontisnWaAyQaYis

---
_Generated by [Claude Code](https://claude.ai/code)_
