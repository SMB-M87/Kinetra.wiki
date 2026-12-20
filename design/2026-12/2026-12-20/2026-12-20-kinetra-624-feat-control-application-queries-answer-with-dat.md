# feat(control): application queries answer with data, and an outcome part

*Pull request [SMB-M87/Kinetra#624](https://github.com/SMB-M87/Kinetra/pull/624), merged 2026-12-20 from `feat/623-control-data-outcome-episodes`.*

## Problem

An agent that drives an application through the control channel cannot read the application's state, because `ControlCommand::run` returns nothing (gap G1 of SMB-M87/Kinetra-Lab#1191). It also cannot tell when a run ended or what it scored, so every lab would invent its own "round over" (gap G2). Step 1 of the two steps of #623.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How an application command answers with data | A second callable, `ControlCommand::query`, next to `run`; a command has exactly one of them | Lab's existing `{"name", run}` commands and its direct `found->run(words)` calls compile unchanged |
| What a query returns | `ControlValue`, a JSON tree (null, bool, signed, unsigned, double, string, `ControlArray`, `ControlObject` of `ControlField{key, value}`), written under `"data"`; a whole number is signed unless only unsigned holds it, and an object names each key once | Well-formed by construction, numbers written by `to_chars` as the log does, so the answer is the same on every platform; nested lists (enemies, bolts) fit |
| Is a query recorded | Never: a query is not passed to `executed` | A query reads; recording every `observe` of an agent would bloat records and replay nothing |
| How an agent in the process reads an answer | `parse_json` (a strict reader: 64 levels of nesting, reals in the classic locale, no repeated key) and `at`/`find`/`number`/`integer`/`boolean`/`text` | The plan runs the agent in the process through `ControlInterpreter`, with the lines a socket carries; parsing JSON is a mechanism, so it lives in Kinetra, not in each lab |
| The outcome part | `ControlTarget::outcome`, a `std::function<ControlOutcome()>`; `ControlOutcome{ended, reason, numbers}` with `OutcomeNumber{name, value}` in doubles | The episode runner of step 2 reads it typed, without the channel; numbers are named so a lab chooses its own scores, and doubles hold counts exactly up to 2^53 |
| The `outcome` command | A built-in, never recorded, answers `"ended"`, `"reason"` and `"numbers"` as an object; a run without the part, or one that names a number twice, answers with an error | One meaning for every lab; duplicate keys would make the JSON ambiguous |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A query answers with nested data and is read back in the process | `an application query answers with data and is never recorded` | Targeted |
| Exactly one of run or query; `outcome` is a built-in name | `an application command has exactly one of run or query` | Targeted |
| The outcome answers ended, reason and numbers; errors without the part and on a twice-named number | `the outcome command tells whether a run ended, why and what it scored` | Targeted |
| JSON written and read: escapes, surrogates, big unsigned, doubles, depth, every broken form | `a control value writes and reads JSON`, `a control value refuses broken JSON and the wrong type` | Targeted |
| Existing clients unchanged | Every other case of `kinetra_control` and `kinetra_record`; CI's `lab` job | Targeted |

## What and why

Closes nothing yet: part of #623 (step 1 of 2; step 2, the episode runner, closes it).

The new interface, and how Lab calls it:

- `ControlCommand::query`: `{.name = "observe", .query = [&](std::span<const std::string_view> words) -> kinetra::ControlValue { return kinetra::ControlObject{{"health", 3}, {"enemies", kinetra::ControlArray{...}}}; }}` answers `{"ok":true,"tick":T,"command":"observe","data":{"health":3,"enemies":[...]}}`.
- `ControlTarget::outcome`: `target.outcome = [&] { return kinetra::ControlOutcome{.ended = over, .reason = "died", .numbers = {{"seconds", s}}}; };` makes `outcome` answer `{"ok":true,"tick":T,"command":"outcome","ended":true,"reason":"died","numbers":{"seconds":12.5}}`.
- Reading in the process: `kinetra::parse_json(*interpreter.execute("observe")).at("data").at("health").integer()`.

## Verification

Risk level: Targeted (verify skill's table: the `control` row of `tools/verify/impact.md`).

- `cmake --build --preset dev --target kinetra_control_tests kinetra_record_tests` and `ctest --preset dev-fast -R '^kinetra_(control|record):'`: 95 of 95 passed on 10dbe79d (with the check's cases).
- `clang-format --dry-run --Werror` on the three changed files: clean. Clang strict syntax check (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`) of `tests/control_tests.cpp` and of `value.h` alone: clean.
- `python3 -B tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_comments.py`, `python3 -B -m unittest discover -s tools/tests`: clean.
- Not run here: the web build and libc++ (no emcc or libc++ in the container); CI's `web` and `windows` jobs cover them. The `web` job caught one: libc++'s `istringstream` refuses the subnormal `5e-324`, so reals are read with `strtod` at the locale's decimal point (bae88603); CI green on bae88603, `lab` job included.

## Review notes

Check: Targeted, 128803 tokens (Agent total), 5 findings (2 should-fix, 3 nits), all fixed in 10dbe79d ([review](https://github.com/SMB-M87/Kinetra/pull/624#issuecomment-7892784549), [reply](https://github.com/SMB-M87/Kinetra/pull/624#issuecomment-7892809488)).

### For the next worker

- `ControlValue`'s constructors are all defined after `ControlField`: Clang instantiates `std::vector<ControlField>` too early otherwise.
- Reading reals: `istringstream` fails on subnormals under libc++ (web), `from_chars` for doubles is not sure in every libc++; `strtod` with the locale's decimal point swapped in works on all three.
- Step 2 reads `ControlTarget::outcome` directly for the episode's end, not through the channel.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkNQ9pLt83C6yGj97H) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
