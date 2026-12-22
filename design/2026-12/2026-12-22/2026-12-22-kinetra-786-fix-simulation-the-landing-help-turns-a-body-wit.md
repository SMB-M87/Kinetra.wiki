# fix(simulation): the landing help turns a body without giving it spin

*Pull request [SMB-M87/Kinetra#786](https://github.com/SMB-M87/Kinetra/pull/786), merged 2026-12-22 from `ext/763-landing-help`.*

## Problem

`landing_help` turned a body in the air with a torque. A torque cannot move the weight, so no body rose in the air, but its work went into spin: up to 0.45 m of height at 500 N·m, and more at a larger limit. A landing in mid-turn made speed of part of that spin.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The cure | The help turns the body about its weight and gives it no spin, as a cat does | Of the two cures in the issue, this one costs the ride nothing. Taking the work out of the ride's speed shortens a jump, and at its top there is no speed to take |
| What the limit means | `landing_help` stays in N·m: the help's own turn is never faster than that torque could stop before the landing attitude. Spin the body already has comes on top of it | Settings keep their meaning, and a smaller help still turns more slowly |
| The body's own spin | The help still brakes it within the limit, at a rate set by the time until the **wheels** land | A brake only takes energy. With the time until the weight lands it came too late at an edge, where the wheels are about to touch. Braking it all at once was tried and dropped: a hop of two steps at a lip then stopped the turn |
| The pace of the turn | Set by the time until the **weight** lands | Right above a ledge the wheels have no time left. The turn then ran at its top rate and pressed the back wheels onto the edge |
| Where the landing is looked for | Along the path of the weight, then up to six times again from where the wheels are once the body stands on what was found. Where two answers lead to each other, the search halves the angle between them | The help never changes that path. Looked for from the board, as before, each turn above a lip found another surface and asked for the opposite turn. Three rounds without the halving were tried: beside a deck they ended on the wrong one of two surfaces, and riders fell |
| A turn that lifts the body | Left out of the step when the lift costs more than the body's motion holds | A body at rest near the ground was lifted for free |
| The spin during the turn | Turns along with the body | Kept in place, the same momentum about another axis of the body holds more energy |

**Known cost: a slow rider tips off a low ledge sooner.** The height a rider gets away with is 2 to 3 cm lower than before. Part of what held the body up on the edge was the torque out of nothing that #763 takes away: with only the part that adds spin removed from the old help, falls rise as well, to 172 at 0.32 m and 439 at 0.35 m. Giving that torque back during a hop only was tried and dropped, because at 10,000 N·m a fall gained 9 cm again. The manager of the train chose to accept the cost.

The skatepark lab's rider, who leans back when the nose drops, 1040 rides per height, at 1.0 to 3.4 m/s in eight directions:

| Ledge | Falls before | Falls now |
| --- | --- | --- |
| 0.28 m | 0 | 0 |
| 0.30 m | 2 | 2 |
| 0.32 m | 73 | 246 |
| 0.35 m | 351 | 569 |
| **0.54 m** | **501** | **608** |

The reference park has ledges of 0.18, 0.27 and 0.54 m, so the last row is a real loss there. "Before" in this description is the train without this change, unless a row says otherwise.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No height out of a quarter pipe, `landing_help` alone and all helps at 400, 1000 and 500 | 30 rides each at 60 and 120 Hz gain less than 1 cm; at least 20 of them must fly while the help turns them, else the test fails | Targeted |
| No energy in the air at any limit, 150 to 1,000,000 N·m | 40 tumbling falls each: no step gains 1 mm, the weight follows the path of a body without help | Targeted |
| The help still turns a body toward its landing | At least 38 of those 40 land within 12° of the slope; the test that was there before is unchanged | Targeted |
| Out of a quarter pipe with a deck behind it, the body comes down on its wheels | 100 rides from each of three pipes at 60 and 120 Hz, all helps on: at least 75 must land after a real flight, and at most 1 in 20 of those falls within a second | Targeted |
| Above an edge the help levels the body at the pace of its fall | One step 3 and 10 mm above a ledge: the turn takes 8 to 16 times the tilt per second | Targeted |
| A rider who leans back rolls off a low ledge | 480 rides per height over speeds, directions and two rates: under 2% fall off 0.30 m and under 65% off 0.35 m; the nose must drop in at least three quarters of them | Targeted |
| No turning back and forth above a lip; no lift of a body at rest at 10,000 N·m; turn and brake within the torque; no help without a landing in sight | The tester's five tests | Targeted |
| Random rides at 500 N·m stay outside the concrete | The tester's 2500 rides | Full (slow) |
| A turn the player asks for | Keeps its rate while the help levels the body | Targeted |

## What and why

Part of #763

The change is in `src/simulation/rolling_body.cpp`: `Stepper::fly`, `landing` (with the new `landing_from`), `drift`, `piece`, `finish` and the struct `Push`. A ride with `landing_help` at zero is the same to the last bit: 400 random rides of 2 s have one fingerprint with and without this change.

## Verification

Risk level: Full (set by the sprint's manager; the changed file alone is Targeted in Kinetra's verify table)

CI runs only light checks on this base, so the runs below are the evidence. They ran on the tree of be545529, with the train at 88bfb3f2 merged in. fbb957ed after it changes numbers in two tests only; on it all 105 rolling body tests passed again, the slow ones included.

The two numbers of "one ride has one fingerprint on every platform" are recorded anew, because its rides use the landing help and now move differently. GCC and Clang agree on both; Windows and the web have not run on this head.

| Rides | Before | Now |
| --- | --- | --- |
| `ride_fingerprint(0)` | 14241050428033534431 | 11664951238487892808 |
| `ride_fingerprint(1000)` | 8462600285569890573 | 3542710624561447951 |

| Command | Result |
| --- | --- |
| `ctest --preset dev` (every suite without a window, the slow ones included) | 2479 of 2479 passed |
| The rolling body's suites built with Clang, `-O2` | 97 of 97 passed |
| Kinetra-Lab's `ext/rolling-faults-lab` at e827084 on this source: `ctest --test-dir build-dev -R '^kinetra_skatepark'`, the long and slow ones included | 94 of 95 passed; `kinetra_skatepark_control_replay:first-ride` differs, as expected: the manager records that ride once, on the train |
| `clang++ -fsyntax-only` with the warnings as errors, clang-format 23.1.5, `check_docs.py`, `check_copies.py`, `check_comments.py`, `unittest discover -s tools/tests` | Clean |
| The new tests on the train without this change | Fail: the two on height, the pace above an edge, and the deck (15 and 6 of 100 fall on the steepest pipe). The ones on the asked turn and on low ledges pass there too |
| The tests on energy with one line taken out of `finish` | Fail: a tumbling body gains 0.023 m in a step when the spin does not turn along, and a resting body rises 0.16 m when a turn it cannot pay for is not refused |
| The low-ledge test with a deliberately worse brake | Fails: 371 of 480 fall off 0.35 m with a weak brake and 379 with none; 266 with this one |

Measured by programs outside the repository:

| Rides | Result |
| --- | --- |
| 400 tumbling falls at 60, 120 and 240 Hz, limits 20 to 1,000,000 N·m | Largest gain in a step 0.0000 m; before this branch, 0.54 to 0.67 m at 500 N·m |
| 800 random park rides per limit at 60 and 120 Hz, limits 150 to 1,000,000 N·m | At most 1 of 800 turns back and forth (before: at most 3); none is lifted at rest by 1 cm. A step in the air costs 7 to 11 µs (before: 6 to 8) |
| 20,000 random rides of 1 s with `settle_help` 1000 at 500 N·m | None sinks into the concrete or stands still at speed |
| 1600 rides out of each of three quarter pipes with a deck, all helps on | Fallen after the landing, mean over the three: 0.8% (before: 3.2%). By pipe: 1.2 m high 0.5% (1.4%), 1.6 m 0.3% (0.6%), 1.9 m 1.7% (7.7%) |

## Review notes

- **Place in the train:** a step into `integration/rolling-faults`, after #793, which is merged in here, and before #790, which changes the same file. #790's `piece` may compute the push twice, and `Push::turn` must then turn the body once.
- **Tester:** two findings, both fixed: the turning back and forth above a lip, and the lift of a body at rest.
- **Reviewer:** one blocking finding, fixed: falls behind a quarter pipe with a deck. After that review the brake and the pace of the turn changed as well, so the reviewer looked at the whole landing help again and approved be545529, with one point: two lines in `finish` had no test of their own. They have one now.
- **An earlier explanation was wrong:** I first put the low-ledge falls down to a landing search that starts inside the ledge. That condition is not in the code. It passed the lab's test by luck.
- **Got worse (#787):** on a half pipe with a steep lip and **no** deck, more bodies hang on the edge and stand still than before. At 1.9 m, almost vertical, far fewer fall and more roll on; at 1.6 m fewer roll on. Of 150 rides, all helps on at 500 N·m:

  | Pipe | Hung or stood still | Fell | Rolls on |
  | --- | --- | --- | --- |
  | 1.9 m, coasting | 55 → 96 | 85 → 36 | 10 → 18 |
  | 1.9 m, pumping | 57 → 89 | 90 → 33 | 3 → 28 |
  | 1.6 m, coasting | 45 → 52 | 85 → 89 | 20 → 9 |
  | 1.6 m, pumping | 20 → 34 | 62 → 56 | 68 → 60 |
  | 1.2 m, coasting | 19 → 21 | 27 → 27 | 104 → 102 |
  | 1.2 m, pumping | 4 → 9 | 2 → 4 | 144 → 137 |

  With a deck at most 3 of 150 hang at the lip (before: none), and at 1.9 m falls drop from 65 to 19 coasting and from 85 to 28 pumping. The reviewer [judged the hang-ups acceptable for #763](https://github.com/SMB-M87/Kinetra/pull/786#issuecomment-7964109222) on ceaac090, where 89 hung coasting at 1.9 m: the body stays on the lip with the landing help off as well.
- **Rare, follows from the motion paying for a lift:** the reviewer counted 4 and 3 steps in 3000 random rides at 500 N·m that lose more than 30% of their horizontal speed at once, in two runs (before: 3 and 0), measured on ceaac090.
- **Not this change:** a contact with the lip can still give up to 0.58 m in one step, with the help off as well. It showed in one ride; on that step #790 gives 0.

### For the next worker

- **What a reader must learn:** the landing help turns the body without spin. `angular_velocity` therefore does not hold that turn; a view or a rule that needs how fast a helped body turns in the air compares two rotations.
- **For the writer:** on the wiki page `Engine-math-physics-rolling-body-help`, under *What adds energy*, the sentence "`landing_help` adds height too…" and `landing_help` in the list of what adds energy become false.
- `landing_sight` now counts to where the **weight** lands, not the board, so the help starts a little later than before.
- **How a ride changes** at the lab's values, in a half pipe without a deck, mean height of the weight: the first jump is as high as before (coasting 2.30 m in a pipe of 1.2 m and 2.44 m in one of 1.9 m, both unchanged; pumping 2.93 m, was 2.90, and 3.02 m, was 2.99). Later jumps coasting are lower in the steep pipe, 2.24 m (was 2.41), and 1.94 m (was 1.95) in the other; pumping they are 2.95 m (was 2.92) and 2.64 m (was 2.58). Rolling slowly off a ledge above 0.30 m tips a rider sooner, see *Decisions*.
- The turn starts at its full rate instead of building up, so a body rights itself sooner; a weak help of 20 N·m now does much more than before.
- A wheel can hit and leave the ground within one step, so "no wheel touches before and after" does not mean that the body flew.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGWZhKUDCtMGiV7NtJ) · [tester](https://claude.ai/code/session_01X7aQDFSuuGdmzitXYZMbpy) · [reviewer](https://claude.ai/code/session_01X7aQDCkZhCM2Tw1DS1YGVd) · [manager](https://claude.ai/code/session_01X7aQDEqsk5fYuEK88K1usW)

Effort: 210.1k tokens written (≈ 323 pages) · 54.1M read · $20.42 at 2026-12 prices, 20:54 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGWZhKUDCtMGiV7NtJ","role":"worker","written":210123,"read":54104063,"usd":20.42,"model":"opus","at":"2026-12-22T20:54:40Z"} -->

https://claude.ai/code/session_01X7aQDGWZhKUDCtMGiV7NtJ

---
_Generated by [Claude Code](https://claude.ai/code)_
