# fix(steering): bounded escape backs off the way it came, not along the neighbor's heading

*Pull request [SMB-M87/Kinetra#193](https://github.com/SMB-M87/Kinetra/pull/193), merged 2026-12-04 from `fix/bounded-escape-back-off-direction`.*

## What and why

Kinetra-Lab#244 step 11 turns `SteerAvoidance::bounded_escape` on by default in i4sim; one regression blocks it. In i4sim's test "a manual goal ends shuttling for that mover only" two movers meet in a crossing and every side is closed to both. The tie-break by position (#190) had A back off straight away from B: into the arm B heads for, ahead of it. B parked at its goal in the mouth of that arm and A stood shut in behind it for good.

Only behind `bounded_escape` (the default `escape` and its goldens are untouched):

- **Direction of the back off.** In order of preference: the way it came (against its own desired velocity), against its own velocity, straight away less the part along the neighbor's heading, against that heading. It takes the first that no wall and no other obstacle closes within twice its bounding radius. None may head toward the neighbor or along its heading (the direction of its velocity above `travel_speed`; `steer()` knows no neighbor's goal or desired velocity). Where all are closed: straight away, as before.
- **Who gives way.** In the crossing A can back off nowhere but into that arm (the west way is shut by the wall end it is 0.2 mm past), while B can back off the way it came. Where exactly one of the two can back off, that one gives way; else the tie-break by position as before. "Can back off" reads only the two bodies and the walls (not the desired velocity, which only the agent itself knows), so both decide alike whichever steers first.

- **Standing at the edge of a neighbor whose clearance holds the goal.** i4sim's exact state (tick 2905, junction-crossing.json, 200 steps per second): A's waypoint, the middle of the cross, lay within B's widened bounds. From outside them the escape aimed for A's own velocity less the part that closed in. So A drifted at its rest speed, (-0.0145, -0.0069) mm/step for 11 s, with `steer()` returning zero. Once B closed in, A took over B's speed along B's heading, 0.124 mm/step² into the arm, and was shut in. The escape now aims to stand: the velocity relaxes to zero within the acceleration cap.

`wall_closes()` and `neighbor_closes()` are extracted from `side_closed()` in a separate refactor commit.

## Verification

- Reproduced on `main` (7cdb057) with the new scenario: A reached y ≈ 1015 in the dead-end south arm at every rate and never arrived; B parked at its goal.
- New test `the bounded escape backs off out of a crossing the way it came, not into the arm the other takes` (`tests/convergence_tests.cpp`): plus-shaped crossing, arms 200 mm wide (wider than one 113 mm mover, too narrow for two), walls given to `steer()` and stopping moves, i4sim's SAFETY STOP between the movers, at 200/400/800/1600 steps/s. Checks: B at its goal, A at its goal within 4 s (it arrives at 2.86 to 2.88 s), A's box never past y = 800 (the south arm's mouth; farthest south 733 to 742), gap never below the clearance, and the same ends bit for bit whichever mover moves first. It fails on the refactor commit (12 assertions) and passes on the fix.
- New test `i4sim's mover whose waypoint lies within a neighbor's clearance does not back off along its heading`: the exact i4sim state at tick 2905 with i4sim's steering settings and walls. `steer()` reproduces i4sim's acceleration of (0, 0.12395) before this change; now A's acceleration does not point into the arm. From that state both reach their goals, and A goes no deeper into the arm (it went 0.8 mm deeper before; i4sim's priority collision force is not in this harness).
- New test `the bounded escape stands at the edge of a neighbor whose clearance holds the goal, without drifting`: i4sim's drift state. No update exceeds the acceleration cap, and the velocity is below 1e-6 after 100 steps; before, it stayed at the drift.
- Both new tests fail without the second fix (3 assertions).
- Two existing tests follow the new contract. `a bounded escape stops at the edge of an obstacle whose widened bounds hold the goal` now checks braking against the velocity, where only the part toward the box was braked before. `i4sim's two dancing movers ...` (each goal within the other's clearance) now checks that both come to rest. Before, they drifted past each other short of both goals, which the test counted as a pass; it is renamed to `... and come to rest`.
- `cmake --build build-dev` of the steering targets, then `ctest -R '^kinetra_(behavior|convergence|polygons|reciprocal_steering|scaling_motion|scaling_motion_relative|weighted_navigation):'`: 261/261 passed, among them all earlier bounded-escape tests (corridor head-on, walls past a parked neighbor, back off with wall and neighbor, flush along a wall).
- The refactor commit alone: `kinetra_convergence_tests` (without the new test) and the steering cases of `kinetra_tests` pass.
- `python3 tools/check_docs.py`: all links resolve. CI gate pending.

## Review notes

- The crossing test is a rebuilt scenario; the tick-2905 test uses i4sim's exact state.
- Behavior change for i4sim to watch: two movers that each have their goal within the other's clearance now stand, where they used to drift past each other. Resolving that swap is left to the route layer (stall handling).
- Without walls given to `steer()`, both movers can always back off, so who gives way stays as before; A then still ends in the south arm at 3 of 4 rates. The fix needs the walls, as #190's closed sides do.
- The reach of twice the bounding radius is the room that lets the other by. In the crossing, A's sideways way out (east, out of B's lane) meets the east arm's wall end after 94 mm and counts as closed. A shorter reach would have A back off into the mouth of the east arm instead.
- Contracts updated in `steering.h`, `docs/engine/navigation.md` (contract and why) and the module README.

https://claude.ai/code/session_01PNJvEkKNpaKSoyLumi9D4F

---
_Generated by [Claude Code](https://claude.ai/code)_
