# fix(steering): bounded escape follows seek within the clearance of a neighbor that drives away

*Pull request [SMB-M87/Kinetra#192](https://github.com/SMB-M87/Kinetra/pull/192), merged 2026-12-04 from `fix/bounded-escape-opening-neighbor`.*

## What and why

Lab #244: i4sim's Improved profile should converge across step sizes. With `SteerAvoidance::bounded_escape` (main cce37929) 400 and 800 steps/s pass against 1600; at 200 one mechanism remains (4320x2400, seed 7, t = 251.6–252.1 s, 22 of the 42 SAFETY STOPs): mover 12 lies 1.3 mm inside the clearance of mover 16, which drives away from it at 250 mm/s. 12 wants to go the other way (−400 mm/s in y), but accelerates toward 16 at the cap every update and the app cuts it every update; 16's x acceleration changes sign every update (period two).

Two rules, both only under `bounded_escape`; `SteerAvoidance::escape`, the default, is untouched:

1. **A neighbor that drives away.** Within the widened bounds of a neighbor that is not `Motion::fixed`, moves away from the agent along the nearest face's normal while the agent does not move away from it, and so opens the gap (`drives_away()`), no update accelerates the agent toward that neighbor: `slide_along_faces()` removes that part, whichever obstacle the escape answers. Where that neighbor is the one met first and the agent closes in on no other obstacle it lies within, the agent does not escape: it follows seek and separation, less what would let the gap shrink, then `keep_clear()` as without a hit (`follow_out()`).
2. **Reciprocal split only where both close in.** Within the widened bounds, `tested_velocity()` uses `2·v' − v` only where the agent and the neighbor both close in along the nearest face's normal (`reciprocal()`); against a neighbor that stands, moves away or is fixed, the agent takes the whole correction. Outside the bounds the split is unchanged.

Why the scope limits (measured on the existing convergence tests):
- Rule 2 outside the clearance broke the three crossings (1 to 143 turn-backs): there the nearest face says nothing about two movers passing.
- Rule 1 for two movers that *both* move apart, as after their own escapes, broke the crossings too: each then followed seek toward the other. So it applies only when the agent itself does not move away.

## Verification

- Targeted (steering row of `tools/verify/impact.md`): `cmake --build --preset dev --target kinetra_reciprocal_steering_tests kinetra_polygon_tests kinetra_weighted_navigation_tests kinetra_scaling_motion_tests kinetra_scaling_motion_relative_tests kinetra_tests kinetra_convergence_tests` with no warnings; `ctest --preset dev -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: **258/258 passed**. This covers all existing bounded-escape tests, the bit-for-bit scaling of the bounded escape and the default-escape goldens.
- New test `the bounded escape follows seek within the clearance of a neighbor that drives away` (`tests/convergence_tests.cpp`), at 200/400/800/1600 steps/s, with i4sim's SAFETY STOP (`clear_box_move`) on the mover:
  - the neighbor 1.3 mm above, driving away at 250 mm/s; the mover still moving toward it at 200 mm/s, desired 400 mm/s down: never accelerates toward it, never across its desired direction, the gap never shrinks, no cut, desired velocity within 1 mm/s within 50 ms (25–43 ms measured), no period-two sign change in the neighbor's acceleration;
  - plus a standing neighbor 0.5 mm below, listed first, whose escape points up: never toward the neighbor that drives away, neither gap shrinks, no cut, no period two.
  - **Failure evidence:** without the `steering.cpp` change it fails: 1/3/5/10 updates across the desired direction at 200/400/800/1600, and 1/1/1/2 updates toward the neighbor in the second scene.
- `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run --Werror` on the changed C++ files: clean.
- Pending: CI gate on Ubuntu and Windows (`steering.h` is a public header, so Full).

## Review notes

- **Limit:** I could not rebuild the trace's exact state in an isolated scene; the trace's other neighbors and walls are missing. In two-body runs with the app cut I did not get the old code to show the period-two swing of 16 or 12's push toward 16 at the cap for many updates. The tests cover the mechanisms the trace names (escape across the own way, an escape from another neighbor toward the one that drives away, and the reciprocal split against a neighbor that does not answer), each at all four rates. Whether the 22 SAFETY STOPs at 200 steps/s are gone needs Lab's i4sim run on this branch.
- `drives_away()` and `reciprocal()` use strict signs on the face-normal velocity components, so two movers standing within each other's clearance (velocity 0) keep their previous behavior: the existing crossings and dumps are unchanged and green.
- Docs: the `SteerAvoidance::bounded_escape` contract in `steering.h`, the bounded-escape rules plus *Why* and the test summary in `docs/engine/navigation.md`, the module README `src/simulation/README.md`, and the test map in `tests/README.md`.

---
_Generated by [Claude Code](https://claude.ai/code)_
