# feat(runtime): a ring among the solids and a mark at the edge of the view

*Pull request [SMB-M87/Kinetra#832](https://github.com/SMB-M87/Kinetra/pull/832), merged 2026-12-22 from `feat/lab-478-ring-and-edge`.*

## Problem

Kinetra-Lab's Dotio shows with a ring how much time a gift has left, and will point with an arrow at the edge of the view to something outside it. `Solids` had no ring, so a ring today is two stacked discs, which hide the floor under it; and nothing in Kinetra gives the place of such an arrow. Neither holds a game rule, so both belong here.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Shape of the ring | `Solids::ring(center, radius, width, part, rise, color)`; `radius` is the middle of the band | As `Renderer::ellipse_outline` does |
| Part of the turn | `RingPart{start, share}`: `start` in radians, `share` from -1 to 1, negative runs clockwise, beyond that is a whole ring, 0 draws nothing. A width of 0 draws nothing either, in every view | A fraction of time left goes in as it is, a rounding above 1 included |
| Geometry | `ring_mesh` in `view/mesh.h`: one closed mesh whose corners stand at fixed steps of 1/64 turn from `start` | No seams, no doubled opacity, and a ring that shrinks does not wobble. It is pure, so its tests need no window |
| In 2D | Soft rims of one pixel, never thinner than a pixel; the two ends of a part are hard | As the 2D circle; the ends as those of a line |
| `draw_ring` in `effects.cpp` | Left as it is | Its lines overlap at the joints, so the new geometry would change the picture of a pulse ring |
| The mark | `edge_mark(viewport, inset, target)`, `edge_mark_toward(viewport, inset, direction)` and `edge_mark(eye, inset, point)` in `view/edge_mark.h` | The last one covers a point behind the 3D eye, where `SceneCamera::screen` returns nothing |
| Behind the eye | New `SceneCamera::screen_direction(point)`: the side of the view's middle a point lies on | It agrees with `screen` for a point in front, so a mark does not jump when its target passes the eye |
| What counts as inside | The inset rectangle, its edge included | The mark appears exactly where the target leaves the rectangle |
| Edge cases | No direction: no mark. A viewport smaller than its insets: the rectangle shrinks to the middle, as `ui::inset` does, and the mark stands there. Not finite, or a negative size: `std::invalid_argument` | As the neighbouring headers |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The ring is a closed solid of its part, in both directions, and shrinks without moving its other corners | `kinetra_mesh` | dev |
| Full, half, other and empty parts, translucent, flat and with a height, in 2D, 2.5D and 3D: each pixel covered once, the floor visible in the hole | `kinetra_scene_graphics` | graphics |
| 2D rims, thin and closed rings, refused values | `kinetra_scene_graphics`, `kinetra_mesh` | graphics, dev |
| The mark on every side, the edge cases, every view, behind the eye | `kinetra_edge_mark` (new) | dev |

## What and why

Part of SMB-M87/Kinetra-Lab#478 (step 0b of the plan in SMB-M87/Kinetra-Lab#1429; the mark is for SMB-M87/Kinetra-Lab#479).

- A ring with a width, whole or in part, among the solids.
- Where an arrow at the edge of the view points to something outside it.

## Verification

Risk level: Full (public headers and `src/runtime`, the verify skill's table). Base is a train, so this local run is the build evidence, on `fc2475b9`'s content.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target <view and runtime rows>`, `ctest --preset dev-fast -R <their regex>` | passed, 1354 tests, no warnings |
| `cmake --build --preset graphics --target kinetra_engine_runtime_tests kinetra_scene_drawing_tests`, `ctest --preset graphics -L graphics -R '^kinetra_(engine\|scene)_graphics:'` | passed, 358 tests (offscreen SDL, software Mesa) |
| Each rule taken out once (22 mutations) | Its test fails for 19. Two of the others showed redundant code, now removed; the third drew a second ring that the depth pass hides, so it broke no rule |
| `python3 -B -m unittest discover -s tools/tests` | passed, 799 tests, 1 skipped |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, clang-format | passed |
| clang-tidy on the changed lines | No finding in the sources; in two test files `bugprone-unchecked-optional-access` after a `REQUIRE`, which it does not understand |
| After the tester's finding, on `55403eba` with `integration/engine-next` at 67737d43 merged in | graphics build of every target without warnings; `^kinetra_(engine\|scene)_graphics:` 361 of 361, `^kinetra_(edge_mark\|mesh):` 39 of 39 passed; the other dev rows were not run again |
| Clang syntax check of the external consumer | passed; its full build is CI's |

## Review notes

### For the next worker

- `ring_mesh` and `RingPart` are in `kinetra/view/mesh.h`; `solids.h` only declares `RingPart`, so a caller includes both.
- For time left that runs clockwise from the top: `{.start = pi / 2, .share = -left}`.
- `SolidPicker` has no ring; pick with `circle`.
- `edge_mark` works in screen pixels with y down; its `direction` too.

Sessions: [manager](https://claude.ai/code/session_01PNJvEoRRZ71vBtbt33DLc1) (step built by a subagent) · [tester](https://claude.ai/code/session_01PNJvEpmMNtuTWt5iv7rUrM) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
