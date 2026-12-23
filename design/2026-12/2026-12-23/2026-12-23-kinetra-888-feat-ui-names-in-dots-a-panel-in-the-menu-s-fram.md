# feat(ui): names in dots, a panel in the menu's frame and a pixel canvas

*Pull request [SMB-M87/Kinetra#888](https://github.com/SMB-M87/Kinetra/pull/888), merged 2026-12-23 from `feat/492-start-screen`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a name is cut | At the letter, not at the word | `WAREHOUSE NORTH WITH...` keeps more of a name than a cut at a word, so two names that differ late are told apart more often. The summary still wraps by word |
| The focused card, which draws the name larger | Cut in the same way, in a commit of its own | Not in the plan's text, but the same 30-character name ran out of the grown card and over the next two cards |
| Where the panel is drawn | After the cards, the overlay and the page arrows, before the error | An error must stay readable, whatever an application draws |
| Where pixels are drawn | A new `PixelCanvas` in `view/`, not a change to `RgbaImage` | An `RgbaImage` never changes after it is made, and the renderer keeps its texture by that. `view/` has `Color` and `ui::Rect` and needs no window |
| Rounding | Edges through `ui::snapped`; a circle's center and radius to the nearest half pixel, then whole numbers in `double`, exact up to millions of pixels | One rounding rule for the interface and for pictures, and the same picture on every compiler. A circle far larger than the canvas still ends at its own edge |
| Alpha | A shape replaces the pixels under it, alpha included | It is what Lab's `Canvas` does; blending has no user yet |

## What and why

i4sim's start screen lets a player name floors, open a panel over them and see a small picture of each. The review of SMB-M87/Kinetra-Lab#1548 found three things in it that belong in the engine. This is step 2d of the plan in SMB-M87/Kinetra-Lab#1472.

- **A long name stays in its card.** `ui::picture_card` ends a name that does not fit with `...`, so the launcher's cards and rows do too. A name that fits is drawn as before. `ui::clipped_name` does it, without a window. The cards measure in the font that is drawn, so a name, a summary and a hint also stay inside when the text falls back to the bitmap font.
- **An application can draw its own panel in the menu's frame.** `LaunchMenu::draw` takes an optional last function. What it draws is in the frame kept for a GIF. `Runtime::draw_over` is unchanged, so the launcher's F9 note shows at the same time.
- **Pictures can be drawn without a window.** `PixelCanvas` fills rectangles and circles and draws outlines, cut off at its edges. Its `pixels()` make an `RgbaImage`.

Part of SMB-M87/Kinetra-Lab#492

## Verification

Risk level: Full (the verify skill's table: `include/kinetra/**`, `CMakeLists.txt` and `src/runtime/**`; `tools/verify/impact.md`, row `runtime`)

On 13d4cd30:

| Check | Result |
| --- | --- |
| `ctest --preset dev` with the suites of the `view` and `runtime` rows of the impact table, slow ones included | 1392 of 1392 passed |
| `ctest --preset graphics -R '^kinetra_(engine\|scene)_graphics:'` (offscreen SDL, software Mesa) | 401 of 401 passed |
| The four tests of the two findings, on the code before the fixes | All four fail |
| 600,000 random circles, before and after the fix (a throwaway program, not committed) | The same, byte for byte |
| Clang `-fsyntax-only` with the warnings as errors, on each changed `.cpp`; no warnings with GCC | Clean |
| `clang-format --dry-run --Werror`, `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --base origin/main` | Passed |
| `python3 -B -m unittest discover -s tools/tests` | Passed in a clone whose remote is written `Kinetra` (799 tests, 1 skipped). In the worktree 8 fail, all in `test_check_docs.py`, because its remote is written `kinetra` |

**`PixelCanvas` against Lab's `Canvas`**, measured on 505d59f0: 4000 random shapes, drawn by both and compared byte for byte (a throwaway program, not committed). With boxes in whole pixels a picture can differ in two places:

- A color channel can be one step of 255 higher, because Kinetra rounds to the nearest byte and Lab cuts off. A gray of 0.7 becomes 179, not 178.
- A circle in a box that is not square can differ in at most 2 pixels, because Lab cuts the circle off at the box. In a square box it is the same.

If Lab passes boxes that are not in whole pixels, an edge can also move by one pixel: Kinetra rounds to the nearest pixel, Lab's `int(...)` cuts off.

Not run: the suites of other rows, the other presets, macOS, Windows and Lab's build with this commit; CI runs those it has.

## Review notes

### For the next worker

In Lab, after the pointer moves:

- **Names:** nothing to call. The graphics test with a 30-character name at both sizes can look for ink to the right of the name's row, as `the menu's cards, rows and grown card end a long name in dots inside the card` does. Use a name of thick letters without spaces: with `WAREHOUSE NORTH WITH TWO AISLE` a space fell just at the edge, and the test passed on the broken code.
- **Still open:** a name cut in the grown card is shown in full nowhere in the menu. If that matters, i4sim's own panel can show it.
- **Bitmap font:** the text of the grown card is still wrapped by the normal font, so in the bitmap font its lines can run out of the card (older than this change). That, the page title in the top bar and a canvas size that wraps are #893.
- **Panel:** in `BlueprintScreen::draw`, `menu_->draw(runtime, message, {}, [&](Runtime &open) { panel_->draw(open); })`, only when `panel_` is set, and without `draw_over`. The frame is open, so the panel calls no `begin` or `end`. An error is drawn over the panel, so the test on `message.empty()` is no longer needed for that.
- **Pictures:** `kinetra::PixelCanvas canvas(384, 216, picture_background)`, then `rectangle(area, color)`, `outline(area, width, color)` and `circle(area.center(), area.size.x / 2, color)`, with `kinetra::ui::Rect` in pixels. `std::make_shared<const RgbaImage>(canvas.width(), canvas.height(), canvas.pixels())` makes the picture.
- **Thin things:** a rectangle smaller than half a pixel can draw nothing. Where Lab wants at least one pixel, give it a size of at least 1. A circle smaller than a pixel can draw nothing too, depending on its place: `circle({4, 3}, 0.6f, ...)` draws no pixel, `circle({4.5f, 3.5f}, 0.6f, ...)` draws one, because only pixels whose centers it holds are filled. Lab's stations are circles, so keep their radius at 1 or more.
- **The hatch of a wall** stays in Lab: a `rectangle` of 1 × 1 per hatched pixel.

Sessions: [manager 3](https://claude.ai/code/session_01PNJvEnJ5jzMGd6ryT461uY), step 2d by its subagent · [manager 4](https://claude.ai/code/session_01PNJvEmTdh2VaYTovN2cK6x), the fixes after the tester by its subagent · [tester](https://claude.ai/code/session_01PNJvEm1HBZt2PZ7TjAzGp3) · [reviewer](https://claude.ai/code/session_01PNJvEknkrq8m8w5t4UerWn) · [orchestrator](https://claude.ai/code/session_01PNJvEpKozMJM8YXmDcHTnV)

Effort: 137.5k tokens written (≈ 212 pages) · 27.8M read · $17.53 at 2026-12 prices, 09:11 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmTdh2VaYTovN2cK6x","role":"manager","written":137519,"read":27816742,"usd":17.5336,"model":"opus","at":"2026-12-23T09:11:21Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
