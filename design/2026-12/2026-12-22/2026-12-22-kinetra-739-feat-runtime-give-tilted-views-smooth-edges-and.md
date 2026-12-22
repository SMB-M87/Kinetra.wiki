# feat(runtime): give tilted views smooth edges, and measure the frame budget

*Pull request [SMB-M87/Kinetra#739](https://github.com/SMB-M87/Kinetra/pull/739), merged 2026-12-22 from `feat/128-smooth-edges`.*

## Problem

The edges of blocks, tiles and thin lines are staircases in 2.5D and 3D, and a line about a pixel wide breaks into dashes. 2D hides this: its circles soften their own edge and most of its boxes stand straight. This is step 5 of the plan in SMB-M87/Kinetra#673, which also asks for the frame budget to be measured.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How the picture reaches the window | The scene is drawn on a transparent buffer with four samples per pixel, resolved to a texture, and laid over the window once at the end of the scope | What was drawn before stays where it is, so the window is never copied. A direct copy to the window can fail in WebGL 2 on a format mismatch. A face without transparency arrives with exactly its color |
| Size of the buffer | The whole frame, also for a scene in `draw_into` | The rectangle's viewport and scissor stay as they are, and one buffer serves all previews of a frame |
| Life of the buffer | Made by the first tilted scene; freed by a frame that follows one without a tilted scene, by a resize, and with the runtime | About 36 bytes per pixel (75 MB at 1920 x 1080) is too much to hold while a lab is in 2D |
| The switch | `runtime.renderer().smooth_edges(bool)`, on by default, counted from the next scene on; `smooth_edges()` tells what was asked | One call that a lab or a settings row can make. It is not part of `SceneView`, because it does not say where anything is |
| A driver that refuses | Hard edges for the rest of the run and one warning (`runtime.scene`, with the reason). Tried once, not again after a resize | A retry would ask OpenGL for errors in every frame |
| Soft shapes | Colors are taken inside the triangle (`centroid`) in the scene's two programs | Without it a circle's soft rim got 3% heavier, a dot of 0.05 units 16%, and a ball's rim got off-colored pixels. A test fails for each program without it |
| Phones | The samples are dropped as soon as they are resolved, where the driver offers that (`glInvalidateFramebuffer`) | A phone's card then need not write them to memory. Not measured: this container has no such card |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Edges mix, insides keep their color, no stray color | `smooth_edges_tests.cpp`: hard and smooth pictures compared pixel by pixel in four tilted views, also faded | Full |
| 2D makes no buffer and keeps its pixels | The same file: calls of the loader's function counted, framebuffers counted, pixels equal | Full |
| Under, around and over the scene; `draw_into`, resize, pixels per place, an exception, `read_back` | The same file, one case each | Full |
| No state leaks, no question to OpenGL per frame, everything freed while the context lives | The same file, with the loader's functions replaced | Full |
| A driver that refuses: no memory, no samples, an error, an unsupported framebuffer | The same file: pixels of hard edges, one warning over six frames and two resizes, no OpenGL error left | Full |
| Budget | `kinetra_scene_benchmark`, by hand | Full; the phone by the user |

## What and why

Part of #128

- Scenes in 2.5D and 3D have smooth edges (`src/runtime/scene_target.cpp`). A lab changes nothing.
- `view/view_mode.h` holds `ViewMode` and, with it, `ViewSettings`, `view_modes`, `view_name` and `view_named`: what a saved choice needs. It includes no header of Kinetra. `scene_camera.h` and `view_switch.h` include it, so every existing include keeps working.
- The review checklist has the line about a constant-time check that becomes a loop, and the lines that the reviewers of SMB-M87/Kinetra#721, SMB-M87/Kinetra#735 and this pull request proposed. The checklist is not under the reading budget, which did not change.

### The budget, measured

1280 x 720, best of five rounds of 12 frames, all cases in turn, while no other build ran, on 2a30500. Intel Xeon at 2.1 GHz, 4 cores. *Alone* leaves out the driver's uploads, draws, clears and copies. The benchmark counts the draw calls and bytes of each case, and fails when a case sends nothing.

| CPU time per frame | Browser, hard | Browser, smooth | Native alone, hard | Native alone, smooth |
| --- | ---: | ---: | ---: | ---: |
| 200 blocks and cylinders, 3D | 0.07 ms | 0.07 ms | 0.01 ms | 0.01 ms |
| **2,000 blocks and cylinders, 3D** | **0.31 ms** | **0.37 ms** | 0.12 ms | 0.12 ms |
| 10,000 blocks and cylinders, 3D | 1.81 ms | 1.78 ms | 1.10 ms | 1.12 ms |
| 2,000 prisms of five sides, 3D | 3.93 ms | 3.89 ms | 1.23 ms | 1.21 ms |
| 2,000 balls as free meshes, 3D | 0.20 ms | 0.25 ms | 0.12 ms | 0.11 ms |

Differences between hard and smooth of a tenth of a millisecond or less are noise.

| CPU time per frame in 2D | Browser | Native alone | Sent per frame |
| --- | ---: | ---: | ---: |
| 2,000 blocks and cylinders | 9.5 ms | 2.8 ms | 5.3 MB |
| 2,000 balls as free meshes | 161 ms | 55 ms | 69 MB |
| 2,000 balls as `circle` | 18 ms | 5.4 ms | 10 MB |

An earlier version of this table had 7.1 and 118 ms for the first two in the browser: those runs never sent the flat shapes to the driver (found by the reviewer).

| The plan's budget | Measured |
| --- | --- |
| At most 1 ms per frame on the web for 2,000 solids | 0.37 ms with smooth edges for blocks and cylinders: inside it. **Not for `Solids::polygon`:** 3.9 ms, because each prism is built again every frame; about 500 of them fill the budget |
| At most 16 draw calls per scene in i4sim | One more per scene, to lay the picture over the window |
| 60 frames per second on the user's phone | **Not measured.** Both runs draw on a software driver, which says nothing about a graphics card. With its driver the native run takes 9 ms hard and 37 ms smooth for 2,000 solids: that is the processor doing the card's work |

**Free meshes in 2D: my advice.** The advice to draw balls with `circle` there is enough while no lab draws meshes in 2D, and it saves a factor of about 9 in the browser. It stops being enough when a lab draws more than a few dozen: 100 balls already cost about 8 ms in the browser, and a player who switches from 3D to 2D would see it. The way out is then to draw them in 2D as in a view from straight above, one instanced call, which costs 0.25 ms for 2,000 in 3D.

## Release video

- **Title card:** Smooth edges
- **Plain narration:** The same scene twice: first with staircase edges and broken lines, then smooth.
- **Programmer narration:** Four samples per pixel, only in 2.5D and 3D; 2D pays nothing. Film `smooth_edges(false)` next to the default, zoomed in on a thin line and a turned block.

## Verification

Risk level: Full (public headers and runtime sources, `tools/verify/impact.md`)

At fc23cf7fa3624e1d02cca1139abbb1ad724791c0, with `integration/128-views` at 3cf6ac8 (the ellipse, SMB-M87/Kinetra#735) merged in:

- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics`: 247 of 247 passed. The same with `gles3`: 247 of 247.
- `cmake --build --preset dev` without a warning and `ctest --preset dev-fast`: 2134 of 2134 passed, on the commit before (0c3c0a5); the last one changes one line of a graphics test.
- `kinetra_scene_benchmark` builds without a warning in GCC, Clang and Emscripten and ends with exit code 0: every case draws.
- clang-format, `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py`, `check_test_input.py` and the tool tests: OK.

The tester's seven tests (476b72d) all pass: 221 of 221 in `graphics` and 105 of 105 of the scene tests in `gles3`, run by the tester.

At 80261d537255daaada197996f1118090e35a0a47, before those tests and two lines in the review checklist, with `integration/128-views` at e3ec5415 merged in:

- `cmake --build --preset graphics && ctest --preset graphics -L graphics`: 214 of 214 passed.
- `cmake --build --preset gles3 && ctest --preset gles3 -L graphics`: 214 of 214 passed.
- `cmake --build --preset dev && ctest --preset dev-fast`: 2134 of 2134 passed.
- External consumer: `cmake -S tests/consumer ... -DCONSUMER_GRAPHICS=ON`, built and run, exit code 0.
- `clang-format --dry-run --Werror` on the changed C++ files; `clang++ -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on ten files, in both OpenGL dialects: clean.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py`, `check_test_input.py`: clean. `python3 -B -m unittest discover -s tools/tests`: 721 tests, OK.
- Browser: `kinetra_web_smoke` built with Emscripten 7.0.3 and run by a copy of `web_smoke.mjs` that starts a local Chrome and answers its request for a favicon: session, launcher, fit, view and touch all passed, without the warning of a refused buffer. A picture of its 3D view shows mixed edge pixels.
- Looked at pictures with and without smooth edges in 2.5D and 3D: a dashed line became whole, blocks and tiles lost their steps, circles and marks on tops look the same, faces keep their color.
- Not run: Lab against this branch (CI's `lab` job builds it), and a real graphics card.

**Tests changed in `tests/scene_drawing_tests.cpp`**, none about the inside of a face:

| Test | Change | Why |
| --- | --- | --- |
| a view from straight above shows the 2D picture | Smooth edges off | It counts pixels that differ from 2D, whose edges are hard. The new file compares hard with smooth |
| an ellipse seen from straight above in a scene is the one of the 2D picture | Smooth edges off | As the row above. With them a few pixels of a soft rim differ by up to 80 levels, for a circle as for an ellipse, while the sum over the picture stays the same |
| a mesh without height is a plate in the color of the lab up to its edge | Smooth edges off | It allows no pixel but the plate's color and black; a mixed edge pixel is neither |
| a shape at the height of a top covers it without speckles | Looks at the mark up to 0.63 of the size, was 0.65: one pixel less, of a mark drawn at 0.70 | High above the floor the soft rim is several pixels wide on the screen and reaches that ring; the pixels there are now mixed. They were the only ones that failed |
| raised shapes cost one draw call per run | One draw call more | The picture laid over the window |

## Review notes

- **Main risk:** a graphics card or phone driver that behaves differently from the software driver. The switch is the plan's first retreat.
- The refusal is final for the run, also when it came from a window too large for the memory.
- A translucent shape in a scene can differ from before by a level or two of 255 (the tests allow two): its color is rounded once more on the way to the window. Many faint layers on one spot, such as fog or trails, add up: the tester measured up to 5 levels at 10 layers and 16 at 40 layers of alpha 0.02. Neither way is wrong, as both round once per layer.
- `kinetra_scene_benchmark` is not built by default, so CI does not notice when it stops compiling.
- Kept out: a faster prism and instanced meshes in 2D (numbers above): SMB-M87/Kinetra#740.

### For the next worker

- **For the writer of the train:** *Engine-ui-camera-views-drawing*, section *Light and fading*: smooth edges in 2.5D and 3D, how to turn them off, what a refused buffer looks like in the log, the memory; and the costs: many balls in 2D as `circle`, and prisms as the expensive solid. *Engine-ui-camera-views*: `view/view_mode.h` for a saved choice. *Engine-runtime-module*: `scene_target.cpp`. *Engine-runtime-module-tests* and *Tools-tests*: `smooth_edges_tests.cpp` in `kinetra_scene_graphics`, and the benchmark.
- A new program that draws in a scene needs `centroid` on its interpolated colors.
- A picture test that wants only two colors at an edge calls `runtime.renderer().smooth_edges(false)` first.
- Browser benchmark: build `kinetra_scene_benchmark` with the `web` preset and open its page; the table comes out on the console.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnuGaQSgVixypmvNTH) · [tester](https://claude.ai/code/session_01PNJvEpRKNU6AGBndM1SAga) · [reviewer](https://claude.ai/code/session_01PNJvEpMg6YtfUpE7nicmq2) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
