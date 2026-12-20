# fix(touch): the explain card clear of the touch controls, a key in a menu hides them, a click points at the mouse

*Pull request [SMB-M87/Kinetra#605](https://github.com/SMB-M87/Kinetra/pull/605), merged 2026-12-20 from `fix/358-touch-tap-and-tour`.*

## Problem

Touch on a phone, in four small faults of the shared input pattern (#358 and its comment of 2026-12-11, from SMB-M87/Kinetra-Lab#825 and SMB-M87/Kinetra-Lab#832):

1. **A tap beside a held control.** Already fixed on `main` by 1ffa2ea (2026-12-18): `TouchControls::read` takes the controls' fingers out of the frame and resets the company of the free ones, so a second finger's tap beside a thumb on a stick or button is a tap. Proven by `kinetra_ui_touch_controls:a tap beside a held stick or button is a tap, in the frame it ends` and the next five cases, and in the web build at a phone's size by `tools/web_smoke.mjs` (412×915, `slow: tap N up` beside the held stick at four times CPU throttling). Nothing left to build here; Evo and i4sim still read raw fingers, which the issue leaves to a Lab step.
2. **The explain card lands on the touch controls.** The tour of the issue is gone (removed 2026-12-16, SMB-M87/Kinetra-Lab#938); what is left of "the ? finger, hint, tour card" is the explain card of `explain_mode()`, placed beside the pointer and flipped only at the window's edges. On touch there is no mark beside the finger (`explain_indicator()` draws none), so the card is the one thing to place. At 844×390, a tap on the stick to explain it puts the card over the stick's top; at 390×844 a tap near the bottom puts it over the stacked buttons.
3. **Typing in a menu does not hide the touch controls.** Each lab hands `TouchControls::read` the input without the keys the menu or settings panel took (`without_keys(input)`, or an empty `Input` while a panel is modal), so the controls never see the key and keep showing, although every other key hides them.
4. **A mouse click while a finger rests points at the finger.** `read_actions()` took `Gestures::at` (the first finger) over the mouse for every point.

The fifth point of the comment, the touch HUD that shifts sideways with the statistics' width, is application code in each lab: filed as SMB-M87/Kinetra-Lab#1156 (`next`, no version).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Point 4 | Done in 9109949: a tap points where it was, a press or hold of the point binding (the mouse in every binding today) points at the mouse, otherwise a resting finger points as before | The device that acted points; a resting finger still points between clicks, as Evo's held-finger cases need |
| Point 2, the areas | `TouchControls::areas(theme)`: each shown control's square where it is drawn (a stick around its `origin`, which a floating stick moves to the thumb; a button around its `center`), a labelled stick's reaching up over its label; empty while hidden | The controls know their layout; the guide in Lab only passes it on |
| Point 2, the placement | `explain_mode(..., std::span<const ui::Rect> avoid = {})`. The card's first choice stays today's corner (below-right of the pointer, flipped at the window's edges). With areas to avoid, it takes the free spot nearest that corner among the four corners around the pointer and each corner pushed just clear of each area, all clamped to the window; the finger's own square counts as an area. With no free spot, the least covered. With `avoid` empty the card lands exactly where it does today | The user chose B, "dichtbijzijnde vrije plek" (2026-12-20); the corners alone were not enough when the finger rests on a control itself |
| Point 2, above the finger | No: the card keeps today's first choice on touch too (option C, not chosen) | The user's choice |
| Point 3 | An overload `TouchControls::read(input, bindings, previous, viewport, const Input &frame)`: `frame` is the window's whole input; a key or text in it makes the keyboard the device and hides the controls, unless a control finger moved in that frame, as the read without `frame` decides for a key in its own input. `read_actions()`'s key test becomes `typed(const Input &)` in `actions.h`, used by both | The lab keeps taking keys away for its menus; the controls still learn that the keyboard was used |
| Lab | One Lab pull request after this one: `Guide::frame` passes an `avoid` span; Demo, Dotio, Evo and i4sim pass `controls_.areas()` and their whole `input` to `controls_.read` | Both Kinetra changes are additive with defaults, so Lab builds unchanged on this branch and its pointer can move first |
| Linux | All of it is header and runtime code with no platform branch; tests run headless on Linux (dev and graphics), the web smoke on Linux in CI's `web` job | The user's standing note: Linux is not second to Windows |

## Look

Point 2 moves the card where it would cover a control. [Before and after pictures](https://claude.ai/artifact/UyNwZ2peQtnJ5vDhmVShTe), rendered headless from the engine at 844×390 and 390×844; the user chose B, the nearest free spot, on 2026-12-20 (*Seen by the user* on #358). Points 3 and 4 change no look.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A mouse click while a finger rests points at the mouse; the finger still points between, and taps when it lifts | `kinetra_actions:a mouse click while a finger rests points at the mouse, …` (fails on `main`, passes here) | dev |
| A second finger's tap beside a held control is a tap | Existing `kinetra_ui_touch_controls` cases and the web smoke (point 1) | dev, web |
| The card avoids every shown control and the finger at 844×390, 390×844 and 1280×800, for a finger on a 40-unit grid and on each control | `kinetra_ui_explain:on a phone the card keeps clear of every touch control and of the finger, …` (144 failures with today's placement, none with this) | dev |
| With no areas, the card lands where it did; with one, it moves to the nearest free spot | `kinetra_ui_explain:a card that would cover a control moves to the nearest free spot, …` and the existing edge and badge cases | dev |
| `areas(theme)` is empty while the controls are hidden, and covers the drawn circles and a stick's label while shown; a floating stick held away has its area where it is drawn (the reviewer's two points) | New `kinetra_ui_touch_controls` cases (each fails under its mutation: `center` for a stick, the label left out) | dev |
| A key or typed text in the whole frame hides the controls, though the input read had none; a finger shows them again; a key held since an earlier frame does not | New `kinetra_ui_touch_controls` cases, three of them the tester's | dev |
| A key in the frame a thumb moves the stick keeps the controls shown, as a key in the read input does (the tester's finding 1) | `kinetra_ui_touch_controls:a key in a frame where a thumb moves the stick keeps the controls, as in the read input` (fails on 89628c6) | dev |
| Areas that leave the first spot free change nothing, at an edge too; a sideways push past a tall control; no free spot keeps the first spot; a tap while the mouse button is held points at the tap | The tester's `kinetra_ui_explain` and `kinetra_actions` cases | dev |
| Drawing unchanged otherwise | `kinetra_engine_graphics` | graphics |
| Touch in the web build at a phone's size | `tools/web_smoke.mjs` in CI's `web` job; a step that opens explain mode is out of reach of the smoke's bare session, so the placement is proven by the unit cases | web |

## What and why

Closes #358

## Verification

Risk level: Full (impact table: `include/kinetra/runtime/**`).

On 54aeba7:

- `cmake --build --preset dev --target kinetra_action_tests kinetra_ui_touch_controls_tests kinetra_ui_explain_tests kinetra_settings_view_tests kinetra_launcher_tests`; `ctest --preset dev-fast -R '^kinetra_(actions|ui_touch_controls|ui_explain|settings_view|launcher):'`: 256/256 passed. The mouse case fails with `actions.h` from `main`; the grid case fails 144 times with today's placement.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`; `ctest --preset graphics -L graphics -R '^kinetra_engine_graphics:'`: 82/82 passed.
- clang-format 23.1.5 `--dry-run --Werror` and a Clang `-fsyntax-only` check with the warning flags on the changed files; `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --base origin/main`, `check_test_input.py`: clean. `tools/tests`: 8 `check_docs` repository cases fail the same with and without this change in this shallow clone (no `origin/wiki`); CI runs them.

## Review notes

- The Lab wiring for the whole-frame read and the card's areas is SMB-M87/Kinetra-Lab#1157.
- Known and left as it was (the tester's finding 2, before this change too): after a key hides the controls while a thumb holds the stick still, the stick keeps steering until the thumb moves and the controls show again. This change only makes a key from a menu reach that state.

Files shared with the Lab manager's SMB-M87/Kinetra-Lab#1136 and #1147: none in Kinetra (they change `src/runtime/launcher.cpp` and `settings_view.cpp`; this changes `view/actions.h`, `runtime/ui/touch_controls.h`, `runtime/ui/explain_mode.h` and `.cpp`). In Lab, the follow-up touches `labs/shared/include/kinetra_lab/guide.h` and the four `labs/*/src/presentation/session.cpp`; #1147 may touch Evo's `session.cpp` for its census `FrameState`, on other lines.

Sessions: [worker](https://claude.ai/code/session_01PNJvEok3jM1qQUjzwM5BV6) · [tester](https://claude.ai/code/session_01PNJvEnM1rcnFY4FHkYwSUP) · [reviewer](https://claude.ai/code/session_01PNJvEm5XQghXwf4E25aQRh) · [orchestrator](https://claude.ai/code/session_01PNJvEo2LUa2svM3WJkhwn5)

Effort: 167.0k tokens written (≈ 257 pages) · 83.5M read · $25.40 at 2026-12 prices, 13:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEok3jM1qQUjzwM5BV6","role":"worker","written":167025,"read":83461235,"usd":25.40307064,"model":"opus","at":"2026-12-20T13:46:03Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
