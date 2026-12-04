# feat(simulation): Chaikin corner cutting, fillets and pure pursuit (path smoothing step 3)

*Pull request [SMB-M87/Kinetra#209](https://github.com/SMB-M87/Kinetra/pull/209), merged 2026-12-04 from `feat/path-smoothing-corners`.*

Step 3 of [Optimization 5: paths, path smoothing and fields](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-paths-smoothing) (SMB-M87/Kinetra-Lab#247), after #207. The plan and decisions are in that design; this step adds the methods its D2 lists that #207 did not.

## What and why

- **`PathSmoothing::chaikin`**: `chaikin_rounds` rounds (3 by default, 1 to 8) of Chaikin corner cutting at each corner of the shortcut path, between the middles of its legs, or the start or goal for an end leg. Each cut stays inside the triangle of its corner.
- **`PathSmoothing::fillet`**: a circular arc of `fillet_radius` tangent to both legs of each corner, sampled every `spacing`. `turn_radius(speed, lateral_acceleration)` gives v² / a_lat. The arc's tangent points may use at most half of a leg between two corners, or the whole of an end leg. A corner whose arc needs more, or a U-turn, stays sharp and is counted in the new `SmoothedPath::sharp_corners`. So every arc has exactly the radius, never less.
- **The obstacle check for corner methods (D4)**: each corner's cut is tested with `clear`, from the path's last point, through the straight run of the leg before it, to its last point (and on to the goal for the last corner). A cut that fails keeps its corner and counts in `fallbacks`. Before a kept corner is appended, the run into it must be a whole leg or one `clear` accepts; if not, the cut before it is undone too. So, as for the spline, every segment is one `clear` accepted or one of the shortcut's own.
- **`pursuit(lookahead)` / `pursuit_target()`**: the pure-pursuit target policy. It passes a waypoint once it is within the look-ahead and the mover is past it along the next segment, and returns the point `lookahead` along the polyline from the mover, with no visibility test. It satisfies `RouteTargetPolicy`, so a lab can select it beside its own policy.
- The new enum values come after the existing ones, so the existing values do not change. Docs: `path_smoothing.h` contracts, [navigation](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/navigation.md#path-smoothing) (table, diagram, tests), the module and test READMEs.

## Verification

Targeted (public header, only `kinetra_path_smoothing_tests` uses it; impact row `path_smoothing.h`):

- `cmake --preset dev && cmake --build build-dev --target kinetra_path_smoothing_tests && ./build-dev/kinetra_path_smoothing_tests` → 16 cases, 52,552 assertions passed, no warnings.
- Same checks as step 2, for both new methods: on 270 random `WeightedGrid` routes (with and without a footprint) and on `Navigation` routes among random boxes, no blocked sampled segment, and the route's last waypoint kept bit for bit. The 2^k scaling test is bit for bit, and runs each scene twice to check determinism.
- **A fillet's radius is at least v² / a_lat**: on every random route, every three consecutive points not centered on a shortcut corner lie on a circle of at least the radius. The fixed-scene test checks exactly the radius from `turn_radius(2, 4)`, and chords no longer than the spacing.
- Fallback: a fillet swung into an obstacle falls back per corner; one too wide for its legs stays sharp; a kept corner whose run in is rejected undoes the cut before it. Chaikin: exact points after one round, and three rounds stay inside the corner's triangle.
- Pursuit: the look-ahead around a corner, passing waypoints, a far waypoint kept, the last never erased, invalid look-aheads, and scaling by 32 bit for bit. A `RouteFollower` with `smoothed(fillet)` and `pursuit` drives around a wall to its goal and never strays farther than the look-ahead from the path.
- Mutation: always accepting a corner cut (skipping the check) makes 4 cases fail: both random-route cases, the fillet fallback case and the undo case.
- `python3 tools/check_docs.py` passes; clang-format is clean.
- Pending: the CI gate on Ubuntu and Windows.

On the random grids, path length against the route: chaikin 0.92 and fillet 0.93. For comparison, shortcut is 0.96 and funnel_catmull_rom 0.95. 18 fillet corners stayed sharp at a radius of half a cell.

## Review notes

- Pure pursuit has no visibility test, by design: it can cut a curve by up to the look-ahead, which can touch a wall corner. The follower test showed this when it checked every step with `clear`, so it now checks distance from the path instead. Each lab's own policy stays its default, as the design says.
- The corner methods accept a sub-segment of a leg only after `clear` has tested it. The one exception is a whole leg between two corners, which is clear because the shortcut path came from a clear route.
- The design caps a fillet at "the shorter leg's half". Here an end leg (from the start or to the goal) may be used whole, because no other corner shares it. The arc's radius is never reduced: a fillet that does not fit stays sharp, so the radius check holds for every arc.
- No conflict with #208 (Theta*): this branch touches no `weighted_grid` or `navigation` file. The only possible overlap is the READMEs.

https://claude.ai/code/session_01PNJvEpSbGKE2phhh8tPSqW

---
_Generated by [Claude Code](https://claude.ai/code)_
