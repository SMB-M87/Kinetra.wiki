# feat: a bounded undo history, and the keys Z, Y and Delete

*Pull request [SMB-M87/Kinetra#829](https://github.com/SMB-M87/Kinetra/pull/829), merged 2026-12-22 from `feat/492-undo-history`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the history lives | `include/kinetra/simulation/undo_history.h`, a header without a library | It needs only the standard library, like `StateMachine` and `ChunkCache` beside it, and an application's headless logic may include it |
| What it holds | The current value too: `record(next)` and `current()`, no value handed in at an undo | An edit cannot forget to store the value before it. Undo and redo move no value, so a type that only moves, or cannot be assigned, works |
| What the bound counts | Undo steps, so a bound of 3 keeps at most four values, undone ones included | It is the number a player notices |
| A bound of 0 | Allowed: `record` replaces the current value, and nothing can be undone | An application can turn undo off without a second path in its code |
| An equal value | Is a step of its own | The history needs no `==`; the caller knows what counts as a change |
| The name of the Delete key | `Key::del`, and `del` in the control interface | `delete` is a C++ keyword, and each control name equals its name in `Key` |

## What and why

The floor editor of i4sim needs undo, and keys for it that Kinetra did not know. This adds both; no application uses them yet.

Kinetra had no undo history. What came nearest: `FrameHistory` keeps drawn frames, `Snapshot` writes a state to a stream.

- **`UndoHistory<Value>`** keeps a value and the ones before it, up to a bound. A new record drops what was undone, and at the bound the oldest value falls off. `clear` keeps the current value.
- **`Key::z`, `Key::y` and `Key::del`**, from SDL's `SDLK_z`, `SDLK_y` and `SDLK_DELETE`. The letters follow the keyboard layout, as the others do.

**Where a key is listed, counted, stored or named**, searched in Kinetra and in Kinetra-Lab's `labs/`, `launcher/` and `tools/`:

| Place | What it does | Effect |
| --- | --- | --- |
| `Key` in `view/input.h` | Sizes `held` and `pressed` by `Key::count` | The three are appended before `count`, so every key keeps its number; a test holds 42, 43, 44 and the count of 45 |
| `key()` in `src/runtime/window.cpp` | The one map from SDL, also in the web build | Three cases added |
| `ControlInterpreter::key_names` | The names of the `input` command | Three names added |
| Recorded runs (`.run`) | Store the command's text, such as `input tap space` | Names, no numbers: old records stay valid |
| The gamepad in `window.cpp` | Counts on from `Key::pad_a` | Those numbers did not move |
| Lab's `tools/capture` (`stage.cpp`, `tour.cpp`) | Loops over all keys by `Key::count` | Grows by itself |
| Lab's `labs/` | Names single keys in bindings and small lists | No switch over `Key`, no stored key number, no use of Z, Y or Delete |
| The web page's `shell.html` | Listens to any key to wake the sound | Names no key |

**One behavior changes:** these keys used to count as "another key" (`other_pressed`). Now they are keys of their own, so `typed(input)` sees them: Delete or Ctrl+Z hides the touch controls, as every known key does. The attract mode still wakes on them, and holding one of them now keeps it from starting, as holding any known key does.

Part of SMB-M87/Kinetra-Lab#492, step 0 of the plan in SMB-M87/Kinetra-Lab#1472.

## Verification

Risk level: Full (the verify skill's table: `include/kinetra/**`, `CMakeLists.txt` and `src/runtime/**`)

This is a train step, so CI runs only its light checks; the builds below ran locally with GCC on Linux.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` with the targets of the view, control, runtime and new `undo_history` rows, then `ctest --preset dev-fast -R` with their patterns | 1358 of 1358 passed, 14 of them new (before the tester's 6) |
| `ctest --preset graphics -R '^kinetra_engine_graphics:'` (software Mesa), with the new keys sent through SDL | 162 of 162 passed |
| `kinetra_undo_history_tests` with the address and undefined behavior sanitizers and `_GLIBCXX_DEBUG` | Passed |
| The external consumer (`tests/consumer`, with graphics), which now uses `UndoHistory` | Built, exit code 0 |
| `clang++ -fsyntax-only` with the shared warnings as errors on `undo_history_tests.cpp`, `control_tests.cpp` and `window.cpp` | Passed |
| clang-format, `check_docs.py`, `check_comments.py`, `check_test_input.py`, `check_copies.py --base origin/integration/engine-next` | Passed |
| `python3 -B -m unittest discover -s tools/tests` | 8 of 799 fail in this checkout, all in `test_check_docs.py`: its remote spells the repository `kinetra`, the tests expect `Kinetra`. The base fails the same 8 with that remote and none without a remote. `test_impact_table.py` passes |
| Windows, the web build, and Lab built on this engine | Not run; the train's pull request into `main` runs them |

## Review notes

### For the next worker

- Limit: when *storing* the value throws (a throwing move, or no memory), `record` has already dropped the redo side; the current value and the undo steps stay. The test on a value that fails to copy covers the copy only.
- The editor's floor is `history.current()`, which is read-only: change a copy and `record` it. For a drag, record once at the release, not every frame.
- `undo()` and `redo()` return `false` when there is nothing to do, so a key can call them without asking first; `can_undo()` and `can_redo()` are for greying out a button.
- `Key::control` alone opens the settings in i4sim, so Ctrl+Z needs care there.
- For the writer: "Adding a key" on the input page still holds, and the history deserves a line under "Parts that are only headers".

Sessions: [manager](https://claude.ai/code/session_01PNJvEpVxgNmhUQrk2znAUR) · [tester](https://claude.ai/code/session_01PNJvEpdfnLiLtYe2EVdqfc) · [reviewer](https://claude.ai/code/session_01PNJvEpEzWsDLhVWeV69S7u) · [orchestrator](https://claude.ai/code/session_01PNJvEnmn8hNhmutZBBQGrM)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
