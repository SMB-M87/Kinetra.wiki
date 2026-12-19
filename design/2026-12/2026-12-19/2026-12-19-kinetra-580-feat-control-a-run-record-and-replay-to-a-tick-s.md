# feat(control): a run record and replay to a tick, shared with Dotio's replays

*Pull request [SMB-M87/Kinetra#580](https://github.com/SMB-M87/Kinetra/pull/580), merged 2026-12-19 from `feat/427-run-record`.*

## Problem

Step 6 of the workbench plan (#422, section "Step 6", decision D6). An agent drives a lab through the channel (#425) and sees a fault; the lab has a fingerprint and a snapshot (#426), but the run itself is gone: nothing can play it again to the tick where it went wrong, and nothing turns it into a test. Dotio's player replay (SMB-M87/Kinetra-Lab#477) needs the same thing for a person's run, and D6 makes it one format for both.

What the code holds today (Kinetra `8e1ffc07`, Lab `b38bfa1`):

- `ControlInterpreter` (`include/kinetra/control/interpreter.h`) runs one command line at a time; `serve()` queues lines and `drain()` runs them between frames. Nothing remembers which line ran when.
- Each lab's `ControlledRun` (`labs/{demo,dotio,i4sim}/include/*/control.h`) has a `frame()` that reads its `SyntheticInput` and advances its clock by a fixed `tick_seconds`; `run_controlled` (`labs/shared/include/kinetra_lab/control.h`) calls it once per loop, also while paused.
- An `input` command takes effect in the *next frame*, not the next tick: a frame that runs no tick (paused) still consumes the press. So a record keyed by tick alone does not replay a run exactly; a record keyed by frame does.
- Evo has no `ControlTarget` yet (step 7, SMB-M87/Kinetra-Lab#993), and its `--record FILE.gif` already takes the flag's name.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| R1, the record's unit | The frame, numbered from 0 for every frame the run ran: a record is the command lines run before a frame and, after it, the tick it reached and the fingerprint. The line of a frame that followed no command and left tick and fingerprint as they were is left out, but its number is not reused, so the replay runs it too | Input and swaps act at a frame, and a paused frame still consumes input; frames make the replay exact. A left-out frame can still move state no fingerprint sees (the tick clock's remainder below the frame rate, a camera), so the replay runs every frame, not only the written ones (review of `8a39c805`) |
| R2, the format (D6) | Text lines, append-only, in the style of the snapshot header: `kinetra-run 1 <kind> <version>`, `seed <n>`, `config <key> <value>` lines, `start tick <tick> fingerprint <16 hex>`, then in order `command <frame> <line>` and `frame <frame> tick <tick> fingerprint <16 hex>`, and `end <frames>` last. Frame numbers only rise and may skip the left-out frames; a frame's commands come right before its line; `end` gives the frames the run ran. A record without `end` (the run crashed) still reads and replays. The `1` after `kinetra-run` is the format's version, so Lab#477 can add what a person's run needs without a second format | Readable and diffable for an agent, and written as the run goes, so a crash leaves its record behind: that run is the one a bug needs. The kind and version are the lab's, checked as a snapshot's are |
| R3, what is recorded | Every command that succeeded (a line with a control character other than a tab fails before it runs, so the record can hold every command it is handed), except the queries (`list`, `get`, `inspect`) and `quit`; time commands (`pause`, `resume`, `step`, `run-to`) included | The replay drives time with the same commands, so the frames tick as they did. A failed command changed nothing |
| R4, the hook | `ControlTarget` gains `std::function<void(std::string_view)> executed{}`, called by `execute()` for each recorded command; a `RunRecorder` counts frames and writes lines to an `std::ostream`, flushed per line | The interpreter stays the one path; no second parser. Streams keep files and names in Lab (D8) |
| R5, the replay | `kinetra::replay(record, ReplayTarget, ReplayOptions{to_tick, stop_at_divergence})` with `ReplayTarget{interpreter, frame(recorded_tick), tick, fingerprint}`: for every frame up to the record's `end` (or its last line) it submits that frame's lines, drains, runs the frame, and compares tick and fingerprint, a left-out frame against the line before it; it stops at the first frame that reaches `to_tick`, or at the first divergence. It needs an interpreter only when a command falls in those frames. The result names the frame, tick, expected and actual fingerprint, and is one JSON line | Same submit and drain path as `serve()`, so a `step` that waits behaves as it did live. The first divergent tick is what an agent needs |
| R6, the CTest helper | In Lab, `kinetra_lab_add_replay(<name> <target> <record> <tick>)` in `labs/CMakeLists.txt`: a test that runs `<target> --replay <record> --to <tick>` and passes on exit code 0, which only a passed replay gives. Kinetra gets the C++ `replay()` and its tests, not a CMake function. Accepted by the orchestrator | This deviates from #422's text, which put "a test helper that turns a record into a CTest case" in Kinetra: D8 keeps the flags in Lab, and a Kinetra function would have to spell them |
| R7, Lab's flags | In `labs/shared/include/kinetra_lab/record.h`: `--record FILE` with `--control-port` (the agent's run) and `--replay FILE [--to TICK]` without a window or port, in Demo, Dotio and i4sim. `--replay IN --record OUT` records the replay afresh: same commands, new fingerprints, divergence reported but not fatal | The controlled run is where an agent sees a bug. Re-recording is how a committed record follows an intended change of a lab's behaviour without being written by hand |
| R8, Evo | No flags in this pull request; its recorded run is a C++ test (`World` from a seed, frames of ticks, written, read, replayed through `kinetra::replay` with no interpreter). The orchestrator's answer: as proposed; the GIF flag stays, and step 7 settles the flag's name before Evo gets `--record`/`--replay` ([comment on Lab#993](https://github.com/SMB-M87/Kinetra-Lab/issues/993#issuecomment-7872645263)) | Its control target is step 7 (Lab#993), and `--record` is its GIF flag today: renaming that is visible in Evo and needs the user's word |
| R9, the configuration | Each lab writes what builds its run as `config` lines: Demo `scenario`, Dotio `difficulty`, i4sim `blueprint` (a path as given) and `ups` | A replay builds the same run from the record alone; the seed has its own line |

Out of scope, to an issue for the next version when found: recording a run in the window (a person's keys per frame; Dotio's part of Lab#477), Evo's flags (Lab#993), a record's size budget for Dotio's store (fingerprints every N frames), a `snapshot` command.

**A run in the window** (Lab#477, no code now): the person's keys go in as `command <frame> input …` lines of the same format at the frame they fell in, and each `frame` line's tick tells the replay how many ticks that frame ran; `ReplayTarget::frame` receives that tick (a left-out frame gets the tick before it), so a window replay runs each frame to it.

**Committed records** stay a few hundred frames, and the same file must pass on Linux and Windows CI; a fingerprint that differs between platforms is reported as blocked with its first divergent tick, not answered with a record per platform.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A record writes and reads back the same: header, seed, configuration, commands with spaces, frames | `kinetra_control_tests`: round trip | Targeted |
| A malformed or foreign record is refused with a reason: wrong magic, header version, kind, version, a frame out of order, a bad fingerprint | `kinetra_control_tests`: one case each | Targeted |
| A record without `end` replays up to its last frame | `kinetra_control_tests` | Targeted |
| The recorder records the changing commands and only them, at their frame; idle frames are left out | `kinetra_control_tests`, on a toy target with rows, time and input | Targeted |
| Replay to N on a toy run gives the recorded fingerprint; a changed rule is caught at its first tick; `to` past the end says so | `kinetra_control_tests` | Targeted |
| An input pressed while paused, then a step: the replay gives the same state | `kinetra_control_tests`, toy target that reads its input per frame | Targeted |
| `--record`, `--replay`, `--to` parse and refuse wrong combinations | `kinetra_lab_shared_tests` and argument checks per lab | Lab |
| In each lab, a replay to tick N gives the recorded fingerprint (done when) | A committed record per lab under `labs/<lab>/tests/records/`, a `kinetra_lab_add_replay` test each for Demo, Dotio and i4sim; Evo's doctest | Lab |
| A recorded run replays in the same build: record by the channel, then replay | `kinetra_<lab>_record_session` per lab: `labs/shared/tests/record_session.py` records a session over the socket and replays it to tick 40 and to its end (Linux, like the control session) | Lab |
| The shared helpers record, replay, re-record, refuse a wrong lab, version, seed or missing config | `kinetra_lab_record_tests` | Lab |

## What and why

Closes #427

A run record and a replay to a tick, in Kinetra for the mechanism and in Lab for the flags and a recorded run per lab, so that a bug an agent saw once is replayed to its tick as a test and stays one. The format is the one Dotio's replays will use (D6).

Steps, in this order:

1. **Kinetra** (this pull request): `include/kinetra/control/record.h` and `src/control/record.cpp` with `RunRecord`, `write_run_record`, `read_run_record`, `RunRecorder`, `ReplayTarget`, `replay()` and the result's JSON line; the `executed` hook in `ControlTarget`; `tests/record_tests.cpp` as `kinetra_record_tests`, in the rows of `tools/verify/impact.md` of every header it reaches.
2. **Lab** (SMB-M87/Kinetra-Lab#1114, same branch name, with the pointer): `labs/shared/include/kinetra_lab/record.h`, the flags in the mains of Demo, Dotio and i4sim, `kinetra_lab_add_replay`, a record per lab and Evo's test; rows in `tools/verify/impact.md`.

Kinetra merges first; Lab's pull request records Kinetra `main`'s merge commit.

## Verification

Risk level: Full (a change across both repositories; the control row of `tools/verify/impact.md` alone is Targeted). Verification block `code`, on `db51f94c`:

- `cmake --build build-dev` (preset `dev`): no warnings; `ctest -LE "slow|graphics"`: 1 624 passed, `kinetra_record` 31 cases and `kinetra_control` among them.
- clang-format 23.1.5 on the changed files; Clang `-fsyntax-only` with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Wshorten-64-to-32 -Wmissing-field-initializers -Werror` and GCC with `-Wall -Wextra -Wconversion -Wshadow -Werror` on `tests/record_tests.cpp`.
- `python3 -m unittest discover -s tools/tests`: 692 OK. `check_docs.py`, `check_copies.py`, `check_comments.py --base origin/main`: clean.
- Through Lab (SMB-M87/Kinetra-Lab#1114): each lab records over the socket and replays, at its own rate and at 30 UPS below a 120 Hz frame, i4sim across a restart; each replays a committed record to a tick.

## Review notes

### For the next worker

- The record's unit is the frame, not the tick (R1): an `input` acts in the next frame, and a paused frame still consumes it. Demo's first paused frame changes its fingerprint without a tick; the recorder compares, it does not assume.
- `RunRecord`'s members need `{}`: Lab builds it with designated initializers under GCC's `-Wmissing-field-initializers`.
- Commands after the last frame (an agent's `set` just before `quit`) are kept in the record, and the replay does not run them: no frame follows to check.
- A recorder that leaves out what it judges unchanged must still let the replay run what it left out: state the fingerprint does not see (a clock's remainder, a camera) moves in those frames. The frame number on each line is what keeps the count.
- The recorder's tick must never go back; a lab whose run can restart (i4sim) counts ticks per run, not the simulation's own.

Sessions: [worker](https://claude.ai/code/session_01PNJvEm9EREAG7DsdsRmnhH) · [tester](https://claude.ai/code/session_01PNJvEnAXpU68MN9H1uhTYx) · [orchestrator](https://claude.ai/code/session_01PNJvEpQR3r2sdmt4QKKZ4H)

Effort: 214.7k tokens written (≈ 330 pages) · 69.8M read · $22.05 at 2026-12 prices, 20:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEm9EREAG7DsdsRmnhH","role":"worker","written":214655,"read":69846553,"usd":22.05,"model":"opus","at":"2026-12-19T20:29:39Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
