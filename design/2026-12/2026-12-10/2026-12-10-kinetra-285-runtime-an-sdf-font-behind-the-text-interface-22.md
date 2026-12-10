# runtime: an SDF font behind the text interface (#220 step 1)

*Pull request [SMB-M87/Kinetra#285](https://github.com/SMB-M87/Kinetra/pull/285), merged 2026-12-10 from `runtime/220-sdf-font`.*

## Problem

All text in Kinetra was the built-in 5x7 bitmap font (`include/kinetra/runtime/bitmap_text.h`): A–Z, digits and some punctuation, lowercase drawn as uppercase, no accents, monospaced at 6 font pixels per character, every lit font pixel one `Renderer::box`, and blocky above scale 2. #220 wants a real font first in M1, so the theme and kit work (SMB-M87/Kinetra-Lab#701) is styled on real screenshots.

Decided with the user on 2026-12-09 (#220): a signed-distance-field (SDF) atlas baked offline from an OFL font by our own tool, drawn by our own shader, behind the existing text interface, with lowercase and accents, sharp at any size, outline and shadow as cheap extras, and the 5x7 font kept as fallback.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Font | **Nunito SemiBold** (OFL 1.1), the static TrueType instance Google Fonts serves; one weight. Decided with the user on 2026-12-10, from [mockups of four faces](https://claude.ai/artifact/4chXWmHRoxt7hyxi51ui1z) | Rounded and warm for the cartoony direction, still legible in 12 px rows. SemiBold because the user chose from mockups whose rows were weight 600, and light text on dark panels stays solid at small sizes |
| Bake tool | `tools/make_font.py`, Python standard library only, `--check` in CI next to the icon's. Decided with the user on 2026-12-10 | Own code, no build and no network, the pattern of `make_icon.py`. It bakes in about one second |
| Reading the font | Our own TrueType reader in the tool: `head`, `hhea`, `maxp`, `OS/2`, `cmap` 4/12, `hmtx`, `loca`, `glyf` (simple and composite glyphs), GPOS pair kerning (lookup type 2, formats 1 and 2, through extension lookups). Refuses variable and CFF fonts with a message | Nothing vendored. Composite glyphs give the accents; GPOS because none of the four candidates has a `kern` table |
| Technique | Single-channel SDF, 32 atlas pixels per em, spread 4 pixels, exact distances to the flattened outline, signed by the non-zero winding rule. Decided with the user on 2026-12-10 | Sharp up to about 80 px text (the screenshot below shows scale 8 sharp); IEEE-only arithmetic, so every machine bakes the same bytes |
| Character set | ASCII, Latin-1 and `– — ‘ ’ “ ” … €`, 203 glyphs. Decided with the user on 2026-12-10 | Dutch, German, French and Spanish; cards are English only |
| Kerning | GPOS pairs of at least 20 font units (2 % of an em): 2,602 of the font's 6,554. Decided with the user on 2026-12-10 (GPOS kerning); the threshold is mine | Smaller pairs are under a pixel even in a 32 px title, and the threshold keeps the `constexpr` table, which every user of `bitmap_text.h` compiles, at 72 KB |
| Atlas format and place | Two generated files: `include/kinetra/runtime/detail/font_metrics.inc` (line metrics, glyph records, kerning, `constexpr`) and `src/runtime/font_atlas.inc` (512 x 332 R8 pixels, 505 KB of source, compiled once into `kinetra_runtime`) | `text_width()` stays `constexpr` (the settings panel `static_assert`s a label on it), and the pixels stay out of every header that includes the text interface. Compiled in: no file to ship, works in the planned web build |
| Shader | A glyph program in `BatchRenderer`: `smoothstep` over `fwidth` of the stored distance; the outline is a second threshold; GLSL kept to what GLSL ES 3.00 shares | Our own shader; one drawable pixel of edge at any scale; WebGL 2 later needs only another version line |
| Draw order | Shapes and glyphs are two batches; adding to one flushes the other, and an image flushes both before binding its texture | The renderer's rule that everything draws in call order; glyphs bind the atlas to the unit the image samples |
| Public API | No call site changes. `draw_text(runtime, text, origin, scale, color)` and `text_width(text)` keep signatures and units: `scale` is screen pixels per font pixel, and a capital is 7 font pixels tall as before. Added: UTF-8 text, `TextEffects` (outline, shadow) as an optional last argument, `font.h` (metrics, `fitting_prefix`), `Renderer::text_available()` and `Renderer::glyphs()` with `GlyphQuad` and `GlyphOutline` | The 37 call sites in Kinetra and Lab's calls compile unchanged |
| 5x7 font | Every overlay draws in the SDF font; the 5x7 font stays as `draw_bitmap_text` / `bitmap_text_width` with `glyph()` and `draw_glyph`, the fallback when the shader does not compile, and a pixel style. Decided with the user on 2026-12-10 | The UI reads as one product, and the debug menu gains lowercase too |
| Width-based layout | `hud::columns` became `hud::line_width`; `hud::wrap` and `hud::error_lines` take a width in font pixels and never split a UTF-8 character; the inspector, error panel, launcher description and debug labels measure with `text_width`. No Lab code uses `hud::wrap`, `error_lines` or `columns` (code search) | A proportional font cannot wrap by count |
| Leave label limit | The settings panel's leave label is limited to 68 font pixels (`text_width`), not 11 characters | Proportional capitals are wider than 6 pixels; every Lab label fits (BLUEPRINTS 60.3, SCENARIOS 56.7, DIFFICULTY 54.1, HABITATS 48.2) |
| A character the font lacks | Drawn as `?`; invalid UTF-8 is one `?` per bad byte | None of the candidates has U+FFFD |
| Captured media | All five GIFs in `docs/media/` show text and are stale now; refreshed once at the end of this step, decided with the user on 2026-12-10. They come from Lab's capture tool, so the refresh follows the Lab step | The media rule: refreshed on request, from Lab |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The reader parses the font: units per em, proportional and tabular advances, a composite `é` whose accent sits above the `e`, GPOS kerning of `AV`, and of `Yo` and `YA` from a class subtable after a pair set (found in review), other files refused | `tools/tests/test_make_font.py` | tools |
| The field is signed right and exact: a square's middle saturated inside, far corner outside, half a pixel either side of an edge exact; curves become short lines through the curve | same | tools |
| Packing: no glyph overlaps another or leaves the atlas; `o` has an empty counter and a solid ring; space has an advance and no field; small kerning pairs dropped | same | tools |
| The committed files match the font and the script | same, and `make_font.py --check` in CI's `linux` job | tools |
| `text_width` proportional, tabular figures, kerned, `constexpr`; a capital's advance near the cap height | `presentation_tests.cpp` | Targeted |
| UTF-8: `é` one glyph, € present, a character outside the font gives `?`, five kinds of invalid sequence move one byte and count as `?` | same | Targeted |
| `fitting_prefix` and `hud::wrap` by width: words whole, runs of spaces dropped, a too-wide character still on its own line, no split inside `é`, every line within the width and the words kept in order; `error_lines` cut mark | same | Targeted |
| The leave label limit by width; the inspector adds whole lines for a long value | `settings_view_tests.cpp` | Targeted |
| **Pixel test:** "Hé" at scale 4 read back: two stems on a row through the H, a solid white stem, black between, the acute lit over the `e`, nothing past `text_width` | `runtime_tests.cpp`, `kinetra_engine_graphics` (Mesa in CI) | Full |
| Sharp at any size: at scales 1.5, 3, 6 and 12 at most six soft pixels across the four stem edges of H | same | Full |
| Outline and shadow: none by default, a red outline round the stems with the white fill inside, a green shadow down-right and none to the left; a box drawn after text covers it; an invalid outline width throws | same | Full |
| The existing graphics cases of launcher captions, footer labels, error panel, HUD error, debug labels, inspector, frame-time graph and settings labels | same, rewritten to look for ink in the area a glyph covers instead of at one 5x7 pixel | Full |

## What and why

Part of #220 (step 1: the SDF font). Kinetra's text now draws with Nunito, baked by our own tool into a distance-field atlas and drawn by our own shader: lowercase and accents, sharp at any size, optional outline and shadow, behind the existing `draw_text` / `text_width` interface. The 5x7 font stays as the fallback and as a pixel style.

## Release video

- **Title card** *A real font.* The same launcher and settings panel before and after.
- **Plain narration** The menus used a tiny blocky font with only capital letters. Now text has lowercase and accents, stays sharp when it grows, and can have an outline or a shadow to stay readable over a busy scene.
- **Programmer narration** The font is a signed distance field, baked from Nunito by our own Python tool, which reads the TrueType file itself; a small fragment shader turns the distance into a sharp edge at any scale, and the outline is a second threshold. The 5x7 font stays as the fallback.
- **Shots** (1) Demo's Doorway with the settings panel open, seed 42, old build then new build, same frame: the difference in one cut. (2) One line of text grown from scale 1 to 8: the edge stays one pixel wide. (3) The error line over the busy Terrain scene (seed 42) with and without the outline: why the outline matters.

## Verification

- `python3 -B -m unittest discover -s tools/tests`: OK (includes the 15 new font-tool cases and the impact table). `python3 -B tools/make_font.py --check`, `python3 tools/make_icon.py --check`, `python3 tools/check_test_input.py`: OK.
- `cmake --build --preset dev` and `--preset graphics`: no warnings. `ctest --preset dev -R '^kinetra_(launcher|presentation|settings_view|behavior|label_stack|layer_set|synthetic_input):' -LE 'soak|slow'`: 317 of 317 passed. `ctest --preset graphics -R '^kinetra_engine_graphics:'` (offscreen SDL, Mesa software): 33 of 33 passed, 3 of them new.
- clang-format 23.1.5 `--dry-run --Werror` on every changed `.h` and `.cpp`; `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on every changed `.cpp`: clean.
- `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`: clean.
- Looked at frames from a throwaway program (outside the repository) at 960 x 540: the sample line at scales 1 to 8, outline and shadow, the bitmap fallback, the HUD line, the launcher and the settings panel. Text is sharp at every scale, accents included, and the panels' labels sit centred in their buttons.
- Not run: the full CI gate (Windows, sanitizers, clang-tidy), which the pull request runs; Lab's build on the new pointer.

## Review notes

- **Look at** `include/kinetra/runtime/font.h` (UTF-8, glyph lookup, kerning, `text_width`, `fitting_prefix`), `bitmap_text.h` (`draw_text` builds the quads, shadow first, then the text), and `batch_renderer.cpp` (the glyph shader and the switch between the two batches).
- **The 5x7 fallback** is laid out with the SDF font's widths (`text_width`), so fallback text can run wider than its box; accepted, since it only has to stay readable (said in `draw_text`'s comment).
- **Different from the plan:** one weight instead of a regular and a bold; GPOS pair kerning instead of `kern` (as the user accepted); `?` instead of a U+FFFD glyph; the leave label limit by width; the inspector now word-wraps its values (it cut them by character count before); the 5x7 fallback has no test that forces it (no hook in `BatchRenderer`; noted as an open point in the runtime README).
- **Lab after this merges (a Lab worker):** `labs/demo/src/presentation/renderer.cpp` and Lab's `launcher/tests/runtime_tests.cpp` measure with `size() * 6`; the capture tool's tour canvas draws on the CPU with `glyph()` and `text_width()`, and `text_width` now measures the UI font, so the canvas moves to `bitmap_text_width()` (or later to a CPU sampler of the atlas). Lab's graphics tests that probe single 5x7 pixels need the same rework as Kinetra's (`inked()` over an area). Then the five GIFs here and Lab's captures are rendered again.
- **For the next worker:** the raw Google Fonts files are variable fonts whose default instance is ExtraLight (Nunito) or Light (Fredoka); the reader refuses variable fonts, and the static instance comes from `fonts.googleapis.com/css2?family=Nunito:wght@600` with a non-browser user agent. GitHub's API to `googlefonts/*` and to Kinetra-Lab's contents is refused from a Kinetra session, but `raw.githubusercontent.com` reads public files, and code search covers Lab. Kinetra's graphics tests that read single pixels of text are gone; use `inked(runtime, box, color)` and `text_box(origin, text, scale)` in `runtime_tests.cpp`. A screenshot program linked against `build-graphics/*.a` with `SDL_VIDEODRIVER=offscreen LIBGL_ALWAYS_SOFTWARE=1` is the quickest look at a change.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGP7U7P4r5XkD1peUk) · [orchestrator](https://claude.ai/code/session_01X7aQDEUfXsN9LhGmkBKrku) · [orchestrator after the handover](https://claude.ai/code/session_01X7aQDEZaiLd3oscaKVkshn) · [reviewer](https://claude.ai/code/session_01X7aQDCPtVUpqSjvTk1pArd)

Effort: 27.5k tokens written (≈ 42 pages) · 4.4M read · $2.88 at 2026-12 prices, 05:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGP7U7P4r5XkD1peUk","role":"worker","written":27500,"read":4448491,"usd":2.88405773,"at":"2026-12-10T05:01:19Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
