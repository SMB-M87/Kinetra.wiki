# feat(view): a drag button that points on release and pans past the tap slop, and without_keys for a key list

*Pull request [SMB-M87/Kinetra#542](https://github.com/SMB-M87/Kinetra/pull/542), merged 2026-12-19 from `feat/537-drag-button`.*

## Problem

Evo and i4sim are to pan their camera with a left-button drag while a click without a drag keeps its meaning (SMB-M87/Kinetra-Lab#1075, [decided](https://github.com/SMB-M87/Kinetra-Lab/issues/1075#issuecomment-7865106458)). `read_actions` tells a tap from a drag for one finger (`read_gestures`), but for the mouse it knows only `pan` (held: pan at once) and `point` (pointed at the press). Telling a click from a drag is a mechanism, so it comes here. Those two labs also drop the arrows, WASD and the gamepad from their input, menus and panels included, and `without_keys` only clears every key.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the click-or-drag rule lives | `Bindings::drag`, a button read by `read_actions`, empty by default | Every application reads as before; a lab opts in with its own bindings, as it does for `pan` and `point` |
| When it points | On the release, at the pointer, while it stayed within `GestureThresholds::tap_slop` of where it went down; at once for a press and release within one frame | As a finger's tap: one threshold tells a click from a drag for mouse and touch alike |
| How it pans | Past the slop, by the pointer's movement each frame, into `Actions::pan` and `panning`, with `dragging` set | The same fields a right-button pan and a finger drag fill, so a lab's camera code reads one place |
| Where it started | `Actions::drag_from`, set at the press and carried while held | A lab pans only for a drag that started on its world, not on its panels |
| Letting a press go | A press arms only in its own frame; a lab that clears `drag_from` lets the press go: no pan, no point | A press a panel took at once must not point again at its release in the world |
| Dropping keys | `without_keys(Input, std::span<const Key>)` beside `without_keys(Input)` | The lab names the keys; clearing them is the mechanism |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A still press points once, at its release | `kinetra_actions`: "a drag button that stays within the tap slop points once, on its release" | Targeted |
| A press and release in one frame points then | "a drag button pressed and released within one frame points in that frame" | Targeted |
| A drag pans by the movement and points nowhere | "a drag button past the tap slop pans by the pointer's movement and points nowhere" | Targeted |
| A press the application lets go, or one held before reading starts, does nothing | Two cases of the same names | Targeted |
| Without the binding nothing changes | "without a drag binding the left button points at its press, as before", and every existing suite | Targeted |
| `without_keys` with a list | "without_keys clears only the keys named" | Targeted |
| Lab's use: Evo and i4sim pan by a left drag and drop the keys | SMB-M87/Kinetra-Lab's pull request for #1075, its explain and controller tests | Full |

## What and why

Closes #537

`Bindings::drag` makes a button that clicks or drags, decided by `GestureThresholds::tap_slop` as a finger's tap is: a press that stays within it points once at its release, one that goes past it pans by the pointer's movement and points nowhere. `Actions::drag_from` says where the press went down and `Actions::dragging` that it went past the slop; an application that clears `drag_from` lets the press go. `without_keys(Input, keys)` clears only the keys named. Both are for SMB-M87/Kinetra-Lab#1075, where Evo and i4sim move their camera by drag only.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/view/**` is the view row and public headers, Full dev)

- `cmake --build --preset dev --target kinetra_action_tests` and `ctest --preset dev-fast -R '^kinetra_actions:'`: 36 passed.
- `cmake --build --preset dev --target kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests kinetra_debug_steer_tests kinetra_failure_artifacts_tests kinetra_layer_set_tests kinetra_label_stack_tests kinetra_action_tests kinetra_synthetic_input_tests kinetra_tests kinetra_ui_layout_tests kinetra_control_tests` and their `ctest --preset dev-fast` rows: 695 passed.
- `clang-format --dry-run --Werror` on the three files; `clang++ -fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `tests/action_tests.cpp`.
- `python3 -B tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_comments.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: pass.
- Lab against this branch: Evo's, i4sim's, Demo's, Dotio's and the shared suites in `dev` (1000 cases) and Evo's and i4sim's `graphics` suites (74) pass; see the Lab pull request.
- Graphics preset of Kinetra itself not run here; CI runs it.

## Review notes

Lab's pull request for SMB-M87/Kinetra-Lab#1075 records this branch's commit and merges after this one.

### For the next worker

A release-time click mixes with widgets that act at the press: Lab's sessions clear `drag_from` at a press their panels took, else the release points into the world under a closed panel.

Sessions: [worker](https://claude.ai/code/session_01PNJvEn1BWTFqKr92YxAq5h) · [tester](https://claude.ai/code/session_01PNJvEmixC4Agcmd2zFaFei) · [orchestrator](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: 150.0k tokens written (≈ 231 pages) · 59.9M read · $18.68 at 2026-12 prices, 13:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEn1BWTFqKr92YxAq5h","role":"worker","written":149999,"read":59921943,"usd":18.679,"model":"opus","at":"2026-12-19T13:57:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
