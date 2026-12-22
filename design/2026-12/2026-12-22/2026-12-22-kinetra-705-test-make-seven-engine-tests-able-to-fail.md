# test: make seven engine tests able to fail

*Pull request [SMB-M87/Kinetra#705](https://github.com/SMB-M87/Kinetra/pull/705), merged 2026-12-22 from `fix/679-tests-that-fail`.*

## What and why

Seven engine tests stayed green when the behaviour in their name broke, so they could hide a bug. Four now measure that behaviour (one of them in two cases), one became a compile-time check, and two are gone because other cases already test what they claimed. Tests only; no product code changes.

| Test | Before | Now |
| --- | --- | --- |
| steering skips avoidance below its minimum avoidance speed | Moved at twice the minimum, so nothing was skipped | Crawls below the minimum and must steer as if the wall were not there; above the minimum the same wall must change the steering |
| an application's own cues play…, and audio opens on the first play() | Read back the volume they had just set | Listen to the mixed sound, which SDL's disk driver writes to a file: once with the volume applied before the device opens, once after |
| the linear default gives every earlier result bit for bit | Compared `avoid_collisions` with itself | Compares it with values recorded from this base |
| a full field of 4,096 particles updates and draws | Counted the particles | Draws one more frame and reads a pixel at each particle on the screen |
| the toolbar row holds the debug button… | Compared constants while running | Two `static_assert`s: a button fits its cell, the debug menu starts below the toolbar. The rest is covered by `the debug button opens captures and closes the debug menu` and `the toolbar holds SETTINGS, the help cell and DEBUG, and no time controls` |
| a runtime reopens after destruction | Opened one runtime and destroyed none first | Deleted: `the launcher menu key is configurable` and `escape follows the session…` open one after another |
| a host outside run_launcher fades a switch… | Tested a loop written in the test | Deleted. `the launcher fades a started application in from its background…` drives the real loop, but alone it does not notice a start without a fade; the tester's two cases do: `an application started from a menu at rest fades in…` and `the menu fades in when an application returns to it…` |

Closes #679

## Verification

Risk level: Full (the verify skill's step-2 table: test files of two areas, simulation and runtime)

Each change to the product code below was made once, the test run, and the code restored.

| Test | Change that makes it fail | What it reported |
| --- | --- | --- |
| steering skips avoidance… (both guard builds) | `src/simulation/steering.cpp`: no early return below the minimum speed | acceleration -5.62 instead of 0.00001 |
| an application's own cues play… | `src/runtime/audio.cpp`: `Audio::open` without `mixer.apply` | loudest sample 0.15 instead of 0.25 |
| audio opens on the first play()… | `src/runtime/audio.cpp`: `Audio::apply` without `mixer.apply` | loudest sample 0.15 instead of 0.4 |
| the linear default… | `include/kinetra/simulation/math.h`: `relaxation_time` returns 1.5 times the constant when linear | both `avoid_collisions` checks fail; the `steer` check, which compares two settings, does not |
| a full field of 4,096 particles… | `src/runtime/effects.cpp`: `draw_particles` leaves out the last 256 | 148 of 3976 particles on the screen are not drawn |
| toolbar `static_assert` | `include/kinetra/runtime/settings_view.h`: `toolbar_height` 40 | does not compile |

For the two deleted cases, the cases that remain were tried the same way: a `Runtime` that refuses to open a second time fails both named cases, and a launcher that does not mark the start from the menu as a switch fails the fade case.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `ctest --preset dev-fast -j4` | 1943 passed |
| `cmake --build --preset graphics`, `ctest --preset graphics -L graphics -j4` (offscreen, software Mesa) | 102 passed |
| `clang-format --dry-run --Werror` 23.1.5, Clang syntax check with warnings as errors on the five files | passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_test_input.py`, `python3 -B -m unittest discover -s tools/tests` | passed |
| Windows, external consumer, Lab's build | not run locally; CI's gate |

## Review notes

- **The sound checks run only on SDL2 itself** (`linked.patch < 50`, the same border the file already uses for sdl2-compat). On sdl2-compat, SDL3 chooses the format of the written file, which I could not check here, so there the new subcase checks nothing and doctest still shows it as passed. CI's Linux job, on Ubuntu's SDL2, is the one that guards the volume.
- The sound checks wait for sound, not for a fixed time: a run in which the audio thread mixed nothing is repeated with twice the wait, up to 6.4 s.
- The particle check draws at three pixels per particle: at the timed loop's one pixel, 12 of 4,096 fell between pixel centres. The timed loop and its report are unchanged.
- **The launcher's fade is now covered both ways:** the tester found that no case noticed a start without a fade, or a return to the menu without one, and added a case for each. The deleted case checked neither: its own loop started the fade.
- No repaired test found a bug.

### For the next worker

- SMB-M87/Kinetra#128 also edits `tests/runtime_tests.cpp`: this touches only the named cases, and adds one block of helpers above `an application's own cues play…`.
- To hear what `Audio` plays, use `loudest_sample` there; it opens its own `Audio`, and the mixer's device cannot be open twice under SDL's disk driver.

Sessions: [manager](https://claude.ai/code/session_01PNJvEno7zrPiXQmhaisJ8F) (step subagent) · [tester](https://claude.ai/code/session_01PNJvEkz7EXzRYZPwpZrCNz) · [reviewer](https://claude.ai/code/session_01PNJvEmXRtjeBKyeEyzbp9E) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 113.6k tokens written (≈ 175 pages) · 22.1M read · $14.25 at 2026-12 prices, 02:41 UTC (the manager's session so far)
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEno7zrPiXQmhaisJ8F","role":"manager","model":"opus","step_model":"opus","written":113608,"read":22134175,"usd":14.25365754,"at":"2026-12-22T02:41:16Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
