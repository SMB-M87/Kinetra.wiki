# feat(view): calm mode as a setting, and the theme motion it switches off (Kinetra-Lab#501 K2)

*Pull request [SMB-M87/Kinetra#329](https://github.com/SMB-M87/Kinetra/pull/329), merged 2026-12-11 from `feat/501-calm-mode`.*

Step K2 of the [plan of SMB-M87/Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501#issuecomment-7606749586); independent of K1 (SMB-M87/Kinetra#328), either may merge first. Lab's steps follow.

## Problem

Screen shake, hit flashes and animated transitions are coming with SMB-M87/Kinetra#220, and Evo already flickers its campfire and flashes its brain panel. Nothing lets a player switch such motion off, and nothing gives #220 one place to read whether it may.

**Goals:** a calm-mode setting that an application keeps for the whole run and shows as a row of its settings panel, the same row in every application; a part of the theme that says how much the look may move, so that shake, flashes and transitions read one value and calm mode switches them off.

**Non-goals:** the effects themselves (#220) and Lab's use (step L3: Evo's flicker and flash, the row in every lab, a flash check); a palette setting, which waits for the user's decision D1 in the plan; saving the setting across runs (SMB-M87/Kinetra-Lab#475).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the setting lives | `kinetra::Accessibility { bool calm; }` in `kinetra/view/accessibility.h`, a plain value the application owns for the run | Sessions are created without the `Runtime` (`ApplicationRegistration::create` takes the camera and a variant), and Kinetra keeps no global mutable state; Lab's launcher keeps it the way it keeps each lab's guide memory, so the choice holds across sessions |
| The row | `calm_mode_row(Accessibility &)` returns the `ToggleRow` CALM MODE; the application places it among its rows | Decision 0013: Kinetra owns the panel, applications own the rows. Inserting a row inside the overlay would shift the indices Lab's tools click by. One factory keeps the label and the flag the same everywhere |
| What calm mode switches off | `ui::Motion` in `Theme`: `shake_scale` (0), `flashes` (false: an effect shows as a steady mark instead), `transition_scale` (0: transitions end at once); `calm_flashes_per_second` = 3 (WCAG 2.3.1) for the faster changes that count as a flash | The plan's list; movement, trails, simulation speed and the tour stay, because they carry the content |
| How the theme gets it | `ui::theme_for(settings, theme = default_theme())` | An application's own theme (#220's pixel look for Dotio, for example) keeps its look and gets calm motion too |
| Camera | Nothing yet | No 2.5D camera exists; calm mode will switch off its shake, bob and automatic turns when it comes, not slow it |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The row flips the application's setting, and is labelled CALM MODE | `the calm mode row flips the application's setting` (`kinetra_settings_view_tests`), through the overlay's own click handling | Targeted |
| Calm mode takes shake, flashes and transitions away and keeps the rest of the look, also for an application's own theme | `calm mode takes the theme's shake, flashes and transitions away and keeps the rest` (`kinetra_ui_layout_tests`) | Targeted |
| The default theme is unchanged | the same case: `default_theme().motion` is all on, and `theme_for({})` too | Targeted |

## What and why

Adds `kinetra/view/accessibility.h` (`Accessibility`, `calm_flashes_per_second`), `ui::Motion`, `ui::calm_motion` and `ui::theme_for()` in `view/ui/theme.h`, and `calm_mode_row()` in `runtime/settings_view.h`. Documented in `docs/engine/launcher-overlays.md` (settings overlay) and `src/runtime/README.md`. Nothing draws differently yet: Lab's step L3 puts the row in every lab and lets Evo's effects read the motion, and #220's shake, flashes and transitions read it when they come.

Part of SMB-M87/Kinetra-Lab#501

## Verification

- `cmake --build --preset dev` for the view and runtime rows' targets, `ctest --preset dev-fast -R '^kinetra_(behavior|label_stack|launcher|layer_set|presentation|settings_view|synthetic_input|ui_explain|ui_layout|ui_tour|ui_widgets):'`: 380 of 380 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 38 of 38 passed (headless Mesa).
- clang-format 23.1.5 `--dry-run --Werror` on the changed `*.h` and `*.cpp`; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `ui_layout_tests.cpp` and `settings_view_tests.cpp`.
- `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests`, `python3 -B tools/check_copies.py --base origin/main`.
- No `Theme{...}` aggregate initialization exists in Kinetra or Lab, so the new member breaks no caller.

## Review notes

- The plan had the overlay add Kinetra-owned rows; a row factory fits decision 0013 better and leaves Lab's row indices alone (see Decisions).
- If the user picks a COLOR-BLIND SAFE setting (D1), it becomes a second flag of `Accessibility` with its own row factory.
- For the next worker: Lab's launcher owns one `kinetra::Accessibility` and hands it to each lab's session; `kinetra_lab::settings_rows` gains the row (and `settings_row()` the label); draw with `ui::theme_for(settings)`. #220's worker reads `theme.motion` for shake, flashes and transitions.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkeZEjy8Z1cvyyRs4V) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 64.9k tokens written (≈ 100 pages) · 19.2M read · $6.74 at 2026-12 prices, 02:39 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkeZEjy8Z1cvyyRs4V","role":"worker","written":64917,"read":19247885,"usd":6.74,"at":"2026-12-11T02:39:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
