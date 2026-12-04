# feat(simulation): exact orientation predicates behind a Predicates setting

*Pull request [SMB-M87/Kinetra#194](https://github.com/SMB-M87/Kinetra/pull/194), merged 2026-12-04 from `feat/exact-predicates`.*

Step 3 of the plan of Kinetra-Lab #245 ([geometry guarantee](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#plan-in-pull-requests)). It needs no other pull request.

## Problem

Signs that pick a branch of the geometry are decided in float or double with rounding guards, so near zero they can come out wrong: break 3 of [the chain](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#where-the-guarantee-breaks-today). Examples: which side of a half-plane the avoidance solver's candidate lies on, which tangent a circle pair takes (`avoidance.cpp`, `cross(position, relative) > 0`), the convexity of a polygon in `validate(Body)` and the segment crossings of `Navigation::clear_body`, which skips nearly parallel sweeps by a guard. The tests show it: plain float rounding gets part of Shewchuk's near-collinear grid wrong, and some cases collinear within an ulp near 2^20, the convexity of a vertex within an ulp of an edge, and the tangent side of a pair that heads almost straight at a neighbor.

Goals: an exact orientation predicate in `math.h`, used at those places behind a setting whose default keeps today's results bit for bit, with a cost of at most 2 % on avoidance. Non-goals: the shape envelopes of `avoid_collisions` (corners in double, replaced by the exact Minkowski sums of step 5), exact time-of-impact comparison, and any Lab change (the pointer step with `exactPredicates` follows).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Predicate | `orient2d(a, b, c)` returns -1, 0 or 1 for float points. It evaluates the determinant in double and takes its sign when it is beyond Shewchuk's static bound `(3 + 16 eps) eps` of the products' magnitudes. Otherwise it falls back to the exact sum of the six float products as a nonoverlapping expansion (`detail::exact_sum_sign`) | Adaptive exact, D4 of the design ("adaptief exact"). Filtering in double instead of float: no difference or product of floats underflows or overflows there, which a float filter would have to guard, and the bound is 29 bits tighter, so the exact path runs only for collinear and nearly collinear input. Each float product is exact in double, so the fallback needs no Dekker split or FMA |
| Setting | `enum class Predicates { filtered, exact }` in `math.h`, like `ToleranceMode` and `Relaxation`. `filtered`, the default, is today's evaluation. It is set by `AvoidanceSettings::predicates` (which `reciprocal_steer` reaches), `validate(const Body &, Predicates)` (a new overload; `validate(body)` is `filtered`), the third constructor argument of `Navigation` (its `rebuild` validates with it) and `GridRouteOptions::predicates` | One switch per settings owner, off by default, as the plan asks. An unknown value throws |
| Half-plane test of the solver | `exact` compares n·c ≥ minimum − relaxation − tolerance exactly over its five terms, behind its own filter: the rounded margin beyond `2 eps (|threshold| + tolerance)` | The guard stays part of the test and only its sign becomes exact. The cheap bound keeps the cost below 1 % (a bound over all terms cost 2.5 %) |
| The solver's rate along a line | Unchanged | `dot_precise` of two float vectors adds two products that are exact in double and rounds once, so its sign is already exact: it equals `orient2d({}, n_i, n_j)`. Its parallel test is a tolerance, not a sign |
| Segment crossings in `Navigation` | `exact`: the closed segments meet when the four orientations show each segment's ends on both sides of the other's line. Collinear segments meet when their bounds overlap. There is no parallel case to skip | The float solve skips sweeps within a millionth of a squared grid step of parallel and leaves them to the clearance test |
| Straight run of `route_target` on a `WeightedGrid` | `exact`: `orient2d(position, front, next) != 0` | The same collinearity sign. It was found in the same code and is solved here |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Near-degenerate cases decided as exact arithmetic decides them | `kinetra_behavior`: Shewchuk's 64×64 grid near (0.5, 0.5) and 8000 points collinear within two ulps, near 2^20 and at mixed magnitudes (2^-8 against 2^20). All are checked against 128-bit integer arithmetic, also after argument swaps and rotations, and float rounding is shown to err on part of each set. Hand cases at `float max`, `denorm_min` and exact collinearity, plus `exact_sum_sign` on cancelling sums | Targeted |
| Convexity | `kinetra_polygons`: a hexagon 2^20 across with a vertex within two ulps of an edge's line. With `exact` the polygon is accepted exactly when `orient2d` says so, on all 1575 candidates; with `filtered` some differ | Targeted |
| Avoidance tangent | `kinetra_avoidance`: 2000 velocities parallel to the offset within an ulp. With `exact` the new velocity passes on the side `orient2d` gives, every time; with `filtered` on the other side for some. On an ordinary crossing `exact` equals the default bit for bit | Targeted |
| Navigation | `kinetra_navigation`: 1089 sweeps on a lattice through corners and along edges give the same answer in both modes in three frames, and so do the routes. `kinetra_weighted_navigation`: the straight run | Targeted |
| Power-of-two scaling, bit for bit | `kinetra_scaling_motion(_relative)`: the reciprocal crowd with `exact` (circles and shapes) and a route planned with `exact` | Targeted |
| Default unchanged | Every existing suite unchanged, run with the default. Lab's goldens: the default path is the old expression, so they stay | Targeted |
| Cost within 2 % | Scratch benchmark below | Measurement |

## What and why

`orient2d` and `Predicates` in `math.h`, used at the places of the table above, with their contracts in the headers. The rule is documented in [the simulation README](src/simulation/README.md#exact-predicates) and in the engine pages. Refs Kinetra-Lab #245 (step 3; the issue stays open).

## Verification

- `cmake --build --preset dev` (all targets), with no warnings.
- `ctest --preset dev -R '<regex of the impact table's core row>'`: 819 of 819 passed, after the merge of `origin/main` (#193).
- `python3 tools/check_docs.py` passed. `tools/check_copies.py --term Predicates --term orient2d --term 'Defaults keep results'` reports only the new mentions.
- Cost, a scratch benchmark in Release (`headless`, `-O2`): 48 agents of `avoid_collisions`, 2000 steps, best of 31 runs per mode, pinned to one core. The modes give identical trajectories.

  | Crowd | filtered | exact | Extra cost |
  | --- | --- | --- | --- |
  | circles | 0.0468 s | 0.0472 s | +0.8 to +1.1 % |
  | circles and turned rectangles (`MixedPairs::shapes`) | 0.2130 s | 0.2134 s | +0.1 to +0.3 % |

  Callgrind counts +0.8 % instructions for circles.
- CI pending.

## Review notes

- The default branch at each place is the old expression, character for character: `cross(c - a, v - a) <= 0`, `product >= boundary - tolerance` and the float solve of the crossing. A nonfinite polygon vertex still throws the same message.
- In avoidance, `exact` reaches only the two signs named. The shape envelopes in double keep their own sign tests until step 5. This is said in the README.
- Preconditions of the exact sum (IEEE double, no `-ffast-math`) are in `math.h`, like those of `advance`. FMA contraction cannot change a result, because every product is exact.
- `__int128` exists only in the test reference (GCC and Clang, which are all CI uses).
- Lab follows with a pointer step: the `exactPredicates` variant measures the negligible cuts in i4sim.

---
_Generated by [Claude Code](https://claude.ai/code)_
