# feat(runtime): a theme the application supplies at runtime

*Pull request [SMB-M87/Kinetra#337](https://github.com/SMB-M87/Kinetra/pull/337), merged 2026-12-11 from `feat/220-runtime-theme`.*

## Problem

Every view read `ui::default_theme()` as a constant: the launcher, `overlay_style.h`'s panels, the help panel, and the settings overlay, debug menu and inspector through a default parameter. An application could not hand in a look of its own, which SMB-M87/Kinetra-Lab#482 (a style per lab) needs.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the current theme lives | `Runtime::theme()` and `set_theme()`, `default_theme()` until set | Every view already receives the `Runtime`; no new parameter reaches the call sites |
| Whether Kinetra's overlays follow an application's theme | Yes, through `ui::overlay_theme(runtime)` in `runtime/ui/draw.h`, the one place that decides it | The orchestrator's choice until the user answers (question 3 of [#220's stock-take](https://github.com/SMB-M87/Kinetra/issues/220#issuecomment-7609468630)). To keep them Calm instead, that one function returns `default_theme()` |
| How a launcher application supplies its theme | `ApplicationRegistration::theme` (optional). `run_launcher()` sets it on a transition only, and restores the launcher's theme on return to the menu and, through a guard, whenever the loop ends, also by an exception | Set on transitions only, so a session can still change the theme while it runs (calm mode, for example) |
| Calm mode | Stays the application's job: it passes `theme_for(its Accessibility, its theme)` to `set_theme()` | `Accessibility` belongs to the application, not to the `Runtime` |
| `overlay_style.h`'s color constants | Stay aliases of the default theme; only its panel and button helpers follow `overlay_theme()` | Lab's Evo and i4sim HUDs read them; moving those to a lab's theme is #482's work |
| `draw()` with a theme | An overload without a theme that draws in `overlay_theme()`, beside the one that takes a theme | A default argument cannot read the `runtime` parameter |

Out of scope, as asked: text effects in Calm, the launcher's look, a light variant. Calm remains the only theme, so nothing visible changes.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A new runtime draws in Calm | `Kinetra's overlays draw in the runtime's theme`: `theme()` starts as `default_theme()` | graphics |
| The overlays follow `set_theme()` | The same case: the settings toolbar and panel, the debug menu's title bar and `overlay::draw_text_button` show the set theme's colors in the read-back frame | graphics |
| The launcher gives an application its theme, keeps a theme the session sets itself, runs the menu in its own, and restores the caller's after the loop | `run_launcher draws a running application in its theme and the menu in its own`. The menu's theme is read inside the loop: the factory of the next session the menu starts records it | graphics |
| Callers without a theme still compile and draw as before | Full `dev` build, all 1185 `dev-fast` tests | dev |

## What and why

Closes #333

Part of #220. The Runtime holds the theme an application draws in, and Kinetra's overlays read it through one switch, `ui::overlay_theme()`. With this, SMB-M87/Kinetra-Lab#482 can give each lab a style of its own. Calm stays the default, so nothing changes on screen.

## Verification

- `cmake --build --preset dev` (all targets), then `ctest --preset dev-fast`: 1185/1185 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, then `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 40/40 passed. The theme cases run: 4 cases, 44 assertions.
- Mutation: with `apply_theme()` skipped on the return to the menu (`if (switched && host.session())`), the launcher case fails on "the menu runs in the launcher's theme". With the code restored, it passes.
- clang-format `--dry-run --Werror` on the changed files. The Clang syntax check (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`) on the changed `.cpp` files.
- `docs/engine/runtime.md` and `docs/engine/launcher-overlays.md` describe `theme()`/`set_theme()`, `overlay_theme()`, `ApplicationRegistration::theme` and calm mode through `set_theme()`.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`.

## Review notes

- The switch to review is `ui::overlay_theme()` in `include/kinetra/runtime/ui/draw.h`. The launcher transition is `apply_theme` in `run_launcher()` (`src/runtime/launcher.cpp`).
- A Lab pull request follows: `Guide` and i4sim's session take the runtime's theme.
- For the next worker: `overlay_style.h`'s color constants are still read by Lab's Evo and i4sim HUDs. A lab's own theme reaches those HUDs only once #482 moves them to `runtime.theme()`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmsX8TTwbgPEhzut2r) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 72.6k tokens written (≈ 112 pages) · 29.0M read · $8.75 at 2026-12 prices, 04:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmsX8TTwbgPEhzut2r","role":"worker","written":72621,"read":28986057,"usd":8.75,"at":"2026-12-11T04:29:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
