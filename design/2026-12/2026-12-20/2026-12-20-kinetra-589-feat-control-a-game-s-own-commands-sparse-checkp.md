# feat(control): a game's own commands, sparse checkpoints, a stepwise replayer and dropped files

*Pull request [SMB-M87/Kinetra#589](https://github.com/SMB-M87/Kinetra/pull/589), merged 2026-12-20 from `feat/477-replay-engine`.*

## Problem

Dotio's replay (part 3 of SMB-M87/Kinetra-Lab#477, [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/477#issuecomment-7876794256)) keeps a played run as a run record (SMB-M87/Kinetra#580) and shows it by running the game again. Four things the record and the runtime cannot do yet:

- A record's commands are the interpreter's own; a game cannot put its input per frame in one.
- A record writes a frame line, about 50 bytes, for every frame whose state changed: for a ticking game that is every frame, about 180 KB a minute. The web keeps ten replays within 2 MB.
- `replay()` runs a record in one call to a tick; a player that pauses, plays at a speed and seeks needs to run it a frame at a time and go on from a saved point.
- A desktop window cannot take a file the player drops on it, the desktop's way to open a downloaded replay.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A game's own commands | `ControlTarget::commands`: a name and a `run` taking the words after it; a failure throws, as a built-in's does. A name must be new (none of the 12 built-ins, listed as `ControlInterpreter::built_in_commands`), a word of a-z 0-9 -, and given once, or the interpreter refuses to be built | One way through the interpreter for every line, so `executed`, the log, the answers and `replay()` treat a game's line like any other; a control port gains the same commands |
| Fewer checks | A *sparse* record: header line `checks sparse`, written as format 2; a frame without its own line runs unchecked, written frames are checkpoints. `RunRecorder(out, header, checkpoint_ticks)` writes one when the tick has moved `checkpoint_ticks` since the last, and the last frame at `end()`, so a run's end is always checked | One line a second instead of sixty; a divergence is still found, at the next checkpoint |
| A sparse record's commands | Held until the frame they belong to is recorded, then written before its line; `end()` writes the held-back last frame first, then held commands | Lines stay in order when a run ends on a command, without a checkpoint at every input change (tester finding 1) |
| The tick an unchecked frame gets | `ReplayTarget::frame(recorded_tick)` gets the last checkpoint's tick on an unchecked frame of a sparse record | The record does not know that frame's tick; a sparse record is for a game whose frame does not step by the recorded tick (Dotio steps by its own input). A game that does should record dense (tester finding 2) |
| Format | A dense record is still written as format 1; the reader takes 1 and 2 | Records in Lab's tests and those already kept stay readable by older builds; only a sparse record needs the new reader |
| Stepwise replay | `RunReplayer`: `next()` runs one frame and says whether one ran (also past a divergence when told to go on), `finished()`, `position()` and `resume(position)` after the caller restored its state (a position whose frame line or command index does not belong to its frame is refused), `tick()` the tick a frame reached as recorded (or as run, for an unchecked frame); `replay()` is now a loop over it | Play, pause and seek in Dotio, with one replay loop in the engine |
| Dropped files | `Input::dropped`, the UTF-8 paths dropped on the window in a frame, from SDL's `SDL_DROPFILE`; `SyntheticInput::drop` and `input drop <path>` for scripts and agents | The desktop's upload; the web uses the page's file picker that Lab's storage already has |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A game's command runs, answers, fails with its reason and is recorded through `executed` | `kinetra_control_tests`: "the interpreter runs an application's own commands and records them" | Targeted |
| A name that is a built-in, empty, not a word, given twice, or a command without a run is refused; every listed built-in is dispatched | `kinetra_control_tests`: "an application command needs a new name and a run" and the first case | Targeted |
| A sparse record checks every N ticks and its last frame, writes format 2 with `checks sparse`, reads and writes back the same text, holds the dense record's commands and end state with fewer frame lines, and replays to the same end | `kinetra_record_tests`: "a sparse record checks every N ticks ..." | Targeted |
| A dense record is still format 1 | `kinetra_record_tests`: "a dense record still writes format 1 ..." | Targeted |
| A changed rule is found at the first checkpoint after it; a replay to a tick stops there on an unchecked frame too | `kinetra_record_tests`: two "a sparse replay ..." cases | Targeted |
| A checks line in format 1, twice, before the seed, with another word, or followed by a config line is refused; formats 0 and 3 are refused | `kinetra_record_tests`: "a malformed or foreign run record ..." | Targeted |
| The recorder takes an interval for a sparse record only, and writes the end frame once | `kinetra_record_tests`: two "a ... recorder ..." cases | Targeted |
| The replayer runs frame by frame, resumes from a saved position to the same end, refuses a position outside its record, stops at a divergence unless told to go on, and resuming clears it | `kinetra_record_tests`: two "a replayer ..." cases | Targeted |
| The tester's cases: a sparse record ending on a command, checkpoints from any start and on a tick jump, the replayer's tick, resuming between checkpoints, format 2 without a checks line, commands on unchecked frames, a game's command in a sparse replay, its words and its refusal while a step runs | `kinetra_record_tests`, `kinetra_control_tests` (tests by the tester session) | Targeted |
| Every earlier replay case still passes through the replayer | `kinetra_record_tests`, the 31 cases before this change | Targeted |
| A dropped file reaches `Input::dropped` the same from SDL and from the synthetic device, once | `kinetra_engine_runtime_tests` (graphics): the window and device parity case; `kinetra_synthetic_input_tests`; `kinetra_control_tests` for `input drop` | Full |

## What and why

Part of SMB-M87/Kinetra-Lab#477: the engine part of Dotio's replay, merged before Lab's. Four mechanisms with no game rule: a game's own commands in the control interpreter, sparse checkpoints in a run record, a stepwise replayer, and files dropped on the window.

## Verification

Risk level: Full (the `runtime` rows of `tools/verify/impact.md`, for `src/runtime/window.cpp`).

- `cmake --build --preset dev --target <the view row's targets>` and `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|failure_artifacts|label_stack|launcher|layer_set|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 727 of 727 passed after the tester's tests and the fixes.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 69 of 69 passed.
- `clang-format --dry-run --Werror` (23.1.5) on the ten changed files: clean.
- `clang++ -fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the six changed sources and tests, with their compile commands: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py --base origin/main`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 692 run, 8 failures, all in `test_check_docs` and the same without this change in this container's shallow clone without `origin/wiki`; CI runs them on a full checkout.
- Lab: grepped for positional initialisation of `Input` and `ControlTarget`, which the new members would break: none. CI's `lab` job builds Lab against this branch.

## Review notes

- `replay()` keeps its answers: every earlier record test passes unchanged except the refusal of format 2, which is now format 3.
- A sparse record's commands may sit on frames without a frame line; the order check then asks only that lines never go back (`Order` with `sparse`).
- `RunReplayer` keeps a pointer to its record; the constructor from a temporary record is deleted.

### For the next worker

- Lab's replay uses `RunRecorder(out, header, 60)` with `header.sparse = true`, its input lines as a `ControlCommand`, and `RunReplayer` for play and seek: `position()` beside a Dotio snapshot, `resume()` after restoring it.
- On the web, `Input::dropped` stays empty: Lab's `PageFiles::choose` opens the picker there.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpeSQeKKV4eCqoU1Lp) · [tester](https://claude.ai/code/session_01PNJvEkgQ8HbYpawnrYjPUR) · [orchestrator](https://claude.ai/code/session_01PNJvEmn7gfXyRwTpiTqYzi)

Effort: 254.3k tokens written (≈ 391 pages) · 93.3M read · $28.36 at 2026-12 prices, 00:48 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpeSQeKKV4eCqoU1Lp","role":"worker","written":254309,"read":93341026,"usd":28.358,"model":"opus","at":"2026-12-20T00:48:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
