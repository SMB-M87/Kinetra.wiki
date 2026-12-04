# fix(simulation): FlushExit::at_touch, a box move leaves a flush axis only at touching (Lab #244, step 8)

*Pull request [SMB-M87/Kinetra#187](https://github.com/SMB-M87/Kinetra/pull/187), merged 2026-12-04 from `fix/box-move-flush-leave`.*

Kinetra's part of step 8 of *Optimization 2: the numerical foundation* (SMB-M87/Kinetra-Lab#244): the flush-guard edge case of `clear_box_move` and `box_pair_time_of_impact` (#184), behind a new setting whose default keeps every result bit for bit.

## Problem

`clear_box_move(offset=(-138.549805, 138.499023), move=(0.600000024, 0.000341922569), extent=(138.5, 138.5), gap=0.0500000007, flush=0.00100000005)` returns the move unchanged. After it the boxes overlap 0.55 mm on x and 0.00064 mm on y: a contact.

- On y the box is 0.00098 mm inside touching, within `flush`, so `box_region` puts the region's edge on y where the box is (`src/simulation/physics.cpp`, `box_region`).
- y moves away by a hair, so the slab test (`box_entry`) leaves y at a share of 0: the box counts as outside the region (`enter = leave = 0`), and x, which enters at once, is not cut.
- `box_pair_time_of_impact` runs the same slab test on the relative move, so it has the same hole.

While testing the fix, a second hole of the same kind turned up: the slab test's tie. A box at the edge of its region on both axes that approaches on both enters both at a share of 0, and the tie cuts y. If the box is flush on y, x keeps its move and runs into the obstacle; if it is flush on both, either cut alone leaves the other axis deepening.

**Goals:** a mode in which a box that starts flush on an axis counts as overlapping there until the move takes it out to touching, so the other axis is cut where it enters; from a start that is not a contact, no overlap on both axes deeper than `flush` on one, at the end or on the way; the same for the pair, still a fixed point and order-free; scaling by powers of two bit for bit; the default and every existing result unchanged. **Non-goals:** turning it on in Lab; any other change to the box moves.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Setting | `enum class FlushExit { moving_away, at_touch }`, a last parameter of all four overloads, default `moving_away` | The fix changes cuts that i4sim's recordings pin. The free functions take no settings struct, and a defaulted enum keeps every call compiling and every result bit for bit. It names both behaviors, where a flag would not |
| When a flush axis is left | In the slab test, the far edge of a flush axis is touching (`extent`), not the box's own edge, at the share of the move where it gets there | This is the swept form of "left only once the distance is at least touching": if the other axis enters before that share, it is cut where it enters; if after, nothing is cut. A check of the end distance alone would miss an overlap in the middle of the move. Entering stays at the box's edge, so a flush box still comes no closer on its flush axis and still slides along the other |
| A tie at the edge of both regions | With `at_touch`: cut the axis that is not flush; for a box flush on both, cut both (`BoxEntry::Kind::flush_corner`) | Found by the property test (5 of 4,000 scenes). Cutting y alone let x run 2–5 units through the obstacle. Under `moving_away` the tie stays as it was |
| Pair | The same slab test on the relative move. A pair flush on both axes that approaches on both gets a share of 0 on both | A flush axis is entered at a share of 0 or not at all, so the fixed point's lowering of the share (`stays_out`) never sees one, and the pair stays a fixed point and order-free |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The reported case | `kinetra_box_moves`: `a clear box move that leaves a flush axis by less than its depth cuts the other at touch`: the exact input unchanged by default, x cut to 0 and y kept bit for bit with `at_touch`. The pair, with the second box at rest and with each taking half of x, on both overloads | Targeted |
| Leaving at touching, ties, corner | `a clear box move with FlushExit::at_touch leaves a flush axis at touching`: out to touching before x enters (kept), after it, by a quarter of the depth, or standing (x cut at 0.375); the tie with one flush axis and the corner flush on both, also as a pair; sliding along a face kept | Targeted |
| Property, one box | `… never ends overlapping deeper than flush`: 4,000 seeded scenes at two frames, half flush on one axis and moving by up to twice the flush on it. The swept move never passes a place that overlaps on both axes deeper than `flush` on one, and it stays out of the region as before. The default fails this in 248 scenes, so the run exercises the case | Targeted |
| Property, pair | The same for `box_pair_time_of_impact` (default fails in 186), plus the fixed point and the swapped order, bit for bit | Targeted |
| Powers of two | `kinetra_scaling_bodies` and `_relative`: `at_touch` on both overloads of both functions from flush scenes, at 2^-2, 2^3, 2^10, bit for bit | Targeted |
| Default unchanged | Every existing suite unchanged; `main` against this branch on 10 million random inputs | Full |
| Public API from outside | `tests/consumer/main.cpp` calls it with `FlushExit::at_touch` | CI |

## What and why

- **`physics.h`**: `FlushExit` with its contract. All four overloads take it last, defaulted to `moving_away`. The contracts of `clear_box_move` and `box_pair_time_of_impact` say what `at_touch` guarantees.
- **`physics.cpp`**: `box_entry` gives each axis a far edge `out`: the box's own edge, or touching on a flush axis under `at_touch`. The slab quotients are written per direction of the step; they are the same expressions as before the swap. The tie rule applies under `at_touch` only. An unknown `FlushExit` throws `std::invalid_argument`.
- **Tests**: as in the plan. **Docs**: `docs/engine/math-physics.md` (contract), `src/simulation/README.md` (*Box moves*: why `at_touch`, the tie, why a setting; the defaults invariant), `tests/README.md`.

Part of SMB-M87/Kinetra-Lab#244 (step 8). Does not close it.

## Verification

GCC 13.3, `dev` preset.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev` (every target, `KINETRA_WARNINGS`) | passed, no warnings |
| `ctest --preset dev -j4 -LE soak` | passed, 864 of 864 |
| `ctest --preset dev -R '^kinetra_(box_moves\|scaling_bodies\|scaling_bodies_relative):'` | passed, 51 of 51 |
| Default bit for bit: `clear_box_move` and `box_pair_time_of_impact`, both overloads each, built from `main` and from this branch, on 10,000,000 random inputs (scales 2^-8 to 2^16, 60 % flush or gap-band starts, zero steps, zero gap and flush) | 0 of 120,000,000 results differ; 1,645,932 moves cut |
| Failure evidence | Under `moving_away` the reported case ends in the overlap (`CHECK(overlaps_beyond(offset + move, …))`), and the property runs count 248 and 186 default scenes that end in it |
| `clang-format --dry-run --Werror` on the changed sources; `g++ -fsyntax-only` of the consumer | passed |
| `python3 tools/check_docs.py`, `check_test_input.py` | passed |
| `python3 tools/check_copies.py --term 'flush inside touching' --term FlushExit` | only the new mentions |
| CI (Ubuntu, Windows GCC and Clang, consumer) | see the checks |

## Review notes

- **The tie was found by the property test, not in the report.** It is the same hole, one step further: a box flush on y and at its gap on x, approaching on both. It is fixed only under `at_touch`; the default keeps its tie rule.
- **The fix is the swept form of the rule in the report.** "Left only once the distance at the end is at least touching" also cuts where the flush axis does get out, but only after the other axis entered. Without that, the boxes would overlap in the middle of the move.
- **Limit.** The guarantee is about overlap on both axes deeper than `flush`. A box that starts flush on both axes may end flush on both, never deeper. A start that already overlaps deeper than `flush` on one axis is a contact, which this function does not resolve; that is unchanged.
- **For Lab:** passing `FlushExit::at_touch` to `clear_box_move` (borders) and `box_pair_time_of_impact` (pairs) behind a switch of its own. Every recording stays unchanged with the switch off.

https://claude.ai/code/session_01PNJvEpDLJU71nMoBriz5Xf

---
_Generated by [Claude Code](https://claude.ai/code)_
