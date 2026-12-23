# perf(simulation): ask a rolling body's sweeps once

*Pull request [SMB-M87/Kinetra#861](https://github.com/SMB-M87/Kinetra/pull/861), merged 2026-12-23 from `ext/847-rolling-sweeps`.*

## What and why

A rolling body asked the scene for many sweeps whose answer it already had. Now it asks each once, and every ride stays the same, bit for bit. Second half of #847; the first was #854.

Closes #847

Which sweeps #818 added, and what is needed of them:

| Sweeps | Needed on every step? | Now |
| --- | --- | --- |
| `landing()`: a body in the air looks up to six more times for the way it will stand on the ground, each time along up to eight parts of its path | Only until the normal no longer changes. On flat ground the second look already gives the same normal, and every later look repeated it. | It stops at the first look that gives back the normal it started from |
| `free_share()`: each ball's path from the start to the end of a step, for the move and again after the body is pushed out | The second time only when the push moved the ball (#818 did not add this one; it was 40% of these sweeps) | Each ball keeps its last path and answer, and asks again only for another path |

Nothing that #818 repaired is weaker: no check is left out, only repeated questions.

Per rider step or tick, on #860 with and without this change, runs taken in turn:

| | Before | After |
| --- | --- | --- |
| Sweeps per step, reference park (208 solids), random controls, seeds 1, 2, 3 | 15.0, 18.4, 12.9 | 8.3, 10.1, 6.6 |
| Sweeps per step, built park of 200 parts (563 solids), seeds 1, 2 | 16.8, 15.0 | 8.6, 7.7 |
| Step, reference park, WebAssembly | 50.5, 28.6, 28.1 µs | 43.2, 23.9, 24.5 µs |
| Step, built park, WebAssembly | 20.0, 20.9 µs | 17.8, 18.7 µs |

**The 1 ms a tick is met on average, not in the worst case.** The numbers are under *Verification*; the slow ticks have their own issue, #864.

## Verification

Risk level: Targeted (Kinetra's impact table, row `rolling_body`)

Check: Targeted, 145,640 tokens (Agent total), 2 findings, none in the code; both are fixed.

On the head 8ac1a8e5, with #860 at aeccf143 merged in:

- `cmake --build --preset dev`, then `ctest --test-dir build-dev -R '^kinetra_(rolling_body|rolling_body_property|solid_scene|camera_rig):'`: 226 of 226 pass, the slow property tests, #818's tests and "one ride has one fingerprint on every platform" included.
- Web, Emscripten 7.0.3: `ctest --test-dir build-web -LE 'soak|slow' -R '^kinetra_(rolling_body|solid_scene|solid3|camera_rig)'`: 244 of 244.
- `rolling_body.cpp` with the repository's warnings and `-Werror`: GCC 14.2 at `-O3` and a Clang 18 syntax check, clean (Clang on a6f8be1e).
- Windows: `rolling_body.cpp`, `solid_scene.cpp`, `solid3.cpp` and their tests with `-O3 -Wall -Wextra -Wpedantic -Werror`: `x86_64-w64-mingw32-g++-posix` (GCC 13) and `clang++-18 --target=x86_64-w64-mingw32 -fsyntax-only`, clean. Nothing was run on Windows: CI skips it for a pull request into the train.
- `check_docs.py`, `check_comments.py`, `check_copies.py --base origin/integration/board-827`, clang-format 23.1.5: clean. `python3 -B -m unittest discover -s tools/tests` on a6f8be1e: none fail, 1 skipped.

Eight riders that think ahead, reference park, 6000 ticks, WebAssembly under Node, seeds 1 and 2, runs taken in turn (two each, the second run in brackets where it differs). A real browser was not measured.

| Per tick | On #860 | With this change |
| --- | --- | --- |
| Average | 0.67, 0.67 ms | 0.63, 0.64 ms |
| Median | 0.64, 0.65 ms | 0.59, 0.60 ms |
| 99 of 100 ticks stay under | 1.8, 1.8 ms | 1.7, 1.8 ms |
| Worst tick | 5.3 (5.1), 5.6 (5.5) ms | 5.1 (5.2), 5.6 (5.9) ms |
| Ticks over 1 ms | 13%, 13% | 10%, 10% (11%) |

Which ticks are slow (counters, native release, on a6f8be1e): those with a burst of contacts, not of sweeps.

- In the slowest 1% of ticks (2.1 and 2.4 ms) the number of rider steps is 22 and 31, against 20 and 23 in all ticks, but four or five of them take over 100 µs each and together 1.1 and 0.8 ms. Sweeps take 0.09 and 0.11 ms of such a tick, about 4%.
- A step over 100 µs has about 12 solids near the board instead of 3, and asks for the distance to a solid 1000 to 1700 times instead of about 130. It happens in the air, at a landing, on one to three wheels and on four: what they share is the number of solids near.

No recorded ride changes by this pull request. Not in the repository:

- All rides and the eight riders of the table have the same fingerprints before and after, native and in WebAssembly.
- Kinetra-Lab's Skatepark tests (`ext/262-riders` at 29e8d906, all but the soak tests): 272 of 278 pass, and the same six fail with the same output with and without this change, `first-ride` among them. They come from the board of #860: on the train before it all 278 pass. With the Lab half of #827 (SMB-M87/Kinetra-Lab#1556 at 0f5b5f5c) on #869, which holds #861, all 299 pass; it changes what the two tests about a thin lip expect. That branch does not hold the riders of `ext/262-riders`.

Three deliberate faults are caught by the existing tests (counted on a6f8be1e): an old answer for another end of the path fails 16 tests, the landing's look stopped one round early 4, an answer lost 1.

The check added three tests: each ball is swept over its own path, with its own radius, and no answer outlives its step. Its own random rides, in another park, also stay bit for bit the same; the saving there is 30% of the sweeps (16.1 to 11.3 a step), less than in the lab's rides.

## Review notes

Stacked on #860 (`ext/827-board-collides`): until that merges, this page shows its changes too. This pull request's own change is `git diff origin/ext/827-board-collides...HEAD`, one file, 20 lines more and 7 less. It merges after #860.

### For the next worker

- State: #860 at aeccf143 is merged in, the measurement is repeated on it, the Windows check and the check subagent are done. Left: the merge, after #860. #869 is stacked on this.

- Sweeps are now about a sixth of a step in the reference park. The next gain is in the distances, which make the slow ticks: #864, done in #869, and in the board's look along its path: #889.
- Measure the riders over thousands of ticks: the first 200 hide the slow ones (worst tick 2.2 ms there, 4.0 ms over 6000).

Sessions: [worker](https://claude.ai/code/session_01X7aQDFU3cHnGkGNGJSZb33) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01X7aQDFU3cHnGkGNGJSZb33

Effort: 74.3k tokens written (≈ 114 pages) · 18.2M read · $8.74 at 2026-12 prices, 10:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFU3cHnGkGNGJSZb33","role":"worker","written":74344,"read":18179425,"usd":8.74,"model":"opus","at":"2026-12-23T10:13:22Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
