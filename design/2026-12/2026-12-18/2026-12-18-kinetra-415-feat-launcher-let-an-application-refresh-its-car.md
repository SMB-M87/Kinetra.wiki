# feat(launcher): let an application refresh its cards during a run

*Pull request [SMB-M87/Kinetra#415](https://github.com/SMB-M87/Kinetra/pull/415), merged 2026-12-18 from `feat/414-launcher-refresh`.*

## Problem

`run_launcher` builds its `LaunchMenu` once from `SessionHost::choices()`, so a lab cannot change its cards during a run, and on the web `run_launcher` never returns, so Lab cannot start it again. Kinetra-Lab#919 needs a scene saved with SAVE AS FILE, or a file added to the data folder, listed without a restart.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The hook | `ApplicationRegistration::refresh`, a `std::function<LaunchChoice()>`, empty by default | As proposed in the issue; an empty function keeps today's behaviour. |
| Where the refresh lives | `SessionHost::refresh(application, menu)`, called by `SessionHost::step()` and `run_launcher` | Changed from the proposal, where `run_launcher` called the hook itself: the host holds the registration's `choice` that `start()` and `preview()` check indices against, so it has to take the result too, and a custom loop over `SessionHost::step()` (a frame recorder) gets the refresh without copying `run_launcher`. |
| When | When a session returns to the menu, by `menu`, `configurations` **or the menu key**, and when the card opens its configuration page | The proposal named the two requests; the menu key (`LauncherBindings::menu_action`) is the third way back, and leaving it out would make the list depend on how the user came back. Lab passes `menu_action = false`, so this changes nothing for Lab. |
| Menu side | `LaunchMenu::replace_choice(application, choice)`, as proposed, plus `LaunchMenu::application()` | `run_launcher` needs to know which application's page an `update()` just opened; the menu had no accessor for it. |
| Clamping | Keep the last configuration and its path where they exist; an index past the end clamps to the last; a card that no longer opens a page ends the path there and the page above shows; no configurations closes the pages on the application's card; a path of the other shape (entries against none) starts anew from the configuration | "Clamp" made precise for pages (`LaunchChoice::entries`), which the proposal did not cover. Index-based, not name-based: the engine gives names no meaning (the factory interprets the index). |
| `configurations` after a shrink | `show_configurations` gets the configuration that ran, clamped to the last one left | Without it a removed scene would make `show_configurations` throw `std::out_of_range` inside a frame, which ends the page on the web. |
| Name | A result with another name throws `std::invalid_argument` | The issue fixes the name; refusing rather than overwriting catches a hook that returns the wrong application's choice. |
| Failure | A choice the menu refuses, or an exception from the hook, leaves host and menu as they were (the menu validates before the host stores) | Strong guarantee, as the factories have. |
| Preview | A refresh releases the preview of its application | A preview of an index the refresh removed must not outlive it. |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A refresh that adds a configuration after a session returns: listed, focus on what ran, it starts | `launcher_tests`: "a refreshed application lists the configurations it gives anew when a session returns" | unit |
| The count shrinks: focus and path stay valid, the menu request refreshes the host's indices | same case | unit |
| Pages: path kept, clamped, closed; refused choices change nothing | "a replaced choice keeps the path that still exists and clamps the rest" | unit |
| Wrong name, invalid choice, throwing hook | "a refresh that fails or names another application leaves the host and the menu as they were" | unit |
| Preview of the refreshed application released | "a refresh releases the preview of its application and keeps another's" | unit |
| `run_launcher` refreshes on a session's return (clamping to the scene left) and when the card opens its page | `runtime_tests`: "run_launcher refreshes an application when its session returns and when its card opens its page" | graphics |
| The tester's six cases (d45bc62): a refresh during a run, zero configurations left, another application untouched, `choices()` after a refresh, refresh only on a return, the menu key | `launcher_tests`, `runtime_tests` | unit, graphics |
| An application without `refresh` behaves as today | every existing launcher and runtime test unchanged | unit, graphics |

## What and why

Closes #414

An application can now give its launcher cards anew during a run (`ApplicationRegistration::refresh`), so Kinetra-Lab#919 can list a saved scene without restarting the launcher. Lab's pointer moves with #919's pull request.

## Verification

- `cmake --build --preset dev` for the runtime row's targets; `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):'`: 256 passed.
- `cmake --build --preset graphics`; `ctest --preset graphics`: 1366 passed (runtime is Full in the impact table).
- clang-format 23.1.5 `--dry-run --Werror` on the four changed C++ files; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `launcher.cpp`, `launcher_tests.cpp` and `runtime_tests.cpp`.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: OK.

## Review notes

The hook runs inside a frame: an exception from it propagates like a factory's, which on the web ends the page. Lab's hook should catch its own folder errors.

### For the next worker

- Lab (#919): set `refresh` on the registration and return the full `LaunchChoice` with the same name. Indices may shift when a scene is inserted before the focused one; the menu clamps by index, so keep the list's order stable (append new scenes) if the focus should stay on the same scene.
- `LaunchMenu::application()` is new and tells which application's pages show.

Sessions: [worker](https://claude.ai/code/session_01PNJvEowhhwXuWnyATx7f4Y) · [tester](https://claude.ai/code/session_01PNJvEkx2UTEvurTLXJPiqT) · [orchestrator](https://claude.ai/code/session_01PNJvEkofghqkiVNxw8cjFr) · [orchestrator, from the handover](https://claude.ai/code/session_01PNJvEoQD8QGK8ZJttZ7pgn)

Effort: 37.3k tokens written (≈ 57 pages) · 8.5M read · $3.35 at 2026-12 prices, 06:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEowhhwXuWnyATx7f4Y","role":"worker","written":37276,"read":8527311,"usd":3.34997212,"at":"2026-12-18T06:33:02Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
