# feat(simulation): a body that rolls on four wheels

*Pull request [SMB-M87/Kinetra#746](https://github.com/SMB-M87/Kinetra/pull/746), merged 2026-12-22 from `ext/221-rolling-body`.*

## Problem

The scene of step K2 answers where a surface is, but nothing in Kinetra rides on it. The plan ([SMB-M87/Kinetra-Lab#1295](https://github.com/SMB-M87/Kinetra-Lab/pull/1295), step K3) needs a body on four wheels that keeps its speed through curves, steers by leaning, can move its weight, jump, land, fall and slide along an edge, and repeats exactly.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Model | One rigid body around its center of mass; two axles with two wheels each, which pivot along with the ground | Both wheels of an axle stay down on a twisted surface, and the pivot is the lean that steers |
| Keeping speed in a curve | Half of each contact's push at the start of the step, along the old surface, and half at the end, along the new one | Turning costs no energy to second order; cutting the velocity at each contact loses 18% of height in the plan's measurement |
| Where the surface bends at a line inside one field | The push before the line lifts by half the angle, only for the speed across it | A field calls such a line smooth; lifting by the whole angle gave up to 0.6 m of height for free |
| Where that applies | Only when the contact was there already and one side of the turn is smooth. At an edge, a flat side or a landing the part into the surface is lost | The plan's rule |
| Sideways grip | The same impulse twice around the middle direction of the step, within the friction limit | A turn costs no speed until the wheels slip |
| Moved weight | The center of mass moves over the wheels with a given speed and acceleration | Pump and jump follow from it; neither is a case in the code |
| Help for balance | Pitch: one axle may pull while the other pushes harder, up to the setting. Roll: a torque up to the setting | A pair of forces at the wheels does no work. An earlier version with a free pitch torque gained up to 0.6 m of height in the bowl, so it is gone |
| Help for landing | A limited torque toward the surface the fall leads to, and toward the course | At zero nothing is computed and the ride is strict |
| Fast moves | The wheels and the weight are swept; at a hit the step is split, at most 8 parts | A wheel at 30 m/s does not pass a thin wall |
| State | `RollingState`, a plain value with `store`, `restored` and `fingerprint` | A copy goes on exactly as the original |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Speed down a slope as computed by hand | Three slopes, with and without drag | Targeted |
| At most 1% of height lost after six turns in the bowl | The compact body from 1.0, 1.4 and 1.6 m, the default one with help from 1.0 and 1.4 m; also crossing the bowl at an angle | Targeted |
| Rest on a slope with the brake on | 10 s within 1 mm; without it the body rolls away | Targeted |
| Turning circle | Against wheelbase, steering and lean, forward and backward | Targeted |
| No energy without a push | 60 strict rides through a park with `lean_rate` 0: nothing gained. At the default `lean_rate`, 180 rides with a lean of -0.3, 0 and 0.3: less than 0.3 m of height | Targeted |
| No energy from a crease in a field | 1,200 strict rides from flat onto slopes of 10 to 30 degrees, straight and askew: less than 0.02 m of height | Targeted |
| A body with speed moves, also in a narrowing gap | 144 setups between two walls and 126 with an opening narrower than the body; every random ride checks it too | Targeted |
| Slides hold | On a square rail turned up to 0.4 rad, and on a block with a lean to both sides | Targeted |
| 10,000 random rides finite and outside the concrete | Property suite, labelled `slow` | Targeted |
| The same ride everywhere | One fingerprint in every CI build | Full |
| Save and go on | 12 rides stored halfway, compared step by step | Targeted |

## What and why

Part of #221

`include/kinetra/simulation/rolling_body.h` adds `RollingBody`: settings, controls per step and a state. It knows wheels, grip, lean, a movable weight and an edge to slide on, and no word about skating. A reader must learn that Kinetra now also moves a body in 3D, and how a contact turns the velocity in a hollow but costs speed at an edge.

A separate commit adds the two tests that K2's review left open: each fails when its accuracy step in `solid_scene.cpp` is taken out, and only that one does.

## Verification

Risk level: Full (a new public header and `CMakeLists.txt`, Kinetra's verify table)

| Command | Result |
| --- | --- |
| `ctest --preset dev -j4 -R '^kinetra_(rolling_body\|rolling_body_property\|solid_scene):'` | 96 of 96 passed on 085c0cc9, the tester's 18 cases and the 10,000 rides included |
| `ctest --preset dev-fast -j4 -R '^kinetra_(rolling_body\|solid_scene\|solid3\|quaternion\|random\|snapshot\|surface_mesh):'`, after merging K2 and K4, which change no file of the rolling body | 217 of 217 passed |
| 50,000 more random rides of 1 s, other seeds, `g++ -O2`, on 18ff9707, 20,000 on 2b37bf9a and 20,000 on 085c0cc9 | None left the free space or stood still at speed |
| `rolling_body_tests.cpp` with address and undefined-behavior sanitizers, on 18ff9707, without the fingerprint case | 38 cases passed |
| `rolling_body_tests.cpp` with `clang++ -O2`, on 085c0cc9 | 42 cases passed, the same fingerprint as GCC |
| `clang++` and `g++` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the new and changed files | Clean |
| `g++ -fsyntax-only -include kinetra/simulation/rolling_body.h` on every existing test but the browser one | Only `normalized({})` in `navigation_tests.cpp` is ambiguous, as before |
| `python3 -B -m unittest discover -s tools/tests` | 721 run, 1 skipped, none failed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, clang-format 23.1.5 | Clean |
| Windows (both compilers), web build | Only in CI |

Height at the turns in the bowl, without friction, weight 0.5 m up:

| Body | From 1.0 m | From 1.4 m | From 1.6 m |
| --- | --- | --- | --- |
| Compact (inertia 2), strict | under 0.1% lost | under 0.1% | under 0.1% |
| Compact, help 300 | under 0.1% | under 0.1% | 0.9% |
| Default (inertia 4), help 300 | under 0.1% | under 0.1% | 1.8% |
| Default, strict | under 0.1% | 0.4% | 5.6% |

So the plan's 1% holds up to 1.4 m for every body here, and from 1.6 m only for the compact one. In the runs that lose height the wheels leave the ground for part of the ride, and a landing costs speed; the tests hold the compact body to the 1%.

A step costs about 8 µs on average in the test park, `g++ -O2` on a shared cloud container; the review's fixes did not change that measurably (11 µs before and after, side by side at a busier moment). Single steps of 4 to 6 ms were seen while three runs shared the machine; part of that is the step itself: the review repeated the slowest one it found, and it took 0.5 ms at best.

## Review notes

- **Built on** #712 (step K2) and #744 (step K4), both on `main`.
- **Shared files:** `CMakeLists.txt` gets one source and two suites, the README one phrase. The impact table gets one row, and 15 existing rows name the new suites: `state_text.h` belongs to `state.cpp`, which includes most of the simulation.
- **Leaning is a source of energy**, also with both helps at 0: at the default `lean_rate` the body rights itself. In the test park, from falls and drops of up to 12 m/s, that added up to 0.24 m of height in 600 rides of 4 s and no more in 200 rides of 20 s; the test bounds it at 0.3 m there. **On a `Field` it can be more:** at 7 to 11 m/s up to 0.48 m, against 0.25 m on blocks, and up to 0.62 m at the foot of a long slope (measured by the tester of #749; #760 follows it up).
- **With `lean_rate` 0** only a push, a moved weight or help adds any: at most 0.02 m on fields at 120 and 240 Hz, and at 60 Hz up to 0.07 m at a crease (the same tester).
- **Known limits:** only the wheels and a ball around the weight collide, not the ends of a board. A body lying on the ground cannot move its weight. A moved weight can pass its target by a few millimeters before it settles (6 mm at speed 1.5 and acceleration 12). One surface per solid and wheel, as in K2.

### For the next worker

- **Use:** `RollingBody body{settings, rolling_state_at(pose, weight)}`, then `body.step(scene, controls, 1.f / 120)`. `pose` is the middle between the axles at the height of the wheel centers; x is forward, y left, z up. `state().position` is the center of mass; `state().pose()` gives the board back.
- **Controls** (`RollingControls`): `push` in newtons along the nose, negative backward, only with wheels down; `brake` 0 to 1; `lean` in radians, positive to the left; `weight`, the wanted place of the center of mass above the board, with `weight_speed` and `weight_acceleration`; `spin`, the wanted turning rate in the air per body axis, where 0 leaves that axis alone; `slide`, whether an edge may catch the body. `slide` also catches with the wheels down, so set it only in the air or during a slide.
- **Settings** (`RollingSettings`): `mass`, `inertia`, `gravity`, `wheelbase`, `track`, `wheel_radius`, `weight_radius`; `steer`, `lean_limit`, `lean_rate`, `grip`, `brake_grip`, `rolling_drag`, `air_drag`, `weight_grip`; `spin_torque`; `slide_reach`, `slide_angle`, `slide_grip`, `slide_hold`. Help: `balance_help` (N·m), `landing_help` (N·m) and `landing_sight` (s); both helps at 0 is strict riding, and that is the default. The body still leans and rights itself then, at `lean_rate`, within what its wheels carry.
- **Start values:** the defaults are a board: wheelbase 0.45 m, track 0.2 m, wheel radius 0.027 m, 75 kg, grip 0.9, steer 0.2. Add `balance_help` 200 to 300 and `landing_help` 150, and `brake_grip` 0.25 to 0.4: harder braking tips the body over.
- **A push** of 520 N for 0.6 s gives 15 km/h. **A pop** from `weight.z` 0.55 to 0.9 with speed 5 and acceleration 45 lifts the board 0.7 m. **Crouch** slowly (speed 1, acceleration 8), or the wheels leave the ground.
- **Ride at a weight of about 0.6 m.** At 0.9 m a lean of 0.3 holds at 15 km/h and spins out at 6 m/s; at 0.6 m it holds at both. The turning circle is `wheelbase / (2 * steer * tan(lean))`, 3.6 m at lean 0.3; measured 3.8 m at 15 km/h and 4.6 m at 6 m/s, where the wheels slip a little. At 6 m/s a lean of 0.45 skids.
- **Reading:** `wheels[i]` (front left, front right, rear left, rear right) is empty in the air, else the solid, point, normal, kind and load in newtons. `weight_contact` is set when the body itself hits something: a fall. `slides` names solid, edge and place, and holds only while the body is within 60 degrees of upright; `sliding()`, `wheels_touching()`, `forward_speed()` and `body.wheel(i)` help. In a slide the wheels may be empty.
- **State to save:** the whole `RollingState`, with `store` and `restored`, and the settings. It holds handles of solids, so build the scene again in the same order.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDwEfePin2h32XHmvs) · [tester](https://claude.ai/code/session_01X7aQDCo5m8EB93uEUqQj6V) · [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT)

Effort: 234.3k tokens written (≈ 360 pages) · 34.4M read · $16.09 at 2026-12 prices, 11:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDwEfePin2h32XHmvs","role":"worker","written":234291,"read":34414113,"usd":16.09,"model":"opus","at":"2026-12-22T11:20:32Z"} -->

https://claude.ai/code/session_01X7aQDDwEfePin2h32XHmvs

---
_Generated by [Claude Code](https://claude.ai/code)_
