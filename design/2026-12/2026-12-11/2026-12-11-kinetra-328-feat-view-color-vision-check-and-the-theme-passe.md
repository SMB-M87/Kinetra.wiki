# feat(view): color vision check, and the theme passes it (Kinetra-Lab#501 K1)

*Pull request [SMB-M87/Kinetra#328](https://github.com/SMB-M87/Kinetra/pull/328), merged 2026-12-11 from `feat/501-color-vision`.*

Step K1 of the [plan of SMB-M87/Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501#issuecomment-7606749586); K2 (calm mode) follows, then Lab's steps.

## Problem

Colors carry meaning in every lab and in the UI kit's legends, and nothing checks that they stay apart for people with a color vision deficiency. Measured with the check this pull request adds:

- The default theme's eight legend categories (`include/kinetra/view/ui/theme.h`) are the Okabe-Ito set with its black made grey. That grey merges with the reddish purple for deutans (OKLab distance 0.018) and with the bluish green for protans (0.054), while the comment above them says they stay readable for color blindness.
- Lab's sets fail too (Dotio's enemy states at 0.047, i4sim's force arrows at 0.098 under deutan, before the threshold below); Lab's steps fix those with this check.

**Goals:** a check that a set of colors stays apart under normal, protan, deutan and tritan vision, usable from tests in Kinetra and Lab; a simulation a capture tool can apply to a frame; a perceptual mix for ramps such as heatmaps; the theme's colors with a meaning pass the check.

**Non-goals:** the calm mode and its settings row (K2); Lab's palettes and the capture filter (L1, L2).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Simulation | Machado, Oliveira and Fernandes (2009), severity 1, on linear-light sRGB, clamped | Physiologically based and widely used; full severity is the hardest case, so a set that passes also passes the milder anomalous forms |
| Distance | Euclidean in OKLab (Ottosson 2020) | Close to perceptually even, no reference white, about 40 lines of own code (no library) |
| Threshold `distinct_distance` | 0.07, not the plan's 0.10 | Calibrated on the Okabe-Ito set, the reference for color-blind-safe categories: its seven colors are at least 0.074 apart under every vision (green and reddish purple for deutans). At 0.10 even that reference fails, so no eight-color legend could pass. Still well above a just-noticeable difference (about 0.02), and today's failures (0.018, 0.047) stay failures |
| Where | `kinetra/view/color_vision.h`, header-only like the rest of `view/` | A view mechanism without a game rule; Lab may not compute colors itself (`check_math.py`) |
| The theme's eighth category | Pale cyan `{0.60, 1.00, 1.00}` in place of grey | The color farthest from the other seven under every vision (0.18 at the least) among those that stand out from the panel. Changes one legend color of the picked Calm style; the rest of the style is unchanged |
| Which theme roles are checked | The eight categories, and `on`, `warning`, `danger` | These are told apart by color; `accent`, `value` and the text roles mark state together with position or shape |

```mermaid
flowchart LR
    C["a set of colors<br/>(theme, lab palette)"] --> S["simulate()<br/>normal, protan,<br/>deutan, tritan"]
    S --> O["to_oklab()"]
    O --> D["color_distance()<br/>every pair"]
    D --> F{"closer than<br/>distinct_distance?"}
    F -->|yes| X["ColorClash:<br/>pair, vision, distance"]
    F -->|no| P["passes"]
```

*Takeaway:* every pair of a set is compared under all four visions; the closest pair below the threshold is reported, so a test failure names what merges and for whom.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The simulation matches the paper | `pure red and green look as Machado et al. (2009) predict` (values from the matrices, computed independently) | Targeted |
| Greys and normal vision unchanged | `normal vision changes nothing, and greys stay grey` | Targeted |
| OKLab matches the reference | `OKLab matches Ottosson's reference` (red's L, a, b), black to white is 1, round trip | Targeted |
| A ramp's lightness rises evenly | `a perceptual mix ends at its colors and its lightness rises evenly` | Targeted |
| A clash is found and named | Dotio's old enemy states: attack and kamikaze under deutan; pursue and recover under deutan only | Targeted |
| The reference passes, and the threshold is tight | Okabe-Ito without black passes at 0.07 and fails at 0.08 | Targeted |
| The theme passes | categories, and on/warning/danger; each legend color more than 0.3 from the panel under every vision. Fails on `main`: "colors 6 and 7 merge for deutan at 0.0180722" | Targeted |

## What and why

Adds `kinetra/view/color_vision.h`: `simulate()`, `to_oklab()`, `from_oklab()`, `color_distance()`, `mix_perceptual()`, `find_clash()` and `distinct_distance`, with its tests in `kinetra_ui_layout_tests` (`tests/color_vision_tests.cpp`). The default theme's eighth legend color goes from grey to pale cyan so that the theme passes. Documented in `src/runtime/README.md` (structure, and the look's change rule).

Part of SMB-M87/Kinetra-Lab#501

## Verification

- `cmake --build --preset dev` for the view row's targets, `ctest --preset dev-fast -R '^kinetra_(behavior|label_stack|launcher|layer_set|presentation|settings_view|synthetic_input|ui_explain|ui_layout|ui_tour|ui_widgets):'`: 386 of 386 passed.
- Failure evidence: with `main`'s `theme.h`, `the default theme's colors with a meaning stay apart for every vision` fails with "colors 6 and 7 merge for deutan at 0.0180722".
- clang-format 23.1.5 `--dry-run --Werror` on the changed `*.h` and `*.cpp`; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `color_vision_tests.cpp` (which includes the header).
- `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests` (198 OK), `python3 -B tools/check_copies.py --base origin/main`.

## Review notes

- The plan said 0.10 for the threshold; the Okabe-Ito reference fails that, hence 0.07 (see Decisions). Lab's measured candidates for Dotio's states (about 0.11) pass either way.
- The new test file joins `kinetra_ui_layout_tests` rather than a new target, so the impact table gains a path, not a target.
- For the next worker: Lab calls `kinetra::find_clash(std::array{...})` in its palette tests and `mix_perceptual()` for i4sim's heatmap; `vision_name()` gives the command-line name for the capture filter.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkeZEjy8Z1cvyyRs4V) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 69.9k tokens written (≈ 108 pages) · 25.7M read · $8.23 at 2026-12 prices, 02:41 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkeZEjy8Z1cvyyRs4V","role":"worker","written":69948,"read":25675064,"usd":8.23,"at":"2026-12-11T02:41:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
