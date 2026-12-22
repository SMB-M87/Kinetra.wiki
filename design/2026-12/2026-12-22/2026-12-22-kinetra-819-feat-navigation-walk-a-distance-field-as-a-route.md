# feat(navigation): walk a distance field as a route

*Pull request [SMB-M87/Kinetra#819](https://github.com/SMB-M87/Kinetra/pull/819), merged 2026-12-22 from `feat/247-distance-field-walk`.*

## Problem

A `DistanceField` gives a direction at one place and nothing further ahead. In Kinetra-Lab a crowd that steers by that direction alone lost legs in the Rally scenario (-3.0 %, SMB-M87/Kinetra-Lab#247), because an agent should aim at the farthest point of its way down that it can see. `route_target` already picks that point from a route; what is missing is the way down as a route.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the engine adds | `void DistanceField::walk(Vec2 position, float length, float step, std::vector<Vec2> &route) const`: only the points | `route_target` does the visibility, and the field keeps no geometry |
| Where the points go | A list of the caller, cleared first, as `SpatialGrid::query` and `SolidScene::surfaces_within` do | The caller is an agent, every tick. A new list per call costs about 100 ns on about 1.4 µs for six steps, and `route_target` needs a list it may change anyway |
| Longest step | Half a cell's shorter side; longer throws | A step then stays in its own or a neighbouring cell, also after rounding. With a whole cell, a cell size such as 0.1 let a step land two cells further, and walks swung across a passage |
| A goal within the step | The walk ends exactly on the nearest one whose straight line stays in joined cells, wherever the field's direction leads | Otherwise it can pass the goal and circle it. A line that cuts a blocked corner, or passes it closer than float rounding can tell, does not count. A cell holds one goal, the one nearest its center: of two goals in one cell the walk can pass the other, and a start exactly on that other one gives a walk, not an empty list |
| Every step leads down | A step follows the field's direction where that gains on the cell's own way down and enters no cell of an equal or higher travel time; else it takes the cell's own way down | Beside cells of strongly different weights the direction leads back and forth between two cells, and a walk swung there for ever. Now it cannot come back to a cell it left. `direction` itself stays as it is: SMB-M87/Kinetra#822 |
| Number of points | At most `length / step`, rounded up | The caller sets how far it looks ahead |

No way down gives an empty list: outside the field, a position that is not finite, a blocked or unreachable cell, exactly on a goal, or length 0. A length that is not finite or negative, and a step that is not positive, throw `std::invalid_argument`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Ends exactly on a goal | Open grid; a goal just past a cell's edge; every goal in sight within a step on random grids, the nearest of several | unit |
| No goal behind a blocked corner | Random grids with positions on cell borders and corners; between two blocked cells; a line that rounding puts beside the corner | unit |
| Length and last step | Multiple of the step or not, shorter than a step, 0.3 in steps of 0.1 | unit |
| Every empty case and every throw | Named cases | unit |
| Stays on reachable cells, cuts no blocked corner | Random grids with one to three goals and cells of 1, 0.1 and 0.7 by 0.3, starts on centers, corners and edges | unit |
| A wide footprint | Takes the gap it fits through; not the clearance along the way (see *For the next worker*) | unit |
| Every step leads down and every walk arrives | A 3 by 3 grid with weights 0 and 9, also for agents with `route_target`; random grids with weights 0 or 5, 9 and 30, walks only (see *Review notes*); the steps compared with the field's direction | unit |
| Deterministic | Bit for bit, also into a used list | unit |
| With `route_target` | Aims at the farthest visible point, leads around a wall to the goal, and reaches a goal on the edge of heavy cells from everywhere | unit |

## What and why

Adds `DistanceField::walk`: the points a mover passes on its way down the field, as a route for `route_target`. `direction` gives the same results as before.

Part of SMB-M87/Kinetra-Lab#247: Lab's agents on a flow field call it every tick (step 3 of its plan).

Also in this pull request, unrelated to the walk: two lines for the review checklist from SMB-M87/Kinetra#806, "test a cost tie-break at the user's size" and "run a newly returned result through its consumers".

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`)

Run on d75c0fcc, with `integration/engine-next` at 67737d43 merged in:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_distance_field_tests kinetra_navigation_tests kinetra_weighted_navigation_tests kinetra_route_follower_tests` | passed, no warnings |
| `ctest --preset dev-fast -R '^kinetra_(distance_field\|navigation\|weighted_navigation\|route_follower):'` | 175 of 175 passed |
| clang-format 23.1.5 on the changed files; Clang syntax check with `-Wconversion -Wshadow -Werror` | passed |
| clang-tidy 18 on the two changed `.cpp` files | no finding on a changed line; 9 older ones in the headers and the older tests |
| `check_docs.py`, `check_copies.py --base origin/integration/engine-next`, `check_comments.py --base origin/integration/engine-next` | passed, 0 stale copies |
| `python3 -B -m unittest discover -s tools/tests` | 799 passed, 1 skipped, in a clone whose `origin` is spelled `SMB-M87/Kinetra`; with `SMB-M87/kinetra`, 8 cases of `test_check_docs` fail on the spelling |
| Distance field tests with address and undefined behaviour sanitizers | 36 of 36 passed |
| Distance field tests with Clang 18 and libc++ | 36 of 36 passed, with the same 4,021,856 assertions as with GCC |
| `direction` against the code on the base: 3,000,000 positions on 300 random grids, with weights, footprints and positions on borders | identical, run on 9c6f265a; only the tests changed since |
| 9.0 million random walks from near a goal, in a throwaway program | all arrive, every goal in sight within a step taken, no step through a blocked cell; run on 89c8908f, with the same walk |
| Cost of a call over six steps, on a shared machine | 1.3 to 1.8 µs; 1.1 to 1.5 µs before the changes for the tester and the reviewer |
| Kinetra-Lab's `kinetra_bench` built and run on 89c8908f, before the last merge of the train, which changes nothing the walk uses | passed |
| CI | light checks only here; the engine train's full run covers it |

Tried in Kinetra-Lab, not committed: agents on a flow field call `walk` over 3 units and then `route_target`. Legs per minute, 40 seeds (201-240) of 60 s:

| Scenario | Planned routes | Fields with the walk | Change, 95 % interval | Contacts per run |
| --- | --- | --- | --- | --- |
| Bottleneck | 67.50 | 79.78 | +18.2 % [+16.0, +20.3] | 8.30 → 0.15 |
| Rally | 201.93 | 208.93 | +3.5 % [+0.5, +6.5] | 8.55 → 0 |
| Swarm | 3321.9 | 3376.8 | +1.7 % [-1.3, +4.6] | 8.20 → 8.22 |
| Fleet | 2021.4 | 2010.4 | -0.5 % [-0.5, -0.5] | 0 → 0 |
| Chaos | 433.7 | 429.0 | -1.1 % [-1.9, -0.3] | 1.73 → 0.97 |
| Maze, Doorway, Corridor, Crossing, Circle | | | 0 | equal |

Before every step had to lead down, Rally gave 207.72 and Chaos 427.1. Lab's prototype gave 204.82 and 430.8; that difference is rounding, because the prototype adds its steps in world coordinates and the walk in the field's own. Ending exactly on a goal changes no figure.

Walks and agents that never arrive, before (ed53f1d3) and after, on 200 random grids of 24 by 24, 10 % blocked, each cell weighing 0 or *w* (26,658 walks and about 8,900 agents per weight):

| *w* | Walk, step 0.5 | Walk, step 0.1 | Agent, `walk` over 4 units and `route_target` |
| --- | --- | --- | --- |
| 0, 1 | 0 → 0 | 0 → 0 | 0 → 0 |
| 3 | 0 → 0 | 9 → 0 | 1 → 0 |
| 5 | 11 → 0 | 42 → 0 | 67 → 0 |
| 9 | 581 → 0 | 119 → 0 | 301 → 2 |
| 30 | 3,223 → 0 | 325 → 0 | 1,649 → 6 |
| 300 | 7,819 → 0 | 9,487 → 0 | 3,630 → 2 |

## Review notes

- **What is left: a few agents, no walks.** Where two ways to a goal are about equally long, the farthest visible point of the walk can change sides at every tick, and an agent that aims at it turns around each time (2 of about 8,900 at *w* = 9, 6 at 30). The walk itself arrives from there. An agent that aims at the walk's first point arrived in all 17,762 runs at *w* = 9 and 30.
- **`direction` still swings** beside cells of strongly different weights, before and after this change: SMB-M87/Kinetra#822 has the figures. Only the walk is safe from it.
- **One of the tester's tests changed:** the walk had to follow the field's direction at every step, which is what made it swing. The test now demands that where the direction leads down (33,607 steps), and the cell's own way down elsewhere (57 steps).
- The distance field's tests draw all their cases through `random.h`, the older tests of the file too, because they share the two helpers. Standard distributions gave other grids and goals with libc++, where one test failed.
- The impact table's row of `navigation.cpp` now also names the distance field's tests, because one of them runs `route_target`.
- After the merge the wiki page *Engine-navigation-crowds* needs the walk, with its limits for a field with half extents.

### For the next worker

- The points are in the field's own frame: a caller whose grid has an origin adds it to each point.
- `route_target` stops at the first hidden point of the walk; it does not look past it.
- Keep one list per tick and pass it to every agent's walk.
- Use a step of half a cell: a shorter one sees a goal later.
- **With half extents, the points are clear for the cells' centers only.** Between the centers the footprint can overlap a blocked cell, and `route_target` returns the first point even when it is not clear.
- **An empty walk does not mean the agent has arrived.** With half extents above half a cell, `route_target`'s straight line can lead an agent into a cell whose center does not fit the footprint. Every walk from there is empty, so the caller needs its own way back.
- An agent that can meet two equally long ways should remember its side, or aim at the walk's first point.

Sessions: [manager](https://claude.ai/code/session_01PNJvEpkxKs6nXXiH4Fgnuo) · step subagents of the manager · [tester](https://claude.ai/code/session_01PNJvEpUxQdLrwgW26Dvc8Y) · [reviewer](https://claude.ai/code/session_01PNJvEkhufDCgS4gZ29v7Hv) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: 209k tokens written (≈ 321 pages) · 30.4M read · $18.36 at 2026-12 prices, 22:09 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpkxKs6nXXiH4Fgnuo","role":"manager","model":"opus","step_model":"opus","written":208848,"read":30413862,"usd":18.3645955,"at":"2026-12-22T22:09:59Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
