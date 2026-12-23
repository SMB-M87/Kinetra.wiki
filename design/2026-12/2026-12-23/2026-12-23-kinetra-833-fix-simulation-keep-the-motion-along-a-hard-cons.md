# fix(simulation): keep the motion along a hard constraint under the guarantee

*Pull request [SMB-M87/Kinetra#833](https://github.com/SMB-M87/Kinetra/pull/833), merged 2026-12-23 from `fix/guarantee-slides-along-walls`.*

## Problem

Under `AvoidanceGuarantee::hard`, an agent pressed diagonally against a `hard_only` wall often stands still where it should slide along it. When the solved velocity breaks a hard constraint, the whole velocity is scaled back toward braking, the part along the constraint too. Logging every scaled-back update of the issue's experiment gives three causes. The issue names rounding only.

| Where | What breaks the constraint |
| --- | --- |
| On the approach | No rounding: the solver's plane passes through full braking, while the real constraint is curved in speed. A point further along the plane misses it by up to 0.006 |
| At the wall | The margin there is 0, so 6e-8 of rounding is enough to scale the speed along the wall to nothing, update after update |
| At the wall, at rest | The computed normal is tilted by about 1e-14, which breaks a margin of 0 as well. A push of 1e-6 away from the wall does not help, because it rounds to no displacement at all |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The repair | Solve again, at most three times, with the plane of each broken constraint tightened by its shortfall and by what the rounding of the position can take along its normal | The agent gives up speed toward the constraint and keeps the speed along it |
| The guard | A tightened result is taken only when it keeps every hard constraint, by the same check as before. Otherwise the scaling back runs as it did | The guarantee does not rest on the new step |
| Three attempts | In random crowds the first attempt gives 93 % and three give 99 % of the rescues that six reach | A few more solves rescue little |
| When a soft plane pushes toward the wall | The search for the least relaxation starts from a velocity that keeps the hard planes, no longer from full braking | Braking can break a tightened plane; the search then found nothing and full braking passed as the answer (reviewer's point 1) |
| Nobody alone holds the agent | The rest is judged together: each neighbor whose removal changes the result of all is named, or all of them when no single one does | Two walls can hold an agent that each alone lets slide (reviewer's point 2) |
| "Without this neighbor" | Without its hard constraint and without its ORCA plane, both sides judged on the preferred velocity itself, not on the turned one | The ORCA plane alone still stopped the agent, so a mover that held it was not named. With the turned velocity a mover beside or behind was named, though its removal changes only the turn. A neighbor whose hard constraint is not reached is not in question and keeps its ORCA plane in every such solve; without it, a wall that stops an agent which that neighbor pushes was not named (reviewer's round 2) |
| Rounding in the naming | `bound_by` and `binding` compare with the tightened planes. A tightened solve reports how much of its shift is only rounding, and the search for who holds the agent allows that much | An agent that slides steps away from the wall by rounding. Without the allowance the wall was named at 164 of 360 angles without holding anything |

**Known limits**

- When half an epsilon of the position along the normal, divided by `dt`, is more than `max_acceleration * dt`, one update cannot move the agent away by a rounding step, and the scaling back still takes the speed. With 6 units/s² and 1000 updates per second that is about 100 units from the origin. A turned wall is there about as slow as before (575 and 658 of 800 starts under 2 of 4, before 697 and 693, over places from 0 to 1240 units). Axis-aligned walls are clean there, and at 60 and 200 updates per second everything is, up to 1240 units out.
- In a corridor that just fits (up to 0.0004 to spare at the origin, 0.004 at 300 units) the agent stands still, as before.
- An agent at rest in a wedge can name nobody in the updates in which only the acceleration limits it: its velocity alternates there by a rounding step (750 of 15,000 updates at 30 units, 1000 updates per second, `world_step`; before this change 0). In those updates no hard constraint binds, so the change for two walls that hold together does not cover it.
- `bound_by` still names only neighbors whose hard constraint is reached. A mover that holds the agent through its ORCA plane alone, before its hard constraint is reached, is not named, as before. In a wedge between a wall and such a mover that is every one of 41,560 held updates.
- **Older than this change and equal on the base:** at 4000 updates per second, 100 and 1000 units out, 6 and 4 of 60 runs against a turned wall come within the clearance (0.0994 and 0.0960 of 0.1). At 60, 200 and 1000 updates per second none of 2400 runs did. The cause is not proven: some returned steps miss the check by a rounding step, and those may add up. #849 covers it.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Slides at every place | Walls on four sides and at two other angles, 14 places, two scales, two rates, both displacements: 3.6 to 4.0 along the wall in 4 s, never within the clearance | unit |
| Stops in a corner | Two walls, straight and turned: stops at both, never within the clearance, and is always held by somebody | unit |
| A second agent | Beside and ahead: the first one slides on | unit |
| A wall it slides along is not named | At 360 of 360 angles, where 172 were free before | unit |
| No update within the clearance | The property suite, 2,000,000 updates | property |
| A soft push from the other side | A long body closes in while the agent slides: no full brake below the wished speed | unit |
| Two walls that hold together | A corridor without room, 20 places and turns: both named in every held update | unit |
| The scaling back brakes no more than needed | 1000 updates per second, 100 units out: fails when it always brakes fully | unit |
| A neighbor with an ORCA plane of its own | Named where it holds the agent together with a slanted wall; not named beside or behind an agent that a wall or a mover ahead stops, nor where the agent slides past it | unit |
| A neighbor beyond its hard constraint pushes the agent against a wall | The wall is named | unit |
| The mutations still fail | Each lets a head-on pair touch | unit |

The first three tests fail on the code before this change, and the four on the soft push, the two walls, the ORCA plane and the pushing neighbor fail on the code they repair. The tester's seven tests are described in its comment.

## What and why

Closes #828

Part of SMB-M87/Kinetra-Lab#245.

An agent held by a hard constraint keeps its motion along that constraint. Results without the guarantee do not change.

## Verification

Risk level: Full (the public behavior of a core module; the impact table's row alone gives Targeted). CI runs only light checks on this base, `integration/engine-next-2`, so these local runs are the build evidence.

- `cmake --build --preset dev`: no warnings. `ctest --preset dev -R <the expression of avoidance.h's row>`, slow tests included, with `integration/engine-next-2` at 369f356f merged in: 644 of 644.
- `python3 -B -m unittest discover -s tools/tests`, `check_docs.py`, `check_comments.py`, `check_copies.py`, clang-format and Clang's syntax check with warnings as errors: clean.

The issue's experiment, starts that slide under 2 of 4, of 400:

| Scale, updates per second | Before | After | Least before | Least after |
| --- | --- | --- | --- | --- |
| 1, 60 | 147 | 0 | 0.26 | 3.89 |
| 1, 200 | 192 | 0 | 0.25 | 3.70 |
| 1000, 60 | 143 | 0 | 0.26 | 3.88 |
| 1000, 200 | 101 | 0 | 0.25 | 3.70 |

More scenes, 1600 starts each (200 places, 60 and 200 updates per second, two scales, both displacements). No update came within the clearance, before or after.

| Scene | Under 2 of 4 before | After | Least before | Least after |
| --- | --- | --- | --- | --- |
| Wall right, up, left, down | 380, 409, 396, 401 | 0 | 0.26 | 3.68 |
| Wall turned by 0.4 and 2.2 | 81, 0 | 0 | 0.34 | 3.68 |
| Second agent beside | 866 | 0 | 0.21 | 3.14 |
| Second agent ahead | 669 | 0 | 0.28 | 3.88 |
| Corner, straight and turned (stops at 1) | | | 0.26 | 0.99 |

- **Processor time**, old and new in one program on the same states of random crowds, 20 and 40 agents, two runs: +1.7 % to +3.0 % per update. The repair of the motion alone saves 0.2 to 1.8 %; the fuller naming costs the rest.
- **A soft push**, 9,600 updates of an agent that slides while a body closes in: full brakes 462 before this change, 825 before the review, now 3.
- **Random crowds**, 16 seeds of 20 agents at 20 updates per second: goals reached 1562 to 1752. `binding` was empty while `bound_by` named somebody in 8,603 updates, now in 345.
- **The naming alone** leaves the motion equal bit for bit (hash of random crowds). In 60 starts that wedge an i4sim mover between a wall and a mover, both stand for 213,558 ticks: in a cycle for 135,571 of them before the last change, now for all.
- **The guarantee off:** a hash of random crowds, all 300 runs of `reciprocal` in Kinetra-Lab's `guarantee.json` and i4sim's standard recording are equal.

Kinetra-Lab at 02427972 (guarantee on). i4sim is measured on 8906526d, Demo on 6ac9c077. Only the naming changed after them; the motion is the same bit for bit.

| Experiment | | Before | After |
| --- | --- | --- | --- |
| Demo, 30 seeds | legs per minute | 540.9 | 555.4 |
| | waiting, agent-seconds | 9.29 | 5.93 |
| i4sim, seeds 1 to 6, A* | products per hour | 751.8 | 813.0 |
| | waiting, mover-seconds | 1749 | 1293 |
| i4sim, HEAT A* | products per hour | 880.2 | 908.6 |
| | waiting, mover-seconds | 517 | 375 |
| i4sim, every policy | products per hour | 976.2 | 979.0 |
| | waiting, mover-seconds | 319 | 317 |

With every policy nothing measurable changes. In these six seeds the longest standstill went from 19.6 to 332 s, by one gridlock in `test-environment`. Over 120 seeds of that floor (31 to 120 are not in the experiment) such standstills occur on both sides: over 60 s in 3 runs before and 4 after, over 20 s in 4 and 10. The mean difference is +4.6 s with a 95 % interval of -4.5 to 15.3; products differ by -0.5 (-4.2 to 2.8).

i4sim has 0 contacts. In Demo nine of the ten scenarios have 0 contacts between agents. Swarm has 2.77 per run before and after, because its agents start overlapped at that commit; on 176c5a42, where they start apart, it has 0. Demo's gate on legs per minute still fails, before and after.

## Review notes

- `settle` is the one path for the result and for the solves that find who holds the agent. Those start from the tightened planes, so that they differ only by the neighbor in question.
- Two checks from the review are added to the review checklist.
- The check in the test of 360 angles now takes four velocity tolerances as "not slowed": two attempts shift the agent by two.

### For the next worker

- The wiki's page on the guarantee says that a mover slows down in the direction of braking when the check fails. That is now the last resort.
- With every policy i4sim gains no products: little of the waiting behind no other mover came from this fault (87.5 to 78.2 mover-seconds).

Sessions: worker: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEq2Qkati4dMT29XMPQ) · [reviewer](https://claude.ai/code/session_01PNJvEmZrFrgrfHnhno9xn3) · [manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c

---
_Generated by [Claude Code](https://claude.ai/code)_
