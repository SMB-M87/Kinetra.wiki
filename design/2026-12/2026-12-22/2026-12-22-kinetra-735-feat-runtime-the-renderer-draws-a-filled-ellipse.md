# feat(runtime): the renderer draws a filled ellipse and its outline

*Pull request [SMB-M87/Kinetra#735](https://github.com/SMB-M87/Kinetra/pull/735), merged 2026-12-22 from `feat/723-filled-ellipse`.*

## Problem

`Renderer` has no filled ellipse. A disc that turns over is, half way, a circle squeezed on one axis, and the Reversi lab (SMB-M87/Kinetra-Lab#1305) approximates it. Any lab that squashes or stretches something round needs the same shape. This is step 4c of the plan in SMB-M87/Kinetra#673.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Calls | `ellipse(center, radii, angle, color)` and `ellipse_outline(center, radii, angle, width, color)` | As settled in the plan; the width is in world units and centered on the edge |
| Equal radii | `ellipse` calls `circle` | The same pixels at any angle, so a disc at rest does not change when a lab switches to `ellipse` |
| Soft edge | One pixel, along the normal of the ellipse | Along the ray from the center the edge would be too wide at the flat side of a thin ellipse |
| Thin ellipses and tight tips | The inside of the edge stops at the long axis, and is fainter there when less than half a pixel of room is left | Beyond the axis it would fold over itself and blend twice |
| A radius of 0 | An ellipse is never drawn thinner than a pixel, unless the longer radius is under half a pixel too; then it is the small dot `circle` draws. An outline is never thinner than a pixel either, also at a width of 0 | With only the soft edge of half a pixel on each side, an upright disc between two columns of pixels disappeared for a frame in the middle of its turn |
| A hole that closes | An outline wider than the ellipse is thick fills; a hole narrower than a pixel fades in by its width. The hole of a thick outline ends in a sharp point, because the rim has a corner exactly where it closes | No seam in the middle, no jump when the hole closes, and no blur at its point on a large ellipse |
| Number of segments | From the larger radius by the rule of `circle`, plus corners where the tip turns faster than that | A long thin ellipse keeps a round tip |
| Refused | A negative or non-finite radius or width, and a non-finite center or angle: `std::invalid_argument` before anything is drawn | A radius that a lab computes wrongly should not pass as an empty picture |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Equal radii | Every pixel against `circle`, eight radii from 0 to 700 pixels, four angles, faded | Full |
| A squeezed and turned ellipse | Against the exact shape, computed per pixel from 64 samples; also a part of an ellipse of 2,400 pixels | Full |
| Turning over | Steps of a tenth of a pixel in radius from 0 to 4: no pixel changes by more than 30 of 255, and a radius of 0 shows a line wherever it stands. The same for an outline that closes | Full |
| Evenly covered | Half translucent: no pixel above half, no gap inside, filled and outlined | Full |
| The outline | Against the exact band around the edge, also wider than the ellipse is thick | Full |
| Refused values | Every parameter negative or non-finite where it may not be; the picture stays empty | Full |
| In a scene | Drawn where `SceneCamera::screen` puts it in five views in 2.5D and 3D; as `circle` at equal radii; evenly covered; a 2D scene keeps the pixels of the same calls without a scene | Full |
| At a height | In `runtime.raised(height, BehindSolids::hidden)` it lies on top of the solid under it, and one on the floor stays hidden | Full |

## What and why

Closes #723

Part of #128

What a reader must learn: `runtime/renderer.h` has `ellipse` and `ellipse_outline` next to `circle`. They take part in scenes, `raised` and `ScopedOpacity` as every flat shape does. A lab that turns a disc over passes `radius * std::abs(std::cos(turn))` as one of the radii and needs no special case for the middle.

## Release video

- **Title card:** A disc that turns over
- **Plain narration:** A disc that turns over is a circle that gets narrower, becomes a line, and grows back in the other color. The engine can now draw every shape in between.
- **Programmer narration:** The edge of a squeezed circle is softened along its normal, and stops at the long axis, so nothing is drawn twice. Film a Reversi move that flips a long row, close up and at a slow speed, once Reversi uses it.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `src/runtime/**`)

On 6160599, which holds the fix of the reviewer's finding (592f80e) and `feat/128-lab-needs` as it was merged (ffddde6, SMB-M87/Kinetra#721):

- `cmake --build --preset graphics -j2` and `ctest --preset graphics -L graphics -j2`: 224 of 224 passed.
- `cmake --build --preset gles3 -j2` and `ctest --preset gles3 -L graphics -j2`: 224 of 224 passed.
- `cmake --build --preset dev -j2` without a warning and `ctest --preset dev-fast -j2`: 2134 of 2134 passed.
- `a translucent outline of a circle covers no pixel twice where its hole closes`: 22 of its 327 outlines fail without 592f80e, none with it. The random loop outside the repository ran again on 6160599: no pixel drawn twice.
- On 4a57d40, not repeated since: the external consumer (`tests/consumer`, with graphics), which takes the address of both calls, builds and runs.
- `python3 -B -m unittest discover -s tools/tests` (721, 1 skipped), `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` and `check_test_input.py`: OK.
- `clang-format --dry-run --Werror` on the changed `*.h` and `*.cpp`: clean. A Clang syntax check with warnings as errors of `renderer.cpp` and `runtime_tests.cpp`: clean; of `scene_drawing_tests.cpp` and `web_smoke.cpp` on 4a57d40.
- On 4a57d40: the browser smoke test draws a squeezed disc on the floor of a scene. Its `session` run passes as a program of this machine, on the `gles3` libraries with a stand-in for `emscripten.h`.
- On 4a57d40: `circle` before and after: one hash over 72 pictures (four zooms, six radii, 2D, 2.5D and 3D) is the same with the old and the new `renderer.cpp`.
- A loop outside the repository: 20,000 random translucent ellipses and outlines in 2D, 2.5D and 3D, no pixel drawn twice; and 40,000 more with radii up to 8,000 pixels, also none. On the first version of the outline, the new test with wide outlines around a speck found 31 of 400 pictures with such a pixel.
- Pictures looked at by the author: a row of thirteen discs through a flip, filled, translucent, outlined, and an outline alone, with radii of 32 and 6 pixels, upright, turned and in 3D; and ellipses 800 pixels long, from no thickness to 8 pixels. As intended. On 4a57d40: the point of the hole on an ellipse of 3,000 by 750 pixels, and the tip of a filled one of 3,000 by 60, straight and turned, before and after. The point is sharp now, and the tip is as it was.

Not run here: a browser (CI's `web` job) and Windows.

## Review notes

- **Look first at** `EllipseRim` in `src/runtime/renderer.cpp`: it holds the corners of one quarter and mirrors them, so both sides meet in exactly the same points.
- **Base:** `integration/128-views`, which has SMB-M87/Kinetra#721 since e3ec541.
- **The reference still of the issue** has no home in this repository: there are no stored pictures. The tests compute the exact shape per pixel instead. No pixel differs by more than 0.4 of its coverage; the largest differences are at sharp tips. The mean over the edge is at most 0.13, nearly all from the number of segments of `circle`, which keeps corners within a quarter of a pixel.
- **The capture tool** of Kinetra-Lab (read at f7c6c7f) renders a session through the same `Runtime` and reads it with `runtime.reader().frame()`, as these tests do, so its stills need nothing new.
- **`circle`** only shares its number of segments with the ellipse now.
- **Known limit:** the soft edge is a pixel of the 2D view on the floor, as for `circle`, so it is narrower where a tilted view shortens the floor. Smooth edges are step 5.

### For the next worker

- **Slivers blend twice.** The graphics card rounds corners to a 256th of a pixel. Two corners closer than that, joined to one far away, can turn a thin triangle inside out over its neighbors, and one pixel in a translucent shape lights up. About 1 in 1,000 random shapes had it, and only a loop of random shapes found it. Corners closer than a 32nd of a pixel are now one, and a closed outline is filled across.
- **A fade needs a corner where it begins and ends.** Without one it stretches over a whole segment, which small shapes hide: the hole of an outline ended in a wedge of 35 pixels on an ellipse 3,000 pixels long.
- **For the writer of the train:** *Engine-runtime-drawing* (section *Shapes*, the sentence "The renderer knows `circle`, `box` …") lists the shapes, and *Engine-ui-camera-views-drawing* (section *What belongs inside*: "circles, boxes, lines and polygons") names them for a scene. Both need the ellipse and its outline. *Engine-runtime* only shows `circle` in an example.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnuGaQSgVixypmvNTH) · [tester](https://claude.ai/code/session_01PNJvEmvsY2AeeNLoeFUHWT) · [reviewer](https://claude.ai/code/session_01PNJvEkyxK2rZiV4WcEGoNU) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEnuGaQSgVixypmvNTH

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
