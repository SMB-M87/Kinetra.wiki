# feat(ui): on-screen touch controls and the settings gear

*Pull request [SMB-M87/Kinetra#346](https://github.com/SMB-M87/Kinetra/pull/346), merged 2026-12-11 from `feat/219-touch-controls`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the controls live | `include/kinetra/runtime/ui/touch_controls.h`: `ui::TouchControls<A>`, built from `move_stick()`, `action_stick(action)`, `action_button(action, label)`, each in a bottom corner | The user's decision: Kinetra draws one set in the theme's style; a lab only says which actions it shows |
| How a lab reads them | `controls.read(input, bindings, previous, viewport)` in place of `read_actions()`, then `controls.draw(runtime, theme)` | One call adds the controls to the actions; the logic stays headless, so `SyntheticInput` drives every test |
| Finger ownership | A finger that goes down on a shown control holds it until it lifts (or focus is lost); it is taken out of the `Input` that `read_actions()` sees | A stick never pans, taps or pinches, and two sticks held at once each read their own finger (Dotio) |
| Aim stick | `action_stick(action)` holds the action while it points (past the dead zone) and sets the new `Actions::stick[action]` (Y up) | Dotio's aim stick fires while held and gives the aim direction; L3 wires it |
| Dead zone and feel | 15% of the radius reads as zero, then rescaled to reach 1 at the ring; reach 1.25 radii for a finger | Fingers are wide and a resting thumb must not drift |
| Shown when | Only while `Actions::device` is touch: claims need the frame before's device to be touch, and a key hides them | User's decision; a keyboard and mouse player never sees them |
| Look | Control frame of the theme; round when the theme rounds corners, square in a pixel theme; held is lit | "In the theme's style" for every theme, including Lab's pixel theme |
| Gear | New `ui::Icon::gear` (icon 9 of the set), drawn before the word on the SETTINGS button by `ui::draw_icon_text_button()`; the cell keeps its width | The button's hit area and the DEBUG cell stay where they are, so mouse behavior is unchanged |
| Touch-made mouse events | `Window::poll()` also ignores SDL's mouse motion and wheel made from touch (`SDL_TOUCH_MOUSEID`) | From K3's notes: a finger never moves the mouse |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Stick deflection from a synthetic finger, and a dead zone | `kinetra_ui_touch_controls`: "a stick reads its finger's deflection…" | Unit |
| Two sticks by two fingers at once (Dotio), fire held while aiming | "two sticks held by two fingers at once…" | Unit |
| A button's start and hold, a tap within one frame | "a button starts when its finger goes down…" | Unit |
| Controls hidden until touch, hidden after a key press, keys unchanged | "controls show only while touch is the last device…" | Unit |
| A free finger still pans while a stick is held; focus loss frees a control | two more cases | Unit |
| Drawn only while shown, round; the gear on the toolbar | `kinetra_engine_graphics`: "on-screen controls draw only while touch is the last device, and the toolbar has a gear" | Graphics |
| Touch-made SDL mouse motion and wheel leave `Input::mouse` and `wheel` alone; a mouse's own motion still moves it | `kinetra_engine_graphics`: "poll() keeps the mouse where it was for SDL's mouse motion and wheel made from touch" (fails with the guard removed) | Graphics |
| Keyboard and mouse unchanged | every existing test unchanged and green | Full dev-fast + graphics |

## What and why

Closes #219

Step K4 of the [plan](https://github.com/SMB-M87/Kinetra/issues/219#issuecomment-7610256137), the last Kinetra step: on-screen controls for touch (a virtual stick for a direction, a button for an action) drawn by Kinetra in the theme's style, the same in every lab, shown only while touch is the last device. A finger on a control belongs to it until it lifts, so a stick and the pan never fight. The toolbar's SETTINGS button gets a gear.

## Release video

- **What to film:** a lab played by touch with two sticks: Dotio (once L3 wires it) on a touch screen, or the desktop build with a touch screen. Start with mouse and keys, no controls on screen; touch the screen once and the move stick (bottom left) and the aim stick (bottom right) appear; move with the left thumb while aiming and firing with the right; press a key and they vanish. Default seed of the lab.
- **Title card:** Play by touch: two sticks
- **Plain narration:** Touch the screen and a stick appears in each corner: the left one moves, the right one aims and fires while you hold it. Pick up the keyboard and they disappear again.
- **Programmer narration:** Kinetra draws the controls in the theme's style for every lab; a lab only lists which actions it shows. A finger that lands on a control owns it until it lifts and never reaches the gesture reader, so two sticks run at once without panning or pinching the view.

## Verification

Kinetra, code:

- `cmake --build --preset dev` (all) and `ctest --preset dev-fast`: 1221 of 1221 passed, including the 7 new `kinetra_ui_touch_controls` cases.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 44 of 44 passed (two new).
- clang-format `--dry-run --Werror` on every changed `*.h` and `*.cpp`; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on each changed source and test.
- `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests` (201 OK, impact table rows updated), `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_test_input.py`.

## Review notes

- Look at `TouchControls::read()`: claims happen only while the controls were shown the frame before (a hidden control cannot be aimed at), so the first touch after keys only shows them.
- Kinetra's own overlays still read the window's `Input` and see every finger; the controls sit in the bottom corners, clear of the toolbar. A free finger's tap while a stick is held is no tap (its `company` counts the stick's finger); pan and pinch with free fingers work.
- `Theme::icons` grew to 9: a theme that lists its own icons with 8 entries gets an empty gear until it adds one (Lab's pixel theme, if it sets icons).

For the next worker (L-steps):

- Replace `kinetra_lab::actions(input, previous)`'s `read_actions()` with `controls.read(input, bindings, previous, viewport)` for a lab with controls, and draw them after the scene with `controls.draw(runtime, theme)`.
- Dotio: `ui::move_stick<LabAction>()` and `ui::action_stick(LabAction::fire, ui::TouchCorner::bottom_right, "FIRE")`; read the aim from `actions.stick[fire]` (Y up) while `actions[fire].held`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEox23zyCwNv98BfLrp) · [orchestrator](https://claude.ai/code/session_01PNJvEmfsQGcNN66ZmM5KjG)

Effort: 64.1k tokens written (≈ 99 pages) · 17.5M read · $6.50 at 2026-12 prices, 07:40 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEox23zyCwNv98BfLrp","role":"worker","written":64122,"read":17532061,"usd":6.5,"at":"2026-12-11T07:40:41Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
