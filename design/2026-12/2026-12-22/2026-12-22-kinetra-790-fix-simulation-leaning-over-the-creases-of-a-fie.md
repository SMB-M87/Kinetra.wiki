# fix(simulation): leaning over the creases of a field gives a rolling body no height

*Pull request [SMB-M87/Kinetra#790](https://github.com/SMB-M87/Kinetra/pull/790), merged 2026-12-22 from `ext/760-lean-on-field`.*

## What and why

Part of #760

A leaning body gained up to 0.6 m on a height field at 7 to 11 m/s. The traces show three sources, each with its own repair in `src/simulation/rolling_body.cpp`; none is a limit on the energy itself.

| Source | What went wrong | Repair | Where |
| --- | --- | --- | --- |
| The push before a crease | It was weighed against the speed at the start of the step plus a slack, as if the push after the crease moved the same mass. A tilted push also turns the body, so it moves less: 38 kg against 68 kg in the worst ride. The first push gave more than the second took | The lift is what the second push takes: the contact's speed at the end place, and the two effective masses | `lift_into`, called from `drift` |
| A lean's shift of load | With one wheel on each side of a crease, moving load between them leaves a force along the ride. At 10 m/s it gave 0.3 m in one step | The part of that force that drives the ride is left out; the part that slows it stays | `balance`, `contact_velocity` |
| The load a lean pushes against | Leaning used the load of the step before. After a hit that is tens of times the weight, and already gone | A lean gets no more load than the wheels carry in the step itself; when that is less, the step is computed again. This is checked once: in 1 to 2% of the pieces of a step the second computation carries less again, measured by the reviewer (#795) | `lower_lean_loads`, called from `piece` |

The first source is also what gave the strict body its gain. On creases in one direction nothing is left of it at 60 or 120 Hz; on creases in both directions a little is left at 60 Hz (see *Known limit*).

**What a reader must learn:** leaning now shifts load and turns the ride, and without `balance_help` it is no longer a source of height, on a field or on blocks. With that help leaning still adds height, also on level ground (the reviewer measured up to 0.147 m there). The wiki page on help still says under *What adds energy* that leaning adds up to 0.25 m on blocks and 0.6 m on a field, and that a body with `lean_rate` 0 gains a few centimeters at a crease at 1/60 second. The first is out of date; the second now holds only for creases in both directions, up to 0.028 m (#795).

**What changes in a ride**, old and new, measured on this branch before the train was merged in:

| Ride | Old | New |
| --- | --- | --- |
| Bowl from 1.2 m, straight, energy after eight turns | 99.9 to 100% | 99.9% |
| Bowl from 1.0 m, turned 0.4 rad, default lean, balance help 300, energy after eight turns | 95.9% | 96.0% |
| Straight over one crease of 10, 20 and 30° at 5 m/s, energy kept | 95.8, 88.0, 79.2% | 95.9, 88.0, 79.2% |
| A pipe of 24 flat strips, ridden straight at 4 m/s, first top | 1.153 m | 1.139 m |
| A pipe of 12 flat strips, straight, tops after the first | 0.906 m | 0.875 m |
| Random slopes at 2 to 8 m/s, balance help 300, falls in 9,000 rides | 2,559 | 2,395 |
| Level block at 9 m/s, `lean_rate` 25, `balance_help` 400, asked for a lean of 0.25: steps until the front axle reaches 0.2 | 25 | 36 |
| The same at the default `lean_rate` | 215 | 208 |

So a smooth bowl rides as before, a pipe of coarse strips gives about 3% less height, and a leaning body falls a little less often after a hit. With a `lean_rate` far above the default, a fast body on level ground takes longer to lean; up to 5 m/s nothing changes there. The last two rows are the tester's.

Beside the landing help of #786, the train without and with this change:

| Ride | #786 alone | Both |
| --- | --- | --- |
| Falls in 2,080 rides off a ledge of 0.28, 0.30, 0.32, 0.35 and 0.54 m | 0, 9, 424, 1,095, 1,157 | 0, 4, 405, 1,113, 1,174 |
| Half pipe without a deck, coasting from 1.2 m, of 600: still, fell, rolls | 156, 406, 38 | 151, 399, 50 |
| The same from 1.6 m | 199, 369, 32 | 183, 384, 33 |
| The same from 1.9 m | 384, 159, 57 | 385, 149, 66 |

With a deck or with pumping every count stays within 18 of 600, and the mean top within 1 cm everywhere.

**Known limit** (#795), measured before the merge: at 60 Hz, on a field with creases in both directions, the tester still found 16 of 24,500 leaning rides over 0.02 m, up to 0.080 m, and 2 of 10,000 strict rides, up to 0.028 m. Before, 149 of 500 leaning rides there went over 0.02 m, up to 0.60 m.

## Verification

Risk level: Full (the brief names it, because simulation behavior changes; the impact table alone gives Targeted)

The base is a train, where CI runs only the light checks. So the evidence is the local run below, on the head that has the train at 2ca4b5ba in it, with `main` at 73210f0b and the engine train (#811).

Largest gain in height within a ride of 1.2 s, 8,000 random rides per row at 7 to 11 m/s, 120 Hz, default `lean_rate`, half of them asked to lean, the same rides on a field and on blocks:

| Ground | Field, train | Field, new | Blocks, train | Blocks, new |
| --- | --- | --- | --- | --- |
| One slope of 5 to 42°, up or down | 0.299 m | 0.006 m | 0.263 m | 0.006 m |
| The foot of a long slope | 0.337 m | 0.012 m | 0.255 m | 0.011 m |
| Six random slopes up to 35° | 1.148 m | 0.008 m | 0.825 m | 0.005 m |

"Train" is `integration/rolling-faults` at 4c7fbff0, "new" the first merge, f163fd03. `rolling_body.cpp` differs from the train in the same way on the last head.

The strict body at 60 Hz, 6,000 rides over creases in one direction at 1 to 8 m/s, before the merge: at most 0.071 m and 31 rides over 0.02 m without this change, at most 0.001 m with it.

| Command, on the last head unless it says otherwise | Result |
| --- | --- |
| `cmake --build --preset dev` and `ctest --preset dev`, the 16 slow tests included | 2,577 of 2,577 passed |
| The main, contract and inside rolling body tests with `clang++ -O2` | 104 of 104 passed, both fingerprints among them |
| Lab's skatepark tests on `ext/rolling-faults-lab` (e8270849) | 85 of 87 passed; the two that differ are below |
| The two new tests of the fix on the old source, before the merge | Both fail |
| The rolling body tests with one repair of this change left out, in `g++ -O2`, on f163fd03 | 2 (push before a crease), 6 (shift of load) and 5 (load of the step) of 107 tests fail, the fingerprint among them each time |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, passed (1 skipped) |
| Strict warnings as errors with `clang++` on `src/simulation` and the four rolling body test files; clang-format 23.1.5; `check_comments.py`; `check_copies.py`; `check_docs.py` | Clean |
| Time per step in `rolling_rides.h`'s park, best of five, `-O2`, before the merge | 5.6 µs before, 5.8 µs with this change |
| Windows, the web build and the sanitizers on the merged head | Not run |

**The two recorded fingerprints change**, because the repairs change every ride that leans, crosses a crease or lands. With the train in they are `10731054135614890031` and `5461534619220555936`; GCC and Clang on Linux give the same values.

**Two Lab tests differ:**

- `kinetra_skatepark_control_replay:first-ride` replays a recorded ride, and differs on the train already, at tick 152, without this change. The manager records it again in SMB-M87/Kinetra-Lab#1422.
- `A rider who stands on the wheels and leans over a ledge is not thrown off` fails on the check that the rider leans long enough: 87 ticks, and it needs more than 120. The rider does not fall and comes to rest in the same place, but rattles on the edge longer first. The third repair causes it. The test has little room: the train gives 128 ticks. With the stick held for 240 ticks, 34 of 40 starts within 4 cm meet the check on the train and 30 of 40 with this change. The time to come to rest is spread alike (80 rides, 10th to 90th percentile: 103 to 173 ticks on the train, 105 to 174 here; median 136 and 148). With the stick held for 360 ticks all 40 starts meet it on both, and so does the test itself. The manager puts the longer hold in SMB-M87/Kinetra-Lab#1422, with `first-ride`; the checks of the test stay as they are.

## Review notes

- **The last merge of the train** (2ca4b5ba) had no conflicts: the only files that differ from the train are the four of this change.
- **The first merge of the train** (f163fd03, with #793 and #786) had conflicts in `rolling_body.cpp` and `rolling_body_tests.cpp`. Both sides are kept in every function:
  - `run`: the renamed `lean_load_`, then #793's `drop_lost_slides` and `leave_solids`.
  - `piece`: the second computation for a lean comes first, then #793's `swept_leans`, then #786's loop that drops `push.turn`.
- **`Push::turn` turns the body once.** `drift` starts from the start place each time. The turn is only set in `fly`, with no axle on the ground, and `lower_lean_loads` only acts on an axle that stands on both wheels. In 6,000 random rides through the park, 1,490,845 pieces, 533,885 had a turn and 72,639 were computed again; none had both.
- **#793's two slow tests get other seeds:** with this change the rides of seed 6 no longer meet the fault that #793 repaired, so the tests would pass without that repair. The ledge now rides seed 4, the slope seeds 4 and 9, and the slope test is renamed to "fourteen hundred random rides". #793's repair has two halves, and each was switched off: without `free_lean` both tests fail, on seed 4; without the kept lean in `free_share` the slope test fails, on seed 9. **The least counts end up unchanged**, `> 17` and `> 15`: the merge commit had lowered them to `> 5`, which was not needed. The rides give 36, 95, 47 and 95 on the slope and 20 and 37 on the ledge.
- **The tests require their state.** At least a quarter of the 200 random rides must have the two wheels of an axle on two different slopes while the body moves at 7 to 11 m/s, and for the leaning test that axle must lean more than 0.05 rad. Otherwise the test fails by name.
- **The bound at the default `lean_rate` goes from 0.3 m to 0.1 m** in the existing park test. Over 2,400 other rides through that park the largest gain was 0.071 m (0.835 m before), with 3 rides over 0.02 m. I did not trace that last ride.
- **Leaving out the whole force along the ride was tried and dropped:** it also removed the part that slows, and a bowl crossed at an angle then gave back 0.35% more energy than it got.

### For the next worker

- Changed functions: `lift_into` (now a member of `Stepper`), `drift`, `balance`, `piece`, and the new `contact_velocity` and `lower_lean_loads`. `earlier_load_` is now `lean_load_`. The tests stand in one block after "at the default lean rate".
- A step can compute `push_at` and `drift` twice. A change that adds state to either must allow for that.
- To find a source of energy, print the energy after `drift`, after the push out and at the end of `finish`: that showed each of the three in one ride.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDsqnXgtNvV6Anvvxn) · [tester](https://claude.ai/code/session_01X7aQDDV3pnszPVLwZrCzUN) · [reviewer](https://claude.ai/code/session_01X7aQDGndpzM7eBA92HyvSs) · [manager](https://claude.ai/code/session_01X7aQDCPxTe9JdwJqW7g2hc), before it [manager](https://claude.ai/code/session_01X7aQDEqsk5fYuEK88K1usW)

Effort: 136.6k tokens written (≈ 210 pages) · 45.7M read · $15.68 at 2026-12 prices, 21:58 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDsqnXgtNvV6Anvvxn","role":"worker","written":136648,"read":45670233,"usd":15.68,"model":"opus","at":"2026-12-22T21:58:21Z"} -->

https://claude.ai/code/session_01X7aQDDsqnXgtNvV6Anvvxn

---
_Generated by [Claude Code](https://claude.ai/code)_
