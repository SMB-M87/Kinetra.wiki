# feat(simulation): the step of a heading body

*Pull request [SMB-M87/Kinetra#251](https://github.com/SMB-M87/Kinetra/pull/251), merged 2026-12-09 from `evo/652-heading-body`.*

## Problem

Evo's `--movement body` ([SMB-M87/Kinetra-Lab#652](https://github.com/SMB-M87/Kinetra-Lab/issues/652), step 3) needs a body with momentum, a heading and a limited turn: a creature coasts and slows instead of stopping on a speed clip, a fast one curves wide and a slow one turns on the spot. The plan ([SMB-M87/Kinetra-Lab#677](https://github.com/SMB-M87/Kinetra-Lab/pull/677), step 2) puts the step of such a body in Kinetra, as a mechanism without a game rule; what sets its parameters from the genes stays Evo's.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A new type, not `Body` | `HeadingBody` (velocity, unit heading, angular velocity) in `kinetra/simulation/heading_body.h`, with `HeadingLimits` (forward and side drag, turn time, turn rate) and `HeadingCommand` (thrust, asked angular velocity) | `Body` is a collision body: a shape, a scalar angle that would need a sine and cosine per step, and isotropic damping in `integrate()`. `steering.h` only gives accelerations. A heading as a unit vector turns with a square root, and a mover of this kind carries no shape |
| Order of a step | Turn first (angular velocity, then heading), then the velocity in the new heading's frame | The drag then acts across the heading the body now has, which is what makes a keel hold a turn |
| Turn | `w' = (T w + dt a) / (T + dt)` with the ask `a` clamped to ±rate, then `w'` clamped too; `T = 0` takes the ask at once; heading `normalized(h + perpendicular(h) w' dt)` | The implicit lag is a weighted mean of the spin and the ask, so it never overshoots at any step. The second clamp holds a body whose limits shrank (a growing creature). An infinite ask means "turn as fast as you can", which an application that divides a sideways acceleration by a speed of zero gets |
| Drag | `v' = (v + a dt) / (1 + k dt)` per axis of the body's frame, as the decision row asks | Stable at any step, the top speed `thrust / forward_drag` as fixed point, and a part without thrust only shrinks. I tried the increment form `v + (a dt - k dt v) / (1 + k dt)`: it stalls just as far from the top speed in floats, so the plain form stays |
| "Exactly `push / k`" in floats | A body approaching the top speed stops within `1 + 1 / (k dt)` float steps of it; where `push / k` and the step are exact in floats (the test's 2, 0.5, 0.25) it is reached and held exactly | Once a step's change, `k dt` times the gap, is under half a float step, `v` stops changing. At Evo's tick, `k dt` of 0.05 to 0.2 is 6 to 21 float steps (about 1e-6 relative) |
| Out of line | `src/simulation/heading_body.cpp`, validated, throws `std::invalid_argument` | Kinetra's own flags (no fast-math, no FMA contraction on CI's targets) compile the float operations, not the caller's |
| Units | Any one length and time unit; Evo can pass `dt = 1` per tick | As `priority_steer` and `tangent_steer` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Full thrust reaches `push / k` | `kinetra_heading_body`: held exactly where exact in floats; from rest and from above within `1 + 1 / (k dt)` float steps, never above, at dt 1/60, 1 and 1000 | Targeted |
| No thrust: speed decays, never reverses | Speed nonincreasing and `dot(v', v) >= 0` at every step, straight and turning, at three step sizes | Targeted |
| Angular velocity within the turn rate | Never above the rate, always between the spin and the clamped ask, at three step sizes; a spin above shrunk limits is clamped; `T = 0` follows at once; `T` reaches `1 - 1/e` at `t = T` | Targeted |
| Stronger side drag slips less | Slip falls with side drag; steady slip `f w / k_s` | Targeted |
| Turn radius is speed over rate | Measured circle diameter / 2 within 0.2 % of speed / rate, at two rates and two thrusts; double speed, double radius | Targeted |
| Reverse at rest in bounded time | Half a turn within `pi / rate + T` (2 % margin) for three turn times and two rates | Targeted |
| Same bits on three compilers | Five recorded bit patterns after 240 steps of changing commands; CI's Ubuntu GCC, MSYS2 GCC and Clang | Full (CI) |

## What and why

Refs SMB-M87/Kinetra-Lab#652 (step 2 of 4; the issue lives in Lab and closes with its last step).

Adds `step_heading_body`, the step of a body that faces a heading under thrust along it, a turn that lags by a turn time and is limited by a turn rate, and linear drag that differs along and across the heading. Only `+ - * /` and `std::sqrt`: no trigonometry, `exp` or `pow`. Docs: the simulation README (structure, header table, *A body with a heading*, tests), the test map, and a row in the impact table (also added to the core row, since it reads `math.h`).

## Verification

- `cmake --preset dev`, `cmake --build build-dev -j8`: the whole dev build, warning-free.
- `ctest --test-dir build-dev -R '^kinetra_(heading_body|slot_tracking):'`: 15/15 passed.
- The test file and `heading_body.cpp` built and run with `clang++ -std=c++20` at `-O0` and `-O2`: all assertions pass, recorded bits included; `clang++ -fsyntax-only -Werror -Wall -Wextra -Wshadow -Wconversion -Wsign-conversion` from `compile_commands.json`: clean.
- `clang-format` 23.1.5 `--dry-run --Werror` on the three new files: clean.
- `python3 tools/check_docs.py`: all links resolve. `python3 -B -m unittest discover -s tools/tests`: 93 tests OK.
- MSYS2 GCC and Clang: by CI's gate.

## Review notes

- Look at the float wording of the top speed (the *Decisions* row above): the decision row in Lab says "reaches the top speed exactly"; in floats it is exact only as a fixed point, and the approach stops within `1 + 1 / (k dt)` float steps.
- The conversion of a brain's sideways acceleration to an asked turn (`a_left / speed`, clamped by the rate) is Evo's (step 3), not here: `HeadingCommand::turn` is an angular velocity and accepts ±infinity, but not NaN (0 / 0 at rest without an ask; Evo should pass 0 then).
- The heading turns by `atan(w dt)` per step, just under `w dt`; a test of the radius at large `w dt` would see it.

**For the next worker**

- Lab's API (issues, PRs) is not reachable from this session's `gh`; the plan was read from Lab's wiki clone (`https://github.com/SMB-M87/Kinetra-Lab.wiki.git`, `design/2026-12/...677...`) and `labs/evo/decisions.md` from raw.githubusercontent.com.
- doctest's `MESSAGE` prints no `std::hexfloat`; to record bits, let a `CHECK(bits(x) == 0u)` fail and read the decimal value.
- Implicit steps stall in floats once `k dt × gap` is under half a float step; don't test convergence with a relative 1e-6 at small `k dt`.
- Step 3 calls `step_heading_body(body, {thrust, turn}, limits, 1)` per tick; `HeadingBody::heading` must be a unit vector (Evo's stored facing), velocity world-frame, and the position update (`advance`) stays Evo's.

Sessions: https://claude.ai/code/session_01X7aQDGDuapGxQEqHedUtTY

---
_Generated by [Claude Code](https://claude.ai/code)_
