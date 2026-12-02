# feat(simulation): turned rectangles and shaped mixed pairs in reciprocal avoidance

*Pull request [SMB-M87/Kinetra#148](https://github.com/SMB-M87/Kinetra/pull/148), merged 2026-12-02 from `feat/avoidance-rotated-obstacles`.*

## Problem

`kinetra::avoid_collisions` knows circles and **axis-aligned** rectangles; a circle and a rectangle always meet as two circles. So Demo in Kinetra-Lab covers every terrain box by hand before reciprocal avoidance sees it: `append_avoidance_circles` (`labs/demo/src/world/tick.cpp`) turns a rotated box into a row of up to six circles along its long side, "because one bounding circle would also block the free space beside a long wall", with its own id scheme (`terrain_avoidance_ids + index * max_box_circles`), scratch space in `TickSnapshot::terrain_circles`, and a line in Lab's mathematics allowlist (`tick.cpp raster 1`, the `std::ceil` of the circle count). That is geometry without a game rule written in an application; the refactor program lists *rotated obstacles in reciprocal avoidance* among Demo's replacements after its split ([program, Demo row](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [ADR 0019](https://github.com/SMB-M87/Kinetra/wiki/2026-11-29-decision-0019-mechanisms-without-game-rules), [engine or application](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application)). *Which* terrain an agent avoids, and when, stays Demo's rule.

**Goals.** Reciprocal avoidance and `first_contact` take a turned rectangle as one agent, and a circle can meet a rectangle as its shape, so the free space beside a long wall stays free without a cover of circles. Additive: every existing caller builds and gets the same bits (a default that keeps mixed pairs circles, angle zero by default), every existing Kinetra test and every Lab recording stays identical. Made general as ADR 0019 asks: tests run moved far from the origin, turned, and at other scales.

**Non-goals.** Lab's adoption (Demo giving its terrain boxes to avoidance as they are) is a separate Lab pull request, described at the end. No bodies that turn during the horizon (rotational clearance), no general polygons, no change to `steer`, `priority_steer` or `Navigation`. The passing preference (`passing_bias`) keeps looking at the circles of each pair.

## Decisions

Settled by the implementing session within the brief of the refactor program (no question was open to the user: the program already decided that this replacement exists and that it gets a new recording in Demo).

| Decision | Choice | Why |
| --- | --- | --- |
| How a rectangle turns | `AvoidanceAgent::angle`, radians counterclockwise, as `Body::angle`: `half_extents.x` lies along (cos angle, sin angle). Zero by default; must be finite; ignored for a circle | The same convention as the body it comes from, so a caller copies `body.angle`. Added as the last member, so every positional or designated initializer in Kinetra and Lab still compiles |
| How a circle and a rectangle meet | A setting, `AvoidanceSettings::mixed_pairs`: `MixedPairs::circles` (the default, today's behavior) or `MixedPairs::shapes` (the rectangle rounded by the circle's radius plus `clearance`) | Changing mixed pairs for everyone would change i4sim's and Demo's recordings with no request; deciding by the angle (shape only when turned) would make a box at angle 0 and one at 1e-7 meet differently. An `enum class` rather than a `bool`, after the conventions' rule against boolean flags. Per call, not per agent, because the envelope belongs to a pair |
| Two rectangles | Always as rectangles, as today; turned ones as their Minkowski sum, each grown by half the `clearance` on every side (the axis-aligned path's square clearance): a rectangle for two turned alike, an octagon for two turned apart. Two axis-aligned rectangles keep the existing path bit for bit | Continuous with the axis-aligned path as an angle goes to zero, and no new option: turned rectangles are new input, so nothing that exists changes |
| The geometry | One general case, a **rounded convex polygon** (up to eight corners and a rounding radius), centered on the relative position. Its truncated velocity obstacle is the polygon scaled by one over the horizon joined by the two rays from the origin that touch it; the plane is projected onto the nearest of its near-side edges, near-side rounded corners and those rays, as `rectangle_constraint` does for an axis-aligned box. An overlapping pair escapes through any side of the shape over the overlap horizon, as the other paths do. Ties between equal escapes break by id in opposite directions for the two agents of a pair | One construction covers turned box pairs (radius zero) and shaped mixed pairs (four corners, radius of the circle plus clearance); the rounded-corner case is the circle case per corner, so the circle and rectangle paths are special cases of it. The existing circle and axis-aligned paths stay as they are, so no recording moves |
| `first_contact` | Uses the same envelope and `mixed_pairs`: the first time the moving point of the relative position meets the rounded polygon (the edges moved out by the radius and the circles around the corners) | A view draws as the reason the envelope that avoidance used |
| Precision | Shape geometry in double, from float inputs; the rectangle's cosine and sine from `kinetra::Rotation`, which round alike on every C library | Platform determinism, as the rest of the simulation; no `std::hypot` or `std::cos` on a compared value |

**How it works.**

```mermaid
flowchart LR
    P["pair a, b"] --> E{"envelope(a, b, mixed_pairs)"}
    E -->|"two circles, or circle + rectangle under circles"| C["circle path (unchanged)"]
    E -->|"two axis-aligned rectangles"| R["rectangle_constraint (unchanged)"]
    E -->|"a turned rectangle, or circle + rectangle under shapes"| S["pair_shape: Minkowski sum or rounded box"]
    S --> V["shape_constraint: nearest of near-side edges,<br/>rounded corners, two tangent rays"]
    C --> H["ORCA half-plane"]
    R --> H
    V --> H
```

*Takeaway:* the two existing paths are untouched and still chosen for every input that existed before; only the new inputs reach the rounded-polygon path, whose half-plane feeds the same solver.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Existing inputs give the same bits | Every existing Kinetra suite (`kinetra_avoidance` among them); a scratch fingerprint of `avoid_collisions` and `first_contact` over 200,000 seeded scenes of circles, axis-aligned rectangles and mixed pairs (overlapping and not, cooperative and not, both overlap horizons), `main` against this branch; Lab `main` against this branch | Contract, scenario |
| The rounded-polygon path agrees with the axis-aligned one | `kinetra_avoidance_shapes`: 400 seeded scenes of one to five rectangles, axis-aligned against turned by 0.7, -2.1 and 2.5 rad (two of them also moved and at 0.01 and 10 times the scale): the same feasibility, and the same velocity turned back where it is feasible | Contract |
| Chosen velocities stay out of the swept envelope | 600 seeded circles and turned rectangles against a fixed turned box, in five frames: every feasible velocity keeps the clearance for the whole horizon, sampled with geometry of the test's own (distance to a turned box, separating axes) | Contract |
| A rounded corner is a corner | A circle overlapping near a turned square's corner escapes along the diagonal by the overlap in one update; one heading for the corner turns outward along the diagonal by the exact excess | Contract |
| The point of the change: a circle beside a long wall | A circle walks into a corridor 1 wide between two turned walls 8 long and stops at its goal without touching them under `shapes`; under `circles` it stays outside | Scenario |
| Crowds of turned rectangles | Rings of four and eight rectangles, turned alike and turned apart (octagons), cross without overlap and stop at their goals, in three frames | Scenario |
| `first_contact` | Analytic times for a circle against an upright box (shape and circle), a 45° square against an axis-aligned one, and a corner that passes by; 300 seeded pairs against sampled times | Contract |
| Reciprocal ties | Equal boxes at one center, turned alike and apart, escape in opposite directions | Contract |
| Defaults and invalid input | The default keeps a mixed pair a circle bit for bit; a circle ignores its angle; nonfinite angles and unknown `MixedPairs` values throw from both functions | Contract |
| Public API from outside | The consumer passes a turned wall as a circle and as a shape | Consumer |
| What Lab's adoption changes | A trial adoption in Demo (not pushed) against this branch: which recordings change, and why | Scenario |

## What and why

Reciprocal avoidance takes turned rectangles: `AvoidanceAgent::angle` turns an agent's rectangle, and `AvoidanceSettings::mixed_pairs` (`MixedPairs::circles` by default, or `MixedPairs::shapes`) lets a circle meet a rectangle as its shape instead of as the rectangle's enclosing circle. Pairs that need it meet as a rounded convex polygon, whose truncated velocity obstacle gives the ORCA plane; `first_contact` meets the same envelope. The engine half of Demo's *rotated obstacles in reciprocal avoidance* replacement: Demo can give each terrain box to avoidance as it is and drop its cover of circles. Additive: inputs without a turned rectangle and with the default give the same bits as before. Tests in a new suite `kinetra_avoidance_shapes`, the consumer passes a turned wall, and the contract is documented in `avoidance.h`, the [navigation page](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/navigation.md#reciprocal-local-avoidance), the simulation README and the test map.

Refs #122
Refs SMB-M87/Kinetra-Lab#237

## Verification

Level **Full** (public header, CMake, docs). Everything CI runs on Linux was run locally on Ubuntu 24.04 at the head (`origin/main` with #146 merged in); the Windows MSYS2 jobs could not run here, see the libc++ stand-in and the pull request's checks.

| Check | Command | Result |
| --- | --- | --- |
| Dev build (Debug, `KINETRA_WARNINGS`) and tests | `cmake --build --preset dev -j8 && ctest --preset dev -j8` | Passed, 694/694, no warnings |
| CI workflow (Release, warnings as errors, graphics on software GL) | `xvfb-run -a cmake --workflow --preset ci` | Passed, 723/723 |
| ASan + UBSan | `cmake --workflow --preset asan` | Passed, 630/630 |
| Headless | `cmake --workflow --preset headless` | Passed, 630/630 |
| Clang 18 with libc++ (stand-in for Windows CLANG64), warnings as errors | `CC=clang-18 CXX=clang++-18 cmake -S . -B build-libcxx -G Ninja -DCMAKE_BUILD_TYPE=Debug -DKINETRA_BUILD_RUNTIME=OFF -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON -DCMAKE_CXX_FLAGS=-stdlib=libc++ -DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++`, build, `ctest` | Passed, 630/630 |
| External consumer | `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer` | Passed (exit 0; the new check returns 53 on failure) |
| clang-format 23.1.5 | `clang-format --dry-run --Werror include/kinetra/simulation/avoidance.h src/simulation/avoidance.cpp tests/avoidance_shape_tests.cpp tests/consumer/main.cpp` | Passed |
| Docs and copies | `python3 tools/check_docs.py`; `python3 tools/check_copies.py --term 'enclosing circle' --term 'mixed pair' --term 'axis-aligned rectangle'`; `git grep -n -i 'rotated boxes\|fixed rectangles\|rotating rectangles'` | Passed: all links resolve; every hit is the new text, or about `steer`'s `rectangular_clearance` and the broad phase, which this does not change (the tool's `row_y()` note predates this branch) |
| **Same bits for existing inputs** | A scratch program: `avoid_collisions` and `first_contact` over 200,000 seeded scenes of circles, axis-aligned rectangles and circle/rectangle pairs (one to six neighbors, cooperative or not, overlapping or not, both overlap horizons; 45,852 infeasible, 87,472 contacts), hashed bit for bit, built against `main`'s `avoidance.cpp` and against this branch's | Identical: `89522583a38312e4` on both |
| **Lab unchanged** against this branch | Kinetra-Lab `main` (`c75c4dc`): `cmake --preset headless -DKINETRA_SOURCE_DIR=<this checkout> && cmake --build --preset headless -j6 && ctest --preset headless -j6` | Passed, 511/511, no warnings |
| **Lab with Demo adopted** (trial, not pushed) | The same with the patch under *Lab's adoption* | 497/511: every test passes except 14 recorded characterizations of Demo, listed under *Lab's adoption*; `check_math.py` passes with Demo's `tick.cpp` line removed from the allowlist |
| Performance in Demo | Release, `kinetra_demo_characterization_tests` on *Terrain with passing* and *the player's route through streamed Terrain*, twice each, alternating | 4.62 s and 4.89 s on `main`, 4.75 s and 4.82 s adopted: the same within noise. In Kinetra (Release, scratch build) the new suite takes 0.6 s; in Debug its rings take 0.2 to 1.6 s each |

**Failure evidence for the new tests** (each change made in `avoidance.cpp`, both avoidance suites run, then restored; the shape suite reran green after every restore):

| Mutation | Cases that fail |
| --- | --- |
| No rounded corners in the plane's candidates | *a circle leaves and turns from a rounded corner along its diagonal* (added for this: no random scene reached it) |
| No tangent rays | 2: the axis-aligned agreement and the swept envelope |
| Every edge counts, not only those facing the origin | 3, among them *eight rectangles turned apart…* |
| Every rounded corner counts, also on the far side | The swept envelope |
| `inside` always false (a velocity in the obstacle treated as outside) | 2 |
| No overlap horizon for an overlapping pair | 5 |
| The tie not by id | *reciprocal turned rectangles at one center escape to opposite sides* |
| `first_contact` ignores shapes | 2, both `first_contact` cases |
| `first_contact` without the circles around corners | 3 |
| Mixed pairs never shaped | 5 |
| Angle not validated / unknown `MixedPairs` not validated | The validation case |
| Angle ignored | 10 of 13 |
| Two rectangles grown by the full clearance instead of half | 3 |
| A shaped mixed pair without the clearance | 3 |
| Parallel edges of the Minkowski sum merged within a tolerance (an earlier draft) | No case fails: an equivalent mutant, since a corner on the line of its neighbors changes no candidate. The tolerance was removed |

## Review notes

Author's review of the final diff against `main`, with the review checklist:

- **Found and fixed: a scale error in the overlap test.** The first draft compared the velocity with the shape scaled twice; found reading the code, before any test ran.
- **Found and fixed: a draft that allocated per pair.** A convex hull with a `std::vector` per pair made the rings 7 times slower than the axis-aligned path; the Minkowski sum now merges the edges of both rectangles in place and stores the edge normals once per shape.
- **Found and fixed: a function too long.** `shape_constraint` reached 95 lines; the candidate choice (`NearestBoundary`) and the touching rays (`touching_points`) are their own now, and it is 59.
- **Equivalence with the axis-aligned path holds where the answer is unique.** Where no velocity is feasible, the existing bounded relaxation can choose any of a set of equally good velocities between two parallel planes, and turning the scene can change which one; every plane was compared for such a scene and agreed. So the agreement test compares velocities only for feasible results, and feasibility for all.
- **Additive.** No signature changes; the new member is last, so Lab's positional initializers (i4sim's `AvoidanceAgent`) compile unchanged; the existing two paths are untouched and chosen for every input that existed before (fingerprint above).
- **Limits, documented in the contract:** rectangles keep their angle during the horizon; the passing preference looks at circles; a shaped mixed pair is still within the `radius >= length(half_extents)` rule, which the passing preference and the default need.
- **Not done here:** the issue's label is left to the coordinator of the program (#122 holds several replacements).
- Merge order: this pull request first; Lab's adoption follows in its own pull request after the pointer moves.

## Lab's adoption

A separate Kinetra-Lab pull request after this merges, in Demo's lane. Its trial on Lab `main` (`c75c4dc`) against this branch is described above.

1. **Pointer.** Move `external/Kinetra` to this pull request's merge commit (the `lab-pointer` workflow opens that move; the adoption builds on it).
2. **`PrepareTick::run`** (`labs/demo/src/world/tick.cpp`): `avoidance.mixed_pairs = MixedPairs::shapes;`. Demo's movers stay circles (`bounding_radius(body)`), so this changes only the pairs of a mover and a terrain box.
3. **`local_acceleration`**, the reciprocal terrain branch: one noncooperative `AvoidanceAgent` per terrain body at rest, with id `terrain_avoidance_ids + index`, radius `bounding_radius(obstacle)`, and for a box its `half_extents` and `angle`; any other shape stays its bounding circle, as before.
4. **Remove** `append_avoidance_circles`, `max_box_circles` and `TickSnapshot::terrain_circles` (`tick.h`), and the line `current labs/demo/src/world/tick.cpp raster 1` from `tools/math_check/allowlist.txt` (its `std::ceil` goes; `check_math.py` demands the removal). Update the comment of `terrain_avoidance_ids` and Demo's README (*Steering*, `labs/demo/README.md:298`: "For reciprocal avoidance it counts as non-cooperative circles: a rotated box becomes a row of up to six circles…" becomes: a box counts as itself, turned, rounded by the mover's radius and the clearance; other shapes as their bounding circle).
5. **Aids and media:** the encounter outline of a terrain box becomes the box (`Shape::box` with its half extents and angle) instead of a circle of its radius; `aids->sensed` draws each sensed agent as its circle, now one ring per terrain body instead of one per cover circle, unless Demo chooses boxes there too. By Lab's [media guide](https://github.com/SMB-M87/Kinetra-Lab/blob/main/docs/media/README.md#which-captures-a-change-makes-stale), `demo-aids.png` (rings on the terrain taken) and the clips of the scenes whose motion changes (`demo-maze-clip`, `demo-corridor-clip`, `demo-crossing-clip`, `demo-circle-clip`, `demo-chaos-clip`, `demo-fleet-clip`, `demo-swarm-clip`, and whichever of Demo's terrain captures show reciprocal agents near terrain) are refreshed in the adoption's pull request, as the guide's table decides.
6. **Tests:** Demo's characterizations of the 14 scenes below are re-recorded with the new values.
7. **Which recordings change, and why.** Every one of the 14 runs reciprocal avoidance with terrain in range of an agent that avoids terrain itself (one without a route, or holding). There, the terrain a mover avoids changes shape: a box was a row of up to six circles, each large enough to reach the corners of its part of the box, so the cover bulged out beyond the box's sides and ends; it is now the box itself, rounded by the mover's radius plus the clearance. Movers therefore pass closer to walls and through gaps that the cover narrowed, and their trajectories, waypoint counts and `limited` counts (updates in which avoidance found no feasible velocity) move. No other part of the tick changes: movers among themselves are circles, as before; with Kinetra on this branch and Demo unchanged, all 511 tests pass. **No result changes without the adoption**, so this pull request needs no approval of its own; the **adoption** changes these 14 recordings and needs the user's approval of the new values in its pull request (the program's rule for a replacement: results before and after, approved by the user):

| Recording | Before (`main`) | After (trial) |
| --- | --- | --- |
| Maze | waypoints 97339, limited 320 | waypoints 96189, limited 187 |
| Corridor | waypoints 25444, limited 724 | waypoints 25388, limited 197 |
| Crossing | waypoints 20218, limited 1432 | waypoints 20302, limited 127 |
| Circle | waypoints 30686, limited 228 | waypoints 30688, limited 20 |
| Chaos | waypoints 119758, limited 2096 | waypoints 112597, limited 1225 |
| Fleet | waypoints 24049, limited 655 | waypoints 24087, limited 208 |
| Swarm | waypoints 61673, limited 8014 | waypoints 61861, limited 5514 |
| Corridor with passing | waypoints 25462, limited 608, plans 28 | waypoints 25290, limited 985, plans 34 |
| Circle with passing | waypoints 27455, limited 2094, formed/ended 14, plans 30 | waypoints 28097, limited 1965, formed/ended 21, plans 44 |
| Terrain with passing | renumbered 69, waypoints 19177, limited 807, formed 5, plans 338, forces/aids 187313 | renumbered 68, waypoints 17507, limited 1515, formed 2, plans 141, forces/aids 187677 |
| The player's route through streamed Terrain with teleports | waypoints 67272, limited 564 | waypoints 68151, limited 834 |
| The player's route through the Maze with a teleport | waypoints 97355, limited 334 | waypoints 96211, limited 187 |
| A dense idle crowd that wanders by steering (crowd summary) | avoidance_limited 3048 | avoidance_limited 3017 |
| A player walking through streamed chunks of steering wanderers (crowd summary) | avoidance_limited 2623 | avoidance_limited 3793 |

Every recording's state hash changes with its trajectory; agent and body counts are the same in all 14. In the closed scenes (Maze, Corridor, Crossing, Circle, Chaos, Fleet, Swarm) far fewer updates are limited, since the walls no longer bulge into the space the movers use; in the streamed-terrain and passing scenes some rise, where movers now walk close along walls among other movers. The adoption's pull request should look at one scene of each kind in the app before asking for approval.

The trial diff, as run:

```diff
diff --git a/labs/demo/include/demo/world/tick.h b/labs/demo/include/demo/world/tick.h
index 0b2a90f7..b96d6b75 100644
--- a/labs/demo/include/demo/world/tick.h
+++ b/labs/demo/include/demo/world/tick.h
@@ -38,8 +38,6 @@ struct TickSnapshot {
     /// speed), which bound how far away a neighbor can still matter.
     float largest_radius{};
     float largest_speed{};
-    /// Scratch space for the circles of one terrain body.
-    std::vector<kinetra::Circle> terrain_circles;
 };
 
 /// What the systems of one simulation tick work on, and what they hand each other: made anew for
diff --git a/labs/demo/src/world/tick.cpp b/labs/demo/src/world/tick.cpp
index b63b8a38..c56dffdd 100644
--- a/labs/demo/src/world/tick.cpp
+++ b/labs/demo/src/world/tick.cpp
@@ -11,42 +11,9 @@ using namespace kinetra;
 namespace {
 /// Distance in world units within which legacy steering looks for other movers.
 constexpr float legacy_neighbor_range = 6;
-/// First avoidance id of terrain circles. Movers use their mover index as id, and the world
+/// First avoidance id of terrain bodies. Movers use their mover index as id, and the world
 /// never holds this many bodies, so the two kinds cannot collide.
 constexpr std::uint64_t terrain_avoidance_ids = std::uint64_t{1} << 32;
-/// Largest number of circles that stand in for one terrain box in reciprocal avoidance.
-constexpr std::size_t max_box_circles = 6;
-
-/// Appends to `circles` the circles that cover terrain body `obstacle`, for reciprocal
-/// avoidance, which knows moving circles but no rotated boxes. A circle stands for itself.
-/// A box becomes a row of equal circles along its long side: as many as the short side fits
-/// into the long one, at most max_box_circles, each just large enough to cover its part of
-/// the box. One bounding circle would also block the free space beside a long wall. Any
-/// other shape gets its bounding circle.
-void append_avoidance_circles(const Body &obstacle, std::vector<Circle> &circles) {
-    if (obstacle.shape == Shape::circle) {
-        circles.push_back({obstacle.position, obstacle.radius});
-        return;
-    }
-    if (obstacle.shape != Shape::box) {
-        circles.push_back({obstacle.position, bounding_radius(obstacle)});
-        return;
-    }
-    const Vec2 half = obstacle.half_extents;
-    const float long_half = std::max(half.x, half.y), short_half = std::min(half.x, half.y);
-    const Vec2 long_axis = rotated(half.x >= half.y ? Vec2{1, 0} : Vec2{0, 1}, obstacle.angle);
-    // The float clamp also keeps a degenerate ratio (infinite for a zero short side) in range.
-    const auto count = static_cast<std::size_t>(
-        std::clamp(std::ceil(long_half / short_half), 1.f, static_cast<float>(max_box_circles)));
-    // Each circle covers a part of the box that is `part_half` long and `short_half` wide,
-    // both measured from the circle's center, so it reaches the corners of that part.
-    const float part_half = long_half / static_cast<float>(count);
-    const float radius = length(Vec2{short_half, part_half});
-    for (std::size_t i = 0; i < count; ++i)
-        circles.push_back(
-            {obstacle.position + long_axis * (part_half * static_cast<float>(2 * i + 1) - long_half),
-             radius});
-}
 /// Turn rate in radians per second that turns `body` toward its direction of travel within
 /// about 0.2 seconds, at most 5 radians per second either way.
 float heading_turn_rate(const Body &body) {
@@ -106,15 +73,16 @@ Vec2 local_acceleration(TickContext &context, std::size_t id, Vec2 target, Avoid
                 obstacles.push_back(streamer.loaded()[index]);
                 continue;
             }
-            auto &terrain_circles = tick.terrain_circles;
-            terrain_circles.clear();
-            append_avoidance_circles(streamer.loaded()[index], terrain_circles);
-            const std::uint64_t first_id =
-                terrain_avoidance_ids + static_cast<std::uint64_t>(index) * max_box_circles;
-            for (std::size_t part = 0; part < terrain_circles.size(); ++part)
-                // Not cooperative: terrain never yields, the agent avoids it alone.
-                agents.push_back({first_id + part, terrain_circles[part].center, Vec2{},
-                                  terrain_circles[part].radius, false});
+            // Not cooperative: terrain never yields, the agent avoids it alone. A box keeps its
+            // shape and angle; any other shape is its bounding circle.
+            const Body &obstacle = streamer.loaded()[index];
+            AvoidanceAgent wall{terrain_avoidance_ids + static_cast<std::uint64_t>(index), obstacle.position,
+                                Vec2{}, bounding_radius(obstacle), false};
+            if (obstacle.shape == Shape::box) {
+                wall.half_extents = obstacle.half_extents;
+                wall.angle = obstacle.angle;
+            }
+            agents.push_back(wall);
         }
     }
     const bool aided = record.aided(handle);
@@ -147,6 +115,11 @@ Vec2 local_acceleration(TickContext &context, std::size_t id, Vec2 target, Avoid
                 Body outline;
                 outline.position = contact->other;
                 outline.radius = neighbor.radius;
+                if (neighbor.half_extents.x > 0) {
+                    outline.shape = Shape::box;
+                    outline.half_extents = neighbor.half_extents;
+                    outline.angle = neighbor.angle;
+                }
                 aids->encounter = EncounterAid{contact->time, contact->agent, neighbor.position, outline};
             }
         }
@@ -229,6 +202,7 @@ void PrepareTick::run(TickContext &context) {
     avoidance.clearance = steering.clearance;
     avoidance.horizon = motion.horizon;
     avoidance.passing_bias = motion.passing_bias;
+    avoidance.mixed_pairs = MixedPairs::shapes;
 }
 
 void NavigateAgents::run(TickContext &tick) {
diff --git a/tools/math_check/allowlist.txt b/tools/math_check/allowlist.txt
index ae1e517c..7cb46b54 100644
--- a/tools/math_check/allowlist.txt
+++ b/tools/math_check/allowlist.txt
@@ -15,7 +15,6 @@ current labs/demo/src/world/scenarios.cpp pi 3
 current labs/demo/src/world/scenarios.cpp random 3
 current labs/demo/src/world/scenarios.cpp root 1
 current labs/demo/src/world/showcase_scripts.cpp wrap 3
-current labs/demo/src/world/tick.cpp raster 1
 current labs/demo/src/world/terrain.cpp pi 1
 current labs/demo/src/world/terrain.cpp random 2
 current labs/demo/src/world/terrain.cpp raster 6
```

https://claude.ai/code/session_01PNJvEnED5qxS6MtoP96eqT

---
_Generated by [Claude Code](https://claude.ai/code)_
