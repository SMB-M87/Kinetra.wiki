# feat(simulation): BoundsCache, OverlapSweep and WideQuery, a broad phase outside World

*Pull request [SMB-M87/Kinetra#140](https://github.com/SMB-M87/Kinetra/pull/140), merged 2026-12-02 from `feat/i4sim-mechanisms-1`.*

## What and why

The first slice of i4sim's rule-free mechanisms in Kinetra, made general, with i4sim's values as arguments. Refs #123. Refs SMB-M87/Kinetra-Lab#241 (step 3 of i4sim's lane). Kinetra only and additive; Lab adopts it in a follow-up.

A new header, [`kinetra/simulation/broad_phase.h`](https://github.com/SMB-M87/Kinetra/blob/feat/i4sim-mechanisms-1/include/kinetra/simulation/broad_phase.h), holds the broad phase of an application that moves its bodies itself, outside `World`:

| In Kinetra | From i4sim | What it returns |
| --- | --- | --- |
| `BoundsCache::of(id, body)` | `MoverBoxes` | The `Aabb` of `bounds(body)`, with its bits; remembered for a rotated box that did not move |
| `OverlapSweep::pairs(boxes)`, `OverlapPair` | `ContactResolver::overlapping_pairs` | Every pair of boxes that overlap, `first < second`, ascending: what a test of every pair finds |
| `WideQuery` (`covers`, `ids`, `candidates`, `query`, `clear`) | `BorderCandidates`, `candidates`, `borders_in`: the cached border query | What `SpatialGrid::query()` writes, from one query over the area grown by a slack; the slack is an argument |
| `SpatialGrid::bounds()` | `FloorPlan::border_boxes()` passed beside the index | The boxes of the last rebuild, by index |

Nothing existing changes behavior: `SpatialGrid` gains one accessor, `Kinetra::Simulation` one source file.

## Problem

i4sim's motion tick finds what its movers can touch with three hand-written mechanisms that hold no game rule ([Kinetra-Lab#301](https://github.com/SMB-M87/Kinetra-Lab/pull/301), branch `refactor/i4sim-motion-pipeline`):

- `ContactResolver::overlapping_pairs` (`labs/i4sim/src/simulation/contact_resolver.cpp`): the pairs of boxes that overlap, by a sweep over the boxes sorted by their left edge, with the order kept from tick to tick.
- `BorderCandidates`, `candidates` and `borders_in` (`detail/motion_geometry.{h,cpp}`): a `SpatialGrid` query over a square 32 mm wider than asked, kept until the area leaves it. This is the cached border query.
- `MoverBoxes` (same files): `kinetra::bounds()` per mover, remembered for rotated boxes that did not move.

They are engine topics (spatial queries), so by the [engine-or-application rule](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application) they belong in Kinetra, made general first, with i4sim's values as arguments. This is the engine half of step 3 of i4sim's lane ([decisions](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#i4sim)).

Goals:

- The three mechanisms exist in Kinetra under general names, with `///` contracts, each returning exactly what the plain computation returns (`bounds()`, a test of every pair, `SpatialGrid::query()`).
- No unit-bound value in them: i4sim's 32 mm slack is an argument.
- Engine tests of ordinary use, edges and invalid input, under translation and at another scale.
- Additive: nothing existing changes, so Lab keeps building at this pointer; Lab adopts in a follow-up with every golden line and the standard sweep unchanged.

Non-goals: the other mechanisms of step 3 (listed under *Remaining slices*), any change in Lab, and `World`'s own broad phase.

## Decisions

No open load-bearing decision: the [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions) settled that these move "generic with parameters, tested translated and at another scale". The choices below are the author's, inside that decision.

| Decision | Choice | Why |
| --- | --- | --- |
| Which mechanisms form the first slice | The three box queries of a tick: `overlapping_pairs`, the cached border query and `MoverBoxes` | They belong together as one broad phase (bounds, pairs among them, fixed boxes near each), and need the least: `math.h`, `spatial_grid.h` and `bounds()` of `physics.h`. The others need `WeightedGrid`, `Navigation`, the view or the debug menu |
| Where they live | One header, `kinetra/simulation/broad_phase.h`, with `src/simulation/broad_phase.cpp`, in `Kinetra::Simulation` | One concept in one place; a consumer of one of them pays for two small classes more. No new target |
| Names | `BoundsCache`, `OverlapSweep` (with `OverlapPair`), `WideQuery` | No mover, border or floor in the engine. `OverlapPair` and not `ContactPair`: boxes that overlap are candidates, not contacts |
| `OverlapSweep` and nonfinite boxes | It finds a NaN left edge itself and tests every pair then; i4sim's `finite_boxes` flag goes | A flag the caller must compute can be passed wrong. Only a NaN left edge breaks the sorted order: `Aabb::overlaps()` demands that the later box starts no later than the earlier one's right edge, which is all the sweep assumes, so infinite and inverted boxes are safe. Both paths return the pairs a test of every pair finds, so no result of i4sim changes |
| `OverlapSweep` on boxes far from last call's order | Past 8 moves per box the insertion sort hands over to `std::sort` | i4sim's movers move little, so it never paid the quadratic case; an engine mechanism must not hold one. The order of equal left edges changes no result, since the pairs are sorted at the end |
| `WideQuery`'s slack | An argument of each call, in world units | i4sim passes its 32 mm. Per call, so a cache is default-constructible in a vector, one per body |
| The boxes `WideQuery::query()` filters with | `SpatialGrid::bounds()`, a new accessor | i4sim passed the boxes beside the index, which a caller can pass wrong. The index holds them already |
| `WideQuery` on invalid input | `std::invalid_argument` for a slack that is negative or not finite, and for exactly the areas `SpatialGrid::query()` rejects; it keeps what it held | i4sim served an inverted area that lay inside the kept square, and dropped the kept square before the exact query could throw. i4sim's own areas are always valid, so no result changes |
| `BoundsCache` | Boxes only, as in i4sim; no `valid` flag | A new entry holds angle zero, which no box that reaches the comparison has, so the flag decided nothing (a mutation that ignored it passed every case) |
| `WideQuery` and a failed allocation | Nothing is kept | The index clears and refills the kept list, so a query that runs out of memory can leave part of another area's ids under the old area |

```mermaid
flowchart LR
    B["bodies of a tick"] --> C["BoundsCache::of(id, body)<br/>= bounds(body)"]
    C --> S["OverlapSweep::pairs(boxes)<br/>= every overlapping pair, ascending"]
    C --> W["WideQuery::query(index, area, slack)<br/>= index.query(area)"]
    S --> N["caller's narrow phase"]
    W --> N
    I["SpatialGrid of fixed boxes"] --> W
```

*Takeaway:* each step returns what the plain computation returns and only saves its cost; what touching means stays with the caller.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `BoundsCache::of` has the bits of `bounds()` for every shape, also an angle of -0 | `kinetra_broad_phase`: every shape twice, at two frames | Full |
| A rotated box that moves, grows or turns gets new bounds; ids are independent; `clear()` | Constructed cases, each field alone; a seeded run of 24 bodies over 60 ticks | Full |
| `OverlapSweep::pairs` is every overlapping pair, `first < second`, ascending; touching edges and corners count | Constructed case with the boxes listed against the sweep's order; none, one, a column with equal left edges | Full |
| The kept order never shows in a result | Seeded drift over 40 ticks; a sorted row, its mirror image, then sets of other sizes, each against a test of every pair | Full |
| A NaN, an infinite edge or an inverted box | Ten odd boxes between two overlapping ones, each against a test of every pair | Full |
| `WideQuery::query` writes what `index.query` writes, for the first area and those near it | A seeded walk through 6 boxes (the index's scan path) and 420 (its cells) | Full |
| The kept ids serve the areas inside the wider area, edges included, and the index is asked again outside it | Constructed case on the four sides; no slack | Full |
| A wider area the index rejects | An area of 300 × 300 cells with a slack of 20 | Full |
| Invalid slack or area throws and keeps the kept area, its ids and the caller's buffer | Five slacks, seven areas, among them an inverted one inside the kept area | Full |
| `clear()` after a rebuild | Rebuild over other boxes, clear, query | Full |
| `SpatialGrid::bounds()` | `kinetra_behavior`: many boxes, few, a rejected rebuild, none | Full |
| Each case fails when its rule is left out | A mutation per branch of the three contracts | Full |
| Translation and another scale | Every case but the odd boxes at `{{0, 0}, 1}` and `{{-4000, 2500}, 250}` | Full |
| An outside project can use the header | `tests/consumer/main.cpp` | Full (CI) |
| Lab's adoption changes no result | A trial adoption on Lab's branch, local only and not pushed: i4sim's goldens, pressure lines, its simulation suite and the standard sweep with `--events` against its recording | Reported under *Verification* |

## Verification

Local, Ubuntu 24.04, GCC, at head `c6ac7ac`:

| Command | Result | Note |
| --- | --- | --- |
| `cmake --preset dev && cmake --build --preset dev` | passed | No warning under `KINETRA_WARNINGS` |
| `ctest --preset dev` | passed | 604 of 604 cases; `kinetra_broad_phase` 17 cases, 38,800 assertions; `kinetra_behavior` with the new `SpatialGrid::bounds` case |
| `git ls-files -- '*.h' '*.cpp' ':(exclude)include/glad/**' ':(exclude)include/KHR/**' ':(exclude)third_party/**' \| xargs clang-format --dry-run --Werror` | passed | clang-format 23.1.5, CI's pinned version |
| `python3 tools/check_docs.py` | passed | All links resolve in 40 Markdown files |
| `python3 tools/check_test_input.py` | passed | |
| `python3 tools/check_copies.py --term 'Broad phase' --term 'spatial_grid.h'` | passed | Every hit read: each is the existing text or this change's; the module table of the root README lists a selection of headers and stays as it is |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, `./consumer` | passed | Exit 0, with the new broad-phase check |
| Pull request CI (`CI / checks`: Ubuntu `headless` and `ci`, Windows GCC and Clang, the consumer) | passed on `6460c2e`; **not run on the head** | Run [46922023739](https://github.com/SMB-M87/Kinetra/actions/runs/46922023739) is green on `6460c2e`, the accessor and the three mechanisms with their suite. GitHub started no run for the two later pushes (`70d0700`, then `c6ac7ac`): no check run or workflow run exists for either commit, more than ten minutes after each push, with nothing queued. On top of `6460c2e` they hold the docs, the consumer's new check, the `catch (...)` in `WideQuery::candidates`, the suite's `StringMaker` and comments in the header |

**The new cases detect a failure.** 23 mutations of the final source, one per branch of the contracts, each built and run against `kinetra_broad_phase`; every one fails at least one case, on the assertion meant for it:

| Mutation | Failing case |
| --- | --- |
| `BoundsCache` leaves the position, the half extents or the angle out of its comparison (three mutations) | *a rotated box that moves, grows or turns gets new bounds*, and the seeded run |
| `OverlapSweep` ignores a NaN left edge | *… takes a NaN, an infinite edge or an inverted box as a test of every pair does* |
| The budget stops the insertion sort without the full sort | *… after the boxes were rearranged*, *… over boxes that drift* |
| The walk stops at `<` instead of `<=` (touching on X) | *… reports the pairs that overlap or touch, ascending* |
| The pairs are not sorted, or not ordered `first < second` | Five cases |
| No slack check; an infinite slack accepted; no inverted check; inverted on Y accepted; the kept area dropped before the exact query can throw | *a wide query rejects an invalid slack or area and keeps what it held* |
| The fallback keeps the old area; the slack is ignored | *… asks for the area itself when the index rejects the wider one* |
| `query()` returns the superset; the kept ids are never served | *… serves the areas inside its wider area from the ids it kept* |
| `covers()` excludes an edge, ignores a side or ignores that nothing is kept; `clear()` does nothing | *… serves the areas inside …*, *… without slack …*, *a cleared wide query asks the index again* |

The 23rd, an insertion sort in descending order, fails only the odd-box case: on a descending order the walk never stops early, so it still tests every pair, only slower. An earlier run had a 24th, `BoundsCache` ignoring a `valid` flag, which passed every case: the flag decided nothing, and it is gone (*Decisions*).

**Lab's adoption changes no result (trial, local, not pushed).** On Lab's `refactor/i4sim-motion-pipeline` at `1aedbce`, Release, headless, `-DKINETRA_SOURCE_DIR=<this branch at 70d0700>` (the head adds comments only):

| Check | Lab as it is, on this Kinetra | With the adoption below |
| --- | --- | --- |
| `kinetra_i4sim_golden_tests` | 12 of 12 | 12 of 12 |
| `kinetra_i4sim_pressure_tests` | 20 of 20 | 20 of 20 |
| `kinetra_i4sim_tests` | 150 of 150 | 150 of 150 |
| `kinetra_i4sim_sweep labs/i4sim/sweeps/standard.json --output <dir> --events --recorded labs/i4sim/sweeps/standard.recording.csv` (400 runs, 163,474 events) | `Every run equals the recording` | `Every run equals the recording`; with `--compare <base dir>`: `Every run equals the earlier sweep's, but for the times` |
| The same sweep's time on an otherwise idle machine, four threads, one run each | 86.0 s (327.0 s of runs) | 86.3 s (329.0 s of runs) |

Not run: the `headless`, `ci`, `graphics` and Windows presets locally (CI runs them); Lab's contact soak suite, controller suite, graphics suite and motion benchmark on the trial adoption, and its Debug and Windows builds (Lab's adoption pull request runs them); no profile of the adopted tick.

## Review notes

The author's review of the final diff against `main`, by the workflow's review and the review checklist:

- **A kept area after a failed query.** The first version dropped the kept area before the exact query could throw, against "keeps what it held"; the exact query now runs first, and a mutation that swaps the two fails the invalid-input case. A failed allocation in the wider query drops the kept area (`70d0700`).
- **An inverted area.** `covers()` alone accepts one inside the kept area, and a slack can turn one into a valid wider area; `candidates()` and `query()` reject it up front. `covers()` stays three comparisons, since i4sim calls it inline per mover and tick, and says so in its contract.
- **A second path keeps a test on each** (checklist): the sweep's insertion sort (drifting boxes, a sorted row) and its full sort (the mirrored row, sets of other sizes); the index's scan of few boxes and its cells; a covered and an uncovered area; the wider area accepted and rejected.
- **Printable operands** (checklist): the suite gives doctest a `StringMaker` for its lists, so a failed comparison shows the pairs or ids.
- **Names.** No mover, border or floor in the header, the source or the suite. The simulation guide names i4sim once, as where the three come from, as it does for other mechanisms.
- **Contracts that read wider than the code.** Two sentences of the header, on which earlier box `BoundsCache` compares with and on when a failed allocation drops the kept area, were narrowed to what the code does (`c6ac7ac`).
- **Docs.** The simulation guide (concept, structure diagram, header table, a section with its flow, invariants, test table), the math and physics contract page, the test map, the targeted-tests table (also in the row of `physics.cpp` and `spatial_grid.cpp`, which the suite reads) and the consumer.

Remaining limits:

- `WideQuery` holds ids, not the index: after `SpatialGrid::rebuild()` the caller must call `clear()`. A revision counter on `SpatialGrid` would let it notice; left out, since i4sim's index never changes and it costs a field on every grid.
- `OverlapSweep` prunes along X only: boxes stacked above each other are all tested against each other, as in i4sim.
- `BoundsCache` remembers boxes only; a polygon's bounds are computed every time.
- The adopted tick's speed is one sweep each way, 0.6% apart, which is within what two runs of one build differ by; Lab's motion benchmark against its baseline is the measurement, in the adoption pull request.

Merge order: this pull request first; Lab's adoption follows the pointer. Not merged by the author: the coordinating session verifies and merges.

## Lab's adoption

One Lab pull request, after this one merges and the pointer has moved, on top of Kinetra-Lab#301. The trial above did exactly this, 24 lines in and 180 out:

1. **Pointer.** `external/Kinetra` at the merge commit of this pull request (or at this branch's head while it is in review).
2. **`detail/motion_geometry.h`.** Remove `MoverBoxes`, `BorderCandidates`, `candidates` and `borders_in`; keep `border_search_margin_mm` and move `border_slack_mm = 32` here from the source file, with its comment. Delete `src/simulation/motion_geometry.cpp` and its line in `labs/i4sim/CMakeLists.txt`.
3. **`detail/contact_resolver.h`.** Include `<kinetra/simulation/broad_phase.h>`; `MoverBoxes boxes_of_` becomes `kinetra::BoundsCache`, `std::vector<BorderCandidates> borders_` becomes `std::vector<kinetra::WideQuery>`, and `overlapping_pairs`, `sweep_order_` and `pairs_` become one `kinetra::OverlapSweep sweep_`.
4. **`contact_resolver.cpp`.** Delete `ContactResolver::overlapping_pairs` and the `finite_boxes` flag with its loop; `const auto pairs = sweep_.pairs(boxes);` (a span of `OverlapPair`, read through `.first` and `.second` as before). `borders_in(floor, borders_[mover], near.area(), ids_)` becomes `borders_[mover].query(floor.border_index(), near.area(), border_slack_mm, ids_)`. The inline `known.covers(area) ? known.ids : candidates(goals.floor, known, area, ids_)` becomes `known.covers(area) ? known.ids() : known.candidates(goals.floor.border_index(), area, border_slack_mm, ids_)`. `<numeric>` is no longer needed.
5. **`detail/neighbor_query.h`, `neighbor_query.cpp`.** The same two types; `borders_in(goals.floor, borders_[i], area, ids)` becomes `borders_[i].query(goals.floor.border_index(), area, border_slack_mm, ids)`.
6. **Optional.** `FloorPlan::border_boxes()` can return `border_index().bounds()` and `border_boxes_` can go once the index is built from a local list; the contact resolver still reads the boxes for its own test.
7. **Docs.** `labs/i4sim/README.md`: the file table's row of the motion tick (line 214 names `motion_geometry.cpp` and "the mover bounds and border candidates two of them share") and the `NeighborQuery` row ("each mover's border candidates"). No line of `tools/math_check/allowlist.txt` names these files.
8. **Verification.** Every golden and pressure line unchanged, `kinetra_i4sim_tests`, and the standard sweep with `--events --recorded labs/i4sim/sweeps/standard.recording.csv` ending in `Every run equals the recording`; the contact soak suite and the motion benchmark against its baseline, which the trial did not run.

Behavior that differs from i4sim's own code, none of it reachable from i4sim: an inverted area now throws instead of being served from the kept square; a NaN left edge alone, not any nonfinite edge, selects the test of every pair (both paths return the same pairs); boxes far from the last order are sorted by `std::sort` after eight moves per box.

## Remaining slices

In order, each a Kinetra pull request with Lab's adoption after it:

1. **Box moves** (`math.h`, `physics.h` only): `clear_move` (`safety_stop.cpp`), the part of a box's move that keeps a gap to another box, with the gap and the flush tolerance (0.05, 0.001 and 0.001 mm) as arguments; `box_over` (`traffic.cpp`), a box `Body` over an `Aabb`; and the box swept along a polyline (`Traffic::refuge_clear`, `make_way.cpp`, `goals.cpp`), `swept_box_overlaps` per leg behind `swept_box_bounds`.
2. **Routes on a `WeightedGrid`**: the route refinement for a rectangular footprint (`routing.cpp`: `shortest_clear_path` and `refine_route`, with the node cap of 256, the clearance and the corner margin of 3 mm as arguments) and `fitting_goal` (`simulation.cpp`). Needs `weighted_grid.h` and the swept box of slice 1.
3. **`Navigation`'s index cell derived from its resolution** (#122): `recover_route` plans in units of a quarter cell only to stay within `Navigation`'s query budget. This one changes how `Navigation` indexes, so it needs its own look at Demo's and Dotio's recordings, and i4sim dropping its scaling may be a replacement with a new recording.
4. **Presentation**: `LabelStack` (`world_view.cpp`), labels moved up until they are clear of the earlier ones, with its pixel sizes as arguments, and the menu rows that write through a setter (`controller.cpp`). They need the view and runtime layers and, for a drawn result, the graphics suite.

---
_Generated by [Claude Code](https://claude.ai/code)_
