# perf(simulation): skip the seam search on a shared face, and fix starts in a corner or on a seam

*Pull request [SMB-M87/Kinetra#944](https://github.com/SMB-M87/Kinetra/pull/944), merged 2026-12-25 from `perf/922-seam-search-cost`.*

## What and why

Closes #922

Three points that the last review of #910 left in the seam search of `SolidScene` (`SolidScene::SeamSearch`):

1. **Cost on a shared top face.** A ray that lands on a face that several solids share, two tolerances or more from its edges, no longer starts the search. The check asks that the solid it hits and every other solid beside the ray name the same face there, and that none of them lies beside the ray earlier. So a seam before that face is still found: thin tiles on a floor, or a wall of two blocks standing on it.
2. **A start in a corner.** A ray into the open from a corner could be stopped at distance 0. The rays around it lie as far aside as the *widest* tolerance of the solids, but each solid forgave only half of *its own*. In a corner of solids of unlike sizes every ray around it then started sunk in a wall. When every ray around it is stopped, the start now counts as left if no other solid begins within ten of the widest tolerances and there is a direction aside in which the ray gets clear of every solid beside it. The search then goes on in at most two steps: first three tolerances, and if that place is closed too, to where the longest clear lane beside the ray first touches something, never past the start of the next solid. Closed again after that is a stop, as on `main`. So a ray pays for at most two extra ring searches.
3. **A start on a floor's seam, going down.** The hit could name a side face hidden inside the floor. Rays around it that start below the floor read that side. A face that another solid covers now counts only when no ray around it names an open one, and an edge counts less than a face. A side that the ray does not go into, or only runs past, never counts as open (the first is the tester's finding).

The public interface and the tolerances stay the same. Sweeps with a radius above zero do not take this path.

**Cost per ray** (Release, instructions by callgrind; µs in brackets, those of `main` with a second build running, so rely on the instructions):

| Scene | Before #910 | `main` | Now |
| --- | --- | --- | --- |
| A block set flush into a floor | 3.4k (0.32) | 506k (46) | 9.8k (0.67) |
| The same with 200 more blocks | 3.9k (0.37) | 942k (69) | 10.5k (0.82) |
| Into a seam of a floor of 900 tiles | 6.6k, passes through | 883k (71) | 909k (71 on 8d364eff) |

Rays onto the faces of those tiles cost 2% more instructions than on `main`; a ray that starts on the shared top and goes up costs 56 instructions more (2%); sweeps stay within 0.1%.

**The worst ray** is dearer than on `main`, but bounded. A level ray from a flush block towards a gentle rise, 60 rays per slope, median / worst in ms:

| Slope | `main` | Now | Stopped at the start on `main` | Now |
| --- | --- | --- | --- | --- |
| 0.0002 | 0.10 / 0.12 | 0.23 / 0.30 | 59 | 0 |
| 0.001 | 0.14 / 0.15 | 0.11 / 0.24 | 15 | 0 |
| 0.01 | 0.14 / 0.14 | 0.11 / 0.30 | 4 | 0 |
| 0.05 | 0.14 / 0.14 | 0.14 / 0.15 | 0 | 0 |

f85db676 had no bound: up to 516 ms here (the reviewer saw 667). In 11 other kinds of scene the worst ray now asks at most 2.4 times the nearest-surface questions it asks on `main`.

**The Skatepark's sky light does not get faster, and costs slightly more work than on `main`:** 10.62 against 10.88 billion instructions, +2.5% (callgrind, three parks with their setup; the same on f85db676, where the times below were taken). In time, for the default park, that is within the noise: over 50 alternating runs each, the shortest was 569.9 ms on `main` and 572.0 ms now. The shortest was higher now in each of the five series of ten, by 1 to 23 ms. The medians say nothing: `main` against a copy of itself differed by up to 105 ms. Before #910 the shortest was 469 ms, on a quieter machine.

Its rays start just above a surface and go up, so they do not land on a shared top face. Three quarters of what the search costs there on 8d364eff came from rays that start on the border between two large ground fields: #943.

**Answers:**

| Rays | `main` | Now |
| --- | --- | --- |
| Corner layouts with a ray stopped at its start, of 400 | 63 | 0 |
| Wrong normal, start on the seam at the origin, of 6,000 (level / yawed / turned) | 2,605 / 2,254 / 1,723 | 0 / 0 / 0 |
| The same at 30 m | 2,374 / 1,734 / 1,648 | 6 / 4 / 5 |
| 0.01 mm above the seam at 30 m | 436 / 558 / 582 | 0 / 0 / 0 |
| 300,000 mixed rays: answers changed, of 289,764 near one solid | | 0 |
| The same, of 10,236 near two solids | | 259: 153 name another normal, 3 lie up to 0.17 mm further, none turns a hit into a miss or back |

**Against an exact answer:** 2.7 million random rays among boxes, sorted by layout, size and kind of start into groups (a scratch program, seeds not used while building the fix). Measured on f85db676; over 6.5 million rays with other seeds the head gives the same totals as f85db676 in every group:

| Fault | `main` | Now | Groups worse than on `main` |
| --- | --- | --- | --- |
| Stopped at the start, though the way is open | 22,176 | 156 | None |
| Passes through a solid | 167,422 | 167,535 | 37, together 113 rays |
| Names a face that the ray moves along or away from | 2,595 | 1,585 | None |
| Names a face hidden in another solid | about 55,000 more than now | | 99, together 545 rays |

## Verification

Risk level: Full (verify skill, step 2: engine code under `src/simulation`; the issue asks for Full)

The engine code last changed in 2c9a2612, the fix for review round 3; 04b720c8 adds tests only, and the three commits after it only add the reviewer's proposed checks to the review checklist. Rows without a commit ran on 04b720c8.

