# perf(runtime): keep the shadow map when only the look of the pieces changes

*Pull request [SMB-M87/Kinetra#865](https://github.com/SMB-M87/Kinetra/pull/865), merged 2026-12-23 from `ext/825-keep-shadow-map`.*

## What and why

Closes #825

The issue closes on the count in the Skatepark lab: 148,479 triangles in 34 draws in a usual frame. Its count on a phone moves to the user's measurement in SMB-M87/Kinetra-Lab#1511.

A frame that changes only how the fixed pieces of a lit scene look no longer draws them a second time for their shadows. Look means the shade of a mesh, or the shade, color, material or mural of a piece.

The renderer keeps a set of vertices per list of fixed pieces. Any difference made a new set, and the new set took over the old set's shadow map but always drew it again. Now the new set first looks for an unused map that is already right. Such a map shows the wanted view (sun, size, extent) and belongs to a set with the same opaque pieces in the same order: equal poses, corner positions and triangles. It takes that map as it is. Without one, everything goes as before.

The comparison is by content, because the Skatepark lab makes new meshes of the same shape when their shade is ready. It runs only in a frame that brings a new set.

| Frame that changes only the look, in the test's scene | Before | After |
| --- | --- | --- |
| Draws of pieces | 4 | 3 |
| Triangles | 72 | 48 |
| Redraws of the fixed map | 1 | 0 |

After the change, such a frame costs the same as one in which nothing changed.

In the Skatepark lab with eight riders this removes one of the four frames SMB-M87/Kinetra#825 names, the single redraw during a ride (*Verification* has the counts).

**Still open:**

- The other three frames still draw the map, at 227,741 triangles. At the start there is no map yet, and at a change of hour the sun has moved, so the map really is another one. On coming back from the map view the shadow would still be right, but `begin_frame` drops a set, with its map, that one frame did not draw. That is SMB-M87/Kinetra#874, not part of this pull request.
- With two scenes in a frame, one repainted and one with moved pieces, the moved one can take the map that still fits the other when it is drawn first: 2 redraws instead of 1, as before this change.
- Nothing was measured on a phone or on a real graphics card; the phone is in SMB-M87/Kinetra-Lab#1511.

## Verification

Risk level: Full (verify skill's table: src/runtime/**)

**The new head** f49789bc, which takes in `integration/lit-scene` at 874cabe8 (Linux, GCC; graphics offscreen with software OpenGL). On the same head `kinetra_runtime` compiles without warnings for the web (Emscripten 7.0.3) and for Windows (MinGW GCC 13, with the object of `cast_shadows_tests.cpp`); the Windows build is compiled only, not linked or run.

| Command | Result |
| --- | --- |
| `cmake --build --preset graphics --target kinetra_scene_drawing_tests kinetra_engine_runtime_tests` | passed |
| `SDL_VIDEODRIVER=offscreen ctest --preset graphics -j4 -R 'kinetra_scene_graphics:.*(shadow\|map)'` | 42 passed |
| `SDL_VIDEODRIVER=offscreen ctest --preset graphics -j4 -L graphics` | 393 passed: 231 `kinetra_scene_graphics`, 162 `kinetra_engine_graphics` |
| `cmake --build --preset dev --target` with the nine suites of the impact table's runtime row | passed, no warnings |
| `ctest --preset dev -j4 -R '^kinetra_(file_dialog\|frame_history\|launcher\|presentation\|settings_view\|sound\|ui_explain\|ui_touch_controls\|ui_widgets):'` | 625 passed |
| `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `lit_renderer.cpp` and `cast_shadows_tests.cpp` | passed |
| `clang-format --dry-run --Werror` (23.1.5) on the three changed files | passed |
| `python3 -B tools/check_comments.py --base origin/main`, `tools/check_docs.py`, `tools/check_copies.py --base origin/main` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, 1 skipped, none failed |

**Earlier heads of this branch:**

| Command | Result |
| --- | --- |
| `ctest --preset graphics -R 'kinetra_scene_graphics:'` (GCC, offscreen, software OpenGL) | 209 passed |
| `ctest --preset dev-fast -R '^kinetra_(file_dialog\|frame_history\|launcher\|presentation\|settings_view\|sound\|ui_explain\|ui_touch_controls\|ui_widgets):'` | 625 passed |
| `clang++ -fsyntax-only -Werror` with the conversion and shadow warnings, on both changed `.cpp` files | passed |
| `cmake --build --preset web --target kinetra_runtime` (Emscripten 7.0.3) | passed, compiled only |
| `clang-format --dry-run --Werror`, `check_comments.py`, `check_docs.py`, `check_copies.py` | passed |
| `python3 -B -m unittest discover -s tools/tests` | passed, 1 skipped |
| Windows: `kinetra_runtime` and `cast_shadows_tests.cpp` with MinGW GCC 13 and `KINETRA_WARNINGS` | compile without warnings on aa33ae39, before the tester's cases; not linked, not run on Windows |
| Both runtime rows of the impact table in the `graphics` build, by the tester on 92cdaeaf | 1001 passed, 162 `kinetra_engine_graphics` cases among them |

**The Skatepark lab** (SMB-M87/Kinetra-Lab at 53192f06, unchanged, with Kinetra 52c1443f before and aa33ae39 after; Linux, software OpenGL, 1280x800). Draws and triangles of the 3D scene with its shadow maps, without the 2D interface. A usual frame is the same before and after.

| Case | Usual frame | Frame that redraws the map | Redraws before | Redraws after |
| --- | --- | --- | --- | --- |
| Eight riders, 50 s of riding | 34 / 148,479 | 35 / 227,741 | 2: the start, and once during the ride | 1: the start |
| The program itself, `--watch --frames 1300` | 34 / 148,479 | 35 / 227,741 | 2: the start, and once during the ride | 1: the start |
| Eight riders, the hour changed four times | 34 / 148,479 | 35 / 227,741 | 5: the start and each change | 5 |
| From the map view to eight riders | 34 / 148,479 | 35 / 227,741 | 1 | 1 |
| From the map view to your own ride | 34 / 87,915 | 35 / 167,177 | 2 | 2 |

The redraw during a ride came when the park's shade was complete and its meshes were replaced. The redraw frames that remain are over the plan's 150,000 triangles and within its 40 draws.

The new cases failed before the change where a map should be kept. They compare each picture with that of a fresh window, and cover:

- kept: the shade of a mesh made again, the shade, color and material of a piece, a see-through piece added;
- drawn again: a piece moved, turned, added, removed or reordered, a mesh with other corners or triangles, an opaque piece that becomes see-through and back, another sun, another map size;
- two scenes in one frame under two suns, in either order, and a new set beside the old one that is still drawn.

With the comparison of poses and triangles taken out, the cases for a moved, a turned and a reshaped piece fail.

## Review notes

Look first at `take_unused_map` in `src/runtime/lit_renderer.cpp`: a map is taken only from a set that this frame has not drawn yet. If that set is drawn later in the same frame, it makes its own map.

### For the next worker

Only one `Runtime` may be alive at a time, so the test helper `Told` keeps the pictures and compares them with fresh windows at the end.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEJCz2Q2uBiryR2FQE), then [its successor](https://claude.ai/code/session_01X7aQDGDHPE1UC4M5HNfbnG) · [tester](https://claude.ai/code/session_01X7aQDCYwiDtRrkW5a7H1hK) · [reviewer](https://claude.ai/code/session_01X7aQDCqAn13Sq5gKb8KxL3) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

Effort: 118.9k tokens written (≈ 183 pages) · 17.7M read · $10.97 at 2026-12 prices, 05:53 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGDHPE1UC4M5HNfbnG","role":"manager","written":118854,"read":17659781,"usd":10.97,"model":"opus","at":"2026-12-23T05:53:27Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
