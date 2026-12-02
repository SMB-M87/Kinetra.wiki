# feat(view): i4sim's label stack and menu rows through a setter: LabelStack, DebugLabels, DebugSetter

*Pull request [SMB-M87/Kinetra#147](https://github.com/SMB-M87/Kinetra/pull/147), merged 2026-12-02 from `feat/i4sim-presentation-mechanisms`.*

## What and why

The presentation slice of i4sim's rule-free mechanisms in Kinetra: its label stack and its menu rows that write through a setter, made general, with i4sim's values as parameters. Refs #123. Refs SMB-M87/Kinetra-Lab#241 (step 3 of i4sim's lane). Kinetra only and additive; Lab adopts it in a follow-up.

| In Kinetra | From i4sim | What it does |
| --- | --- | --- |
| `LabelStack`, `LabelStackStyle` ([`kinetra/view/label_stack.h`](https://github.com/SMB-M87/Kinetra/blob/feat/i4sim-presentation-mechanisms/include/kinetra/view/label_stack.h), new, headless) | The placement inside `LabelStack::add` (`labs/i4sim/src/presentation/world_view.cpp:309-345` on Lab `main` at `4860c42`) | Places a label centered above its screen anchor at `offset` (16 px up), and moves it up by `step` (14) while its text box grown by `margin` (3) overlaps an earlier label, at most once more than there are earlier labels |
| `DebugLabels`, `DebugLabelStyle` (`kinetra/runtime/debug_view.h`) | The drawing inside the same `add` | Per `add(text, world_point)`: a leader line from the point to the text, a box behind the text, the text; colors, padding (3, 3, 4), leader width (1) and text scale (1) as a style whose defaults are i4sim's |
| `DebugSetter<Settings>` (`kinetra/view/debug_menu.h`) | `FactoryController::change_motion`, `motion_check` and `motion_number` (`labs/i4sim/src/controller.cpp:229-238, 454-472`) | Rows over a settings value its owner hands out as a copy (`get`) and takes back whole (`set`): `check(label, &Settings::flag)`, `number(label, text, decrease, increase)` and `change(edit)` |

Nothing existing changes behavior: `debug_view.h` and `debug_menu.h` gain declarations, `Kinetra::Simulation` and `Kinetra::Runtime` no source file.

## Problem

i4sim draws the names of its movers and producers with a hand-written `LabelStack` in `world_view.cpp`: each name centered above its body in screen pixels, moved up 14 pixels at a time until it is clear of the names drawn before, over a dark box with a gray leader line to the body. And its debug menu writes its motion settings through `Simulation::configure_motion`, which validates them, instead of through a reference: `change_motion` copies the settings, edits the copy and configures it, showing the simulation's message when it refuses, and `motion_check` and `motion_number` build check and number rows on it. Kinetra's own `debug_check` and `debug_number` need a reference into the settings, which i4sim cannot give.

Both hold no game rule and are engine topics (view and runtime), so by the [engine-or-application rule](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application) they belong in Kinetra, made general first, with i4sim's values as arguments ([decisions](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim): "`LabelStack` move[s] with i4sim's values (…pixels) as arguments, tested translated and at another scale"). This is the presentation slice of step 3 of i4sim's lane; slices 1 to 3 (#140, #142, #143) and the panels' row points (#145) have merged.

Goals:

- The two mechanisms exist in Kinetra under general names, with `///` contracts; i4sim can replace its own code one for one, and the same calls draw the same pixels and run the same settings changes.
- No value of i4sim's in them that a caller cannot set: the label's pixel sizes, colors, padding and scale are a style; the setter's edits, limits and error handling are the caller's.
- Engine tests of each clause, edges and invalid input; the placement translated and at another scale.
- Additive: Lab keeps building and passing at this pointer.

Non-goals: Lab's adoption (a follow-up pull request; *Lab's adoption* below), `Navigation`'s index cell (the last slice, #122), the rest of `src/simulation`, and i4sim's own policy around these: which bodies get a name, its number format (`number_text`), the step bounds of STEP, the PROFILE and PLANNER lists and the message it shows when the simulation refuses a value.

## Decisions

No open load-bearing decision: the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions) settled that these move "generic with parameters, tested translated and at another scale". The choices below are the author's, inside that decision.

| Decision | Choice | Why |
| --- | --- | --- |
| Placement and drawing apart | `LabelStack` in `view/label_stack.h`, headless; `DebugLabels` in `runtime/debug_view.h` draws with one | The placement is plain geometry in screen pixels and is tested without a window, translated and scaled, as the other view headers. The drawing needs `Runtime` and sits beside `draw_debug_label`, the other label of a debug layer. When `debug_view.h` is split at the end of the program, it goes with the debug shapes |
| Names | `LabelStack` (kept), `DebugLabels`, `DebugSetter` | `LabelStack` already says what it does and names nothing of a factory. `DebugLabels` follows `draw_debug_label` and `DebugMenu`. `DebugSetter` says what the rows write through, beside `DebugFolds` and `DebugChoices` |
| i4sim's values | Fields of `LabelStackStyle` (`offset` {0, -16}, `step` 14, `margin` 3) and `DebugLabelStyle` (the stack's style, `scale` 1, the three colors, `leader_width` 1, `pad_side` 3, `pad_above` 3, `pad_below` 4), with i4sim's values as defaults | Screen pixels do not depend on a world unit, so a default is a sane value for any caller, as `draw_debug_label`'s offset; i4sim, the one user, then passes nothing. The asymmetric padding (3 above, 4 below) is i4sim's box: its center 4 and half height 7 below the text's top are kept as named paddings, whose sums are whole numbers and keep the bits |
| The box's sums | `bounds()` as `label + (size + margin)`, the box's center and half height as `(height ± pads) / 2` | Written so that, with the defaults, every sum is the one i4sim wrote by hand (`label + Vec2{width + 3, 10}`, `Vec2{width / 2, 4}`, `Vec2{width / 2 + 3, 7}`), so placement and pixels keep their bits |
| A label's size | `place(anchor, size)` takes the text's size; `DebugLabels` passes six font pixels per character and seven high, times `scale` | i4sim's width is `size() * 6`, the cells including the gap after the last character, not `text_width()`. A caller with another font or text calls `LabelStack` itself |
| Bound on moves | Kept: at most once more than there are earlier labels, then the label stays, also overlapping | i4sim's bound, which keeps a frame from looping on a dense scene; the contract says a label may still overlap after it |
| Setter shape | `DebugSetter<Settings>{get, set}` with `check`, `number` and `change`; `get` returns a copy | i4sim's three member functions are one concept: rows over a value written whole. A `std::function<const Settings &()>` would dangle for a `get` that returns a value; a copy per row and frame is cheap for settings |
| What a row holds | Copies of `get` and `set`, not the setter | A setter made in a menu build can be a temporary, as i4sim's `this`-bound helpers were members. Whatever `get` and `set` refer to is borrowed, as every DebugEntry's functions |
| Rejection and errors | `set` decides; an exception from it reaches the row's caller | i4sim's `set` catches the simulation's refusal and shows a message; another owner may keep the old value silently. Kinetra does not pick a message or swallow an exception |
| Number rows | `number(label, text, decrease, increase)` with the caller's edits, no `DebugStep` | i4sim's SPEED and FORCE divide and multiply by 1.25 without limits or rounding, HORIZON moves by whole steps of another setting. `debug_number`'s rounding to four decimals would change i4sim's values |
| Validation | `std::invalid_argument` for a nonfinite or negative style value, a nonfinite anchor, a negative or nonfinite size, and a missing function or member, before any work | Kinetra's rule for public entry points. i4sim's values never throw, so nothing it draws or sets changes |

