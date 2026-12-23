# feat(simulation): the board of a rolling body meets the ground

*Pull request [SMB-M87/Kinetra#860](https://github.com/SMB-M87/Kinetra/pull/860), merged 2026-12-23 from `ext/827-board-collides`.*

## Problem

Of a rolling body only the wheels and the weight collided. A body that came down on the lip of a pipe without a deck ended with one axle on either side of the wall and its board through the concrete, up to a metre below the lip (SMB-M87/Kinetra#827). A first attempt, seven balls on the axle line, removed that and made four to nine times as many bodies fall behind a pipe with a deck.

## Decisions

The [plan](https://github.com/SMB-M87/Kinetra/issues/827#issuecomment-7976928995) holds the choices, each tried, with their numbers; the orchestrator [decided](https://github.com/SMB-M87/Kinetra/issues/827#issuecomment-7976946556) for choice F.

| Decision | Choice | Why |
| --- | --- | --- |
| What collides | Two bars along the sides of the underside, from axle to axle and above the wheels | One bar under the middle leaves the sides in the concrete on a slanted lip, and lands on the rail a body slides off |
| At what height | `RollingSettings::board_height`, 0.052 m above the axle line: where the Lab draws the underside | On the axle line every edge the wheels roll over scrapes the board; this was why the seven balls made bodies fall |
| How a bar stops | The step is cut where a bar would come in deeper than the wheels may, then a contact holds it. A bar is swept against every solid it does not already touch, by looks every quarter wheel radius of its travel; it is rounded by 0.3 of a radius and may come in 0.15, so nothing, however thin, fits between two looks. A cut step aims half that depth inside, so the bar touches where the step ends | A contact that looks ahead took the wheels' hit on a wall; a cap of 8 looks let a rail of 2 cm pass from 12 m/s at 60 steps a second (the reviewer's question). A rounding of 0.4 kept the promise too but cost a beginner the gain (see *Verification*); a bar that landed just above its solid left the hit to a piece of the step that could not be cut, and a landing at 9 m/s and 60 steps a second bounced |
| A bar inside a solid | Pushed out over the edge between where it enters and leaves, or in the plane of a wall's face, across the bar and along its lean; how deep it is comes from a search along that way | The nearest face of a thin lip or wall is sideways; the place where two planes meet was up to ten times too deep in a round rail and took a pitched board along a wall (the review's points 1 and 2) |
| A bar that lies flat | Touches at both ends of where it lies | With one point a body across a wall rocked and never came to rest |
| Grip | `slide_grip`, along the way the contact point slides | A board on an edge slides as trucks do; no new setting. An axis fixed in the world pulled a slide aside (the tester's finding) |
| Balance help | Also holds a body that rests on its board, within its limit | Without it 29 of 480 bodies fall off a ledge of 0.30 m and the existing ledge test fails |
| What the state says | `RollingState::board_contact`: the solid, the point, the normal and the load, stored and in the fingerprint | An application must tell a body on its board from one in the air |
| Not colliding | While an axle slides on an edge | Slides stay as they are (a rail passes between the bars) |
| A body that starts with its board in a solid | Leaves by the way out that wheels take, by meters if it must; the bars count in its depth but do not push in the recovery's first rounds | The contract of a start inside a solid, and its tests, stay as they are |
| Cost | A solid is asked for its distance only when a bar can be near | Eight Lab riders are close to 1 ms a tick |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A body that comes down on a thin lip lies on it, not in it | Rides into pipes of 1.2 and 1.6 m at 60 and 120 steps a second: the underside is never more than 0.3 of a wheel radius in a solid, a body at rest around the lip reports a wheel or its board, no height is gained | Unit |
| A board never passes a wall between its axles | A drop onto a wall of 4 cm at 1 to 16 m/s, three steps, three headings | Unit |
| A body across a wall rests on its board | Its whole weight as load, the point on the top, no wheel, at rest | Unit |
| Wheels and air report no board | A ride through the park's bowl and a fall | Unit |
| The slide grip and nothing else slows a board | Three grips along the top of a wall, against the hand count | Unit |
| Balance help on the board | A lean asked for with help 400 and with none | Unit |
| Left and right | A slide on the board along a wall against its mirror image | Unit |
| A body set a little into a wall or a rail | A wall of 4 cm, 20 m and 0.6 m long, and a rail of 3 cm; level and pitched, yawed, moving: it moves less than its depth plus 3 cm, ends out of the solid and gains no speed | Unit |
| A thin rail on a long step | Rails of radius 0.6, 1 and 3 cm, 2 to 20 m/s, 30, 60 and 120 steps a second: none passes | Unit |
| Stored states | A state with a board contact is stored whole, rides on the same, counts in the fingerprint; a contact that is not finite or pulls is refused | Unit |
| A body set down with a wall between its axles | Lifted onto the wall in one step, with no speed gained | Unit |
| No board on plain ground or over the crest of a bank | A ride up a bank of 22 degrees onto a platform | Unit |
| Falls with a deck, slides off a rail | The existing tests, unchanged | Unit |
| Falls off a low ledge | The existing test with its bounds; its rider now leans back on the board too | Unit |
| The contract, from the tester | 11 cases in `rolling_body_board_contract_tests.cpp`: a post on a wall at 6 m/s, a slide whatever way the wall runs, a body set deep across a wall, the momentum of a landing, a strict body's energy, a tumbling body over a rail, 160 solids around, half and twice the size | Unit |

## What and why

Closes #827

The board of a rolling body now meets the ground. `rolling_body.cpp` gains the two bars: where a bar is nearest to a solid, the edge it is pushed out over, its share in the cut of a step, the balance on the board and the report. `rolling_body.h` gains `board_height` and `board_contact`.

**Measured,** with programs outside both repositories. Engine alone: half pipe of radius 2 m at 1.2, 1.6 and 1.9 m, 300 coasting rides of 6 s per height at 5 to 7.5 m/s, all helps on.

| | Before | Now |
| --- | --- | --- |
| No deck: ticks with the underside over 2 cm in a solid (of 648 000) | 295 139 | 552 |
| No deck: falls | 62, 188, 63 | 9, 3, 38 |
| 1 m deck: falls | 27, 11, 16 | 3, 3, 15 |
| Ledge of 0.30 and 0.35 m, a rider who leans back: falls of 480 | 0, 268 | 1, 172 |
| Largest gain in height in the pipes | 0 | 0 |

The Lab's rider (its rule unchanged) on the Lab train's tip 3228b61, after SMB-M87/Kinetra-Lab#1518, with the engine train ce92027 and with this branch (the lips, three minutes and the tick at 8ac307d; the beginner's minutes at aeccf14 with the Lab half; the engine's rides above at aeccf14): five quarter pipes, 1500 rides per row; the beginner rides are those of #1518 (`fm.cpp 60`, from [its comment](https://github.com/SMB-M87/Kinetra-Lab/issues/1495#issuecomment-7977796869)).

| | Before | Now |
| --- | --- | --- |
| No deck: falls | 829 | 648 |
| No deck: riders with the wall between the wheels over 0.5 s | 147 | 1 |
| No deck: ticks with the underside over 2 cm in a solid (of 2.16 million) | 83 021 | 3 774 |
| 1 m deck: falls | 541 | 544 |
| A beginner's first minute, 240 rides: falls a minute | 1.22 | 1.19 with both halves |
| The same over four blocks of seeds, 960 rides: falls | 1265 | 1209 with both halves |
| A beginner's three minutes, 240 rides: falls a minute on the asphalt | 1.72 | 1.72 |
| The same, off the asphalt | 0.55 | 0.53 |
| A tick of eight riders, median of three runs each, on aeccf14 with the Lab half at 005fb25 | 235 microseconds | 253 microseconds |
| The same, mean | 244 microseconds | 269 microseconds |
| The same, the slowest hundredth of the ticks | 401 microseconds | 480 microseconds |

The tick is 8% longer by its median and 10% by its mean, and the slowest hundredth is 20% longer; at 8ac307d the median was 7% longer (236 against 221 microseconds on a faster hour of the same machine), and before the tuning in the third commit 20%. A profile of the run puts 7% of a step in the search for where a bar touches, spread evenly over the contacts, the cut of the step and the depth, so no single place is left to take it from.

**What changes for a caller:** stored states gain a line; a body can touch with its board alone, so `wheels_touching() == 0` no longer means "in the air"; every fingerprint of a ride in which the board meets something differs.

**Limits:** hang-ups stay (a body rests on a lip as often as before, on its board). Nose, tail and trucks do not collide: a wall along the board between the left and right wheels still passes, which is the 552 ticks above. A solid thinner than the 2.5 cm between a wheel and its bar can get between the two, and the body then stands still at the speed it reports (2 of 3000 drops onto a plate of 0.6 cm in the review; nothing in the Lab's park is that thin): SMB-M87/Kinetra#885. Off the low ledge of the existing test more bodies end at rest on the edge than before (2 to 14 of 480 at 0.30 m with the rider who leans back, by the reviewer's count). On the Lab tip before #1518 (09e11f8) a beginner fell 13% more often off the asphalt over three minutes (1.18 to 1.33 a minute over 192 rides); after #1518 that difference is gone.

## Release video

- **Title card:** The board meets the edge
- **Plain narration:** A rider who comes down on the lip of a ramp now lies on it with the board, instead of the board sinking through the wall.
- **Programmer narration:** The underside of the board collides as two bars above the wheels; a quarter pipe of radius 2 m and height 1.6 m without a deck, entered at 6 to 7 m/s a little askew, shows it, before and after.

## Verification

Risk level: Full (verify skill: `include/kinetra/**` and `CMakeLists.txt` change; the orchestrator's decision).

- `cmake --build --preset dev --target kinetra_rolling_body_tests kinetra_rolling_body_property_tests kinetra_rounded_ridge_tests`: built, no warning.
- `ctest --preset dev-fast -R '^kinetra_(rolling_body|rolling_body_property|rounded_ridge):'` on aeccf14: 144 of 144 passed (128 rolling body cases: 13 new of mine, 11 of the tester).
- Release build outside the repository on aeccf14: the 8 slow property tests pass, unchanged; with Clang 18 and warnings as errors the 128 cases pass with the same fingerprints as with GCC 13. On 892b236 one slow test counted 15 rides where it wants more than 15; that came with the sweep fault fixed in e6ac18e.
- `clang-format` 23.1.5 `--dry-run --Werror` on the changed files: clean. `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on each: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/integration/board-827`, `python3 -B -m unittest discover -s tools/tests` (799 tests): pass.
- A beginner's falls, the bar for this step: `fm.cpp` of SMB-M87/Kinetra-Lab#1518 on the Lab at 3228b61 (before) and at SMB-M87/Kinetra-Lab#1556's 005fb25 (with both halves), 60 seeds for each of the four mixes per block, 240 rides of a minute a block. Falls per block of seeds (1 to 60, 61 to 120, 121 to 180, 181 to 240):

  | State | Block 1 | Block 2 | Block 3 | Block 4 | All 960 | A minute |
  | --- | --- | --- | --- | --- | --- | --- |
  | Before: the engine train ce92027, no Lab half | 292 | 307 | 342 | 324 | 1265 | 1.32 |
  | 0e69bb1 (rounding 0.2, at most 8 looks) with the Lab half | 273 | 291 | 319 | 305 | 1188 | 1.24 |
  | 6caae23 (rounding 0.4, a look every half radius) with the Lab half | 288 | 329 | 321 | 330 | 1268 | 1.32 |
  | **aeccf14 (rounding 0.3, a look every quarter radius) with the Lab half** | **285** | **293** | **311** | **320** | **1209** | **1.26** |

  The blocks of one state differ by up to 50 falls (292 to 342 before), which is more than the gain in a single block (4 to 31 falls): one block alone does not show it. What shows it is that this head is under the state before in each of the four blocks, 56 falls in all (4%); 6caae23 was not (above in two blocks), which is why the rounding went from 0.4 to 0.3. The first block is the 1.22 of #1518: 1.19 now. Without the Lab half, the engine alone gave 1.16 at 8ac307d and 1.19 at 0e69bb1 on that block. Over three minutes for the same 240 rides (8ac307d): 1.72 and 1.72 a minute on the asphalt, 0.55 and 0.53 off it.
- Web, run by RIDE 3 on SMB-M87/Kinetra-Lab#1556 at b25e9e2 with this branch at 0e69bb1 (Emscripten 7.0.3, preset `web`, every target): builds without an error or a warning; `web_smoke.mjs --site` in Chromium passes 41 of 41 checks, and Skatepark draws 30 frames in 7.7 s in software.
- Windows, run by RIDE 3 on the same heads: a syntax check with mingw GCC 13 and Lab's warning flags of 154 files of Kinetra's `src`, `labs/skatepark` and `launcher`: no errors. Not covered: Kinetra's own tests, linking, running.
- The Lab half is SMB-M87/Kinetra-Lab#1556. Against this branch six Lab tests fail on a Lab branch without it and pass with it: the late pop against a ledge, the two thin lip tests, `A rider who rolls slowly off a low ledge leans back and stays on the board`, the park file test of the recorded first ride, and the control replay of `first-ride.run`; the fall pose's jerk bound moves there too (0.12 to 0.13). With #1556 at 805b622 and this engine at 0e69bb1: 459 of 459 of the Lab's skatepark tests in dev.

## Review notes

- Takes `main` in for the train twice (merge commits at 892b236 with 52c1443f and at 0fb0022 with e7d728c), and the train's tip ce92027; CI's `changes` job was red because the wiki names a file only `main` had.
- Two existing tests change. The pinned fingerprint (two numbers). And the rider of `a helped body that leans back when its nose drops rolls off a low ledge`: it leaned back only while exactly one axle touched; a board that comes down on the edge before a wheel is down left it upright, and 13 of 480 fell at 0.30 m. It now leans back as well while the board touches with the nose down; the bounds are unchanged (0 of 480 at 0.30 m, 180 at 0.35 m). The Lab's `noses_down` gets the same condition in the Lab half.
- The tester's three findings and what changed for each: [the worker's answer](https://github.com/SMB-M87/Kinetra/pull/860#issuecomment-7980258460). The review's four points: three repaired in 6caae23 and aeccf14, the third filed as SMB-M87/Kinetra#885; the answers are in its threads.
- The web and Windows results below are of 0e69bb1; RIDE 3 runs them again on the head that is approved.
- `planes_` and `sights_` are `mutable` members of the stepper: they hold what a bar learnt about a solid within one step and never change an answer, only skip a question whose answer is known.

### For the next worker

- A bar's contact needs the bar's core outside the solid: the rounding (0.3 of a wheel radius) is larger than the depth at which a step is cut (0.15), so the nearest surface still gives the right normal.
- The fast rolling tests take 2 minutes in the dev build with four jobs; iterate in a release build outside the repository and run dev once.
- Measure falls over more than a first minute: the first minute improved while minute three did not.

Sessions: [worker](https://claude.ai/code/session_01X7aQDEUvumywBPNTtQUHok) · [tester](https://claude.ai/code/session_01X7aQDF4E8jicoSnhJjk53J) · [reviewer](https://claude.ai/code/session_01X7aQDCeXpA9ymx5LHMRjgY) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

Effort: 554.6k tokens written (≈ 853 pages) · 214.7M read · $85.02 at 2026-12 prices, 09:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEUvumywBPNTtQUHok","role":"worker","written":554554,"read":214730673,"usd":85.02,"model":"fable","at":"2026-12-23T09:59:13Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
