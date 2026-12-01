# refactor(runtime): Runtime::Impl into Window, BatchRenderer, FrameReader and FramePacer

*Pull request [SMB-M87/Kinetra#135](https://github.com/SMB-M87/Kinetra/pull/135), merged 2026-12-01 from `ccr-984db36d-qvr5xr`.*

First step of the engine lane of the refactor program ([#121](https://github.com/SMB-M87/Kinetra/issues/121)): `Runtime::Impl` split into `Window`, `BatchRenderer`, `FrameReader` and `FramePacer`. Kinetra only; no public header changes, so Lab needs no change.

## Problem

`Runtime::Impl` in `src/runtime/runtime.cpp` held 30 fields for five concerns: the window with its context and input, the batched shapes, the texture upload, the frame read-back and the frame pacing (`runtime.cpp:199-257` on `main` at `da46da7`). Every public `Runtime` function reached into those fields directly, so a change to pacing sat between SDL calls and a change to the read-back between vertex code, in one file of 723 lines. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-engine) settled on 2026-11-30 that `Impl` is split into four classes now, beside Lab's lanes, and that the public split (`runtime.renderer()`, `.pacer()`, `.reader()`) comes last.

Goals:

- `Runtime::Impl` only holds its parts and orders them; each part has one responsibility and does not know another.
- No public header changes, and no result changes: the same pixels, the same exceptions and messages, the same OpenGL and SDL calls in the same order.
- No SDL or OpenGL type appears in any header, the internal ones included.

Non-goals: the public split of `Runtime` and of `debug_view.h` (last in the program, with Lab in one stack); `World::step` into named passes (the next step of #121); new tests of the parts on their own, since they have no public surface until the public split.

## Decisions

Settled with the user on 2026-11-30 in the program's grilling and not asked again: `Runtime::Impl` into `Window`, `BatchRenderer`, `FrameReader` and `FramePacer`, now, with every result unchanged; the public API stays as it is until the lab lanes have merged.

Details this step chose within that design:

| Decision | Choice | Why |
| --- | --- | --- |
| Where the classes live | `kinetra::detail`, headers in `include/kinetra/runtime/detail/`, sources beside `runtime.cpp` | The [directory layout](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#directory-layout): a header never sits outside an include root, and `detail/` holds what no other header includes. `simulation/detail/` is the precedent |
| SDL and OpenGL in the internal headers | None: the window is an opaque `SDL_Window *`, the context a `void *`, OpenGL names plain integers | The rule that no header exposes them then holds without an exception for `detail/`, and the public split later moves these headers without rewriting them |
| Texture upload | Part of `BatchRenderer` | An image draw flushes the batch and shares its vertex array, so the two cannot be ordered from outside without exposing that |
| World to clip coordinates, and the triangles of a shape | Stay in `Runtime` | `clip_point` and `triangle` are private members in `engine.h`, which this step does not change; the renderer takes corners in clip coordinates |
| What passes between the parts | Only through `Runtime`, as arguments: the drawable size from the window to the renderer and the reader, the platform's answer about VSync from the window to the pacer | No part holds a reference to another, so each can be read and changed alone; the pacer makes no SDL call |
| The frame's size and scale | Three fields left in `Impl` (`frame_width`, `frame_height`, `drawable_scale`) | They are what `begin()` passes on to `circle()` and `end()`: state of `Runtime`'s frame, not of one part |
| Cleanup when opening fails | `Window`'s constructor closes what it opened before it rethrows | `Impl`'s destructor did this while `Impl` existed before the window; a constructor that throws runs no destructor |

```mermaid
sequenceDiagram
    participant R as Runtime
    participant W as detail::Window
    participant B as detail::BatchRenderer
    participant F as detail::FrameReader
    participant P as detail::FramePacer
    R->>W: poll(): events into Input, window size
    R->>W: begin(): drawable_size()
    R->>B: begin(width, height, background)
    R->>B: circle, box, polygon, line: vertex() per corner, in clip coordinates
    R->>B: image(): bind texture, flush, draw
    R->>B: end(): flush()
    R->>F: read(width, height), while read-back is on
    R->>W: present()
    R->>P: presented(): limiter's wait, frame time
```

*Takeaway:* a frame goes through the parts in one fixed order, and only `Runtime` passes anything between them.

The steps, one commit each, built and checked after every one:

| Commit | Refactoring | Lines of `runtime.cpp` after |
| --- | --- | --- |
| `b5a4ca3` | Extract Class `FramePacer` | 671 |
| `5dd6271` | Extract Class `FrameReader` | 589 |
| `f678a14` | Extract Class `Window`; `Impl` is constructed with the window open | 388 |
| `1478bed` | Extract Class `BatchRenderer` | 238 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No result changes: pixels | A scratch program (not committed) that draws six frames with every shape, two images and a moved camera at two window sizes and zooms, and prints a hash of each read-back frame; its output from `main` and from this branch compared byte for byte, after every commit | Full |
| No result changes: state, exceptions, messages | The same program prints pacing, intervals, frame times and viewport after each change of VSync, limit and fixed frame time, and the type and text of fourteen exceptions (invalid sizes, a second runtime, `frame()` before a read, invalid image, polygon, limit, fixed time and camera); compared with `main` | Full |
| No result changes: the limiter's wait | The same program presents 30 frames at a limit of 240 per second without VSync and prints whether they averaged at least 0.9 intervals; the same on both builds | Full |
| The same OpenGL and SDL calls, the same texts | Every `gl…` and `SDL_…` identifier counted in `runtime.cpp` on `main` and in the five files here; every string literal and shader source compared | Full |
| The safety net of the module | `kinetra_engine_graphics` (27 cases through the public `Runtime` with a real context), `kinetra_launcher`, `kinetra_settings_view`, `kinetra_presentation`, unchanged and green after every commit | Full |
| Lab builds and draws against it | Lab `main` configured against this branch (`-DKINETRA_SOURCE_DIR`), its graphics cases and smoke runs | Full |
| Works from outside the repository | `tests/consumer` with `CONSUMER_GRAPHICS=ON` | Full |
| Warning-free on GCC and Clang, Linux and Windows | Local `ci` workflow (GCC, warnings as errors), a Clang build with warnings as errors; CI | Full |

## What and why

`Runtime::Impl` held the window, the renderer, the texture upload, the read-back and the pacing in 30 fields. They are now four internal classes with one responsibility each, and `Impl` holds those four and the size of the frame that `begin()` started. `runtime.cpp` goes from 723 to 238 lines and keeps what is `Runtime`'s own: the order of a frame, the mapping from world to clip coordinates and the triangles of each shape. The module guide gets the sequence of a frame through the parts and a row per file; the architecture's ownership diagram shows `Impl`'s parts.

Part of #121, which stays open for `World::step` into named passes and, last, the public split.

## Verification

On Ubuntu 24.04 with GCC 13.3, SDL's offscreen driver and software Mesa, at `9b0903c`:

- Frame transcript, `main` (`da46da7`) against this branch: 65 lines identical, among them 16 frame hashes (8 per window size) and 25 exception lines from 14 checks. The transcript of `main` is the same on a second run, so a difference would be the branch's. Compared after each of the four refactor commits.
- OpenGL and SDL identifiers: every `gl…` call occurs as often as on `main`. Three SDL names differ as intended: `SDL_GL_SetSwapInterval` 5 to 3 (the constructor's and `vsync(true)`'s request are one function now), `SDL_GLContext` and one `SDL_Window` (the header holds opaque pointers). The 23 string literals and 4 shader sources are identical. This check found one message that a rename had changed (`texture_ size limit`), fixed before the commit.
- `ctest --preset graphics -R '^kinetra_(engine_graphics|launcher|settings_view|presentation)'`: 147 of 147 passed, after every commit.
- `cmake --workflow --preset ci` (GCC, warnings as errors, graphics cases): 576 of 576 passed.
- Clang 18.1.3 with `KINETRA_WARNINGS_AS_ERRORS=ON` and the graphics cases: built without warnings, 576 of 576 passed.
- `cmake --workflow --preset headless` (no SDL2 or OpenGL): 489 of 489 passed.
- `cmake --build --preset dev` with the warning set: no warnings; `ctest --preset dev`: 549 of 549 passed.
- External consumer with `CONSUMER_GRAPHICS=ON`: built and exited 0.
- `clang-format` 23.1.5 (CI's pin) `--dry-run --Werror` on every source CI checks, `python3 tools/check_docs.py` (40 files), `python3 -B -m unittest discover -s tools/tests`, `git diff --check`: passed.
- Lab `main` (`b910428`) configured against this branch (`cmake --preset graphics -DKINETRA_SOURCE_DIR=<this checkout>`), built in full, `ctest --preset graphics -L graphics`: 58 of 58 passed, the smoke runs of every executable among them.
- Pending: the pull request's CI on Ubuntu and both Windows entries (GCC and Clang).

## Review notes

- **The pacer's clock starts later.** `FramePacer` takes its epoch when it is constructed, after the window opened; `Impl` took it before. The limiter only uses differences between its own times, so no wait and no recorded frame time depends on it.
- **A failure after the window opened.** When the shape shader fails, `Impl`'s members are destroyed in reverse, the window last, as `Impl`'s destructor did. The log line about missing VSync is still written before the shader is compiled, because the pacer is declared before the renderer.
- **`Impl`'s destructor no longer checks `gl_ready`.** An `Impl` now exists only with an open window and a loaded context, so the renderer always deletes its objects with the context current.
- **The parts have no tests of their own.** They are reached through `Runtime` only, and the graphics suite is their net; `FramePacer` could be tested without a window once it takes its clock as a parameter, which belongs to the public split.
- **Timing on a real display.** Software rendering cannot show desktop feel; the limiter's wait was compared on the offscreen driver with VSync switched off. Nothing in pacing changed besides where the code stands.
- **Checklist.** *When code moves to another file*: `docs/testing.md` maps the whole of `src/runtime/` to the Full level, so its row needs no change; the module guide's file table and its "new key" instruction name the new files. No capture shows anything this change touches, and no README carries a case count.

https://claude.ai/code/session_01X7aQDCP67et4f6UMGgmPTq

---
_Generated by [Claude Code](https://claude.ai/code)_
