# feat(simulation): name every neighbor whose hard constraint binds

*Pull request [SMB-M87/Kinetra#823](https://github.com/SMB-M87/Kinetra/pull/823), merged 2026-12-22 from `feat/avoidance-binding-neighbors`.*

## Problem

`AvoidanceResult::binding` names the tightest hard constraint only. An agent wedged between a wall and another agent, or between two agents, is held by both, and the caller hears of one. Kinetra-Lab's i4sim builds its wait-for graph from it and lost the longest deadlock of its baseline that way: a wall was the tightest, so the mover behind it was never named (review of SMB-M87/Kinetra-Lab#1450).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The new field | `AvoidanceResult::bound_by`, a `std::vector` of ids, beside `binding` | `binding` and every other field stay as they are; an empty vector allocates nothing |
| What binds | A hard constraint within `velocity_tolerance`, as for `binding`, at the result or at the solution the result was scaled back from | Where the float update breaks a constraint, the result is scaled back toward braking, and that also frees the other constraints that stopped the agent |
| Who is named of those that bind | First those toward which the preferred velocity goes by more than `velocity_tolerance`; then every other one whose addition changes the result of those named so far, until none does | An agent at rest has no slack toward the one that closed up behind it, so a queue named its followers (tester's finding 1). Taking one away at a time would hide two that hold the agent equally (reviewer's point 1) |
| Order and repeats | Ascending by id, each id once | There is one hard constraint per neighbor, and the ids of the neighbors are unique |
| Without the guarantee, or with the mutation `minimax_relaxation` | Empty | As `binding`: there is no hard constraint that holds the result |

After a scaled-back result `bound_by` can hold names while `binding` is empty. The other way round, `binding` can name a neighbor behind the agent that `bound_by` leaves out: `binding` keeps its meaning, the tightest.

Known limits, from the test: a neighbor with an ORCA plane is named only once its hard constraint binds, 9 to 13 s after a wedge closes in the test's scene, because the plane slows the approach first; and in 33 of 180,000 updates of a dense crowd rounding hides a neighbor that holds. The test on the result looks at a neighbor's hard constraint only: its ORCA plane stays and can hold the agent in the same place, which left nobody named in 3 of 81,254 bound updates of the reviewer's dense scene.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Wedged between a wall and an agent | Both are named, each once, by id: 12 places, two scales, both displacements, 120 updates each | unit |
| A result that was scaled back still names both | The same test: 2,280 of its checks fail when only the result is judged | unit |
| Unbound | Empty and without capacity | unit |
| The guarantee off | Empty | unit |
| Any crowd | Ascending, no repeats: 2,000,000 updates | property |
| Nobody who holds is left out | A crowd of hard constraints gives the same result without the unnamed in 99 of 100 updates | property |
| A queue | An agent names the one ahead, not the one behind | unit |
| Two that hold equally, and a wall an agent slides along | Both are named; the wall is named only where it changes the velocity, at 360 angles | unit |

## What and why

Part of SMB-M87/Kinetra-Lab#246: step 2 of the plan in SMB-M87/Kinetra-Lab#1428 needs it for its wait-for graph.

`avoid_collisions` now says in `bound_by` which neighbors hold an agent back under `AvoidanceGuarantee::hard`: all of them instead of the tightest one.

## Verification

Risk level: Full (the public header `avoidance.h`; the impact table's row alone gives Targeted).

- `cmake --build --preset dev --target <the targets of avoidance.h's row>`: no warnings. `ctest --preset dev -R <its expression>`, slow tests included, with `integration/engine-next` merged in: 604 of 604.
- The old and the new `avoid_collisions` in one program, 648,000 calls in random crowds (three modes, two scales, walls with and without `hard_only`): velocity, acceleration, `feasible`, `violation`, `unguarded` and `binding` are equal bit for bit in every call. Processor time 5.65 s and 5.63 s, the extra solves included.
- Kinetra-Lab, i4sim on a1739795: 30 runs of 660 s give equal values in every column but those of the graph.
- `python3 -B -m unittest discover -s tools/tests`: 799 tests, OK. `check_docs.py`, `check_comments.py`, `check_copies.py`, clang-format 23.1.5 and Clang's syntax check with warnings as errors: clean.

## Review notes

`within_hard` became `scaled_back`: the first attempt moved to its caller, which keeps it to judge what stopped it. The scaling itself is unchanged.

### For the next worker

- The simulation page of the wiki can say in its part on the guarantee that `bound_by` names all and `binding` the tightest.
- Found on the way, older than this change and not touched: rounding can make an agent stand still that should slide along a `hard_only` wall. The scaling back takes the whole velocity, not only the part toward the wall. A box that presses diagonally against an axis-aligned wall slid 0.3 m instead of 3.7 m in 4 s at 3 of 10 places. With an ORCA plane for the wall it does not happen. It is #828.

Sessions: worker: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEkTErWMSivoacJnYm7) · [reviewer](https://claude.ai/code/session_01PNJvEoGJMvtgFQyFesE5aG) · [manager](https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEmgFTkdePJfcmCED7c

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
