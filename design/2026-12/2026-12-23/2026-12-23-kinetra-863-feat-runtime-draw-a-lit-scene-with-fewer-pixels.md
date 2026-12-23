# feat(runtime): draw a lit scene with fewer pixels and samples

*Pull request [SMB-M87/Kinetra#863](https://github.com/SMB-M87/Kinetra/pull/863), merged 2026-12-23 from `ext/862-fewer-pixels`.*

## Problem

The cost of a lit scene is per pixel, and its size and its four samples per pixel are fixed (`src/runtime/scene_target.cpp`). A device without a strong graphics card has nothing to give up that helps: Skatepark's own low setting gains 7 to 10% (SMB-M87/Kinetra-Lab#1511).

Measured with this branch: Skatepark's opening scene at 1280x720 on the web build, Chromium with SwiftShader, 4 processor cores, Lab b123e14, the best of two runs of 3 s.

| Scale | Samples | ms a frame | Against the default |
| --- | --- | --- | --- |
| 1 | 4 (the default) | 272 | 1 |
| 1 | 1 | 196 | 1.4 times as fast |
| 0.75 | 4 | 187 | 1.5 |
| 0.75 | 1 | 140 | 1.9 |
| 0.5 | 4 | 116 | 2.3 |
| 0.5 | 1 | 84 | 3.2 |

The scaling itself costs about 5 ms: at a scale of 0.99, with 2% fewer pixels, a frame takes 0 to 5 ms longer than at 1. No graphics card was at hand, so nothing here says what a phone gains.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the setting looks like | A member of `LitScene` beside `Shadows`: `struct Resolution { float scale{1}; int samples{4}; }`, `Resolution resolution{}` | A scene is handed over every frame, so a change shows in the next one without a new scene; an application already sets its shadows there. A switch on the renderer would also reach the tilted views and other labs' scenes |
| Allowed values | `scale` is any number, held between 0.5 and 1; one that is not finite is refused, and so is a number of samples other than 1 or 4 | An application picks its own steps, 0.75 among them, and a scale it works out itself cannot fail. Four samples is what every WebGL 2 device must offer; two is often rounded up to four |
| Where the scaling happens | In `SceneTarget::close`, in the pass that already copies the scene to the window | No extra pass; the interface is drawn after it at the window's own size |
| Filter | Bilinear, on colours that carry their opacity | Calmest and cheapest: in a prototype Catmull-Rom with five reads cost 18 ms more a frame and showed the stairs of one sample more sharply |
| Which buffer | A second `SceneTarget`, made only while a scene asks for less than the default | Tilted views and default lit scenes keep today's buffer, code path and memory; the two sizes never take turns in one buffer |
| One sample | No multisampled buffer and no resolve: the scene is drawn into the texture the scaling reads. At full scale it is drawn straight to the window, as `smooth_edges(false)` does today, and through a texture only when it fades | Edges become stairs of one drawn pixel. The scaling softens them, so at 0.5 they look like soft stairs of two window pixels, and thin far lines can break up. With four samples edges stay calm at every scale |
| `smooth_edges(false)` with a lower scale | One sample at that scale | The switch keeps its meaning |
| A scene in a part of the window | Drawn in the corner of the smaller buffer at its own size, rounded up, and read no nearer than half a pixel to its border | No new buffer for each part, and no colour of a neighbour at the rim |
| A driver that refuses the buffer | Hard edges at the size of the window with one warning, as today. A refused scale is not asked for again, nor a larger one; a smaller scale, or one sample after a refusal of four, still is. A shader that does not compile, or too few samples, is final | One known way to fall back, and a device short of memory can still step down |
| Window coordinates | Only the buffer knows the scale: the eye camera, picking, the interface, `draw_into` and the frame reader keep the size of the window | An application and a capture notice nothing |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The default is today's picture | The existing drawing suites unchanged; a new test pins four samples of every window pixel; default pictures before and after the change are equal byte for byte | Graphics |
| A lower scale gives a buffer of the expected size | The sizes and samples asked of OpenGL, at even and odd window sizes | Graphics |
| The picture fills the window | At scale 0.5 no pixel at the window's border is empty, and a block's place and size match the full picture within half a drawn pixel | Graphics |
| Part of the window, fading | Nothing outside the part, no empty rim, a faded scene mixes as a whole, at 0.5 with 1 and 4 samples | Graphics |
| Changed at run time | Back and forth over all settings, three rounds: equal pictures each time, one new buffer for each change, and no buffer or texture left behind | Graphics |
| Next to a tilted view and 2D in one frame | They are equal byte for byte to a frame with the default setting | Graphics |
| Values | A scale below 0.5 or above 1 draws as the nearest bound; NaN, infinity and samples 0, 2, 8, -1 throw; a refused buffer warns once and draws | Graphics |
| Window coordinates | The pixel where the eye camera places a point shows that point at every setting; the frame read back has the size of the window | Graphics |
| At least twice as fast | The table above again with the real code, and what the scaling alone costs | Web build in SwiftShader |
| Web and Windows compile | Both once, before the approval | Build |

One pull request; files: `lit_scene.h`, `lit_scene.cpp`, `scene_target.*`, `batch_renderer.*`, `tests/lit_scene_tests.cpp`. All inside the territory, and none of them is a file of SMB-M87/Kinetra#825.

## What and why

An application can draw a lit scene with fewer pixels and samples: `LitScene::resolution`, a scale from 0.5 to 1 and 4 or 1 samples, changed from one frame to the next. The scene is scaled up to the window; the interface and text stay sharp. With the default nothing changes.

What a reader must learn: what each setting saves and costs in looks (the table above, and the row *One sample*). For Skatepark: fine grain disappears from the ground at 0.75 and below, because its grains become smaller than a drawn pixel.

Closes #862

## Verification

- Risk level: Full (the verify skill's table: `include/kinetra/**` and `src/runtime/**`).
- `cmake --build --preset graphics --target kinetra_scene_drawing_tests kinetra_engine_runtime_tests`, `ctest --preset graphics -L graphics`: all pass (offscreen SDL, Mesa in software).
- Default pictures against 52c1443f: 16 frames (two window sizes, smooth edges on and off, faded and not, whole window and `draw_into`, a lit scene and a tilted view together) have equal hashes.
- Web: Lab's launcher page built with this branch (Emscripten 7.0.3) and measured, table above.
- Windows: `kinetra_runtime` and `lit_scene_tests.cpp` compile with MinGW GCC 13 (cross build with `KINETRA_WARNINGS`, no warnings). Not linked and not run on Windows; the train's pull request does that.
- `clang++ ... -Werror -fsyntax-only` on the changed files, `clang-format` 23.1.5, `check_comments.py`, `check_docs.py`, `check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests` (799 tests): pass.
- Not run: a real graphics card or a phone.

## Review notes

- `batch_renderer.*`, beyond the files first announced: a second `SceneTarget`, its `begin_frame`, and the choice between the two in `lit_scene`.
- In `SceneTarget::make_buffers` the texture is now made before the renderbuffers, because one sample draws straight into it.
- Two lit scenes in one frame that ask for different lower settings make the smaller buffer again for each: right pictures, more time. No application does this; one setting for all scenes of a frame costs nothing extra.
- A part that is larger than the window and sticks out on two opposite sides shows its last two or three visible columns stretched below scale 1, because its edges fall between drawn pixels. No application draws such a part.
- The reviewer's finding, a refusal that also blocked smaller scales, is fixed in the last commit, with a test that failed before.
- The tester's finding, an empty line when one pixel of a scaled part is still in the window, is fixed in 96f16b13.
- `lit_scene_tests.cpp`'s `Stage` takes a window size and keeps the log, for the new tests.

### For the next worker

- For the Lab half: 0.75 with four samples is the mild step (1.5 times as fast), 0.5 with four samples more than doubles the speed with calm edges, and one sample is the last resort.
- A Windows compile in a Linux container: `g++-mingw-w64-x86-64-posix` plus the headers of Ubuntu's `libsdl2` source package.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEJCz2Q2uBiryR2FQE) · [tester](https://claude.ai/code/session_01X7aQDFm34RAufG4Rikbm92) · [reviewer](https://claude.ai/code/session_01X7aQDEWuipCFt337EPJie6) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

Effort: 127.9k tokens written (≈ 197 pages) · 29.8M read · $12.48 at 2026-12 prices, 05:22 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEJCz2Q2uBiryR2FQE","role":"manager","written":127857,"read":29771178,"usd":12.48,"model":"opus","at":"2026-12-23T05:22:06Z"} -->

https://claude.ai/code/session_01X7aQDEJCz2Q2uBiryR2FQE

---
_Generated by [Claude Code](https://claude.ai/code)_
