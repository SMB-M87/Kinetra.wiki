# feat(simulation): box_pair_time_of_impact, the time of impact of two moving boxes

*Pull request [SMB-M87/Kinetra#184](https://github.com/SMB-M87/Kinetra/pull/184), merged 2026-12-04 from `feat/box-pair-time-of-impact`.*

Kinetra's part of step 8 of *Optimization 2: the numerical foundation* (SMB-M87/Kinetra-Lab#244), per the accepted [design](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#exact-time-of-impact-in-safety-stop) and its [D6](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-03-optimization-numerical-foundation#d6-safety-stop-at-the-time-of-impact). Lab's part, SAFETY STOP as a phase behind `pairTimeOfImpact`, follows in Kinetra-Lab.

## Problem

i4sim's SAFETY STOP cuts one mover's move against each neighbor where it stands now, mover after mover (S3 of the design). The time of impact of a pair's relative move is exact and order-free, and the design gives it to Kinetra as geometry: `box_pair_time_of_impact`. The diagnosis of Kinetra-Lab#397 measured a prototype of it: it closed 99.8 % of Reciprocal's cut gap between 200 and 1600 steps per second, but it cut a pair's whole move to the time of impact, which drops the slide along a face. Improved's movers then blocked each other (SAFETY STOP 40,142 mover-seconds at 200 against 1,189 on main) and one run overlapped (`improved-s3`, 1600, `8640x4800`, seed 25).

Goals: a function that cuts both moves of a pair at their time of impact **on the component that causes the contact only**, so sliding survives; no overlap after the step; a result that settles when a caller cuts pairs in rounds; order-free; scale by powers of two bit for bit; every existing result unchanged. Non-goals: SAFETY STOP itself, its rounds and borders (Lab), and any change of a default.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What is cut | `clear_box_move` on the relative move `move_a - move_b` finds the axis the pair enters last and the share `t` before it; both boxes' components on that axis become `t` times their own, both other components are kept | The pair stops at the gap at the time of impact on the contact axis and slides along the other, as `clear_box_move` lets one box slide. The prototype's whole-move cut is what blocked Improved |
| Both boxes, also a leader | Both boxes get the same share, also when one only flees (a fast follower behind a slow leader: both stop at the shared time) | D6 as settled: a time is the same for both, so no box order decides. Flagged below for Lab's measurements |
| Inside the region on both axes | Both components on the axis of least overlap become zero where the relative move approaches | `clear_box_move`'s rule for one box, applied to the pair |
| A fixed point | Where the two rounded products would still enter the region, `t` is lowered by a unit in the last place, then by twice the last step, until `clear_box_move`'s own slab test finds the result clear; 0 at most, which is always clear | Without it a result passed back in is cut again by a rounding and rounds never settle (the prototype needed "within a ten-thousandth counts as clear"). Doubling: at most 4 steps in 1.8 million random cuts; one ulp at a time once needed more than 10 |
| No Kinetra setting | The function is new and nothing in Kinetra calls it, so no default can change; the switch is Lab's `pairTimeOfImpact`, off by default | The plan's rule that each behavior change lands switched off is met where the behavior changes |
| API | `BoxPairMoves box_pair_time_of_impact(offset, move_a, move_b, extent, gap, flush)` and an overload on both centers that derives `flush` like `clear_box_move`'s | The same shape as `clear_box_move`, so Lab passes the same gap and flush |

## Test plan

| Goal | Check | Level |
| --- | --- | --- |
| Head-on: both stop at the gap | `kinetra_box_moves`: equal and unequal speeds and a chase end with the centers 2.125 apart on x, each box after the same share | Targeted |
| Glancing: the axis entered last is cut | A corner case cuts both y components to 0.75 and keeps both x bit for bit; with the second box at rest it is `clear_box_move`'s result | Targeted |
| Sliding survives | At the gap's edge, inside the flush and from the other side, pressing on x while passing on y: x zero, y bit for bit; sliding alone kept bit for bit | Targeted |
| No overlap, fixed point, order-free | A seeded run of 4,000 scenes at two frames: shares in [0, 1] on one axis at most and the same for both boxes, the relative move does not cross the region, the result passed back in comes back bit for bit, swapping the boxes swaps it bit for bit, a box at rest matches `clear_box_move` | Targeted |
| Step independence | A closing, sliding pair stepped at 200 and 1600 steps per second (at the origin and 65,536 out) ends at the gap and slid 4 mm at both, within 0.01 mm | Targeted |
| Powers of two | `kinetra_scaling_bodies` and `_relative`: head-on, glancing and sliding pairs on both overloads at 2^-2, 2^3, 2^10, bit for bit | Targeted |
| Existing results unchanged | The full `dev` suite; `clear_box_move` before and after the refactor on 10 million random inputs | Full |
| Public API from outside | `tests/consumer/main.cpp` calls it | CI |

## What and why

- **`physics.h` / `physics.cpp`**: `BoxPairMoves` and both overloads of `box_pair_time_of_impact`, with the contract in `///`. A refactor commit first splits `clear_box_move`'s region and slab test into helpers (`box_region`, `box_entry`) and the derived flush into `centers_flush`, results unchanged.
- **Tests**: seven cases in `box_move_tests.cpp`, the pair in the box-move scaling case, a call in the external consumer.
- **Docs**: `docs/engine/math-physics.md` (contract), `src/simulation/README.md` (*Box moves*: why only one component, why both boxes, why a fixed point; the guard list and the power-of-two relation), `tests/README.md`.

Part of SMB-M87/Kinetra-Lab#244 (step 8, Kinetra's half). Does not close it.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev -j4 -LE soak`: **844 of 844 passed**.
- `ctest --preset dev -R '^kinetra_(box_moves|scaling_bodies|scaling_bodies_relative):'` after the last change: 47 of 47 passed.
- `clear_box_move` bit for bit: the version on `main` and the refactored one compared on 10,000,000 random inputs (scales 2^-8 to 2^16, flush starts, zero steps, zero gap and flush): 0 differ.
- Share lowering: 20 million random pairs, 1.8 million cut; steps needed 0: 1,631,593, 1: 199,089, 2: 1,611, 3: 49, 4: 6, none fell to 0.
- `clang-format --dry-run --Werror` on the changed sources, `check_docs.py`, `check_test_input.py`: clean. `check_copies.py --term clear_box_move --term 'time of impact'`: only the new and intended mentions.
- CI (format, docs, headless, ci, Windows UCRT64 and CLANG64, external consumer): see the checks of this pull request.

## Review notes

- **The leader is cut too.** With D6 a slow box ahead of a fast one stops at the shared time of impact as well, where the sequential cut stopped only the later mover. That is the order-free rule, and the time of impact is exact for it; whether it costs Improved throughput is for Lab's convergence and standard experiments to show.
- **Combining pairs is the caller's.** Each pair gives each box a share per axis; a box with several pairs takes the smaller share per axis and the caller repeats rounds on the last round's moves until no pair changes. The fixed point makes "no pair changes" exact.
- **The fixed point lowers `t` below the exact time of impact by a few ulps**, so with a box at rest the result can differ from `clear_box_move`'s by that much (the seeded run bounds it at 4·10^-6 relative).

https://claude.ai/code/session_01PNJvEkwVxhTfSdMVhggM7z

---
_Generated by [Claude Code](https://claude.ai/code)_
