# docs(agents): plan of Kinetra as a workbench for agents (#420)

*Pull request [SMB-M87/Kinetra#422](https://github.com/SMB-M87/Kinetra/pull/422), merged 2026-12-18 from `docs/420-agent-workbench-plan`.*

## Problem

An agent that troubleshoots a Kinetra application today has to add print statements and rebuild before it can see what went wrong. The engine knows a lot (an event log, diagnostics, an inspector, a debug menu with typed rows, a pipeline whose systems switch off), but almost all of it is made for a person looking at a window: text already formatted for display, rows found by their label and their pixel, swaps that leave no trace, and nothing written down when a run or a test fails. The user asked on 2026-12-18 ([#420](https://github.com/SMB-M87/Kinetra/issues/420)) for an engine where an agent can **see** everything, **steer** a running application, **swap** parts of it and **test** a recorded run, built to last: each part a contract in `include/kinetra/` that a new lab gets for free.

This pull request is the plan only: the inventory of what exists, the load-bearing choices for the user, and the steps as proposed sub-issues in the order they pay off for agents. It changes no file; the plan is this description. Which steps go into v0.3.0 is the user's decision.

### What an agent can do today

Read from the code of both repositories (headers, sources, `main.cpp` files, tests and CI), not from the docs.

```mermaid
flowchart LR
    subgraph Engine["Kinetra today"]
        EL["EventLog&lt;Event&gt;<br/>in memory, no tick"]
        DR["DiagnosticRecord<br/>last tick only"]
        IS["InspectorSnapshot<br/>display text"]
        DE["DebugEntry rows<br/>typed set(), label as id"]
        PL["Pipeline<br/>enable/disable by index"]
        TC["TimeControl / RunClock<br/>pause, one tick"]
        SI["SyntheticInput<br/>only through advance()"]
        EX["run_experiment<br/>variant x scenario x seed"]
    end
    subgraph Lab["Kinetra-Lab today"]
        TR["--ticks --inspect<br/>JSON line per tick"]
        SW["SystemSwitch tables<br/>'systems off' line"]
        OB["Evo observatory<br/>JSONL, headless only"]
        ST["Evo World::store<br/>whole-state snapshot"]
        FP["Fingerprint FNV-1a<br/>test header only"]
        BE["kinetra_bench<br/>CSV, recordings"]
    end
    DE --> SW
    PL --> SW
    IS --> TR
    EX --> BE
```

*Takeaway:* the pieces exist, but each lab wires them on its own, and nothing joins them into one channel, one log or one record.

**See**

| Where | What exists | Limit |
| --- | --- | --- |
| Engine, simulation | `EventLog<Event>` (`simulation/events.h:23`): start, stop, `add_from`, `events()` | In memory, grows until `clear()`; no tick, level or category; no sink |
| Engine, simulation | `DiagnosticRecord` (`simulation/diagnostic_record.h:125`): forces and aids per body, for none, the selected one or all | The last tick only; for the debug view |
| Engine, simulation | `SystemTimes<N>` through `PipelineHook` (`simulation/pipeline.h:181`) | Wall-clock seconds; nothing shows them |
| Engine, view | `InspectorSnapshot` (`view/inspector.h:28`) | Label and value as display text; one selected object |
| Engine, view and runtime | `DebugEntry` (`view/debug_menu.h:42`): `value()`, `active()`; `LayerSet`; `FrameTimes`; `FramePacer::frame_times()`; `FrameReader` pixels; `ui::Frame::explained()` (rectangle to card id) | Rows rebuilt each frame and borrowing live objects; pixels need a GL context and no writer |
| Engine, everywhere | Logging | None: two `SDL_Log` calls (`src/runtime/runtime.cpp:25`, `src/runtime/window.cpp:27`) |
| Demo, Dotio, i4sim | Debug menu with SIMULATION, LAYERS, SYSTEMS sections; an inspector per lab (`inspect_agent`, `inspect_enemy`, `inspect_mover`); `--ticks N --inspect X` writes one JSON line per tick (`labs/shared/include/kinetra_lab/inspector_trace.h:26`) | The trace only for one object; the `--inspect` id has a different syntax per lab |
| i4sim | `record_events` and `event_log()` (`labs/i4sim/include/i4sim/simulation/simulation.h:136-178`); `--output` writes `summary.json` | Only tests and the bench turn the event log on |
| Evo | The observatory (Lab#634): `run.json`, `tribes.jsonl`, `camps.jsonl`, `events.jsonl`, `lineage.jsonl` (`labs/evo/src/observatory.cpp:260-301`); a census table; the chronicle in the window | Headless only (`--observe`); its own format |
| All labs | `std::cout` and `std::cerr` in each `main.cpp`; the seed printed at start | Plain text, no level, no file |

**Steer**

| Where | What exists | Limit |
| --- | --- | --- |
| Engine, view | `TimeControl` (`view/time_control.h:21-76`): pause, one tick, slower; `RunClock` with `RunMode` (`simulation/clock.h:88`) | No "run N ticks" or "run to tick N"; never faster than the base rate |
| Engine, view | `SyntheticInput` (`view/synthetic_input.h:37`) | Reaches a session only through `advance()`; `Runtime::poll()` reads SDL only |
| Engine, view | `debug_check`, `debug_number`, `debug_count`, `debug_rate`, `DebugChoices`, `DebugSetter` (`view/debug_menu.h:202-311`): `action`, `increase`, `decrease`, `set(uint64)` are callable functions | Rows are known by label text and position only (`DebugMenu::row_point`); the `card` id is an explain card, not a row id |
| Engine, runtime | `SessionHost::start`, `step(elapsed, input, ...)` (`runtime/launcher.h:344-370`); `run_session` with a frame limit | A ready headless driver, but nothing outside a test uses it so |
| Labs | Flags in each `main.cpp`: `--seed`, `--frames`, `--ticks`, `--inspect`, `--data`, `--scene`, `--scenario`; Evo about 60 (`labs/evo/src/main.cpp:44-80`) | Parsed four times; no script, no stdin, no socket |
| Capture | `Stage` frame scripts of `SyntheticInput` (`tools/capture/include/capture/stage.h:38-63`) | For captures only |

**Swap**

| Where | What exists | Limit |
| --- | --- | --- |
| Engine, simulation | `Pipeline::enable`, `disable(index)`, `all_enabled()`, `system<I>()` (`simulation/pipeline.h:69-93`) | The list of systems is fixed at compile time; systems have numbers, not names; a switch leaves no event |
| Lab, shared | `SystemSwitch`, `add_system_rows`, `systems_off`, `systems_off_line` (`labs/shared/include/kinetra_lab/debug.h:84-152`) | Wraps `kinetra::Pipeline` the same way in three labs; only "systems off" is ever reported |
| Labs | Tuning rows and RESET PARAMETERS, scenario, scene, blueprint and difficulty pages, Evo's hand tools (`World::touched()`) | No change is logged or recorded; Evo has no pipeline and no SYSTEMS section |
| Engine, runtime | `SessionHost::start` switches application or configuration; `refresh()` | A start builds new state; nothing carries over |

**Test**

| Where | What exists | Limit |
| --- | --- | --- |
| Engine, experiment | `run_experiment`, `ExperimentRun{variant, scenario, seed}` (`experiment/runner.h:25-86`) | In memory; the caller writes files |
| Lab, bench | `kinetra_bench` run, compare, tune; `standard.recording.csv` per lab in CI's gate | Evo has no bench adapter |
| Labs | Fingerprint tests (Dotio `dotio_tests.cpp:950`, i4sim golden tests over the event log, Demo scene characterization, Evo store-and-continue) | `Fingerprint` (FNV-1a) lives in a Lab test header (`labs/shared/tests/include/kinetra_lab/testing/test_support.h:22`) |
| Labs | Evo `World::store` and `restored` (`labs/evo/include/evo/world.h:555-573`); i4sim's `Simulation` copies | The only whole-state snapshot; Demo and Dotio have none |
| Labs | Replays of Lab#475 and Lab#477 | Do not exist yet: only a storage budget (`labs/shared/include/kinetra_lab/storage.h:369-387`) |
| CI, both | `outputOnFailure`; uploaded artifacts: coverage, bench point, web builds | A failed test leaves only its console output: no log, seed, trace or frame |
| Engine, everywhere | Release cost | Nothing is compiled out (no `NDEBUG` use); every tool is switched off at run time (`EventLog::stop`, `AidedBodies::none`, `NoHook`) |

### What is missing

1. A log by level and category, stamped with the tick, written per run (#402).
2. Stable ids for what can be steered, so that a program finds a row without its label or pixel.
3. A record of every swap: today only "systems off" shows.
4. A channel from outside into a running or headless application: pause, step N, set, inspect, send input, snapshot.
5. A state fingerprint in the engine and a whole-state snapshot in every lab, written at a fault.
6. A recorded run replayed to a tick, as a test.
7. The log, seed and snapshot of a failed run kept as CI artifacts.

## Decisions

### Decided on 2026-12-18

The user answered the form at 09:31 UTC (through the orchestrator).

- **D3, swaps:** as proposed: systems on and off by name, every debug value, time, and the whole state through a snapshot; no code.
- **D4, the log (#402):** as proposed: levels and categories per module, the tick on every line, JSON lines per run in a folder plus readable lines on stderr.
- **D5, snapshots:** left to us, in the user's words: "Wat jij beter acht en waar je het meest aan hebt, de hoeveelheid werk is geen factor de opbrengst van het werk wel". So a fingerprint per tick in all labs **and** a full store and restore in all four labs, inside this plan and none deferred; Evo and i4sim first, because they have most of it, then Demo and Dotio.
- **D6, the record:** as proposed: one format, shared with Dotio's replays (SMB-M87/Kinetra-Lab#477).
- **D7, release build:** as proposed: built in, off until a flag turns it on, the cost measured in the bench.
- **D2, the channel: open.** The user: "Ik twijfel tussen C++ api of tcp socket". A follow-up form settles it; step 4 waits for it, steps 1 to 3 do not depend on it.
- **v0.3.0:** steps 1 to 3 (#402, #423, #424). Steps 4 to 7 have no milestone.

### Proposed

The table as put to the user; the Decided list above overrides it.

| # | Decision | Proposed choice | Why |
| --- | --- | --- | --- |
| D1 | One set of entries for person and agent | The debug menu's `DebugEntry` rows are the steer contract: each gets a stable `id` (`<lab>.<section>.<name>`), and the channel, the menu and the run record address the same entries | Nothing is built twice, and every lab's existing rows become steerable at once |
| D2 | The channel's form | Text commands, one per line, from a file (`--script FILE`) or stdin (`--control stdin`); each answer one JSON line. Interpreter in the engine, flags in `labs/shared` | Works headless and in CI without a port; a socket can sit on the same interpreter later. Open for the user |
| D3 | What can be swapped at run time | Pipeline systems on and off by name, every entry's value, time (pause, step N, run to tick N) and the whole state by restoring a snapshot. Not a system's code or the list of systems (fixed at compile time) | Keeps determinism: each swap is a command at a tick, so a replay repeats it. Open for the user |
| D4 | The log's form | `kinetra::Log` in the headless simulation module: levels error, warn, info, debug, trace; a category per module (`simulation.pipeline`, `<lab>.<topic>`); every record carries tick and frame. Sinks: JSON lines per run and readable lines on stderr. The log object is owned by the run and passed in, never global | The engineering rules forbid global mutable state; JSON lines are what agents and the observatory already read. Open for the user |
| D5 | Snapshots | A fingerprint per tick in every lab, through an engine `Fingerprint` (moved from Lab's test helpers); a `Snapshot` contract (`store`, `restored`, `fingerprint`) implemented by all four labs: Evo (which has it) and i4sim (copyable) first, then Demo and Dotio | The fingerprint is cheap and finds the first divergent tick; a full store is real work per lab. Open for the user |
| D6 | One record format | A run record is seed, configuration and the commands per tick (input, swaps); it is the same format as Dotio's replays (Lab#477) | One mechanism for test, troubleshooting and the player's replay. Open for the user |
| D7 | Cost in a release build | Everything compiled in and off at run time, as today; a level check before any formatting; the cost measured in `kinetra_bench` with the log off and on | A release build that can still be inspected is what lets an agent troubleshoot a user's run. Open for the user |
| D8 | Boundary | Mechanisms in Kinetra (log, sinks over `std::ostream`, ids, interpreter, fingerprint, snapshot and record contracts); command-line flags, file names, the data folder and JSON readers in `labs/shared`; each lab only fills the contracts | The [architecture boundaries](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#architecture-boundaries) put command-line numbers and readers in Lab |

## Test plan

Per step, in its own pull request; these are the goals the plan promises.

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A record below the set level costs no formatting | Headless test with a counting formatter; bench of one lab with the log off and on | Targeted |
| Logging changes no result | Every lab's fingerprint test with the log at `trace` | Full |
| Every debug row has a unique id | Test over each lab's entries, all pages | Targeted |
| A swap appears in the log and the record at its tick | Headless test per lab: switch a system off at tick N, read the log | Targeted |
| A script drives a headless lab | `--script` with pause, step 10, set, inspect: the answers as expected, in each lab's CTest | Targeted |
| Replay to tick N gives the recorded fingerprint | A recorded run per lab, replayed in CTest | Full |
| A failed test leaves its log, seed and snapshot | A test made to fail on purpose in CI on the branch; the artifact downloaded and read | Full |

## What and why

Part of #420

The plan for Kinetra as a workbench for agents: what an agent can see, steer, swap and test today, per module and per lab, the user's decisions, and the steps as sub-issues of #420 in the order they pay off. #420 stays open while steps remain; each step closes its own sub-issue, and #402 is step 1.

## Steps

Sub-issues of #420, in the order they pay off for agents. Each is a Kinetra step and a Lab step, one pull request each; the Kinetra one merges first. Sizes: S one day of a session, M two or three, L more. Each section stands on its own for its step session; read it with the Decisions.

```mermaid
flowchart LR
    A["1. Run log<br/>#402"] --> B["2. Failure artifacts<br/>in CI"]
    A --> C["3. Entry ids and<br/>recorded swaps"]
    C --> D["4. The agent channel"]
    A --> E["5. Fingerprint<br/>and snapshot"]
    D --> F["6. Run record<br/>and replay"]
    E --> F
    C --> G["7. Evo through<br/>the contracts"]
    E --> G
```

*Takeaway:* the log comes first because every later step writes into it; the channel and the replay come after the ids they address.

### Step 1: a run log by level and category (#402, v0.3.0)

- **Pays off:** every bug hunt starts from a log instead of a print statement; all later steps write into it.
- **Kinetra:** `include/kinetra/simulation/log.h` (headless): `enum class LogLevel`, `struct LogRecord {tick, frame, level, category, message, fields}`, `class Log` with a level per category and a cheap `enabled(category, level)` check before any formatting; sinks behind a small interface: a ring in memory (for tests and a fault dump), JSON lines to an `std::ostream`, readable lines to an `std::ostream`. The two `SDL_Log` calls go through it. `EventLog` stays; an adapter writes its events as records.
- **Lab:** `labs/shared`: `--log DIR` and `--log-level <category>=<level>` in every executable, a file per run (`<data>/logs/<lab>-<seed>-<time>.jsonl`, or the given folder); each lab logs start, configuration, seed and its own events by the same categories; i4sim's event log and Evo's observatory events also go to the log (the observatory's files stay).
- **Docs:** a new page `docs/workbench.md` in Kinetra, "Troubleshooting as an agent", which this step starts and every later step extends; linked from `.agents/README.md`'s routing table.
- **Tests:** the level check and the sinks headless; each lab's fingerprint test with the log at `trace`.
- **Size:** M. **Needs:** nothing.
- **The next step must know:** the category names and the file name of a run's log.

### Step 2: a failed run leaves its evidence in CI (#423, v0.3.0)

- **Pays off:** an agent that reads a red CI run gets the log, seed and inspector trace without rerunning it.
- **Kinetra and Lab:** a test helper that writes the run's log ring, seed and last inspector trace into `$KINETRA_ARTIFACTS/<test>/` when a test fails; `ci.yml` of both repositories uploads that folder with `if: failure()`, kept 14 days. The `kinetra_smoke:*` runs pass `--log` into it.
- **Tests:** one test made to fail on a throwaway branch; the artifact downloaded and read.
- **Size:** S. **Needs:** step 1.
- **The next step must know:** the folder variable and the artifact's name.

### Step 3: stable entry ids, named systems and recorded swaps (#424, v0.3.0)

- **Pays off:** a program finds and sets any row by id, and every change shows in the log at its tick.
- **Kinetra:** `DebugEntry` gains `id` (`<lab>.<section>.<name>`, unique per session); `Pipeline` systems get names; `SystemSwitch`, `add_system_rows` and `systems_off` move from `labs/shared/include/kinetra_lab/debug.h` into the engine; a wrapper around the entries logs each `action`, `set`, `increase` and `decrease` as a `swap` record with the old and new value.
- **Lab:** ids on every row of the four labs; the duplicated system tables use the engine's; RESET PARAMETERS, layer and difficulty changes now appear in the log.
- **Tests:** unique ids over all pages of each lab; a switch at tick N appears in the log at tick N.
- **Size:** M. **Needs:** step 1.
- **The next step must know:** the id scheme and the `swap` record's fields.

### Step 4: the agent channel (#425)

- **Waits on D2:** the channel's form (a C++ API in the process or a TCP socket) is the user's open choice; the interpreter below is the same either way.

- **Pays off:** an agent drives a headless or windowed lab without pixels: pause, step, set, inspect, send input.
- **Kinetra:** a command interpreter over the entries, `TimeControl` and the inspector: `list`, `get <id>`, `set <id> <value>`, `do <id>`, `pause`, `resume`, `step <n>`, `run-to <tick>`, `inspect <object>`, `input <event>` (as `SyntheticInput`), `log-level`, `snapshot` (once step 5 is in); each answer one JSON line. `TimeControl` gains step N and run to tick N. The inspector gains a typed value beside its display text.
- **Lab:** `labs/shared`: `--script FILE` and `--control stdin`, and one `--inspect` syntax; Demo and Dotio get the same headless run as i4sim and Evo.
- **Tests:** a script per lab in CTest; the window path in a graphics test.
- **Size:** L. **Needs:** step 3.
- **The next step must know:** the command list and the answer format.

### Step 5: a fingerprint and a snapshot in every lab (#426)

- **Pays off:** the first tick where two runs differ is found by a number, and a fault leaves the whole state behind.
- **Kinetra:** `Fingerprint` (FNV-1a) from Lab's test helpers into `include/kinetra/simulation/`; a `Snapshot` concept (`store`, `restored`, `fingerprint`); a `PipelineHook` that fingerprints after each tick when asked; at an exception in a tick, the log ring and a snapshot are written.
- **Lab:** Evo implements it from `World::store`; i4sim from its copyable `Simulation`; then Demo and Dotio a store of their own, in this step (D5).
- **Tests:** store, restore and continue gives the same fingerprint, per lab.
- **Size:** L (most of it Demo and Dotio). **Needs:** step 1; the `snapshot` command when step 4 is in.
- **The next step must know:** the snapshot's format and version field.

### Step 6: a run record and replay to a tick (#427)

- **Pays off:** a bug an agent saw once is replayed to its tick as a test, and stays one.
- **Kinetra:** a `RunRecord` of seed, configuration and the commands per tick (input and swaps, from steps 3 and 4); replay to tick N, with a fingerprint check per recorded tick; a test helper that turns a record into a CTest case.
- **Lab:** `--record FILE` and `--replay FILE --to <tick>`; the format is the one Dotio's replays use (Lab#477, D6); a recorded run per lab in its tests.
- **Tests:** replay to N gives the recorded fingerprint, in each lab.
- **Size:** L. **Needs:** steps 4 and 5.
- **The next step must know:** the record's format.

### Step 7: Evo through the contracts (Lab only, SMB-M87/Kinetra-Lab#993)

- **Pays off:** the agent's own playground gets the same tools as the other labs.
- **Lab:** Evo's tick as a `kinetra::Pipeline` with named systems and a SYSTEMS section; its hand tools as recorded commands; the observatory readable while the window runs; a bench adapter.
- **Size:** M. **Needs:** steps 3 and 5.

## Verification

- Docs level: `python3 -B tools/check_docs.py` (all links resolve in 58 Markdown files) and `python3 -B -m unittest discover -s tools/tests` (OK) on `caa9f8b`; the commit is empty, so no build.
- The inventory was read from the code of Kinetra `7403c9b` and Kinetra-Lab `4a59a62`; file and line references are at those commits.

## Review notes

### For the next worker

- The engine has no command-line parsing and must not get it (D8): flags go to `labs/shared`.
- `DebugEntry::card` is an explain-card id that several rows may share; it is not the row id of step 3.
- Lab#477's replays and Lab#475's records do not exist yet: step 6 and Lab#477 should settle one format together.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkKci9rwyVzQF4SpbU) · [orchestrator](https://claude.ai/code/session_01PNJvEnpKuxLbDMdUgbsStR)

Effort: 56.7k tokens written (≈ 87 pages) · 14.0M read · $6.13 at 2026-12 prices, 09:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkKci9rwyVzQF4SpbU","role":"worker","written":56713,"read":14014682,"usd":6.12788478,"at":"2026-12-18T09:33:39Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
