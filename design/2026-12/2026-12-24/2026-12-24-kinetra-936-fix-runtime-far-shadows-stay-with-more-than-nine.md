# fix(runtime): far shadows stay with more than nine groups of moving pieces

*Pull request [SMB-M87/Kinetra#936](https://github.com/SMB-M87/Kinetra/pull/936), merged 2026-12-24 from `ext/913-shadow-groups`.*

## Problem

With more than nine groups of moving pieces, the shadow of a board that is not the nearest to the eye came and went while others rode (accepted as a limit in SMB-M87/Kinetra#867). The map had nine parts, so from the tenth group on two groups were joined, and another pair as the riders moved. The pixel of a far group then changed by up to 32 times in one frame.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How to avoid joining | Parts of two sizes: a large part (1/3 of the map's side) can be split into four small ones (1/6). Up to 24 groups each get a part | It removes the cause up to its count. For the same group a small part is 2 times blunter than a large one, or 2.02 to 2.04 times (1024 and 512 pixels) for the few sizes that nearly fill a large part. In maps under 512 pixels the step grows: by the reviewer's calculation 2.10 at 256 and 2.6 at 48. Exactly 2 would take pixels from the large parts of nine groups and fewer |
| Who gets a small part | Groups that look the least important from the eye, by the same measure that chose the pairs. A group that had a large part keeps a favour of 5/4 | The near board keeps its large part, and a group does not swap sizes back and forth |
| Who never gets a small part | The group nearest the eye and those next to it (up to eight, as before), and a group wider than half its distance to the eye | Without this rule the near board kept its sharp part in 85% of the frames instead of 97%, with 64 pieces on 40x40 m |
| When a group may get a small part again | A group that had a large part must first be narrower than 0.4 times its distance, not 0.5 | Without a memory, an eye that sways 5 mm changed how many groups fit on every frame (found in the review) |
| When the room for small parts joins too much | If it leaves nine groups or fewer, the groups are made again with the room of large parts, as before this change | A tenth board in a close row made all shadows 4 times coarser; now 2 times, as before (found in the review) |
| More than 24 groups | A far shadow that comes and goes is accepted over one that is mostly absent. Whether the user prefers that is open in SMB-M87/Kinetra#938 | The two go together: more frames with a shadow also give more moments at which it can go |
| How many groups are compared | 32 instead of 20, before the farthest are joined into one | It must be above 24. The reviewer's 99th percentile of the grouping in a frame: 0.21 to 0.57 ms (64 pieces, 40 m), 0.37 to 1.46 ms (120, 40 m), 0.84 to 2.41 ms (300, 120 m). Up to 24 pieces it became faster |
| How many groups fit | 24 with at most four groups that need a large part; fewer with more of those (21 with five, 18 with six, 15 with seven, 12 with eight, 9 with nine), and nine in a map under 48 pixels, as before | Each split large part gives three more places |
| Above the count that fits | Pairs are still joined; a pair joined in the last frame now has a favour of 1/2 instead of 0.8 | Tried 0.8, 0.5, 0.3, 0.1 and 0.02 on 22984e5. At 0.5 a far part jumps in size 2 to 20% less often than at 0.8 (300 pieces: 13%), at the same sharpness. Even 0.02, which nearly keeps the pairs as they were, still leaves 50 of 69 jumps at 64 pieces on 40x40 m, and costs sharpness. So keeping last frame's groups does not solve a crowded field |
| Cost for each pixel | The comparisons past the ninth and past the eighteenth part run only when there are that many groups | Up to nine groups pay two tests of a uniform value |
| A scene without moving casters | Stores empty groups, also at night and with `moving_pixels` 0 | The second scene in a frame keeps reading its own groups |
| A piece beyond the haze in the rim of a group | Drawn only when it lies within the casters of the group, to a quarter of a map pixel | It cannot reach the part beside it |

One draw per shape and the public interface are unchanged. `lifted` and its constants are untouched (SMB-M87/Kinetra#911).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A far shadow stays while others ride | A board at rest 16 m from the eye in two directions, at 0.15 and 0.3 m, with 12, 16 and 24 pieces: full shadow in every frame, no jump | Graphics |
| The near board stays as sharp | The existing tests, and the grouping alone, before against after | Graphics |
| Parts do not overlap in the map | Added to "each piece lies whole in its part" | Grouping without OpenGL |
| 24 groups cost the draws of one | Added to the test for nine groups | Graphics |
| The two small points | One new test each | Graphics |

## What and why

Closes #913

Crowded fields above 24 groups: SMB-M87/Kinetra#938.

A board far from the eye keeps its shadow while up to 23 others ride. All tables here were measured before the two fixes of the review (on 0d2d9978 where no commit is named); only the tests ran after those. Measured as in the issue: a board at rest 16 m from the eye, the others 0.1 m a frame on 40x40 m, fields of 200 frames, the sun at 45°, `moving_pixels` 1024, software OpenGL. A jump is a change of at least half a full shadow in one frame.

The issue does not give its camera, so these scenes are mine and the "before" figures differ from the issue's table. The eye is 2 m up with a board at rest near it; the far board stands in two directions, (11.3, 9.3) and (16, -2). Frames in which another piece stands beside the shadow or in the line of sight are left out. 12 fields for 12 and 16 pieces, 6 for 24 and 64. Each cell gives the two directions.

| Pieces | Board at | Before: full shadow in | Before: jumps | After: full shadow in | After: jumps | Frames |
| --- | --- | --- | --- | --- | --- | --- |
| 12 | 0.15 m | 74%, 95% | 4, 11 | 100%, 100% | 0, 0 | 2228, 2320 |
| 12 | 0.3 m | 98%, 95% | 4, 0 | 100%, 100% | 0, 0 | 2228, 2320 |
| 16 | 0.15 m | 43%, 72% | 12, 27 | 100%, 100% | 0, 0 | 2235, 2172 |
| 16 | 0.3 m | 75%, 71% | 11, 3 | 100%, 100% | 0, 0 | 2235, 2172 |
| 24 | 0.15 m | 6%, 40% | 11, 38 | 100%, 100% | 0, 0 | 954, 1069 |
| 24 | 0.3 m | 52%, 40% | 12, 17 | 100%, 100% | 0, 0 | 954, 1069 |
| 64 | 0.15 m | 5%, 7% | 10, 11 | 58%, 64% | **47, 45** | 662, 834 |
| 64 | 0.3 m | 18%, 7% | 10, 8 | 40%, 64% | **42, 42** | 662, 834 |

All pieces 10 to 20 m from the eye, by the grouping alone, 12 fields of 200 frames. *Fine* is a map pixel under 33 mm; a *leap* is a pixel that changes by more than 2.1 times in one frame; *near sharp* is a pixel under 9 mm for the board near the eye.

| Pieces, field | Fine: before, after | Leaps per 1000: before, after | Near sharp: before, after |
| --- | --- | --- | --- |
| 9, 40 m | 100%, 100% | 0, 0 | 100%, 100% |
| 12, 40 m | 97%, 100% | 9.2, 0 | 100%, 100% |
| 16, 40 m | 79%, 100% | 9.9, 0 | 100%, 100% |
| 24, 40 m | 62%, 100% | 17.1, 0.2 | 99.8%, 99.8% |
| 40, 40 m | 40%, 84% | 51.0, 27.8 | 100%, 99.8% |
| 64, 40 m | 22%, 63% | 43.3, **69.1** | 97.4%, 96.3% |
| 64, 120 m | 65%, 99% | 29.3, 5.1 | 100%, 100% |
| 120, 120 m | 57%, 97% | 48.6, 13.6 | 99.8%, 99.8% |
| 300, 120 m | 28%, 60% | 60.6, 65.7 | 95.4%, 98.2% |

Milliseconds a frame on 22984e5 (the shader is the same since) at 1280x720 in software OpenGL on one thread, best of 12 in each of three alternating runs, on a machine that was not quiet:

| Groups | Before | After |
| --- | --- | --- |
| 1 | 54.2, 56.8, 63.4 | 53.2, 53.3, 54.5 |
| 9 | 53.9, 55.3, 64.5 | 54.5, 54.7, 57.3 |
| 12 | 54.6, 55.9, 61.4 | 57.2, 58.1, 73.4 |
| 16 | 57.0, 57.5, 69.6 | 57.2, 59.2, 59.5 |
| 24 | 60.9, 65.4, 67.6 | 61.2, 61.4, 61.8 |

The largest difference between the best runs is 2.6 ms, at 12 groups; the others are within 1 ms. Not measured on a real graphics card.

**Limits:**

- **A crowded field still has jumps** (SMB-M87/Kinetra#938). With 64 pieces on 40x40 m a far shadow is there 2 to 12 times as often as before, but it also comes and goes more often: 42 to 47 jumps where there were 8 to 11. Before, it was mostly absent. The near board keeps its sharp part there in 96.3% of the frames, 1.1 points less than before.
- Between 24 and about 40 groups the change is gradual: fewer leaps than before, but not none.
- Boards in a close grid can still switch between one part and nine on every frame at a few gaps (the reviewer: 16 boards at 512 pixels, up to 4 times). The base does so at the same gaps, up to 8 times (SMB-M87/Kinetra#938).
- With many groups close to the eye fewer than 24 fit (see *Decisions*), so joining can start at 13 groups.
- A far group can change between a large and a small part, a factor of 2 to 2.04.
- Groups that stand close together can still join earlier than before when more than nine are left, because a small part needs a wider rim. On 0d2d9978, before the fix for nine or fewer, the average pixel in the tester's 4,590 grids of 10 to 24 balls became more than 5% coarser in 59 and more than 5% finer in 3,151.

## Release video

- **Title card:** Twelve riders, twelve shadows that stay
- **Plain narration:** Every board keeps its shadow on the ground, also far away and while everyone rides.
- **Programmer narration:** The shadow map has parts of two sizes. Far riders share a large part by four, so twenty-four riders each have their own part and none has to be joined with another. Film the Skatepark lab in WATCH with twelve riders, seed 1, the camera at rest beside one board while the others ride.

## Verification

Risk level: Full (Kinetra's verify skill, step 2: `src/runtime/**` and `include/kinetra/**`)

A train step: CI runs light checks only, so these local runs on dc12ec30 are the build evidence. GCC, software Mesa, offscreen SDL.

| Check | Result |
| --- | --- |
| `ctest --preset graphics -R '^kinetra_(engine\|scene)_graphics:'` | passed, 449 of 449 |
| `ctest --preset dev-fast -R '^kinetra_(file_dialog\|frame_history\|launcher\|presentation\|settings_view\|sound\|ui_explain\|ui_touch_controls\|ui_widgets):'` | passed, 647 of 647 |
| clang-format 23.1.5 `--dry-run --Werror` on the changed files | passed |
| `clang++ -fsyntax-only` with the strict warnings on the three changed `.cpp` files | passed |
| `tools/check_docs.py`, `tools/check_copies.py --base origin/integration/lit-scene-3`, `tools/check_comments.py`, `test_impact*.py` | passed; the wiki checks were skipped (no `origin/wiki` here) |
| Web, by the manager on 0d2d9978 (emcc 7.0.3, preset `web`) | `kinetra_runtime` compiled, warnings as errors; not run |
| Windows, by the manager on 0d2d9978 (MinGW GCC 13 cross build, flags of `windows-native`) | `kinetra_runtime` and the object of `cast_shadows_tests.cpp` compiled, and Clang's syntax check; not linked, not run |
| Lab, by the manager on 0d2d9978 (main 0c97bdcf with this Kinetra, preset `dev`) | built; `ctest --preset dev-quick` passed, 3246 tests |
| Lab's lit scenes, by the manager (the same heads, preset `graphics`: the Skatepark graphics, smoke, GIF and capture-flash tests, software OpenGL) | passed, 54 tests |

**Seen to fail on the unchanged engine** (39f11f6 with these tests; the overlap check reads the old, shared part size there):

- The far shadow: full in 6 of 284 up to 362 of 400 frames where every frame is asked, and up to 9 jumps where none is allowed.
- A piece beyond the haze: 119 of its checks.
- The two scenes of the review fail on 0d2d9978 and pass now: 116 and 232 leaps with 22 and 24 groups, and a pixel 4 times coarser in the close row.
- Groups kept when the first scene gains or loses its casters: all six checks.

**A tester's bound changed, for the reviewer to judge:** "a tenth group makes no shadow of the nine more than one step coarser" asked for at most 2.01 times and now asks for 2.04. The fault it found (4 times) is fixed; the reason for the last 0.03 is in *Decisions*.

**Three existing tests changed:**

- "Of two pairs that look alike the same one stays joined" had ten pieces, which no longer need joining. It now has 25. The first pair starts farther from the limit, because a joined pair has a larger favour. The assertions are the same.
- "The part of a piece near the eye never leaps in size" ended with a check that the size changes at least once. It no longer changes at all, so the test now asks for more than 40,000 measured frames and at most one change in 1,000. No leap is allowed, as before.
- "Nine groups cost the draws of one" also covers 24.

## Review notes

### For the next worker

- **SMB-M87/Kinetra#937 merges second:** `division.y` in the shader is now the room of a rim (4.75), and the share of a part is `tile[part].w`. Code that still reads `division.y` as the share compiles and draws wrong shadows.
- For the writer: the wiki page *Engine-ui-camera-views-lit-shadows* still says 3 by 3 parts above nine groups, and that a farther shadow can come and go from ten groups on.
- `ShadowParts::most`, the uniform block and the written-out comparisons in `parts_shader` belong together; a `static_assert` guards the count only.
- The room of a group depends on the size of part it may get. Taking the small size for all groups made wide far groups absorb the near one.
- A picture-based measurement of a far board needs the line of sight clear: other boards that pass in front read as jumps.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFo8KRoXX8eB6isVDH) · [tester](https://claude.ai/code/session_01X7aQDE1QT153ZHSQ2eh9kE) · [reviewer](https://claude.ai/code/session_01X7aQDCXbr6d8k7v6JckXY9) · [manager](https://claude.ai/code/session_01X7aQDDTYnZxifAXwmKnmF7)

Effort: 140.0k tokens written (≈ 215 pages) · 26.1M read · $14.31 at 2026-12 prices, 01:08 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDTYnZxifAXwmKnmF7","role":"manager","written":140006,"read":26076732,"usd":14.31,"model":"opus","at":"2026-12-24T01:08:10Z"} -->

https://claude.ai/code/session_01X7aQDFo8KRoXX8eB6isVDH

---
_Generated by [Claude Code](https://claude.ai/code)_
