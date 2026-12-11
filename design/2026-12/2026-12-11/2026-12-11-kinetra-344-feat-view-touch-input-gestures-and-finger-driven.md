# feat(view): touch input, gestures and finger-driven overlays

*Pull request [SMB-M87/Kinetra#344](https://github.com/SMB-M87/Kinetra/pull/344), merged 2026-12-11 from `feat/219-touch`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where gesture state lives | Each `Finger` in `Input` carries `start`, `previous`, `farthest` and `company`; `read_gestures()` is a pure function of one frame | `ui_actions()` reads without the frame before, so overlays get taps, drags and pinches with no new state; `SyntheticInput` drives every test |
| When a tap clicks | On the finger's release, within `tap_slop` (10 logical px), alone the whole time; `point.started` with `held` false | A drag on a list never presses the row it starts on; a two-finger touch is never a tap |
| Pan and zoom | One-finger drag adds to `pan` (and sets `panning`); pinch adds `(spread change) / pinch_step` (40 px) to `zoom` | Views that already read pan and zoom work with a finger unchanged. Whether a control is under the finger is the view's call (a list over the finger scrolls) |
| Mouse vs touch in `Actions` | New `Actions::mouse`; mouse moves and mouse pan compare with `previous.mouse`, not `previous.point.position` | The point follows the finger, so comparing with it would read every touch as a mouse move. Identical for mouse and keyboard; keeps the Lab's `actions(input, previous)` contract for the last device |
| Device priority | keyboard, then touch, then mouse | A finger and a stale mouse in one frame: the finger is what the player used |
| SDL | `SDL_HINT_TOUCH_MOUSE_EVENTS` = 0, and mouse button events with `SDL_TOUCH_MOUSEID` skipped | One tap is read once; touch never presses the mouse button |
| Gear button | The toolbar's existing SETTINGS button is the touch way in (a tap is a click); RESUME closes the panel | It already sits top left and opens the panel on a click; drawing a new gear icon would change every capture, which this step must keep unchanged. A gear glyph can come with K4's on-screen controls |
| Debug menu, inspector | No touch work; a tap still clicks there | Decided by the user: they stay mouse and keyboard |
| Hint words | `InputDevice::touch` and `ui::hint_device(Device)`; `hint_text()` returns `Hint::touch` for it | The mapping actions.h promised for this step |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Tap = pointer pressed at the tap, on release; mouse position kept | `kinetra_actions`: tap tests, including `ui_actions()` with no frame before | dev |
| One-finger drag pans; no tap after a drag | `kinetra_actions`: drag test | dev |
| Pinch zooms in and out | `kinetra_actions`: pinch test | dev |
| Two fingers at once: no tap, not even the last one up | `kinetra_actions` | dev |
| Finger lost with focus: no tap, fingers gone | `kinetra_actions`, `kinetra_synthetic_input` | dev |
| Touch never reads as a mouse move; mouse pan after touch | `kinetra_actions` | dev |
| Scripted fingers obey what fingers can do | `kinetra_synthetic_input` | dev |
| A list scrolls by whole rows under a dragged finger; a tap selects | `kinetra_ui_widgets` | dev |
| SDL finger events through `Window::poll()` equal the script; no click | `kinetra_engine_graphics` | graphics |
| Keyboard and mouse unchanged | every existing test unchanged and green | dev + graphics |

## What and why

Step K3 of the plan in https://github.com/SMB-M87/Kinetra/issues/219#issuecomment-7610256137: touch. `Input` gets the fingers of a frame (`Finger`), filled by `Window::poll()` from SDL's finger events and scripted by `SyntheticInput` (`touch_down`, `touch_move`, `touch_up`, `touch_tap`). The new headless `view/gestures.h` reads a tap, a one-finger drag and a pinch from one frame, and `read_actions()` maps them onto the pointer, pan and zoom, with `Device::touch` as the last device. So the player overlays (launcher, explain cards, tour, help, the kit's buttons) work with a finger; a finger dragged over a list scrolls it.

Part of #219

## Verification

- `cmake --build --preset dev` (all targets): green.
- `ctest --preset dev-fast -R '^kinetra_(actions|behavior|label_stack|launcher|layer_set|presentation|settings_view|synthetic_input|ui_explain|ui_layout|ui_tour|ui_widgets):'`: 417/417 passed.
- `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 42/42 passed, including the new finger test.
- clang-format 23 `--dry-run --Werror` on the changed files; Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the changed `.cpp` files.
- `tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_test_input.py`, `python3 -B -m unittest discover -s tools/tests`: all pass.

## Review notes

- Look at `read_actions()` in `include/kinetra/view/actions.h`: `Actions::mouse` replaces `previous.point.position` as the base for mouse moves and mouse pan. With no fingers `point.position == mouse`, so keyboard and mouse behave exactly as before.
- A one-finger drag pans the world as well as scrolling a list under it; whether an overlay should take the drag from the application is left to K4, which adds on-screen controls and the "no control under the finger" rule.
- `ListState` gains `dragged{0}` (a part of a row not yet scrolled).
- SDL finger pushes on Windows' sdl2-compat are untested here; CI's Windows job will show it.

For the next worker:
- Touch reaches overlays through `ui_actions()` because gestures are one-frame; keep new gestures that way (put what they need in `Finger`).
- `Actions::point.held` is never set by a finger; K4's sticks should read `Input::fingers` or `read_gestures()` directly.
- `ui::hint_device(actions.device)` gives the hint strip's words.
- From the review (left for K4): skip touch-made `SDL_MOUSEMOTION` and wheel events (`which == SDL_TOUCH_MOUSEID`) in `Window::poll()` too, so touch never moves `Input::mouse` on a platform that ignores the hint; a pinch adds to `zoom`, which moves a slider or scrolls a list under the fingers, a case for the "no control under the finger" rule.
- For the Lab pointer bump: `kinetra_lab::hint_device` (`labs/shared/include/kinetra_lab/guide.h`) switches over `kinetra::Device` without `touch` (`-Wswitch`); replace it with `ui::hint_device`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpQ7gqmLTAf7BNr8fB) · [orchestrator](https://claude.ai/code/session_01PNJvEmfsQGcNN66ZmM5KjG)

Effort: 54.7k tokens written (≈ 84 pages) · 13.9M read · $5.33 at 2026-12 prices, 06:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpQ7gqmLTAf7BNr8fB","role":"worker","written":54712,"read":13891459,"usd":5.33,"at":"2026-12-11T06:38:57Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
