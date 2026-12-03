# feat(simulation): rounding guards relative to their magnitudes behind ToleranceMode

*Pull request [SMB-M87/Kinetra#178](https://github.com/SMB-M87/Kinetra/pull/178), merged 2026-12-03 from `feat/relative-rounding-guards`.*

Step 3 of Optimization 2 ([Kinetra-Lab #244](https://github.com/SMB-M87/Kinetra-Lab/issues/244)), Kinetra's part. The plan, its decisions and this step's acceptance are in the design [the numerical foundation](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#plan-in-pull-requests): D7 (rounding guards relative to the magnitudes they compare, derived in Kinetra; model thresholds stay absolute parameters) and D10 (every behavior change lands switched off; one re-recording at the end, step 11).

## What and why

R1–R7 made every world-unit threshold a named parameter that a caller scales with its scene. Some of them only guard against rounding; at i4sim's millimetre speeds the avoidance tolerance of 10^-6 is below the rounding of a candidate on a disc, so acceptance turns on rounding unless the caller scales it. This adds the switch of step 3:

- `ToleranceMode { absolute, relative }` and `rounding_guard(k, M)` (`k` float epsilons times `M`) in `math.h`.
- A `tolerances` field, default `absolute`, on `ContactSettings` (coincident distance, clip depth, both floors), `AvoidanceSettings` (velocity, disc line and feasibility tolerances), `Steering` (minimum avoidance and parallel speeds) and `TangentSteering` (degenerate distance). `absolute` reads the fields as today; `relative` derives each guard from what it compares (a contact pair's coordinates and bounding radii; the solver's speed `max(max_speed, max_acceleration · dt, |preferred|, |velocity|)`, squared for the disc line; the speeds or coordinates a steering guard compares), ignores the fields, and drops the floors.
- `clear_box_move(center, obstacle, move, extent, gap)`: the flush derived from both centers (2 epsilons of the largest coordinate), for i4sim's `flush_mm`.
- Model thresholds (penetration slop, bounce speed, push range and normal distance, push gain, least slowing radius, route lookahead) are unchanged in both modes.

With the switch off this is a refactor: no result changes.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the switch lives | One `tolerances` field per settings struct with guards, as `MixedPairs` and `PreferredVelocity` are; validated | No global state; Lab's `NumericsSettings::relativeGuards` sets it on the structs it passes. Removed with the guard fields in step 11 |
| The factor `k` of each guard | The largest power of two whose guard in the default scene stays within today's absolute default: contacts 8 and 64, avoidance 2, 0.5 and 16, steering 16 and 1, tangent 64, flush 2 | The design asks for the smallest `k` that keeps the contract cases. Measured with every default flipped to `relative`: the avoidance velocity and feasibility tolerances need ≥ 0.5, no other guard is constrained by any case (0 passes). The rule above keeps a scene of about a unit deciding as before with that margin. **Open for the user**, see review notes |
| `clear_box_move`'s flush | A new overload on both centers, not a mode argument | The rounding of an offset is relative to the coordinates it was taken from, which the offset no longer carries |
| Testing the relation with the switch on | The two scaling suites build a second time (`kinetra_scaling_*_relative`, `KINETRA_SCALING_RELATIVE_GUARDS`) with every guard relative and left unscaled | Every existing case proves scaling without a guard scaled, with no duplicated case |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Off is a refactor | Every Kinetra suite unchanged and green; Lab goldens and the three standard experiments equal their recordings | Full |
| On, scaling is exact without the guards scaled | `kinetra_scaling_bodies_relative`, `kinetra_scaling_motion_relative` at ×¼, ×8, ×1024 | Targeted |
| On, avoidance at millimetre speeds and at 200 and 1600 steps per second | `relative rounding guards decide a reciprocal crowd alike at every scale and step`: bit for bit to ×1024 (over 2,000 units per second) at both rates; the absolute guards left unscaled at ×1024 part the runs | Targeted |
| Derived flush | `a clear box move between two centers takes the rounding of their coordinates as flush`: one and two roundings inside at 131,072 mm slide as flush, four do not, the origin has a tiny flush | Targeted |
| Unknown mode | Rejected by contacts, `World::step`, `reciprocal_steer` (both structs) and `tangent_steer` | Targeted |

## Verification

- Kinetra, `cmake --workflow --preset headless` equivalent (`cmake --build --preset headless`, `ctest --preset headless`): 760 of 760 pass, among them the new `kinetra_scaling_bodies_relative` and `kinetra_scaling_motion_relative`; with the switch off every earlier case passes unchanged.
- GCC and Clang with `KINETRA_WARNINGS` and `KINETRA_WARNINGS_AS_ERRORS`, the simulation library and every changed suite: no warning; the scaling, relative scaling and box-move suites pass under Clang too.
- Experiment for the factors (not committed): every `tolerances` default flipped to `relative`, the whole suite run. Only `the feasibility tolerance decides feasibility …` fails, which tests the absolute field itself. With all factors 0 the avoidance and reciprocal cases fail (11 cases); the velocity and feasibility factors need ≥ 0.5, the disc line and every contact, steering and tangent guard none.
- Lab (main with `external/Kinetra` at this branch, local): `cmake --preset headless`, `cmake --build --preset headless` without an error or warning; `ctest --preset headless`: 631 of 631 pass, every golden unedited. `kinetra_bench run labs/<lab>/experiments/standard.json --events --recorded labs/<lab>/experiments/standard.recording.csv` ends with *Every run equals the recording* for i4sim, Demo and Dotio.
- CI: pending.

## Review notes

- **Open for the user: the factor rule.** The design says each `k` is "the smallest value that keeps the existing contract cases and scaling suites". Measured, that is 0.5 for two avoidance guards and 0 for the other seven, which would turn most guards off. This pull request takes the largest power of two within today's default at the default scene instead (so a unit-scale scene decides as before, and the two constrained guards have a margin of 4 and 32). Lab's step 4 measures the effect on i4sim and Demo ("equivalent to off").
- **Open for the user: i4sim's other guards.** The design's table names `flush_mm`, `border_gap_mm` and `same_point_mm` as rounding guards in Lab. This pull request gives `clear_box_move` a derived flush; `border_gap_mm` (0.001 mm, "twice the rounding of a position", passed as `gap`) and `same_point_mm` (0.05 mm distance comparisons in Lab) have no Kinetra function to derive them in. Whether step 4 keeps them as model thresholds or derives them is a decision for step 4.
- With `relative`, `clear_box_move`'s derived flush at a coordinate of 10^4 mm is about 0.0024 mm, larger than i4sim's `border_gap_mm` of 0.001 mm: a box a rounding inside a border slides along instead of keeping the border gap. That is the guard's intent, but it meets the border gap question above.
- The steering guards compare with `<=` in `relative` mode, so a guard of zero (an agent with no speed at all) still treats an exact zero as standing or parallel, as the absolute defaults did; `absolute` keeps `<`.
- Merge: before Lab's step 4, which records this pull request's merge on Kinetra `main`.

https://claude.ai/code/session_01PNJvEnacRFywiXdq3tpZBj

---
_Generated by [Claude Code](https://claude.ai/code)_
