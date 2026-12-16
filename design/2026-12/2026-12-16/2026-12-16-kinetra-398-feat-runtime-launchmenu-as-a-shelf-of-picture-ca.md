# feat(runtime): LaunchMenu as a shelf of picture cards

*Pull request [SMB-M87/Kinetra#398](https://github.com/SMB-M87/Kinetra/pull/398), merged 2026-12-16 from `feat/lab-937-launch-menu-cards`.*

## Problem

The launcher was a narrow list of rows with a preview panel beside it, a footer of EXIT, LAUNCHER/BACK, PREVIOUS and NEXT, and LEARN, PLAY and BUILD sections on every lab's page. Layout B (the user's choice on 2026-12-16) makes every page a shelf of large picture cards, with an overlay growing over the card under the pointer or the focus.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A controller's input | Six new keys, `Key::pad_a`, `pad_b`, `pad_up`, `pad_down`, `pad_left`, `pad_right`; `Window::poll()` opens every connected controller; its left stick past half way holds the directions; `default_ui_bindings()` binds A to confirm, B to back, the directions to up/down/left/right; `Runtime::poll` now closes on Escape alone, so B goes back and never quits; an unplugged controller lets go of what it held | Kinetra had no gamepad at all. As keys, a controller needs no new `Input` field, `SyntheticInput` presses it with `tap(Key::pad_a)`, and every menu and list that reads the UI actions answers it too (`actions.h` foresaw "a later device only adds bindings") |
| Grid | The most columns of {4, 2, 1} (3 for three cards) whose cards stay ≥ 100 panel pixels wide | One row of four in a landscape window, two by two in a portrait one: the two-dimensional focus has a second dimension where the window is tall |
| Focus | Left/right step through the list, crossing page edges and wrapping; up/down move one grid row within a page | The brief's "focus crosses the page edge" |
| Overlay | Shows over the card under the mouse (kept while the mouse is on the overlay), over the focused card after a key move, and after a first tap; a click or tap on the overlay starts the card; a mouse click on a card without overlay starts it | Touch has no hover: first tap shows, second starts |
| Top bar | `< LAUNCHER` left on a lab's page (or every page for `LauncherButton::every_page`), the heading in its place on the launcher's list; the page's name in the middle (the application's name on its configuration page, which used to read SELECT CONFIGURATION); `× EXIT` right | Layout B's mockups. LAUNCHER goes to the application list from every depth; M still goes up one page. BACK is gone |
| Sizes and colors | The menu lays out and draws in the sizes of `ui::default_theme()` and the colors of the Runtime's theme | `update()` picks without a Runtime, so drawing and picking must share one set of metrics; the colors keep `run_launcher`'s theme test |
| Error panel | At the bottom with no `keep_clear` | The buttons moved to the top bar; a short error no longer covers EXIT |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every page is cards with a name and a picture, no LEARN, PLAY or BUILD | `launcher_tests`: every page of a paged lab | Unit |
| Hover and focus show the overlay; a click on it starts | `launcher_tests`: hover and focus | Unit |
| Arrows and the controller move the focus in two dimensions; Enter, Space and A start | `launcher_tests`: 2 × 2 grid in a 600 × 900 window; and the every-key loop | Unit |
| Touch: first tap shows, second starts, a tap beside hides | `launcher_tests` | Unit |
| More cards than fit: `<` and `>`, wrapping, focus crossing the page edge, at three window sizes | `launcher_tests` | Unit |
| Cards draw their stills, the overlay covers its neighbour, accent on the name, top-bar buttons | `runtime_tests` (graphics) | Graphics |
| A controller's A, B, pad and stick reach `Input` through SDL events | `runtime_tests` (graphics) | Graphics |

## What and why

Part of SMB-M87/Kinetra-Lab#937 (step 2 of the plan in SMB-M87/Kinetra-Lab#950): `LaunchMenu` as layout B's shelf of picture cards, built on step 1's `ui/cards.h` (#397).

**API changes Lab must follow (step 3):**