| Check | Result |
| --- | --- |
| The first 12 new tests on `main`'s `solid_scene.cpp` | 8 fail, among them those for points 2 and 3: 262 of 24,000 rays stopped in a corner, 459 of 10,800 checks on the seam |
| The two new tests for point 1's answers on `main` | Pass: they guard the answers, not the cost |
| The tester's five tests ([comment](https://github.com/SMB-M87/Kinetra/pull/944#issuecomment-8067300379)) | One failed on 82c6875b and passes since cab37fa0; one holds the cost of point 1 |
| Normals along the ray, of 3.2 million rays in corners and on seams (scratch program) | 0 on `main`, 696 before cab37fa0, 0 now |
| The new test with a corner on a floor of 100 m half extent (review round 2) | On `main` and on 8d364eff 600 of 3,200 rays are stopped at their start, now 0 |
| The new test with a wall behind thin panels (review round 2) | On 8d364eff 284 of 1,200 checks fail, on `main` and now 0 |
| The new test with thin panels on a large ground (review round 1) | On cab37fa0 614 of 1,600 rays go through, now 0; `main` stops them all but names another normal for 374 |
| Ten more new tests (review round 3) | Each part that the reviewer could take out now has a test that fails without it |
| The cost test, now with the gentle rise, 20 runs in `dev` and 20 in `asan` beside other work | No failure. The new ratio is about 2 and was 485 on f85db676, limit 10; the old limit of 40 is unchanged |
| `cmake --build --preset dev` with the impact table's targets for `solid_scene.cpp` | No warnings |
| `ctest --preset dev-fast -R '^kinetra_(camera_rig\|rolling_body\|rolling_body_property\|rounded_ridge\|solid_scene\|surface_mesh):'` | 340 of 340 pass |
| `ctest --preset dev -R '^kinetra_rolling_body_property:'` | 8 of 8 pass |
| `kinetra_solid_scene_tests` with the `asan` preset | 104 of 104 pass, and the cost test on its own |
| `clang++ -fsyntax-only` with warnings as errors; `clang-format --dry-run --Werror` | Pass |
| `python3 -B tools/check_comments.py`, `tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `-m unittest discover -s tools/tests` | Pass (812 run, 1 skipped; the unit tests last ran on 82c6875b) |

**Lab**, with the engine on 04b720c8, preset `dev`:

| Check | Result |
| --- | --- |
| `ctest --preset dev -V -R 'kinetra_skatepark_control_replay:first-ride'` | Passes, 1,200 ticks, fingerprint 80bc803da30d130d, the same as on `main` |
| `ctest --preset dev-fast -j2 -R skatepark` | 703 of 703 pass |
| Sky values of three parks | Bit for bit the same as on `main` |

Not run: the engine's other `slow` and `soak` tests, the Skatepark's soak tests and the `graphics` preset in both repositories.

## Review notes

- **Point 1 is not bit for bit `main`:** the three answers that lie further come from it. They are shallow rays that now give the answer from before #910.
- **What remains wrong:**
  - Starting on a floor's seam at 30 m, 4 to 6 of 6,000 rays still name another normal. The ones looked at slope less than 0.0007; the new test starts at a slope of 0.002.
  - **Worse than on `main`:** 113 of the 2.7 million random rays pass through a solid in groups where `main` had fewer. All but one start in a corner with thin panels just ahead. 111 of them pass through on `main` too when they start a little further along; `main` had wrongly stopped 109 of those in the corner. Of the other two, one meets the seam too late for the ray's reach to confirm it, and one starts 0.84 tolerances inside a slab and leaves through its top.
  - A level ray along a row of flush blocks before a rise of 0.0002 stops at the start of a next block: 52 of 60 for blocks of 0.2 m, 22 of 60 for 1 m. `main` stops all 60 at their own start.
  - Also worse in 99 groups: 545 rays name a face hidden in another solid, against about 55,000 fewer over all groups.
  - Not new, found by the tester: from the seam of two tiles 1 to 3 mm thick at 30 m, or 0.01 mm above it, up to 6 of 1,170 rays still pass between them to the ground (measured on 82c6875b). `main` does it more often.
  - Not new, as on `main`: a ray from the foot of two thin panels on a ground of 100 m or more can pass through their seam when it rises steeper than about 67 degrees, or, for panels that stand on the ground, flatter than about 11 degrees (22 for the thinnest). Seen for panels up to 10 of the ground's tolerances thick, the thickest tried.
- **Not held by a test:** the condition that only the first two steps count as leaving. Taking it out changed no test and no random total; it stays because it is what bounds the search.
- The contract page's *Known limits* should name what remains wrong above, and drop the corner and floor-seam limits of #910.

### For the next worker

- The floor and walls of a plain corner never fail on `main`; layouts where the floor runs on under the walls, with solids of unlike sizes, do.
- Leaving out the search whenever every solid is left at the start breaks *a ray that starts on or just above two joined curves is stopped at their seam higher up*.

Sessions: [worker](https://claude.ai/code/session_01PNJvEobfh6cU6PTf2LU1N6) · [tester](https://claude.ai/code/session_01PNJvEoCn354GDmgCgx18h6) · [reviewer](https://claude.ai/code/session_01PNJvEnamLt4ny4vfdo7S4B) · [orchestrator](https://claude.ai/code/session_01PNJvEnnxKnJkYqFyjmXJRU)

Effort: 416.4k tokens written (≈ 641 pages) · 84.8M read · $44.46 at 2026-12 prices, 21:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEobfh6cU6PTf2LU1N6","role":"worker","written":416426,"read":84804082,"usd":44.46081172,"model":"opus","at":"2026-12-25T21:50:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
