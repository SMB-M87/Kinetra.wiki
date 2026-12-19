# docs(wiki): suites per module and the tests' raw material triaged (#440 step 11)

*Pull request [SMB-M87/Kinetra#515](https://github.com/SMB-M87/Kinetra/pull/515), merged 2026-12-19 from `docs/440-11-tests`.*

## What and why

Part of #440 (step 11 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): tests). `Tools-tests`' *Test map* drops its 90-row table for a list of suites per module: each module page's *Tests* now says, per suite, which invariants it guards (one home), and `Tools-tests` keeps the map from module to suites, the `slow`/`graphics` labels, execution, the guards on the test run, the consumer and how to add a suite. The 83 raw files under `raw/comments/tests/` (3,563 comments) and the 54 `tests/` blocks of `raw/names.md` were triaged by decision 3 and deleted; `Tools-tests: table-page` leaves `.docs-baseline`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a suite's "what it covers" lives | The module page's *Tests*: `Engine-simulation` (51 suites as lists by area), `Engine-runtime-module` (sound, synthetic input, actions, touch controls, graphics), `Engine-ui` (UI kit suites, from `Engine-launcher-overlays`' table), `Engine-launcher-overlays` (launcher, settings, view suites), `Engine-control` and `Engine-experiment` unchanged | Decision 2: one home. The UI kit rows and the graphics row were on two pages (`Engine-launcher-overlays` and `Engine-ui`/`Engine-runtime-module`); now one, with a link from the other |
| Simulation's *Tests* | The area table becomes lists; the richer area texts (GJK, guaranteed avoidance, game search, integration) replace the test map's line for their suite; `kinetra_convergence`'s case list (2.8k characters) condensed to the invariants it pins | Lists instead of a table (decision 6); decision 3 keeps invariants, not case lists |
| Raw `tests/*_tests.cpp` (79 files) | Triaged: what a suite guards was already in the test map or the module pages; the audit's 47 gaps added (below); the why of single cases deleted | Decision 3 |
| Raw `tests/support/` (2 files) | Folder-name character set and why (`upload-artifact`, Windows `C:x`), the hash suffix, a write that removes only direct files → `Tools-tests` *Guards on the test run*; the rest is already on [evidence of a failed test](https://github.com/SMB-M87/Kinetra/wiki/Work-workbench#evidence-of-a-failed-test) | Plan: support goes to `Tools-tests` |
| Raw `tests/consumer/main.cpp` | The run of small cases (link dependency fails) and building session and input types without Lab → `Tools-tests` *External consumer* | Plan |
| Raw `scaling.h`, `guarantee_crowd.h`, `statistics_reference.py`, `web_smoke.cpp` | Scaling conventions (bits, -0, unscaled quantities) → `Engine-simulation` *Tests*; the reference's 17 digits → `Engine-experiment`; the web smoke touch line format → `Tools-tests` *Execution*; `guarantee_crowd.h` helpers dropped (helper descriptions) | Decision 3 |
| Audit items dropped (2) | `convergence_tests.cpp` L458 (the tolerance of one comparison) and `simulation_tests.cpp` L2219 (`validate()` without a branch per field: the why of one case its name carries) | Term (b) |
| Two rules to `Tools-testing` *Writing a doctest suite* | A math input read through `volatile`; `expected_failures(1)` rather than `should_fail` for a failure on purpose | Rules for every suite, not one module's invariant |
| Paragraphs over 1,000 characters | Split on every page touched (`Tools-tests`, `Engine-ui` ×2 of step 10's text, `Engine-runtime-module`) | Orchestrator's term |

**Audit (term b):** four subagents over the compacted raw files (one line per comment block, plus the `NAMES:` lines), 494,408 tokens in all (119,617 · 112,944 · 125,200 · 136,647), returned 47 items not found on a page; 45 added (13 bullets of *Ranges and conventions the suites pin* in `Engine-simulation`, 2 sentences each in `Engine-experiment`, `Engine-runtime-module`, `Engine-launcher-overlays`, 1 in `Engine-ui`, 2 rules in `Tools-testing`, 4 in `Tools-tests`; 2 failure-artefact items were already on `Work-workbench`), 2 dropped as above.

## Verification

- `python3 -B tools/check_docs.py --wiki /home/user/Kinetra-wiki` (from `main` at `64a5095`): `All links resolve in 58 wiki pages`, no baseline failure with `Tools-tests: table-page` removed.
- `python3 -B tools/check_docs.py --pages /home/user/Kinetra-wiki .`: `All links resolve in 26 Markdown files`.
- `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams: `Tools-tests` *Execution* (6 nodes) against `CMakeLists.txt` (the `KINETRA_BUILD_RUNTIME` block holds launcher, sound, settings view, UI widgets, explain and touch controls; the graphics suite under `KINETRA_TEST_GRAPHICS`) and `cmake/KinetraTesting.cmake` (`unit` plus `LABELS`); the runtime node was corrected from "launcher and settings" to the six suites. `Tools-testing` *Test kinds* (5 nodes): conceptual, unchanged. Labels checked against `CMakePresets.json` (`dev-fast` and `web` exclude `graphics|soak|slow`; only `kinetra_avoidance_guarantee_property` is `slow`, timeout 600).
- Newcomer check (term c, Agent with model sonnet, **76,171 tokens**): Q2 (consumer) answered; Q1 and Q3 *partly*, because the agent stayed on `Tools-tests` and did not open the module pages' *Tests* it links to, and did not find `Tools-verify-impact` as a file (the page is published from `main`'s `tools/verify/impact.md`; `check_docs.py` resolves it). No contradiction found.
- Risk level: Docs (docs-only, against `wiki`).

## Review notes

### For the next worker

- The heading stays *Test map*, because `main`'s `tools/verify/impact.md` links `Tools-tests#test-map` twice (lines 11 and 79) and `check_docs.py --pages` fails on a missing anchor; a first push named it *Suites per module* and CI caught it. Step 12: `--pages` is the check that catches a wiki anchor `main` links; run it locally (`check_docs.py --pages <wiki worktree> .`).
- `kinetra_debug_steer` was in no test map row before; it now sits under launcher and overlays, where its line already was.
- Compacting the raw to one line per comment block plus the `names.md` lines (255 kB for 83 files) and handing four sonnet subagents a quarter each kept my own context small; each audit cost 113k–137k tokens.
- Rename candidates: none. Missing picture: none.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpyZMF8oRAi6miskiS) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge

https://claude.ai/code/session_01PNJvEpyZMF8oRAi6miskiS

---
_Generated by [Claude Code](https://claude.ai/code)_
