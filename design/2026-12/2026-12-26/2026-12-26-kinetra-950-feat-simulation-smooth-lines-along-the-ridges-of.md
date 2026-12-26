# feat(simulation): smooth lines along the ridges of a sparse grid

*Pull request [SMB-M87/Kinetra#950](https://github.com/SMB-M87/Kinetra/pull/950), merged 2026-12-26 from `feat/lab-580-grid-lines`.*

## Problem

A grid that holds a value in some of its squares (how often a square was used, how wet it is) shows on a map as blocks. A viewer wants the lines in it: smooth, joined where they meet, as wide as the value says, and calm while the values change. The input is sparse in a large world, its strips are about four squares wide with holes and ragged edges, and their highest part is about two squares wide.

Kinetra had nothing to build on for this. `path_smoothing.h` smooths a route that is already a line, `cell_grid.h` and `grid_areas.h` hold a whole raster, whose cost follows the area.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How lines are found | Fill single-square gaps and small holes, peel the ground from its edge inward until lines of one square remain, then prune, center and smooth them | Peeling never breaks or joins ground, so a strip gives one line, a ring a closed one and a patch no comb. Contours give two edges per strip; following the steepest rise breaks at every dip |
| Where the line lies | Squares that stand out from the ground on both sides are peeled last, and each point moves sideways to the middle of the values around it | The line follows the high part of a strip, also off its middle, and does not jump between two equal rows |
| Two thresholds | One call with the lower threshold; each point carries its value (the highest beside it, smoothed) | The caller draws the part below the upper threshold otherwise, and the two parts stay one line |
| Short side branches | Dropped when no longer than 1.5 times the depth of the ground at the crossing plus `shortest_branch` (3 squares); twice the depth on ground without a ridge | Ragged edges and corners make no twigs. The depth counts at the crossing, not at the deepest place of the branch, and an end on deeper ground than the crossing counts as longer, so a road into a wide place keeps its line |
| The last piece of a line | At a crossing with one long branch, the longest short one stays when it reaches past the corners of the ground at the crossing (1.5 or 2 times its depth) | A side bump does not take the end of a road with it, and the end of a wide ragged strip does not bend into a corner |
| Low ground beside a ridge | An end is taken back while a long piece of ridge lies as near as the edge of the ground, or nearer; the low last squares of a road stay | One line per strip of about four squares wide, the use this is for, and per wider strip with straight edges. From about 12 wide with uneven edges a low line can stay (*Known leftovers*). A low side road that leaves the strip keeps its line |
| Ends | A line ends about half a strip's width before the strip does | A round end drawn as wide as the strip reaches the edge |
| A patch about as wide as long, and a single square | A line of one point | Nothing worn vanishes silently; the caller decides whether a dot is worth drawing |
| How long such a patch may be | The same lying and upright; 2 by 3, 4 by 6 and 6 by 8 squares are one point, 2 by 4 is a line | Peeling starts at the right, so an upright patch an even number of squares wide keeps a line one square longer than the same patch lying. Until `ad362c13`, 2 by 3 gave one point lying and three upright |
| Closed gaps | One square, along the eight directions of the grid, and holes of up to 12 squares. A line one square wide that goes 1 down for every 2 across stays broken at a missing square, whatever `bridged_gap` is | With two squares, two strips side by side melted into one line between them, on ground nobody used |
| Same result everywhere | Squares are sorted first and peeled in order of depth; only `+ - * /` in `double` | No order of arrival, no hash order and no library function can change a bit |

### The recorded fingerprint

`tests/ridge_lines_tests.cpp:602` compares three networks with values recorded earlier in this pull request; they were never on `main`. The fix of the tester's findings (`3ad3c7b4`) changes the lines on purpose: depth is measured alike in every direction, squares are peeled in order of that depth, and centering looks only at connected squares. So the values no longer match. GCC and Clang agree on the new ones.

| Network | Recorded | Now |
| --- | --- | --- |
| 1 | 1266983569872640069 | 4434834748309728791 |
| 2 | 17096325831624082614 | 16074885569286862125 |
| 3 | 5315379173305171760 | 11864861563368918020 |

The user agreed on 2026-12-25 to record these three values anew. `2c6c9a0e` changes only them. The later fixes `ad362c13`, `fa3a5321` and `535a277a` leave them as they are.

**The size 2 by 3 stays in the test.** "A square patch turned any way gives one point near its middle" failed at half width 1.5, because there the ground is sometimes 2 by 3 squares. An earlier version of this description wanted to replace that size. The contract speaks of patches *about* as wide as long, and the code already gave one point for 2 by 3 lying and for 3 by 5. So the test was right, and the code is fixed.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Lines stay single | A strip of 1 to 6 squares, both ways and slanted; a crossing of 1 to 5, straight and slanted; a ring; even and ragged patches; holes in a strip; empty; one square | Targeted |
| Joined where lines meet | Arms of a crossing share one point to the bit; every meeting in 20 random networks has three or more lines; no link of two squares or less in 150 | Targeted |
| Ends | A bump of 1 to 5 squares at each place near the end of a strip, in four directions; a deep road with a bump near its end; ragged strips 20 and 30 wide; two roads that become one and end in a wide place, in 48 directions; a road with a low end | Targeted |
| Low ground beside a ridge | Strips with straight edges, 6 to 30 wide and 60, 100 and 300 long, the ridge at every place; two lanes 3 to 14 apart; a low side road out of a strip | Targeted |
| Lines stay calm | 25 random networks with up to 12 changes of one square each; every value 5% higher | Targeted |
| The same on every compiler, and for every order | A recorded fingerprint of three networks, run with GCC and Clang; reversed and shuffled squares | Targeted |
| A patch, lying or upright | Widths 1 to 12, up to 8 squares longer: a point in both or in neither; square patches turned in 24 directions | Targeted |
| Each part of the rules | Ground of changing width keeps its line in the middle; points stay evenly apart when the values differ; a side branch needs more length on wider strips; a branch too short after two meetings became one is dropped; a ridge of one to three rows; a cross with short arms | Targeted |
| Border, scale, bad input | Moved by whole squares and below zero; at the largest index; cell size and origin; refused settings and squares | Targeted |

## What and why

Step 3 of SMB-M87/Kinetra-Lab#580, from the plan in SMB-M87/Kinetra-Lab#1742. Part of SMB-M87/Kinetra-Lab#580.

`ridge_lines(squares, settings)` in `kinetra/simulation/ridge_lines.h` turns a sparse list of squares with a value into smooth lines with a value at each point. Headless; no color and no width. A line says whether it is closed and whether each end is joined to others.

**How far a change reaches.** Measured on `2eef91ae`. In 85,978 random changes of one square (taken away, added, or its value times 0.5 to 3) in networks of about 1,200 to 1,700 squares, everything beyond this distance from the square stayed the same to the bit:

| Share of the changes | Squares |
| --- | --- |
| half | 8 |
| 99% | 11.3 |
| 99.9% | 15.9 |
| all | 43.3 |

**This is measured and not a limit.** The test looks at 25 networks and asks for at most 48 squares there, and at most 12 for 98 of 100 changes. The reviewer found a change that reached 49.0 on `f4ac898c`; it reaches 42.5 now. On long strips it goes much farther: where two lanes run side by side on the same ground, they are tied to each other at one place about halfway, and that place can move. On strips of 300 squares one change reached 212, as it did before the last fixes.

**Cost** follows the number of filled squares, not the area. Measured on `2eef91ae`, Release build (`-O2`), best of 15, on this container; `f4ac898c` beside it in the same run:

| Squares | World | Time | Per square | Before |
| --- | --- | --- | --- | --- |
| 539 | 100 x 100 | 0.33 ms | 0.61 µs | 0.55 µs |
| 22,348 | 400 x 400 | 18 ms | 0.80 µs | 0.69 µs |
| 370,646 | 1,600 x 1,600 | 0.52 s | 1.39 µs | 1.24 µs |

A solid patch costs 0.16 to 0.18 µs per square, from 100 x 100 to 800 x 800.

## Verification

Risk level: Full (Kinetra's impact table: a public header, and `CMakeLists.txt`).

**On `87416348`.** It differs from `2eef91ae` only in the name of one test. The suite with `dev`, the Clang syntax check, clang-format and the Python checks ran again on it; the other checks and all measurements ran on `2eef91ae`.

- `cmake --build --preset dev --target kinetra_ridge_lines_tests`: no warnings. `ctest --preset dev-fast -R '^kinetra_ridge_lines:'`: 50 of 50 passed, the fingerprint included, with its recorded values unchanged.
- Of the nine new tests, seven fail on `f4ac898c`. The other two guard against simpler forms of the fix: one bends the ends of ragged strips into corners, one shortens a road whose last squares are low.
- The same suite outside CMake with `clang++ -O2` and with GCC's address and undefined-behavior sanitizers: 50 of 50 passed each.
- 60,000 random grounds under the same sanitizers, and 900 networks moved far away: nothing found.
- `clang++ -fsyntax-only` with the shared warnings as errors on both `.cpp` files; `clang-format --dry-run --Werror` on the three files; `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --base origin/main`: passed.
- `python3 -B -m unittest discover -s tools/tests`: 8 of 812 fail, all in `test_check_docs.py`: they expect `Kinetra` where this clone's remote is spelled `kinetra`.
- Parts of the rules taken out or changed one at a time, 36 in all, 11 of them on the new rules, in copies outside the repository: a test besides the fingerprint fails for each.
- Not run here: the full `dev` suite, Windows and the browser build. CI runs them.

| Measured, 1,500 networks of the reviewer's kind unless named otherwise | `f4ac898c` | `2eef91ae` |
| --- | --- | --- |
| Networks where a square of value 4 or more lies over 10 squares from every line | 69 | 42 |
| The farthest such square | 21.7 | 15.6 |
| Seeds 1 to 400, any worn square over 8 / over 10 squares away | 92 / 27 | 77 / 17 |
| Strips with straight edges and a ridge of 1 to 3 rows, 4 to 30 wide, 60 to 400 long, that get more than one line | 7,873 of 15,552 | 1 of 15,552 |

## Review notes

- The peeling is the part to check: `Thinning::peel` looks only at squares whose surroundings changed, so its work follows the squares and not the width of the ground.
- Where a high ridge runs into the straight edge of much wider ground, the last few points bend toward the middle of that ground. The test looks at the line between 10 squares from each end.

- **Known leftovers.** They stay as they are; none has an issue.
  - Two flat strips that cross at 45 degrees get two meetings.
  - Strips 6 to 10 wide that are highest in the middle grow a twig in some bends: 16 of 1,200 at 60 degrees, 1 of 1,200 at right angles.
  - Two thin arms of about 10 squares that run into each other at a sharp angle can both be dropped, because the ground where they meet is deep.
  - A last part that is short for the ground at its crossing is dropped at a crossing with two long roads: up to 1.5 times the depth plus 3 squares, or twice on flat ground. So the ends of a flat strip of 17 by 80 around a hole of 7 by 7 lie on that limit: the right one, 37 squares long, has its line and the left one, 36 long, has not. From 86 long both have it.
  - Two roads that meet at the very edge of a small wide place, up to 8 squares in radius, may stop at that edge.
  - Two lanes on the same ground are tied by one short link, about halfway, and that link can jump when one square changes.
  - **Low ground beside a ridge, uneven edges.** From about 12 squares wide a line of its own can stay on the low ground. Up to 10 wide the reviewer found almost none (1 of 84 strips at 120 long). The reviewer's count of strips with more than 10 squares of line on low ground, a ridge on two rows at every place, `f4ac898c` and then `2eef91ae`:

    | Edges uneven by | Length | 10 wide | 12 wide | 14 wide | 16 wide | 20 wide |
    | --- | --- | --- | --- | --- | --- | --- |
    | Up to 1 square | 60 | 1, 0 of 84 | 23, 19 of 108 | 55, 31 of 132 | 69, 40 of 156 | 79, 45 of 204 |
    | Up to 2 squares | 60 | 0, 0 of 60 | 4, 2 of 84 | 34, 25 of 108 | 62, 43 of 132 | 90, 63 of 180 |
    | Up to 2 squares | 120 | 0, 0 of 60 | 1, 2 of 84 | 42, 31 of 108 | 67, 50 of 132 | 113, 76 of 180 |

  - **Short wide ground with uneven edges got worse** with these commits: with edges uneven by up to 2 squares, ground of 30 by 45 went from 1 to 50 of 300 with more than one line, and 16 by 24 from 0 to 30 of 300.
  - A road of 25 squares that starts at the edge of a flat patch of 30 by 60 and ends inside it gives one point with the patch's low value. Mostly from before these commits.
  - In strips from 12 wide on where the ridge stops before the strip does, the line can end up to a strip's width too early. Mostly from before these commits.

### For the next worker

- Call it once with the lower threshold and draw by `value`: below the upper threshold the dotted trace, above it the road.
- A loose speck is a line with neither end joined and few points; skip it by `points.size()`. A line of one point has no direction.
- At about 0.8 µs per square, 5,000 squares cost about 4 ms in one frame, once per simulated second. Count the squares of the large world before deciding whether that needs spreading.
- When a strip breaks or closes, a whole line can appear or vanish: fade lines in and out. The short link between two lanes on the same ground can jump along them too: on two lanes 100 long, about 4 of 100 changes of one square changed something more than 20 squares away, up to 94. Fade that link as well.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkckbHwxktyMBSRCxX) (step 3 by its subagent) · [tester](https://claude.ai/code/session_01PNJvEodYosFVLjgfwA3t3c) · [reviewer](https://claude.ai/code/session_01PNJvEpTGCpa14LijKqUDAz) · [orchestrator](https://claude.ai/code/session_01PNJvEovkQPDGojT4eSYbGW)

Effort: 537.0k tokens written (≈ 826 pages) · 79.5M read · $47.67 at 2026-12 prices, 23:42 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkckbHwxktyMBSRCxX","role":"manager","model":"opus","step_model":"opus","written":537020,"read":79502133,"usd":47.67423804,"at":"2026-12-25T23:42:14Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
