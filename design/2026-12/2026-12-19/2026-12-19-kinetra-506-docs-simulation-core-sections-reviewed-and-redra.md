# docs(simulation): core sections reviewed and redrawn (#440 step 2)

*Pull request [SMB-M87/Kinetra#506](https://github.com/SMB-M87/Kinetra/pull/506), merged 2026-12-19 from `docs/440-2-simulation-core`.*

## What and why

Part of #440, step 2 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the core sections of `Engine-simulation`, reviewed and redrawn, with the removed comments of the core simulation headers put on the pages.

- *Structure*: the 42-node flowchart (with four loose nodes) is split into four diagrams of 11, 12, 11 and 11 nodes, one per area (geometry and bodies, search and planning, navigation and coordination, core of a tick and diagnostics). Each arrow now consistently means "includes". The text under each diagram names the headers that include no other simulation header.
- *How it works*: a new *Points near each other* (`PointIndex`, `proximity_clusters`). *Tick pipeline* gains *Order and visibility within a tick* and what a clock does after a stall. *Diagnostics* gains *The record's contract*. *State machines, events and contacts*, *A field of values*, *Chunks around a view* and *A body with a heading* gain their headers' contracts.
- *Invariants*: a new *Same seed, same run* (random values, portable math, exact hashing, and what breaks it). The footprint is defined where its open point stands.
- The raw files of step 2 are deleted (25 files, 1,260 comments), along with their 17 blocks in `raw/names.md`. The two `Engine-simulation` lines are removed from `.docs-baseline`.

## Decisions

Per raw file, what moved where. "Restates the code" means a getter, a constructor that takes its argument, or a comment that repeats a signature; those were dropped.

| Raw file | Moved to | Dropped, and why |
| --- | --- | --- |
| `cell_grid.h` (77) | *A field of values*: layout, cell count, 2^24 cap, throws, neighbors, slices, scratch, precondition | Getters, `at`, `fill`, `all` (restate the code). `spread_quarter` and its overflow bound were already on the page |
| `chunk_cache.h` (61) | *Chunks around a view*: chunk coordinates, edge rule, `range`, `within`, the generator's determinism, failure cases, threads | Getters, `clear`, the int-limit internals (restate the code) |
| `clock.h` (100) | [Runtime, sessions and timing](Engine-runtime#sessions-and-timing) (the clocks' home): new *Clock details*. A pointer plus the why of the stall on *Tick pipeline* | The backlog, `TickClock`, `RunClock`, `TickBudget` and `ticks_in` basics already stood there. Getters and the `store_state` boilerplate went to *snapshots* |
| `clusters.h` (30), `clusters.cpp` (19) | *Points near each other* | Union-find internals beyond "by size with path compression" |
| `contacts.h` (28), `contacts.cpp` (5) | *State machines, events and contacts* | Getters (restate the code) |
| `detail/footprint.h` (6) | *Open points*, the footprint bullet | — |
| `detail/portable_math.h` (35) | *Same seed, same run* | The fdlibm series derivation and coefficient comments (the algorithm is named, with its error bound) |
| `diagnostic_record.h` (141) | *Diagnostics*: *The record's contract*; the sequence fixed | Per-function restatements of the class comment, accessors |
| `events.h` (24) | *State machines, events and contacts*; visibility in *Tick pipeline* | Accessors |
| `exact_text.h` (16) | Already on [troubleshooting](Work-workbench#fingerprints-and-snapshots); the quiet-NaN caveat is now in *Same seed, same run* | The per-function readers and writers |
| `fingerprint.h` (25) | *Same seed, same run* (byte layout, −0, text length, not cryptographic) | `Fingerprinted` and `first_difference`, already on troubleshooting |
| `heading_body.h` (47), `heading_body.cpp` (13) | *A body with a heading*: units, slip, infinite turn, validation, `dt` of zero | The three-step update and the reasons for the implicit steps were already there |
| `log.h` (89) | [Troubleshooting, run log](Work-workbench#the-run-log): field types, `char`, `null`, text lines, flushing, borrowed streams, ring drops, threads, `--log-level` | JSON escaping internals, `update_ceiling`, and levels, categories and sinks, which were already there |
| `math.h` (210) | [Math and physics, public contracts](Engine-math-physics#public-contracts): a list of what a caller relies on (`==`, rounding of the float functions, `advance`'s carry, `wrapped_angle`, `Aabb`, `polyline_within`, guards, `orient2d` preconditions) | Vector operators and one-line geometry (restate the code). `lead_angle`, `intercept_time`, `Relaxation`, `ToleranceMode` and the exact predicates were already on that page or this one |
| `pipeline.h` (77) | *Tick pipeline*: order, off systems, throws, by-value systems, `Every`, hooks, `SystemTimes` | Accessors, constructors |
| `point_index.h` (38), `point_index.cpp` (18) | *Points near each other* | The cell-walk and counting-sort internals |
| `random.h` (35) | *Same seed, same run* | The constants' comments (`2^24`, `2^31`) |
| `snapshot.h` (57) | Already on troubleshooting | Accessors and hook plumbing |
| `state_machine.h` (71), `state.cpp` (11) | *State machines, events and contacts*: change order, exceptions, nothrow moves, memory, a change during a visit | `Depth`, `VisitScope`, `settle` (implementation) |
| `state_text.h` (27) | Troubleshooting: list lines and the count limit | The per-operator comments |

**Added after the orchestrator's audit (fourth commit).** All 15 points were checked against the raw files and held, so each went in, as a "Throws and edge cases" list under its section:

- `point_index`, `clusters` → *Points near each other*
- `cell_grid` (`slice` bounds and the 2^32 × 2^24 < 2^64 reason, `out_of_range` accessors) → *A field of values*
- `chunk_cache` (`ChunkRange::count`, constructor and `range` throws) → *Chunks around a view*
- `pipeline` (`out_of_range`, a hook's `start()` with every system off, `Every` N ≥ 1, `SystemTimes`) → *Tick pipeline*
- `diagnostic_record` (empty selection, null `forces`/`aids`, `DiagnosticSlot`) → *Diagnostics*
- `heading_body` (zero drag, zero turn time, nonnegative limits, negative thrust) → *A body with a heading*
- `state_machine` (`Memory` and the member `memory`) → *State machines, events and contacts*
- `random` (`uniform_between`), `portable_math` (edge values), `fingerprint` (offset basis, `first_difference`) → *Same seed, same run*
- `clock` (`TickBudget` quarter step and its why, throws, zero average) → Runtime, *Clock details*
- `math` (`exp` above 88.7, empty polylines; `normalized` of zero already stood there) → Math and physics
- `log` (`set_level` throws, `a.b` vs `a.bc`, ring capacity and `clear`, JSON key order and repeated fields), `snapshot` (kind alphabet and throws, `FingerprintHook` nullopt and `out_of_range`), `state_text` (enumeration bound, `end_line`), and from `state.cpp` what `ContactTracker` and `WeightedGrid` store → Troubleshooting

The five `.cpp` raw files (66 comments) were rechecked as well. The cell widening, the reach margin, the double reach and centers, the stable tie order, the sorted-input check, the kept buffers and the implicit steps already stood on the page from the first pass. `state.cpp`'s stored-state rules were added above. What remains dropped is internals: the union-find path, the counting sorts and the bit-set query.

Paragraphs over 1,000 characters in this step's sections are split at sentence boundaries. The same applies to the two clock paragraphs of `Engine-runtime` and the stored-state bullet of `Work-workbench`. Long paragraphs that remain belong to steps 3–6 and 8.

More than half of the 1,260 raw lines were dropped, because most are accessor and operator comments that restate the code, and about a fifth were already on a page (the clocks, the log, snapshots).

## Verification

Risk level: Docs (wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main` at `64a5095`): all links resolve in 57 wiki pages, with no diagram or table failure after the two baseline lines were removed. `parse_mermaid` reports 11, 12, 11 and 11 nodes for the four new diagrams, all on an edge.
- `python3 -B tools/check_docs.py`: pass. `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams checked against the code:
  - The four *Structure* diagrams against every `#include "kinetra/simulation/…"` line in `include/kinetra/simulation/*.h` and `detail/*.h`. The old diagram drew `Diag --> Pipe` as "includes" but `Math --> Grid` as "is included by"; all arrows now mean "includes". `pursuit_game.h → retrograde.h` is dotted, since it is a concept and not an include.
  - *Diagnostics* sequence against `include/kinetra/simulation/diagnostic_record.h` (`begin(bodies, DiagnosticInputs)`, `start_aids`, `set_forces`, `needs_refill`, `restart`) and `RefillDiagnostics::run`.
- Newcomer check (Agent, sonnet, wiki only): all three questions "answered", in 4 tool calls and 79k tokens. Its one remark, that `Engine-simulation` itself said nothing about the clock after a stall, is fixed in the third commit.

## Review notes

Size: 4 pages (`Engine-simulation`, `Engine-runtime`, `Engine-math-physics`, `Work-workbench`), plus `raw/names.md` and `.docs-baseline`. 207 lines added and 90 removed on the pages; 10,370 lines deleted overall. 25 raw files removed (1,260 comments).

The commits carry the manager's session in their `Claude-Session` trailer instead of this worker's (`session_01PNJvEoEGpbj9bfbXT9CMww`). The history is pushed, so it stays.

### For the next worker

- Step 3 (search and planning): the *Search and planning* diagram is yours now. It has 12 nodes, so it is at the limit: add none without splitting it. `assignment.h` and `retrograde.h` include no simulation header, so `retrograde.h` hangs on a dotted "is a RetrogradeGame" edge and `assignment.h` is named only in the text.
- Condense the raw files first: one line per comment group with its `Before:` line, about 110 kB for 1,260 comments. A short Python regex over `## Line N`, then ```` (.*?) ```` and `Before:`, does it; it over `## Line N` blocks misses the last `// namespace` entry of each file, which is harmless.
- Many contracts of a step's headers already stand on another page (clocks on `Engine-runtime`, the log and snapshots on `Work-workbench`, `math.h` on `Engine-math-physics`). Grep the identifiers across `engine/` and `way-of-working/` before writing, and add only what is missing to that home.
- The newcomer check costs about 80k tokens even at 4 tool calls, like step 1's: the 90k cap holds, but 50k does not.
- For step 4: the `ChunkCache` contract stands on both `Engine-math-physics` (*Collision and queries*) and *Chunks around a view* here. Keep one home and link from the other.
- Rename candidates: none found. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoEGpbj9bfbXT9CMww) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
