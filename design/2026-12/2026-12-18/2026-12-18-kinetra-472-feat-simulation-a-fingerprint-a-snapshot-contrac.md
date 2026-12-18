# feat(simulation): a fingerprint, a snapshot contract, mechanism state and a fault dump

*Pull request [SMB-M87/Kinetra#472](https://github.com/SMB-M87/Kinetra/pull/472), merged 2026-12-18 from `feat/426-fingerprint-snapshot`.*

## Problem

Step 5 of the plan in #422: every lab needs a fingerprint of its state and a snapshot it can store and restore, and a run that throws should leave a record of what led up to it. The fingerprint lived in Lab's test helpers, and the engine had no contract for a stored state.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Fingerprint | FNV-1a 64-bit over 8 little-endian bytes per value; a string is its length, then its bytes | Moved unchanged from Lab's tests, so every recorded golden fingerprint stays valid |
| Snapshot contract | `concept Snapshot<T, Rules...>`: `store(ostream)`, `fingerprint()`, and `T::restored(istream, rules...)` returning `T` or `std::unique_ptr<T>` | A lab whose state cannot move (Dotio, Demo) restores behind a pointer |
| Header | One line, `kinetra-snapshot 1 <kind> <version> tick <tick> fingerprint <16 hex>` | Readable, and the restore checks the fingerprint against it |
| Fault dump | `write_fault` writes the ring log's records as JSON lines, a `simulation.fault` error record, and the snapshot | The last thousand records plus a state to replay |
| Fingerprint per system | `FingerprintHook`, a `PipelineHook`; the pipeline calls an optional `hook.start()` at each run | The hook must know a run began even when system 0 is off |
| Exact numbers | `exact_text.h`: floats and doubles as 16 hex digits of their bits | A stored state restores bit for bit; it sits in Kinetra because Lab's logic may not include `labs/shared` text helpers |
| A full store, never a replay (D5, the user's choice) | Every mechanism a lab holds gets `store_state(StateWriter &) const` and `restore_state(StateReader &)`; plain structs (`Body`, `SteeringForces`) get free functions | A lab restores into an object built with the same rules, so only what changes while running is stored; replay to a tick is #427's |
| State text | `state_text.h`: one tagged line of exact words per record, `StateReader` checks every tag, count and enumerator | Readable in a diff, and a wrong or truncated state throws instead of restoring something else |
| Mechanisms covered | `ContactTracker`, `PassingCoordinator`, `MakeWay`, `RightOfWay`, `StallDetector`, `ProgressWindows`, `RouteFollower`, `TrafficGate`, `WeightedGrid`, `FixedClock`, `TickClock`, `RunClock`, `Body`, `SteeringForces` | What i4sim holds; Demo's and Dotio's needs come with their pair |
| Left out | `BoundsCache` and `OverlapSweep` (caches whose results never depend on earlier calls), `RefillDiagnostics` (refilled each run), `EventLog` (no decision reads it) | Not state: a run goes on the same without them |
| NaN payloads | Exact text keeps quiet NaN payloads and signs; a signaling NaN may come back quiet on WebAssembly | The web build quieted the tester's signaling NaN |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Fingerprint orders and widths | `kinetra_snapshot` | Targeted |
| A header round-trips; a wrong kind, version or line throws | `kinetra_snapshot` | Targeted |
| A toy state stores, restores and keeps its fingerprint; a moved one restores behind `unique_ptr` | `kinetra_snapshot` (concept checks at compile time) | Targeted |
| The hook fingerprints after each enabled system and forgets at `start()` | `kinetra_snapshot`, `kinetra_pipeline` | Targeted |
| A fault leaves the ring's records, the error record and a snapshot | `kinetra_snapshot` | Targeted |
| Exact text round-trips quiet NaN payloads, infinities and negative zero | `kinetra_snapshot` | Targeted |
| State text round-trips and refuses a wrong tag, count, enumerator or trailing word | `kinetra_state` | Targeted |
| Each mechanism, driven, stored, restored into a fresh one and driven on, gives the same outputs and the same store text | `kinetra_state` (each restored field mutated away fails a case) | Targeted |

## What and why

Part of #426

Adds `fingerprint.h`, `snapshot.h`, `exact_text.h` and `state_text.h` to the simulation module, gives every mechanism i4sim holds its `store_state`/`restore_state`, and `Pipeline::run` calls an optional `hook.start()`. Lab's SMB-M87/Kinetra-Lab#1045 stores Evo and i4sim with them; Demo and Dotio follow in a second pair.

## Verification

- Full dev build and `ctest --preset dev-fast`: 1508/1508 passed (before merging main); `kinetra_state` 12 cases, 459 assertions.
- Lab's full `ctest --preset dev-fast` and `ctest --preset graphics` on this branch: see Lab#1045.
- clang-format `--dry-run --Werror` on the changed files: clean.
- `python3 -B -m unittest discover -s tools/tests`: 372 OK. `tools/check_docs.py`, `tools/check_copies.py --base origin/main`: clean.

## Review notes

The `unique_ptr` form of `restored` exists only because Dotio's and Demo's `Application` hold references into themselves.

### For the next worker

- The header's format is `kinetra-snapshot 1 <kind> <version> tick <tick> fingerprint <16 hex>`; `snapshot_header_version` is the `1`, the lab's own version is `<version>`.
- A new test target must also go into the core `simulation` row of `tools/verify/impact.md` when it includes `math.h`: `test_impact_table` fails otherwise.
- A `.cpp` without a header of its own name counts, for that test, as the implementation of its first include: `src/simulation/state.cpp` includes `state_text.h` first, or every suite reaching `clock.h` would need every mechanism's row.
- Demo's and Dotio's pair adds `store_state` to the mechanisms they hold in the same way; a mechanism's tag words start with its own prefix (`passing.`, `stall.`, `row.`).

Sessions: [worker](https://claude.ai/code/session_01PNJvEpRdENkm5TCKbdNtGU) · [tester](https://claude.ai/code/session_01PNJvEoiAsKQJaCLFyDBXQt) (first scope) · [tester](https://claude.ai/code/session_01PNJvEpULCAGniUVWn8vPs4) · [reviewer](https://claude.ai/code/session_01PNJvEouHrLAeQAvo9a4ydR) · [orchestrator](https://claude.ai/code/session_01PNJvEoTChtJyKwaVJ92ho4)

Effort: 305.0k tokens written (≈ 469 pages) · 112.6M read · $33.60 at 2026-12 prices, 19:56 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpRdENkm5TCKbdNtGU","role":"worker","written":304986,"read":112605664,"usd":33.6027311,"model":"opus","at":"2026-12-18T19:56:00Z"} -->

https://claude.ai/code/session_01PNJvEpRdENkm5TCKbdNtGU

---
_Generated by [Claude Code](https://claude.ai/code)_
