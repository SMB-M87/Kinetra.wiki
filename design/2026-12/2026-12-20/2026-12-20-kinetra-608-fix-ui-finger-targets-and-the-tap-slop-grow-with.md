# fix(ui): finger targets and the tap slop grow with the display density

*Pull request [SMB-M87/Kinetra#608](https://github.com/SMB-M87/Kinetra/pull/608), merged 2026-12-20 from `fix/606-touch-sizes-x11-density`.*

## What and why

Closes #606

#599's finger sizes are in window units: a touch target of at least 44 and a finger tap slop of 44 / 3. Since #602 the panels grow with the display density, which is above 1 only on X11 with an `Xft.dpi` setting, where window units are physical pixels. At density 2 a finger target was half a finger and the slop half a finger's drift. Both now grow with the density as #602's panels do: `ui::touch_minimum(device, density)` is `min_touch_target × clamp_density(density)` for a finger, and `read_gestures` takes the slop as `tap_slop × clamp_density(input.density)`. At density 1, which is the web, Wayland, Windows and X11 without `Xft.dpi`, nothing changes.

The density reaches each caller from its own input: the launcher's hit test, the explain-mode buttons (`frame.input()`), and the settings toolbar (`SettingsOverlay::toolbar_at(point, device, density = 1)`, given `density_` from the overlay's `update`). The mouse click slop stays in window units.

## Verification

Risk level: Full (verify skill step 2, impact table: `src/runtime/**`, `include/kinetra/runtime/**`)

- `cmake --build --preset dev --target` the view row's targets plus `kinetra_sound_tests`: no warnings. `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|failure_artifacts|label_stack|launcher|layer_set|motion|particles|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets|sound):'`: 841 of 841 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, then `xvfb-run -a ctest --preset graphics -R '^kinetra_engine_graphics:'`: 82 of 82 passed.
- New tests:
  - `kinetra_actions`: the finger tap slop grows with the display density. A drift of 1.5 slops is a drag at density 1 and a tap at density 2; the bounds sit at 2 slops at density 2; below 1 the density counts as 1.
  - `kinetra_ui_layout`: `touch_minimum` is 44 at density 1, 88 at density 2, 44 below 1, and 0 for a mouse.
  - `kinetra_settings_view`: a tap at (30, 45) misses the top bar at density 1 and reaches SETTINGS at density 2.
- clang-format 23.1.5 `--dry-run --Werror` on the changed files: clean. The Clang `-fsyntax-only -Werror` check with `-Wconversion -Wshadow` on the changed `.cpp` files: clean.
- `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py`, `check_test_input.py` and `unittest discover -s tools/tests`: pass.
- **Linux X11, recorded check:** a probe linking `libkinetra_runtime.a` opened a `Runtime` under `xvfb-run -s "-noreset"`, with `RESOURCE_MANAGER` set on the root window between runs. It prints the window's density, `touch_minimum(touch, density)`, and the slop formula of `read_gestures`:

  | Xft.dpi | density | touch target | tap slop |
  | --- | --- | --- | --- |
  | none | 1.00 | 44.0 | 14.67 |
  | 192 | 2.00 | 88.0 | 29.33 |
  | 144 | 1.50 | 66.0 | 22.00 |
  | 96 | 1.00 | 44.0 | 14.67 |

- Web, Wayland and Windows keep density 1, as #602's unit tests and the web smoke's density check show, so their targets are unchanged.

## Review notes

- The toolbar still draws at its fixed size, which is #602's follow-up (toolbar, help view, HUD text). Only its finger target grows here.
- Lab follow-up (for the orchestrator; this session cannot reach Kinetra-Lab): `labs/shared/include/kinetra_lab/guide.h:158-170` calls `SettingsOverlay::toolbar_at(point, device)` at the default density 1, and `Guide::world_input` compares `finger.farthest` with the unscaled `GestureThresholds{}.tap_slop`. Once Lab records this commit, it should pass `input.density` to `toolbar_at` and use `GestureThresholds{}.tap_slop_at(input.density)`, which this pull request adds. Without that, at density 2 on X11 a tap on the grown `?` target also reaches the world.
- For the writer: `Engine-runtime.md` says `min_touch_target` is never multiplied by a UI scale, and `Engine-ui.md` documents `touch_minimum(device)`. Both change here: the density on X11, the new parameter, and the scaled `tap_slop` in the gesture table.
- Review: [reviewer](https://claude.ai/code/session_01PNJvEnCpzBd2pwT824FLG7).

### For the next worker

- `tools/check_test_input.py` refuses a test that constructs an `Input`. Take it from `SyntheticInput::next_frame()` and set `density` on the copy. `SyntheticInput::touch_up(id)` lifts at the current position, so move the finger first.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm1t9eDDiT57YK2SLZ) · [tester](https://claude.ai/code/session_01PNJvEmi1P1L72DNGQD7fks) · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 82.7k tokens written (≈ 127 pages) · 40.6M read · $11.77 at 2026-12 prices, 05:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm1t9eDDiT57YK2SLZ","role":"worker","written":82730,"read":40557077,"usd":11.774,"model":"opus","at":"2026-12-20T05:52:06Z"} -->

https://claude.ai/code/session_01PNJvEm1t9eDDiT57YK2SLZ

---
_Generated by [Claude Code](https://claude.ai/code)_
