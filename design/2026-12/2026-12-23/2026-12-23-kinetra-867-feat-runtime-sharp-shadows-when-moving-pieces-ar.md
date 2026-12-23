# feat(runtime): sharp shadows when moving pieces are far apart

*Pull request [SMB-M87/Kinetra#867](https://github.com/SMB-M87/Kinetra/pull/867), merged 2026-12-23 from `ext/788-shadow-parts`.*

## Problem

One shadow map covers all moving pieces. The farther riders are apart, the larger a pixel of that map, and a place is lifted by the size of such a pixel before it asks for light. So the shadow of a board close to the ground fades, and is gone at 60 m. Measured on the train with #825, `moving_pixels` 1024, the sun at 45° (237 is full shadow, 388 full sun):

| Boards apart | Board at 0.08 m | 0.15 m | 0.3 m | 0.6 m |
| --- | --- | --- | --- | --- |
| 2 to 15 m | 237 | 237 | 237 | 237 |
| 30 m | 288 | 246 | 276 | 243 |
| 60 m | 388 (none) | 331 | 305 | 330 |

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to keep the pixels small | Pieces that stand together get their own part of the one map | The empty ground between riders takes no pixels. Every rider keeps a shadow, also the far ones a watcher flies to |
| Not chosen: cover only the pieces near the eye | | Shadows of far riders would vanish and pop back while the eye moves |
| Not chosen: a second map for near pieces | | Every shape near and far is drawn once more: more draws and triangles, against a budget of 40 draws |
| What stands together | Seen from the sun, each piece is a square around its bounding sphere; squares that touch or nearly touch become one group | Up to nine groups never overlap as the sun sees them, so a place on the ground asks at most one part. With more than nine they may overlap, by the row below |
| How the map is divided | By the number of groups: whole for one, 2 by 2 up to four, 3 by 3 up to nine | One group is the picture from before, bit for bit |
| **Added while building:** when the whole map is finer | With up to nine groups the map stays whole only when it is finer than the bluntest part; on a tie it is divided. With more than nine, only the group nearest the eye and those next to it decide. The margin of 9/8 counts only on the way from whole to divided | A part is then never blunter than the one map of the same frame was, and one wide piece does not take the sharpness from all (the tester's findings 2 and 3). Two exceptions are in *Limits*: far groups when there are more than nine, and a very wide piece when there are nine or fewer |
| More than nine groups | Two groups are joined until nine are left, each time the pair whose part looks finest from the eye. The group nearest the eye, and up to seven beside it, join last. Above twenty groups the farthest are joined into one first | What is near the eye stays sharp, and the work is bounded by a count, not by a clock |
| **Changed after the test:** parts may overlap | With more than nine groups, two groups join only where a piece would lose its shadow, or the soft rim of it, under another part. Before, every overlap joined two groups, and a park of 65 pieces chained into one | In a simulation of a 120x120 m park the nearest piece keeps its sharp part in 99.5% of the frames with 64 pieces and in 100% with 120. Before this rule, on f4c94d0b, that was 18% and 0.5%. Worst time to form the groups: 0.54 ms with 64 pieces and 0.18 ms with 120 on a quiet machine; once 4.4 ms with 64 while other builds ran. With 1000 pieces 3.8 to 7.6 ms |
| **Changed after the test:** which part lies on top | The smaller square, not the one nearer the eye | It has the finest pixels, so the overlap gets the sharpest shadow wherever the eye is. The two differ when a near group has grown wide and a smaller, farther one lies inside its square |
| **Changed while building:** the size of a part's pixel | A power of two on the scale of the *whole* map, not a side of a power of two for the part itself | The two differ only at 3 by 3. As first planned, a rider wider than 2 m among eight got 84 pixels a metre, below the 127 of eight riders standing 2 m apart before; now it gets 127. A rider up to 2 m wide gets 127 where the first form gave 169 |
| Steadiness | The middle of a part on a whole pixel, as before | A board at rest must not get a crawling shadow while another moves |
| Draw calls | One draw for each shape, as before; the vertex shader finds the part, by the bounding sphere of the piece | No extra draw or triangle. By sphere and not by corner, one piece can never be spread over two parts |
| Cost for each pixel | A place outside every part skips the four reads of the map | See point 4 |
| Public interface | None: `Shadows::moving_pixels` stays the size of the whole map | An application gains without a change |

### The orchestrator's four points

| Point | How it is met | Measured |
| --- | --- | --- |
| 1. No visible jump when the grouping changes. **Met for the side of a shadow. NOT met for its front edge, nor for a farther board with more than nine groups** | Two groups join when the gap is under 1/8 of the narrower one and part again above 1/2; the pair that was joined keeps a favour when there are more than nine, and a whole map is divided only with 9/8 to spare. The renderer remembers the groups of the last frame for this | Side edge: at most 3.1 mm a frame (bound: 4 mm). Front edge: up to 28.5 mm a frame, see *The front edge jumps*. With more than nine groups a farther shadow comes and goes, see *A farther shadow comes and goes*. A rider who hovers at the limit changes the parts at most once |
| 2. Never blunter than before | The rows above on the size of a part and on when the whole map is finer | Pixels a metre for 1, 2, 4 and 8 riders far apart, next section |
| 3. One group is the picture from before | The same view, the same arithmetic in the shader; the program for refused shadows is untouched | 1,032 pictures against the old engine: equal, except the 29 of scenes with two boards far apart |
| 4. Cost | Places outside every part skip the reads; the nine comparisons are written out, because a loop over them was slower in a first, noisy run | Nine parts: 206 ms a frame against 259 ms before, on a machine that was not quiet; 184 against 216 on a quiet one, before the overlap rule |

### The front edge jumps: point 1 is not met there

When the pixel of a part doubles or halves, the front edge of a shadow steps. An earlier version of this text said that the edge moves at most 2.5 mm. That was measured on a row along the front edge, at the shadow's corner, and is no measure of either edge. Measured in the middle of each edge, the largest step of a resting board's shadow from one frame to the next:

| Scene | One map (653d4173): side, front | This change: side, front |
| --- | --- | --- |
| Two riders who meet and part, nobody else | 4.2 mm, 9.2 mm | 2.3 mm, 1.8 mm |
| The same two, with seven others far away | 0, 0 | 2.4 mm, **9.6 mm** |
| Nine boards on 20x20 m | 34.3 mm, 49.1 mm | 3.1 mm, **28.5 mm** |
| Eight boards on 60x60 m | 32.6 mm, 19.5 mm; no front edge to see in 23% of the frames | 2.4 mm, **9.4 mm** |
| 120 boards on 120x120 m | no step; no front edge to see in any frame | 3.1 mm, **28.4 mm** |

Front steps over 4 mm, one map against this change: 54 and 46 of 6,275 frames with nine boards, 10 and 9 with eight (of 10,765 and 14,033 frames that show the edge), none and 76 of 22,593 with 120. These counts are from an eye 4 m from the board; the first three rows are from the scenes of the tests, the nine boards over 60 random fields.

**In one scene the bound is looser than what one map shows.** For two riders who meet and part with seven others far away, one map has no step at all, and the test allows 10 mm. One map has no step because its front edge is wrong all the time: its pixels stay coarse, and the edge lies 71.6 mm from where a lone board has it, in every frame. With this change the edge lies at most 14.8 mm from there (bound in the test: 20 mm), and moves inside that range.

The orchestrator accepted the front edge as a limit; SMB-M87/Kinetra#911 follows it up.

### A farther shadow comes and goes: point 1 is not met with more than nine groups

Found and measured by the review. With more than nine groups, the shadow of a board that is not the nearest to the eye can appear or vanish in one frame while others ride. A board at rest 16 m from the eye, the others 0.1 m a frame on 40x40 m, 12 random fields of 200 frames, the sun at 45°, `moving_pixels` 1024. A jump is a change of at least half a full shadow from one frame to the next; each row has about 2,200 frames.

| Pieces | Board at | One map (653d4173): full shadow in, jumps | This change: full shadow in, jumps |
| --- | --- | --- | --- |
| 8 | 0.15 m | 0% of the frames, 0 | 100%, 0 |
| 8 | 0.3 m | 15%, 2 | 100%, 2 |
| 12 | 0.15 m | 0%, 0 | 57%, **16** |
| 12 | 0.3 m | 11%, 2 | 94%, **13** |
| 16 | 0.15 m | 0%, 0 | 13%, **12** |
| 16 | 0.3 m | 3%, 1 | 83%, **27** |

Another pair of groups joins as the riders move, so the pixel of a group 10 to 30 m from the eye can change by up to 32 times in one frame. The shadow is there far more often than with one map, and eight riders in eight groups are not affected. The tests for jumps follow only the board near the eye. SMB-M87/Kinetra#913 follows it up.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A low board keeps its shadow | The table above at 2, 5, 15, 30 and 60 m, with 2 and with 8 riders spread over a park: at least 90% of full shadow at 0.08 m for the board near the eye | Graphics |
| One group is unchanged | Pictures equal byte for byte to the branch below | Graphics |
| No shadow is lost, doubled or cut at the rim of a part | Pieces in a grid, in a row that touches, and crossing from one group into another, against a map large enough to need no parts | Graphics |
| Shadows cross groups | A rider's shadow falls on another rider's board and on the ground under them | Graphics |
| Ten and more groups | All have a shadow, the near one is as sharp as with nine, in every random field up to 120 pieces and in nine of ten with 200; no part drawn above another cuts the soft rim of a shadow | Graphics, and the grouping alone without OpenGL |
| No visible jump | The side and the front edge of a resting board's shadow, each in its middle, in the first three scenes of *The front edge jumps*; the side alone in parks of 64 and 120 boards | Graphics |
| Nothing crawls | The existing test of a board at rest, and one with a third board that joins and leaves a group far away | Graphics |
| A map of 0 or 64 pixels, a refused map, a sun overhead, scenes in a part of the window | The existing cases, and the smallest map with nine groups | Graphics |
| Draws, triangles, questions to OpenGL | Counted: the same as before | Graphics |
| Speed | Skatepark on the web in software, before and after | Web build |
| Web and Windows compile | Both once, before the approval | Build |

## What and why

Closes #788

Riders far apart each keep a sharp shadow, also with the board close to the ground. The one shadow map of moving pieces is now divided into up to nine parts, one for each group of pieces that stand together as the sun sees them.

Pixels of the map for each metre under the bluntest rider, `moving_pixels` 1024. "Together before" is read from the depth map of the engine without this change:

| Rider, and how far apart "together" is | Riders | Together before | 15 and 40 m apart before | 15 and 40 m apart now |
| --- | --- | --- | --- | --- |
| 1.9 m wide, 2 m | 1, 2, 4, 8 | 509, 255, 255, 127 | 509; 31 and 16; 31 and 16; 31 and 7 | 509, 255, 255, 127 |
| 2.1 m wide, 2 m | 1, 2, 4, 8 | 255, 127, 127, 127 | not measured | 255, 127, 127, 127 |
| 3 m wide, 3 m | 1, 2, 4, 8 | 255, 127, 127, 63 | 255; 32 and 16; 32 and 16; 16 and 8 | 255, 127, 127, 63 |

The widths come from the Skatepark lab: a rider with board is 1.3 to 1.9 m wide seen from the sun (median by hour) and at most 2.14 m.

**Limits:**

- Point 2 is about riders far apart. Riders who touch as the sun sees them share a part. In 300 frames of eight riders in the lab, the bluntest part had 127 pixels a metre in 222 frames, 64 in 74 and 32 in 4. The one map had 32 or 16 in nearly all frames.
- **The front edge of a shadow can jump**, see *The front edge jumps*.
- **Dense fields stay as they were.** On 40x40 m the piece near the eye keeps its sharp part in 35% of the frames with 64 pieces and in 1.5% with 120. In most of the others the map stays whole, which is the picture from before.
- **With more than nine groups, the shadow of a board that is not the nearest comes and goes** while others ride: 12 to 27 jumps in about 2,200 frames with 12 and 16 pieces, where one map has at most 2. See *A farther shadow comes and goes*.
- With more than nine groups, a far group can be up to 4 times blunter than the one map was, mostly beyond 15 m from the eye; the near one is not.
- The size of a part still changes in one step at a power of two, as the whole map did. With more than nine groups a farther part can change by up to 32 times in one frame.
- With up to nine groups, one very wide group still makes the map whole for all. With eight riders 30 m apart, a mover of 20 m leaves the near board its part; one of 22 m takes it away (0.063 m a pixel instead of 0.004 m).
- Inside the margin of point 1 the parts depend on the frame before, so two histories can give a slightly different sharpness.
- A moving piece wider than the haze, or beyond it, casts no shadow while the map is divided. Such a piece never counted for the map, but its shadow could fall inside it. One that lies in the rim of a group can still leave a strip of up to 3.7 map pixels beside another group (by calculation only).

## Release video

- **Title card:** Eight riders, eight sharp shadows
- **Plain narration:** However far the riders spread over the park, each board keeps its shadow on the ground.
- **Programmer narration:** The shadow map is divided over the groups of riders the sun sees, so its pixels go to riders and not to the empty ground between them. Film the Skatepark lab in WATCH with eight riders, seed 1, the drone behind one rider while the others ride away.

## Verification

Risk level: Full (verify skill's table: `include/kinetra/**` and `src/runtime/**`)

On head d72822f4, which holds `integration/lit-scene-2` at 653d4173 (Linux, GCC; graphics offscreen with software OpenGL):

| Command | Result |
| --- | --- |
| `cmake --build --preset graphics --target kinetra_scene_drawing_tests kinetra_engine_runtime_tests` | passed |
| `SDL_VIDEODRIVER=offscreen ctest --preset graphics -j2 -L graphics` | 435 passed |
| `cmake --build --preset gles3 --target kinetra_scene_drawing_tests`, then `./build-gles3/kinetra_scene_drawing_tests -sf='*cast_shadows*'` | 76 passed |
| `cmake --build --preset dev --target` with the nine suites of the impact table's runtime row | passed, no warnings |
| `ctest --preset dev -j2 -R '^kinetra_(file_dialog\|frame_history\|launcher\|presentation\|settings_view\|sound\|ui_explain\|ui_touch_controls\|ui_widgets):'` | 643 passed |
| `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the three changed `.cpp` files | passed |
| `clang-format --dry-run --Werror` on the five changed files | passed |
| `python3 -B tools/check_comments.py --base origin/integration/lit-scene-2`, `tools/check_docs.py`, `tools/check_copies.py --base origin/integration/lit-scene-2` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, 1 skipped, none failed |
| Web: `cmake --build --preset web --target kinetra_runtime` (Emscripten) | passed, compiled only |
| Windows: `kinetra_runtime` and the object of `cast_shadows_tests.cpp` (MinGW GCC, warnings as errors) | passed, compiled only: not linked, not run |

**The picture of one group.** A hash of every frame of the 43 cases that were in `cast_shadows_tests.cpp` before, and of 400 random scenes with one group (sun, place up to 3 km out, map of 16 to 2048 pixels, with and without still pieces), from the old and the new engine on the same machine, compared again on the engine code of this head. The 29 that differ are the scenes with two boards far apart. Another 1,200 pictures with two to nine groups that do not meet are equal before and after the overlap rule. In the repository, a test pins where five such groups lay in the map of the old engine.

**The new cases catch the fault they are for.** Each of these changes makes at least one fail. For the overlap rule: the near groups do not join last, no group as near as the nearest is kept apart, no soft rim below another part. For the edges: the lift along the normal doubled, the map always whole. Tried on f4c94d0b and not again: no margin between joining and parting, always dividing, no clamp at the end of a part, no room around a part, no favour for the pair already joined, sharpness without the distance to the eye. Not caught: a border of a part narrower by two pixels, and drawing a piece that lies outside every part (one wider than the haze or beyond it) as if it were in the first part.

**Cost.** The Skatepark lab at SMB-M87/Kinetra-Lab#1534's 53192f06, in Chromium with software drawing (SwiftShader), 1280x720, on 4 cores. Engine e7d728c7 before, which has the shadow code of 653d4173, and this branch after. Both draw the same frames, one at a time, with a read of one pixel to wait for the drawing. Runs alternate, 30 frames each.

| Case, one sample | Before, median (spread of the runs) | After | Runs of each | Load average | Branch at |
| --- | --- | --- | --- | --- | --- |
| Nine parts | 259 ms (240 to 277) | 206 ms (195 to 246) | 10 | 3.2 to 3.8, another session ran tests | f7629437, the engine code of this head |
| Eight riders, eight parts | 234 ms (226 to 255) | 203 ms (191 to 250) | 10 | 3.1 to 4.0, the same | f7629437 |
| Nine parts | 216 ms (211 to 234) | 184 ms (176 to 188) | 12 | 0.3 to 1.4 | f0c8b34b |
| Eight riders, eight parts | 218 ms (212 to 223) | 183 ms (163 to 190) | 10 | 0.3 to 1.4 | f0c8b34b |
| Nine parts, four samples | 298 ms (297 to 308) | 255 ms (254 to 260) | 3 | 0.3 to 1.4 | f0c8b34b |

Frame by frame, by the fastest run of each, the new engine was slower in none of the 30 frames with nine parts and in 4 with eight riders on f7629437, and in at most 2 on f0c8b34b. For nine parts, two copies of a rider were added to the eight of the lab.

**Draws and triangles**, the 3D scene with its shadow maps, eight riders in the lab, native with software OpenGL, 320 frames on f0c8b34b and 50 on f7629437 with the same counts:

| Frame | Before | After |
| --- | --- | --- |
| Usual | 34 / 148,479 | 34 / 148,479 |
| The first, which draws the map of what stands still | 35 / 227,741 | 35 / 227,741 |

The counting harness wraps the indexed draws; the sky, one draw of one triangle, is added by hand.

**Not measured:** a phone, a real graphics card, and the look on a screen outside software drawing. The browser build of the engine's own tests was not run.

## Review notes

**Please judge the change of the edge test by itself** (the last two commits, only `tests/cast_shadows_tests.cpp`). It replaces the measure of an existing test, and two of its bounds for the front edge are wider than the 4 mm there were:

| On the same engine code | Old measure: one row, at the corner | New: side | New: front |
| --- | --- | --- | --- |
| Riders together, apart and away, without and with seven far ones | 2.5 mm, bound 4 mm | 2.4 mm, bound 4 mm | 9.6 mm; bound 4 mm for two riders alone, 10 mm with the seven |
| Nine boards on 20x20 m | not tested | 3.1 mm, bound 4 mm | 28.5 mm, bound 30 mm; one map shows 49.1 mm |
| A park of 64 and 120 boards | 0.8 mm, bound 4 mm | 3.1 mm, bound 4 mm | **no bound in the test**; 9.6 mm with 64 and 28.5 mm with 120 over 24 random fields |

- For two riders with seven far ones, judge both checks: the 10 mm a frame, looser than the 0 of one map, and the 20 mm from a lone board's edge, where one map is 71.6 mm off.
- Two of the three fields with 120 boards in the park test are new, because the old ones showed no step at all.

The tester's tests are unchanged. The test of this branch "of two pairs that look alike from the eye the same one stays joined" got another scene, because the nearest piece now joins last; its checks are the same.

**For the writer**, after the merge: *Shadows in a lit world* on the wiki promises that "the picture depends on the scene alone, not on the frames before it". Inside the margins of point 1 that is no longer so. The page also still says that a board on the ground loses its shadow from about 30 m apart. (The tester's finding 5.)


Look first at `MovingCasters` in `src/runtime/shadow_map.cpp` (grouping, the margin, the choice between whole and divided) and at `part_of` and `past_moving` in the shaders of `src/runtime/lit_renderer.cpp`. The decisions that differ from the approved plan are marked in *Decisions*.

An existing case of this branch, "a low board within five metres of another has a full shadow", got another name for one loop variable, because Clang's `-Wshadow` refused it. Its checks are the same.

### For the next worker

- A test that wraps an OpenGL call must do so after the window opens: opening it loads the functions again.
- SwiftShader pays for an index into a uniform block that is not a constant; keep such an index out of the path every pixel takes.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGDHPE1UC4M5HNfbnG) · [worker, from the review on](https://claude.ai/code/session_01X7aQDFhFMThPC1QUzg1XxW) · [tester](https://claude.ai/code/session_01X7aQDDpe47hEwodPHMjK2G) · [orchestrator](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP)

Effort: 12.5k tokens written (≈ 19 pages) · 4.0M read · $1.75 at 2026-12 prices, 16:07 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFhFMThPC1QUzg1XxW","role":"worker","written":12537,"read":4030344,"usd":1.75,"model":"opus","at":"2026-12-23T16:07:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