```mermaid
flowchart LR
    subgraph View["include/kinetra/view (headless)"]
        LS["LabelStack<br/>place(anchor, size)"]
        DS["DebugSetter&lt;Settings&gt;<br/>check · number · change"]
        DE["DebugEntry"]
    end
    subgraph Runtime["include/kinetra/runtime"]
        DL["DebugLabels<br/>add(text, world point)"]
        DM["DebugMenu"]
    end
    DL -->|places with| LS
    DL -->|draws through| RT["Runtime"]
    DS -->|builds| DE
    DM -->|draws and clicks| DE
    DS -->|get: a copy · set: the whole value| Owner["the application's settings"]
```

*Takeaway:* the placement and the rows are headless and tested without a window; only the drawing of the labels needs `Runtime`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A first label stands centered above its anchor at the offset; its box is the text box grown by the margin | `kinetra_label_stack`, constructed cases with dyadic values | Full |
| A label over an earlier one moves up by whole steps until clear, past every earlier label in its way | Constructed cases | Full |
| Labels apart stay; touching boxes count as overlap; the margin decides how close two labels stand, also zero | Boxes that touch and that are a quarter pixel apart | Full |
| At most one move more than there are earlier labels, then the label stays even if it overlaps | A tall earlier label | Full |
| A label of no size; `clear()`; the same calls give the same placement | Constructed cases | Full |
| Invalid style and labels throw and place nothing | Each value nonfinite and negative | Full |
| Translation and another scale | Every scene on the screen as it is and at four times the size moved by (-2048.5, 1024.25), the style scaled alike | Full |
| `DebugLabels` draws text, box, padding and leader where the contract says, the leader under its own box and over the earlier label | `kinetra_engine_graphics`, pixels of a read-back frame | Full (CI) |
| A setter's check row reads its member and writes the whole value; a number row shows its text and applies its own edits; a rejected value; rows that outlive the setter; `change()`; an exception from `set`; missing functions make no row and call nothing | `kinetra_presentation` | Full |
| Each case fails when its rule is left out | A mutation per clause of the three contracts | Reported under *Verification* |
| The labels draw i4sim's pixels | A copy of i4sim's `LabelStack` against `DebugLabels` over seeded scenes, the read-back frames compared byte for byte | Reported under *Verification* |
| An outside project can use the headers | `tests/consumer/main.cpp` | Full (CI) |
| Lab keeps building and passing at this branch; Lab's adoption changes no result | Lab `main` at this branch, unchanged and with the adoption below | Reported under *Verification* |

