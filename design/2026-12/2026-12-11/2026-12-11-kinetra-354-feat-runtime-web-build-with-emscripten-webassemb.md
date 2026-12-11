# feat(runtime): web build with Emscripten (WebAssembly)

*Pull request [SMB-M87/Kinetra#354](https://github.com/SMB-M87/Kinetra/pull/354), merged 2026-12-11 from `feat/218-wasm`.*

## Problem

An application built on Kinetra should run in a browser tab from the same code as its executable (#218). Three things stood in the way: `run_session` and `run_launcher` block in `while (runtime.poll(...))`, which a browser cannot give time to; the frame pacer sleeps; and there was no Emscripten build. The OpenGL ES 3.0 path (#353, `KINETRA_GLES3`) was already in.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Frame loop | The loop body of `run_session` and `run_launcher` is a step function (`detail::FrameStep`) that owns its state; `run_launcher`'s state is a `LauncherLoop` on the heap. `detail::run_frames` calls it: a blocking loop on Linux and Windows (unchanged behavior and frame count), `emscripten_set_main_loop(..., 0, simulate_infinite_loop = 1)` in a browser, which calls it from `requestAnimationFrame` and, when it returns false, destroys it and cancels the loop. | One loop body for every platform (the 2026-12-05 decision: one code path, the web build must not complicate the executables). Asyncify, the alternative that keeps the blocking loop, instruments every function on the call path, which costs download size and speed. |
| What the web asks of an application | On the web `run_session` / `run_launcher` never return: code after them does not run, and the `Runtime` and sessions made in `main` stay alive because the browser keeps `main`'s stack. Nothing below `main` may hold the step's state: `run_launcher` moves its loop into the step, and `run_frames` swaps the step into a static (a move of a `std::function` may copy a small target, and the argument is never destroyed there). When a session asks to exit, the step and its session are destroyed and the canvas keeps its last frame. | The smoke test caught both copies: without them the launcher's session outlived its loop. |
| Pacing | Under `__EMSCRIPTEN__`, `Window::wait_for_display()` reports that the display always paces: the pacer stays at `vsync`, the limiter never sleeps, frame times are measured as before. | `requestAnimationFrame` sets the pace; a sleep on the browser's main thread blocks the page. |
| Build | `if(EMSCRIPTEN) set(KINETRA_GLES3 ON)` before the option. [cmake/KinetraWeb.cmake](cmake/KinetraWeb.cmake) makes `SDL2::SDL2` and `OpenGL::GL` from Emscripten's SDL2 port and WebGL 2 (linked `INTERFACE` too, since a static library passes a private dependency's link options on to no one). A `web` configure/build/test/workflow preset: toolchain from `$env{EMSDK}`, Release, `-fexceptions` (the runtime catches a font failure), memory growth, a 5 MB stack, warnings as errors. Test executables link `-sNODERAWFS=1`. | The desktop presets do not change; everything web is behind `EMSCRIPTEN` or the preset. |
| The experiment runner | **Changed from the plan:** no `KINETRA_BUILD_EXPERIMENT` option. The library stays in the web build, and `run_parallel` runs every index on the calling thread in WebAssembly without threads. | Its results never depend on the thread count, and Lab's Evo can then run experiments in a tab; an option would have been a second build to keep alive. |
| Page | `kinetra_web_executable(<target>)` makes `<target>.html` (with `.js` and `.wasm`) around [resources/web/shell.html](resources/web/shell.html): one canvas filling the tab, a status line only while loading or after an error, `?arg=` values as `main`'s arguments. Lab's launcher uses the same function (Lab#483). | A feature is built once, in the canvas; the page only holds it. |
| Audio (#352 merged first) | The page resumes SDL's `AudioContext` on every tap, click or key while it is suspended. | A browser starts it suspended until a gesture, and an application's first sound may come before one. |
| CI | A `web` job, gated by `changes` like `linux`: emsdk 7.0.3 cached with its built SDL2 port (saved also when a later step fails), `cmake --workflow --preset web` (the window-free suites under Node, without `soak` and `slow`), the smoke test in headless Chromium (Playwright 1.55.0, WebGL 2 on SwiftShader), the download size in the job summary, the smoke page as an artifact. Part of `checks`. About 4 minutes with a warm cache. | Answers the issue's open questions on every code pull request. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Desktop loop unchanged | The graphics suite (host rules, frame limits) on `graphics` and `gles3`; the window-free suites | CI `linux`, `windows`; locally `graphics` |
| The web build compiles and links, warnings as errors | `cmake --workflow --preset web` | CI `web` |
| Headless suites in WebAssembly | ctest under Node | CI `web` |
| Same history in WebAssembly | `kinetra_behavior`'s pinned fingerprint passes under Node | CI `web` |
| The frame loop, the ES 3.0 context, the stack rule, the end of a loop | `tools/web_smoke.mjs`: the session and the launcher page each print `ok` (a read-back pixel), the exit request, no draw after it; the launcher's session is destroyed | CI `web` |
| Audio resumes | A sound before any gesture, then a key: the `AudioContext` is `running` | CI `web` |
| Download size | The job summary | CI `web` |

## What and why

Closes #218

A web build of the runtime: the frame loop as a step function, browser pacing, an Emscripten preset with a page that holds the canvas and resumes audio, and a CI job that builds it, runs the window-free suites under Node and the smoke test in headless Chromium. Also the two documentation nits from the review of #353 (the GLAD README names both APIs; the overviews say "ES 3.0 optional"). Lab's packaging and Pages link are Lab#483.

Answers to the issue's open questions:

- **Same history in WebAssembly:** yes for what the suites pin. All 1232 window-free cases pass under Node, including `kinetra_behavior`'s fingerprint of a mixed world over 360 steps (`0xdf591163af8d40a4`, the Linux and Windows value).
- **Which headless tests run under Node:** all of them except those labelled `soak` or `slow`. Two needed a change: `run_parallel` cannot start a thread there (it now runs serially), and one pursuit-game case assumed a 64-bit `size_t` (now independent of it). wasm32 also flagged one `-Wsign-conversion` in `point_index_tests.cpp`.
- **CI on every pull request:** yes, gated like `linux` and `windows`; about 4 minutes.
- **Download size:** the smoke page is 804 kB of `.wasm` (297 kB gzipped) and 170 kB of `.js` (42 kB gzipped).

## Release video

- **Title card** Kinetra in a browser tab.
- **Plain narration** The same program that opens a window on Windows and Linux now runs in a browser tab.
- **Programmer narration** One loop body, called by a blocking loop on the desktop and by `requestAnimationFrame` in the browser; the browser draws through OpenGL ES 3.0, which is WebGL 2.

## Verification

- CI green on ba82292: `linux`, both `windows`, `web` (1232/1232 under Node; smoke `PASS session`, `PASS launcher`, audio `running` after a key), CodeQL.
- Locally: `dev` window-free runtime suites (199), `kinetra_runner` and `kinetra_pursuit_game` (24), `graphics` `kinetra_engine_graphics` (47); clang-format 23.1.5 on every changed file; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on each changed source, and on the `__EMSCRIPTEN__` branches with a stub header; `check_docs.py`, `check_copies.py --base origin/main`, the tools' tests.
- No Emscripten build ran in the worker container (its permission check refused installing emsdk); every web result is from CI.

## Review notes

- Points to look at: the ownership in `src/runtime/frame_loop.cpp` (swap) and `run_launcher` (move into the step); `LauncherLoop`, a mechanical move of the old loop's locals into members (member order keeps the session destroyed before the theme is restored, as before); the `INTERFACE` link in `CMakeLists.txt`.
- In headless Chromium the `AudioContext` started `running` even with `--autoplay-policy=user-gesture-required`, so the audio check proves "running after a key", not the resume itself.
- `EMSDK_VERSION` 7.0.3 prints "unexpected binaryen version: 134 (expected 133)" at link; harmless.

For the next worker:

- A Kinetra test that assumes a 64-bit `size_t` fails in the `web` job; iterator offsets from `std::uint32_t` need a `std::ptrdiff_t` cast under wasm32's `-Wsign-conversion`.
- On the web nothing below `main` is ever destroyed: never leave a copy of state that must die with the loop on the stack of `run_*` (the `std::function` move copies, too).
- Read the `web` job's log with `gh api repos/SMB-M87/Kinetra/actions/jobs/<id>/logs`; the smoke lines start with `kinetra-web-smoke:`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEngE12yVv4BKKCL5RN) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 126.8k tokens written (≈ 195 pages) · 40.4M read · $13.12 at 2026-12 prices, 14:28 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEngE12yVv4BKKCL5RN","role":"worker","written":126783,"read":40425455,"usd":13.12,"at":"2026-12-11T14:28:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
