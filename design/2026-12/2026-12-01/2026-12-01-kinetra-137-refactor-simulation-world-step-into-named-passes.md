# refactor(simulation): World::step into named passes

*Pull request [SMB-M87/Kinetra#137](https://github.com/SMB-M87/Kinetra/pull/137), merged 2026-12-01 from `refactor/world-step-passes`.*

Second step of the engine lane of the refactor program ([#121](https://github.com/SMB-M87/Kinetra/issues/121)), after #135: `World::step` split into named passes. Kinetra only; no public header changes and no result changes, so Lab needs no change.

## What and why

`World::step` in `src/simulation/physics.cpp` was 144 lines with five lambdas: validation, the broad phase, force integration, the swept event loop with its choice of the earliest contact, and six correction passes, all in one body. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#cosmetic-proposed-and-accepted-by-silence) settled on 2026-11-30 that it becomes named passes inside Kinetra (force integration, the swept event loop, the correction passes), with the same bits.

`World::step` is now 47 lines: it validates, prepares the broad phase and calls the passes in order. The passes are free functions in an unnamed namespace of `physics.cpp`:

| Pass | What it does |
| --- | --- |
| `integrate_forces` | Gravity and each body's acceleration onto the velocity, once per substep |
| `run_swept_events` | The swept event loop: index the swept boxes, advance everyone to the earliest contact, resolve that pair, until the substep or the event budget is used up; returns the time the budget left over |
| `earliest_swept_event` | The choice of one event: the earliest approaching contact among the candidate pairs, with the closing-speed tolerance and the resting slop, ties by pair order |
| `advance` | Moves every body along its velocity |
| `correct_overlaps` | One discrete correction pass over the candidate pairs, in body order |

`linear_velocity`, `sweep_supported` and `swept_bounds` are the three small lambdas as functions. The numbers 2, 6 and 8 get names: `step_substeps`, `correction_passes`, `events_per_moving_body`.

Choices this step made within the design, none of them visible outside `physics.cpp`:

- **Free functions, not private members.** `World` is declared in the public `physics.h`, so a private member function per pass would change that header, which this step may not. The passes take the bodies and their boxes as spans.
- **The broad phase stays in `World`.** `index_fixed_bodies()` and `candidates()` are private members that already exist in the header; a pass reaches them through two callables that `World::step` passes in (`index`, `overlapping`), as template parameters, so the calls stay direct. These are the two lambdas that remain in `World::step`.
- **The order of every operation is kept**, including where the index of fixed bodies is rebuilt (at the first pass, after the first force integration), so an exception leaves the same state behind.

The module guide names the passes in *How it works*.

Part of #121, which stays open for the public split of `Runtime` and of `debug_view.h`, last in the program.

## Verification

On Ubuntu 24.04 with GCC 13.3, at `aa8ac6d`; `main` is `ba7f744`.

- **The same bits.** A scratch program (not committed) builds 400 seeded scenes: 2 to 121 circles, boxes and convex polygons, fixed, controlled and dynamic, with and without spin, gravity and acceleration, at three time steps, at grid cells from 0.75 to 6, some 5000 units from the origin, with one body moved by the caller between steps. It steps each scene 90 times and hashes, after every step, the bits of every body's position, velocity, angle and angular velocity, `candidate_pairs()` and `sweep_budget_exhausted()`. 36 000 steps, 4 694 652 candidate pairs, 23 steps with the budget exhausted. The hash is `de65f242af6f3b9b` on `main` and on this branch, with GCC at `-O0` (`dev`) and `-O2` (`release`) and with Clang 18.1.3 at `-O2`: six builds, one value.
- Failure evidence for that check: with `correction_passes` set to 5 the hash becomes `3525be6ccec342f5`.
- `cmake --build --preset dev` of the six physics suites, without warnings; `ctest --preset dev -R '^kinetra_(behavior|polygons|sweeps|translation_sweeps|moving_contacts|contact_response)'`: 170 of 170 passed.
- `cmake --workflow --preset ci` (GCC, warnings as errors, every test with the graphics cases on SDL's offscreen driver and software Mesa): 576 of 576 passed.
- `cmake --workflow --preset headless`: 489 of 489 passed.
- Clang 18.1.3 on `physics.cpp` with the warning set and `-Werror`: no warnings.
- **Lab's recorded results.** Lab `main` (`71c55c4`) with `external/Kinetra` at this branch, `cmake --workflow --preset ci`: built without warnings, 558 of 558 passed, among them the golden, characterization and inspector-trace suites, the 15 soak runs and the 58 graphics cases with the smoke runs.
- Time of the scratch program, release build, three runs each: `main` 3.37, 3.14, 3.32 s; this branch 3.41, 3.36, 3.21 s. No difference beyond the spread.
- `clang-format` 23.1.5 `--dry-run --Werror` on `physics.cpp`, `python3 tools/check_docs.py` (40 files), `git diff --check`: passed.
- The pull request's CI at `aa8ac6d`: `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `checks` passed.

## Review notes

- **No new test in the repository.** The hash depends on the C library through rotated boxes, so by the checklist it is no constant to record; the six physics suites and Lab's recorded results are the standing net, and the scratch comparison is this change's proof. It ran on Linux only; on Windows the suites in CI are the check.
- **Two lambdas remain in `World::step`**, for the reason above. They go when a later step may change `physics.h` (a broad-phase class of its own, or private members); that is a choice for the public split, not taken here.
- **`event_budget` is computed from `moving_ids_.size()`** instead of a separate count of the same bodies; the value is the same.
- **Comments.** The constants' comments say what each bounds; the public contract of the budget stays in `physics.h` and `docs/engine/math-physics.md`, both unchanged.
- **Checklist.** No code moved to another file, no test case added or removed, no measurement or name in a document changed (`git grep` for `index_pass`, `five lambdas` and `144 lines`: no hits). No capture shows anything this change touches.
- Merge order: none; Kinetra only. After the merge, `lab-pointer` moves Lab's pointer, whose CI runs Lab's tests against this change once more.

https://claude.ai/code/session_01X7aQDEV4rS2gnme9UmAfLP

---
_Generated by [Claude Code](https://claude.ai/code)_
