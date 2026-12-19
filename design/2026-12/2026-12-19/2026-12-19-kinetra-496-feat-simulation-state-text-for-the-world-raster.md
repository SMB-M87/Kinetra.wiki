# feat(simulation): state text for the world, raster, pipeline switches and random engine (#426 step 5b)

*Pull request [SMB-M87/Kinetra#496](https://github.com/SMB-M87/Kinetra/pull/496), merged 2026-12-19 from `feat/426-demo-dotio-snapshot`.*

## Problem

Demo and Dotio hold engine internals that had no state text yet: the physics `World` (Demo's bodies and their slots), the `OccupancyRaster` behind Demo's flow fields, a `Pipeline`'s switches and an `Every<N>` phase (Dotio's decision runs every third tick), and the `std::mt19937` engines both labs draw from. Step 5 of the plan in #422 stores and restores a lab's whole state (D5: a full store and restore, no recipe plus replay), so these get theirs here. The review of SMB-M87/Kinetra-Lab#1045 also found that `MakeWay`, `RightOfWay` and `StallDetector` read per-mover tables of any length at restore.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Per-mover tables | `restore_state(in, movers)` refuses more trips, grants or tracks than `movers` (default 2^24); `MakeWay` also refuses attempts that do not match its trips | A table indexed by mover holds no mover past the fleet; the default keeps existing callers compiling, and Lab's i4sim passes its fleet size |
| `World` | Stores the settings, every body with its slot, generation and sleep flag, the slot table and the free list; restore checks that handles, slots and the free list agree, validates bodies and settings, and leaves the world unchanged on a throw | The slot and generation are what a handle means, so a restored handle must name the same body; derived indexes (frozen, fixed bodies) are rebuilt |
| `OccupancyRaster` | Its revision and cells; restore re-blocks its navigation from the cells | Navigation is derived from the cells |
| `Pipeline` and `Every<N>` | `store_switches`/`restore_switches` (one line of bools, the format i4sim already wrote) and `Every::store_state` (phase and whether it ran; refuses a phase outside [0, N)) | Lab's i4sim had its own copy of the switch helpers; Dotio needs the phase |
| `std::mt19937` | Free `store_state`/`restore_state`: the untempered words of the engine's next 624 draws (taken from a copy); restore tries the texts a library may read (the batch, with libstdc++'s position 0, or the batch before it) and keeps the first that draws exactly those words and the batch after them | The library's own text does not round-trip under newer libc++ (the web build), which draws in batches but reads its text as if it did not; the stored words are the same under every library |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A world stored in a busy state restores into a fresh and a used world and steps 60 ticks the same, with an insert at tick 30 | `state_tests.cpp` | Targeted |
| A world refuses a wrong generation, generation 0, an unknown slot, a broken free list and a massless body, and is unchanged after | `state_tests.cpp` | Targeted |
| Raster, pipeline switches with `Every`; damaged text refused | `state_tests.cpp` | Targeted |
| A random engine restored after 0, 1, 623, 624, 625, 1000, 1247 and 1248 draws draws 2000 numbers as the original; the stored words temper into its next draws; a word past 32 bits refused | `state_tests.cpp` | Targeted |
| Per-mover tables larger than the fleet are refused | `state_tests.cpp` | Targeted |

## What and why

Part of #426. The engine half of step 5's second pair (Demo and Dotio); the Lab pull request that uses it follows and points `external/Kinetra` at this branch.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev-fast`: all pass after the merge of `main`; `kinetra_state_tests` 24/24.
- `tools/check_comments.py --base origin/main` and `python3 -B -m unittest discover -s tools/tests`: OK.
- clang-format clean on the changed files; `tools/check_docs.py` and `tools/check_copies.py --base origin/main` OK.
- Risk level: Targeted (simulation rows of `tools/verify/impact.md`); the Lab pull request is Full and its tester and reviewer read both.

## Review notes

- Merged `main` once (2151e89) to follow the no-comment rule; the conflicts were the doc comments `main` removed.
- `World::restore_state` reads everything into locals and moves them in only after every check, so a throw leaves the world as it was.

### For the next worker

- `std::mt19937`'s `operator==` under libstdc++ compares the raw representation, so a restored engine draws the same but may not compare equal; tests compare draws.
- Kinetra `main` forbids comments in own source (#438); `pipeline.h` takes the writer and reader as template parameters so that its suites reach no more headers (the impact-table test).
- Evo's `random_state` in Lab can move to this store in a later step.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkGxj8QUs6bjhKmPeL) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 246.1k tokens written (≈ 379 pages) · 82.5M read · $26.83 at 2026-12 prices, 00:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkGxj8QUs6bjhKmPeL","role":"worker","written":246132,"read":82459485,"usd":26.83468148,"model":"opus","at":"2026-12-19T00:45:00Z"} -->

https://claude.ai/code/session_01PNJvEkGxj8QUs6bjhKmPeL

---
_Generated by [Claude Code](https://claude.ai/code)_
