# perf(simulation): SolidScene looks only at the solids near a query

*Pull request [SMB-M87/Kinetra#846](https://github.com/SMB-M87/Kinetra/pull/846), merged 2026-12-23 from `ext/839-solid-grid`.*

## Problem

`surfaces_within`, `nearest` and `first_hit` (behind `cast` and `sweep`) tested the bounds of every solid in the scene. In Skatepark's reference park half of a rider's step went into that loop, and it grew with every tree and house around the park.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to find the solids near a query | `SolidScene` cuts x and y into 64 strips each and keeps, per strip, one bit per solid, in the scene's own order. A query combines four rows of bits and visits the bits that are left. | Candidates come out in the scene's order, so ties and the narrowing reach behave as in the old loop without a separate proof. An unlimited reach or a huge solid costs the same four rows; no cells are walked. |
| Why not `SpatialGrid` | It refuses very large boxes and unlimited reaches, and its answer needs a list to fill. | Both cases must work here, without an allocation per query. |
| Same bits | The strips only leave out solids whose bounds the old loop would have skipped (the area is grown for rounding); the old test of the bounds still runs on each candidate. | The answer follows from the same tests in the same order. |
| Where the strips lie | At equal shares of the solids' own edges, drawn again when the number of solids has grown or shrunk by about a quarter. In between, `insert` and `remove` shift one bit per row. | Trees 150 m away do not make the strips in the park coarse. |
| Small scenes | Fewer than 9 solids keep the plain loop. | There the loop is as fast. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Same answers as the old loop, bit for bit: random scenes with every kind of solid, turned; reach 0 to unlimited, radius 0 to 10 km, long and axis-parallel rays, far points, an empty scene | new case "every answer is, bit for bit, that of asking all solids in the scene's order" | unit |
| After random series of `insert` and `remove`, across 9, 64 and 128 solids | new case "... while solids come and go" | unit |
| One huge solid among small ones; many exact ties; a copied scene | three new cases | unit |
| A surface exactly at the reach far away, every size from 4 to 140 solids, rays with hardly any slope, bounds that overflow, no allocation per query | five cases from the tester | unit |
| Recorded rides stay the same | Skatepark's tests in Kinetra-Lab with this engine | local |

The old loop stays as the reference in `tests/solid_scene_loop.h`. It asks a scene of one solid for the touch of a single solid.

## What and why

`SolidScene` looks only at the solids that can matter, with the answers it gave before. No caller changes.

Closes #839

Time per step, one rider with random controls, best of two runs taken in turn, native release build. This machine is about twice as slow as the one in the issue.

| Scene | Solids | Before | After |
| --- | --- | --- | --- |
| Reference park with its surroundings | 208 | 107 µs | 56 µs |
| Reference park without | 84 | 78 µs | 56 µs |
| Flat floor with surroundings | 130 | 51 µs | 23 µs |
| Flat floor without | 6 | 23 µs | 24 µs |
| Built park of 200 parts | 833 | 202 µs | 44 µs |

- **Eight riders** (SMB-M87/Kinetra-Lab#1436 at 22d854c1, 80 solids, no surroundings on that branch): 1.70 and 1.54 ms a tick before, 1.43 and 1.28 ms after (seeds 1 and 2), about 16% less. The worst tick stays at about 18 ms. This change alone does not reach the budget of 1 ms on this machine.
- **Building a scene costs more:** the reference park's scene of 208 solids takes 0.81 ms instead of 0.39 ms, about 2 µs more per `insert`.
- **Small scenes:** 1 to 8 solids are within the noise for every query.
- **Allocations:** none in 8000 queries on 500 solids, with room in the caller's vector.

## Verification

Risk level: Full (set by the issue; Kinetra's impact table gives Targeted for the row `solid_scene`). Run locally on 136bb2be unless a line says otherwise; after it only the tester's commit 250818ad came, which changes `tests/solid_scene_tests.cpp` alone:

- `cmake --build --preset dev --target` with the six targets of the row, then `ctest --preset dev-fast -R '^kinetra_(camera_rig|rolling_body|rolling_body_property|rounded_ridge|solid_scene|surface_mesh):'`: 247 of 247 pass. The tester ran them again on 250818ad: 252 of 252.
- Web: `cmake --preset web` and `cmake --build --preset web` with Emscripten 7.0.3 build everything; under Node, `ctest --test-dir build-web -R '^kinetra_(solid_scene|rolling_body|surface_mesh):'`: 196 of 196 pass; on 250818ad `kinetra_solid_scene_tests` was built and run there again: 49 of 49. The browser smoke test did not run.
- Not in the repository: the old and the new `SolidScene` side by side on 10 000 random scenes, 1.5 million rounds of questions, no bit different; and 320 scenes under the address and undefined-behaviour sanitizers, clean.
- Eight deliberate faults in the new code: six are caught by the first tests, the other two (no rounding margin, strips redrawn too late) by the tester's.
- Kinetra-Lab `integration/262-skatepark` at 05ed66d0 with this engine, headless release: all Skatepark tests without the graphics ones pass, the recorded ride `first-ride` and the hole tests included.
- Kinetra-Lab `ext/262-riders` at 22d854c1: 100 of 104 fast tests pass. The same four fail with the train's engine without this change (d665b39c); that branch still pins an engine from before #818. The riders' fingerprints are equal before and after. Its soak tests did not run.
- `python3 -B -m unittest discover -s tools/tests`: 799 run, 1 skipped, none fail. clang-format 23.1.5, a Clang syntax check with `-Werror`, `check_docs.py`, `check_comments.py` and `check_copies.py --base origin/integration/shadows-826`: clean.

## Review notes

The base is the train branch `integration/shadows-826`, not `main`. The repository's one benchmark draws with OpenGL, so the measurements above come from programs outside the repository.

The tester found one point that predates this change: an unlimited `cast` throws when a solid's bounds overflow to infinity. The old loop does the same, so it stays as it is here: SMB-M87/Kinetra#848.

### For the next worker

What is left of a rider's step in the reference park, measured with counters (before #818 -> after #818):

- Sweeps per step: 9.9 -> 20.1 (built park: 8.5 -> 16.2). `surfaces_within` stays at one, `nearest` and `cast` at none.
- `Field` solids: 16 -> 32 µs per step, about one field per sweep at 1.6 µs each. With this change that is half of the step.
- `FieldSweep::walls` tests every outer wall of a field on every sweep. Skipping the sides a path stays away from may give the same bits for less; not measured.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDq565sN7c1JSCVVnH) · [tester](https://claude.ai/code/session_01X7aQDFkekBpYRb49z2XoZP) · [orchestrator](https://claude.ai/code/session_01X7aQDE5chVXWKTEMU9zgMZ)

Effort: 73.2k tokens written (≈ 113 pages) · 13.2M read · $5.90 at 2026-12 prices, 02:23 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDq565sN7c1JSCVVnH","role":"worker","written":73157,"read":13206425,"usd":5.9,"model":"opus","at":"2026-12-23T02:23:30Z"} -->

https://claude.ai/code/session_01X7aQDDq565sN7c1JSCVVnH

---
_Generated by [Claude Code](https://claude.ai/code)_
