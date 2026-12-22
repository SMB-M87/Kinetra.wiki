# perf(runtime): a small circle draws with fewer segments

*Pull request [SMB-M87/Kinetra#800](https://github.com/SMB-M87/Kinetra/pull/800), merged 2026-12-22 from `perf/730-circle-segments`.*

## Problem

`Renderer::circle` draws at least 24 segments, nine vertices each, also for a dot of two pixels. A late Evo world zoomed out on a phone draws some 380 circles, 320 of them under two pixels. Simply lowering the minimum to 8, as tried in the issue, shows: a polygon's corners lie on the circle, so with fewer corners it gets smaller, a dot loses up to 10% of its light, and an edge pixel of a larger circle changes by up to 69 of 255 levels.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The count of a small circle | Enough segments to stay within a twelfth of a pixel of round, at least 10; never more than before | Compared 1/16, 1/12, 1/8 and 1/4 pixel in all labs: 1/12 takes almost as many vertices away as 1/8 and leaves no visible change |
| The light of a small circle | Its polygon grows by the few percent that give it the area of the 24-sided one | The dots keep their brightness, and each edge lies half inside and half outside the circle instead of only inside |
| Larger circles | From a radius of about 8.93 pixels at the camera's zoom nothing changes, not one pixel | Those are the normal sizes the issue protects |
| Tilted views | The count follows the camera's zoom there too, as it did; a circle near the eye can be larger on screen than the count assumes | The tester measured single edge pixels that change by up to 102 of 255 levels while the outline stays about as close to round; no lab's card in the comparison is tilted |
| Ellipses | Unchanged; equal radii still go through `circle` | Out of the issue's scope |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The count at small and normal sizes | New case: the vertices sent for radii of 0 to 100 pixels | graphics |
| A small circle still covers each pixel as the exact shape does, and as much in all | New case, radii of 1 to 10 pixels | graphics |
| Equal radii draw the circle's pixels | Existing cases on the ellipse | graphics |
| The labs look the same | Pictures of every card, before and after | by hand |
| The frame time of a late Evo frame | Throwaway program | by hand |

## What and why

Closes #730

**A late Evo frame, zoomed out.** ONE LINE after 1200 seconds in a window of 390 × 844, zoomed out as far as it goes, software OpenGL on a cloud machine; medians of 60 frames, two rounds in turn with the old count:

| | Before | After |
| --- | --- | --- |
| Whole frame | 10.4 and 11.3 ms | 8.1 and 6.5 ms |
| The engine's part, without drawing | 2.1 and 2.6 ms | 1.6 and 1.7 ms |
| Vertices | 90,492 | 47,589 |

At its own zoom the same world goes from 12,372 to 10,644 vertices, and its frame time does not change measurably (3.5 to 3.9 ms before, 3.7 ms after).

**Pictures.** All 37 cards of Demo, Dotio, Evo, i4sim and Reversi, at their own zoom and at half of it (74 pairs, the same world drawn with the old and the new count). The largest change of any pixel, of 255 levels: Demo 17, Evo 16, Dotio 14, Reversi 8, i4sim 0. The phone picture above: 12 zoomed out, and 25 on one pixel at its own zoom. The mean light of each pair is equal to three decimals. Enlarged side by side, four of them look the same. These are flat views; a tilted view is in *Decisions*. 

Skatepark has no card in that set, so a throwaway program ran its own session with the old and the new `renderer.cpp`: the same ride, in a desktop (1280×720) and a phone window (390×844), at the start, riding, in the air, further on, at about half zoom and with the whole park in view (12 pairs). Its small circles have radii from 2.15 to 8.65 pixels, the rider's front dot and the rounded corners included. The largest change of any pixel is 13 of 255 levels; at most 4 pixels of a picture change by more than 8, and the mean light is equal within 0.0001.

## Verification

Risk level: Full (verify skill, step 2: `src/runtime/**`).

This is a train step into `integration/engine-small`, so the local run is the build evidence.

- `cmake --build --preset graphics --target kinetra_engine_runtime_tests kinetra_scene_drawing_tests` and `ctest --preset graphics -R '^kinetra_(engine|scene)_graphics:'`: 293 of 293 passed (software Mesa); the six cases the tester added later pass in the tester's run.
- `cmake --build --preset dev` with the nine targets of the runtime row, and `ctest --preset dev-fast` on them: 614 of 614 passed.
- `clang-format --dry-run --Werror`, a Clang syntax check of the changed sources with warnings as errors, `check_docs.py`, `check_comments.py`, `check_copies.py --base origin/main`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 799 tests, OK (1 skipped).
- Each of the worker's two cases fails under its own mutation: "a small circle takes fewer segments and a normal one keeps its own" when `circle` counts with `round_segments`, and "a small circle covers each pixel as far as the exact shape does, and as much in all" when `corner_reach` returns 1. Both fail with a minimum of 5 and a coarser count.
- Not run: the web page's own frame time (`frame_time.mjs` in Lab) and a real GPU.

## Review notes

### For the next worker

- With a minimum of 9 the case "a flat shape with a soft edge keeps its weight under smooth edges" found two stray pixels where it allows one; with 10 it passes. A lower minimum meets that case first.
- `in_view` in Evo's `presentation.cpp`, which skips circles outside the view, could move into `Renderer::circle`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkUNpMojTsPdGtphir) · [tester](https://claude.ai/code/session_01PNJvEoB4bbKejx593XiLQm) · [reviewer](https://claude.ai/code/session_01PNJvEpTCymF4vnWLb4XV5N) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEkUNpMojTsPdGtphir

---
_Generated by [Claude Code](https://claude.ai/code)_
