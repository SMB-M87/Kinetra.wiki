# feat: a run log by level and category (engine)

*Pull request [SMB-M87/Kinetra#442](https://github.com/SMB-M87/Kinetra/pull/442), merged 2026-12-18 from `feat/402-run-log`.*

## What and why

Part of #402

Step 1 of the workbench plan (#422), the engine part: a run log by level and category, so a bug hunt starts from a log instead of a print statement. The Lab part (`--log`, `--log-level`, a file per run, each lab logging) is the next step.

- `include/kinetra/simulation/log.h` (header-only, headless): `LogLevel` (`off`, `error`, `warn`, `info`, `debug`, `trace`), `LogField`/`LogValue`, `LogTime {tick, frame}`, `LogRecord`, `LogEntry`, and `Log`: a default level plus a level per category by the longest dotted prefix, `set_time()` stamps every record, `enabled(category, level)` before any formatting, `write_from()` builds a record only when it is written. Sinks behind `LogSink` (each with its own fixed level): `RingLogSink` (last N in memory, for tests and a fault dump), `JsonLinesLogSink` and `TextLogSink` over a borrowed `std::ostream`. `to_json_line()`, `to_text_line()`, `to_string(LogLevel)`, `parse_log_level()`. `write_events()` writes an `EventLog`'s events as records (the adapter; `EventLog` stays).
- The log is owned by the run and passed in, never global (D4). Own code, no logging library.
- The runtime's two `SDL_Log` calls are now warnings in `runtime.pacer` and `runtime.window`: `Runtime(title, width, height, Log *log = nullptr)` writes to the caller's log, or, without one, to a log of its own on stderr at `warn` (as before, the messages still reach a terminal). Header-only, so Runtime still does not link Simulation.
- `docs/workbench.md`, "Troubleshooting as an agent", started with the run log; linked from `.agents/README.md`'s routing table and the documentation index.

## Decisions

From the plan (#422): D4 (levels, categories per module, the tick on every line, JSON lines plus readable lines), D7 (compiled in, off until turned on: a log without sinks enables nothing, and `enabled()` rejects with one comparison against the most permissive category and sink level), D8 (mechanisms in Kinetra; flags, file names and folders in Lab).

| Decision | Choice | Why |
| --- | --- | --- |
| Header-only | `log.h` is inline, like `events.h` | Runtime does not link Simulation; it may include header-only simulation headers (as Experiment does with `random.h`) |
| Category levels | Longest dotted prefix wins (`simulation` covers `simulation.pipeline`, not `simulations`) | `--log-level simulation=debug` works without listing every category |
| Sink levels | Fixed per sink at construction | A file at `trace` beside stderr at `warn`; fixed keeps the cached ceiling of `enabled()` correct |
| Fields | `variant<bool, int64, uint64, double, string>`, nested under `"fields"` in JSON | Numbers stay numbers for readers; no clash with the record's own keys |
| Runtime without a log | Its own log, stderr text at `warn` | Keeps today's behavior for Lab, which passes none yet |

## Verification

Kinetra, code:

- `cmake --build --preset dev` (all targets) and `ctest --preset dev-fast -R '^kinetra_(events|log|launcher):'`: 88 tests passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 65 passed.
- clang-format `--dry-run --Werror` on the changed C++ files; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `log_tests.cpp`, `runtime.cpp`, `window.cpp`: clean.
- `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests`, `python3 -B tools/check_copies.py --base origin/main`: pass.
- Not done here: the bench (D7's cost measured in `kinetra_bench`) lives in Lab; it belongs to the Lab step.

## Review notes

- New test target `kinetra_log_tests` is in the impact table; the `log.h` row also builds `kinetra_launcher_tests`, because the runtime includes `log.h`.
- `Runtime`'s new parameter is defaulted, so Lab builds unchanged.
- Tester (22 tests in 41809f1): a readable line broke on a line break in the message, category or a key; fixed in 5f8f35e by escaping them as text values are. Not tested: that the runtime's two warnings reach a given log, because neither can be forced in a test window (VSync and the icon succeed there).

### For the next worker

The API the Lab step uses (all in `<kinetra/simulation/log.h>`, namespace `kinetra`):

- Own one `Log log(LogLevel::info);` per run (in the lab's run or session object; never global) and pass `Log &` down. Pass `&log` to `Runtime(title, width, height, &log)` so the runtime's warnings land in the same log.
- Sinks: `log.add_sink<JsonLinesLogSink>(file_stream /*, LogLevel::trace*/)` for `<data>/logs/<lab>-<seed>-<time>.jsonl` (the stream must outlive the log; it flushes after `error`); `log.add_sink<TextLogSink>(std::cerr, LogLevel::warn)`; `log.add_sink<RingLogSink>(n)` in tests. Sink levels are fixed at construction.
- `--log-level <category>=<level>`: `parse_log_level(text)` returns `std::optional<LogLevel>`; `log.set_level(category, level)` (throws `std::invalid_argument` on a malformed category) or `log.set_level(level)` for the default.
- Each tick: `log.set_time({tick, frame})`. Write: `log.info("evo.observatory", "started", {{"seed", seed}})`, `log.write_from(level, category, [&]{ return LogEntry{...}; })`, and `write_events(log, level, "i4sim.events", events.events().subspan(written), describe)` for an `EventLog`.
- Category names so far: `runtime.window`, `runtime.pacer`. Labs use `<lab>.<topic>` (`evo`, `i4sim`, `demo`, `dotio`); `simulation.<module>` is reserved for engine systems.
- JSON line keys, in order: `tick`, `frame`, `level`, `category`, `message`, `fields` (an object).
- D7's cost in `kinetra_bench` (log off and on) is not measured yet.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnJxq51VVUVoRDRnHr) · [tester](https://claude.ai/code/session_01PNJvEnvCt43Wrpm91piKzW) · [orchestrator](https://claude.ai/code/session_01PNJvEkKci9rwyVzQF4SpbU)

Effort: 44.7k tokens written (≈ 69 pages) · 14.1M read · $4.80 at 2026-12 prices, 11:45 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnJxq51VVUVoRDRnHr","role":"worker","written":44749,"read":14059295,"usd":4.80311566,"at":"2026-12-18T11:45:13Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
