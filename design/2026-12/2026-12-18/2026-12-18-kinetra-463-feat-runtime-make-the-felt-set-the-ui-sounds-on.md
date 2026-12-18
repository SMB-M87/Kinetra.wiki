# feat(runtime): make the felt set the UI sounds, on by default

*Pull request [SMB-M87/Kinetra#463](https://github.com/SMB-M87/Kinetra/pull/463), merged 2026-12-18 from `feat/946-felt-default`.*

## Problem

The user chose the felt set by ear on 2026-12-18 from the three candidates of #450 (form on SMB-M87/Kinetra-Lab#946). Until now no UI event played a set, the launcher's click was the palette's chiptune `sounds::click()`, and `SoundSettings::ui` was off by default (#416) waiting for this choice.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Wood and glass | **Proposal: remove them.** `sounds::ui_sets::` goes; the felt effects move to `sounds::ui::` | Sound.h's own plan said the other two go once one is chosen; nothing else calls them; the listening page and the WAV writer test (`KINETRA_SOUND_WAV_DIR`) can still render any future candidate, and #450's history keeps the two sets' constants should they be wanted back |
| Name | `sounds::ui::{click, hover, start, error}` | One place for the UI kit's own sounds, beside the palette (`sounds::click()`, `hit()`, …) that applications use for their own cues; the palette's chiptune click stays as such (`web_smoke` and Lab's game cues use the palette) |
| Which launcher events | A card that starts a session → `start`; another click the menu takes → `click`; an overlay over a new card (pointer or focus) → `hover`; one sound a frame in that order | These are the menu's events; the start outranks the click that made it, so one press sounds once. The launcher has no refused action, so `error` is for applications (and Lab) to play |
| Default | `SoundSettings::ui{true}` | The user's choice in the form: UI sounds back on by default |
| Settings panel | Unchanged | #355 adds a volume row beside `sound_row()` on the same files next |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| UI sounds on by default | `sound_tests`: `SoundSettings{}.ui` is true; `runtime_tests`: a fresh start's menu click plays | dev, graphics |
| The felt set keeps its limits | `sound_tests`: the four `sounds::ui` effects stay within tone limits, end within 0.5 s, peak ≤ 0.5, are heard within 5 ms, render deterministically, differ, hover quieter and shorter than click | dev |
| Hover plays only with UI sounds on | New `runtime_tests` case: the pointer over a card, no click, plays with `ui` on and nothing with it off | graphics |
| Each menu event sounds on its own | Tester's case (bc015db): a click that opens a configuration page, Enter starting a card, an arrow moving the focus; each with `ui` on and off | graphics |
| No sound without a click (pointer moved off the cards, 63730ee) and clicks still gated | Existing case: click × on × ui; nothing plays without a click, with sound off or `ui` off | graphics |
| Game cues ignore `ui` | Existing case, now with `ui` cleared explicitly | graphics |

## What and why

Part of SMB-M87/Kinetra-Lab#946

The felt set becomes the UI kit's sounds (`sounds::ui`), run_launcher's menu plays its click, hover and start, and `SoundSettings::ui` defaults to on again. Lab's pointer pull request follows and closes #946.

## Release video

- **Title card** The launcher sounds like felt
- **Plain narration** Moving over a card gives a soft tap, a click a muted thump, and starting a lab a rising pop: quiet sounds that sit under the program.
- **Programmer narration** `sounds::ui` holds the felt set chosen by ear; `run_launcher()` plays one UI sound a frame (start, then click, then hover) while `SoundSettings::ui` is on, now the default. Film the launcher with sound on: hover across two cards, click a card with a configuration page, start a configuration.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):'`: 324/324 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 66/66 passed.
- clang-format `--dry-run --Werror` on the changed files; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `launcher.cpp`, `sound_tests.cpp`, `runtime_tests.cpp`.
- `tools/check_docs.py` clean; `tools/check_copies.py --base origin/main`: one candidate, `sounds::click()` in `docs/engine/runtime.md`, which is right: the palette's click stays. `python3 -B -m unittest discover -s tools/tests`: OK.

## Review notes

The `error` effect has no caller in Kinetra yet: the launcher refuses nothing. A hover on the first frame plays when the pointer already sits on a card, as on any later frame.

The tester's [findings](https://github.com/SMB-M87/Kinetra/pull/463#issuecomment-7843939906): the click branch lost its test once the old click case started a session; bc015db covers click, start by key and hover by focus. "One sound a frame" and "hover only on a new card" stay untested: `Audio` shows only `available()`, and a play counter on it is an API change beyond this issue, so I left no hook; the code keeps both through `overlay_seen_` and the if-else chain.

### For the next worker

- #355 (volume row) touches `settings_view.h` and `sound.h`'s `SoundSettings`; this pull request changes only the `ui` member and its comment there.
- Lab's `SoundCues::click_if` still plays the palette's `sounds::click()`: the Lab pointer pull request moves it to `sounds::ui::click()`.
- Lab's tests and docs that assume `ui` is off by default change with the pointer (Kinetra's `lab` job only builds Lab): `labs/shared/tests/shared_tests.cpp` (the two sound-cue cases), the "UI sounds are off by default" cases in `labs/{demo,dotio,evo,i4sim}/tests/presentation_tests.cpp`, `labs/README.md` and `labs/dotio/README.md`.
- Windows CI's own pointer rests over the launcher's card where the window opens: a launcher test that expects no hover must move the pointer off the cards.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpsFMA1Ej121VpjMfn) · [tester](https://claude.ai/code/session_01PNJvEmBf1RSjciKGgdEZqq) · [orchestrator](https://claude.ai/code/session_01PNJvEkWpAQn4cmzZQYh6Xk)
Effort: 29.4k tokens written (≈ 45 pages) · 13.4M read · $4.22 at 2026-12 prices, 15:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpsFMA1Ej121VpjMfn","role":"worker","written":29421,"read":13421330,"usd":4.22457226,"model":"opus","at":"2026-12-18T15:19:31Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
