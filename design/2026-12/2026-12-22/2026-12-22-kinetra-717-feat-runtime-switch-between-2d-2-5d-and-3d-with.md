# feat(runtime): switch between 2D, 2.5D and 3D with a VIEW row and TAB

*Pull request [SMB-M87/Kinetra#717](https://github.com/SMB-M87/Kinetra/pull/717), merged 2026-12-22 from `feat/128-view-switch`.*

## Problem

Since #700 the engine can draw a world tilted, but nothing lets a player choose that view, and nothing moves the camera from one view to another. The plan is step 3 in #673; this pull request goes into `integration/128-views`, not `main`.

## Decisions

The look and the operation are the ones listed under *For the user's review* in #673, and stay open there: the VIEW row, TAB to the next view, 0.4 s to tip over, a jump in calm mode, 2D at the start.

| Decision | Choice | Why |
| --- | --- | --- |
| What a lab saves | `ViewSettings{mode}`, a plain value like `Accessibility` and `SoundSettings`. `view_name` and `view_named` turn a mode into "2D", "2.5D" or "3D" and back | The row, TAB and the saved file share one value, so a lab writes no logic of its own |
| What moves the camera | `ViewSwitch`, one per session: `follow(settings.mode)`, `advance(seconds, motion)`, then `view()` for drawing and picking | A preview and a running session can share the setting and each move at their own pace |
| Who answers TAB | The settings panel, through the row: `ChoiceRow::next` names the action, here `UiAction::next_view` | A lab with the row has the key too, with the panel open or shut |
| A new kind of row | `ChoiceRow`: a label and 2 options or more, with functions to read and to set the choice | Any other choice of a few names can use it |
| From and to 3D | The field of view starts or ends at 0.05°, the new `minimum_field_of_view` (it was 1°) | Perspective at 0.05° looks like no perspective, so the change of projection does not show: 0.3 px at the window's corners at 1280 x 720, and 2.4 px at the steepest tilt of 80°. At 1° that was 6.5 and 50 px, at 0.1° still 4.8 px at 80° |
| Turning back halfway | Starts from where the camera is and takes 0.4 s again | No jump; a third view halfway works the same way |
| Controller | Left and right go along the options and stop at the ends; A goes round | As the volume row, plus one button that reaches everything |
| Kinetra's first explain card | `tools/cards/settings.md`, which stays on `main` like Lab's card files | The build reads it. `wiki_publish.py` now lists it among the files that stay |

Each of the five choices for the user is one place: `ViewSwitch::seconds`, `ViewSettings::mode`, the binding of `next_view`, `transition_scale` of calm mode, and `view_row`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every way between two views is one smooth move of 0.4 s that ends exactly on the target | `tests/view_switch_tests.cpp`: 400 steps per way, no point on the screen, up to the window's corners, moves 4 px or more in one | dev |
| The change of projection does not show for a lab's own tilt of 60° or 80° either | the same file: that step stays under 4 px and under the largest other step of the same move, both ways, at 1280 x 720 and 412 x 915 | dev |
| The narrowest field of view is as exact as an angled view | `tests/scene_camera_tests.cpp`: floor and pixel, matrix, ray and the order of heights, at zooms 0.001 to 2,000 and 2,500 units from the origin | dev |
| Overlapping solids keep their order at the narrowest field of view | `tests/scene_drawing_tests.cpp`, one more view in the existing test | graphics, gles3 |
| Turning back or on to a third view halfway does not jump; calm mode does jump | the same file | dev |
| The row works by mouse, finger and controller; TAB goes round, once per press | `tests/settings_choice_tests.cpp`, on a desktop and a phone size | dev |
| At rest in 2D the picture is today's, pixel for pixel, also after a round trip | `tests/view_switch_drawing_tests.cpp` | graphics, gles3 |
| The chosen option, and only that one, is lit | the same file, at 1280 x 800, 412 x 915 and 915 x 412 | graphics, gles3 |
| TAB in a browser goes round the views and leaves the page's focus alone | `tools/web_smoke.mjs`, with a button before and after the canvas for the focus to go to | web |

## What and why

Part of #128 (step 3 of #673). A settings panel can now have a row VIEW with 2D, 2.5D and 3D. A click, a tap, a controller or TAB chooses, and the camera tips over to that view while the world goes on. No lab shows it yet: that comes with SMB-M87/Kinetra-Lab#481.

```cpp
ViewSettings settings;
ViewSwitch view{settings.mode};
SettingsOverlay overlay{{view_row(settings)}};

view.follow(settings.mode);
view.advance(elapsed, runtime.theme().motion);
const auto scene = runtime.scene(view.view());
```

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`, `src/runtime/**`, `CMakeLists.txt`)

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --target <targets>` and `ctest --preset dev-fast -R '<regex>'`, both from the *view* row of the impact table (at 960370d3) | passed, 1074 tests |
| `cmake --build --preset graphics -j2 && ctest --preset graphics -j2` (at cd6b13cb; since then only one test and `ci.yml` changed) | passed, 2186 tests |
| `cmake --build --preset gles3 -j2 && ctest --preset gles3 -L graphics -j2` (at cd6b13cb) | passed, 158 tests |
| `cmake --build --preset web --target kinetra_web_smoke`, then `tools/web_smoke.mjs` in the Chrome of this machine (at 816a6264, not run again since) | the new `view` check passed, and failed as it should with `preventDefault` switched off. The `session` run failed here on a 404 this Chrome reported, not on the page's own checks; CI runs it in its own Chromium |
| `python3 -B -m unittest discover -s tools/tests` | passed, 721 tests |
| `clang-format --dry-run --Werror`, `clang++ -fsyntax-only -Werror` on the changed files | passed |
| After merging `integration/128-views` with today's `main` (d85a905a): `ctest --preset dev-fast -j4`, and `ctest --preset graphics -L graphics -j3` | passed, 2,083 and 161 tests |
| The script of the `checks` job for five sets of results | fails when `changes` fails, also when every build passed; documentation alone still passes |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_test_input.py`, `make_cards.py --check` | passed |
| `python3 -B tools/make_cards.py --check` after a change to the text of `tools/cards/settings.md` alone, undone again | failed as it should, with exit code 1. The new step in the `changes` job runs this command |
| Syntax check of Lab's 322 C++ files at f3c7efa with these headers (at 816a6264; since then only a constant changed in them), and again with `view_switch.h` forced in | no error from this change, except `showcase_scripts.cpp` when forced (see *For the next worker*). Files that need generated headers or build definitions stop on those here; CI's `lab` job builds them |
| `kinetra_settings_view_tests` on a trial merge with `main` at 6725dc6b (#708) | passed, 113 tests (at 816a6264) |

I looked at the panel with the row at 1280 x 800 and 412 x 915, in all three views.

**For the user to try:** Software rendering says nothing about feel, so these are yours to judge:

- Whether 0.4 s feels right.
- Whether TAB is the key you want. One lab already uses it: Evo's WORLD RULES panel picks its next slider with TAB since SMB-M87/Kinetra-Lab#1324. Once Evo has the VIEW row, one press would do both, unless one of the two gives way. My advice is another key for Evo's panel (see *For the next worker*).

## Review notes

- **Look first at** `ViewSwitch::between` in `include/kinetra/view/view_switch.h`, and at the TAB loop at the top of `SettingsOverlay::update`.
- **The smallest field of view is now 0.05° instead of 1°**, for every perspective view. The assertion in `kinetra_scene_camera_tests` that named 1° names 0.05° now: it only fixes where `limited` stops, and guards nothing else.
- **CI checks the explain cards on every pull request now:** `make_cards.py --check` moved from the `linux` job to the `changes` job in `ci.yml`. A change to a card's text alone counts as documentation, which skips `linux`. The required `checks` job now fails when `changes` fails, as in Lab.
- **What 0.05° costs in `float`:** measured from zoom 0.001 to 2,000 and up to 120,000 units from the origin, `ground`, `screen`, the matrix and the order of depth are as exact as at 1°. Only `ray` loses: at 800 px high and near the origin it meets the floor up to 0.11 px beside `ground`, against 0.005 px at 1°, because the eye stands farther away.
- **A tilt of 80° moves up to 5.7 px in the busiest of 400 steps.** That is the move itself, halfway, not a jump; at the defaults the most is 1.4 px.
- **The panel becomes 18 units taller** with the row. The tallest panel in Lab then passes 440, the height that always fitted; #708, on `main` since today, makes it fit. So Lab takes the row only from a Kinetra that has both.
- **`settings_view.h` names `ViewSettings` only by declaration**, so `math3.h` does not reach every lab through it.

### For the next worker

- **TAB in Evo:** the recommended way is that Evo's WORLD RULES panel (`labs/evo/src/presentation/rule_panel.cpp`, and its explain card) gets another key, so that TAB switches the view in every lab. The manager of SMB-M87/Kinetra-Lab#481 carries it out, and the user judges the key in the review. If the user wants it the other way round, `next.reset()` on Evo's VIEW row takes TAB off the view there.
- Lab's `labs/shared` needs: a `ViewSettings` next to `Accessibility`, `view_row` in `settings_rows`, `view_name` and `view_named` in the saved file, and the cards of `ui::kinetra_cards()` in the guide's catalog. Without the last, the row's card does not show.
- `labs/demo/src/world/showcase_scripts.cpp` stops compiling if it ever includes `view_switch.h`: its `std::ranges::all_of(points, finite)` then finds two functions named `finite`. It does not include it today.
- Emscripten does run in a session's container: `git clone` emsdk 7.0.3 and SDL at `release-2.32.10`, then set `EMCC_LOCAL_PORTS=sdl2=<folder>`, because the port's zip is refused.

Sessions: [manager](https://claude.ai/code/session_01PNJvEou2U7sMLfbebQ8kcF) · [tester](https://claude.ai/code/session_01PNJvEnqMw9wS4RwSZNDiSN) · [reviewer](https://claude.ai/code/session_01PNJvEmB2ZF2LEoC4aTG2rX) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 477.8k tokens written (≈ 735 pages), this post +9.1k · 68.1M read · $46.92 at 2026-12 prices, 06:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEou2U7sMLfbebQ8kcF","role":"manager","step_model":"opus","model":"opus","written":477775,"read":68127775,"usd":46.9224272,"at":"2026-12-22T06:00:11Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
