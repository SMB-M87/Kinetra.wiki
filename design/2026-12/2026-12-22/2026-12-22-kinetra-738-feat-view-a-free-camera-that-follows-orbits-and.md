# feat(view): a free camera that follows, orbits and flies (#689, K5)

*Pull request [SMB-M87/Kinetra#738](https://github.com/SMB-M87/Kinetra/pull/738), merged 2026-12-22 from `ext/221-eye-camera`.*

## Problem

`SceneCamera` keeps its sight 10° or more below the horizon, so no view can follow a board, circle a rider like a drone, or fly. A camera at eye height also has to stay out of walls. This is step K5 of the plan in SMB-M87/Kinetra-Lab#1295.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Direction | A turn and a tilt, with the signs of `SceneView`: turn 0 looks along y, tilt 0 straight down, 90° level, 180° straight up. The horizon stays level | Both cameras read alike, and straight up and down stay defined |
| Numbers | The follow, orbit and fly settings have no usable default: zero is refused | The rules live here, the numbers in the application |
| Time | Each step is cut into pieces of at most 1/120 s (up to 2 s of frame; longer frames in 240 pieces), and each piece solves the easing exactly for a target that moves evenly | The same path at every frame rate, and one long frame does no harm |
| A moving board | The camera moves along with it on the floor plane; only height, turning and walls are eased | Easing the whole place would leave the camera `speed × time` behind: 3.75 m at 15 m/s and 0.25 s |
| Walls | The camera is a ball that is swept wherever it goes. When the straight way is closed it follows the corners the followed point went around | It never passes through a shape, and it cannot get stuck behind one |
| A cut | Only when no way is left: the followed point itself passed through a shape out of sight, or a shape was placed on the camera or in between. `advance` then returns `true`, also for fly when it had to jump out of a shape | A jump is always known to the application |
| Room | The camera aims for its full radius from every shape and never comes closer than half of it | With both the same, a gap just as wide as the ball would hold it. In a gap narrower than the radius there is no such room, and the camera goes above it |
| Direction close to the target | Within two radii of its target, or straight above or below it, a camera keeps the direction of its rule | The direction to a point that near says nothing, and would swing the view around |
| Files | Two header-only files in `view`; no existing engine header changes | SMB-M87/Kinetra#128 owns `scene_camera.h` and the drawing |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Equal to `SceneCamera` where both can look | Pixel, ray, scale and drawn place for 2 cameras, 4 turns, 3 tilts, 3 lenses | Full |
| A point goes to its pixel and back | 25 pixels at 3 distances, 5 tilts from straight down to straight up | Full |
| Follow has no jump at any frame rate | 40 s through a park at 24, 30, 60, 144 and 240 frames per second: no cut, and the camera's own speed stays bounded alike; on an empty floor the same end place | Full |
| Never inside a shape | The same runs, with orbit and fly too; a shape put on the camera; a followed point inside a shape | Full |
| Behind a wall | The board goes around a wall 12 m long; the camera comes after without a cut | Full |
| Take over from another camera, limits, invalid input | One case each | Full |

## What and why

Closes #689

- `eye_camera.h`: `EyeView` (place, turn, tilt, lens) and `EyeCamera`, which gives the matrix, a point's pixel, a pixel's ray, the depth and the scale; `looking_at` and `sight_direction`.
- `camera_rig.h`: `FollowCamera`, `OrbitCamera` and `FlyCamera`. Each takes a `SolidScene` and a time, and gives an `EyeView`.

A reader must learn: when to use `EyeCamera` and when `SceneCamera`, what the three rules do near a wall, and when a camera cuts.

## Verification

Risk level: Full (new public headers and `CMakeLists.txt`, Kinetra's verify table)

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target <the suites named here>` and `ctest --preset dev-fast -R '^kinetra_(eye_camera\|camera_rig\|solid_scene\|solid3\|quaternion\|scene_camera\|view_switch\|mesh\|motion):'`, with `main` merged in | 261 of 261 passed, the tester's 12 cases included |
| `clang++ -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on both new suites | Clean |
| `g++ -fsyntax-only -include kinetra/view/camera_rig.h` on every test but the browser one and on the runtime's sources, with `main` merged in | Only `normalized({})` in `navigation_tests.cpp` is ambiguous, as before this change. `failure_artifacts_tests.cpp` was not checked: its own header was not on the path |
| `python3 -B -m unittest discover -s tools/tests` | 721 run, 1 skipped, none failed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, clang-format 23.1.5 | Clean |

Not run here: the other suites, Windows and the web build, which CI covers.

Time, measured by the reviewer in a park of 26 shapes on a cloud machine: 7 µs on average for a frame of 1/60 s, 1.7 ms at worst for a frame of 2 s.

## Review notes

- **`main` is merged in**, with #696, #712 and the 3D drawing of #752. `CMakeLists.txt` and the impact table clashed in text only. `SceneCamera` kept its angles, its eye and its pixels, so the comparison with it holds unchanged.
- **Shared files, smallest change:** `CMakeLists.txt` gains two suites; the impact table names them in the view row, the core row and the two rows of solids.
- **Tester:** 4 findings, all fixed; its tests are unchanged.
- **Reviewer, first round:** 5 findings and a question, all fixed with a test that fails on the code before; the proposed check is in the review checklist, and `README.md` names the two headers.
- **Known limit:** a `FlyCamera` started in a gap barely wider than its radius and pushed against the roof keeps jumping back to the middle, each jump reported. It cannot fly into such a gap by itself.
- **No jump** means bounded speed: when a wall suddenly closes the view, the camera hurries along its way, at most the length left divided by `place_seconds`. In the park test that peaked at 31 m/s for follow and 50 m/s for orbit, alike at every frame rate.

### For the next worker

- **K6 takes** an `EyeCamera{view, viewport, range}`: `matrix()` (OpenGL clip space, z from -1 to 1; w is the depth in metres), `eye()`, `right()`, `up()`, `ahead()`, `ray(pixel)` for the sky behind a pixel, `screen(point)` and `range()` for the haze. `screen` gives nothing for a point nearer than `range.nearest`. Keep `range.nearest` well under half the camera's radius, or a wall beside it is cut open.
- **Follow (L3):** `FollowCamera camera{settings}`; `camera.cut(scene, followed)` at the start and after a reset; `camera.advance(scene, followed, seconds)` each frame; then `EyeCamera{camera.view(), viewport}`. `Followed` is the point, a heading of any length and the speed. The heading is held while its floor part is no longer than `hold_heading_below`: in m/s when you pass the velocity, a share when you pass the board's nose. Passing the velocity turns the camera around when the board rolls back; passing the nose does not.
- **The followed point:** take one at the rider's middle, not under the wheels, so that it keeps the camera's radius from the floor.
- **The lens** goes from `field_of_view` to `field_at_full_speed`; for calm mode give both the same value through `set`.
- **Orbit (L8):** `turn(turn, tilt)` in radians for a drag, `zoom(steps)` for wheel or pinch, `advance(scene, point, seconds)`.
- **Fly (L8):** `FlyInput` holds right, ahead and up from -1 to 1, and turn and tilt in radians for this frame.
- **From one camera to the next:** `start(scene, view, followed)` glides from another camera's `view()`, or cuts and returns `false` when a shape stands between or around that view. `FlyCamera::start(view)` takes any view; a tilt outside its limits stays until input turns it back.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFH5ZRq61ALuzWVTZ4) · [tester](https://claude.ai/code/session_01X7aQDDESVkvddkdpiduMSj) · [reviewer](https://claude.ai/code/session_01X7aQDByvrFqqzPm6c56n7X) · [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT)

Effort: 92.3k tokens written (≈ 142 pages) · 23.1M read · $8.64 at 2026-12 prices, 10:32 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFH5ZRq61ALuzWVTZ4","role":"worker","written":92314,"read":23130933,"usd":8.64,"model":"opus","at":"2026-12-22T10:32:45Z"} -->

https://claude.ai/code/session_01X7aQDFH5ZRq61ALuzWVTZ4

---
_Generated by [Claude Code](https://claude.ai/code)_
