# ui: a UI kit with explain mode, tour, hints and legend (plan, Lab#701)

*Pull request [SMB-M87/Kinetra#290](https://github.com/SMB-M87/Kinetra/pull/290), merged 2026-12-10 from `docs/701-ui-kit-plan`.*

> **Plan.** No code. The one commit names the missing UI kit as an open point in the runtime README. Each step below is its own pull request; K1 starts after SMB-M87/Kinetra#285 has merged.

## Problem

SMB-M87/Kinetra-Lab#701 (M1 of v0.3.0) wants a beginner to learn what things do inside the app: a UI kit in Kinetra (own code, one calm style, the same on Windows, Linux and the web), explain cards from one source in the docs, Learn/Play/Build in the launcher and Demo, explain mode, a legend, a tour and hints. Decided with the user on 2026-12-09: the kit owns **one** explain mode, **one** tour, **one** hint system and **one** legend; the labs (#500, #499, #643, #629, #636) only supply content.

### What exists today

| Piece | Today (`path`) | What the kit does with it |
| --- | --- | --- |
| Look | Color constants and four draw helpers in `include/kinetra/runtime/overlay_style.h` (`panel_color`, `draw_panel`, `draw_text_button`, …); no theme, square corners, no shadow | Become the neutral default `ui::Theme` and the kit's frame drawing |
| Panels | `DebugMenu` (`debug_menu.h`, 318 lines), `SettingsOverlay` (`settings_view.h/.cpp`), the inspector (`inspector_view.cpp`, `inspector_layout.h`), `draw_help` (`help_view.h`), `LaunchMenu` (`launcher.h/.cpp`, 534 lines). Each lays out its own rows; text columns are spaced by the 5x7 font's fixed width | Rebuilt on the kit's widgets, so all of them share the theme, layout by width and the explain registry |
| Text | 5x7 bitmap font; SMB-M87/Kinetra#285 (building) puts a Nunito SDF atlas behind the same `draw_text`/`text_width` and adds a width-based `hud::wrap` | The kit measures and wraps only through that interface: it is font-neutral |
| Drawing | `Renderer`: `circle`, `box`, `polygon` (convex), `line`, `image`; `Color` has alpha; per-vertex colors exist only privately | Rounded panels are convex polygons; a soft shadow needs one new gradient call |
| Picking | `DebugMenu::row_point` and `MenuLayout`: one layout for drawing and picking, tested window-free (`tests/settings_view_tests.cpp`, `tests/launcher_tests.cpp`) | The rule every widget keeps |
| Launcher | `LaunchChoice{name, description, configurations, preview}` and `LaunchEntry` pages; Lab registers DEMO (12 scenarios, Terrain among them), DOTIO, I4SIM, EVO (`launcher/src/applications.cpp` in Lab) | Gets Learn/Play/Build sections and a preview card per choice |
| What to learn from | The study's picks (Lab `labs/evo/docs/ui-study.md`, #731): named bars with units, a legend from swatches, a state word over an object, the explanation for the selected one, the inspector with a first line in words; and the rule "a row that draws nothing says why" | Become widgets or rules of the kit (table below) |

### Goals

1. A widget set in Kinetra: panel, button, slider, list, text field, card, legend; plus the study's named bar and object tag.
2. A theme that holds the whole look, so the user's style pick (three screenshots after the font) changes only theme values, never widget code.
3. One explain mode, one tour and one hint system in the kit, filled with content by the labs.
4. Explain cards from one source in the docs, embedded by a build step, and a test that everything on screen has a card.
5. Learn/Play/Build in the launcher, and Demo with its cards, tour and hints.

**Non-goals:** touch input (SMB-M87/Kinetra#219, M2), remembering a first start across runs (#475, M3), cards for i4sim, Dotio and Evo (#500, #643), the minimap (#631) and end screen (#476), screen transitions and other animation of #220, a light/dark switch in the settings.

## Decisions

Settled with the orchestrator on 2026-12-10; Q2 and Q6 were decided with the user on 2026-12-10. The answers are listed under [Answered questions](#answered-questions).

### Shape of the kit

```mermaid
flowchart TB
    subgraph View["include/kinetra/view/ui: headless, no window"]
        TH["Theme<br/>colors, metrics, text roles"]
        LY["layout: Rect, rows, columns by width"]
        CT["content: ExplainCard, TourStep, Hint"]
        RG["ExplainRegistry<br/>(rect or world shape → card id)"]
    end
    subgraph Runtime["include/kinetra/runtime/ui + src/runtime/ui"]
        FR["ui::Frame: input, theme, scale,<br/>hot and active widget"]
        W["widgets: panel, button, slider, list,<br/>text field, card, legend, bar, tag"]
        EX["explain mode, tour, hints,<br/>the ? button"]
    end
    LAB["Lab: cards in the docs → generated source,<br/>tour steps, hint lines"]
    FR --> W --> RG
    W --> TH
    EX --> RG
    EX --> W
    LAB --> CT
    CT --> EX
```

*Takeaway:* look, layout and content are headless data that tests read without a window; the runtime part draws and picks from the same layout, and every widget tells the explain registry what it is.

| Decision | Choice | Why |
| --- | --- | --- |
| Where it lives | Headless parts under `include/kinetra/view/ui/` (theme, layout, content types, explain registry); widgets and modes under `include/kinetra/runtime/ui/` and `src/runtime/ui/`, in the `Kinetra::Runtime` target. No new target | The existing split (`view/debug_menu.h` rows vs `runtime/debug_menu.h` panel); a target only where linking needs it ([boundaries](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries)) |
| Programming model | **Immediate mode over a per-frame `ui::Frame`**: `if (ui::button(frame, rect, "Run", card::run))`. The frame holds input, theme, scale, the hot and active widget id and the explain registry; widgets keep no state except where the caller owns it (list scroll, text field text, fold state) in small value structs (Q1: immediate mode) | Matches how overlays already work (layout identical for drawing and picking, each frame); a widget call is the natural place to register its card, which explain mode and the "everything has a card" test need. A retained tree would need its own diffing for that |
| Layout | Pure functions over `ui::Rect` in logical pixels: `rows(rect, heights)`, `columns(rect, widths)`, `split`, `inset`; column widths measured with `text_width()` of #285, never by character count. A widget's rect comes from layout, so tests click a widget by its rect, as `DebugMenu::row_point` does | Proportional text (study, *Text and the font*: the inspector's value column, SIM CONTROLS' two columns, HUD lines joined with spaces) |
| Theme | `ui::Theme` value: **colors by role** (surface, raised, border, text, dim text, accent, value, on, warning, danger, plus a categorical palette for legends), **metrics** (corner radius, border width, padding, row height, gap, shadow offset, blur and color), **text roles** (body, small, heading, title: size and color), a **font choice** (SDF or the 5x7 pixel font, both from #285) and an **icon set** (check, radio, fold arrow, close, `?`, as glyphs that the theme may replace). `ui::default_theme()` returns today's `overlay_style.h` values with radius 0 and no shadow, so moving a panel onto the kit changes no pixel by itself. An application passes its own theme (#220: Dotio's pixel look) | Goal 2. Today's constants are the neutral starting point, so no step waits on the style pick |
| **Where the style plugs in** | (1) the values of `ui::default_theme()`; (2) the theme's icon set; (3) the theme's font choice and text sizes; (4) the two drawing calls `ui::draw_frame` (rounded body, border, shadow) and `ui::draw_icon`, the only code that turns theme metrics into triangles. Widget code reads only roles and metrics. The pick is step **S** below | The orchestrator's rule: style-neutral until the user picks from three screenshots |
| Rounded corners and shadow | Rounded body: a convex `Renderer::polygon` with a few segments per corner. Shadow: one new public `Renderer::soft_rectangle(corner, size, radius, blur, color)` that draws a ring of triangles fading to alpha 0 through the existing private per-vertex-color triangle. Presentation only | The cartoony styles of #220 need both; no new shader, works on the web's GLSL ES subset |
| Explain cards | `ExplainCard{id, title, what, why, try_this, source}`: **one card block per concept in the docs**, a fenced block that the wiki shows as text, read by a stdlib-only `tools/make_cards.py` (like `make_icon.py`, with `--check`) into a generated source the application compiles in. English only. The block format and its rules go into [Writing to teach](https://github.com/SMB-M87/Kinetra/blob/main/docs/documentation.md#writing-to-teach) | #701's "one source of truth"; `--check` in CI catches a stale card. Compiled in, so the web build needs no files |
| The card block | <pre>```card id=demo.layer.velocity<br/>title: Velocity<br/>what: Where each agent goes, and how fast.<br/>why: The arrow's length is its share of MAX SPEED.<br/>try: Turn on FORCES and see which push wins.<br/>```</pre> `source` is the page and heading the block stands under, so a card links back to its docs. Ids are `<lab>.<kind>.<name>`. Card blocks live in the module README beside the text they explain (Q3) | Readable on GitHub and in the wiki as-is; one parser of a few dozen lines |
| Explain registry and the test | Each widget call registers `(rect, card id)`; an application registers world objects as `(world shape, card id)` with `ui::explain(frame, shape, id)`. Explain mode looks up what is under the pointer, top-most first. `ui::unexplained(registry, catalog)` lists every registered element whose card is missing, and every widget drawn with **no** card id at all; a Lab test runs each Demo scene a few frames headless-of-input and requires the list to be empty | Goal 4's "everything on screen has a card", checked where the drawing happens, not by a hand-kept list |
| Explain mode | One toggle, **only the `?` button** (decided with the user on 2026-12-10, Q2; no key): while on, the pointer shows a card beside the object it rests on, after a short hover, in the card widget; world input passes through unchanged so the simulation keeps running. Presentation only | #701: "point at something and a calm card says what it is, why, and what to try" |
| Tour | `TourStep{card id or target, text, on_enter}`: a sequence per lab; each step outlines its target, shows a card with *Next*, *Back* and *Skip*, and `on_enter` lets the lab switch layers or select an object. The `?` button starts it again. Shown once per run at the first start of a lab until #475 can remember it (M3) | #701: "a skippable tour per lab that the ? button brings back" |
| Hints | `Hint{id, keys_and_mouse, touch, done}`: a short line in a hint strip; it goes away when `done()` reports the action was done once, or when dismissed. The device words follow an `InputDevice` value that is always *keys and mouse* until #219; the `touch` field is required but unused until #219 (Q4) | #499 supplies the lines; the mechanism is the kit's |
| Legend | A foldable panel of rows `{swatch color, label, card id, state}` that stands alone or sits in a debug menu; a row whose layer draws nothing shows its reason (`nothing to draw: no agent has a route`). One color per concept across labs is a theme palette role, not a rule in each lab | Study pick 2 and its "a row that draws nothing says why" |
| Study additions | **Named bar** (label, value, unit inside the bar; study pick 1, #629's census panel) and **object tag** (a word over a world object in its color, legible at any zoom; pick 3, Dotio's state word, i4sim's name tags) are kit widgets too. The inspector's first line in words (pick 5) is a panel row style. Pick 4 (the explanation for the selected one) is world drawing per lab and stays world drawing in each lab (Q5) | The study's [What goes where](https://github.com/SMB-M87/Kinetra-Lab/blob/main/labs/evo/docs/ui-study.md#what-goes-where): mechanisms seen in two or more labs go to the kit |
| Learn / Play / Build | `LaunchChoice` gets `sections`: up to three named pages *Learn*, *Play*, *Build*, each a list of entries as today; an empty section is not shown. The configuration page shows the selected entry's preview card (picture and one sentence). Lab: Demo's scenes under Learn, Terrain under Play, no Build yet; other labs keep one page until their issues (#636 for Evo). **Build stays hidden until a lab has an editor** (decided with the user on 2026-12-10, Q6) | #701: "the same structure in every lab"; the launcher menu belongs to `Kinetra::Launcher` ([boundaries](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries)) |
| Existing overlays | Settings panel, debug menu, inspector and help panel are rebuilt on the kit in their own step, keeping their keys, rows and public functions (`row_point`, `MenuLayout`) so Lab's tests and the capture tool keep clicking by label | One look and one explain registry everywhere; separate from new behavior so the review compares like with like |
| Determinism | The kit is presentation only: nothing in the simulation reads it, and a tour's `on_enter` changes only view state (layers, selection, camera) | Runs stay deterministic |

### The steps

One pull request each, in Kinetra unless marked Lab. Sizes are estimates of the diff without generated files.

```mermaid
flowchart LR
    F["Kinetra#285<br/>SDF font"] --> K1
    K1["K1 theme and<br/>frame drawing"] --> K2["K2 panel, button,<br/>slider, list"]
    K2 --> K3["K3 text field, card,<br/>legend, bar, tag"]
    K3 --> S["S (Lab) three style<br/>screenshots → pick"]
    S --> SP["S' the picked theme<br/>as default"]
    K3 --> K4["K4 overlays<br/>onto the kit"]
    K3 --> K5["K5 cards: block format,<br/>make_cards.py"]
    K5 --> K6["K6 explain mode"]
    K6 --> K7["K7 tour, hints,<br/>? button"]
    K2 --> K8["K8 launcher:<br/>Learn/Play/Build"]
    K7 --> L1["L1 (Lab) launcher<br/>sections, Demo's place"]
    K8 --> L1
    L1 --> L2["L2 (Lab) Demo: cards,<br/>tour, hints, the test"]
    SP -.-> L2
```

*Takeaway:* the font is the only thing in front; the widgets are built on the neutral theme, the style pick (S) runs beside the rest and lands as theme values only, and the Lab steps come last.

| Step | Files | Tests | Depends on |
| --- | --- | --- | --- |
| **K1** Theme and frame drawing (~400 lines) | New `include/kinetra/view/ui/theme.h` (`Theme`, roles, `default_theme()`), `include/kinetra/view/ui/layout.h` (`Rect`, rows, columns, inset), `include/kinetra/runtime/ui/draw.h` + `src/runtime/ui/draw.cpp` (`draw_frame`, `draw_icon`, text by role); `Renderer::soft_rectangle` in `renderer.h/.cpp`; `overlay_style.h` constants read from `default_theme()` | New `tests/ui_layout_tests.cpp` (window-free: rows and columns, widths by `text_width`, rounding to whole pixels); `kinetra_engine_graphics` case: the default theme draws a panel pixel-identical to `overlay::draw_panel` today, a rounded frame stays inside its rect | #285 merged |
| **K2** Panel, button, slider, list (~600) | `include/kinetra/runtime/ui/frame.h` (`ui::Frame`, ids, hot/active), `widgets.h` + `src/runtime/ui/widgets.cpp`; the explain registry type in `include/kinetra/view/ui/explain.h` (registration only) | New `tests/ui_widgets_tests.cpp` with `SyntheticInput`: a click inside a button returns true once, outside never; slider drag clamps and steps; list keyboard and wheel scroll keep the selection visible; each widget registers its rect and card id | K1 |
| **K3** Text field, card, legend, named bar, object tag (~600) | `widgets.h/.cpp` continued; UTF-8 editing from `Input::text` (caret, Backspace by code point, Enter, Escape) | `ui_widgets_tests`: text field never splits a code point and caps its length; card wraps by width; legend folds and shows a "nothing to draw" reason; tag stays readable (minimum size) at any camera zoom | K2 |
| **S** (Lab) Three style screenshots (~200) | Capture scenes `style-*` in `tools/capture` drawing one gallery screen (panel, buttons, slider, list, card, legend, bar, tags over Demo) with three `Theme` values: two cartoony (warm and painted; bright and saturated) and one calmer contrast, per #220. Mockup rule: report "mockups ready" | Capture scenes render headless; no new test | K3 in Lab's pointer |
| **S'** The picked theme (~100) | Only `default_theme()` values, icons and text sizes | Graphics test of K1 updated to the new look; widget tests unchanged (they read roles) | S, the user's pick |
| **K4** Existing overlays onto the kit (~700, may split by overlay) | `settings_view.cpp`, `debug_menu.h`, `inspector_view.cpp`, `help_view.h`, `overlay_style.h` (kept as thin aliases or removed); each row gets a card id parameter, optional | Existing `settings_view`, `launcher`, `presentation` tests unchanged and green; Lab's `launcher/tests/menu_tests.cpp` and capture scenes click by label as before | K3 |
| **K5** Card block format and tool (~350) | `tools/make_cards.py` (stdlib, `--check`), `tools/tests/test_make_cards.py`, `include/kinetra/view/ui/explain.h` (`ExplainCard`, `CardCatalog`), "Card blocks" in `docs/documentation.md#writing-to-teach`, CI's tools job runs `--check` for Kinetra's own cards (none yet) | Python unittest: parses a block, rejects a missing field, a duplicate id, a field over its length; generated source byte-identical on a rerun; `--check` fails on a stale file | K2 (registry type); can run beside K3/K4 |
| **K6** Explain mode (~400) | `include/kinetra/runtime/ui/explain_mode.h` + `.cpp`; `ui::explain(frame, shape, id)` for world objects; `ui::unexplained(registry, catalog)` | `tests/ui_explain_tests.cpp`: the top-most element under the pointer wins; a world circle is hit after a camera move and zoom; input passes through to the world while on; `unexplained` lists a widget without a card and an id without a catalog entry | K3, K5 |
| **K7** Tour, hints, the `?` button (~500) | `include/kinetra/runtime/ui/tour.h`, `hints.h` + `.cpp`; `TourStep`, `Hint`, `InputDevice` in `view/ui/explain.h` | `tests/ui_tour_tests.cpp`: Next/Back/Skip, `on_enter` called once per step, `?` restarts; a hint goes when `done()` is true once and stays gone in that run | K6 |
| **K8** Launcher sections and preview card (~400) | `launcher.h/.cpp`: `LaunchSection`, `LaunchChoice::sections`, the preview card on the configuration page, the list and card widgets | `tests/launcher_tests.cpp`: an empty section is not shown; M and the footer still return a page; a choice without sections behaves as today | K3 (list, card); beside K4–K7 |
| **L1** (Lab) Sections and Demo's place (~200) | Pointer to K8; `launcher/src/applications.cpp`: Demo's scenes under Learn, Terrain under Play; Lab's monospace copies left over from #285's Lab follow-up, if any | `launcher/tests/menu_tests.cpp`: Demo's Learn lists the scenes, Play lists Terrain; capture scenes of the launcher still render | K8, K7 merged |
| **L2** (Lab) Demo: cards, tour, hints and the test (~600, mostly content) | Card blocks in `labs/demo/README.md` (Q3); L2 writes Demo's cards, #500 keeps i4sim and Dotio (Q7) for every layer, panel row, HUD element and object kind on Demo's screen; generated cards source; Demo's tour (one step per layer group, Learn first scene) and hint lines; `ui::explain` calls for agents, obstacles and the player | A Demo test runs every scene a few frames and requires `unexplained` to be empty; `make_cards.py --check` in Lab's CI; a capture scene of explain mode for the release video | L1, K6, K7; S' before its captures |

Hand-off to the content issues once L2 merged: #500 (i4sim, Dotio cards and tours), #499 (hint lines per lab), #643/#629/#636 (Evo), #255 (Demo's showcase drawing under Learn).

### Answered questions

| # | Question | Answer |
| --- | --- | --- |
| Q1 | Immediate mode or retained widgets | Immediate mode |
| Q2 | Explain mode's key | Only the `?` button, no key (decided with the user on 2026-12-10) |
| Q3 | Where card blocks live | In the module README, beside the text they explain |
| Q4 | Hints before touch | The `touch` field is required, unused until SMB-M87/Kinetra#219 |
| Q5 | Pick 4, the explanation for the selected one | Stays world drawing in each lab |
| Q6 | Build before any lab has an editor | Hidden until a lab has an editor (decided with the user on 2026-12-10) |
| Q7 | Who writes Demo's cards | L2 here; #500 keeps i4sim and Dotio |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Layout by width, whole pixels | `kinetra_ui_layout` (K1) | Targeted |
| The neutral theme changes no pixel of today's panels | `kinetra_engine_graphics` frame compare (K1), existing overlay tests green (K4) | Full |
| Widgets pick what they draw | `kinetra_ui_widgets` with `SyntheticInput` (K2, K3) | Targeted |
| The style pick touches only theme values | S' diff limited to `theme.h`/icons; widget tests unchanged | Review + Targeted |
| Cards from one source | `test_make_cards.py`, `make_cards.py --check` in CI (K5, L2) | Docs/tools |
| Everything on Demo's screen has a card | Lab's Demo test over every scene with `ui::unexplained` (L2) | Targeted (Lab) |
| Explain mode, tour, hints behave | `kinetra_ui_explain`, `kinetra_ui_tour` (K6, K7) | Targeted |
| Learn/Play/Build | `kinetra_launcher` (K8), Lab's `menu_tests` (L1) | Targeted |
| Same on Windows and Linux | CI's gate on every code step | Full |
| Determinism unchanged | Every fingerprint test stays green; the kit writes no simulation state | Full |

Each new test target goes into its row of `tools/verify/impact.md`.

## What and why

The plan for SMB-M87/Kinetra-Lab#701's UI kit, split into steps of one pull request each; the only change in this pull request is an open point in the runtime README. Refs SMB-M87/Kinetra-Lab#701.

## Verification

- `python3 -B tools/check_docs.py`: all links resolve. Docs only; no C++ build.

## Review notes

- Plan only; the orchestrator answered Q1–Q7 on 2026-12-10 (Q2 and Q6 from the user). The font is the only blocker; S runs beside K4–K8.
- For the next worker: the kit measures text only through #285's `text_width()` and width-based `hud::wrap`; check that #285 has merged and what its final names are before K1. `Renderer::polygon` takes convex shapes only, which is enough for rounded rectangles. Lab's `DebugMenu::row_point` and `MenuLayout` are used by the capture tool to click by label: keep them through K4.

Sessions: [worker](https://claude.ai/code/session_01X7aQDFAccaDtdNFbv2vsiB) · [orchestrator](https://claude.ai/code/session_01X7aQDEZaiLd3oscaKVkshn)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
