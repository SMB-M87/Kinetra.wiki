# docs(wiki): navigation planning and following (#440 step 5)

*Pull request [SMB-M87/Kinetra#509](https://github.com/SMB-M87/Kinetra/pull/509), merged 2026-12-19 from `docs/440-5-navigation-planning`.*

## What and why

Part of #440, step 5 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): `Engine-navigation`'s *Planning and following*, *Route following*, *Path smoothing*, *Contracts*, *Weighted grids and priority steering*, *Flow fields and slot tracking*, *Flocking* and *Occupancy raster* take what a reader of the code must know from the 17 raw comment files of the step (805 comments), each in a **Throws and edge cases** list as in #506. The 14-node planning diagram is split in two, the flow field copy leaves `Engine-simulation` (choice 2), and the raw files, their `names.md` blocks and the baseline line `Engine-navigation: diagram-size` are gone.

## Decisions

Per raw file, what moved where and what was dropped (term a):

- `distance_field.h/.cpp` → *Flow fields*: the eikonal and upwind scheme, tie by lower id, the snapshot rule, reachability, the multi-goal march (first goal on a tie), `direction()` and its why (moved from `Engine-simulation`, then deleted there), a throws list (half extents, unreachable goal, `time` infinity, `direction` zero cases, `goal()` with no goal). Dropped: the link bit layout, the queue's lazy deletion, the upwind formula's code form.
- `flocking.h` → *Flocking*: the rules as a list, `FlockSettings` ranges and inclusive radii, the `contain` narrow-box rule and its throws, the last-bit note on reordering mates.
- `navigation.h/.cpp` → *Planning and following* (new diagram of `plan()`'s order) and *Contracts*: constructor and `rebuild` throws with the index-cell bound, the empty new instance, `Predicates` tolerances, the region cache's why, departure from the actual pose, the (300 + 4)² reason, `route_target` throws and arrival braking. Dropped: the node-id slot, offset indexing, `segments_meet` internals, Theta*'s bookkeeping.
- `occupancy_raster.h/.cpp` → *Occupancy raster*: cell geometry and planning id, the view's lifetime, `revision` per cell written, throws. Dropped: `index()` inline for hot loops (an implementation reason).
- `path_smoothing.h/.cpp` → *Path smoothing*: the corridor frame and portal orientation, funnel ties, mirrored ends and scaled knots, every settings range (also those validated for methods that do not read them), the `ClearTest` purity rule, `corridor_cells` edge and corner rules and throws, the 1,024-sample cap, `pursuit_target`/`pursuit`/`smoothed` contracts, `fallbacks` lifetime. Dropped: the funnel's apex scan, Barry–Goldman pyramid steps, the cut-undo bookkeeping (the rule it keeps stood on the page).
- `priority_steering.cpp` → *Weighted grids and priority steering*: the expanded segment with end caps, the budget left to the tangent, the midpoint for infeasible bounds, why the last-reached face (now beside its measurement), the continuous outward request, `tangent_steer`'s 64-epsilon guard. Dropped: the prediction-step narrowing and `overlap_push` fast path (they change speed, not results), and the internal "throws only for borders" split (the public `constrain_borders` validates all).
- `route_follower.h` → *Route following*: planner and policy shapes, `ReplanGoal`/`FailedReplan` meanings, a throws and edge-case list (follow/head_for/drop_route/invalidate/replan/arrive while idle, commit after plan, `translate` rounding and −0, value type, not thread-safe). `store_state` is the generic rule of `Work-workbench`.
- `slot_tracking.h/.cpp` → *Flow fields and slot tracking*: defaults (gain 2 per second, top speed 1), the decay, the why (moved from `Engine-simulation`).
- `traffic.h/.cpp` → *Traffic admission* already held every contract; nothing added.
- `weighted_grid.h/.cpp` → *Weighted grids*: frame and row-major ids, dropped partial rows, every throw and empty-result case, `search`'s start-cell rule, `AnyAngleOptions` (point at zero, grid edge, empty `forbidden`), the leg weight by piece middles, the 1e-9 tie and its why, `route_target`'s exact-ray grouping and free-cell rule. Dropped: the one-byte-per-cell storage reason, the shared expansion template.

**Audit (term b):** a sonnet subagent audited the 822 condensed raw lines and 91 `names.md` lines against the pages: 158k tokens, 7 points. Added 4 (shortcut's untested next waypoint, `AnyAngleOptions` point/edge/empty `forbidden`, continuous outward request, and the clearance note); 3 dropped as implementation reasons, named above (one byte per cell, inline `index()`, the internal validation split).

**Newcomer check (term c):** sonnet, 83k tokens (under the 90k cap). It found question 2 mostly answered, 1 and 3 partly. Added: when a waypoint counts as reached and when the follower plans again (*Route following*), that smoothing's guarantee is as strong as the caller's `clear` (*Path smoothing*), and when to use a path, a weighted grid or a field (*Flow fields*).

## Verification

Risk level: Docs (wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main` at `64a5095`): all links resolve in 57 wiki pages, no diagram or table failure with the baseline line removed.
- `python3 -B tools/check_docs.py`: pass. `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams: the two planning diagrams (11 and 6 nodes, all on an edge) against `src/simulation/navigation.cpp` `plan()` and `include/kinetra/simulation/route_follower.h`; the route-following state diagram (2) against `route_follower.h`; the path-smoothing flowchart (9) against `path_smoothing.h` and `src/simulation/path_smoothing.cpp`. The old diagram missed the source-point check and the direct-segment shortcut; both are in the new one.
- Paragraphs over 1,000 characters in this step's sections are split; what remains in *Weighted grids and priority steering* is `steer`'s avoidance text (see below).

Size: 3 pages changed (`Engine-navigation`, `Engine-simulation`, `moved/Simulation`), +152/−91 lines; 17 raw files and 91 `names.md` lines consumed.

## Review notes

### For the next worker

- Step 6: *Weighted grids and priority steering* still holds `steer`'s whole avoidance text (`SteerAvoidance`, `bounded_escape` bullets, *Why each part*, `Relaxation`, `steer_forces`, `tangent_steer`), from `steering.h`, which is your raw. Its 13 paragraphs or bullets over 1,000 characters (up to 13 kB) are yours to split, and it likely belongs beside *Reciprocal local avoidance*, not under weighted grids.
- *Verification* at the page's end also has two paragraphs over 1,000 characters (6.2 kB and 2.6 kB).
- The audit cost 158k tokens on 102 kB of condensed raw; the newcomer check 83k. Condensing with a script (one line per comment plus its code line) kept my own reading to one pass.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpNuGN533RLfm3sb43) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEpNuGN533RLfm3sb43

Effort: 38.0k tokens written (≈ 59 pages) · 8.4M read · $3.76 at 2026-12 prices, 02:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpNuGN533RLfm3sb43","role":"worker","model":"opus","written":38046,"read":8368959,"usd":3.76428356,"at":"2026-12-19T02:13:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
