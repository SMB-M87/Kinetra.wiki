# feat(runtime): draw a world under a tilted view, with solids that hide each other

*Pull request [SMB-M87/Kinetra#700](https://github.com/SMB-M87/Kinetra/pull/700), merged 2026-12-22 from `feat/128-angled-view`.*

## Problem

A lab draws the world straight down with `Renderer`. It needs to draw that same world at an angle, with blocks that have a height and hide what stands behind them, without a second drawing path and without a changed pixel in 2D. This is step 2 of the plan in SMB-M87/Kinetra#673, and it unblocks SMB-M87/Kinetra-Lab#481.

## Decisions

The plan's decisions hold. These are the choices this step added:

| Decision | Choice | Why |
| --- | --- | --- |
| How a scene ends | `runtime.scene(view)` returns a `SceneScope`; leaving its block ends the scene | An exception ends it too, and nobody forgets the end |
| Calls that do not belong in a scene | A second scene, `begin`, `end`, `draw_into`, text, images and everything of the interface (frames, rectangles, widgets, the hit flash, touch controls, debug labels) throw `std::logic_error`, in 2D too, before their first pixel | A lab finds the mistake before anyone switches the view. What shows only now and then, such as a flash or an error, throws when it is idle too, so the mistake does not wait for the first hit |
| The camera moves during a scene | The scene keeps the camera it started with, in every view | A `ScopedCameraShift` inside a scene would otherwise move the 2D view only; put it around the scene |
| Solids with a flat shape between them | The flat shape lies over the earlier solids; depth stays, so a later far solid is still hidden by an earlier near one | A ring on one mover must not bring forward what stands behind that mover |
| Light | One fixed light in the world. A side turned away gets gradually darker instead of all of them equally dark | The two visible sides of a block stay apart at any turn. A top face has exactly the given color |
| Translucent solids | Depth first, then color, after the opaque ones of the same run | No hidden face shines through. A translucent solid does hide solids drawn in a later run behind it, so draw it last |
| A solid faded to nothing | Not drawn, depth included | It would hide what stands behind it |
| Outline of `Solids::polygon` | Convex in 2D as well, up to the rounding of its world points: a flat or barely dented corner is drawn | A lab that only runs in 2D would otherwise break at the first switch. A body with a weak bend, which the physics accepts, must not throw at some angles far from the origin. `prism_mesh` keeps the exact check, for a caller's own local points |
| Overlapping solids with tops at one height | Not decided: give them different heights. A difference of `distinct_height_in_view_heights` (0.001 of the view's height) is enough with 24 bits of depth | Letting the later call win, as in 2D, needs a depth bias of 4 steps per solid. In a window 1,080 pixels high, 2,000 solids then show a solid that lies up to 12 pixels behind (2.5D) or 4 (3D); one pixel holds up to about 160 solids |
| `Solids` | A small value from `runtime.solids()` | It holds no state of its own. `engine.h` only names it and the scene, so the 3D headers do not reach every lab through it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| 2D stays pixel for pixel | A frame drawn with and without a 2D scene has equal bytes; the existing graphics tests are unedited | Full |
| A turned 2.5D is one constant to change | Depth order, floor points, screen boxes, colors, fading, labels and tags run at a turn of 0°, 20° and 45° | Full |
| Drawing and picking agree | The pixel drawn at `ground(pixel)`, and the drawn outline of a solid within one pixel of `screen_bounds` | Full |
| Overlapping solids | The highest top shows at every sampled point, from the smallest difference the contract names, for every pair of shapes and either order | Full |
| Nothing of the interface belongs in a scene | Text, images, icons, buttons, frames, rectangles, widgets, the hit flash, touch controls, graphs, labels and error panels each throw in 2D, 2.5D and 3D, and leave no pixel behind | Full |
| A valid polygon never throws | A plank with a weak or no bend, at 1,000 angles, up to 3,000 units from the origin, in either direction; a dented, crossing or twice drawn outline does throw there, at every angle | Full |
| A scene leaves nothing behind | The 2D drawing after a scene has the bytes of the same drawing alone; a scene in `draw_into` stays in its rectangle | Full |
| Both OpenGL dialects and the browser | Presets `graphics` and `gles3`; the web smoke test draws a tilted scene | Full |

## What and why

Part of #128

What a reader must learn:

- `runtime/scene.h`: between `const auto scene = runtime.scene(view);` and the end of its block, the flat shapes of `Renderer` lie on the floor of the chosen view. Everything that belongs on the screen comes after it, and throws inside it.
- `runtime/solids.h`: `runtime.solids()` draws a `box`, a `circle` (a cylinder) and a convex `polygon` (a prism, from world points) with a `SolidHeight{base, height}` in world units. In a 2D view they are today's flat shapes.
- **Solids that overlap need tops at different heights.** With equal tops the picture under a tilt is undecided and can speckle; in 2D the later call covers the earlier. `distinct_height_in_view_heights` in `solids.h`, times the height of the view in world units, is a difference that always decides with 24 bits of depth. With 16 bits there is no guarantee.
- `Renderer::require_screen("A button")` throws inside a scene: call it at the start of a drawing function of your own that draws on the screen with `Renderer` itself. A function that starts with `ui::draw_frame`, `overlay::draw_rectangle` or text is refused by that call.
- With a `SceneCamera` and a height, `draw_debug_label`, `DebugLabels::add` and `ui::tag` stand at the object; for a point behind the eye they draw nothing. `ui::explain_mode` and its helpers take a `SceneCamera` and look up the floor point under the pointer.
- The window asks for 24 bits of depth, and opens with 16, with a warning in the log, where a driver refuses that.
- 2.5D is built not turned (45° tilt): `angled_view` in `view/scene_camera.h` is the one constant for another turn or tilt.

Riding along: a line in the review checklist, proposed on SMB-M87/Kinetra#677, about compiling existing braced calls when a new type joins an overload set. The checklist is not in `.agents/budget.txt`.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`, `src/runtime/**` and `CMakeLists.txt`)

On 2651617, with the reviewer's findings fixed and `main` (bb34ae5) merged in:

- `cmake --build --preset dev`: no warnings. `ctest --preset dev-fast -j4`: 1989 of 1989 passed.
- `cmake --build --preset graphics`, `ctest --preset graphics -L graphics -j3`: 154 of 154, of which 41 in `kinetra_scene_drawing_tests` (20 of the author, 14 of the tester, 2 for the tester's findings, 5 for the reviewer's). Of those 5, 4 failed on the old code; the fifth guards that a really dented outline stays refused.
- `cmake --build --preset gles3`, `ctest --preset gles3 -L graphics -j3`: 154 of 154.
- `python3 -B -m unittest discover -s tools/tests` (721), `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` and `check_test_input.py`: OK.
- `clang-format --dry-run --Werror` on every changed `*.h` and `*.cpp`; a Clang syntax check with warnings as errors, in both dialects, of every changed `*.cpp` of those presets: clean.

Earlier, before `main` was first merged in, on the changes of that moment:

- `clang-format --dry-run --Werror` on the changed files: clean.
- A Clang syntax check with warnings as errors on the changed `*.cpp`, in both dialects: clean, after a fix in the new test, which was checked again in the desktop dialect only.
- Kinetra-Lab at f3c7efa, syntax check of its `*.cpp` files against these headers: no error that the old headers do not give. Those left come from this check's missing include folders and build definitions. With `debug_shapes.h`, `scene.h` and `solids.h` forced into every file, one more fails: see the review notes.
- A rendered picture of one scene in 2D, 2.5D at 0°, 20° and 45°, 3D, and 2.5D faded to half, looked at by the author: as intended.

CI on 7bea9f1, before the reviewer's round: every check green, with the Windows builds, Lab against this engine, and the tilted scene in the browser smoke test (headless Chromium).

Not run anywhere: the retry with 16 bits of depth and its warning, because no driver here refuses 24. Open for the user: how it looks, and the speed on a phone (step 5).

## Review notes

- **Look first at** `src/runtime/solid_renderer.cpp`: the order opaque, translucent depth, translucent color, and the state it sets back.
- **3D already draws** through the same path and is in most of the new tests, so it shows no garbage. Its own cases, such as a floor that passes behind the eye, stay in step 4.
- **Edges are hard** until step 5.
- **`std::ranges::all_of(points, finite)` in Demo's `showcase_scripts.cpp`** stops compiling once that file includes `math3.h`, because `finite` is then an overload set. Nothing includes it there today: it is a file without drawing.

### For the next worker

- A test of drawing goes in `tests/scene_drawing_tests.cpp`: `tilted_views` runs a case under every view at once.
- White on the darkest side has a value of about 107, so a threshold at 128 misses it when you look for drawn pixels.
- A scene can be opened again and again in one frame; each clears its own depth, within the rectangle of `draw_into`.
- Step 5 draws into a buffer of the scene's own: `BatchRenderer::begin_scene` and `end_scene` are the two places where it starts and ends.

Sessions: [manager](https://claude.ai/code/session_01PNJvEou2U7sMLfbebQ8kcF) · [tester](https://claude.ai/code/session_01PNJvEntKXQ6m8nKCwWUhgV) · [reviewer](https://claude.ai/code/session_01PNJvEpANhd4ABMzbYCLE3t) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 146.2k tokens written (≈ 225 pages) · 19.6M read · $15.39 at 2026-12 prices, 03:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEou2U7sMLfbebQ8kcF","role":"manager","step_model":"opus","model":"opus","written":146237,"read":19587447,"usd":15.39394204,"at":"2026-12-22T03:33:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
