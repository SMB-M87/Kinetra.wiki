# feat(control): the agent channel: interpreter, step N and run-to, typed inspector rows and a local socket

*Pull request [SMB-M87/Kinetra#470](https://github.com/SMB-M87/Kinetra/pull/470), merged 2026-12-18 from `feat/425-agent-channel`.*

## Problem

An agent that troubleshoots a run reads pixels or restarts it with flags. Step 4 of the plan in #422 gives it a channel: pause, step, run to a tick, read and set the debug rows by id, inspect an object and send input, by text, with one JSON line per answer (decision D2: a C++ API in the process, and a local TCP socket on 127.0.0.1 on top of it, off until a flag).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where it lives | A new headless target `Kinetra::Control` (`include/kinetra/control/`, `src/control/`): the interpreter header-only, the socket compiled | The socket needs platform code and Winsock (`ws2_32`); a target of its own keeps both out of `Kinetra::Simulation`, and every headless lab can link it. D8 puts the mechanism in Kinetra and the flags in Lab |
| What it steers | A `ControlTarget` of borrowed parts, each optional: a rows builder, `TimeControl`, the tick, an inspect function in the lab's own object syntax, a `SyntheticInput`, the `Log`, a quit function | A run offers what it has; a missing part answers with an error instead of a crash |
| Rows | Addressed by `DebugEntry::id` (step 3); the builder runs anew for every command, as a menu does per frame | The rows borrow state and are rebuilt after every change (the `DebugEntry` contract) |
| Waiting commands | `step <n>` and `run-to <tick>` answer only once their ticks ran, and the commands behind them wait in a queue (`submit`/`drain`) | A `get` after a `step` must read the state after it; the answer carries the tick of that moment |
| Step N, run to N | `TimeControl::request_steps(n)` queues n single ticks (one per frame); `run_to(current, target)` runs at the rate with `limit(budget)` and `ran(ticks)` around the clock, then pauses | One tick per frame is what a person's step does; run-to must not take a frame per tick in a window |
| Pause during run-to | `set_paused(true)` keeps queued ticks, `set_paused(false)` drops them | A `ModalPause` writes the paused state every frame; dropping the queue on a pause would end every run-to behind an open panel |
| Typed inspector value | `InspectorRow::typed`, a `variant<monostate, bool, int64, double, Vec2, string>`, and `inspector_row()` overloads that fill text and value from one number | A program reads the value instead of parsing the text; existing `{label, text}` rows still compile and answer `null` |
| Answer form | `{"ok":true,"tick":T,"command":"…",…}` or `{"ok":false,…,"error":"…"}`, built with the log's JSON writer; the command table in `interpreter.h` is the one place it is written | The next step must know the format (#422); one writer for JSON in the engine |
| Socket | Own code over POSIX sockets and Winsock, nonblocking with `select`, one client at a time, 127.0.0.1 only; on the web the constructor throws | D2: no third-party library; one client is what an agent needs |
| Running to a tick while paused | `TimeControl::running_to()` says a `run_to()` is under way | A run that halts its simulation whenever the clock is paused (i4sim's blueprint session) can keep running for a `run-to` |
| Extra command | `quit` besides the plan's list | A headless run under control needs a way to end; `snapshot` waits for step 5 (#426) |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Step N queues N single ticks; run-to stops exactly at its tick; resume drops both | `kinetra_control` cases on `TimeControl` | Unit |
| Every command answers in the documented form, and a failed one changes nothing | `kinetra_control` interpreter cases, answers compared as whole strings | Unit |
| A `get` behind a `step` reads the state after the step | `kinetra_control`: submit/drain over frames | Unit |
| An agent drives a run over the socket; a client that leaves frees it; a port in use is refused | `kinetra_control` socket cases with a client of the test's own on an ephemeral port | Integration |
| Windows (MSYS2, Winsock) builds warning-free | CI's `windows` job | CI |

## What and why

Part of #425

- `include/kinetra/control/interpreter.h` (new): `ControlTarget`, `ControlInterpreter` with `execute`, `submit`, `drain`, `waiting`; commands `list`, `get`, `set`, `do`, `pause`, `resume`, `step`, `run-to`, `inspect`, `input`, `log-level`, `quit`; each command is a `command` record of category `control` in the run's log.
- `include/kinetra/control/socket.h`, `src/control/socket.cpp` (new): `ControlSocket` and `serve()`; target `Kinetra::Control`.
- `include/kinetra/view/time_control.h`: `request_steps`, `run_to`, `steps_pending`, `limit`, `ran`.
- `include/kinetra/view/inspector.h`: `InspectorValue`, `InspectorRow::typed`, `inspector_row()`.
- `tests/control_tests.cpp` (new target `kinetra_control_tests`), its rows in `tools/verify/impact.md`; `src/control/README.md` and the docs that list the layers and targets.

The labs' side is SMB-M87/Kinetra-Lab#1046 (each lab's target, `--control-port`, Demo's and Dotio's headless runs); it records this branch's head and closes #425. Merge this one first.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

- `cmake --build --preset dev` (all targets) and `ctest --preset dev-fast -j8` on `6caf1bc`: 1479 passed, 0 failed (11 in `kinetra_control`).
- After the tester's tests (c2176c8), its fixes (6971584), the CI fix for MinGW and the web (9b32303) and the review's fix (76fa21a, a new client gets only its own answers): `cmake --build --preset dev --target kinetra_control_tests` and `ctest --preset dev-fast -R '^kinetra_control:'`: 27 passed, 0 failed. CI green on 76fa21a, Windows (UCRT64, CLANG64) and web included.
- Through the labs (Kinetra-Lab#1046, then on 6971584; its control tests pass again on 76fa21a: 258): Lab `ctest --preset dev-fast -j8`: 1649 passed; graphics preset: 1013 passed.
- clang-format 23.1.5 `--dry-run --Werror` on the changed C++ files: clean. Clang `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `src/control/socket.cpp` and `tests/control_tests.cpp`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 368 OK. `python3 tools/check_docs.py`: all links resolve. `python3 tools/check_copies.py --base origin/main`: nothing.
- Not run here: the Windows and web builds (no MSYS2 or Emscripten in this container); CI's `windows` and `web` jobs are the check, and they caught a MinGW sign conversion and the socket tests on the web (fixed in 9b32303).

## Review notes

### For the next worker

- **Commands and answers:** the table in `include/kinetra/control/interpreter.h` is the contract. `snapshot` is not there: step 5 adds it as a branch in `ControlInterpreter::run()` and a row in that table.
- **A frame with the channel:** `kinetra::serve(socket, interpreter)` once per frame after the ticks; a clock that honours `run-to` runs `clock.advance(elapsed, time.limit(budget), time.mode())` and then `time.ran(ticks)`.
- **One client's answers:** `serve()` calls `ControlInterpreter::forget()` when `ControlSocket::accepted()`; a departed client's waiting `step` still holds the next client's commands until its ticks ran (no cancel command yet).
- **Ending a run-to:** a loop that calls only `mode()` never ends one; `ran()` counts its ticks off.
- **Lab:** each lab fills a `ControlTarget`: rows from its menu builders (ids from step 3b), its `TimeControl`, its tick, an inspect function in the same syntax as its `--inspect`, a `SyntheticInput` it reads in its frame, the run's `Log`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm9YWT4T4pSnDKca7K) · [tester](https://claude.ai/code/session_01PNJvEpKJyTvChA46Upr1hf) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 174.5k tokens written (≈ 268 pages) · 52.4M read · $17.26 at 2026-12 prices, 18:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm9YWT4T4pSnDKca7K","role":"worker","written":174512,"read":52366293,"usd":17.26393402,"model":"opus","at":"2026-12-18T18:13:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
