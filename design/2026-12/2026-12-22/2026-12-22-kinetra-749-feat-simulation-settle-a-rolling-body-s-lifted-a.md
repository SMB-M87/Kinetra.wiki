# feat(simulation): settle a rolling body's lifted axle

*Pull request [SMB-M87/Kinetra#749](https://github.com/SMB-M87/Kinetra/pull/749), merged 2026-12-22 from `ext/221-riding-needs`.*

## Problem

A rolling body that meets a kink in the ground, such as the foot of a 30° bank, turns its front axle up and leaves the back axle in the air. The weight above keeps its speed and pitches the body over the front axle: in the reference park of [SMB-M87/Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) almost every ride onto a bank or a funbox between 3 and 6.5 m/s ended in a fall. `balance_help` cannot act there, because it needs both axles down, and `landing_help` only acts in the air.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Help | A new setting `settle_help`, the largest torque about the body's cross axis while exactly one axle is held | Balance and landing keep their meaning; this is the case between them |
| How far down | A wheel swept from the lifted axle, one wheelbase down, gives the angle left to turn | It works on any ground, and nothing happens when there is no ground below, as at a lip |
| What the turn costs | The work that turns the body comes out of the ride's speed, never more than the ride holds, and the torque follows the body's own inertia | Wheels roll and a contact cannot pull, so the body turns about its own weight. Without this the help gave height: up to 0.1 m at 1000 N·m |
| At zero, the default | Nothing is computed | A strict ride stays exactly as it was; the fingerprint test is unchanged |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A 30° ramp at 4 m/s, forward and backward | With help all four wheels are down and level with the ramp; without it the weight hits | Targeted |
| No height out of nothing | 15 s in the bowl from 1.0, 1.4 and 1.6 m gain less than 2 cm | Targeted |
| No height from the help itself, at 1000, 10,000 and 1,000,000 N·m | Rides onto a 30° ramp from any heading gain less than 2 cm | Targeted |
| The body moves as fast as it reports, with all helps on | Never under 3/4 of it for 5 steps in a row | Targeted |
| The load of a hit on a wall, upright and tilted by 23° to 35° | Equals the momentum the body loses | Targeted |
| A slow or standing body on one axle | Gains less than 1 cm, also at 1,000,000 N·m | Targeted |
| Settling on every platform | A second fingerprint, of the same rides with 1000 N·m | Targeted |
| Random rides | 2,500 more rides stay finite and outside the concrete | Targeted |
| A negative value | Refused | Targeted |

## What and why

Closes #221

`RollingSettings` in `include/kinetra/simulation/rolling_body.h` gets `settle_help`. Step L2 of [SMB-M87/Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) uses it with 1000 N·m.

Also: in the step in which a wheel hits a wall, that wheel reported the floor's load on top of the wall's. It now reports the wall's alone. Without help, a ride moves as it does on `main` to the last bit, and the fingerprint of the test's rides is the same.

## Verification

Risk level: Full (a public header, Kinetra's verify table)

| Command | Result |
| --- | --- |
| `ctest --test-dir build-dev -R rolling_body`, `dev` preset | 73 of 73 passed on c4491ce5 |
| Four broken versions of the source: torque without its limit, half the payment, help in the air, the load chosen twice | Each fails a test |
| Rides on 30° and 45° ramps, a quarter, a bowl, a lip and a hump from any heading, 900 each at 60, 120 and 240 Hz, by a program outside the repository | None gains over 2 cm by settling, alone or with balance; up to 39 of 900 before the fix |
| `clang++ -fsyntax-only` with the warnings as errors on the source and its tests | Clean |
| clang-format 23.1.5, `check_comments.py`, `check_copies.py`, `check_docs.py`, `test_impact_table.py` | Clean |

## Review notes

- It is the last engine step of #221, so it closes the issue.
- **Known limits:** with help, a body that rolls off a 0.2 m drop at 1 m/s or slower ends standing still; without it, it falls. It also slows a fall from standing: a body tilted 25° on one axle takes 1.3 s instead of 0.5 s. On a curved surface a wheel can still report no load for a hit, 11 times in 3,000 random rides; the motion is not affected. `landing_help` adds height by itself in the air; that was there before and is #763.
- The impact table needs no new row: the files and suites are those of the rolling body's row.

### For the next worker

- A ride that lifts an axle on purpose, such as a manual, has to set `settle_help` to zero while it does.

Sessions: [manager](https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT) · [outside session](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 944.1k tokens written (≈ 1452 pages) · 171.5M read · $105.12 at 2026-12 prices, 11:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCCJj5vJ3R7ycSZxPT","role":"manager","written":944069,"read":171495560,"usd":105.12,"model":"opus","at":"2026-12-22T11:59:00Z"} -->

https://claude.ai/code/session_01X7aQDCCJj5vJ3R7ycSZxPT

---
_Generated by [Claude Code](https://claude.ai/code)_
