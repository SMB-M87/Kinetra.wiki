# refactor(runtime): public Runtime parts and debug_view.h split, step 1 of 3

*Pull request [SMB-M87/Kinetra#155](https://github.com/SMB-M87/Kinetra/pull/155), merged 2026-12-03 from `refactor/runtime-public-split`.*

## Problem

The last step of #121. `Runtime` ([engine.h](https://github.com/SMB-M87/Kinetra/blob/main/include/kinetra/runtime/engine.h)) was one public class for the window, the drawing, the frame pacing and the read-back: 24 public functions over the four internal parts of #135. `kinetra/runtime/debug_view.h` was 573 lines with three unrelated parts: the debug menu panel, the debug shapes in the world and the frame-time graph.

Goals:

1. `Runtime` keeps the window, the frame and the camera; drawing, pacing and read-back are public parts reached through `runtime.renderer()`, `.pacer()` and `.reader()`, over the internal `detail::` parts.
2. `debug_view.h` becomes `debug_menu.h`, `debug_shapes.h` and `frame_time_graph.h`.
3. No behavior or pixel changes, and Kinetra-Lab keeps building unchanged: this pull request only adds. Lab's `lab-pointer` pull request moves Lab's submodule to it automatically.

Non-goals: removing the old API. That is the second pull request, after Lab has moved over (see *Steps*).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Public split (from [the refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-engine)) | `runtime.renderer()`, `.pacer()`, `.reader()` beside the window; `debug_view.h` into `debug_menu.h`, `debug_shapes.h` and `frame_time_graph.h` | Decided with the user on 2026-11-30 |
| Order | Three steps: this additive pull request; Lab calls the parts and includes the new headers; then a Kinetra pull request removes `debug_view.h` and Runtime's old functions | The `lab-pointer` workflow moves Lab's submodule to every Kinetra merge, so no Kinetra merge may break Lab |
| Names of the parts | `Renderer` (`renderer.h`, with `RgbaImage`), `FramePacer` (`frame_pacer.h`, with `FramePacing`), `FrameReader` (`frame_reader.h`, with `FramePixels`); `engine.h` includes the three | Each type moves to the header of the part that uses it; `engine.h` alone still gives everything. The internal classes keep their names in `kinetra::detail` |
| Function names | Unchanged: `circle`, `box`, `polygon`, `line`, `image`; `pacing`, `vsync`, `limit_frames`, `frame_interval`, `frame_limit`, `refresh_interval`, `frame_times`, `fix_frame_times`; `read_back`, `frame` | Lab moves over mechanically: `runtime.X(` becomes `runtime.renderer().X(`, `.pacer().X(` or `.reader().X(` |
| The old functions | Stay on `Runtime` for now, each passing the call to its part; no `[[deprecated]]` | Lab builds with warnings reported and the engine with warnings as errors; a deprecation would break that build |
| Ownership | `Runtime` holds the three parts by value, after `impl_`; each refers to the internal parts it serves; `Runtime` is neither copyable nor movable | The references stay valid for the Runtime's lifetime without a second allocation |
| `FrameRateSetting::apply` | Takes the pacer (`apply(runtime.pacer())`); the template still accepts the Runtime while it has the same calls | It only needs the pacing calls |
| Two `debug_menu.h` | `kinetra/view/debug_menu.h` (the rows as data, headless, from #145 and #147) stays; the panel that draws them is `kinetra/runtime/debug_menu.h`, which includes it | The name the decision chose; docs that link both say `view/` or `runtime/` |

How it works now:

```mermaid
classDiagram
    class DetailReader["detail::FrameReader"]
    class DetailPacer["detail::FramePacer"]
    Runtime "1" *-- "1" Impl : unique_ptr
    Runtime "1" *-- "1" Renderer : renderer()
    Runtime "1" *-- "1" FramePacer : pacer()
    Runtime "1" *-- "1" FrameReader : reader()
    Renderer ..> BatchRenderer : reference
    FramePacer ..> DetailPacer : reference
    FramePacer ..> Window : reference, VSync
    FrameReader ..> DetailReader : reference
    Impl *-- Window
    Impl *-- BatchRenderer
    Impl *-- DetailReader
    Impl *-- DetailPacer
```

*Takeaway:* `Runtime` orders the frame (`poll`, `begin`, `end`); the application's drawing, pacing and read-back calls go to the public parts, which pass them on to the internal parts of #135.

### Steps

1. **This pull request** (additive): the new headers and parts; Kinetra's own headers, launcher and tests call the parts; `debug_view.h` includes the three new headers, and `Runtime`'s old functions pass their calls on.
2. **Kinetra-Lab** moves over (a Lab session; the list is below).
3. **Kinetra, cleanup**: removes `debug_view.h`, `Runtime`'s old functions and the case that checks them, and the compatibility notes in the docs. Prepared on `refactor/runtime-public-split-cleanup`; it opens once Lab has merged step 2.

### What Kinetra-Lab changes in step 2

Found by building Lab (`0047b05`) against the prepared cleanup branch (with `debug_view.h` put back for one build, so the missing header did not hide the calls), plus a text search for the files whose targets did not compile after the first errors (`launcher/tests`, `tools/capture`):

1. **Includes.** Replace `#include <kinetra/runtime/debug_view.h>` by the headers the file uses (`debug_menu.h` for `DebugMenu`, `debug_chord`, `entries_while_visible`; `debug_shapes.h` for `draw_debug_*` and `DebugLabels`; `frame_time_graph.h` for `FrameTimeGraph`, `draw_frame_times`) in:
   - `labs/demo/include/demo/presentation/renderer.h`
   - `labs/demo/tests/presentation_tests.cpp`
   - `labs/dotio/include/dotio/presentation/presentation.h`
   - `labs/dotio/tests/dotio_tests.cpp`
   - `labs/i4sim/src/presentation/session.cpp`
   - `labs/i4sim/src/presentation/world_view.cpp`
   - `labs/i4sim/tests/presentation_tests.cpp`
   - `labs/shared/include/kinetra_lab/route.h`
   - `launcher/tests/runtime_tests.cpp`
   - `tools/capture/src/stage.cpp`
   - `tools/capture/src/tour/tour.cpp`
   and the link in `docs/architecture.md` (`draw_debug_arrow_within` is in `debug_shapes.h`).
2. **`FrameRateSetting::apply(runtime)` → `apply(runtime.pacer())`** in `labs/demo/src/presentation/session.cpp:94`, `labs/dotio/src/presentation/session.cpp:89`, `labs/i4sim/src/presentation/session.cpp:102`.
3. **Calls on the Runtime → its part** (`runtime.X(` → `runtime.renderer().X(` for `circle`, `box`, `polygon`, `line`, `image`; `runtime.pacer().X(` for `pacing`, `vsync`, `limit_frames`, `frame_interval`, `frame_limit`, `refresh_interval`, `frame_times`, `fix_frame_times`; `runtime.reader().X(` for `read_back`, `frame`), 119 lines:
   - `labs/demo/src/presentation/renderer.cpp` (box, circle, line): lines 41, 49, 62, 250, 290, 291, 310, 332
   - `labs/demo/src/presentation/session.cpp` (frame_times): lines 97, 105
   - `labs/demo/tests/presentation_tests.cpp` (frame, read_back): lines 86, 117, 126, 192, 205, 259, 272, 318, 330, 358, 404, 423, 459, 475
   - `labs/dotio/src/presentation/presentation.cpp` (box, circle, frame_times, line): lines 55, 61, 132, 198, 289, 347, 379, 381, 428
   - `labs/dotio/tests/presentation_tests.cpp` (frame, read_back): lines 158, 173, 200, 203, 304, 374, 424, 430, 504, 510, 581, 588, 633, 640, 685, 694, 753, 762, 804, 863, 889, 923, 939, 988, 1028
   - `labs/i4sim/src/presentation/hud.cpp` (polygon): lines 109
   - `labs/i4sim/src/presentation/session.cpp` (frame_times): lines 128
   - `labs/i4sim/src/presentation/world_view.cpp` (box, circle, line): lines 67, 71, 74, 81, 82, 95, 97, 100, 102, 199, 203, 257, 269, 360
   - `labs/i4sim/tests/presentation_tests.cpp` (frame, read_back): lines 279, 290, 319, 342, 354, 376, 406, 438, 500, 580, 618, 657, 695, 721, 735, 775, 837, 843, 895, 902, 971, 979, 1024, 1031, 1078, 1115, 1134, 1165, 1181
   - `launcher/tests/runtime_tests.cpp` (frame, pacing, read_back): lines 51, 131, 153, 267, 274, 284, 345, 422
   - `tools/capture/src/main.cpp` (fix_frame_times, limit_frames): lines 34, 35, 105, 106
   - `tools/capture/src/stage.cpp` (frame, read_back): lines 52, 283
   - `tools/capture/src/tour/tour.cpp` (frame, read_back): lines 123, 156

The engine headers Lab calls (`draw_debug_*`, `draw_frame_times`, `draw_text`, `draw_body` and the overlays) already call the parts, so nothing else in Lab changes. Check it by building Lab against `refactor/runtime-public-split-cleanup`.
Lab's docs that name these calls (`python3 external/Kinetra/tools/check_copies.py --term 'read_back' --term 'debug_view'`) follow in the same pull request.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The split headers hold the old code unchanged | The bodies of the three headers, concatenated, equal lines 24–572 of the old `debug_view.h` (blank lines ignored) | Local, script |
| Every new header stands alone | Each of `debug_menu.h`, `debug_shapes.h`, `frame_time_graph.h`, `debug_view.h` compiled alone with `-Wall -Wextra -Wpedantic -Wconversion -Wshadow` | Local |
| Runtime's old functions do exactly what the parts do | New graphics case *the Runtime's own drawing, pacing and read-back calls reach its parts*: the same scene of every shape and an image drawn through each set of calls gives identical bytes; `frame_times()` and `frame()` are the same objects; pacing, limit, interval and fixed frame times set through one set show through the other | `kinetra_engine_graphics` |
| Kinetra calls only the parts | The old functions made private for one build: only that case failed to compile | Local, compiler |
| No pixel changes anywhere | Kinetra-Lab's `kinetra_capture` rendered every scene with Kinetra `main` and with this branch: all 5005 PNG files byte-identical | Local, Lab |
| Lab builds and passes unchanged | Lab `ci` preset (engine warnings as errors, Lab warnings reported) against this branch: no warning, all 644 tests pass | Local, Lab |
| External consumers link the parts | Consumer fixture with `CONSUMER_GRAPHICS=ON` names `Runtime::renderer`, `Renderer::circle`, `Renderer::image`, `FramePacer::vsync`, `FramePacer::frame_times`, `FrameReader::read_back`, `FrameReader::frame` | CI |
| Everything else unchanged | Every Kinetra test, headless, `ci` (GCC) and Clang, warnings as errors | CI, local |

## What and why

Refs #121. The public split of `Runtime` and `debug_view.h` that the refactor program put last, after Lab's lanes (Lab #237 closed, Lab #241 step 4 merged). This is step 1 of 3: it only adds, so the automatic `lab-pointer` pull request keeps Lab green.

- `refactor(runtime): split debug_view.h …`: the three headers, code moved unchanged; `debug_view.h` includes them.
- `feat(runtime): Runtime::renderer(), pacer() and reader() …`: the parts, `src/runtime/renderer.cpp` (the shape triangulation moved out of `runtime.cpp`), the public faces beside their internal parts in `frame_pacer.cpp` and `frame_reader.cpp`, the compatibility case, the consumer fixture and the docs.
- `refactor(runtime): call the Runtime's parts throughout Kinetra`: the header-only helpers, the launcher and the tests.

## Verification

- Kinetra `ci` preset (GCC 13, warnings as errors): `cmake --build --preset ci` without a warning; `ctest --preset ci`: 764 of 764 passed (763 before, plus the new case), the 31 graphics cases with SDL's offscreen driver and software Mesa.
- Clang (`-DCMAKE_CXX_COMPILER=clang++ -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON`): builds without a warning; 763 of 763 passed, on the commits before the new case; CI's Windows CLANG64 job ran all of them.
- `cmake --workflow --preset headless`: 669 of 669 passed.
- External consumer with `CONSUMER_GRAPHICS=ON`: builds and runs.
- `python3 tools/check_docs.py`, `python3 tools/check_test_input.py`, `clang-format --dry-run --Werror` (23.1.5) on every changed C++ file: clean.
- Kinetra-Lab at `0047b05` with its submodule on this branch: `cmake --preset ci` build without a warning, all 644 tests pass; `kinetra_capture` renders all 5005 files byte-identical to the same tool on Kinetra `main` (`d6f9170`).
- CI on `2cf28b7`: [run 47026770697](https://github.com/SMB-M87/Kinetra/actions/runs/47026770697) green: Linux (format, docs, headless, `ci` with the graphics cases, external consumer) and Windows UCRT64 and CLANG64.

## Review notes

- `FramePacer::vsync` now passes the window's answer to the internal pacer itself; before, `Runtime::vsync` did. Same calls, same order.
- The public parts are not copyable and only `Runtime` makes them; a reference to one lives as long as the Runtime.
- `kinetra/runtime/debug_menu.h` and `kinetra/view/debug_menu.h` share a file name; the docs say which one where both appear.
- No capture changes: no media to refresh.
- Merge order: this pull request, then Lab's step 2, then the cleanup pull request.

https://claude.ai/code/session_01PNJvEmW3ofy8vurW6uC9FX

---
_Generated by [Claude Code](https://claude.ai/code)_
