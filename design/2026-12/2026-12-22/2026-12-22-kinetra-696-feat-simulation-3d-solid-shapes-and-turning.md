# feat(simulation): 3D solid shapes and turning

*Pull request [SMB-M87/Kinetra#696](https://github.com/SMB-M87/Kinetra/pull/696), merged 2026-12-22 from `ext/221-solid-shapes`.*

## Problem

The simulation computes in 2D only. A board on ramps, in a bowl and on rails needs 3D shapes that say how far away, and in which direction, their surface is, without a guess at which edges are really smooth curves. This is step K1 of the plan in SMB-M87/Kinetra-Lab#1295.

## Decisions

The plan settled exact shapes, the five kinds and their place in `Kinetra::Simulation`. These are this step's own choices.

| Decision | Choice | Why |
| --- | --- | --- |
| Where a shape stands | Each shape is described in its own frame; a `Solid` is a shape with a `Pose` (position and rotation) | One place turns points and directions, so the shape code stays simple |
| Invalid sizes | The constructors refuse them with `std::invalid_argument`; shapes cannot change afterwards | A query never has to check a size |
| What a query says of the surface | `face`, `smooth` or `edge`, not a yes or no | A flat face and a real edge both take speed away on impact, but only an edge has a direction that depends on where you are |
| `Block` | Finds its own faces from four to eight corners, and refuses corners that are not all corners of a convex solid | The caller lists corners, never faces, so a face cannot be missing or inside out |
| `Curve`'s height and arc | Height is that of the top above the base, arc is the angle the hollow climbs; what the arc does not climb is an upright foot | The plan names both; without a foot, `arc_to_height` gives the arc |
| `Tube`'s ends | Round | Straight and bent tubes that meet share a ball there, so the joint has no gap |
| A bent tube's ends that run into each other | Refused, unless they close the ring | Its middle line alone cannot tell the surface inside the overlap; two tubes can make the shape |
| `Field` | A closed solid: triangles on top, upright sides and a flat bottom; smooth on top | A point below the grass has a depth and a way out |
| A `Field`'s grid | Two lists of increasing line positions, not one spacing | The park's grass has lines from 0.18 m to 32 m apart; one spacing would need tens of thousands of cells |
| The edge to slide on | The middle line plus a radius, not the top of the tube | It holds for level, sloped and upright bends alike; a block's edge is the same with radius 0 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Distance and direction are right, on long thin cells of 0.18 by 32 m too | `kinetra_solid3`: 400 random points per shape against a dense sampling of its surface written apart from the code; the direction has length 1 and leads to the surface; the sign against an inside test | Full |
| No gap between bowl and deck | All four corners, each degree, 20 distances from the rim | Full |
| Smooth or edge | Along the bowl and the curve, on the field, at rims and borders | Full |
| Edges to slide on | Block, rail and closed ring, by number and by place along it | Full |
| Invalid sizes are refused | One case for each limit | Full |
| Turning, blending, reach | `kinetra_quaternion`: opposite directions, the shorter way, bone lengths, targets too far and too close | Full |

## What and why

Part of #221.

- `quaternion.h`: turning in 3D (`rotation_about`, `rotation_between`, `rotated`, `slerp`, `advanced`), a `Pose` with its matrix, and `two_joint_reach` for an arm or a leg.
- `solid3.h`: `Block`, `Basin`, `Curve`, `Tube` and `Field`; `nearest_surface` gives the signed distance (negative inside), the direction out of the solid and the kind of surface; `nearest_slide_edge` and its companions give the edges to slide on.
- `fingerprint.h`: a fingerprint takes a `Vec3`.

A reader must learn: the five shapes and their frames, what the three kinds of surface mean for speed, and how an edge is named. Kinetra is no longer only a 2D engine: `README.md` says so here, and the sentence "Kinetra is a 2D engine" in the agent guide (`way-of-working/Work-agent-guide.md` on the `wiki` branch) changes with it.

## Verification

Risk level: Full (public headers and `CMakeLists.txt`, Kinetra's verify table)

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev-fast -j4` on the code of 3324606b | 2023 of 2023 passed |
| `kinetra_solid3_tests` and `kinetra_quaternion_tests` with address and undefined-behavior sanitizers | 37 cases passed |
| `clang++ -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the new files | Clean |
| `g++-14` and `clang++-20` with `-O3` and CI's warnings as errors on the new files | Clean; GCC 16 and the web build's Clang only in CI |
| `python3 -B -m unittest discover -s tools/tests` | 721 passed, 1 skipped |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, clang-format 23.1.5 | Clean, the wiki's links included |

## Review notes

- **Shared files, smallest change:** `CMakeLists.txt` gains one source and two suites; `fingerprint.h` one overload and its include; the impact table one row, and the new suites in the core row and the fingerprint's row. No 2D simulation file changes.
- **Rounding:** single floats throughout; only a block's faces and `rotation_between` compute in doubles. The tests allow 0.02 mm at sizes of a few metres.
- `Block`, `Curve` and `Field` are common names in `kinetra`; they reach only files that include `solid3.h`.

### For the next worker

- **Names, final:** `Block`, `Basin`, `Curve`, `Tube`, `Field`, held by `Solid{shape, pose}`; helpers `box_block`, `tube_between`, `arc_to_height`. Sizes are read back with `size()`, a block's with `corners()` and `faces()`, a field's with `grid()`, `bounds()`, `corner()`, `heights()` and `height_at()`.
- **A field's grid** is `FieldGrid{x, y, bottom}`: strictly increasing positions, at least two each way. Heights go row by row, x first: `heights[row * x.size() + column]`. `even_lines(count, spacing)` makes even lines from 0. Each cell is split along the diagonal from its lowest x and y to its highest.
- **Frames:** z up. A basin's deck is at z = 0 around its center. A curve starts at x = 0, climbs toward +x, is centered in y and stands on z = 0. A tube starts at the origin toward +x and bends toward +y. A field lies where its lines say: `x[0]` and `y[0]` are its first corner, which need not be 0.
- **`nearest_surface(solid, point)`** gives `distance`, `normal` and `kind`; `on_surface(point)` is the point on the surface.
- **Smooth:** all of a `Tube`, the bowl of a `Basin` with its flat floor, the hollow of a `Curve`, the top of a `Field`. **Face:** every flat side of a `Block`, a basin's deck, and the sides and bottoms of the rest. **Edge:** where two of those meet, such as a basin's rim and a curve's top.
- **An edge to slide on is named by its solid and a number** below `slide_edge_count(solid)`; a place on it is the distance `along` it. A block's edges are the corner pairs given to its constructor, in that order; a tube has one, number 0; the others have none. `slide_edge` gives `length`, `radius` and `closed`; the line lies `radius` below what slides on it.
- **Not here, for K2:** bounds of a solid. `nearest_surface` never overstates the free distance beyond rounding, so a ray or a ball can step by it.
- A fingerprint takes a `Vec3` but no `Quaternion`: add its `w` and `vector()`.
- `Field` looks at every cell that could be nearer than the best so far, so a query far above a large field visits all of it: check bounds first.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCuQG7Jj83wxLPo9ht) · [tester](https://claude.ai/code/session_01X7aQDEm8jg7xxf9ifWSAK1) · [reviewer](https://claude.ai/code/session_01X7aQDDEGpb2DxVYwPP2T4v) · [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT)

Effort: 115.5k tokens written (≈ 178 pages) · 30.7M read · $10.82 at 2026-12 prices, 04:12 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCuQG7Jj83wxLPo9ht","role":"worker","written":115485,"read":30707791,"usd":10.82,"model":"opus","at":"2026-12-22T04:12:34Z"} -->

https://claude.ai/code/session_01X7aQDCuQG7Jj83wxLPo9ht

---
_Generated by [Claude Code](https://claude.ai/code)_
