# feat(launcher): the overlay plays the highlighted card's preview

*Pull request [SMB-M87/Kinetra#408](https://github.com/SMB-M87/Kinetra/pull/408), merged 2026-12-18 from `feat/lab-937-overlay-plays`.*

## What and why

Part of SMB-M87/Kinetra-Lab#937 (step 5, Kinetra part): the launcher's card overlay plays the highlighted configuration instead of only showing its still, and the page arrows win over an overlay that covers them (found in SMB-M87/Kinetra-Lab#958).

- **`Runtime::draw_into(rect, camera, draw)`** (engine.h): draws someone else's whole frame (a `Session::render()` with its own `begin()`/`end()`) into a rectangle of the current frame. Inside it `begin()` flushes, sets the GL viewport and scissor to the rectangle and clears only that; `end()` flushes without presenting, reading back or timing. The renderer change stayed small: two `BatchRenderer` calls (`begin_inset`, `end_inset`).
- **`SessionHost::preview(card, elapsed, camera)`**: called each menu frame with `LaunchMenu::overlay_selection()`. A new card releases the old preview and creates one through `ApplicationRegistration::preview` (new, optional), or `create` without one, on a camera with the largest 16:9 viewport in the window; the next frames advance it (zero time first, no input, requests ignored). `preview_ready()`, `draw_preview(runtime, picture)`, `preview_session()`, `preview_selection()`, `release_preview()`. `start()` releases the preview first.
- **Opt-out:** a `preview` factory that returns null keeps the still for that configuration (Lab's Evo worlds).
- **`LaunchMenu::draw(runtime, error, picture)`**: a set `picture` callback draws the overlay's picture slot (the overlay gets a null still); `run_launcher` passes `SessionHost::draw_preview` once the preview is ready, so the still shows until the first frame.
- **Page arrows:** `update()` tests `<` and `>` before the overlay, and `draw()` draws them after it.

### The API Lab uses

```cpp
ApplicationRegistration registration{choice, create, theme};
registration.preview = [](Camera2D &camera, std::size_t configuration) -> std::unique_ptr<Session> {
    if (/* Evo world whose schools take seconds */) return nullptr; // keeps the still
    return make_session(camera, configuration, /* no tour, hints or sound */);
};
```

Without `preview`, `run_launcher` previews through `create`. **Lab's build does not break** (all additions; `draw()`'s new parameter has a default), but **its behaviour changes until Lab's part lands**: hovering a card in Lab's launcher creates that configuration's session through `create` (with tour, hints and sound, and Evo's slow worlds). Lab's pointer pull request should set `preview` in the same change.

## Verification

- `dev`: `kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests` built; `ctest --preset dev-fast` on the runtime row: 231/231 passed.
- `graphics`: `kinetra_engine_runtime_tests`, `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 51/51 passed (headless).
- clang-format 23 on the changed files; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on each changed `.cpp`.
- `check_docs.py`, `check_copies.py --base origin/main`, `unittest discover -s tools/tests`: green.

New tests: `launcher_tests.cpp` — a page arrow takes the click under the neighbouring card's overlay (960 x 540, hover and keys; replaces the case that asserted the opposite); the overlay's selection per card kind; the preview advances without input while highlighted, uses its own factory, and is released when the focus leaves; an opted-out configuration keeps its still and is not asked again; `start()` releases the preview. `runtime_tests.cpp` — `draw_into` clears and clips only its rectangle and restores the frame; the overlay shows the still before the preview's first frame and the preview inside the picture slot after.

## Review notes

- `run_launcher`'s wiring (preview each menu frame, `draw_preview` once ready) is not covered by a test with input: `run_launcher` takes no scripted input. The pieces are.
- The arrows also light under the pointer when the overlay covers them (`arrow_lit`).

### For the next worker

- A `Session::render()` does its own `begin()`/`end()`, so drawing it inside the menu's frame needed `Runtime::draw_into()`, not a camera trick.
- After `show_configurations()`, the next `update()` takes the pointer as resting: a test must spend one frame before hovering.
- Lab: set `ApplicationRegistration::preview` for every registration; return null for Evo's worlds.

Sessions: [worker](https://claude.ai/code/session_01PNJvEokF8Ljx855LHdqYcr) · [tester](https://claude.ai/code/session_01PNJvEmDNT3nDcXjpQ37iDF) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 62.2k tokens written (≈ 96 pages) · 25.7M read · $7.91 at 2026-12 prices, 23:59 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEokF8Ljx855LHdqYcr","role":"worker","written":62170,"read":25679943,"usd":7.90508008,"at":"2026-12-17T23:59:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
