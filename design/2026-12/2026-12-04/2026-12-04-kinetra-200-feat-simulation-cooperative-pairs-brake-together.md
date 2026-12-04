# feat(simulation): cooperative pairs brake together under the avoidance guarantee

*Pull request [SMB-M87/Kinetra#200](https://github.com/SMB-M87/Kinetra/pull/200), merged 2026-12-04 from `feat/braking-trajectories`.*

## Problem

`AvoidanceGuarantee::hard` (#197) keeps every pair apart by construction, but Demo measured it against its scenarios (Kinetra-Lab #442) and it misses the acceptance of Kinetra-Lab #245 (Optimization 3): legs per minute fall 29.7 % (Swarm −61 %, Circle −31 %) where at most 1 % is allowed. Demo traced three causes:

1. **Disjoint braking regions.** Each pair kept its envelopes, swept along their whole stopping distances, apart. A follower behind an equally fast leader then keeps `2r + v²/(2a) + v dt + clearance`: about 1.30 at 2.8 u/s and 1.65 at 4 u/s, where Swarm's slots lie about 1.06 apart. Braking equally hard, `2r + clearance` (0.95) would do.
2. **Terrain.** Agents on a route bounced off walls and fell outside the guarantee; Demo then put the terrain into every agent's avoidance, whose ORCA planes cost legs in Maze.
3. **Integration.** `World::step` moves a body by `v dt + ¾ a dt²` over its two substeps, not by `v' dt = v dt + a dt²`: about 2·10⁻⁴ further per braking tick than the guarantee computed with.

Goals: a hard guarantee that lets a cooperative pair brake together; terrain that counts for the hard constraints only; the guarantee computed with World's own displacement; the default `off` unchanged bit for bit. Non-goals: the scenario fixes in Lab (Swarm's overlapping start), `steer()` (another session works there), turning bodies.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Cooperative pairs (1) | Simultaneous braking trajectories: both brake at the same time, each with its own braking deceleration; the trajectories may never come within the clearance | The user's assignment; braking stays admitted (D2 A) |
| Noncooperative or fixed bodies | Unchanged in kind: the body keeps its velocity or stands still, against the agent's braking region (D1 A) | The user's assignment; an adversary cannot brake for the agent |
| Terrain (2) | `AvoidanceAgent::hard_only`: a neighbor that adds its hard constraint and no ORCA plane nor passing preference; with `off` it has no effect | The user's assignment; routes along walls cost no legs |
| Integration (3) | `AvoidanceSettings::displacement` (`StepDisplacement::end_velocity`, the default and the old model, or `world_step`), with `world_step_position()` in `physics.h`, derived from the substep count `World::step` itself uses (`world_step_substeps`); World's own integration is unchanged | The user's assignment: compute with a function World also uses |

How it works (`src/simulation/avoidance_guarantee.cpp`):

- **Braking is the caller's update repeated.** Each update takes `b dt` off the speed (or the rest) and moves as `displacement` says: `(v + share (v' − v)) dt`, `share` 1 or ¾. A body's *braking trajectory*, its distance after update `k`, is a quadratic in `k` until the speed runs out, then constant. Braking in this update keeps a body on its own braking trajectory exactly, so every constraint admits braking.
- **The cooperative split.** The relative position of the pair after each update, `offset + d₂F₂(k) − d₁F₁(k)`, is piecewise quadratic in `k`. Its support along a direction is decided by a few values (the ends of each piece and the integers beside its vertex), so a 2D GJK in double runs on the hull of all those positions against the Minkowski difference of the envelopes. The least gap along GJK's direction over all updates is then exact; each side keeps its *lead* on its own braking trajectory, at the end of every update `k ≥ 1`, within half of what lies beyond the clearance. If any fixed direction keeps every update's gap at least the clearance, GJK's does: a pair kept apart along last update's direction is found within the guarantee again (the induction).
- **What a follower needs.** Keeping speed instead of braking puts a body `v dt` ahead of its braking trajectory. Since the leader may brake, the follower needs that much of its half: `2r + clearance + 2 v dt` ≈ 1.02 at 4 u/s and 120 tps, inside Swarm's 1.06.
- **World's bent path.** With `world_step` the relative velocity changes between substeps, so a gap can dip within the update below its value at both ends, by at most `max_acceleration dt² / 4`; the split, the guaranteed test and `guarantee_bounds` keep that dip beyond the clearance (zero with `end_velocity`).
- **The check uses the caller's float update.** A result is checked against the hard constraints with its update computed exactly as the caller rounds it (`position + v' dt`, or `world_step_position`). Without it, a pair held at no room was carried closer by rounding at every update, where an agent far from the origin moves less per update than its coordinates resolve (the property suite found such a pair at scale 1024).
- **Solver.** Unchanged in kind: a plane per hard constraint (its last update's bound at the fastest speed, lowered to keep braking on its side), never relaxed; the ORCA planes relaxed only; the result checked against the constraints and bisected toward braking.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Hard guarantee, both integrations | Property suite of #197 (10⁶ updates, steps 1/20 to 1/1000, scales ¼ to 1024): no pair below the clearance, none unguarded, crowds moving; again with `world_step`, agents moved by `world_step_position` | `kinetra_avoidance_guarantee_property` (slow) |
| A column of cooperative followers at slot 1.06 and 4 u/s keeps driving | New test: six agents, Demo's settings, 3 s: speed along the column above 0.99 × 4, spacing below 1.1, never within the clearance | `kinetra_avoidance_guarantee` |
| Tick 202 of Swarm seed 22 | New test with Demo's exact state: no binding hard constraint, result identical to `off` with exact signs, at three preferred speeds | `kinetra_avoidance_guarantee` |
| Hard-only terrain | New test: no ORCA plane beside a wall, no effect with `off`, still kept clear head-on | `kinetra_avoidance_guarantee` |
| World's displacement | New test: `world_step_position` equals `World::step` bit for bit; a head-on pair moved by a real `World` stops at the clearance | `kinetra_avoidance_guarantee` |
| `off` bit for bit | The avoidance, steering, scaling and behavior suites unchanged | Targeted |
| Cost against #197 | Callgrind, instructions inside `avoid_collisions` | Measured |

## What and why

A cooperative pair under `AvoidanceGuarantee::hard` now brakes together: hard constraints on simultaneous braking trajectories replace the disjoint braking regions, so a follower keeps about `2r + clearance + 2 v dt` instead of `2r + v²/(2a) + v dt + clearance`. A noncooperative or fixed body keeps the old conservative regions. `AvoidanceAgent::hard_only` lets terrain count for the hard constraints only, and `AvoidanceSettings::displacement` with `world_step_position()` lets the guarantee compute with World's own integration. Contracts in `avoidance.h`, `physics.h`, `broad_phase.h`; the module README's *Guaranteed avoidance*, `docs/engine/navigation.md` and the test map follow. For Kinetra-Lab #245 (Optimization 3); Demo follows in Lab with `displacement = world_step` and its walls `hard_only`.

## Verification

- Release (`headless` preset): `ctest -R '^kinetra_(avoidance|avoidance_guarantee|avoidance_guarantee_property|avoidance_shapes|behavior|broad_phase|convergence|polygons|reciprocal_steering|scaling_bodies|scaling_bodies_relative|scaling_motion|scaling_motion_relative|weighted_navigation|world_handles|world_sleep):'`: 100 % of 401 passed; after merging `origin/main` (#199) the impact row's 385 passed again.
- Debug with `KINETRA_WARNINGS_AS_ERRORS` (`dev` preset): the library, `kinetra_avoidance_guarantee_tests` and `kinetra_avoidance_tests` build without warnings; the contract suite passes.
- `tests/consumer/main.cpp` compiles against the headers (`g++ -fsyntax-only`); CI builds and runs it.
- `python3 tools/check_docs.py`: all links resolve.
- Failure evidence for the new tests, the same scenarios on `main` (#197): the column brakes to 1.35 u/s along it with spacing up to 1.77 (new: at least 3.995 u/s); the follower of tick 202 is bound by the leader (`binding` = 1) and slower than without the guarantee (new: unbound, identical to `off`).
- The integration matters: a crowd moved by `world_step_position` while the guarantee computes with `end_velocity` left pairs outside the guarantee (10 pair-updates in one of six runs of 3,125 updates; 11,004 at a step of 1/20 at an earlier state of this branch, before the check of the float update).
- Property suite travel shares (distance over full speed) stay comparable to #197 on its random-goal crowds: per step size 1/20, 1/60, 1/240, 1/1000, the mean of four scales was 0.23, 0.40, 0.61, 0.75 on `main` and 0.20, 0.42, 0.60, 0.76 now; with `world_step` 0.16, 0.48, 0.63, 0.76. These crowds cross rather than follow, so they gain little; one `world_step` run at 1/20 travels 0.116, close to the suite's 0.1.

**Cost against #197**, callgrind instructions inside `avoid_collisions`, random crowd of 48 agents among walls, 300 updates (14,400 calls):

| Run | #197 | Now, `end_velocity` | Now, `world_step` | `off` |
| --- | --- | --- | --- | --- |
| Seed 7, dt 1/60 | 110.8k per call | 115.5k (+4.2 %) | 114.5k (+3.3 %) | 92.3k |
| Seed 8, dt 1/120 | 112.4k per call | 119.1k (+6.0 %) | 119.9k (+6.6 %) | 98.3k |

The guarantee now costs 21 to 25 % more than `off` (#197: 14 to 20 %), most of it GJK and the bounds of each neighbor; the property suite takes 8.8 s per displacement in Release (#197: 8.3 s).

## Review notes

- **Rounding.** The check of the float update closes the per-update rounding of the agent's own move. A `World` body whose step a contact event elsewhere splits rounds in other pieces than `world_step_position`; the rounding guard covers that for one update (open point in the README).
- **The dip** is a bound on the bent path of `world_step`, `max_acceleration dt² / 4` (2·10⁻⁴ at 120 tps); it widens the clearance the split keeps by that much.
- **One braking deceleration.** The math takes each body's own braking profile; the settings still hold one `braking_deceleration`, the same for every agent of a snapshot, as the guarantee requires.
- **The plane** for a trajectory constraint bounds its last update; where an earlier update dominates, the exact check and the bisection toward braking decide, as for #197.
- Open points kept in the README: turning bodies, the conservative fastest-speed plane.

---
_Generated by [Claude Code](https://claude.ai/code)_
