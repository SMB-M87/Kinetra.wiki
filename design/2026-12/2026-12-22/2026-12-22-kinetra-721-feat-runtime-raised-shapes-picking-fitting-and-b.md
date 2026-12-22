# feat(runtime): raised shapes, picking, fitting and bodies as solids for the labs

*Pull request [SMB-M87/Kinetra#721](https://github.com/SMB-M87/Kinetra/pull/721), merged 2026-12-22 from `feat/128-lab-needs`.*

## Problem

A lab that draws its world as solids still misses seven things, and would need its own 3D math for each: arrows and rings on top of a body, the solid under the pointer, a card for a solid, the part of the floor that is in the window, the zoom at which a factory fits, the point a pointer aims at above the floor, and a body or a wall drawn as a solid. This is step 4b of the plan in SMB-M87/Kinetra#673, asked for by SMB-M87/Kinetra-Lab#481.

## Decisions

The plan's decisions hold. These are the choices this step added:

| Decision | Choice | Why |
| --- | --- | --- |
| Hiding of raised shapes | `runtime.raised(height)` lies over every solid drawn before it, as flat shapes do now; `runtime.raised(height, BehindSolids::hidden)` lets the solids in front hide it | Aids for debugging want the first, marks that belong to a body the second. `raised(0, BehindSolids::hidden)` hides a floor route behind a tower |
| No speckles on a top | A hidden shape is compared a little nearer to the eye. In 2.5D that is half of `distinct_height_in_view_heights`, the same all over the window. In 3D the step goes with the distance to the eye: at the height of the floor it is worth exactly half of that difference in height, at every pixel, tilt and field of view | A shape on a top wins, one lower by that difference loses. A step constant in window depth grows with the square of the distance, so it was too large far away in a wide lens and too small on tall tops. `glPolygonOffset` depends on the slope of each triangle and goes wrong on thin ones |
| Tops for which that holds in 3D | From the floor up to 90% of the eye's height, and below the floor with a margin that shrinks to nothing at one eye height below it | Above the floor the lower shape loses by more than half the difference |
| Cost | The height is part of each vertex, not a setting of the draw call | 666 marks at 666 heights are one draw call. Only another way of hiding, or a solid in between, starts a new one |
| Hidden by what | Only by solids drawn earlier in the same scene | Call order stays the rule. A raised shape itself never hides anything |
| Picking | `SolidPicker` takes the same calls as `Solids`, without a color; `nearest(eye, pixel)` returns the index in the order of adding | A lab adds its solids next to where it draws them and reads its own list back by index. No window or runtime |
| Exact on what | On the round cylinder, not on its 32 drawn sides; on every triangle of a free mesh | The two differ by at most 0.5% of the radius |
| A solid that shows no side | Is not picked or explained: a wall or line without thickness seen edge-on or from straight above, and a line without thickness and height | It draws no pixel, so what is behind it is what the user sees |
| Equal distance | The one added last | It is the one drawn last. In 2D that is the whole rule, as drawing in 2D has no depth |
| Cards | The nearest shape in the world first; a card of the interface keeps its place in the order of adding. A shape without a height lies on the floor | Existing calls keep their answer in 2D, and in every view while no shape has a height |
| A height that cannot be | `explain_world` and `ExplainRegistry::add_world` refuse one that is negative or not finite | As `Solids` and `SolidPicker` |
| The floor in view | `floor_in_view(eye)` is the box around what the window shows; `floor_in_view(eye, tallest)` also holds the feet of solids of that height whose top is still in the window | A lab that culls with the first would let a tower vanish at the bottom edge |
| Fitting | `fitted(eye, box, height, area)` returns a camera: as large as fits, centered in the area | The zoom follows from a formula in each projection. The minimap and the 2D fit now share `fitting_zoom` |
| A fit that would cut a top | The camera stays far enough to show all of it, so the box is then smaller than its area | Only a tower seen from almost straight above, or a very wide lens |
| An area without room | The part inside the window, at least one pixel | A lab subtracts its panels from the window; a tiny window must not end the program |
| A plane at or above the eye | `eye.ground(pixel, height)` gives the nearest point the pixel shows | Such a plane has no point under the pixel. The answer follows on without a jump as the height grows |
| A line without length | Draws nothing | As `Renderer::line` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A raised shape stands where `screen` puts its height | Drawn middle against `eye.screen`, in every view, turned too, below the floor too | Full |
| Both ways of hiding | A tower before a marked block, in every view | Full |
| No speckles | Every pixel of a mark on a box, a cylinder, a prism and a mesh, from 4 to 62 pixels per unit, tilts from 0° to 80°, up to 1,000 view heights from the origin, in 3D with tops up to 80% of the eye's height and in a lens of 80°; and the lower mark never shows, all over the window, for tops from below the floor to 80% of the eye's height, up to the limits of tilt and field of view | Full |
| One draw call per run | The calls to `glDrawArrays` are counted | Full |
| 2D stays as it is | Pixels of a raised shape, a line and a body against today's calls; the floor in view and the fit against today's formulas | Full |
| Text and the interface stay refused at a height | Every call of the existing case again inside `raised` | Full |
| Picking agrees with the drawn pixel | A grid over the window for seven solids of every kind, in 2D and nine tilted views | Full |
| Picking what draws nothing | Walls seen edge-on, turned too, and lines without height: nothing drawn, picked or explained | Full |
| Picking at the edges | A solid cut by the eye, a wall without thickness, 90,000 units from the origin, outside the window | Targeted |
| The floor in view | Holds the floor point of every pixel and is no larger; holds the foot of everything whose top shows | Targeted |
| Fitting | Inside the area, on two opposite sides, equal margins: 100 tilted views and 2D, three areas, four boxes | Targeted |
| The point at a height | Comes back at its pixel; at or above the eye the nearest point shown | Targeted |

## What and why

Part of #128

What a reader must learn:

- `runtime/engine.h` and `scene.h`: `raised` returns a scope inside a scene. One inside another holds until it ends, then the outer height is back.
- `view/solid_picker.h`: `SolidPicker`. `shape(convex_shape(body), rise)` adds any body. A finger's wider aim stays with `screen_bounds` and `touch_hit`.
- `view/scene_camera.h`: `floor_in_view`, `fitted` and the height of `ground`. After a switch of view, call `fitted` again.
- `runtime/ui/frame.h` and `explain_mode.h`: `explain_world` and `explain` with a `SolidHeight`. The pointer still goes through `explain_mode(..., eye, ...)`.
- `runtime/body_view.h`: `draw_body` with a `SolidHeight`; `runtime/solids.h`: `Solids::line`.
- `SolidHeight` moved to `view/solid_height.h`, without 3D math, so `explain.h` and `body_view.h` do not bring `math3.h` into every lab.

What each lab calls (read at f3c7efa):

| Lab | Now | Then |
| --- | --- | --- |
| i4sim | `view_control.cpp` computes its zoom; arrows and rings per mover; `target_screen_box` | `fitted(eye, floor, tallest, inset(...))`; `raised(top)` around the loops; `SolidPicker` |
| Evo | `fit_zoom` and `overview_position`; `camera_view` | `fitted` with an area above the footer; `floor_in_view(eye)` |
| Dotio | State marks per enemy; `for_each_wall` and the minimap's frame from two corners; aim at `screen_to_world(mouse)` | `raised(top)` per mark, still one draw call; `floor_in_view(eye, wall_height)`; `eye.ground(mouse, top)` |
| Demo | `view_` from half the window; `draw_body` and `ui::explain` per body | `floor_in_view(eye, tallest)`; both with a `SolidHeight` |

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `src/runtime/**`)

