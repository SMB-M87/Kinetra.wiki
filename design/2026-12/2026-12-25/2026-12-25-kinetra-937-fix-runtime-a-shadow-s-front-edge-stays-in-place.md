# fix(runtime): a shadow's front edge stays in place when its map pixel changes size

*Pull request [SMB-M87/Kinetra#937](https://github.com/SMB-M87/Kinetra/pull/937), merged 2026-12-25 from `ext/911-shadow-front-edge`.*

## Problem

The front edge of a resting board's shadow steps when the map pixel under it doubles or halves (SMB-M87/Kinetra#867, *The front edge jumps*). Before a place asks the map for light it is lifted, so that a surface does not shade itself. Part of that lift ran along the surface normal. Seen from the sun that is also a move sideways, of up to 1.1 map pixels at 45°, so the shadow came out too short by an amount that grew with the pixel.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the lift goes | Along the sun's ray, which is no sideways move for the sun | The edge no longer moves with the size of the pixel |
| How high it goes | Exactly as high above the surface as before: 2.2 × slope + 1.5 × straight pixels | A flat surface keeps the same protection against stripes |
| **A limit on the way along the surface, moving map** | At most 2.6 map pixels, what a sun at 45° needs; the rest of the height stays on the normal, without a jump between the two | Without a limit a low sun carries the place through walls. A limit on the ray itself (3.7 pixels, tried) leaked more with a low sun: 19 mm against 11 mm behind a wall of 10 mm with pixels of 8 mm |
| **A smaller limit for the still map** | At most 1.7 of its pixels | Its pixel never doubles or halves while riders move, so the long way gains nothing there and lets light through at the foot of thin walls. "While pieces ride through a park no shadow is lost or doubled" fails up to 1.54, because the edges of still and moving pieces then differ too much at one pixel, and passes from 1.55. At 1.6 that pixel has 1 brightness level to spare, at 1.7 it has 4 |
| Not chosen: a longer way for the default sun (34.8°) | The limit stays 2.6 | That sun needs 3.8 pixels for the full way. From 2.8 on, "a wall two pixels of the map thick lets next to no light under its foot, three if it moves" fails; 2.7 passes but gains 0.3 mm. The leak depends on the limit and is about the same at every sun from 5° to 35°, so a limit that follows the sun only moves it. Numbers under *What and why* |
| Not chosen: a smaller lift | | Less of the 1.5 pixels toward the light would shorten the way along the surface, but it darkened more of the coarse round shapes |
| The picture of one group changes | Accepted; SMB-M87/Kinetra#911 left it open | A lone board's front edge (pixels of about 1 mm) moves out by 1.7 mm at 45° and by 1.0 mm at 30°. It ends 0.3 mm from the true edge at 45°, where it was 2.0 mm |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The front edge stays in place | Tighter bounds in the two edge tests; the park of 64 and 120 boards now has a front bound too | Graphics |
| The edge lies where a lone board has it | Bound on the distance in all these scenes | Graphics |
| No stripes | Flat surfaces at 1° to 70° to the sun, turned eight ways, sun at 3° to 70°; balls and tubes of 32, 16 and 8 sides | Graphics |
| No light at a foot | Walls of 0.5 to 4 map pixels, sun at 5° to 70°, each at four places inside a pixel; moving at 10 mm a pixel, still at 10 and 35 mm | Graphics |
| A low board keeps its shadow | At 0 to 0.1 m, compared with the old engine's numbers; still and moving | Graphics |

## What and why

Part of #911. The goal is reached with the sun at 45° and few riders close together; the default sun and crowds go on in #946.

With the sun at 45°, the front edge of a board's shadow now stays in place while two riders meet and part, also with seven others far away. **With the default sun (34.8°) it still steps by up to 8.8 mm there (14.2 mm before), and by up to 12.8 mm with nine boards close together (29.0 mm before). A denser crowd steps further: 21.0 mm with 20 boards on 20x20 m and 48.6 mm with 40 (58.6 and 75.3 mm before).**

**The goal of 4 mm is not met with nine boards close together, nor with 120 in a park: there the edge still steps by up to 10.2 mm (28.5 mm before).** The rest does not come from the lift: with no lift at all it is 10.1 mm. It appears only where the map pixel under the board becomes 15.7 mm. The map knows an edge to half a pixel, which at 45° is 11.1 mm on the ground. A finer pixel would be needed, and that is the grouping, which this change leaves alone.

The largest step from one frame to the next, sun at 45°, `moving_pixels` 1024:

| Scene | Before: step, distance from a lone board's edge | After | Bound in the test |
| --- | --- | --- | --- |
| Two riders who meet and part | 1.8 mm, 2.5 mm | 2.5 mm, 2.1 mm | 4 mm, 5 mm |
| The same two, seven others far away | 9.6 mm, 14.8 mm | **3.5 mm, 4.2 mm** | 4 mm (was 10), 5 mm (was 20) |
| Nine boards on 20x20 m | 28.5 mm, 33.7 mm | **10.2 mm, 10.9 mm** | 11 mm (was 30), 12 mm (new) |
| 120 boards on 120x120 m | 28.5 mm, 33.7 mm | **10.2 mm, 10.9 mm** | 11 mm, 12 mm (both new) |
| 64 boards on 120x120 m | 9.6 mm, 14.8 mm | **3.5 mm, 4.2 mm** | 4 mm, 5 mm (both new) |

Over 24 random fields each of 9, 64 and 120 boards (120 frames a field) the largest numbers are the same as in this table. The side edge is unchanged: 3.1 mm at most.

**The default sun, 34.8° high.** The largest step and the largest distance from a lone board's edge, measured at that height straight behind the board, not on the default's diagonal:

| Scene | Before | After | Bound in the test (new) |
| --- | --- | --- | --- |
| Two riders who meet and part | 8.9 mm, 11.4 mm | 6.4 mm, 7.5 mm | 6.5 mm, 7.6 mm |
| The same two, seven others far away | 14.2 mm, 22.2 mm | **8.8 mm, 12.9 mm** | 9 mm, 13 mm |
| Nine boards on 20x20 m, and 120 on 120x120 m | 29.0 mm, 37.0 mm | **12.8 mm, 16.9 mm** | 13 mm, 17 mm (nine boards only) |

What a longer way along the surface would give at this sun, and what it would cost. The light is the lit strip behind a moving wall at a map pixel of 10 mm:

| Limit | Step: two riders, with seven others, nine boards | Light behind a wall of 20 mm, 30 mm | Existing tests |
| --- | --- | --- | --- |
| **2.6 (chosen)** | 6.4, 8.8, 12.8 mm | 6.9, 0.7 mm | pass |
| 3.0 | 5.3, 7.4, 8.3 mm | 10.7, 2.2 mm | the wall fails |
| 3.4 | 4.6, 5.7, 5.7 mm | 15.5, 5.1 mm | the wall and the round shapes fail |
| 3.8 | 3.9, 4.2, 5.5 mm | 19.2, 9.1 mm | the wall and the round shapes fail |

**Denser crowds, found by the [tester](https://github.com/SMB-M87/Kinetra/pull/937#issuecomment-8070360928)** (twelve random fields, 80 frames each; no test holds these numbers). The largest step, before and after:

| Boards on 20x20 m | Sun at 45° | Sun at 34.8° |
| --- | --- | --- |
| 12 | 28.5, 10.2 mm | 29.0, 12.8 mm |
| 16 | 28.5, 10.2 mm | 44.3, 12.8 mm |
| 20 | 44.2, 10.2 mm | 58.6, **21.0 mm** |
| 24 | 28.5, 10.2 mm | 29.6, 12.8 mm |
| 40 | 66.4, **23.8 mm** | 75.3, **48.6 mm** |

The side edge passes 4 mm there too: 9.5 mm with 20 boards at 45° and 15.8 mm with 40, the same as before this change.

Lower suns step more: with seven others far away 12.4 mm at 30° (17.6 before) and 24.1 mm at 20° (28.8 before).

**With a sun below 45° the edge still moves with the pixel, but less.** How far the front edge of a board at 0.3 m falls short of the true edge, mean of eight places:

| Sun | Pixel about 1 mm: before, after | 2 mm | 4 mm | 8 mm |
| --- | --- | --- | --- | --- |
| 10° | 12.9, 12.0 mm | 24.4, 22.1 | 48.4, 43.8 | 109.6, 100.7 |
| 20° | 6.1, 4.7 mm | 12.1, 9.8 | 23.1, 18.3 | 46.2, 36.4 |
| 30° | 3.0, 2.0 mm | 7.1, 4.7 | 13.8, 8.7 | 27.8, 17.1 |
| 45° | 2.0, 0.3 mm | 3.1, 0.1 | 6.6, 0.4 | 13.7, 1.1 |
| 60° | 0.8, 0.2 mm | 1.6, 0.4 | 3.3, 0.7 | 5.6, 0.4 |

**The price: light at the foot of very thin walls.** Width of the lit strip behind a wall that stands on the ground, the widest of eight places inside a pixel.

What stands still, by the size of the still map's pixel. "First version" is 3c8aaff5, with the limit of 2.6 pixels for both maps. Each cell: old engine / first version / now, in mm:

| Wall | 10 mm, sun 20° | 10 mm, 45° | 10 mm, 70° | 35 mm, 20° | 35 mm, 45° | 35 mm, 70° |
| --- | --- | --- | --- | --- | --- | --- |
| 10 mm | 2.2 / 12.3 / 4.6 | 2.5 / 13.0 / 5.9 | 1.1 / 2.1 / 2.1 | 32.4 / 66.2 / 40.1 | 23.4 / 68.9 / 42.6 | 19.0 / 24.9 / 24.9 |
| 20 mm | 0 / 3.1 / 0 | 0 / 3.9 / 0.3 | 0 / 0 / 0 | 22.5 / 56.7 / 29.2 | 16.1 / 58.6 / 31.9 | 12.1 / 17.8 / 17.8 |
| 30 mm | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 12.5 / 46.3 / 18.5 | 9.0 / 49.0 / 23.1 | 6.8 / 11.4 / 11.4 |
| 50 mm | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0.7 / 26.5 / 2.4 | 1.7 / 28.9 / 8.9 | 0.2 / 1.5 / 1.5 |
| 70 mm | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 7.5 / 0 | 0 / 11.7 / 1.1 | 0 / 0 / 0 |
| 100 mm | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0.4 / 0 | 0 / 0 / 0 |

So a still wall is tight from about 2 map pixels, as before within 1.1 mm. Thinner ones still leak more than with the old engine: up to 19 mm more at a pixel of 35 mm.

Moving pieces, map pixel about 10 mm (before, after):

| Wall | Sun 5° | 20° | 45° | 60° | 70° |
| --- | --- | --- | --- | --- | --- |
| 5 mm | 11.3, 22.2 mm | 10.5, 20.8 | 6.7, 22.4 | 6.7, 11.8 | 5.6, 7.2 |
| 10 mm | 5.3, 16.6 mm | 4.0, 17.5 | 3.5, 17.1 | 3.0, 7.1 | 2.4, 3.8 |
| 20 mm | 0, 6.7 mm | 0, 5.3 | 0, 7.3 | 0, 1.2 | 0, 0 |
| 25 mm | 0, 2.2 mm | 0, 1.8 | 0, 3.9 | 0, 0 | 0, 0 |
| 30 mm | 0, 0 | 0, 0.1 | 0, 1.3 | 0, 0 | 0, 0 |
| 40 mm | 0, 0 | 0, 0 | 0, 0 | 0, 0 | 0, 0 |

A moving wall is tight from a little over 3 map pixels, where about 2 were enough.

**A low board gains.** Light left inside its true shadow, map pixel about 10 mm, moving piece (before, after):

| Board at | Sun 5° | 20° | 45° | 60° |
| --- | --- | --- | --- | --- |
| 0 m | 206, 201 mm | 51.9, 49.4 | 18.3, 18.2 | 9.9, 10.3 |
| 0.01 m | 239, 227 mm | 64.2, 54.2 | 19.5, 10.1 | 9.4, 4.8 |
| 0.03 m | 238, 226 mm | 61.9, 49.9 | 11.6, 1.7 | 9.8, 4.8 |
| 0.1 m | 235, 224 mm | 49.6, 37.6 | 11.0, 1.5 | 5.2, 1.7 |

**Stripes.** On flat surfaces none, before and after, at every slope and sun in the test. On round shapes, map of 1024 pixels, the largest difference from a picture without shadows (of 255), and the number of picture pixels that differ by more than 3 (six pictures, still and moving):

| Shape | Sun 3°: before, after | 25° | 45° | 70° |
| --- | --- | --- | --- | --- |
| Ball or tube of 32 sides | 0, 0 | 0, 0 | 1, 1 | 1, 1 |
| Ball of 16 sides | 9 (19), 9 (20) | 6 (6), 6 (6) | 10 (25), 11 (27) | 18 (135), 18 (145) |
| Ball of 8 sides | 18 (194), 18 (196) | 20 (225), 20 (235) | 39 (405), 39 (500) | 49 (1209), 50 (1369) |

A shape of so few sides already shaded itself where its smooth normals differ from its flat sides. It is at most one level darker, but the dark area on the ball of 8 sides grows by up to 23%.

## Release video

- **Title card:** A shadow that stays put
- **Plain narration:** Riders meet and part, and the shadow of the board at rest keeps its edge.
- **Programmer narration:** Each place now looks for the sun along the sun's own ray, so the size of a shadow map pixel no longer shifts the edge. Film a board at rest from close by, sun at 45°, while two riders meet and part behind it.

## Verification

Risk level: Full (verify skill's table: src/runtime/**)

On 12e3275a, with the train `integration/lit-scene-3` (2d6655f4) merged in, run by the tester (Linux, GCC; graphics offscreen with software OpenGL). The head 9ae684d5 only renames one test; on it that test, the formatting, comments and copies checks ran again, and passed:

| Command | Result |
| --- | --- |
| `cmake --build --preset graphics --target kinetra_scene_drawing_tests kinetra_engine_runtime_tests` | passed |
| `SDL_VIDEODRIVER=offscreen ctest --preset graphics -j2 -L graphics` | 459 passed |
| `cmake --build --preset gles3 --target kinetra_scene_drawing_tests`, then `SDL_VIDEODRIVER=offscreen ./build-gles3/kinetra_scene_drawing_tests -sf='*cast_shadows*'` | 100 passed |
| `cmake --build --preset dev --target` with the nine suites of the impact table's runtime row | passed, no warnings |
| `ctest --preset dev-fast -R '^kinetra_(file_dialog\|frame_history\|launcher\|presentation\|settings_view\|sound\|ui_explain\|ui_touch_controls\|ui_widgets):'` | 647 passed |
| Clang `-fsyntax-only` with the warnings of the pitfalls page, and `clang-format --dry-run --Werror` (23.1.5), on the two changed files | passed |
| `python3 -B tools/check_comments.py --base origin/integration/lit-scene-3`, `tools/check_docs.py`, `tools/check_copies.py --base origin/main` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 808 run, 1 skipped, none failed |

The tables of steps and of thin walls, moving and still, were measured again on the merged code (still walls up to 50 mm): the numbers are the same. The tables of low boards, stripes and the mean per pixel size are from before the merge.

Web, Windows and Lab ran on 96365457 only, before the merge: web and Windows compiled, Lab's `dev-quick` 3246 and its Skatepark graphics tests 54 passed.

**The tests catch the faults they are for.** The tightened and new front bounds fail on the old engine code with 9.6, 28.5, 14.8 and 33.7 mm. On the new code: without the limit of 2.6 pixels the wall and the round shapes fail, and with 2.6 for the still map the still wall fails; with the lift on the slope at 0.5 or 0 the flat surface fails; with it at 3.6, or a limit of 1 pixel for the moving map, the low board fails. Not caught by the flat surface: the slope part halved to 1.1 (the round shapes catch it).

The new test for the default sun fails with the old lift, and with a limit of 2.4.

**Not measured:** a real graphics card, a phone, the web and Windows builds as running programs, and the cost of a frame. The shader does a few more sums and reads the map as often as before.

## Review notes

Decided by the orchestrator on 25 December, on the user's leave of that day: this merges with the limit of 2.6 and does not claim #911 solved (the rest is #946), and the extra light at the foot of thin walls is accepted for the steadier edge. The user judges it by eye in the Skatepark later.

Please judge:

- **The light at the foot of thin walls**, the price above. For what stands still it is close to the old engine from 2 map pixels on; for moving pieces from a little over 3.
- **The bounds of 11 and 12 mm** with nine and 120 boards, in place of the 4 mm that was the goal.
- **The bounds for the default sun**, which hold what was measured, not the goal of 4 mm.
- The loop of the first edge test moved into a function that two tests share. Its bounds are the same, but the distance is now checked once on the largest value instead of on every frame.
- Existing tests got stricter only. The park test has a new name, because it now bounds the front edge as well as the side.

### For the next worker

- The two maps have different limits on purpose. A smaller one for the still map breaks the park test, a larger one leaks.
- The rest of the step is half a map pixel. It gets smaller only when the part under the board keeps a finer pixel (SMB-M87/Kinetra#913 works on the grouping).
- GCC accepts `heights.size()` of a local array inside a local struct; Clang does not.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDTYnZxifAXwmKnmF7) · [manager who finished it](https://claude.ai/code/session_01PNJvEprQVbjMGT2puyVEQu) · [tester](https://claude.ai/code/session_01PNJvEm9bjJtj9Rau1DSU75) · [orchestrator](https://claude.ai/code/session_01PNJvEnnxKnJkYqFyjmXJRU)

Effort: 53.0k tokens written (≈ 81 pages) · 9.0M read · $4.99 at 2026-12 prices, 16:22 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEprQVbjMGT2puyVEQu","role":"manager","written":52956,"read":9004037,"usd":4.99,"model":"opus","at":"2026-12-25T16:22:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
