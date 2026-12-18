# feat(view): stable debug-row ids, named system rows and swap records (#424, step 3a)

*Pull request [SMB-M87/Kinetra#464](https://github.com/SMB-M87/Kinetra/pull/464), merged 2026-12-18 from `feat/424-entry-ids`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the id lives | `DebugEntry::id`, a new last member, next to `card` | Every existing designated initializer in Lab still compiles; the card stays the explain-card id that rows may share (#422, *For the next worker*) |
| The id's form | `debug_id_valid()`: three or more parts of `[a-z0-9_]` joined by dots (`<lab>.<section>.<name>`); `debug_id_part()` makes a part from a label | One rule the engine can check; Lab derives most names from its labels |
| Uniqueness | `duplicate_debug_ids(rows)` over rows the caller gathers | The engine sees one build of rows; only Lab can gather every page and section of a session, so step 3b's test runs it over all of them |
| Named systems | A `SystemSwitch` table names a `Pipeline`'s systems (`label`, `index`, `row`, and an optional `name`, else `debug_id_part(label)`); `system_index`, `switch_system` steer by name | A `Pipeline` holds its systems by type; a table next to the pipeline's type is what the three labs already have, so their tables move unchanged |
| Swap records | `log_swaps(rows, log, category = "debug.swap")` wraps `action`, `set`, `increase`, `decrease` of every row but `group` headings; a choice row logs its list's value; `switch_system` has an overload with a `Log` that writes the same record (`op` `switch`) | Opening a section changes no state of the run; logging it would bury the swaps. The list value makes a difficulty change readable, and steering by name leaves a record too (tester findings) |
| Header | New `kinetra/view/debug_steer.h`; it includes `simulation/log.h` | View headers already include simulation headers (`time_control.h`, `inspector.h`); the log is header-only |

## What and why

Part of #424

Step 3a of the plan in #422: a program can find a debug row by a stable id, switch a pipeline's system by name, and every change made through a row is in the run log at its tick, with the value before and after.

- `include/kinetra/view/debug_menu.h`: `DebugEntry::id`, `debug_id_valid`, `debug_id_part`, `duplicate_debug_ids`, `find_debug_entry`.
- `include/kinetra/view/debug_steer.h` (new): `systems_section`, `SystemSwitch`, `system_name`, `system_index`, `SwitchablePipeline`, `add_system_rows` (with an optional id prefix), `switch_system`, `systems_off`, `enable_systems`, `systems_off_line` (moved from Lab's `labs/shared/include/kinetra_lab/debug.h`), and `log_swaps` with `debug_state`.
- `tests/debug_steer_tests.cpp` (new target `kinetra_debug_steer_tests`), in the impact table's rows of every header it includes.

Lab keeps its own copies for now: both live side by side (`kinetra::` and `kinetra_lab::`), so Lab builds unchanged on this commit.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

- `cmake --build --preset dev` (all targets) and `ctest --preset dev-fast -j8` on `4e54ba7`: 1450 passed, 0 failed (28 in `kinetra_debug_steer`, 13 of them the tester's). The impact-table targets alone: `ctest --preset dev-fast -R '^kinetra_(actions|behavior|chunk_cache|debug_steer|diagnostic_record|failure_artifacts|label_stack|launcher|layer_set|log|pipeline|presentation|settings_view|state_machine|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 661 passed, 0 failed.
- clang-format 23.1.5 `--dry-run --Werror` on the three changed C++ files: clean. Clang `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on the test file and the new header: clean.
- `python3 -B -m unittest discover -s tools/tests`: 356 OK. `python3 tools/check_docs.py`: all links resolve. `python3 tools/check_copies.py --base origin/main`: nothing.

## Review notes

### For the next worker

- **Id scheme:** `<lab>.<section>.<name>`, lowercase `[a-z0-9_]` parts, at least three (`debug_id_valid`). Make a part from a label with `debug_id_part` (`RESET PARAMETERS` → `reset_parameters`). Systems: `add_system_rows(rows, pipeline, table, "<lab>.systems")` gives `<lab>.systems.<system_name>`. `card` is not the id.
- **The `swap` record:** level `info`, category `debug.swap` (`kinetra::swap_category`, or the one passed to `log_swaps`), message `swap`, tick and frame from `Log::set_time`. Fields in order: `id` (text, empty when the row has none), `label` (text), `op` (`action` | `set` | `increase` | `decrease`, or `switch` from `switch_system(..., log, prefix)`), `input` (unsigned, `set` only), `old` and `new` (the row's `value()` as text, else `active()` as a truth value; a choice row logs its list heading's value, so a pick reads `EASY` → `HARD`; both left out for a button). A call that throws writes nothing. `log_swaps` copies `id` and `label` when it wraps: set ids first.
- **What Lab must change in 3b:** give every row an `id` (the four labs); replace `kinetra_lab::SystemSwitch`, `add_system_rows`, `systems_off`, `enable_systems`, `systems_off_line`, `systems_section` and `SwitchablePipeline` by the `kinetra::` ones (same field order, so the tables in `dotio/frame/tick.h`, `demo/simulation.h` and `i4sim/.../motion_step.h` only change their type) and delete them from `labs/shared/include/kinetra_lab/debug.h`; move or drop their two tests in `labs/shared/tests/shared_tests.cpp` (the engine has them now); call `kinetra::log_swaps(rows, log)` on the rows each time they are built, with the run's `Log` whose time is set each tick; add the test that `duplicate_debug_ids` over all pages and sections of each lab is empty and every id passes `debug_id_valid`.
- The rows are rebuilt for every update and draw, so `log_swaps` runs on each build; it costs one wrapper per function, and while `debug.swap` is off a call only checks `Log::enabled`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmC45JmBGqnvzMAh7U) · [tester](https://claude.ai/code/session_01PNJvEmjSiHLNwyLtywjRa9) · [manager](https://claude.ai/code/session_01PNJvEmy8DnLUr5PGMLsquy)

Effort: 52.3k tokens written (≈ 80 pages) · 19.7M read · $6.24 at 2026-12 prices, 15:23 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmC45JmBGqnvzMAh7U","role":"worker","written":52316,"read":19699117,"usd":6.23942556,"model":"opus","at":"2026-12-18T15:23:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