On ffddde6, after the review, with `integration/128-views` at 21d3fb4 (SMB-M87/Kinetra#717 and SMB-M87/Kinetra#718) and `main` at 7489836 merged in, unless a line says otherwise:

- `cmake --build --preset graphics` and `ctest --preset graphics -L graphics -j2`: 198 of 198 passed.
- `cmake --build --preset gles3` and `ctest --preset gles3 -L graphics -j2`: 198 of 198 passed.
- `cmake --build --preset dev` without a warning and `ctest --preset dev-fast -j2`: 2134 of 2134 passed.
- `python3 -B -m unittest discover -s tools/tests` (721), `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py`, `check_test_input.py` and `make_cards.py --check`: OK.
- `clang-format --dry-run --Werror` on the `*.h` and `*.cpp` that differ from `main`: clean. A Clang syntax check with warnings as errors, in both dialects, of the `*.cpp` files changed after the review and of `solids.cpp`, `explain_mode.cpp` and `solid_picker_tests.cpp`: clean. The other changed `*.cpp` had it on 0253bfe or f4965e7.
- The external consumer (`tests/consumer`, with graphics) builds and runs.
- The new cases on the sources of 913e54e: 6 wrong checks for the lower mark, 36 for marks on tall tops, and the walls, lines and heights of the review fail too.
- A simulation of the step on the CPU, outside the repository: 32-bit matrix and world coordinates, corners rounded to 1/256 pixel, 24 bits of depth. Without rounding, over fields of view from 0.05° to 120°, tilts up to the limit and tops from the floor to 90% of the eye's height, the lower mark stays at least half the difference behind (154 steps of the depth buffer or more), and a mark on the top wins by at least 154. With rounding, near the origin, no sample was wrong in the seven views tried. The numbers far from the origin are under *Known limit*.
- The browser smoke test now draws two raised marks: one on top of a block, one on the floor behind it. Its `session` run passes on ffddde6 as a program of this machine, on the `gles3` libraries with a stand-in for `emscripten.h`; with the hiding of the floor mark taken out it fails, as it should (seen on f4965e7). In a browser it runs in CI's `web` job.
- One fault put in by hand, before the merges: without the half difference nearer to the eye, the two cases about tops fail with 219 wrong checks.
- A loop of random views, outside the repository and before the merges: 4,000 tilted views in which the edge of the window never leaves `floor_in_view`, and 20,000 fits in 2D, 2.5D and 3D that all lie inside their area.
- Kinetra-Lab at f3c7efa, syntax check of its 322 `*.cpp` files with `debug_shapes.h`, `scene.h`, `solids.h`, `body_view.h`, `mesh.h` and `solid_picker.h` forced into every file, before the merges: only `showcase_scripts.cpp` of Demo fails on a header of ours, the case known from SMB-M87/Kinetra#700, and it compiles as it is, without the forced headers. The other errors come from build definitions and generated headers this check does not have.
- A rendered picture of raised rings, arrows and a route among towers, in a turned 2.5D and in 3D, shown and hidden, looked at by the author: as intended, no speckles, and the pick named the right block.

Not run here: a browser (CI's `web` job) and Windows.

## Review notes

- **Look first at** `fitted` in `include/kinetra/view/scene_camera.h` and `detail::Sight` in `include/kinetra/view/solid_picker.h`: all the new math is there.
- **Base:** `integration/128-views`, which holds SMB-M87/Kinetra#717 and SMB-M87/Kinetra#718 since 21d3fb4. Both are merged in here, and `main` at 7489836 after them.
- **The narrowest field of view** is 0.05° since SMB-M87/Kinetra#717, no longer 1°. The tests of picking, fitting, the floor in view, the point at a height and marks on a top now include it. Only a test had to change: the one for `ray` samples a point near the eye, which such a view cuts away, so it now stays inside `drawn_range`.
- `SceneCamera::ray` now computes its direction without the camera's place, which keeps it exact far from the origin. Its values stay within the existing tests.
- **Two functions named `draw_body`:** every call compiles as before, but the address of `draw_body` now needs its type written out, because there are two. Nothing in Kinetra-Lab takes that address; only the external consumer did, and it now names the signature. It also takes `raised` and `Solids::line`, and includes `solid_picker.h`.
- **Known limit:** far from the origin, 32-bit world coordinates are too coarse in 3D and a mark on a top can speckle. In the simulation, in `perspective_view`, that starts at about 1,000 view heights from the origin for tops up to 80% of the eye's height (0.01% of the samples or less) and at 90% too, where 0.5% is lost; up to 700 view heights none is lost at any of these heights. At 2,000 it is about 1%, and 7% at 90%. `angled_view` keeps its own, wider limit. Solids share the cause since SMB-M87/Kinetra#700. Drawing relative to the camera would lift it for both: SMB-M87/Kinetra#737.

### For the next worker

- `solids_->drawn_in_scene()` says whether the depth buffer belongs to this scene; without solids a hidden shape is drawn without a depth test.
- Flat shapes in a scene have a buffer of their own now (`flush_scene_shapes`), so the 2D path uploads the same bytes as before.
- A test counts draw calls by swapping `glad_glDrawArrays` (`CountedDraws` in `tests/scene_drawing_tests.cpp`).
- `narrowest_view` in `tests/scene_drawing_tests.cpp` is the view at `minimum_field_of_view`. In the test of overlapping solids no other test fails when it is left out, so keep it by eye in a merge.
- No local block builds the external consumer, and a new overload of a public function can break it: `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build <dir>`, about a minute with ccache.
- A suite that uses `convex_shape`, `regular_polygon` or `bounds(Body)` links `Kinetra::Simulation` next to `Kinetra::Runtime`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnuGaQSgVixypmvNTH) · [tester](https://claude.ai/code/session_01PNJvEpPPHmKgupfyePQTqK) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
