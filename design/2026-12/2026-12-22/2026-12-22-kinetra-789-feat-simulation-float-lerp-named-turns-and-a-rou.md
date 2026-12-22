# feat(simulation): float lerp, named turns and a rounded ridge

*Pull request [SMB-M87/Kinetra#789](https://github.com/SMB-M87/Kinetra/pull/789), merged 2026-12-22 from `ext/767-lerp-turns-profile`.*

## Problem

Kinetra-Lab's skatepark works around three things the engine does not offer: a blend of two floats, a quarter turn with a name, and a solid with rounded edges in its profile (`build_speed_bump` finds where two arcs touch and cuts the crest into 12 layers by hand).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Blend of two floats | `kinetra::lerp(float, float, float)`, which is `std::lerp` | Gives both ends exactly and never leaves them between 0 and 1; plain arithmetic, so no C library function that rounds differently |
| Named turns | `quarter_turn` and `half_turn` in `math.h` | `quarter_turn` equals `asin(1)` bit for bit, so the lab's shapes do not move |
| Profile: a function or a new kind of solid | A function, `rounded_ridge(RidgeSize)`, that returns existing solids | A new kind would need its own nearest point, ray and mesh; the existing `Curve` already gives an exact round foot |
| Flank between foot and crest | The straight line that touches both arcs; without room for it, the arcs touch each other | No corner and no step at any size |
| Radii that do not fit | Made as wide as fits, as the lab does | A caller asks for "as round as possible" with a large number |
| Steep ridge (higher than `half_run`) | The feet leave a column as wide as the crest, never thinner than `Block` can build | With a crest radius of 0 the feet would meet and nothing would carry the ridge to its height (found by the tester) |
| Crest layers | 12 unless asked, fewer where a layer would be thinner than `Block` can tell apart | Otherwise `Block` throws on a wide ridge with a small crest |

**Where the shape differs from the lab's `build_speed_bump`.** Compared at 20,000 random sizes within the lab's limits, 200 points each:

- The reference park's bump: difference 9e-8, which is rounding, and the same 15 solids.
- Where the two arcs touch and the bump is no higher than half its length (7,181 sizes): the same, beyond rounding none.
- Elsewhere it differs on purpose, because the lab's shape is wrong there: at 5,094 sizes it stands more than 1 mm higher than its own `height` (the foot's arc climbs past the crest), and at others it has a corner at the foot or leans over it.
- The lab's version throws at 2,020 of the sizes (`Block` refuses a too thin layer); this one at none.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `lerp` gives its ends exactly | Pairs of very different size and sign, both ends and 1,001 steps between | Targeted |
| The turns are what the lab wrote | `quarter_turn == asin(1)` | Targeted |
| The ridge follows both arcs, at three scales | Points on the ideal arcs against the nearest surface | Targeted |
| The flank touches both arcs; a high ridge never leans over | Points on the tangent; distance beside an upright side | Targeted |
| The flattest sizes are refused or reach their height | 20,000 sizes around the limit, the reviewer's three included | Targeted |
| Any sensible size builds, reaches its height and only narrows upward | 300 random sizes from centimetres to hundreds of metres | Targeted |

## What and why

Closes #767

The engine side of the issue: its first two points under *Wanted*. The third, the lab using them and Lab's `check_math.py` finding the short forms, is split off as SMB-M87/Kinetra-Lab#1414.

What a reader must learn: `lerp` also blends two numbers, exactly at its ends; `quarter_turn` and `half_turn` exist; and `rounded_ridge` (`kinetra/simulation/rounded_ridge.h`) makes a speed bump or a rounded wedge from its sizes. The ridge runs across x, is as wide as `width` along y, centred on the origin, and stands on z = 0. A foot radius of 0 gives no feet, a crest radius of 0 a sharp top.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

A step of the train `integration/skatepark-engine`, so CI runs only the light checks here. The local run below is on the branch with the train's head 799c9187 (SMB-M87/Kinetra#785, #794 and #797) merged in:

- `cmake --build --preset dev`: no warnings; `ctest --preset dev-fast`: 2481 of 2481, the tester's 7 tests included.
- `cmake --build --preset graphics`: no warnings; `ctest --preset graphics -L graphics`: 348 of 348.
- `clang++ -fsyntax-only` with the shared warnings on every `.cpp` that differs from `main`, except `web_smoke.cpp`, which needs a browser header; `clang-format` 23.1.5, `check_comments.py`, `check_copies.py`, `check_docs.py`: clean.
- `python3 -B -m unittest discover -s tools/tests`: all pass.
- CI's full round, before the branch became a step of the train, was green on bdc1db59 (Linux, both Windows jobs, web, Lab). The ridge changed after that.
- Not run on the current head: Windows, web and Lab's build; the train's round does that.

Three tests had a `half_turn` of their own that clashed with the new constant: `runtime_tests.cpp` (CI's CLANG64 job found it) and, on the train, `cast_shadows_tests.cpp` and `surface_materials_tests.cpp` (found by building the merged tree). All use the constant now.

## Review notes

### For the next worker

- `half_turn` and `quarter_turn` are now names in `kinetra`: a file with `using namespace kinetra` and a constant of that name no longer compiles. Use the engine's.
- SMB-M87/Kinetra-Lab#1414: call `rounded_ridge` with half of the part's length as `half_run`, then give each solid's `shape()` and `pose()` to `Builder::add`. The reference park's bump keeps its shape up to rounding (9e-8); a user's bump with a small foot radius, or higher than half its length, changes as described above.
- `Block` refuses layers thinner than about 1e-5 of its longest side, so its width counts too.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCSLqMtH3n6KXd5MVv) · [tester](https://claude.ai/code/session_01X7aQDCiHGzu9BvWcr4YTKa) · [reviewer](https://claude.ai/code/session_01X7aQDFLAbcGeRDyNDZi5Y3) · [orchestrator](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 77.7k tokens written (≈ 120 pages) · 27.6M read · $9.05 at 2026-12 prices, 20:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCSLqMtH3n6KXd5MVv","role":"worker","written":77744,"read":27576484,"usd":9.05,"model":"opus","at":"2026-12-22T20:30:32Z"} -->

https://claude.ai/code/session_01X7aQDCSLqMtH3n6KXd5MVv

---
_Generated by [Claude Code](https://claude.ai/code)_
