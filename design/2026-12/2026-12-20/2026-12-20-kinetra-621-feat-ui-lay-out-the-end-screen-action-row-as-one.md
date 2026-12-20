# feat(ui): lay out the end screen action row as one centred group

*Pull request [SMB-M87/Kinetra#621](https://github.com/SMB-M87/Kinetra/pull/621), merged 2026-12-20 from `feat/620-end-screen-centred-row`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| (a) a centred group or (b) an action shift | (a): `EndScreen::row`, an optional `EndRow { widths, action }`; `EndScreenLayout::row` returns the extra buttons' rects | It stays small (19 lines), and every application's end screen can use it; with (b) each application would compute the group's centre itself |
| What the application gives | The extra buttons' widths in screen pixels and the action's index among them | Lab already measures its buttons in pixels (`wanted(label)`) and draws them itself; labels would force one sizing rule on every application, and Dotio wants its buttons a little smaller |
| Gap | `theme.metrics.gap * scale` between every two buttons, no field | One even group; nothing asked for another gap yet |
| A row wider than the card | Starts at the card's left edge (clamped), runs over on the right | Keeps the first buttons reachable; fitting is the application's choice of widths |
| An index past the end, a negative width | The action goes last; the width counts as 0 | Defined behaviour for any input, tested |
| Opt-in | `row` is `std::nullopt` by default and the code runs only when it is set; both new members are last in their aggregates | An end screen that does not ask looks exactly as today, and no existing initializer changes meaning |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Without `row`: the action centred, no row | `an end screen without a row keeps its action centred and lays out no row`, plus every existing end screen test unchanged | unit |
| A phone upright (360x640 at 1.2) and a desktop card: four buttons as one centred group, in order, a gap apart, inside the card, same top and height as the action; card, sections and hint unmoved | `a row lays out the action and the extra buttons as one group centred on the card` | unit |
| The action first, past the end, alone | `a row puts the action at its index, past the end after the last button` | unit |
| Too wide, negative width | `a row wider than the card starts at its left edge, and a negative width counts as none` | unit |

## What and why

Closes #620

An application can lay out its end screen's action together with its own extra buttons as one row centred on the card, so a narrow card (360x640) fits all four of Dotio's buttons (SMB-M87/Kinetra-Lab#1185). Before, `end_screen_layout` always centred the action and an application could only add buttons around that fixed centre.

**How Lab calls it:**

```cpp
screen.row = kinetra::ui::EndRow{{launcher_width, replays_width, watch_width}, 1};
const auto layout = kinetra::ui::end_screen_layout(frame, area, screen);
// layout.action: PLAY AGAIN, now at index 1 of the group
// layout.row[0..2]: LAUNCHER, REPLAYS, WATCH, at the action's top and height
```

`end_screen` draws and takes the action at the moved `layout.action`; the application draws its extra buttons in `layout.row`.

## Verification

Risk level: Full (verify skill, impact table row `runtime`: `src/runtime/**`, `include/kinetra/runtime/**`)

- `cmake --build --preset dev --target kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests`: no warnings
- `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):'`: 421 of 421 passed
- `clang-format --dry-run --Werror` on the three changed files: clean
- `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`, `python3 tools/check_comments.py`, `python3 -m unittest discover -s tools/tests`: clean
- Not run here: the `graphics` suite, Windows and the web build; CI runs them. Touch: the moved action is the same `button` at a new rect, so a tap takes it as before.

## Review notes

### For the next worker

- Lab places its extra buttons in `labs/dotio/src/presentation/end_screen.cpp` (`launcher_layout`, `replay_buttons_layout`) around `layout.action`; with `row` set, those reduce to reading `layout.row`.
- The issue's measurement (four buttons about 309 px in a 326 px card at 360x640) holds only with Lab's smaller widths; the layout does not shrink buttons.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnNRCXZyK8V9Qqh46w) · [tester](https://claude.ai/code/session_01PNJvEnqjm53jJGa5WxvH2J) · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: 17.1k tokens written (≈ 26 pages) · 5.6M read · $2.10 at 2026-12 prices, 18:31 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnNRCXZyK8V9Qqh46w","role":"worker","written":17083,"read":5622639,"usd":2.10417982,"model":"opus","at":"2026-12-20T18:31:11Z"} -->

https://claude.ai/code/session_01PNJvEnNRCXZyK8V9Qqh46w

---
_Generated by [Claude Code](https://claude.ai/code)_
