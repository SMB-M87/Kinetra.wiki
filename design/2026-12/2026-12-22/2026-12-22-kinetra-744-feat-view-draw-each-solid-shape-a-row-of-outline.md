# feat(view): draw each solid shape, a row of outlines and the sky seen

*Pull request [SMB-M87/Kinetra#744](https://github.com/SMB-M87/Kinetra/pull/744), merged 2026-12-22 from `ext/221-solid-mesh`.*

## Problem

The skatepark lab draws the same five shapes its physics rolls on (`Block`, `Basin`, `Curve`, `Tube`, `Field`), and nothing turns them into triangles yet. If drawing had its own description, the wheels would float above the concrete or sink into it. The skateboard needs a mesh none of the five can give, and corners look flat without the darkening where less sky reaches them.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Fineness | `MeshFineness`: an allowed `deviation` in metres (1 mm at first) and a `longest_edge` (no limit at first) | One number suits a rail of 3 cm and a bowl of 1.8 m. The second gives large flat faces enough points to hold a shadow in a corner; diagonals may be √2 longer |
| Closed meshes | Points on a shared edge are the same floats on both sides, and undersides are kept | Needed for cast shadows, and it is what the free meshes of #128 ask for |
| Normals | The shape's own on a curve, separate at a real edge, averaged over the triangles on top of a `Field` | Follows what the physics calls smooth |
| A place on the surface | `SurfaceMesh` holds the `Mesh` and, beside it, one `Vec2` in metres for each vertex | Materials and murals need it, and `Mesh` stays as #128 made it |
| A row of outlines | `loft_mesh(outlines, crease_angle)`: an edge sharper than the angle is a real edge | One rule makes a deck, a wheel and a truck, without marking points by hand. A side bent more than the angle becomes two faces |
| A loft side without area | It borrows the normal of the face beside it | Outlines may widen along their own line, and every vertex can still be lit |
| Which way places read | On every surface, seen from outside, `y` lies a quarter turn counterclockwise from `x`, as in a picture | A mural or text is never mirrored |
| A loft's places | `x` grows by the mean distance between matching points of two outlines. `y` runs around the outline from its first point, in the direction that reads right, whichever way the outline was given. An outline that is one point takes, in each triangle, the mean `y` of the two points beside it. The two ends are measured flat | The flat side of a wheel then has width too, and a rounded end is not stretched |
| Sky | `sky_seen`: the share of an even sky's light that reaches a point. Open ground 1, an open wall 0.5, a ceiling 0 | It is one physical quantity, so the lit scene can mix sky and ground light with it |
| Where the sky is looked at | From the nearest place 1 mm clear of every surface around the point, at most 3 cm away. A point more than 3 mm inside a solid sees none | The bottom of a sharp valley then gets its share. A valley of about 4° or less stays dark, where the true share is at most 0.03 |
| Directions | The same evenly spread directions for every point, 64 at first | Neighbouring points then differ smoothly instead of by noise |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Drawing and collision agree | Every vertex within 0.1 mm of `nearest_surface`, every triangle within the deviation, also turned and moved | Full |
| No holes at any fineness | Every edge has two sides with the same points, for 13 shapes at 5 finenesses, and rings of 40 sizes | Full |
| Light is right | Normals equal the collision surface's; one at a smooth join, two or three at a real edge | Full |
| The skateboard can be made | A deck with raised ends and a hollow, a wheel, a ball that closes at a point; lofts that widen along a side, narrow to a line, or close at a point but for rounding | Full |
| A mural reads right | The sign of every triangle's area in `places`: all 13 shapes at 5 finenesses, also placed, and five lofts with outlines in both orders and both directions | Full |
| Places in metres where a loft closes | On a ball, every edge at the poles is within 2% of its length on the surface | Full |
| Sky in valleys and corners | V's of 6° to 120° from two blocks and from a field, and corners of three faces, turned and leaning: within 0.02 of 65,536 directions tested against the faces alone; touching faces, a roofed valley and a thin slit stay 0 | Full |
| Sky | Open ground, wall, wall's foot, bowl's floor (half, as computed by hand), touching and buried faces | Full |
| The same on every platform | A fingerprint of all meshes and one of the sky | Full |

## What and why

Part of #221. Step K4 of the plan in SMB-M87/Kinetra-Lab#1295, stacked on #712.

- `include/kinetra/view/surface_mesh.h`: `surface_mesh` for a shape or a placed solid, `placed_mesh`, `loft_mesh`.
- `include/kinetra/view/sky_light.h`: `sky_directions` and `sky_seen`, for one point or for all vertices of a mesh.

## Verification

Risk level: Full (public headers and `CMakeLists.txt`, verify skill).

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_surface_mesh_tests` and `ctest --preset dev-fast -R '^kinetra_surface_mesh:'` | passed, 48 cases |
| The same for `solid3`, `solid_scene`, `mesh`, `quaternion`, `random`, `snapshot`, on the first commit | passed |
| The suite with GCC's address and undefined-behaviour sanitizers | passed |
| GCC and Clang with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`; the mesh and sky fingerprints were equal in GCC `-O2`, Clang `-O2` and Clang `-O0` on the first commit | passed |
| Both headers forced into every test file with Clang (`-fsyntax-only -include`) | no errors |
| `SolidMesh` of `integration/128-views` takes the meshes of a box, basin, quarter, straight and bent rail and field at four finenesses | passed, by a program outside the repository |
| `SolidMesh`, now on `main`, built from every mesh in `surface_mesh_tests.cpp`, 201 fields with sharp drops among them | passed; without the fix of the field's normals 800 checks fail |
| The five changed or new cases on the code before the review fixes | fail there: valleys, corners of three faces, both cases of a loft's places, and the mesh fingerprint, renewed because places changed |
| After the review fixes: GCC with sanitizers, Clang `-O2` and `-O0`, with the warnings above as errors | passed, the same fingerprints |
| clang-format, `check_comments.py`, `check_docs.py`, `check_copies.py`, `test_impact_table.py` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 8 cases of `test_check_docs.py` fail in this clone, whose remote is spelled `kinetra`; CI decides |

**Measured** in a release build on one core of a cloud container, for a park of 100 shapes:

| | Triangles | Vertices | Meshes | Sky, 32 directions | Sky, 64 directions |
| --- | --- | --- | --- | --- | --- |
| 1 mm, edges of any length | 38,270 | 23,293 | 0.01 s | 0.7 s | 1.4 s |
| 1 mm, edges up to 1 m | 103,992 | 57,534 | 0.04 s | 1.2 s | 3.0 s |

The review fixes leave the time of the sky the same: another park of 100 shapes with 66,398 vertices at 64 directions took 5.3 to 6.0 s before and 5.2 to 5.7 s after, over repeated runs with another build on the machine.

*Takeaway:* the sky costs seconds, not milliseconds, and a browser will be slower (not measured). `sky_seen` for one point lets the caller spread it over frames.

## Review notes

- **Shared files:** `CMakeLists.txt` gains two sources and one suite; the impact table gains one row and the suite's name in five rows; the README's view row names the two headers.
- **The view module gets its first source files**, built into `Kinetra::Simulation`: the plan asks for no new target.
- **16-bit indices** limit one mesh to 65,535 vertices; a finer one is refused with `std::invalid_argument`.
- **The underside** of a `Basin`, `Curve` and `Field` is only split at its border, because nobody sees it.

### For the next worker

- **K6, one draw call or several:** each solid gives its own mesh. Joining them is not here; the 65,535 limit holds for the joined mesh too.
- **K6, light:** `sky_seen` already holds the direction a face looks in. Use `sky * seen + ground * (1 - seen)` and do not darken by the normal again. A face turned down has 0, so the ground light keeps it from being black.
- **L3, corners:** the sky is stored per vertex, so ground needs `longest_edge` of about 0.25 to 0.5 m near walls, or a dark vertex under a shape shows beside it. A slab of 80 by 60 m at 0.5 m is over the limit: cut it into pieces.
- **L3, budget:** a bowl of 1.8 m radius takes 9,574 triangles at 1 mm and about half at 2 mm.
- **L3, the deck:** let every outline start at the middle of the underside; `places` then runs straight along the mural, and is never mirrored: with x forward along the board, y goes from the middle of the underside to the right edge, over the top from right to left, and back underneath. The order of the points does not change that; giving the outlines from nose to tail instead starts x at the nose. `y = 0` and `y` = the whole way round meet in the middle of the underside. The two ends have flat places of their own. The first and last outline must be flat, with an area or one single point; a line is refused, so give a deck's nose a small width. On a part that widens, `places.x` runs a little ahead of x, because it follows the surface. A quarter-round edge needs steps below `crease_angle` (0.7 rad).
- **Give a mesh to `SolidMesh` in a test with the real park**: made-up ground was gentler than the park's own. At a deviation of 2 mm and edges of 0.25 m, 2 of its 80 solids have more than 65,535 vertices and must be cut.
- **Drawing a tilted board:** `Solids::mesh` turns a mesh only about z, and `SolidMesh` keeps neither the places nor the light of the sky.
- **Sky directions** point up in the world, so give `sky_seen` world positions: `surface_mesh(solid)`, not `surface_mesh(shape)`.

Sessions: [manager, step subagent](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT) · [tester](https://claude.ai/code/session_01X7aQDGEK9E59S4dkPNgVN6) · [outside session](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 545.0k tokens written (≈ 838 pages) · 86.4M read · $57.09 at 2026-12 prices, 09:31 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCCJj5vJ3R7ycSZxPT","role":"manager","step_model":"opus","model":"opus","written":545047,"read":86388608,"usd":57.0884439,"at":"2026-12-22T09:31:06Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
