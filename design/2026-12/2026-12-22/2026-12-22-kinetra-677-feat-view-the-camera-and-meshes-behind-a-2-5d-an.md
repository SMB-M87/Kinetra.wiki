# feat(view): the camera and meshes behind a 2.5D and 3D view

*Pull request [SMB-M87/Kinetra#677](https://github.com/SMB-M87/Kinetra/pull/677), merged 2026-12-22 from `feat/128-scene-camera`.*

## Problem

Drawing the 2D world at an angle or in perspective, and picking in it, needs one value that both read. This is step 1 of the plan in SMB-M87/Kinetra#673: that value, the 3D math under it and the shapes the solids will use, without a window.

## Decisions

The plan's decisions hold. These are the choices this step added:

| Decision | Choice | Why |
| --- | --- | --- |
| A point behind the eye | `screen` returns no value, `pixels_per_unit` returns 0 and `screen_bounds` cuts the solid at the nearest drawn distance, or returns no value when all of it is behind | In 3D such a point has no pixel. A made-up one would put a label or a touch area in the middle of the window |
| Angles past the limits | Limited, not refused: tilt plus half the field of view to 80°, the field of view to 1° to 120°. Not finite is refused | A control that turns or tilts the view then needs no limits of its own |
| A flat view | Ignores tilt and turn, and forwards to `Camera2D` | The same floats as today, not nearly the same |
| Pixels above the window in 3D | `ground` answers up to a sight line of 85° and stays there | A drag can leave the window, and must not flip to a point behind the eye |
| Depth range | 16 window heights toward the eye and beyond the farthest visible floor; in 3D never nearer than a tenth of the eye's distance | A solid taller than the window at a close zoom stays whole, and 16 bits of depth still give steps of about half a pixel in 2.5D |
| Which solid is nearest | `depth(point)`: 0 at the point you look at, larger is farther, in every view | Labs sort overlapping touch areas with it |
| Outline of a prism | Strictly convex, either winding; anything else is refused | The mesh is always closed, and labs that flip y need not turn their points around |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| 2D stays exactly as it is | `a flat view places and picks exactly like Camera2D`: equal floats for three cameras | Full |
| Picking agrees with drawing | Pixel to floor to pixel, and `matrix()` against `screen()`, over a grid of pixels for five tilts and five turns in both projections | Full |
| A turned orthographic view is right | Known floor points, pixels and screen boxes at a turn of 20° and 45°, computed apart from the class | Full |
| Meshes can be drawn with hidden faces left out | Every edge is shared by two triangles in opposite directions, every face points outward, every normal has length 1 | Full |

## What and why

Part of #128

- `simulation/math3.h`: `Vec3`, `Vec4`, `Mat4` (column-major, as OpenGL reads it) and `Ray3`.
- `view/scene_camera.h`: `SceneView` (mode, tilt, turn, field of view, in radians), and `SceneCamera`, made from a `Camera2D` and a `SceneView`, with `matrix`, `screen`, `ground`, `ray`, `depth` and `pixels_per_unit`; `screen_bounds` for a box with a base and a height. `angled_view` and `perspective_view` hold the angles the plan chose, so a turned 2.5D view is one constant to change.
- `view/mesh.h`: `box_mesh`, `cylinder_mesh` and `prism_mesh`, from floor height 0 to 1, to be scaled per solid.

Nothing draws with them yet: that is step 2. A lab can already pick through a `SceneCamera` in its flat view without a visible change.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

- `cmake --build --preset dev`: built, no warnings.
- `ctest --preset dev-fast -j4`: 1882 of 1882 passed, of which 22 new.
- `clang-format --dry-run --Werror` on the changed files, and a Clang syntax check with warnings as errors on `mesh_tests.cpp`, `scene_camera_tests.cpp` and the consumer: clean.
- `cmake -S tests/consumer -B <folder> -G Ninja -DKINETRA_SOURCE="$PWD"`, built and run without graphics: exit code 0.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`: clean. `python3 -B -m unittest discover -s tools/tests`: 721 tests, OK.
- Tester: 19 more tests, all pass, one small finding, fixed in 454f99b; after it `ctest --preset dev-fast -R '^kinetra_(mesh|scene_camera):'`: 41 of 41.
- Review: one blocking point, two braced values became ambiguous between `Vec2` and `Vec3`, fixed in cb91ab3 with a test that does not compile without the fix; after it 42 of 42 pass, and Evo's `application.cpp` and `presentation.cpp` pass a syntax check with `scene_camera.h` included.
- CI on cb91ab3 (the head), 454f99b and 32c01e8: every check green, with the Windows builds, the web build and Lab against this engine.

## Review notes

- **Look first at** the private part of `SceneCamera`: one set of formulas serves both projections, with an inverse eye distance of 0 for the orthographic one.
- **Not checked here:** that a graphics card draws what `matrix()` says. The tests multiply it out; step 2 compares with drawn pixels.
- **A tall solid beside the eye** in 3D is cut at a tenth of the eye's distance, as the plan's step 4 expects.

### For the next worker

- Scale a mesh by `{half_extents.x, half_extents.y, height}` and move it to `base`. Divide its normal by the same scale and normalize it.
- Triangles run counterclockwise seen from outside. The matrix does not mirror, so OpenGL's default front face is right.
- `screen` returns an optional: a label in 3D skips its text when there is no value.
- A new header under `view/` that includes `math3.h` also puts its suite in the row of `math.h` in the impact table.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkgJuk37oFKXWrzVPy) · [tester](https://claude.ai/code/session_01PNJvEnJrt6xRE45xQrY3NY) · [reviewer](https://claude.ai/code/session_01PNJvEq1SxYHTdSb7uDKjWA) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 92.5k tokens written (≈ 142 pages) · 16.4M read · $9.00 at 2026-12 prices, 01:34 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkgJuk37oFKXWrzVPy","role":"manager","written":92487,"read":16370764,"usd":9.0,"model":"opus","at":"2026-12-22T01:34:55Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
