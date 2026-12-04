# feat(simulation): guaranteed reciprocal avoidance behind AvoidanceGuarantee::hard

*Pull request [SMB-M87/Kinetra#197](https://github.com/SMB-M87/Kinetra/pull/197), merged 2026-12-04 from `feat/avoidance-guarantee`.*

Step 5 of the plan of Kinetra-Lab #245 ([geometry guarantee](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#plan-in-pull-requests)). It needs steps 3 (#194) and 4 (#195), both on `main`.

## Problem

No avoidance in Kinetra keeps movers apart on its own: `avoid_collisions` says it is "not a general collision-free guarantee". The design names four breaks in the chain ([where the guarantee breaks today](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-geometry-guarantee#where-the-guarantee-breaks-today)): (1) an infeasible solve, where the minimax relaxation lets a pair close; (2) inexact envelopes, such as mixed pairs met as circles; (3) rounding where a half-plane test decides a sign; (4) missed neighbors, where a range query misses a pair that a step can bring together.

Goals: reciprocal avoidance behind `AvoidanceGuarantee::hard` that closes all four for cooperating bodies, fixed obstacles and bodies that keep their velocity over the step (D1 A). Braking must always stay admitted (D2 A). `off`, the default, keeps today's results bit for bit. Non-goals: bodies that turn within a step, a noncooperative body that changes its velocity within a step, liveness (a guaranteed crowd may still stand), and any Lab change (steps 6 and 7).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Who is covered (D1) | Cooperative agents among themselves; fixed obstacles; noncooperative bodies that keep their velocity over the step | Settled with the user (D1 A) |
| Acceleration limits (D2) | Braking-aware hard constraints: a pair can always stop before contact at the braking deceleration | Settled with the user (D2 A) |
| What the invariant is | A body's **braking region** is its envelope swept from its center along its stopping displacement `v |v| / (2 b)`. A pair is within the guarantee while its braking regions are at least `clearance` apart | Braking at `b` keeps the next braking region inside the current one: the update's distance plus the new stopping distance, `(|v|² − b² dt²)/(2b)`, never exceeds the old stopping distance. So braking satisfies every constraint by induction, and the hard set is never empty |
| The pair's split | GJK (`Predicates::exact`) on both braking regions as exact `ConvexShape`s gives the separating direction `n`. Supports in double measure both regions along `n`. The gap less the clearance and both rounding guards goes half to each side against a cooperative neighbor, and all to the agent against a noncooperative one (whose region also holds its motion over `dt`). Both agents compute the split from the lower id | Any unit direction gives a sound split once both regions are measured along it, so GJK's accuracy only sets how wide the room is, never whether the pair stays apart. Computing from the lower id makes both sides agree bit for bit, so their halves never overlap |
| The hard constraint | `max(n·v dt, n·(v dt + v |v|/(2b))) ≤ margin`, where `margin = max(0, n·stop) + room`: the agent's motion over `dt` and its next braking region stay on its side | Exact for stopping straight along the velocity. It is not convex in `v`, so it is not a half-plane |
| Solving with it | The solver gets a stand-in plane first, which is never relaxed: the constraint with `|v|` set to the fastest speed the discs allow (an inner approximation), lowered only as far as keeps the braking velocity allowed. ORCA planes follow; the minimax relaxation relaxes only those, starting from the braking velocity. The result's own float velocity is then checked against the real constraints; if one is violated, a bisection falls back along the line toward the braking result | The fallback only needs a point known to be feasible (braking), not convexity, and it checks every candidate it returns, so the guarantee does not depend on the stand-in plane |
| Braking deceleration | `AvoidanceSettings::braking_deceleration`: zero (the default) takes `max_acceleration`; it must be positive and at most `max_acceleration` with `hard` | Braking must stay within the limits (D2). The design leaves the deceleration per lab; a lower value keeps longer gaps |
| Exact envelopes (break 2) | The hard constraints always use exact shapes: circles, rectangles at any angle, and convex polygons (new `AvoidanceAgent::polygon`, read only with `hard`). `mixed_pairs` still shapes the ORCA planes, as the caller sets it | The hard layer alone carries the guarantee. Forcing exact shapes on the ORCA planes too cost about 40 % more for no gain in safety |
| Exact signs (break 3) | With `hard` the solver decides its signs with `Predicates::exact`, whatever the settings say; GJK's signs are exact too | The design's D4 |
| Swept neighbors (break 4) | `guarantee_bounds(agent, dt, settings)` holds everything an update can make a body occupy (its envelope moved by any reachable velocity, then its stopping distance at that speed), plus half the clearance and twice its guard. `SweptNeighbors` (`broad_phase.h`) pairs bodies whose bounds meet, using `OverlapSweep`. `avoid_collisions` skips the hard constraint of a pair whose bounds do not meet | Two bodies whose bounds do not meet cannot come within the clearance in the update, nor leave their pair outside the guarantee. The query runs on the existing broad phase, as the design asks |
| Rounding | Each body has a guard of 32 float epsilons × (its distance from the origin + its radius + its reach). The split keeps `clearance + 2 × (both guards)` | The caller's float update and the float corners round by a few epsilons of those magnitudes. In the property suite the least gap was 1.0011 × clearance |
| A pair that starts too close | Reported in `AvoidanceResult::unguarded`. Its split gives each side no room beyond its own braking region, and the ORCA planes part it as `off` does | The design: such a start cannot be guaranteed and is reported |
| Report | `feasible` and `violation` now cover only the ORCA planes, so `feasible = false` means the ORCA planes were relaxed. `binding` is the neighbor whose hard constraint (or its stand-in plane) holds the result back | So Demo's `avoidance_limited_agent_s` keeps its meaning (design) |
| Setting | `enum class AvoidanceGuarantee { off, hard }` in `AvoidanceSettings`, `off` by default | As the plan asks. The `off` path is the old expressions, moved into helpers by two refactor commits |
| 10^6 updates in the test suite | A separate suite, `kinetra_avoidance_guarantee_property`, with label `slow` and a 600 s timeout: about 3 s per step size in Release, 30 s in Debug | CI runs every label. `ctest -LE slow` leaves it out of a local Debug run. The contract cases stay fast |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The guarantee holds (acceptance) | `kinetra_avoidance_guarantee_property`: random cooperating crowds of 20 circles, boxes, turned boxes and polygons in an arena of 4 walls and 2 turned pillars, with `SweptNeighbors` picking the neighbors. 4 step sizes (1/20, 1/60, 1/240, 1/1000) × 4 scales (1/4, 1, 8, 1024), 62,500 agent updates each, **10^6 in total**. No pair comes below the clearance at any step; no pair is unguarded; the crowds keep moving (mean speed 0.15–0.76 of the maximum). Gaps are measured by the test's own segment and separating-axis geometry | Targeted |
| The suite catches a broken guarantee | The same suite with `off`: 131 to 1,541 steps below the clearance per scale, least gap down to 0.987 × clearance (run by hand, not committed) | Measurement |
| Braking always admitted; relaxation never past a hard constraint | `kinetra_avoidance_guarantee`: a head-on pair at full speed, each just outside its stopping distance and insisting on driving through, at two braking decelerations. Gap stays ≥ clearance while the ORCA planes are relaxed. A fast agent at three angles toward a turned wall stops short of it | Targeted |
| A noncooperative body that keeps its velocity is avoided | A turned box crossing the path at constant speed: gap ≥ clearance, and the agent goes on afterwards | Targeted |
| No missed neighbor | A pair whose current bounds, even grown by the clearance, do not meet, but whose swept bounds do: `SweptNeighbors` pairs it, matches `guarantee_bounds`, and leaves out a far body. The bounds hold the reach of a cooperative and a noncooperative body | Targeted |
| A start outside the guarantee | It is reported; one that is closing brakes at the limit; one at rest closes no further, comes apart and is guarded again | Targeted |
| `binding` | Racing at a wall: ORCA infeasible, `binding` names the wall; moving away: empty | Targeted |
| Power-of-two scaling | A circle, a turned box and a polygon among a wall at scales 1 and 8 for 90 updates: positions and velocities bit for bit | Targeted |
| Invalid input | Zero acceleration, negative, too large or infinite braking, an unknown enum, a polygon with 2 vertices, clockwise, outside the radius, or combined with a rectangle | Targeted |
| Defaults unchanged | All 918 `kinetra_` cases pass. A scratch run of 8 variants (mixed pairs, predicates, tolerance mode, `avoid_collisions` and `reciprocal_steer`) × 400 steps × 24 agents hashes every result to the same bits as `main` (`aaef08b6d48f9dbc` on both). Lab's goldens: the `off` path is the old expressions | Targeted |
| Public header | The external consumer calls `avoid_collisions` with `hard` and `SweptNeighbors` | Full (CI) |
| Cost with and without the guarantee | Scratch benchmark below | Measurement |

## What and why

- `avoidance.h`: `AvoidanceGuarantee`, `AvoidanceSettings::guarantee` and `braking_deceleration`, `AvoidanceAgent::polygon`, `AvoidanceResult::unguarded` and `binding`, and `guarantee_bounds`. The contracts are in the header.
- `src/simulation/avoidance_guarantee.cpp`, behind the internal `detail/avoidance_guarantee.h`: braking regions, the split, the hard constraints and the bounds.
- `avoidance.cpp`: the hard path, plus two refactor commits that change no behavior.
- `broad_phase.h`: `SweptNeighbors`.
- Documented in the simulation README ([guaranteed avoidance](src/simulation/README.md#guaranteed-avoidance)), the navigation contract, the test map, the `slow` label in testing and the impact table.

Refs Kinetra-Lab #245 (step 5; the issue stays open).

## Verification

- `cmake --build --preset dev` (all targets, `KINETRA_WARNINGS`): no warnings.
- `ctest --preset dev -j4 -R '^kinetra_'`: 918 of 918 passed, the `slow` suite included (about 33 s wall time).
- `ctest`-equivalent in Release (`headless`): `kinetra_avoidance_guarantee_property_tests`: 4 of 4 cases, 68 assertions, 13 s.
- External consumer built by hand against this checkout (`tests/consumer`, headless, Release): exits 0.
- `python3 tools/check_docs.py` passed. `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py` passed. `tools/check_copies.py --term collision-free --term AvoidanceGuarantee`: the remaining hits belong to other mechanisms (`priority_steer`, `tangent_steer`).
- Cost, scratch benchmark in Release (`headless`, `-O2`). A crowd of 48 agents (circles, boxes, turned boxes, polygons) among 6 walls, recorded under `hard` for 1,000 steps, then replayed: 48,000 calls with 23.5 neighbors each, `MixedPairs::shapes`, relative guards.

  | Mode | Instructions (callgrind, replay only) | Time per call (best of 21, three alternating rounds, one pinned core) |
  | --- | --- | --- |
  | `off` | 2.770 × 10^9 | 6.9 to 7.7 µs |
  | `off`, `Predicates::exact` | 2.780 × 10^9 (+0.4 %) | 6.1 to 7.8 µs |
  | `hard` | 3.468 × 10^9 (+25 %) | 8.2 to 10.2 µs |

  The clock on this machine is noisy, so the instruction count is the figure to trust. Most of the extra cost is GJK, plus the bounds and envelope of each neighbor; a cheap test against the neighbor's enclosing circle skips far ones first.
- CI pending.

## Review notes

- **The `off` path.** The two refactor commits move the old expressions into helpers (`checked_settings`, `soft_constraints`, `finished`, `solved`) in the same order. `solve` gets a count of leading planes it never relaxes, which is zero in `off`. The bit-for-bit hash run above confirms it.
- **The guarantee's preconditions** are in the contract of `avoid_collisions`. Every cooperative agent runs on one snapshot with the same `dt`, clearance, limits and braking deceleration. Each gets at least its `SweptNeighbors` partners. Each moves by exactly `position + velocity × dt` without turning. Noncooperative bodies are fixed or keep their velocity. The labs' integration (i4sim's motion step, Demo's `World::step`) is for steps 6 and 7.
- **The agent's own `cooperative` flag** is ignored for its own call: an agent that runs avoidance reaches as a cooperative one does. A body marked noncooperative that also runs avoidance is outside the guarantee: its neighbors assume it keeps its velocity.
- **A conservative stand-in plane.** Taking the fastest speed makes an agent approach a neighbor more slowly than the constraint allows; the final check never relies on it. A second solve at the speed found would tighten it (open point in the README).
- **Polygons** have at most 32 vertices, like `Body`, and are met as their enclosing circle in the ORCA planes and `first_contact`.
- **No issue opened**, as agreed: the open points are in the README.

---
_Generated by [Claude Code](https://claude.ai/code)_
