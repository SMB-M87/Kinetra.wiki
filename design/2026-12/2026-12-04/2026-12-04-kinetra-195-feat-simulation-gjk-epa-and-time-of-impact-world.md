# feat(simulation): GJK, EPA and time of impact; World sweeps turning bodies (RotationalSweep)

*Pull request [SMB-M87/Kinetra#195](https://github.com/SMB-M87/Kinetra/pull/195), merged 2026-12-04 from `feat/geometry-core`.*

Step 4 of the plan of Kinetra-Lab #245 ([geometry guarantee](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#plan-in-pull-requests)). It needs no other pull request; step 3 (#194) is on `main`.

## Problem

Kinetra measures convex shapes only by SAT, which gives contacts of overlapping shapes but no distance, no depth for rounded shapes or Minkowski sums, and no time of impact of turning bodies. So `World::step` sweeps only bodies that do not turn (`sweep_supported`): a thin box turning fast passes through a wall ([the geometry core](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#the-geometry-core-gjk-epa-and-time-of-impact)).

Goals: GJK, EPA and conservative advancement on support functions, and `World::step` sweeping turning boxes and polygons with them behind a setting whose default keeps today's results bit for bit. Non-goals: replacing SAT for manifolds (D3), the avoidance guarantee (step 5), and any Lab change (the pointer step with `rotationalSweep` follows).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| GJK and EPA beside SAT | `distance`, `penetration` and `time_of_impact` in a new `geometry.h`; `collide` and its clipping stay | D3 of the design, chosen by the user: SAT is exact for manifolds; GJK adds what SAT cannot, sweeping turning bodies |
| Shape representation | `ConvexShape`: a fixed array of up to 128 core points grown by a radius. A circle is its center grown by its radius; a box or polygon its float corners exactly as `collide` places them. `convex_hull`, `rounded`, `minkowski_sum`, `support` | One support function serves every shape, sum and rounded form. Fixed size so the queries allocate nothing; 128 holds the sum of two 32-gons twice over |
| Arithmetic | GJK (after Box2D's `b2Distance`) and EPA run in double on the float corners; radii are subtracted after; tolerances are relative to the coordinates | Results scale bit for bit with a power of two, and EPA matches SAT within 3.6e-7 |
| Exact signs | `GeometrySettings::predicates`: with `exact`, GJK's side of a simplex edge (its search direction) and the triangle's orientation (whether the origin is inside: overlap) are exact sums of 8 and 24 float products (`detail::exact_sum_sign`) behind a static filter; EPA's visibility test takes the same signs. Nearest-feature dot products stay double | The orient2d rule of step 3 where a sign decides topology; measured quantities stay double |
| EPA growth | A support removes every polytope edge it lies beyond, not only the nearest | Inserting into the nearest edge alone left a concave polytope and a wrong depth on one box or polygon pair in seven |
| Time of impact | Conservative advancement (Mirtich) with `mu = dot(v_a - v_b, n) + abs(w_a) R_a + abs(w_b) R_b`, step `(d - touching/2) / mu`, 128 advances at most (then the conservative time reached); `touching_distance` (default 0.0001) floored at 64 float epsilons of the coordinates | Never reports a contact late, so nothing passes through between visited times |
| Setting | `World::rotational_sweep`, `enum class RotationalSweep { off, on }`, `off` by default. With `on`, a pair with a turning box or polygon uses `time_of_impact` with a quarter of the penetration slop as touching distance, and a turning body's swept bounds are the circle of its bounding radius | As the plan asks: off is today's code path. Pairs without a turning box or polygon keep their translation sweep, bit for bit |
| A touching pair that parts | Swept again from the distance it has, with half of it as touching distance | The event loop passes over a touching pair that does not close at its contact point; a turning stick then swung its other end through the wall (5 of 18 fast cases at 80 units/s) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| GJK and EPA against SAT | `kinetra_geometry`: 10^5 random overlapping pairs of circles, turned boxes and stretched polygons, half per Predicates mode: depth within 64 float eps × 4 (worst 3.6e-7), the normal equal or, at a tie of two axes, giving SAT's depth too; the deepest points `depth` apart along it | Targeted |
| Distance against brute force | `kinetra_geometry`: ~16,000 separated polygon and box pairs in both modes, against the least vertex-to-edge distance (worst 2.4e-7); overlapping pairs give 0 | Targeted |
| No tunnelling | `kinetra_geometry`: a thin box (2 × 0.02) at 5, 20 and 80 units/s, spinning at −60, 15 and 120 rad/s, dynamic and controlled, against a 0.02 wall at 8 step sizes from 1/240 to 0.1 s: never crosses with `on`; without it 22 of the cases tunnel | Targeted |
| Defaults unchanged | All 905 existing `kinetra_` cases unchanged with the default; `on` equals `off` bit for bit for 240 steps in a scene of spinning circles and controlled or fixed boxes and polygons; `off` is the default. Lab's goldens: the `off` path is the old code | Targeted |
| Power-of-two scaling | `kinetra_scaling_bodies(_relative)`: `distance`, `penetration` and `time_of_impact` of every shape pair, both modes, and a `World` with `on` (turning sticks and a polygon against a wall), bit for bit at 1/4, 8 and 1024 | Targeted |
| Exact signs | `kinetra_geometry`: 288 points within 4 ulps of a triangle edge through the origin with corners at 2^21: with `exact` GJK's overlap equals `orient2d`'s inside test on all; with `filtered` 124 are wrong | Targeted |
| Public header | External consumer calls `distance` and `penetration` | Full (CI) |

## What and why

`geometry.h` and `geometry.cpp` with their contracts in the header; `World::rotational_sweep` in `physics.h`. Documented in [the simulation README](src/simulation/README.md#distance-penetration-and-time-of-impact) and [math and physics](docs/engine/math-physics.md). Refs Kinetra-Lab #245 (step 4; the issue stays open).

## Verification

- `cmake --build --preset dev` (all targets): no warnings.
- `ctest --preset dev -R '^kinetra_'`: 905 of 905 passed (the core row of the impact table plus the new `kinetra_geometry`).
- The external consumer, built by hand against this checkout (`tests/consumer`, headless): exits 0.
- `python3 tools/check_docs.py` passed. `tools/check_copies.py --term 'remain discrete' --term RotationalSweep` reports only the new mentions; "remain discrete" stays in the math-physics page, true for the default.
- CI pending.

## Review notes

- With `off` the code path is the old one expression for expression: the extra condition is `!rotational && …`, and the swept bounds call `bounds(b)` as before.
- `World` has no `Predicates` of its own: its time of impact decides GJK's signs `filtered` (open point in the README).
- A swept rotational contact carries penetration 0; a pair overlapping at the start is left to the correction passes, as before.
- After 128 advances the time of impact returns the conservative time reached; `World` then resolves at a small gap. No test reached it.
- The impact table's core row now names `geometry.h`, `geometry.cpp` and `kinetra_geometry`.
- Lab follows with a pointer step: Demo's `rotationalSweep` variant measures contacts with props.

---
_Generated by [Claude Code](https://claude.ai/code)_
