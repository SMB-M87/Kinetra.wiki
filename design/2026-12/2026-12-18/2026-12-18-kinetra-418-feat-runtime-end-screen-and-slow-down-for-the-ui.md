# feat(runtime): end screen and slow-down for the UI kit

*Pull request [SMB-M87/Kinetra#418](https://github.com/SMB-M87/Kinetra/pull/418), merged 2026-12-18 from `feat/476-end-screen`.*

## What and why

Part of SMB-M87/Kinetra-Lab#476: step 2a of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/976), the two general mechanisms behind Dotio's end screen. Both have no Dotio names; every duration and word is the caller's, and i4sim's end report (SMB-M87/Kinetra-Lab#494) is the second user.

- **`Slowdown`** (`include/kinetra/view/slowdown.h`, header-only like `TimeControl` beside it, D4): `Slowdown{length, hold}`, `start()`, `advance(real_seconds)`, and `rate_factor()`, `frozen()`, `done()`, `run_seconds()`, each also for a given `elapsed`. The factor falls as `(1 - t/L)²`, so L/3 run seconds pass; from L the run is frozen; `done()` after L + hold. A RunClock takes no rate of 0, so the caller pauses while `frozen()`.
- **`ui::end_screen()`** (`include/kinetra/runtime/ui/end_screen.h`, `src/runtime/ui/end_screen.cpp`, D5 and D8, layout A): an `EndScreen` description (title, subtitle, optional badge, sections `EndFigures` / `EndSeries` / `EndNotes`, action label and hint, card id, `max_width`, `narrow_width` = 480, `backdrop` = 0.55 so the picture stays at about 45 %) and `end_screen(Frame &, Rect area, const EndScreen &, EndScreenState &) -> bool`. It darkens `area`, centers the card, stacks figures two by two below `narrow_width`, and draws only through the kit (`draw_frame`, text by role, `button`, a series line in the kit's colors). `EndScreenState` holds `lock` (0.5 s), `fade` (0.25 s) and `shown`, which the caller advances each frame. The action is taken after the lock by a fresh press of Space, Enter (or a controller's A), the button, or a click or tap anywhere in the area that no other widget holds; a key held from before never counts, Escape stays the caller's. `end_screen_layout()` gives every part's rectangle for tests and capture tools.

## Verification

Level `code` (Kinetra):

- `cmake --build --preset dev` for the runtime and view rows of `tools/verify/impact.md`, `ctest --preset dev-fast -R '^kinetra_(actions|behavior|label_stack|launcher|layer_set|presentation|settings_view|sound|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 511 of 511 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, `ctest --preset graphics -R 'end screen|UI kit'`: 5 of 5 passed, including a new case that draws the end screen and checks the 45 % backdrop and the badge's accent.
- T7: `tests/slowdown_tests.cpp` (in `kinetra_presentation_tests`): rate 1 at the start, falling, 0 at L, frozen from L, done after L + hold, L = 0 freezes at once, L/3 run seconds, its own clock, bad arguments.
- T8: `tests/ui_end_screen_tests.cpp` (in `kinetra_ui_widgets_tests`): every part inside the area at 1280 × 720 and at a phone's 390 × 844 at scale 2 (two by two there), an overfull card keeps the action, the action taken by a click on it only after the lock, Space / Enter / click / tap each only as a fresh press, a click on another widget not taken.
- clang-format 23 `--dry-run --Werror` and a Clang `-Werror -Wconversion -Wsign-conversion -fsyntax-only` check on the new files; `check_docs.py`, `check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests` (279 OK).

## Review notes

- The plan named a separate source for `Slowdown`; it is header-only, as every other `view/` helper, so it builds into no library and its tests sit in the headless presentation target.
- The plan placed tests under `tests/view/` and `tests/runtime/`; Kinetra keeps tests flat in `tests/`, so they are `tests/slowdown_tests.cpp` and `tests/ui_end_screen_tests.cpp`, added to the impact table's rows.
- The fade-in (D4's "the screen fades in") is in `EndScreenState::fade` through `ScopedOpacity`; calm mode passes `fade = 0` and `Slowdown{0, hold}`.

- Tester findings, fixed in a311dc6: a finger put down during the lock no longer takes the action when it lifts after it (`EndScreenState::locked_fingers`); in a card too short for the action and its hint, the hint goes first and the action shrinks to the card, so both stay inside. The `figure_columns` comment now says "at most two".

- Review round 1, fixed in 683e8aa and 54f2c2f: the contract for the caller's widgets under `area` (the screen now holds a press against widgets called after it), the title kept clear of the badge, rows in `tests/README.md` and `docs/engine/launcher-overlays.md`, and `Slowdown` in `docs/engine/runtime.md`'s tick-rate contract.

### For the next worker

- Step 2b: `Slowdown slow{1.0, 0.3}` (calm mode: `{0.0, 0.3}` and `EndScreenState{.lock = 0.5, .fade = 0}`); each frame `slow.advance(dt)`, then `if (slow.frozen()) mode = RunMode::paused; else clock.follow_rate(base * slow.rate_factor());`; once `slow.done()`, show the screen with a fresh `EndScreenState` and `state.advance(dt)` each frame.
- Fill `EndScreen` from `RoundEnd`: the cause line with its side as `subtitle`, four `EndFigure`s in one `EndFigures` (leave `comparison` empty until step 3), the health trace as `EndSeries`, "not counted" reasons as `EndNotes`. Pass the whole window as `area`; the component darkens it.
- While the end screen shows, call Dotio's HUD widgets (pause, settings, touch controls) after `end_screen()` or not at all: a press in `area` is the screen's only against widgets called after it.
- Point `external/Kinetra` at this pull request's merge commit.

Sessions: [worker](https://claude.ai/code/session_01PNJvEma7sPCMgAM8VLpRXr) · [tester](https://claude.ai/code/session_01PNJvEkSD5uzQzVhZZeND2B) · [manager](https://claude.ai/code/session_01PNJvEn7gRvZdbmDPNQoUMQ) · [orchestrator](https://claude.ai/code/session_01PNJvEoQD8QGK8ZJttZ7pgn)

Effort: 58.0k tokens written (≈ 89 pages) · 21.9M read · $8.04 at 2026-12 prices, 10:18 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEma7sPCMgAM8VLpRXr","role":"worker","written":57991,"read":21850298,"usd":8.04070104,"at":"2026-12-18T10:18:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
