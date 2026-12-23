# perf(simulation): a rolling body asks only the solids in its reach for their distance

*Pull request [SMB-M87/Kinetra#869](https://github.com/SMB-M87/Kinetra/pull/869), merged 2026-12-23 from `ext/864-solids-in-reach`.*

## What and why

A rolling body asked every solid nearby for its distance, for every wheel, round after round, also when that solid was far out of reach. Now it asks only the solids that can be in reach. The Skatepark lab's eight riders have three to ten times fewer ticks over 1 ms, and every ride stays the same, bit for bit.

Closes #864

How it knows without asking: a distance falls no faster than the point moves. A ball (a wheel or the weight) that was 50 cm from a solid and moved 10 cm is still at least 40 cm away.

- Each ball keeps, for each solid nearby, the last point it asked from and the answer. The search at the start of a step gives the first bound.
- A solid whose bound is out of reach is left out. The same point is never asked twice.
- `support` looks for the best surface under a wheel, so it also leaves out a solid that cannot beat the best one so far.
- This covers the 32 nearest solids. For one beyond those, only the bound of the search is used.

Eight riders that think ahead, reference park (208 solids), 6000 ticks, WebAssembly under Node, runs taken in turn, two each (the second within 0.1 ms and 0.4 percentage points; the worst tick within 0.3 ms). A real browser was not measured.

| Per tick, seeds 1 and 2 | #861 | With this change |
| --- | --- | --- |
| Average | 0.63, 0.64 ms | 0.40, 0.42 ms |
| Median | 0.59, 0.60 ms | 0.37, 0.38 ms |
| 99 of 100 ticks stay under | 1.7, 1.8 ms | 1.1, 1.4 ms |
| Ticks over 1 ms | 10.4%, 10.3% | 1.6%, 2.6% |
| Worst tick | 5.1, 5.6 ms | 4.0, 4.9 ms |

Eight more seeds, native release, one run each: ticks over 1 ms go from 10–27% to 2–6%, the worst tick from 2.9–5.9 ms to 2.2–4.9 ms.

One rider with random controls, WebAssembly: 43, 24, 25 -> 29, 16, 17 µs a step in the reference park, 18, 19 -> 12, 13 µs in a built park of 200 parts (563 solids).

**A tick can still take more than 1 ms**, one to six in a hundred. Of the steps over 100 µs that are left (1,109 of 279,421), 56% of the time and 75% of the distances asked are the look along the path of the board's bars (`board_share`, from #860). That is outside this issue and has its own: #889.

## Verification

Risk level: Full (Kinetra's impact table says Targeted for `rolling_body` and `solid3`; raised, because this decides which solids a step looks at)

On the head e012a036, with #861 and #860 at aeccf143 merged in:

- `cmake --build --preset dev`, then `ctest --test-dir build-dev`, slow tests included: 2921 of 2921.
- Web, Emscripten 7.0.3: `ctest --test-dir build-web -LE 'soak|slow' -R '^kinetra_(rolling_body|solid_scene|solid3|camera_rig)'`: 251 of 251.
- On 3378286d, before #860's last commit: address and undefined behavior sanitizers over the rolling body's and `solid3`'s tests without the slow ones: 164 of 164, no report.
- `rolling_body.cpp` with `-O3 -Wall -Wextra -Wpedantic -Werror`: GCC 14, clean; Clang 18, clean on 8819ee12.
- Windows: `rolling_body.cpp`, `solid_scene.cpp`, `solid3.cpp` and their tests with the same options: `x86_64-w64-mingw32-g++-posix` (GCC 13) and `clang++-18 --target=x86_64-w64-mingw32 -fsyntax-only`, clean. Nothing was run on Windows: CI skips it for a pull request into the train.
- `check_docs.py`, `check_comments.py`, `check_copies.py`, clang-format 23.1.5: clean.

The rides are the same as on #861:

- Fingerprints of two seeds of eight riders (6000 ticks) and of five long single rides: equal, native and in WebAssembly. Eight more seeds, native: equal.
- Kinetra-Lab's Skatepark tests (`ext/262-riders` at 29e8d906) with the recorded rides, the riders' and the slow ones, all but the soak tests: 272 of 278 pass. The same six fail on #860 and #861, with the same output line for line, `first-ride` among them; they come from the board of #860: on the train before it all 278 pass. With the Lab half of #827 (SMB-M87/Kinetra-Lab#1556 at 0f5b5f5c) on #869, which holds #861, all 299 pass; it changes what the two tests about a thin lip expect. That branch does not hold the riders of `ext/262-riders`.

New tests:

- "a solid's distance falls no faster than the point comes closer": the rule this rests on, for each kind of shape, near the origin and 300 m away.
- "solids nearby that a body never touches do not change its ride": 40 random rides with and without 700 blocks inside the concrete.
- "a body stands on a floor that is farther from it than forty other solids": the case beyond the 32 nearest.

The tester added four: the rule from a start inside a solid, other sizes and speeds of body, a ride over a floor beyond the 32 nearest solids, and a start inside a floor with forty solids above it. One of these tests counts how often its rides touch the ground; #860's newer board took that from over 400 to 384, with and without this change, so it now rides 60 times instead of 40 with the same limit. The tester's old-against-new comparison of 669 random rides with solids up to 20 m found no difference.

Deliberate faults, each caught by at least one test that passes without the fault: a bound a little too high, the movement left out of the bound, an answer given for another point, answers kept over a new search, a wrong limit in `support`, and solids beyond the 32 nearest dropped or mixed up with others.

The room for rounding is `touch_gap` plus 1e-5 of the coordinates and the search reach. A separate fuzz over all shapes, up to about 500 m from the origin, saw the rule broken by at most 3e-7 of the coordinates, over 30 times less. The tester measured at most 7% of the room for solids up to 100 m. **The limit:** the room follows the body's coordinates, not the size of a solid. For a tilted solid of 1 km or more near the origin the rule is broken by more than the room; the first ride that differed was at 20 km. A park has nothing near that size, so this is named and not repaired. The tests do not guard its size: with no room at all they all still pass, and with a bound 1 mm too high 12 fail (both on 8819ee12).

## Review notes

Stacked on #861, which is stacked on #860: until those merge, this page shows their changes too. This pull request's own change is `git diff origin/ext/847-rolling-sweeps...origin/ext/864-solids-in-reach`. It merges after #861.

### For the next worker

- The slow ticks that are left: #889, with the numbers.
- A new shape must keep this rule: what `nearest_surface` answers never falls faster than the point moves, outside a solid and inside it. An answer that is too low breaks it just as one that is too high. The two tests of the rule in `tests/solid3_tests.cpp` are the place to add the shape.

Resume notes:

- State: #860 at aeccf143 and #861's checked head are in this branch. Tester and reviewer are done; the reviewer approved 5f86aa10, and since then only #860's commits, `main` and the ride count of one test were added. It merges after #861.
- The six failing lab tests come from #860: three about thin lips and a ledge popped too late, "Falls all over the park keep the hips out of it ...", and the recorded first ride in `park_file` and `control_replay`. The Lab half of #827 (SMB-M87/Kinetra-Lab#1556) settles them: with it all 299 lab tests pass.
- Measuring: a program outside the repository, eight of Lab's riders in the reference park, 6000 ticks, seeds 1 and 2, built with `-O3` against each branch, native and with em++; runs of the branches in turn. Below 1000 ticks the slow ones hardly show.
- Decided by the orchestrator: a third step of #847's work, stacked on #861; Full; one Windows compile before the approval; no page writer until the train is on `main`.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFU3cHnGkGNGJSZb33) · [tester](https://claude.ai/code/session_01X7aQDEESmfYrYaF4PRJ3dk) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01X7aQDFU3cHnGkGNGJSZb33

Effort: 74.3k tokens written (≈ 114 pages) · 18.2M read · $8.73 at 2026-12 prices, 10:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFU3cHnGkGNGJSZb33","role":"worker","written":74343,"read":18179424,"usd":8.73,"model":"opus","at":"2026-12-23T10:13:22Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
