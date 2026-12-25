# feat(simulation): a schedule counts from seconds

*Pull request [SMB-M87/Kinetra#945](https://github.com/SMB-M87/Kinetra/pull/945), merged 2026-12-25 from `feat/schedule-from-seconds`.*

## Problem

`kinetra::Schedule` repeated in whole ticks. An interval that is no whole number of ticks therefore drifted, by a different amount at each tick rate, so Lab's Demo could not use it for its waves and keeps its own copy of the arithmetic (the plan in SMB-M87/Kinetra-Lab#1537, step 0). Doors that open for a while need the same answer.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Unit | `first`, `every` and `lasting` in seconds (`double`); every question takes the tick and the tick rate | Occurrence n starts at `first + n * every` seconds and is rounded on its own, so nothing accumulates and one schedule serves every rate |
| Rounding of a start | The nearest tick, half a tick up, also from a rounding error below the half: a billionth of a tick, or four steps of a `double` where that is more, at most an eighth of a tick; a start before half a tick is tick 0 | `first + n * every` and the product with the tick rate each round, so a start on the half can end just below it (0.01 s, occurrence 29, 50 per second); the clocks use the same billionth, and the error grows with the tick. A start is a moment. `ticks_in` gives at least 1 because it measures a length, so it is not used here |
| The end of an occurrence | Its last second, rounded on its own; one of a whole interval ends where the next one starts, taken from the same sum | Two sums of the same second can differ in the last bit, which would leave a gap of a tick |
| A length shorter than a tick | Runs for one tick; a length of 0 still never runs | What has a length is seen at every tick rate, as `ticks_in` does for a length |
| Two starts on the same tick | Both count in `starts_up_to`; `starts_at` is true once; `ticks_to_next_start` goes to the next tick that has a start, never 0 | A caller that counts starts misses none, and one that jumps from start to start always moves on |
| Very large ticks | Whole ticks are exact up to 2^53. The half was right for each of 396,000 random schedules in whole milliseconds up to 2^41 ticks (290 years at 240 per second); far above, a start just below the half can go up. After 2^53 a start lies on a tick that a `double` can hold. A start past the largest tick never happens. No overflow | 2^53 ticks at 240 per second is more than a million years |
| Counting the starts | A binary search over the occurrences, at most 64 steps | The start ticks never decrease, so it is exact where a division needs corrections; it stays a constant expression |
| The start in seconds | `start_of(schedule, n)`, empty past the last occurrence and for a start that no `double` can hold | Lab orders waiting groups by it |
| A tick rate that is not finite and positive | `std::invalid_argument`, as `TickClock` does | There is no useful answer |
| The version in ticks | Replaced | Nothing uses it yet |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No drift at any tick rate, also at occurrence 9,999,999 | "each start is the tick nearest to its own second, at every tick rate" | `kinetra_schedule` |
| A whole interval leaves no gap | "an occurrence of a whole interval leaves no gap at any tick rate" | `kinetra_schedule` |
| Two starts on one tick, lengths under a tick, a start at 0 s | A case each | `kinetra_schedule` |
| The largest ticks and settings | "the largest ticks and settings do not overflow" | `kinetra_schedule` |
| `validate` and the tick rate refuse what the contract says | Three cases | `kinetra_schedule` |
| What the version in ticks proved | Its cases, asked at one tick per second; the tick by tick comparison also at 60 and 144 | `kinetra_schedule` |

## What and why

Part of SMB-M87/Kinetra-Lab#911

`Schedule` counts from seconds, so Lab can use it for waves and for doors and drop its own `start_of`. No game rule moves into the engine.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_schedule_tests` (GCC) | passed, no warnings |
| `ctest --preset dev-fast -R '^kinetra_schedule:'` | passed, 23 of 23 with the tester's three |
| `clang++ -fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the suite, which includes the header | passed |
| The same syntax check for a 32-bit target | passed; the first push failed it in CI's `web` job, an index in the new test, fixed in 92006f44; CI's `web` job is green since |
| The suite with GCC under the address, undefined and float-cast-overflow sanitizers | passed |
| `clang-format --dry-run --Werror` on both files | passed |
| `check_comments.py`, `check_copies.py --base origin/main` | passed; the places it still names use "schedule" for something else |
| `check_docs.py` | passed, without its wiki checks (no `origin/wiki` in the clone) |
| `python3 -B -m unittest discover -s tools/tests` | 8 of 812 fail locally, the same 8 in `test_check_docs` without this change: they expect `SMB-M87/Kinetra` and this clone is named `SMB-M87/kinetra`. CI's `linux` job passed on 92006f44 |

## Review notes

In the tests of the version in ticks, two values changed beyond the unit, because a `double` cannot hold them:

- "a schedule that begins late": the largest delay is 2^54 - 40 ticks, it was the largest tick - 40.
- "the largest ticks and settings do not overflow": the exact answers are asked at 2^53, and the largest start is the largest `double` below 2^64.

### For the next worker

- For an occurrence of a whole interval pass `every` itself as `lasting`: the comparison is exact, so a computed `3 * 0.1` is longer than `0.3` and refused.

- Lab's `ticks_from_start` gives a start between 0 and half a tick as tick 1; `Schedule` gives tick 0. Compare the elapsed time with the same rounding when `RuleRunner` changes over.
- CI's `web` job has a 32-bit `size_t`: do not index a container with a tick.
- The wiki page `Engine-runtime-clocks`, *Rules that repeat or last a while*, describes the version in ticks; the writer changes it after the merge.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnHuLUgtpMRwP1EXNt) · [orchestrator](https://claude.ai/code/session_01PNJvEnnxKnJkYqFyjmXJRU) · [tester](https://claude.ai/code/session_01PNJvEkHgsiRNABAZZzLmLi) · [reviewer](https://claude.ai/code/session_01PNJvEpJfXhvKRucMTsnGhk)

Effort: 27.0k tokens written (≈ 42 pages) · 2.4M read · $2.10 at 2026-12 prices, 14:36 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnHuLUgtpMRwP1EXNt","role":"manager","model":"opus","step_model":"opus","written":27014,"read":2375474,"usd":2.10,"at":"2026-12-25T14:36:28Z"} -->




---
_Generated by [Claude Code](https://claude.ai/code)_
