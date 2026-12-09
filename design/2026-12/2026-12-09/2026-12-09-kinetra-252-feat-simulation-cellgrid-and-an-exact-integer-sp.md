# feat(simulation): CellGrid and an exact integer spread (#653 step 0)

*Pull request [SMB-M87/Kinetra#252](https://github.com/SMB-M87/Kinetra/pull/252), merged 2026-12-09 from `evo/653-cell-grid`.*

## Problem

Evo's plant layer (SMB-M87/Kinetra-Lab#653, plan in SMB-M87/Kinetra-Lab#684, "Where the grid lives") needs a value per cell over a rectangle and an exact move of amounts between neighbors. Kinetra has `grid_cell()` but no field of values: `SpatialGrid` and `PointIndex` index objects and hold no value per cell, `WeightedGrid` and `OccupancyRaster` own route costs and walls of fixed types, and `CollisionGrid` is a borrowed view.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Type | Header-only `kinetra::CellGrid<T>` in `include/kinetra/simulation/cell_grid.h`: square cells over an `Aabb`, `ceil(extent / cell_size)` per axis (at least one), row-major, at most 2^24 cells | A value type the caller owns; covering the box with whole cells gives every point of the box a cell. Reuses `GridCell`, `grid_cell()`, `grid_cell_center()` and `Aabb` |
| `cell_of(point)` | `std::optional<GridCell>`; the box is closed; on an inner border the cell after it (`grid_cell()`'s rule); on the box's maximum edge the last row or column; outside the box `nullopt`; nonfinite throws | One border rule with the rest of Kinetra; a closed box as `Aabb::overlaps` |
| Neighbors | Up to four, ascending row-major order (up, left, right, down), fewer at edges and corners | A fixed order for every caller |
| Simultaneous or in place | Simultaneous within one call: the slice's moves are read into a slice-sized scratch first, then applied | In place makes the result depend on scan order and drifts amounts toward the scan direction; a slice-sized scratch avoids copying the grid. An optional `std::vector<T>*` scratch makes a tick allocation-free |
| Slices | `CellSlice{first, count}` over row-major indices; `grid.slice(parts, part)` the balanced k-th of `parts`. A slice spread moves from its cells only, their neighbors may lie outside it, so `parts` successive slices are one full spread in sequence, not simultaneous | Evo updates one slice per tick, `ticks_per_second` slices a second |
| `share` | `SpreadShare{int32 numerator, int32 denominator}`, `0 <= n <= d`, `d > 0`; per neighbor `floor(a * n / (4d))` as `(a / D) * n + (a % D) * n / D` in `uint64_t`, `D = 4d` | Exact on every compiler without floats or `__int128`; the product stays below 2^64, so no overflow even for `int64_t` amounts near the maximum |
| Integer types | `std::integral` without `bool`; negative amounts in the slice throw before anything moves; the grid's total fitting in `T` is the documented precondition | Plain numbers, no game rule; growth, decay and fruit stay in Evo |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Sum kept | Random grids, seeds 1–5, 20 random shares each, `int32_t`, `int64_t`, `uint32_t` | `kinetra_cell_grid` |
| Edges, corners, one cell | Neighbor lists; a 1×1 grid moves nothing; a corner keeps the quarters of missing neighbors | `kinetra_cell_grid` |
| Border and outside points | Inner borders, maximum edge, a box that is not a whole number of cells, outside, NaN | `kinetra_cell_grid` |
| Floor | An amount below `4d/n` moves nothing | `kinetra_cell_grid` |
| Overflow | `INT64_MAX` with share `(2^31-2)/(2^31-1)` against the exact value; `INT32_MAX` | `kinetra_cell_grid` |
| Slices | Cover every cell once; one slice changes only its cells and their neighbors, sum kept; 60 slices in turn for three rounds, sum kept after each | `kinetra_cell_grid` |
| Order | Spread equal to moves computed from the amounts before; four recorded values held on CI's three compilers | `kinetra_cell_grid`, CI |

## What and why

Refs SMB-M87/Kinetra-Lab#653

Step 0 of #653: `CellGrid<T>` and `spread()` for Evo's plant layer, in Kinetra since a raster that moves amounts between neighbors is a mechanism without a game rule. Docs in the simulation README (Structure, "A field of values and an exact spread", invariants, tests) and the test map; the suite has its row in the impact table.

## Verification

- `cmake --preset dev`; `cmake --build --preset dev --target kinetra_cell_grid_tests`; `ctest --preset dev -R '^kinetra_cell_grid:'`: 13/13 passed.
- `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only tests/cell_grid_tests.cpp`: clean.
- `clang-format --dry-run --Werror` (23.1.5) on both new files: clean.
- `python3 tools/check_docs.py`: all links resolve. `python3 -B -m unittest discover -s tools/tests`: 93 OK.
- Full level (public header, CMake): CI's gate on the three compilers.

## Review notes

- The recorded values come from `std::mt19937_64`'s raw output (standard on every library) and integer arithmetic only, so they must match on GCC, CLANG64 and UCRT64; CI confirms.
- `cell_grid.h` includes `collision_grid.h`, which reaches the core headers, so the core and `collision_grid.h` rows of the impact table name `kinetra_cell_grid_tests` too (CI's table test asked for it on the first push).

For the next worker:
- Step 1 uses `grid.slice(ticks_per_second, tick % ticks_per_second)` and one reused `std::vector<T>` scratch per grid; the spread itself does no allocation then.
- `CellNeighbors::begin()/end()` point into the returned value: keep it in a variable before building a range from two calls (a test of mine read two temporaries).
- `tools/tests`' impact-table test reads only tracked files: run it after `git add`, or a new suite's include rows pass locally and fail on CI.
- Doctest's header is at `third_party/doctest`; for the Clang check add `-Iinclude -Ithird_party/doctest`.

Sessions: https://claude.ai/code/session_01X7aQDCdQquA9V92G8sLoPn

https://claude.ai/code/session_01X7aQDCdQquA9V92G8sLoPn

---
_Generated by [Claude Code](https://claude.ai/code)_
