# feat(ui): panels scale with the display density

*Pull request [SMB-M87/Kinetra#602](https://github.com/SMB-M87/Kinetra/pull/602), merged 2026-12-20 from `feat/335-ui-dpi-scale`.*

## Problem

The debug menu and the settings panel scale with the window (`DebugMenu::scale`, `SettingsOverlay::scale`) up to a cap of 1.5 and 2. They read the window in window units, which are logical pixels on Wayland, Windows and the web, but physical pixels on X11. On an X11 display set to 192 dpi the panels stopped at 1.5 physical pixels per unit, half the size the desktop asks for.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What the density measures | Window units per logical pixel (96 dpi): `Input::density`, set once by the window | Panels already place themselves in window units; only the step from logical to window units was missing |
| Where it differs from 1 | Only on X11, from `Xft.dpi` (the desktop's scale setting), clamped to [1, 4] | Wayland and macOS (SDL `ALLOW_HIGHDPI`) and the web (canvas buffer = CSS × devicePixelRatio) already give logical window units and put the density in the drawable, which `drawable_scale_` handles. Windows runs DPI-unaware (no manifest), so the OS scales the window and window units are logical too. The physical dpi from `SDL_GetDisplayDPI` is not used: a 15" 1080p laptop at 100 % would then grow, a change of look at 100 % |
| How X11 is read | `dlopen("libX11.so.6")`, `XResourceManagerString`; no X11 link or header | SDL2 does not read `Xft.dpi`; dlopen keeps the build free of X11 headers and does nothing where libX11 is missing |
| What the density changes | Only the cap: `scale = min(cap × density, w / fit.x, h / fit.y)` (`ui::fit_scale`) | The fit to the window is already in window units; at density 1 the formula is the old one, so nothing changes at 100 % |
| Does the 1.5 cap stay (open item of the task) | It stays, in logical units: 1.5 × density window units | Measured (tests in `launcher_tests.cpp`, `settings_view_tests.cpp`): a phone window, 390 × 844 CSS px, gives 1.30 at density 1 and at density 3; the window's width binds, so the cap does not matter there. A 4K window at density 2 gives 3.0 = 2 × the 1.5 of 1920 × 1080 at density 1: the same physical size as a 1080p screen at 100 %. At density 1 the 4K window keeps 1.5, as today. Raising the cap would grow every large window at 100 %; dropping it would let the panel cover a 4K window |
| How a panel learns the density | `DebugMenu::density` and `SettingsOverlay::density_` are taken from the `Input` in `update`; `scale(viewport, density = 1)` stays static | No signature change for callers in Lab; an app's panel gets the density with no change |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The density is dpi / 96, never below 1, at most 4, and NaN gives 1 | `kinetra_ui_layout`: a display density is the dpi over 96 | Targeted |
| `Xft.dpi` is read from its own line, odd values are refused | `kinetra_ui_layout`: the xft dpi is read from its own line | Targeted |
| Only X11 adds a density; Wayland, Windows, web and macOS give 1 | `kinetra_ui_layout`: only x11 adds a density | Targeted |
| At density 1 the scale is today's for every window; the cap lifts and the fit holds | `kinetra_ui_layout`: a fit scale lifts only its cap; `kinetra_launcher` and `kinetra_settings_view`: the cap grows with the display density | Targeted |
| A panel takes the density of its input and places itself by it | `kinetra_launcher`: a debug menu takes the density of its input; `kinetra_settings_view`: the settings panel takes the density of its input | Targeted |
| Linux X11: the real window reads `Xft.dpi` | Recorded check below, Xvfb | Full |
| Web on a phone (devicePixelRatio 2.625): density 1, viewport in CSS px, panel fit to CSS px | `tools/web_smoke.mjs` touch run, CI `web` job | Full |

## What and why

Closes #335

Panels scale with the display's density as well as the window: on X11 the debug menu and the settings panel grow with the desktop's `Xft.dpi`, so a 4K screen at 200 % shows them at the size a 1080p screen at 100 % does. Nothing changes at 100 %, on Wayland, on Windows or in the web build, where the window already counts in logical pixels.

Builds on #599's units: `min_touch_target` (44 window units) and the tap slop stay in window units, which are logical pixels everywhere but X11; at density 1 they are unchanged. Once #599 merges, `origin/main` comes in here; both touch `settings_view.h` and `settings_view.cpp` in separate places.

## Verification

Risk level: Full (verify skill step 2, impact table: `include/kinetra/runtime/**`, `src/runtime/**`)

- `cmake --build --preset dev --target kinetra_debug_steer_tests kinetra_failure_artifacts_tests kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_layer_set_tests kinetra_label_stack_tests kinetra_action_tests kinetra_motion_tests kinetra_particles_tests kinetra_synthetic_input_tests kinetra_tests kinetra_ui_layout_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests kinetra_control_tests kinetra_record_tests kinetra_sound_tests`, no warnings
- `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|failure_artifacts|label_stack|launcher|layer_set|motion|particles|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets|sound):'`: 829 of 829 passed
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, `xvfb-run -a ctest --preset graphics -R '^kinetra_engine_graphics:'`: 82 of 82 passed
- clang-format 23.1.5 `--dry-run --Werror` on the changed `*.h` and `*.cpp`: clean; `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `window.cpp`, `settings_view.cpp` and the three test files: clean
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py`, `python3 -B -m unittest discover -s tools/tests`: pass; `node --check tools/web_smoke.mjs`: pass
- **Linux X11, recorded check:** a probe linking `libkinetra_runtime.a` opened a `Runtime` under `xvfb-run -s "-noreset"`, with `RESOURCE_MANAGER` set on the root window between runs: no resource gave density 1.000 and debug scale 1.500 at 3840 × 2160; `Xft.dpi: 192` gave 2.000 and 3.000; `Xft.dpi: 144` gave 1.500 and 2.250; `Xft.dpi: 96` gave 1.000 and 1.500; `SDL_VIDEODRIVER=offscreen` gave 1.000.
- **Linux Wayland:** no compositor in the container; SDL's Wayland driver with `ALLOW_HIGHDPI` reports logical window units, so the density is 1 by `display_density("wayland", …)` (unit test). An SDL2 app under XWayland goes through the X11 path, with `Xft.dpi` as the compositor sets it.
- **Windows:** not run here; the executable has no DPI-awareness manifest and sets no SDL DPI hint, so Windows scales the window and window units are logical; density 1 by the unit test. CI's `windows` job builds and runs the suites.
- **Web on a phone:** not run here (no Emscripten); the touch run of `tools/web_smoke.mjs` (412 × 915, devicePixelRatio 2.625) now fails unless the density is 1, the viewport is 412 × 915 and the debug panel's scale is the fit to those CSS pixels; it already checks the drawing buffer is CSS × devicePixelRatio. CI's `web` job runs it.

## Review notes

- The X11 reader runs once, at window creation: a change of `Xft.dpi` while the app runs is seen at the next start.
- The toolbar, the help view and the HUD text do not take the density yet: the task names the panels. Follow-up if wanted.
- Lab follow-up (for the orchestrator; this session cannot reach Kinetra-Lab): `labs/i4sim/src/presentation/session.cpp:202-204` builds `menu_rect` from `DebugMenu::scale(camera.viewport)` at density 1; it should take `menu_.panel_rect(viewport, rows)`, public since this pull request. Evo's HUD and the Lab guide use `DebugMenu::scale(viewport)` as their own UI scale and stay at density 1.
- Review: [reviewer](https://claude.ai/code/session_01PNJvEokgg9n6zoujHN4FEK).

### For the next worker

- Xvfb resets its root-window properties when the last client disconnects: pass `-noreset` to `xvfb-run -s` to keep an `Xft.dpi` set between runs. No `xrdb` in the container; `XChangeProperty` from Python ctypes on `RESOURCE_MANAGER` does it.
- `panel_rect` of `DebugMenu` is private; tests measure the panel through `screen_point`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm1t9eDDiT57YK2SLZ) · [tester](https://claude.ai/code/session_01PNJvEnA7WsrEtmvsWMS9Kt) · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 54.4k tokens written (≈ 84 pages) · 21.4M read · $6.67 at 2026-12 prices, 05:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm1t9eDDiT57YK2SLZ","role":"worker","written":54361,"read":21395113,"usd":6.669,"model":"opus","at":"2026-12-20T05:06:11Z"} -->

https://claude.ai/code/session_01PNJvEm1t9eDDiT57YK2SLZ

---
_Generated by [Claude Code](https://claude.ai/code)_
