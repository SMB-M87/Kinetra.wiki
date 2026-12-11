# feat(runtime): OpenGL ES 3.0 rendering path beside OpenGL 3.3

*Pull request [SMB-M87/Kinetra#353](https://github.com/SMB-M87/Kinetra/pull/353), merged 2026-12-11 from `feat/217-gles3`.*

## Problem

The runtime asks for an OpenGL 3.3 core context and its shaders start with `#version 330 core`. A browser (WebGL 2, #218) and Android (#127) offer OpenGL ES 3.0 only, so the engine needs a rendering path that runs on ES 3.0, beside the 3.3 path that Linux and Windows keep.

**The first step, done:** an ES 3.0 context on Linux (Mesa, `SDL_VIDEODRIVER=offscreen`), with the shaders' version line swapped, ran the 45 graphics tests. What failed:

| Failure | Cause | Fix |
| --- | --- | --- |
| 27 tests: `GL_INVALID_ENUM` and empty read-back frames | `glGetIntegerv(GL_DRAW_BUFFER)` in `src/runtime/frame_reader.cpp` is desktop-only | `GL_DRAW_BUFFER0`, valid in both (this branch's first commit; 45/45 graphics tests still pass on 3.3) |
| 1 test: "read-back ignores the caller's read state" | The *test* sets `glReadBuffer(GL_FRONT)`, which ES forbids for the window (only `GL_BACK` or `GL_NONE`) | The test uses `GL_NONE` on ES, `GL_FRONT` on 3.3 |
| Shaders | Need `#version 300 es` and a default float precision in fragment shaders | One source with a per-path version line |

Nothing else failed: the vertex arrays, buffers, `GL_R8`/`GL_RGBA8` textures, blending, `gl_VertexID`, `fwidth`, the pack state and `glReadPixels(GL_RGBA, GL_UNSIGNED_BYTE)` all lie in the ES 3.0 subset. With the three fixes, 45/45 graphics tests pass on ES 3.0.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a build picks the path | CMake option `KINETRA_GLES3` (default `OFF`), a private compile definition of `kinetra_runtime` | Web and Android only ever have ES, so it is a build-time choice; #218 turns it on for Emscripten, #127 for Android. No runtime switch: desktop users never need one, and it would be a second path to keep alive in every build |
| Context | `KINETRA_GLES3`: `SDL_GL_CONTEXT_PROFILE_ES`, 3.0, `gladLoadGLES2Loader`, checked with `GLAD_GL_ES_VERSION_3_0`; otherwise unchanged (3.3 core) | The same check that reports "the driver offers …" keeps working on both |
| GLAD loader (open question) | Keep the one in `include/glad`: it was generated with `gles2=3.2` beside `gl=4.6`, so it already loads ES 3.0 | No second loader, no regeneration |
| Shader source | One body per shader, written in the overlap of GLSL 3.30 and GLSL ES 3.00, with `precision highp float;` in every body; only the `#version` line differs (`330 core` or `300 es`), joined in at compile time | The user's condition from 2026-12-05: simple across all four platforms. GLSL 3.30 accepts precision qualifiers and ignores them; `highp` is mandatory in ES 3.00 fragment shaders, so the SDF text keeps the same precision as on desktop |
| Read-back | `GL_DRAW_BUFFER0` on both paths | One code path; both APIs return `GL_BACK` for the window |
| Tests on ES | One test file for both paths: the read-back case detects ES from `glGetString(GL_VERSION)` ("OpenGL ES …") and uses `GL_NONE` there; a new case checks that the context matches the build (`KINETRA_GLES3` is also defined on the test target) | Without the new case, a CI run that silently fell back to 3.3 would still pass |
| CI (open question) | Yes: the Linux job gets a `gles3` workflow preset that builds only `kinetra_engine_runtime_tests` with `KINETRA_GLES3=ON` and runs its graphics label on Mesa | Keeps the ES path from rotting before #218 lands, at the cost of one more test target build (about a minute on 8 cores here; ccache shares the rest). Windows stays on 3.3 only |
| Linking | Unchanged (`OpenGL::GL` on desktop, also with `KINETRA_GLES3`) | GLAD loads every function through SDL; the Emscripten link is #218's |

Out of scope: the WebAssembly build (#218), Android (#127), Lab's labs.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The 3.3 path draws as before | `ctest --preset graphics -L graphics` (45 tests), 3.3 context | Targeted, local and CI |
| The ES 3.0 path draws the same | The same 45 graphics tests with `KINETRA_GLES3=ON` on Mesa's ES 3.0 context | Targeted, local and CI (new `gles3` preset) |
| Read-back on ES reads the window's frame and restores the caller's state | The existing read-back cases, with `GL_NONE` as the caller's read buffer on ES | Targeted |
| A driver without ES 3.0 is reported, not crashed into | The version check names "OpenGL ES 3.0" and the driver's version string | Review (no driver without it in CI) |
| Shaders compile on both | Every graphics test compiles all four programs (shape, glyph, image) | Targeted |
| Build without runtime unchanged | `headless` workflow preset | CI |

## What and why

Closes #217

Adds an OpenGL ES 3.0 rendering path to the runtime beside OpenGL 3.3 core, chosen at build time with `KINETRA_GLES3`, as the first step towards the browser (#218) and Android (#127) builds.

- `src/runtime/window.cpp`: the context request, the GLAD loader and the version check follow the build (`context_profile`, `load_context_functions()`, `context_version_present()`); the error messages keep their form, with "OpenGL ES 3.0" in an ES build.
- `src/runtime/batch_renderer.cpp`: shaders are bodies without a `#version` line; `shader()` passes the build's version line as a first source string.
- `src/runtime/frame_reader.cpp`: `GL_DRAW_BUFFER0` instead of `GL_DRAW_BUFFER`.
- `CMakeLists.txt`, `CMakePresets.json`, `ci.yml`: the option, the `gles3` presets (configure, build of `kinetra_engine_runtime_tests` only, test with the `graphics` label, workflow), one Linux CI step.
- Docs: the ES path in the runtime module README ("How it works", with how #218 and #127 turn it on), the options and presets tables, the CI table, the Runtime page and header contracts.

## Verification

- `cmake --workflow --preset gles3`: 46/46 graphics tests on Mesa's OpenGL ES 3.0 (`SDL_VIDEODRIVER=offscreen`, `LIBGL_ALWAYS_SOFTWARE=1`), GCC with warnings as errors.
- `ctest --preset graphics -L graphics`: 46/46 on OpenGL 3.3 core.
- `dev` window-free runtime suites (impact table row): 199/199.
- clang-format 23.1.5 `--dry-run --Werror` on the changed sources; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the four changed `.cpp` files, with and without `-DKINETRA_GLES3`.
- `tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: pass.

## Review notes

- The only desktop-only call was `GL_DRAW_BUFFER` in the read-back; a test also used `GL_FRONT` as the caller's read buffer. Everything else already sat in the ES subset.
- No Windows change: Windows keeps 3.3 and does not run the `gles3` preset.

For the next worker (#218): set `KINETRA_GLES3` for Emscripten before the option (or in the web preset) and link WebGL 2 there (`-sMAX_WEBGL_VERSION=2`, no `OpenGL::GL`); the code needs nothing more. Run the graphics suite locally with `cmake --workflow --preset gles3` (Mesa offers ES 3.0 through the offscreen driver's EGL).

Sessions: [worker](https://claude.ai/code/session_01PNJvEpDt3gHZoX6Rx53d9w) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 44.0k tokens written (≈ 68 pages) · 11.4M read · $4.41 at 2026-12 prices, 13:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpDt3gHZoX6Rx53d9w","role":"worker","written":43987,"read":11447128,"usd":4.41,"at":"2026-12-11T13:20:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
