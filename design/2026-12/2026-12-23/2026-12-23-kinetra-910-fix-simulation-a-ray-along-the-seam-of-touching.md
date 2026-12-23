# fix(simulation): a ray along the seam of touching solids is stopped

*Pull request [SMB-M87/Kinetra#910](https://github.com/SMB-M87/Kinetra/pull/910), merged 2026-12-23 from `fix/791-ray-seam-touching-solids`.*

## What and why

Closes #791

`SolidScene` asks each solid by itself and lets a ray graze a side until it is more than half the tolerance deep. A ray along the seam between two touching solids only grazes both, so `cast`, and `sweep` with radius 0, went through. Now such a ray is stopped where it goes in.

**How:** where at least two solids lie beside the ray before its first hit, the scene also follows parallel rays around it: 32 on each of three rings, 1, 3 and 8 tolerances wide. If one of them has real room (more than a quarter of the tolerance from every solid), the place is open and the ray goes on. If all are closed, the ray stops where it goes in, and the hit names the surface that the rays around it enter: its place, normal and solid. The search is the private class `SolidScene::SeamSearch`; it needs no list, so a query still allocates nothing.

| Ray | Before | Now |
| --- | --- | --- |
| Into the seam of two boxes or two curves, straight or slanted, turned, at 30 m | Passes | Stopped at the top of the seam |
| Through the line where four blocks meet | Passes | Stopped |
| Through the line where two blocks touch only with an edge, diagonally | Passes | Stopped at the second block: a ray just to either side already met one of the two |
| Along a floor between the floor and a box standing on it | Passes under the box | Stopped at the box |
| Along one free side, along a floor over or on its seams, along the foot of a box | Goes on | Goes on |
| Starting on a seam, in a corner or in the crease of a groove and leaving, or ending exactly on a seam | Goes on | Goes on, except now and then from exactly in a corner (*limit*) |
| Along the crease of a groove narrower than about 15 degrees, starting in the crease itself and rising a little out of it | Goes on | Often stopped at its start (*limit*) |
| Through a hole of a few tolerances between large slabs | Goes on | Goes on; a hole narrower than about two tolerances counts as closed (*limit*) |
| In the plane of a floor towards a curve's toe | Passes | Stopped at the toe |

The public interface and its tolerances are the same. Sweeps with a radius above zero do not take the new path; a ball of 0.01 mm at 30 m still passes, as the issue notes.

**Lab:** only the Skatepark uses `SolidScene`. Its picking, build cursor, shadows and sky light cast rays, and so does the rider's look for a steep edge ahead (`Rider::meets_an_edge`), which steers a seeded ride. A ride changes only if such a ray runs within the tolerance of a seam. The seeded replay `kinetra_skatepark_control_replay:first-ride` gives the same ride tick by tick (see *Verification*).

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`; only the private part of `solid_scene.h` changes)

| Check | Result |
| --- | --- |
| The seam and four-block tests on `main` (d1d2b469), in an earlier form | Fail, as they should |
| The tests for the review's findings on `main` | The corner, hole and curve's-toe tests pass, because they guard against stopping too early; the groove test fails only on its last check, a ray into the crease that must stop |
| The twelve tests for the first review round on 7fc539c9 | Eight fail, as they should; the other four guard against faults seen while writing the fix |
| `kinetra_solid_scene_tests` with the final test file on the code before the second round's fix (a81095c) | 15 of 83 cases fail, as they should; with the fix 83 of 83 pass |
| `cmake --build --preset dev --target kinetra_solid_scene_tests kinetra_surface_mesh_tests kinetra_camera_rig_tests kinetra_rolling_body_tests kinetra_rolling_body_property_tests kinetra_rounded_ridge_tests` | No warnings |
| `ctest --preset dev-fast -j4 -R '^kinetra_(camera_rig\|rolling_body\|rolling_body_property\|rounded_ridge\|solid_scene\|surface_mesh):'` | 318 of 318 pass, on da34746; `dev-fast` leaves out the `rolling_body_property` tests |
| `ctest --preset dev -j4 -R '^kinetra_rolling_body_property:'` | 8 of 8 pass, on da34746 |
| `clang++ -fsyntax-only` with the warnings as errors, both `.cpp` files; `clang-format --dry-run --Werror`, the four files | Pass |
| `python3 -B tools/check_comments.py`, `tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `-m unittest discover -s tools/tests` | Pass (801 run, 1 skipped) |
| 25,056 rays through random stacks of cubes against a separate exact model (scratch program, on 98f9de5d, before the second round's fix) | No miss and no late stop; four stops the model did not have |

**Lab** (300d8b0a with the engine on da34746, preset `dev`):

| Check | Result |
| --- | --- |
| `cmake --build --preset dev -j4 --target kinetra kinetra_skatepark labs/skatepark/all` | No warnings |
| `ctest --preset dev -V -R 'kinetra_skatepark_control_replay:first-ride'` | Passes, 1200 ticks, fingerprint 80bc803da30d130d, the same as with the first version of this change (378bfac9) |
| `ctest --preset dev-fast -j4 -R skatepark` | 694 of 694 pass |
| `ctest --preset dev -R '^kinetra_skatepark_holes'` | 5 of 5 pass |

**Cost** (release, 261 solids, instructions by callgrind against `main`, on the code of 6370fbe):

| Query | Instructions | Answers that changed, bit for bit |
| --- | --- | --- |
| Rays: 400,000, random and from 1 mm above a tiled floor | 1.24 times (98f9de5d in the same mix: 1.21; the 1.09 named earlier came from another mix) | 46, all on a line between tiles, where the ray now reports the floor |
| Sweeps with a radius of 0.027 and 0.3 m, 400,000 | 1.003 times | 0 |

So a sweep with a radius costs practically nothing more; the extra work is only for rays. A ray that really runs into a seam on a floor of 900 blocks takes 68 to 93 µs (98f9de5d: about 82 µs in the same bench; 7fc539c9: about 7 µs).

Not run: the other `slow` and `soak` tests of the engine, the Skatepark's ten soak tests, the `graphics` preset in both repositories, and Lab's `kinetra_launcher:variant-skatepark-is-not-evo`.

## Review notes

- The oracle in `tests/solid_scene_loop.h` asks every solid alone, so it cannot see a seam. An early stop of the scene must now also pass `closed_at`: rays a few tolerances aside each meet a solid in the oracle near that place. A seam the scene misses is caught only by the seam tests.
- **A changed expectation:** *solids side by side on one line answer in the scene's order at every tie* expected the internal face between two solids at such a tie. The twin tests now accept another normal than the solid alone gives, at the same distance, if more of the oracle's neighbouring rays enter it.
- Two limits that differ from `main` and from the contract page, accepted in the review; the contract page's *Known limits* must name them after the merge:
  - A ray that starts in the crease of a groove narrower than about 15 degrees and rises a little out of it, by up to 0.2 per unit, can be stopped at its start (reviewer's runs: 858 of 1,000 at 5 degrees, 237 at 10, 0 from 15 on). A start above the crease goes on.
  - A hole narrower than about two tolerances counts as closed (2 mm between slabs of 500 m).
- Left by the last review round as should-fix points for after the merge ([review](https://github.com/SMB-M87/Kinetra/pull/910#pullrequestreview-6485266384), the reviewer's runs):
  - A ray that starts exactly in the corner of a floor and two walls and leaves is stopped at 0 in 34 of 200,000 random directions at the origin and 40 at 3 m; none at 10 m and 30 m, and none from 0.01 mm off the corner. `main` stops none, so the contract page's *Known limits* must name this too while it is there.
  - A ray that starts on a floor seam and goes down across it reports a hidden side face in 1,669 of 6,000 cases at the origin (`main`: 3,915). From 0.01 mm above the seam at 30 m it is 570 (`main`: 182), from 0.1 mm on none.
  - On a block set flush into a floor, every ray that lands on the shared top face starts the search: about 31 µs against 0.25 µs on `main`, with the same answer. An early return for a hit away from a face's edges would avoid it.
- Other limits, found in scratch programs and without a test:
  - Tiles thinner than about their ground's own tolerance still report the ground (2 mm on 1 km).
  - A ray over two joined curves with a chord of 1 to 3 cm at 30 m, starting within 0.1 mm of the surface: of 1,000, up to 44 stop late (at most 39 mm), up to 37 have a wrong normal, up to 172 name the other solid, and up to 327 give a wrong surface distance.
  - Steps of 3 mm that lean 0.05 across a seam at 30 m: up to 7 of 2,000 paths sink, at most 0.39 mm.
  - A ray aimed exactly at the corner of three solids: 22 to 57 of 2,000 pass.
  - Measured on 98f9de5d and not again since: a ray almost tangent to the arc of two curves at 30 m stops more than 10 mm late in 190 of 20,000 cases, at worst 97 mm; a ray in the plane of a floor towards a curve's toe stops within 62 mm past the toe at 30 m.
- [What changed after the first review round](https://github.com/SMB-M87/Kinetra/pull/910#issuecomment-7999676835), with the counts before and after per finding.

### For the next worker

The first version cost 50% per cast. What helped: ask the exact question only of solids beside the ray before the nearest hit, solve a `Field` once, and keep `clipped` inlined (a second caller made GCC stop doing that).

Sessions: [worker 1](https://claude.ai/code/session_01PNJvEnMqDuLmWZautQy3J2) · [worker 2](https://claude.ai/code/session_01PNJvEmV1Hscc3whEqaSTdX) · [tester](https://claude.ai/code/session_01PNJvEn45PRaECkGtC1PTc4) · [reviewer](https://claude.ai/code/session_01PNJvEnkLZHRVBSC9odPJ5E) · [orchestrator 23](https://claude.ai/code/session_01PNJvEpHhUriLDKda2Hv4ke) · [orchestrator 24](https://claude.ai/code/session_01PNJvEmMAko9mvfZzh5Tqse)

Effort: 167.6k tokens written (≈ 258 pages) · 26.8M read · $12.66 at 2026-12 prices, 19:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmV1Hscc3whEqaSTdX","role":"worker","written":167623,"read":26829290,"usd":12.66,"model":"opus","at":"2026-12-23T19:00:00Z"} -->

https://claude.ai/code/session_01PNJvEmV1Hscc3whEqaSTdX

---
_Generated by [Claude Code](https://claude.ai/code)_
