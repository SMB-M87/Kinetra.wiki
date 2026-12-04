# feat(simulation): path smoothing by shortcut, funnel and centripetal Catmull-Rom

*Pull request [SMB-M87/Kinetra#207](https://github.com/SMB-M87/Kinetra/pull/207), merged 2026-12-04 from `feat/path-smoothing`.*

Step 2 of [Optimization 5: paths, path smoothing and fields](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing) (SMB-M87/Kinetra-Lab#247). The plan and its decisions are in that design (D1 to D4 for this step); this pull request adds the Kinetra part of step 2. New API that nothing uses yet, so no switch.

## What and why

A new header [`path_smoothing.h`](https://github.com/SMB-M87/Kinetra/blob/feat/path-smoothing/include/kinetra/simulation/path_smoothing.h) next to `route_follower.h`, implemented in `src/simulation/path_smoothing.cpp` (part of `Kinetra::Simulation`):

- `shortcut()`: line-of-sight shortcutting. From each kept corner, the last waypoint of the leading run in sight; the waypoint after a corner is kept without a test, so every segment is one `clear` accepted or one of the route's own.
- `corridor_cells()`, `corridor_portals()`, `funnel()`: the corridor of cells the route crosses on a raster the caller names (`CorridorGrid`: a `WeightedGrid`'s cells, or cells of one resolution centered on a `Navigation`'s grid points), its shared edges narrowed by `portal_margin` (a quarter cell by default), and the simple stupid funnel through them. Where a route passes a cell corner (a grid route's diagonal), the corridor takes the side cell `clear` accepts between the cell centers; a cell reached again cuts the loop.
- A centripetal Catmull-Rom spline (α = ½, Barry and Goldman's pyramid, mirrored end points), sampled every `spacing`; straight parts are not sampled.
- The obstacle check (D4): a taut segment `clear` rejects splits the route at its middle waypoint, which the taut path then passes, and each half is tightened alone, down to the route's own segments; a spline span whose sampled segments are not all clear falls back to the straight segment between its corners. `SmoothedPath::fallbacks` counts both, for step 4's column.
- `smooth_path(start, route, clear, settings)` with `PathSmoothing` `none`, `shortcut`, `funnel`, `catmull_rom`, `funnel_catmull_rom`, and `smoothed(planner, clear, settings, fallbacks)`, itself a `RoutePlanner` (D3). Chaikin, fillets and `pursuit` are step 3.

Lengths follow the route, the cell and the spacing (the spline's knots are square roots of chords measured in spacings), and every tolerance is relative, so a scene scaled by a power of two smooths to the same path scaled, bit for bit. Each method keeps the route's last waypoint bit for bit, so a planner's goal replacement survives.

Docs: a *Path smoothing* section in [navigation.md](https://github.com/SMB-M87/Kinetra/blob/feat/path-smoothing/docs/engine/navigation.md#path-smoothing) with a diagram, the header in the simulation README and its graph, the suite in the test map, a new row in the impact table and the suite added to the rows of the headers it includes.

## Verification

Targeted (new public header, CMake, so Full in CI):

```sh
cmake --build --preset dev --target kinetra_path_smoothing_tests kinetra_route_follower_tests
ctest --preset dev -R '^kinetra_(path_smoothing|route_follower):'
python3 -B -m unittest discover -s tools/tests
python3 tools/check_docs.py
```

Results: both suites built warning-free under `KINETRA_WARNINGS`; 36 of 36 CTest cases passed (11 `kinetra_path_smoothing`, 25 `kinetra_route_follower`); the tool tests (43, the impact table among them) and the docs check pass. CI's gate on Ubuntu and Windows is the Full level: pushed, not verified until it is green.

Acceptance of step 2:

| Goal | Check |
| --- | --- |
| No sample of a smoothed path is blocked, on random grids | 300 random 16×12 `WeightedGrid`s a quarter blocked, half with a 0.3 × 0.2 cell footprint, and 20 `Navigation` scenes of 12 random boxes: every method, every segment of the result passes the lab's own `clear`, the route's last waypoint kept bit for bit |
| The funnel equals the shortest path in the corridor | 400 random corridors of 2 to 11 cells, margins 0 and a quarter cell: the funnel's length equals a brute-force shortest path through the portals (dynamic programming over legs between portal ends that meet every portal between them) within 1e-5, and every point of it lies in a corridor cell |
| Scaled by 2^k, bit for bit | 60 random routes, every method, scaled by 2^-3, 2 and 2^5 with the grid, spacing and a clearance test that divides back: the same waypoints scaled and the same fallbacks, bit for bit; the same route twice gives the same path |
| Fallback per span | A constructed L route whose first span swings below a floor: only that span falls back (fallbacks 1), the later spans stay curves |

Mutations, each restored (the case that fails):

| Mutation | Fails |
| --- | --- |
| Spline span check off | random grids, Navigation scenes, the fallback case |
| Taut segment check off | random grids, Navigation scenes |
| Corner side cell always the column's | the corridor case, random grids |
| No loop cut | the corridor case, random grids |
| Shortcut keeps the farthest in sight | the shortcut case, random grids |
| Knots not measured in spacings | the scale case, random grids |
| Funnel's right side tightens only strictly | the inner-corner case (later cases hang) |
| No collinear filter | the inner-corner case, random grids |

Measured on the random grids (a margin is a fraction of a cell; routes 275): a point mover's taut path never falls back with a margin of an eighth, a quarter or 0.35 cell, and the spline through it never either; the spline through the shortcut's corners (at cell centers beside blocked cells) falls back on 71 routes. With a 0.3 × 0.2 cell footprint the taut path splits on 236 of 275 routes whatever the margin: a portal end pulled in by a fraction of a cell does not keep a box that wide off a blocked diagonal neighbor (that needs a margin of at least the two half extents together). The result stays clear and keeps more of the route there. Lengths against the route over the random grids: shortcut 0.956, funnel 0.947, catmull_rom 0.968, funnel_catmull_rom 0.954.

## Review notes

- **Footprints near half a cell.** As measured above, the funnel mostly falls back for wide footprints, so i4sim (cells sized to its footprint) gains little from it as is; step 7 is lane-aware with its own corridor and knots, and is where a footprint-aware portal (narrowing each end only where the diagonal neighbor is blocked) belongs if it measures worth it.
- **The funnel's margin lengthens a pure diagonal slightly**: the narrowed portals keep a taut path a quarter cell off the corners a diagonal route passes, so a 45° run becomes a straight line half a cell off the cell centers, bent near its ends. Step 5 measures path length per leg against the 1 % gate.
- **Ties and rotations.** A diagonal's side cell is chosen column first, by `clear`; under a quarter turn a scene can take the other side where both are clear. Dotio's metamorphic relations are step 6's concern (design, *Review*).
- **Not tested under translation**: the design asks scaling bit for bit; the `Navigation` scenes run with a grid origin off zero (-8.25, -6.25).
- **Cost.** A split recomputes the corridor and funnel of each half, O(n log n) cells for a route of n waypoints in the worst case; each corner a route passes costs two `clear` tests between cell centers.

https://claude.ai/code/session_01PNJvEmK4kKjJpUUj79Nh2Z

---
_Generated by [Claude Code](https://claude.ai/code)_
