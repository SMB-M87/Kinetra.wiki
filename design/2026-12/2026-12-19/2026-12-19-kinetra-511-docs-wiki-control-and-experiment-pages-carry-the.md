# docs(wiki): control and experiment pages carry their raw comments

*Pull request [SMB-M87/Kinetra#511](https://github.com/SMB-M87/Kinetra/pull/511), merged 2026-12-19 from `docs/440-7-control-experiment`.*

## What and why

Part of #440, step 7 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): control and experiment. The raw comments of `Kinetra::Control` and `Kinetra::Experiment` are on `Engine-control` and `Engine-experiment` now, and their 9 raw files and 6 `names.md` blocks are gone.

- **Engine-control:** the command table and answer format (they lived only in the removed `interpreter.h` comment the page pointed to), `ControlTarget`'s parts and lifetime, `execute` against `submit`/`drain`/`forget`, a new section *The socket* with the socket options' whys and a *Throws and edge cases* list in #506's form.
- **Engine-experiment:** *How it works* gets two diagrams (the comparison as a flow, CMA-ES's ask and tell as a sequence) and three sections: *The runner*, *The statistics* (every function's contract, the bootstrap's draw order, *Judging a candidate*) and *CMA-ES* (settings and ranges, the loop, the stop order, reflection, the why of each constant), each with *Throws and edge cases*.
- No paragraph on either page is over 1,000 characters; the experiment page's *Tests* paragraph was split per suite.

## Decisions

| Raw file | Moved to | Dropped, why |
| --- | --- | --- |
| `inc/control/interpreter.h` (66) | *How it works* (target, running a line), *Commands and answers* (table, answer and row format, input events) | Helper descriptions (`rest`, `row_keys`, `wait`): restate the code |
| `inc/control/socket.h` (29) | *The socket*: constructor, `receive`, `accepted`, `send`, `serve`, line rules, 64 KiB limit, throws | – |
| `src/control/socket.cpp` (11) | *Why the socket options* (`SO_REUSEADDR`, `SO_NOSIGPIPE`), the slow client in `send` | MinGW's `FIONBIO` cast: internal |
| `inc/experiment/runner.h` (39), `src/experiment/runner.cpp` (9) | *The runner*: matrix, filter, order, `run_parallel`, the first error and why the flag is read first, thread start failure, web | `chosen` helper: restates the code |
| `inc/experiment/statistics.h` (100), `src/experiment/statistics.cpp` (12) | *The statistics*: every function, defaults, ranges, absent results, draw order, why the input-order sums, correlation clamp, 2^24 limit | `ascending_order`, `resample` helpers: restate the code |
| `inc/experiment/cma_es.h` (90), `src/experiment/cma_es.cpp` (39) | *CMA-ES*: settings, loop, reporting, stop order, determinism, reflection, why of 10^14, 10^100, Jacobi (tolerance, sweeps, rotation root), CSA, h_σ, TolFun length | Private state layout (row-major C, B, D, condition kept, `(1 − c_σ)^(2g)`): internal |

**Audit (term b).** A subagent listed 8 facts it could not find. Added 5: a command runs between two ticks; CMA-ES's scope (a few to some tens of parameters); the update order; h_σ's short-path test with its start-up correction; nothing sent before `accepted()` belongs to the new client. Not added, as internal: MinGW's `FIONBIO` cast, the private matrix layout, the start-up correction's formula. No contradictions.

**Newcomer check (term c).** Two gaps, both answered in the second commit: how the statistics judge a candidate (*Judging a candidate*), and where a run's seed comes from. Also clarified: which path a socket client takes (`serve` → `submit`/`drain`), and "the next step's notes" in *Changing this module*.

## Verification

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki-7` (from a `main` checkout at `64a5095`): all links resolve in 57 wiki pages.
- `python3 -B -m unittest discover -s tools/tests`: 525 tests OK.
- No line of `.docs-baseline` belonged to this step's pages.
- Diagrams checked against the code: control's sequence against `serve()` in `src/control/socket.cpp` and `submit`/`drain` in `include/kinetra/control/interpreter.h` (unchanged, still right); the experiment flow against `runner.h` and `statistics.h`; the ask-and-tell sequence against `CmaEs` in `cma_es.h`.
- Risk level: Docs (docs-only, against `wiki`).

Size: 2 pages (+182/−12), 9 raw files consumed (395 comments), 6 `names.md` blocks.

## Review notes

Audit: 8 found, 5 added, 100k tokens (Agent total). Newcomer check: 85k tokens (Agent total, sonnet), 2 gaps, both fixed.

### For the next worker

- Step 8: the condensed raw (one line per comment plus its code line, `cond.py` pattern of #510) kept this step's audit at 100k; a step that reads its raw itself first and writes the pages before the audit gets a short list back.
- A page that says "the table in `<header>` is the one place" now points at a removed comment: grep the step's pages for such pointers (`one place`, `in the table of`).
- Step 6's note on Lab links to `Engine-simulation#guaranteed-avoidance`: not checked here, as Kinetra-Lab is not attached to this session; Kinetra's own pages have none.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpdW6yrEpuJk3ExPUz) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
