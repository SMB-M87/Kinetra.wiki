# feat(simulation): a scene of solid shapes (#221, K2)

*Pull request [SMB-M87/Kinetra#712](https://github.com/SMB-M87/Kinetra/pull/712), merged 2026-12-22 from `ext/221-solid-scene`.*

## Problem

`solid3.h` answers how far one solid's surface is. A park is up to a few hundred solids, and what moves through it asks other questions: what is near this wheel, what does this ray meet, how far can this ball go. A fast wheel moves 12.5 cm per step, wider than a rail, so looking only at the end of a step misses the rail. This is step K2 of the plan in SMB-M87/Kinetra-Lab#1295.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a ball is swept | It steps from place to place; each step is as long as the solid's own geometry proves free | Exact contact, no fixed number of samples, and no thin part skipped |
| What proves a step free | A flat or outward-curving surface leaves the whole half-space in front of it free; a hollow (bowl, quarter, inside of a bent tube) leaves a ball of its own radius free. For a ball in touch, also the distances at both ends of a stretch: together they bound the distance in between, for any shape | The distance alone would allow only tiny steps to a wheel that rolls just above a surface, or to a large ball that touches a bent rail |
| A surface exactly at the end of a ray or sweep | No hit: a hit is where going on would press in | A ball may come to rest against a wall; `nearest` and `surfaces_within` do include a surface at their reach |
| A `Field` | Swept against each triangle whose front the ball moves toward, for the cells along the way | A crease has no free ball |
| A fixed order | Solids are kept in the order of their contents (kind, pose, sizes), not of adding | Two solids at the same distance then answer alike however the scene was built |
| Identity | `SolidHandle{slot, generation}`, as `World`'s `BodyHandle` | A reused place never answers to an old handle |
| Search structure | A box per solid, checked one by one | 300 solids need no more, as measured below |
| A ball that starts in touch or sunk in | Counts for that solid as the ball that just fits there; it is stopped at once only when it moves further in | A resting wheel can roll on and a stuck one can leave |
| A center inside a solid | A hit at distance 0, whatever the direction | The way out is the caller's choice, with `nearest` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Equal to checking every solid | 2,000 points and 1,500 rays and balls in a park of 45 turned solids | Full |
| A ball stops where it first touches | Every shape and a full park, against 400 samples along each path taken with `nearest_surface` | Full |
| 15 m/s never passes a 4 cm rail | About 6,000 random crossings at 120 steps per second, with a ray and two balls | Full |
| Same answers whatever the order of adding | Five orders, with solids added and removed in between, compared exactly; equal distances too | Full |
| Resting, sunk in, inside, a slow push into a wall | One case each | Full |
| Rolling the length of a hollow, on and off a bent rail, gaps, a very far end (tester) | Eight cases | Full |
| A path that only just grazes, 0 to 1.5 times the test's bound deep | 3,000 aimed sweeps per shape, at the origin and at 30 m, with a ray and two balls | Full |
| A shallow ray never passes a narrow ridge of a field | Ridges 2 to 40 cm wide, slopes up to 0.02, at the origin and at 30 m | Full |
| Handles, bounds, scale, a surface exactly at the reach, invalid input | One case each | Full |

## What and why

Part of #221.

- `solid_scene.h`: `SolidScene` holds solids and answers `surfaces_within`, `nearest`, `cast` (a ray) and `sweep` (a ball); `insert` gives a handle and `remove` takes one solid out.
- `bounds(solid)` gives the box around a solid, as an `Aabb3`.

A reader must learn: what a scene of solids answers, that its order is that of the contents, and what happens to a ball that starts in touch, sunk in or inside.

## Verification

Risk level: Full (a new public header and `CMakeLists.txt`, Kinetra's verify table)

| Command | Result |
| --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev-fast -j4` | 2120 of 2120 passed, with `main` merged in |
| The new suite with address and undefined-behavior sanitizers | 30 cases passed |
| The new suite with other seeds and up to 67 times the samples, `g++ -O3` | Three seeds passed, about 12.7 million checks each; a fourth met the clipped corner under *Known limit* |
| `clang++` and `g++` with `-O3 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the new files | Clean; GCC 16 and the web build only in CI |
| `g++ -include kinetra/simulation/solid_scene.h -fsyntax-only` on every existing test but the browser one | Only `normalized({})` in `navigation_tests.cpp` is ambiguous, as #696 already has |
| `python3 -B -m unittest discover -s tools/tests` | 721 passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, clang-format 23.1.5 | Clean |

Time per question with 300 solids, one of them a field of 841 cells, `-O3` on a cloud container: surfaces near a wheel 1 to 2 µs, a wheel's step of 12.5 cm 4 µs, a ray of 100 m 6 µs. A large ball that moves in touch along one solid took 0.4 ms at worst in 40,000 tries.

## Review notes

- **Stacked** on #696 (step K1); the base becomes `main` once that has merged.
- **#696's branch, with `main` in it, is merged in**, so GitHub's diff shows this step only.
- **Shared files, smallest change:** `CMakeLists.txt` gains one source and one suite; the review checklist two lines, from this review; the impact table one row, and the new suite in the core row and the solids' row. No 2D simulation file changes.
- **Rounding:** contact is found within four millionths of the largest coordinate, in the world or in the solid's own frame: 0.12 mm at 30 m. A ray meets a field up to three times that far above it, 0.36 mm at 30 m, so a shallow ray stops earlier along its way.
- **An edge's direction** from `nearest_surface` can be off by about 5e-4 rad beside a corner, because corner and edge are then equally near in single floats. A step from an edge allows for 1e-3; the direction in an answer is as `nearest_surface` gives it.
- **Known limit:** a path that clips a corner by less than the rounding may be given the direction of the side it leaves through (once in four runs of about 12 million checks).
- **Known limit:** a ray that starts exactly on a field and runs along it, or leaves flat over a ridge sharper than a right angle, may meet it at once. Start such rays a little off the surface.

- **Tester:** 3 findings, all fixed; its tests are unchanged.
- **Reviewer:** 4 findings in two rounds, all fixed.

### For the next worker

- **Names, final:** `SolidScene` with `insert`, `remove`, `contains`, `solid(handle)`, `size`, `surfaces_within(point, reach, found)`, `nearest(point, reach)`, `cast(Ray3, reach)`, `sweep(from, to, radius)`; `SolidHandle`, `SceneSurface{solid, surface}`, `SceneHit{solid, distance, center, surface}`; `Aabb3` and `bounds(solid)`.
- **K3, wheels:** `sweep` gives how far the wheel's center can go and `hit.surface` the direction and kind there; `hit.point()` is the place on the surface. `surfaces_within(center, radius + margin, found)` gives one surface per solid, nearest first, with its handle; `scene.solid(handle)` leads to `nearest_slide_edge`. A wheel rolling in a hollow touches again at once, because its straight path cuts into the curve: sweep a ball a few millimetres smaller than the wheel to catch what it would pass, and take the contact itself from `surfaces_within`.
- **One surface per solid:** in a valley of a `Field` the wheel can touch two slopes; only the nearest is given.
- **K4, rays:** `cast` needs no unit direction and gives metres. Start a ray a millimetre off the surface.
- **K5, camera:** `sweep` from the followed point to the wanted place, with the camera's radius; `hit->center` is where it can stand. With the start inside a solid the hit is at distance 0.
- **The lab's builder:** a handle stays valid until its own solid is removed; `remove` and `solid` throw `std::out_of_range` on an old one. A reference from `solid()` lasts until the next `insert` or `remove`. To move a solid, remove it and insert it again; it gets a new handle.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFqF4jBBKo1Exz8PRK) · [tester](https://claude.ai/code/session_01X7aQDEjeCZg63pngGw4WdS) · [reviewer](https://claude.ai/code/session_01X7aQDEwzLoztYcXC9xK53L) · [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT)

Effort: 115.9k tokens written (≈ 178 pages) · 25.4M read · $13.36 at 2026-12 prices, 10:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFqF4jBBKo1Exz8PRK","role":"worker","written":115929,"read":25438631,"usd":13.36,"model":"opus","at":"2026-12-22T10:10:07Z"} -->

https://claude.ai/code/session_01X7aQDFqF4jBBKo1Exz8PRK

---
_Generated by [Claude Code](https://claude.ai/code)_