## Verification

Local, Ubuntu 24.04, GCC 13.3, at `69b5f93` (the head), unless noted:

| Command | Result | Note |
| --- | --- | --- |
| `cmake --preset dev && cmake --build --preset dev`, `./build-dev/kinetra_label_stack_tests`, `./build-dev/kinetra_presentation_tests` | passed | `kinetra_label_stack` 10 cases, 77 assertions; `kinetra_presentation` 65 cases, 632 assertions |
| `xvfb-run -a cmake --workflow --preset ci` | passed | Release, `KINETRA_WARNINGS_AS_ERRORS`, the graphics cases with software Mesa: 709 of 709, *debug labels stack above their points …* among them |
| `clang-format -i` (23.1.5, CI's pinned version) on every changed `.h` and `.cpp` | no change after | |
| `python3 tools/check_docs.py` | passed | All links resolve in 40 Markdown files |
| `python3 tools/check_copies.py --term 'debug_check' --term 'LabelStack' --term 'draw_debug_label'` | passed | Every hit read: each names something that still exists, or this change's text; nothing was removed |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, `./consumer` | passed | Exit 0, with a check row through a setter and a label stack |
| i4sim's `LabelStack`, copied from Lab `main` at `4860c42`, against `DebugLabels` with its defaults, 400 seeded scenes on a real `Runtime` (640 × 480, offscreen SDL, software Mesa): dense clusters of 1 to 60 names at zooms of 0.02 to 0.42 pixels per unit | 0 differ | 12,434 labels, 3,839 of them moved up; every returned label position compared with `memcmp`, and every read-back frame byte for byte |
| Pull request CI | passed | `checks`, with `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes`, on `69b5f93` |

**The new cases detect a failure.** 14 mutations, one per clause of the three contracts, each built and run against its suite; every one fails a case:

| Mutation | Failing suite |
| --- | --- |
| `LabelStack`: the bound on moves one lower (`<`); a step down instead of up; no centering on the anchor; no margin in the boxes; a negative margin accepted; a negative height accepted; no box kept for a placed label; touching boxes not counted as overlap | `kinetra_label_stack` |
| `DebugSetter`: a check that sets instead of flips; no call of `set`; a null member accepted; a missing `increase` accepted; a missing `set` accepted; the check row's depth fixed at 1 | `kinetra_presentation` |

**Lab keeps building and passing at this branch.** Lab `main` at `4860c42`, unchanged, with `-DKINETRA_SOURCE_DIR=<a worktree of this branch at 69b5f93>` and `external/Kinetra` linked to it: `cmake --preset ci`, `cmake --build --preset ci` without a warning, `xvfb-run -a ctest --preset ci`: 635 of 635. (The first run, before `external/Kinetra` was linked, failed only `kinetra_capture:every scene has its file …`, which reads Kinetra's media guide through that path; linked, all 37 capture cases pass.)

**Lab's adoption changes no result (trial, local, not pushed).** The same Lab with the adoption below (38 lines in, 91 out), same configuration:

| Check | Result |
| --- | --- |
| `cmake --build --preset ci` | no warning |
| `xvfb-run -a ctest --preset ci` | 635 of 635: every golden (12) and pressure line, i4sim's controller suite (57 cases, among them *the number rows show their value and step it …*, *the recovery and traffic entries are check boxes on the motion settings* and *a motion setting the simulation rejects shows its reason and changes nothing*), the capture suite and Lab's own |
| `kinetra_capture` for all twelve i4sim scenes (`i4sim`, `i4sim-debug`, `i4sim-aids`, `i4sim-preview`, `i4sim-clip`, `i4sim-debug-clip` and the six showcase clips) with Lab unchanged, twice, and with the adoption | 1,770 PNG files; the two unchanged runs are identical, and the adoption's are byte for byte the same (`diff -r`) |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output <dir> --events --recorded labs/i4sim/sweeps/standard.recording.csv` | 400 runs, ending in `Every run equals the recording` (97.9 s of 150 s) |

Not run: the `ci` workflow's Windows presets locally (CI runs them); Lab's Debug, ASan and Windows builds of the adoption (its pull request runs them).

## Review notes

The author's review of the final diff against `main`, by the workflow's review and the review checklist:

- **Bits.** `LabelStack::place` and `DebugLabels::add` are i4sim's code with its literals replaced by style fields, its factory flip moved to the caller and a validation in front. Each sum is written so that with the defaults it is i4sim's (`label + (size + margin)` for `label + Vec2{width + 3, 10}`; the box's center 4 and half height 7 as `(7 + 4 - 3) / 2` and `(7 + 3 + 4) / 2`, exact). The seeded comparison and the twelve captures show the same bits. `DebugSetter`'s rows do what `change_motion`, `motion_check` and `motion_number` did, in the same order: copy, edit, `set`.
- **A clause per case** (rules for tests): the placement scenes use dyadic values, so each step, touch and margin is exact in the frame at four times the size; the mutation table shows each clause has its case.
- **Translation and scale.** The placement runs translated and scaled; the menu rows have no geometry. `DebugLabels` is drawn at one scale in the graphics case: its numbers are `LabelStack`'s, and the seeded comparison ran at zooms of 0.02 to 0.42.
- **Names.** No mover, producer, factory or motion in the headers, the tests or the docs; the overlay contract names i4sim as where the defaults come from, as the simulation guide does for the earlier slices.
- **Lifetime.** A `DebugSetter`'s rows hold copies of its functions, so i4sim can make one per menu build, as the trial does; whatever `get` and `set` capture is borrowed, which the contract states with the rest of DebugEntry's rule.
- **Cost.** `get` returns a copy, read once per `active()` or `value()` call: for i4sim's `MotionSettings`, a few hundred bytes per row and frame while the menu shows. `LabelStack` is O(n²) per frame over its labels, as i4sim's was.
- **Docs.** The overlay contract (a `DebugSetter` row in the debug entries table, a *Names over many bodies* item under the presentation helpers, the tests table), the runtime guide (headers, tests), the test map, the targeted-tests table and the consumer.

Remaining limits:

- `DebugLabels` measures text in the built-in bitmap font only (six font pixels a character, seven high); a caller with another font calls `LabelStack` with its own sizes.
- A label that cannot clear the earlier ones within its moves stays overlapping (i4sim's bound); a scene that dense needs a larger `step` or fewer labels.

Merge order: this pull request first; Lab's adoption follows the pointer. Not merged by the author: the coordinating session verifies and merges.

## Lab's adoption

One Lab pull request, after this one merges and the pointer has moved. It touches only i4sim's presentation and controller, so it is independent of the adoptions of slices 1 to 3. The trial above did exactly this, on Lab `main` at `4860c42`:

1. **Pointer.** `external/Kinetra` at the merge commit of this pull request.
2. **`labs/i4sim/src/presentation/world_view.cpp`.** Delete the class `LabelStack` (lines 309-345, with its comment). In `draw_world`, `LabelStack labels(runtime);` becomes `DebugLabels labels(runtime);`, and each `add` passes the point in the runtime's world, which i4sim's `add` computed itself: `labels.add(mover.definition.id, flip_y(shown_position(mover, blend)))` and `labels.add(producer.definition.id, flip_y(producer.definition.position))`. Keep the comment that says why: names in screen space above their bodies, each moved up until clear, so dense parking rows stay readable. Kinetra's defaults are i4sim's look, so no style is passed. `debug_view.h` is already included; `<algorithm>` stays for the other uses.
3. **`labs/i4sim/include/i4sim/controller.h`.** Replace `change_motion` and the declarations of `motion_check` and `motion_number` with
   ```cpp
   /// The menu's way to the motion settings: a copy from the simulation, and a changed copy
   /// back through configure_motion(), with the simulation's message when it refuses one.
   kinetra::DebugSetter<MotionSettings> motion_setter();
   ```
4. **`labs/i4sim/src/controller.cpp`.** `change_motion` becomes
   ```cpp
   kinetra::DebugSetter<MotionSettings> FactoryController::motion_setter() {
       return {.get = [this] { return simulation_->motion_settings(); },
               .set = [this](const MotionSettings &settings) {
                   try {
                       simulation_->configure_motion(settings);
                       clear_message();
                   } catch (const std::exception &e) {
                       show_for_a_while(e.what());
                   }
               }};
   }
   ```
   Delete `motion_check` and `motion_number`. In `add_motion_entries` and `add_traffic_entries` start with `const auto rows = motion_setter();`, and then `motion_check(label, member)` becomes `rows.check(label, member)` and `motion_number(label, value, lower, raise)` becomes `rows.number(label, text, lower, raise)`, where the text takes the value: `[](const MotionSettings &m) { return number_text(m.speed); }` (the same for FORCE with `m.force` and HORIZON with `m.horizon`). The PROFILE and PLANNER lists call `motion_setter().change(…)` where they called `change_motion(…)`. The comment on the STEP row says "since the setter keeps UPS" for "since change_motion keeps UPS". STEP and RESET PARAMETERS stay as they are: they go through `change_step`, which scales UPS.
5. **Docs.** No Lab page names `LabelStack`, `change_motion`, `motion_check` or `motion_number` (`git grep` outside `external/`). No line of `tools/math_check/allowlist.txt` names `world_view.cpp`; the adoption removes geometry from `labs/i4sim/src`.
6. **Verification.** Every golden and pressure line, i4sim's controller suite and the capture suite unchanged; the twelve i4sim captures byte for byte as on `main`; the standard sweep with `--events --recorded labs/i4sim/sweeps/standard.recording.csv` ending in `Every run equals the recording`.

Behavior that differs from i4sim's own code, none of it reachable from i4sim: `DebugLabels` throws for a point the camera maps off the finite screen, where `LabelStack` drew whatever its arithmetic gave; `DebugSetter` throws when a row is made without `get` or `set`, which `motion_setter()` always sets.

## Remaining slices

**`Navigation`'s index cell derived from its resolution** (#122), the last slice of step 3: `recover_route` plans in units of a quarter cell only to stay within `Navigation`'s query budget. It changes how `Navigation` indexes, so it needs its own look at Demo's and Dotio's recordings.

https://claude.ai/code/session_01PNJvEoVjGAmRFELLDCtjvF

---
_Generated by [Claude Code](https://claude.ai/code)_
