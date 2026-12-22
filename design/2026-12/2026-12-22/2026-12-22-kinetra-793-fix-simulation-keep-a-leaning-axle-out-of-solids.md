# fix(simulation): keep a leaning axle out of solids and move a body out of one it starts in

*Pull request [SMB-M87/Kinetra#793](https://github.com/SMB-M87/Kinetra/pull/793), merged 2026-12-22 from `ext/764-start-inside`.*

## What and why

Part of #764, on the train `ext/rolling-faults`.

**Cause.** An axle leans so that both wheels find support, and nothing looked at what lies between the old lean and the new one. On the side of a block one wheel rests on it and the other hangs beside it. When the body turns so far that the block no longer counts as support (its normal and the body's up less than 60 degrees apart), the axle leans to the ground below in one go, up to 0.86 radians.

- Case 1 of the issue: the lean goes from 0.5 to -0.36 and both back wheels are 3 cm and 2 cm inside the slope. A step that starts inside a solid is swept to a stop at its start, so the body stays there for good.
- Case 2: no wheel is inside anything. The lean asks for the same turn through the ledge at every step, the sweep refuses it, and the whole step with it.

**Repair.**

- An axle leans only as far as both wheels stay out of every solid. The wheel then rests against the block as on a wall, and the axle leans on as the body gets clear.
- A step in which the axle can turn at its end but not along the way is ridden with the lean it had; the axle turns in the next step.
- A body that starts a step with a wheel or the weight more than 4 mm inside a solid is moved out first, whatever its speed: pushed out along the surfaces, and where two solids push against each other, straight up, forward, back or aside, the shortest way that is free within 100 m. Height it gains that way is paid for with its speed, as a push out at the end of a step already was. A body at rest gets the height for nothing. Its spin turns along with it.

**What changes in a ride.** Over 1,500 random rides in the test park the mean top height goes from 2.968 to 2.965 m and the mean end speed from 6.59 to 6.60 m/s. A ride over the side of a block or a low ledge now goes on where it froze. A step takes about 2 µs longer (14.8 to 17.0 on a flat floor), nearly all of it the look whether the body starts inside a solid.

**A ride that is placed inside a block now starts in front of it.** The skate park's pop against a ledge (540 pops, ledges of 0.30 to 0.50 m) falls more often than before, and that is the way out alone. All 164 rides that changed from riding on to falling start with the front wheels 5 to 14 cm inside the ledge. Before, they stood still in it for good or rode through it, up to its full height deep; now the first step puts the body in front of it and the ride meets the ledge. Of 1,080 the same pops that start clear of the ledge every one ends as before.

## Verification

Risk level: Full (simulation behavior changes; set by the brief, above the Targeted row of `rolling_body.cpp` in the impact table)

| Goal | Check |
| --- | --- |
| No wheel enters concrete | The two places of the issue, rebuilt as small scenes; each test also requires that the block stops being support while the wheel touches it, so it fails when that no longer happens. 1,300 random rides over a slope beside a field and over a low ledge (`slow`), which count the rides that really hang over the side |
| A body that starts inside is moved out | Seven places, four speeds each: out after one step, never standing still, no speed gained; a shallow start moves no further than it sank; a passage a few millimeters too narrow is left by its open end; a slide held at the start, its rail there or gone, does not stop the step |
| Nothing else changes | The whole `kinetra_rolling_body` and `kinetra_rolling_body_property` suites |

- Of the worker's first eight tests seven fail on the train without the repair, and all pass with it. The eighth, 50 random rides in the quick suite, is too small to meet the fault; its two larger ones in the `slow` suite do. The tester added nine; one of them found that a body gained energy from its spin on the way out, which is repaired here with one more test.
- Wider, by hand: of 10,400 random rides at the two places 10 went wrong before, 1 of 20,800 after (#792, another cause). 4,019 random starts inside solids in four scenes, up to 1.3 m deep: all out after one step.
- `ctest --preset dev -R '^kinetra_(rolling_body|rolling_body_property):'`: all 93 pass. Clang syntax check, clang-format, `check_docs.py`, `check_copies.py`, `check_comments.py`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 8 failures in `test_check_docs`, the same 8 on the train without this change in this container.

**The fingerprint changes:** "one ride has one fingerprint on every platform" records `14241050428033534431u` and `8462600285569890573u` instead of `13087697192308416417u` and `11665094355764105372u`. Some of its random rides lean an axle over an edge, and that lean now stops at the solid. GCC and Clang give the same two values.

## Review notes

- Changed functions in `rolling_body.cpp`: `run`, `search` (takes the place to search from), `axle_contact`, `free_share`, `deep`, `piece`, `finish`. New: `free_lean`, `swept_share`, `axle_share`, `depth`, `leave_solids`, `nearest_way_out`, `drop_lost_slides`, `lifted` (the payment for height, taken out of `finish` unchanged).
- The look at the start of a step does not use the contacts the step finds anyway, which would cost nothing: those leave out a surface at or below the ground under a wheel, and missed 9 of 637 starts beside a slope.

### For the next worker

- A reader must learn: an axle's lean is stopped by solids, not only by its limit; a state may start inside a solid and is moved out in one step, by metres when it is that deep. In the lower half of a floor it leaves through the underside and falls. The way out is searched up to 100 m. The help page's limit "Very rarely, beside a `Field`, a wheel ends a few centimeters inside a block" can go.
- Heights and speeds of a ride: practically the same (numbers above); only rides over the side of a block differ.
- The support of an axle switches at 60 degrees between a surface and the body's up. Any quantity that follows the support can jump there.

**Merging this with #786 (6848eaf) and #790 (3248fb9)**, tried locally on 3dabf23:

- `finish`, with #786: the payment for height is now `lifted`. #786's refusal of a landing turn that cannot pay its height goes in front of it: `if (push.turn != Vec3{} && set_.mass * climbed(moved.place, at) > inertia.energy(motion)) return false;`, then `motion = lifted(motion, moved.place, at);`, with `climbed` the `-dot(set_.gravity, to.position - from.position)` that `lifted` computes too.
- `run`, with #790: keep its `lean_load_`, and keep `search(state_.position, seconds); drop_lost_slides(); leave_solids(seconds);` in place of `search(seconds)`. `lower_lean_loads` and the functions from `depth` to `lifted` stand at the same place in the file: keep both.
- Two `slow` tests of this pull request need other numbers once both are in, because every ride then goes otherwise. "Seven hundred random rides over the side of a slope": seed 6 becomes 4, least count `> 17` becomes `> 5`. "Six hundred random rides over the side of a ledge": seed 6 becomes 4, least count `> 15` becomes `> 5`. Why the seed: with #786 and #790 in and this repair out, seed 6 no longer meets the fault, so the tests would guard nothing; seed 4 fails there in both, and passes with the repair. Why the count: it only asks that rides over the side occur; the ledge gave exactly 15 with seed 6. With seed 4 the counts are 36 and 88 on the slope, 20 and 34 on the ledge.
- The two places of the issue need no change: with #786 and #790 in, both tests still fail without this repair and pass with it.
- The fingerprints of the three together, with GCC: `16828045146530016343u` and `16166433414668541133u`.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDRtabtZ3Gyhof4KxK) · [tester](https://claude.ai/code/session_01X7aQDDdECPx1rAxY2DEe1w) · [manager](https://claude.ai/code/session_01X7aQDEqsk5fYuEK88K1usW)

Effort: 131.6k tokens written (≈ 202 pages) · 35.0M read · $13.65 at 2026-12 prices, 20:26 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDRtabtZ3Gyhof4KxK","role":"worker","written":131610,"read":34954651,"usd":13.65,"model":"opus","at":"2026-12-22T20:26:19Z"} -->

https://claude.ai/code/session_01X7aQDDRtabtZ3Gyhof4KxK

---
_Generated by [Claude Code](https://claude.ai/code)_
