# feat(view): the action layer over keyboard and mouse

*Pull request [SMB-M87/Kinetra#338](https://github.com/SMB-M87/Kinetra/pull/338), merged 2026-12-11 from `feat/219-action-layer`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Application actions | `Bindings<A>` / `Actions<A>` templated on the application's enum (ending in `count`); `NoAction` when it has none | The application names its actions (design 3) without a registry; `Runtime::actions()` is `Actions<NoAction>` |
| UI bindings | `default_ui_bindings()`, not a member of `Bindings`; `read_actions` always uses it | An application cannot rebind Kinetra's actions in this issue |
| Chords | A binding is a list of key chords plus mouse buttons; a chord starts when its last key goes down while the others are down | `debug_menu` is Ctrl+Shift in either order, exactly today's rule in `debug_menu.h` |
| `confirm` | Enter and Space | The launcher takes both today; the text field takes Enter only, which K2 keeps (Space is typed text there) |
| `settings` | Ctrl's press | The "tap alone" rule is state over frames; `settings_view.cpp` keeps it over the action in K2 |
| Pan | The pointer's delta while the pan binding is held this frame and the previous; default the right button | Needs the previous frame, so `read_actions(input, bindings, previous = {})` stays pure. Nothing in Kinetra pans with the mouse today |
| Move | Kinetra-defined `move` direction, default WASD or arrows, y up | Same as the Lab's `direction()` today, so L1 can replace it one for one |
| Last device | Keyboard on a key press or typed text, mouse on a click, wheel or pointer move; keyboard when both in one frame; else kept. The first frame's pointer position is no move (`Actions::read`) | Design 4 |
| `Device` and the hint strip's `InputDevice` | Side by side: `InputDevice` picks a hint's words (keys and mouse, touch), `Device` says which device acted; a view maps `keyboard`/`mouse` to `keys_and_mouse`. The touch step adds `touch` to `Device` and the mapping | A hint has two kinds of words, an action three (later four) devices |
| `started` with several bindings | Each binding starts the action on its own (Space while Enter is held starts `confirm` again) | Today's `hit(enter) \|\| hit(space)`; no change in behavior |
| `MouseButton` | Moved from `synthetic_input.h` to `input.h` | Bindings name it; `synthetic_input.h` includes `input.h`, so every user still compiles |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Button start and hold over frames, tap, mouse button | `kinetra_actions` | dev |
| Focus loss releases | `kinetra_actions` | dev |
| Chord in either order | `kinetra_actions` | dev |
| Opposite keys cancel; arrows and WASD equal | `kinetra_actions` | dev |
| Point follows the pointer; pan delta; wheel as zoom; last device | `kinetra_actions` | dev |
| UI actions match today's keys, every key tapped | `kinetra_actions` | dev |
| `poll()` refreshes `Runtime::actions()` and carries the previous frame | `kinetra_engine_graphics` | graphics |
| No change in behavior | Existing suites unchanged and green | dev, graphics |

## What and why

Part of #219

Step K1 of the [plan](https://github.com/SMB-M87/Kinetra/issues/219#issuecomment-7610256137): new `include/kinetra/view/actions.h` with the three kinds of action (button, direction, point), pan and zoom, the last device, the overlay actions `UiAction` on today's keys, and `read_actions()`, a pure function of one frame's `Input`. `Runtime::actions()` next to `input()`, refreshed by `poll()`. No caller changes. Documented in [runtime.md#actions](docs/engine/runtime.md#actions).

**For K2:** the header is `kinetra/view/actions.h`; the names are `UiAction::{confirm, back, up, down, left, right, menu, help, settings, debug_menu, erase}`, read as `actions[UiAction::x].started / .held`.

## Verification

- `cmake --build --preset dev` for the view row targets and `kinetra_runtime`; `ctest --preset dev-fast -R '^kinetra_(actions|behavior|label_stack|launcher|layer_set|presentation|settings_view|synthetic_input|ui_explain|ui_layout|ui_tour|ui_widgets):'`: 402/402 passed.
- `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 41/41 passed.
- clang-format `--dry-run --Werror` on the changed files; Clang `-fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `action_tests.cpp` and `runtime.cpp`.
- Review round 1 fixed in 7bd785e: device on the first frame, `started` per binding documented, a graphics case for `Runtime::actions()`, the test map and `src/runtime/README.md`, the `Key::count` precondition.
- `python3 -B -m unittest discover -s tools/tests` (201 OK), `check_docs.py`, `check_copies.py --base origin/main`, `check_test_input.py`.

## Review notes

- Look at the chord rule in `read_button` and the pan's use of `previous`.
- `Actions::operator[]` is overloaded on `UiAction` and `A`; `ActionEnum` excludes `UiAction` as `A` so the two never clash.

For the next worker: the impact table needs a new test in the `simulation` row too (it includes `math.h`); `MouseButton` now lives in `input.h`. The Lab's `direction()` matches `Actions::move` exactly.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoGPL5tCjon8RUPZ44) · [manager](https://claude.ai/code/session_01PNJvEmfsQGcNN66ZmM5KjG)

Effort: 87.7k tokens written (≈ 135 pages) · 21.2M read · $8.62 at 2026-12 prices, 05:19 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoGPL5tCjon8RUPZ44","role":"worker","written":87660,"read":21229593,"usd":8.62,"at":"2026-12-11T05:19:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