- `LaunchSection`, `LaunchSectionKind`, `section_name()` and `LaunchChoice::sections` are gone: a lab's configuration page is its `entries` (or its configurations) as cards.
- `FooterButton` has only `launcher` and `exit`. `LaunchMenu::footer_x()` is gone; `LaunchMenu::shows(FooterButton)` says whether LAUNCHER shows.
- `MenuLayout(viewport, cards)`: `row_center`, `contains`, `visible_rows`, `preview_origin`, `footer_center`, `footer_contains`, `footer_bounds` and `footer_half_width` are gone. New: `card(slot)`, `slot_at(point)`, `columns`, `rows`, `pages`, `top_bar`, `launcher_button`, `exit_button`, `previous_page`, `next_page`, `dot(page)`; `page_size` is 4. The tour clicks `layout.card(slot).center()`, `layout.next_page.center()`, `layout.launcher_button.center()`.
- New on `LaunchMenu`: `overlay_card()`, `overlay(viewport)` (the `ui::CardOverlayLayout`, its `start` button included), `page()`, `row_preview(row)`. `row_text(row)` returns the description on the application list. `page_title()` is the application's name on its configuration page (was SELECT CONFIGURATION).
- Up/Down no longer step through the list: Left/Right do (across pages); Up/Down move a grid row. A script that pressed Down to reach the next card presses Right.
- The LAUNCHER button returns to the application list from any depth (BACK is gone); M still goes up one page.
- `Runtime::poll(close_on_escape)` closes on `Key::escape` alone, no longer on `UiAction::back` (which B now also starts).
- `Key` gains `pad_a`, `pad_b`, `pad_up`, `pad_down`, `pad_left`, `pad_right` before `count`: a table indexed by `Key` grows by six.
- `LauncherButton::every_page` is unchanged (i4sim's blueprint catalog).

## Release video

- **Title card** The launcher as a shelf of cards
- **Plain narration** Every lab is a large card with a picture and a short line; point at one, or move to it with the arrows or a controller, and it grows to tell more, with a START button. More labs than fit turn the page.
- **Programmer narration** `LaunchMenu` draws each page with `ui::picture_card()` and one `ui::card_overlay()`; `MenuLayout` gives the rectangles both the drawing and the picking use, so tests and the tour click by geometry. A controller is six more `Key`s bound to the UI actions.

Film the launcher at 1280 × 720 with the mouse over two cards, then the arrows across a page edge, then a portrait window showing two by two.

## Verification

- `cmake --build --preset dev` (all targets) and `ctest --preset dev-fast`: 100% passed, 1266 tests.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and the whole binary headless: all passed (23723 assertions), the new card, top-bar and controller cases included.
- clang-format 23 `--dry-run --Werror` on the changed `*.h`/`*.cpp`: clean. Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `launcher.cpp`, `window.cpp`, `launcher_tests.cpp`, `runtime_tests.cpp`, `action_tests.cpp`: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main` (0 places), `python3 -B -m unittest discover -s tools/tests`: pass.
- CI's `lab` job fails until the Lab pull request of step 3 is open (expected, see the plan); re-run it then.

## Review notes

The controller support is outside the step's file list (`view/input.h`, `view/actions.h`, `detail/window.h`, `window.cpp`, `action_tests.cpp`): the brief asks for the gamepad's stick, pad and A, and Kinetra had no controller input. A real controller was not available here; the SDL path is covered by pushing controller events in the graphics suite.

### For the next worker

- Lab's tour and menu tests: take every place from `menu.layout(viewport)` (`card(slot)`, `next_page`, `launcher_button`, `exit_button`) and `menu.overlay(viewport)->start`; Right, not Down, moves to the next card.
- The overlay's picture slot holds the still; step 5 draws the scenario into `menu.overlay(viewport)->picture` after `card_overlay()`, with a null picture.
- Sections are gone: Demo and the other labs give their configuration page as `entries` (folders where they need pages).

Sessions: [worker](https://claude.ai/code/session_01PNJvEkt3Mxn3Wiu6o8N99o) · [manager](https://claude.ai/code/session_01PNJvEoLcpoB7GBTfSTuxKg)

Effort: 92.4k tokens written (≈ 142 pages) · 27.6M read · $9.30 at 2026-12 prices, 16:00 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkt3Mxn3Wiu6o8N99o","role":"worker","written":92421,"read":27647497,"usd":9.3009638,"at":"2026-12-16T16:00:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
