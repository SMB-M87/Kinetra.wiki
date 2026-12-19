# docs(physics): math and physics page from its raw comments (#440 step 4)

*Pull request [SMB-M87/Kinetra#508](https://github.com/SMB-M87/Kinetra/pull/508), merged 2026-12-19 from `docs/440-4-math-physics`.*

## What and why

Part of #440, step 4 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): `Engine-math-physics` redrawn from the comments removed from the physics and geometry headers, and the one home of geometry, box moves and the broad phase outside `World`.

- `Engine-math-physics` is rewritten as sections instead of one table of eight long rows: units and conventions, vector math, bodies (with handles and sleep), the update flow, the integration scheme, collision and queries, box moves, distance, penetration and time of impact, the broad phase (with the broad phase outside `World` and occupancy grids), and limits.
- From `Engine-simulation`, *Distance, penetration and time of impact*, *Broad phase outside World* and *Box moves* moved in (choice 2); one paragraph with links stays in their place. `moved/Simulation.md` points the three old anchors at the new page.
- The 10 raw files (1,062 `## Line` entries; the plan counted 1,072) and their 8 `raw/names.md` blocks (97 lines) are deleted.

## Decisions

Per raw file, what moved where and what was dropped:

- **`physics.h` (418):** body fields with units, defaults and ranges → *Bodies*; the `validate`, `ValidBody`, `regular_polygon`, `inner_radius`, `box_body`, `integrate`, `apply_body_impulse` and `store_state` contracts → *Bodies*; `BodyHandle` and the `World` member contracts (constructor, `insert`'s `std::length_error`, reference lifetimes, default handle) → a *Throws and edge cases* list under *indices and handles*; sleep → *Sleeping bodies*; `step`'s throws → *Physics update flow*; `world_step_substeps`, `world_step_position`, `integrate_velocity` → *Integration scheme*; `Contact`, `ContactSettings` (now a six-row table: default, model or guard, relative form), `collide`, `resolve_contact`, the sweeps, `RotationalSweep` → *Collision and queries*; `FlushExit`, `clear_box_move`, `box_pair_time_of_impact` → *Box moves*. Dropped: the private members (`Slot`, `Frozen`, the grids and their buffers) beyond what a caller sees, and the branch-free finiteness trick of `move_to`.
- **`physics.cpp` (180):** kept the whys a caller can observe: SAT and clipping, double interpolation, bounce suppression, the same contact-point velocities, the resting tolerance, the relative guard epsilons (8 and 64), the two-centers flush, the doubling lowering of `t` (at most 4 in 1.8 million cuts), the rotational re-sweep, swap-remove and slot retirement, the fixed index. Dropped: the pass plumbing (callables, templates) and `BoxEntry`'s states, which restate the code.
- **`geometry.h` (123) and `geometry.cpp` (93):** `ConvexShape` (capacity 128), `convex_hull`, `convex_shape`, `rounded`, `minkowski_sum`, `support`, `GeometrySettings`, the result structs and their edge cases, and a *Time of impact: throws and edge cases* list → *Distance, penetration and time of impact*; why double and EPA's 64-epsilon tolerance kept. Dropped: GJK's simplex reduction steps, the exact-sign sums and the hull algorithm.
- **`broad_phase.h` (95) and `.cpp` (34):** the four classes → *Broad phase outside World*, with a *WideQuery: throws and edge cases* list; the insertion budget (8 moves per box) and NaN handling kept. `SweptNeighbors` lives here, linked from *Guaranteed avoidance*.
- **`spatial_grid.h` (25) and `.cpp` (52):** contracts and limits → *Broad phase*; storage kinds summarized in one sentence with their why. Dropped: the floor, reciprocal and scan internals.
- **`collision_grid.h` (40) and `.cpp` (2):** → *Occupancy grids*.
- **`ChunkCache`:** the second copy on this page is removed; its home is `Engine-simulation` *Chunks around a view* (step 3's note).
- **Audit** (term b): a sonnet subagent compared the condensed raw (98 kB) and the cut `names.md` blocks with both pages, 140k tokens, 15 points. 13 were added in the second commit: `step` throwing at the first pass for a bad fixed box, no speed threshold in circle sweeps, depthless rotational contacts, `WideQuery::query` leaving `result` unchanged and `ids()`, `ShapeDistance` for rounded shapes, exact polygon distance, why double, `regular_polygon`'s defaults, `sweep_translation`'s settings throw, a turned fixed circle keeping the index, double interpolation, handles as values, idempotent sleep and wake. Two not added: `contains` being `noexcept` and `add`'s index matching `handle(index)` both restate the code.
- The heading *Public contracts* is gone. The other anchors that pages link to (`physics-update-flow`, `sleeping-bodies`, `integration-scheme`, `bodies-in-a-world-indices-and-handles`, `limits-and-verification`, `collision-and-queries`) stay.

## Verification

Risk level: Docs (wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main` at `64a5095`): all links resolve in 57 wiki pages, with no diagram or table failure. This step had no `.docs-baseline` line.
- `python3 -B tools/check_docs.py`: pass. `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- The page has 33 table rows of 207 lines, under a quarter, and no paragraph or bullet over 1,000 characters.
- *Physics update flow* checked against `World::step` in `src/simulation/physics.cpp`: validation, `freeze_sleepers`, per substep `integrate_forces`, `run_swept_events`, then six passes of `index` and `correct_overlaps`, then `Thaw`. The old diagram left out the sleepers and drew one narrow-phase loop where the code has six passes. It has 10 nodes now, all on an edge.
- Newcomer check (Agent, sonnet, wiki only): all three questions answered, in 2 tool calls and 82k tokens. Its remark: sleep is the caller's flag, not engine behavior. The page says this already.

## Review notes

### For the next worker

- Step 5 (navigation): `Engine-navigation` links `Engine-math-physics#integration-scheme`, which stays. `SweptNeighbors` and `world_step_position` are now on this page; *Guaranteed avoidance* in `Engine-simulation` links to them and keeps the solver.
- The audit cost 140k tokens on sonnet at 98 kB of condensed raw, more than step 3's 117k. Give it the condensed file and the cut `names.md` blocks only. It found 15 points, and 13 held.
- `Engine-simulation`'s header table still names `geometry.h`, `broad_phase.h` and the others in one line each. That is the index, not a second home.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkEMi9LDas1uYEj8Yu) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
