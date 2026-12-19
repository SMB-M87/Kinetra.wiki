# docs(wiki): navigation avoidance, passing and stall remedies (#440 step 6)

*Pull request [SMB-M87/Kinetra#510](https://github.com/SMB-M87/Kinetra/pull/510), merged 2026-12-19 from `docs/440-6-navigation-avoidance`.*

## What and why

Part of #440, step 6 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): navigation, avoidance and passing. The raw comments of avoidance, the guarantee, `steer`, passing, the coordinator, the stall detector, progress windows, right of way and making way are on `Engine-navigation` now, and their raw files and `names.md` blocks are gone.

- New section **Seek and avoid steering**: `steer`'s contract, defaults, rounding guards and *Throws and edge cases*, and the whole `steer` avoidance text that sat under *Weighted grids* (step 5's hand-over), its 13 overlong paragraphs split into *The bounded escape, part by part*, *Why each part* and *Time constant and parts*.
- **Guaranteed avoidance** moved here from `Engine-simulation` (choice 2), with *When it holds*; `Engine-simulation` keeps a one-line pointer, and the links in `Engine-math-physics` and `moved/Simulation` follow.
- *Throws and edge cases* lists, in #506's form, for avoidance, `steer`, the passing coordinator, the stall detector, progress windows, right of way and making way; a short *Stored state* section holds the shared `store_state`/`restore_state` contract once.
- Two diagrams: the passing coordinator's step as a sequence, a stall observation as a state diagram.
- *Predictive passing*, *Stall detection*, *Right of way* and *Making way* were hard-wrapped; they are rewritten one paragraph per line. Every paragraph on `Engine-navigation` is now under 1,000 characters, *Verification* included (one paragraph per suite).

## Decisions

Per raw file, what moved where and what was dropped:

| Raw file | Moved to | Dropped, why |
| --- | --- | --- |
| `inc/simulation/avoidance.h` (203) | *Reciprocal local avoidance*, *Guaranteed avoidance*: envelopes, settings, defaults, units, polygon range, `guarantee_bounds`, `first_contact`, mutations, throws | Nothing of the contract |
| `src/simulation/avoidance.cpp` (165) | Relative-guard epsilons and why 4; why the passing bias; opposite sides on a tie | Solver internals (disc projection, slab test, rounded polygon helpers, error bounds of `allowed`): they restate the code |
| `inc/simulation/detail/avoidance_guarantee.h` (48), `src/simulation/avoidance_guarantee.cpp` (107) | *Guaranteed avoidance*: braking model, split by lower id, split direction, cooperative reach, dip, guard | GJK loop, profile algebra, float-box rounding: internal, restate the code |
| `inc/simulation/encounter.h` (8) | *Throws and edge cases* of avoidance | – |
| `inc/simulation/steering.h` (315), `src/simulation/steering.cpp` (386) | *Seek and avoid steering* (all parts and whys), `priority_steer`/`tangent_steer` ranges and `longest_prediction_steps` under *Weighted grids*, `reciprocal_steer` | Helper-by-helper descriptions (`ray_box`, `nearest_face` tie, `past_face` mechanics, `bounds_distance`): restate the code |
| `inc/simulation/passing.h` (34), `src/simulation/passing.cpp` (8) | *Predictive passing*: margins, candidates, guard, −0.8 cosine and quarter-speed rule | – |
| `inc/simulation/passing_coordinator.h` (140), `src/simulation/passing_coordinator.cpp` (42) | *Passing coordinator*, *Moving the origin*: states, tuning ranges, outcomes, retry, grid scan, ids, who passes | Private fields (`Plan`, `Neighbors`): internal |
| `inc/simulation/stall_detector.h` (140), `src/simulation/stall_detector.cpp` (47) | *Stall detection*: states, observation, diagnosis order, tuning ranges, progress-only path, throws | Track fields: internal |
| `inc/simulation/progress_windows.h` (58), `src/simulation/progress_windows.cpp` (10) | *Waiting by displacement* | Track fields: internal |
| `inc/simulation/right_of_way.h` (50), `src/simulation/right_of_way.cpp` (15) | *Right of way* | – |
| `inc/simulation/make_way.h` (54), `src/simulation/make_way.cpp` (4) | *Making way*: settings, outcomes, `MakeWayWorld` duties | – |

**Audit (term b).** A subagent listed 46 facts it could not find on a page. Added: 43 (the six `restore_state` throws as one *Stored state* section). Not added, as they restate private code: the range of `detail::HardConstraint::margin`, float bounds rounded outward, and `nearest_face`'s tie.

**Newcomer check (term c).** Two gaps, both answered in a follow-up commit: the guarantee's preconditions on step and speed, and who passes within a plan.

## Verification

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki-6` (from a `main` checkout): all links resolve in 57 wiki pages.
- `python3 -B -m unittest discover -s tools/tests`: 525 tests OK.
- No line of `.docs-baseline` belonged to this step's pages.
- Diagrams checked against the code: the sequence against `PassingCoordinator::step`, `advance` and `form` in `src/simulation/passing_coordinator.cpp`; the state diagram against `watched`, `Track::restarts`, `Track::starts_episode` and `advance` in `src/simulation/stall_detector.cpp`.
- Risk level: Docs (docs-only, against `wiki`).

Size: 4 pages touched (`Engine-navigation` +363/−~100, `Engine-simulation`, `Engine-math-physics`, `moved/Simulation`), 19 raw files consumed (1,834 comments), 15 `names.md` blocks.

## Review notes

Audit: 46 found, 43 added, 209k tokens (Agent total). Newcomer check: 87k tokens (Agent total, sonnet), 2 gaps, both fixed.

### For the next worker

- Step 7: Lab's pages that link `Engine-simulation#guaranteed-avoidance`, if any, need `Engine-navigation#guaranteed-avoidance`; Kinetra's are fixed.
- Paragraph length: a line count misleads on hard-wrapped sections; count per paragraph. `Engine-navigation` now has none over 1,000 characters (`any_angle_path` under *Weighted grids* was split too).
- The audit read 175 kB of condensed raw (a script: one line per comment plus its code line) at 209k tokens; ask it for missing contracts only, and expect a third of its list to be internals.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkGp3p7jgq4eG2LJ2v) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
