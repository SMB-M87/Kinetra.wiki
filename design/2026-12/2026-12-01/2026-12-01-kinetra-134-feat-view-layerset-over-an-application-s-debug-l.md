# feat(view): LayerSet over an application's debug layers, with its menu rows

*Pull request [SMB-M87/Kinetra#134](https://github.com/SMB-M87/Kinetra/pull/134), merged 2026-12-01 from `ccr-376285d4-7gr0zi`.*

Third step of the refactor program's base ([Kinetra-Lab#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236)), after `Pipeline` (#130) and `StateMachine`, `EventLog` and `ContactTracker` (#133): `kinetra::LayerSet`. Kinetra only; no Lab change, since no lab uses it yet.

## Problem

Every lab keeps its debug layers in a form of its own, and writes the menu rows for them by hand:

- **Demo** has two structs of flags, `DebugLayers` (`labs/demo/include/demo/debug_panel.h:33-74`, with a hand-written `none()` of 16 fields) and `PresentationOptions`, and copies one to the other per frame through toggle commands (`labs/demo/src/debug_panel.cpp:141-142`).
- **Dotio** has `Layers` (`labs/dotio/include/dotio/debug/layers.h:26-56`): flags, two nested structs of parts and a `std::array<bool, 6>` whose indices a comment explains.
- **i4sim** has an enum with a `parent_layer` function and a bitset, `ViewLayers` (`labs/i4sim/include/i4sim/simulation/view.h:19-131`), the only form that states the rule all three follow: a part is drawn only while it and its layer are selected.

All three build the same rows: a check row per layer, a layer's parts one level deeper and only while the layer is on (`debug_panel.cpp:36-65`, `labs/dotio/src/debug/menu.cpp:20-67`, `labs/i4sim/src/controller.cpp:490-504`). The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-concepts) settled on 2026-11-30 that the labs share one form.

Goals:

- One value type keeps which layers of a lab's own enum are selected, with parts that show only while their layer is selected too, and that keep their selection while it is off.
- The menu rows of the layers come from that set and the lab's table of labels, with a layer's parts listed while it is on.
- The lab keeps what is its own: which layers exist, their labels and colors, which start selected, and which rows apply at the moment.
- Each of the three labs' forms can move onto it without a change in what it shows.

Non-goals: moving a lab onto it (Dotio in its step onto the base, Demo in step 2 of its lane, i4sim in its lane); removing the per-frame copy in Demo, which goes when Demo holds one set; `debug_layer` over a single flag, which stays for rows outside a set.

## Decisions

Settled with the user on 2026-11-30 in the program's grilling and not asked again: `kinetra::LayerSet` over the lab's enum, with parents and parts, and the menu rows derived from it; one store per lab, no toggles per frame; labels and which layers exist stay in the lab.

Details this step chose within that design, none of them load-bearing for a lab yet:

| Decision | Choice | Why |
| --- | --- | --- |
| Where | `include/kinetra/view/layer_set.h`, header-only | A template over the lab's enum; headless like `debug_menu.h`, whose `DebugEntry` rows it makes, so a lab's logic layer holds the set and tests its rows without a window |
| How a lab gives its tree | A template argument: `LayerSet<Layer, Count, Parent>`, with `Parent` a `constexpr` function from a part to its layer, as i4sim's `parent_layer` already is; without it no layer has parts | The tree is fixed per lab and known at compile time, so the set stays a plain value of `Count` flags and the class can reject a wrong tree when it is instantiated. Chosen over a function found by its name (a misspelled one would silently mean "no parts"), over a traits struct per lab (more to write for the same three facts) and over the tree as data in every set (a value that carries its tree) |
| Depth of the tree | Layers and their parts only; a part of a part, or a parent outside the enum, does not satisfy the class's constraint | The debug menu has two levels below a section (`DebugEntry::depth`), and no lab has a deeper tree. A constraint, not a `static_assert`, so the suite can show the rejection |
| The enum | Values 0 to `Count` - 1, `Count` given by the lab | An enum without explicit values has them; i4sim already names `layer_count`. A value outside them throws `std::out_of_range` and changes nothing, as `Pipeline`'s switches do for an index |
| A new set | Nothing selected; a starting set is the lab's constant, made with a list, `all()` or `all_except({...})` | What starts on is the lab's (i4sim: all but four; Demo: two layers and the parts). Nothing selected is also what every lab draws outside its debug mode, so `ViewLayers::none()` and `DebugLayers::none()` become `{}` |
| Selection API | `selected`, `select`, `deselect`, `toggle`, and `shows` for a layer with its parent | i4sim's words; no boolean parameter (conventions). `shows` is the one question the drawing code asks |
| The rows | `add_layer_rows(entries, layers, rows, depth)` over a span of `LayerRow{label, layer, swatch}`: rows in the table's order, a part one level deeper and only while its parent is selected | The table is the lab's and need not hold every layer, so Demo leaves out SEPARATION under reciprocal avoidance by not passing its row, and Dotio lists STATISTICS in another section. A swatch per row serves both a table with fixed colors (Demo, Dotio) and one filled from the drawing code (i4sim's `LayerColors`) |

```mermaid
flowchart LR
    E["lab: enum Layer, parent_layer()<br/>starting set, table of LayerRow"] --> S["LayerSet#lt;Layer, Count, Parent#gt;<br/>one value, held by the lab's logic"]
    S -->|"add_layer_rows(entries, layers, rows)"| M["debug menu: check rows<br/>parts while their layer is on"]
    M -->|"click: toggle(layer)"| S
    S -->|"shows(layer)"| D["drawing code"]
```

*Takeaway:* one set per lab; the menu changes it and the drawing reads it, so nothing is copied per frame.

How the three forms move onto it, checked against their code at Lab `821217c`:

| Lab | Today | On `LayerSet` |
| --- | --- | --- |
| i4sim | `ViewLayers` with `selected`, `toggle`, `shows`, `none()` and a constructor that deselects four | `using ViewLayers = kinetra::LayerSet<Layer, layer_count, parent_layer>`, a constant `all_except({heatmap, contact_shapes, aids, all_movers})`, `{}` for `none()`; `add_layer_entries` becomes `add_layer_rows` over `layer_rows` with the swatches from `LayerColors` |
| Dotio | Flags, `force_parts`, `aid_parts`, `paths[0..5]` | An enum of 21 layers with FORCES, AIDS and PATHS as parents; HIDING HITS a layer of its own instead of `paths[5]`; the rows in two tables (LAYERS, and the rows other sections show) |
| Demo | `DebugLayers`, `PresentationOptions`, toggle commands | An enum of 16 layers; a starting set of VELOCITY, PATHS and the parts except ALL BODIES; the SEPARATION row left out of the table under reciprocal avoidance |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Selection: nothing at the start, a list, `all`, `all_except`, `select`, `deselect`, `toggle`, equality, copies | `kinetra_layer_set` cases that print the selected layers by name | Targeted |
| A part shows only while it and its parent are selected, and keeps its selection while its layer is off | `kinetra_layer_set`, each of the four combinations and another layer's parent; mutation-checked | Targeted |
| A set without `Parent` has no parts | `kinetra_layer_set` | Targeted |
| A value outside the enum throws and changes nothing, in every function that takes a layer | `kinetra_layer_set`, one past the last value and 255 | Targeted |
| A wrong tree or a type that is no enum is rejected at compile time; a starting set is a constant | `static_assert`s on concepts over the class, and on constant sets | Targeted |
| Rows: the table's order, parts one level deeper and only while their layer is on, a part's selection after its row returns, a click toggles one layer, a row reads the set it borrows, the swatch, the starting depth, a table that leaves layers out, rows appended below others, a row outside the enum throws before any is appended | `kinetra_layer_set`, each mutation-checked | Targeted |
| Works from outside the repository | `tests/consumer` selects a part through its row | Full |
| Warning-free on GCC and Clang, Linux and Windows | Local `ci` workflow (GCC, warnings as errors), a Clang compile with the same warnings; CI | Full |

## What and why

Adds `kinetra::LayerSet`, `kinetra::LayerRow` and `kinetra::add_layer_rows` in `view/layer_set.h`, the `kinetra_layer_set` suite, a layer set in the consumer test, and the overlay contract's *Layer sets* entry with the module guide's row and the test maps. It is the form every lab's debug layers move onto in the refactor program; Dotio's `Layers` follows in its step onto the base.

Part of SMB-M87/Kinetra-Lab#236, which stays open for the CI check with its allowlist and Dotio's step onto the base.

## Verification

On `main` at `015ad26` (after #133), Ubuntu 24.04 with GCC 13.3:

- `cmake --build --preset dev --target kinetra_layer_set_tests && ./build-dev/kinetra_layer_set_tests`: 26 of 26 cases, 134 assertions passed.
- Mutation checks on `layer_set.h`, each restored after, 14 of 14 caught:

  | Mutation | Result |
  | --- | --- |
  | `shows` ignores the parent | does not compile: the constant-set `static_assert` fails |
  | `shows` ignores the part itself | 2 cases fail, *a part shows only while it and its parent are selected* among them |
  | Parts listed while their parent is off | 4 cases fail |
  | Parts at the layer's depth | 3 cases fail |
  | No check before appending | *a row of a value outside the enum throws before any row is appended* fails |
  | The tree allows a part of a part; the tree allows a parent outside the enum | does not compile: the `static_assert` on each rejected tree fails |
  | The bound off by one | *a value outside the enum's layers throws and changes nothing* fails |
  | `toggle` only selects | 4 cases fail |
  | `all_except` excludes nothing; `deselect` does nothing | does not compile: a constant-set `static_assert` fails |
  | A row reads a copy of the set | *a layer row is checked while its layer is selected in the set it borrows* fails |
  | A row selects instead of toggles | 2 cases fail |
  | A row drops the swatch | *a layer row shows the swatch of its table row, or none* fails |

- `cmake --workflow --preset headless` (no SDL2 or OpenGL): 489 of 489 passed.
- `cmake --workflow --preset ci` (runtime, warnings as errors, the graphics cases on software OpenGL): 576 of 576 passed, the 26 `kinetra_layer_set` cases among them.
- `clang++` 18.1.3 with `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `tests/layer_set_tests.cpp`: no warnings.
- External consumer with `CONSUMER_GRAPHICS=ON` (`cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, run): exited 0.
- `clang-format` 23.1.5 (CI's pin) `--dry-run --Werror` on every source CI checks, `python3 tools/check_docs.py` (40 files), `python3 -B -m unittest discover -s tools/tests` (24 tests), `git diff --check`: passed.
- The pull request's CI on head `f3691b1` ([run 46743462016](https://github.com/SMB-M87/Kinetra/actions/runs/46743462016)): `linux`, `windows (UCRT64)`, `windows (CLANG64)` and the required `checks` passed.

## Review notes

- **Merge order.** The branch started before #133 merged and was moved onto `main` at `015ad26` before its first push; both steps add a row to the same tables, a check to the consumer test and a name to the same sentences, and each keeps both. Nothing here depends on `StateMachine`, `EventLog` or `ContactTracker`.
- **`Count` is written by hand.** A `Count` below the enum's size makes the layers past it throw at first use, or fail to compile in a constant such as a starting set; a `Count` above it adds flags no layer names. A lab that names its count beside its enum, as i4sim does, keeps them together; the class cannot count enumerators itself.
- **The tree is one level deep by constraint.** A lab that later wants a part of a part changes this header and `DebugEntry::depth`'s meaning, which is a decision of its own.
- **`Parent` must be a `constexpr` function**, since the class checks the tree when it is instantiated; one that is not gives a compile error at the lab's alias, not a silent "no parts".
- **Rows borrow the set**, like `debug_check` borrows its flag: a lab builds its rows anew per update and per draw, as the debug menu's contract already asks.
- **Printable assertions.** The suite compares the selected layers and the row labels as text, so a failing case prints the names; set equality itself is checked as a plain `bool`.
- **Checklist.** *A set gains a member*: the lists of header-only helpers and of window-free suites in `docs/testing.md`, the test maps, the runtime module's header table and the architecture's sentence each name the new header or suite. No README carries a case count; no capture shows anything this change touches.


---
_Generated by [Claude Code](https://claude.ai/code)_
