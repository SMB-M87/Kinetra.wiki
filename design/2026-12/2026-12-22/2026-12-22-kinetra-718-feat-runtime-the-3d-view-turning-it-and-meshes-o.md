# feat(runtime): the 3D view, turning it, and meshes of a lab's own

*Pull request [SMB-M87/Kinetra#718](https://github.com/SMB-M87/Kinetra/pull/718), merged 2026-12-22 from `feat/128-perspective`.*

## Problem

3D already draws through the path of 2.5D (SMB-M87/Kinetra#700), but nothing showed that it holds where perspective is hard: a floor that passes behind the eye, a tower beside it, a turned view. A lab also had no way to turn the view within its limits, and no way to draw a shape other than a block, a cylinder or a prism. This is step 4 of the plan in SMB-M87/Kinetra#673.

## Decisions

The plan's decisions hold. These are the choices this step added:

| Decision | Choice | Why |
| --- | --- | --- |
| Turning the view | `turned(view, turn, tilt)` adds two angles in radians and returns a view within the limits. In 2D it returns the 2D view | A drag past a limit stores nothing up: dragging back works at once. No control is bound, as the plan says |
| A mesh of a lab's own | A lab makes a `SolidMesh` once, shares it by pointer and draws it with `solids().mesh(mesh, place, scale, angle, color)` | As `Renderer::image` does with a picture. Every check runs in the constructor, none per frame |
| What a solid mesh is | Triangles that run counterclockwise seen from the side their normals point to; a closed surface that is not inside out; at most 65,535 vertices. A triangle that is flat within the rounding of its positions is not compared with its normals | The back faces are not drawn, so a hole or a turned triangle shows as a gap from some directions only. A lab finds it where it makes the mesh, not when someone turns the view. The last 16-bit index means "start again" in WebGL 2. A turn gives a flat triangle a tiny area with a random side; it is too thin to see, and the closed check still covers it |
| Length of a normal | Any finite length above 0, down to the smallest and up to the largest `float`; the constructor makes it 1 | A lab may pass the cross product of two edges |
| Size of a mesh | Its own coordinates times `scale`; the built-in meshes fill x and y from -1 to 1 and z from 0 to 1 | A lab may model in its own units and pass a scale of 1. The light follows an uneven scale |
| `sphere_mesh` | Fills that same box, so a ball of radius r has scale {r, r, 2r} | One convention for every built-in mesh |
| A mesh in 2D | Its triangles that face up, as flat shapes in one color | For a closed mesh they cover exactly its outline from above. Where a mesh hangs over itself, such as a mushroom, a translucent color blends twice there in 2D. The cost is accepted for now (see *The limit of a mesh in 2D*) |
| Which mesh a pointer means | Its owner and its address together, so several meshes in one struct are each drawn as themselves. A pointer without an owner is refused with `std::invalid_argument`, in 2D too | The engine cannot see when a mesh without an owner is gone, and its address may then hold another. A mesh does not change while its owner lives, because the card keeps the first shape: a `SolidMesh` can be copied, not assigned |
| A mesh pressed flat | With a height of 0 it is a plate in the lab's own color up to its edge. With a width of 0 on either axis it has the light of a very thin one | The same rule as for a block without height; the light of a side has no meaning on a plate |
| When the card frees a mesh | At the next scene after the lab let go of it, in 2D too | A lab may drop a mesh right after the call. Looking for them costs a 2D scene 2 ns with one mesh and 0.8 µs with 1,000, and changes no pixel |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A floor that passes behind the eye has no gaps or flipped triangles | Every pixel of the window has the color of its own side of the floor, as a flat shape and as a solid plate, up to 5,000 units away | Full |
| Picking agrees with the drawn pixel | A grid over the window: the tile at `ground(pixel)` is the tile drawn, and `ray(pixel)` meets a block exactly where the block is drawn | Full |
| A tall block at the eye is cut, not smeared | The same grid with a tower beside the eye and one under it: drawn only where the first point the ray meets has a pixel | Full |
| Near blocks are larger | The drawn widths of two equal blocks follow `pixels_per_unit` at their places | Full |
| Depth holds at the farthest and nearest zoom | From 0.001 to 2,000 pixels per unit, up to the corners: the highest top shows from `distinct_height_in_view_heights`, and a near block hides the foot of a far one in either order | Full |
| Turned 3D works as 3D does | The cases above run at four turns and tilts, 10° and 57.5° included; the cases of step 2 now also run under a turned perspective view | Full |
| Turning stays within the limits | `turned` at the limits, after a long drag, in 2D and with values that are not finite | Targeted |
| A free mesh takes the path of the built-in ones | A box and a cylinder as a mesh give the picture of `box` and `circle`; a stretched and turned ramp has the light of the same ramp made at that size | Full |
| Meshes that share an owner are drawn as themselves; one without an owner is refused | Two meshes of one struct give the picture of two meshes of their own; the refusal in 2D, 2.5D and 3D | Full |
| A mesh pressed flat has no garbage | Height 0: every pixel of the plate has the lab's color. Width 0 on each axis: the picture of a width of 0.00001 | Full |
| A mesh the lab let go of leaves the card in 2D too | The number of vertex arrays after a 2D scene, and its pixels | Full |
| A bad mesh is refused where it is made | One case per mistake: indices, values, normals, winding, inside out, a hole, too many vertices | Targeted |
| A flat triangle may close a mesh wherever it stands, and a reversed one is still refused | A block closed by a flat triangle at 360 angles, tilted too, in three sizes and up to 3,600 units from the origin; a reversed triangle, wrong normals and a small part inside out at many angles | Targeted |
| A free mesh in 3D draws in a browser | `tests/web_smoke.cpp`: a ball in `perspective_view`, with the pixel of its top, of a solid it hides and of the floor beside it | CI's `web` job |

## What and why

Part of #128

What a reader must learn:

- `turned(perspective_view, turn, tilt)` in `view/scene_camera.h` is how a lab turns its view; the result is a plain `SceneView`.
- `view/mesh.h`: `sphere_mesh()`, and `SolidMesh`, which checks a `Mesh` when it is made and throws `std::invalid_argument` with the reason. Points that belong together must have exactly equal coordinates, or the surface is not closed.
- `runtime/solids.h`: `solids().mesh(...)` takes a `std::shared_ptr<const SolidMesh>`. Make it once and keep it; a new one per frame is checked and uploaded every frame.
- A mesh that lives in a struct is passed as `std::shared_ptr<const SolidMesh>{owner, &owner->mesh}`. A pointer without an owner throws.
- A flat triangle is the way to close an edge with a corner halfway. It may be turned and moved with the mesh.
- **The limit of a mesh in 2D:** every triangle that faces up is tested, turned and sent again for each mesh in each frame. The reviewer measured 24 ms per frame for 2,000 balls of `sphere_mesh()` (2.9 million vertices, 69 MB) and 3.6 ms for 2,000 cylinder meshes, in a copy of the loop. In the tilted views the same ball is 48 bytes. No lab draws meshes in 2D yet, so this is accepted for now. A lab with many balls draws them in 2D with `circle`. Step 5 measures it.
- The rules for overlapping, faded and translucent solids hold for meshes too.

Riding along: the line in the review checklist proposed on SMB-M87/Kinetra#700, about testing an exact geometric check of every frame on a turned shape far from the origin. The checklist is not in `.agents/budget.txt`.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `src/runtime/**`)

On 0efa981, which has `integration/128-views` at 2ac1043 (with SMB-M87/Kinetra#717 and `main` at 65010ff) merged in, unless a line says otherwise:

- `cmake --build --preset graphics -j2` and `ctest --preset graphics -L graphics -j2`: 182 of 182 passed.
- `cmake --build --preset gles3 -j2` and `ctest --preset gles3 -L graphics -j2`: 182 of 182 passed.
- `cmake --build --preset dev -j2` and `ctest --preset dev-fast -j2`: 2102 of 2102 passed, without a warning in the build.
- `python3 -B -m unittest discover -s tools/tests` (721), `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` and `check_test_input.py`: OK.
- `clang-format --dry-run --Werror` on the changed `*.h` and `*.cpp`, and a Clang syntax check with warnings as errors of the changed `*.cpp`, in both dialects: clean.
- `tests/consumer`, configured with `-DCONSUMER_GRAPHICS=ON` and built: OK.
- `kinetra_web_smoke` built with a local Emscripten and run in a local Chrome with WebGL 2: the pixels of both scenes are right in both modes. The script itself calls the `session` run failed, because this Chrome reports a 404 as an error; CI's `web` job is the proof.
- On d5078e5, three faults put in by hand, each caught by the smoke test: no mesh, the 2.5D view instead of 3D, and no depth test.
- The flat triangle: the new test failed on the code before the fix (441 to 487 of 720 placed meshes accepted, now all). Without the comparison with the normals, the tests of a reversed triangle and of a small part inside out fail.
- `SolidRenderer::flush()` with nothing queued, 108,000 calls, -O2 with stubbed OpenGL: 0.12 ms with 0, 100 and 1,000 meshes on the card. Before: 0.26, 7.1 and 88 ms.
- On 2247edb: the new graphics tests for the tester's findings failed on the code before the fixes: the refusal, the plate, the width of 0 and the freeing in 2D.
- On 2247edb: cost of freeing in a 2D scene, with a throwaway test in the `graphics` build: 11 ns for a scene without meshes, 13 ns with one, 59 ns with 100, 785 ns with 1,000.
- On 6bd4aec: five faults put in by hand, each caught by a graphics test: no culling, normals that ignore the scale, buffers never freed, downward triangles drawn in 2D, and a cut much nearer to the eye. The normals were caught only after the test got a stronger stretch.
- Kinetra-Lab at f3c7efa, syntax check of its `*.cpp` files with `debug_shapes.h`, `scene.h`, `solids.h` and `mesh.h` forced into every file, on 2c26437: only `showcase_scripts.cpp` of Demo fails on a header of ours, the case known from SMB-M87/Kinetra#700, and nothing includes `math3.h` there today. The other errors come from build definitions and generated headers this check does not have.
- On 6bd4aec: a rendered picture of one scene in 3D, turned by 35° and -120°, tilted less, faded to half, and in 2D, looked at by the author: as intended.

Not run here: Windows.

## Review notes

- **Look first at** `SolidMesh` in `include/kinetra/view/mesh.h`: is what it refuses right for a lab?
- **No clash with SMB-M87/Kinetra#696 and SMB-M87/Kinetra#712:** they add `Solid`, `SolidShape`, `SolidScene` and `SolidHandle` in `simulation/`; this adds only `SolidMesh` in `view/`. No file is new here.
- **One test of the tester changed** to the contract it offered: *meshes that the lab keeps alive itself are drawn as the shapes they are* is now *a mesh that only the lab keeps alive is refused in every view*. Its other tests are as they were.
- **What "flat within rounding" means:** the area is no more than a shift of each corner by 4 float steps of its distance to the origin can cause. At 100 units that is a triangle about 0.0001 units high. In 48 million random flat triangles, turned one to four times and moved, the most was 3.9 steps. It came where a move of about the mesh's own size brings the triangle back near the origin.
- `SolidMesh` weighs the volume of the whole mesh, so a small part that is inside out next to a larger right one passes as a hollow.
- The base is `integration/128-views`, where steps 3, 4 and 5 meet.

### For the next worker

- `perspective_views` in `tests/scene_drawing_tests.cpp` holds the hard cases of 3D: use it next to `tilted_views`.
- `SolidRenderer::each_shape` visits the built-in and the free meshes; a new pass goes through it.
- At 80° from straight down a disc of 0.02 view heights is less than a pixel high: take 0.1 when a test looks for one at the top of the window.

Sessions: [manager](https://claude.ai/code/session_01PNJvEou2U7sMLfbebQ8kcF) · [tester](https://claude.ai/code/session_01PNJvEpWfLtahgD4jxvzsJb) · [reviewer](https://claude.ai/code/session_01PNJvEmjt1JapzrPXdWFhXP) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 282.6k tokens written (≈ 435 pages), this post +31.9k · 38.2M read · $29.03 at 2026-12 prices, 05:02 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEou2U7sMLfbebQ8kcF","role":"manager","step_model":"opus","model":"opus","written":282631,"read":38172975,"usd":29.0320261,"at":"2026-12-22T05:02:00Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
