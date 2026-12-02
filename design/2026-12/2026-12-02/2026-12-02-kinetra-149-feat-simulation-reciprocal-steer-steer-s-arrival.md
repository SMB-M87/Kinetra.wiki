# feat(simulation): reciprocal_steer, steer's arrival as the preferred velocity of avoid_collisions

*Pull request [SMB-M87/Kinetra#149](https://github.com/SMB-M87/Kinetra/pull/149), merged 2026-12-02 from `feat/reciprocal-steer`.*

## Problem

Demo in Kinetra-Lab combines Kinetra's two local motion mechanisms by hand: for an agent under reciprocal avoidance, `local_acceleration` (`labs/demo/src/world/tick.cpp`) calls `steer(body, target, {}, steering)` without obstacles for the arrival alone, turns that into a preferred velocity (`body.velocity + seek × steering.response_time`), and gives that to `avoid_collisions`; for the FORCES layer it calls `steer_forces` for the wanted velocity and `avoid_collisions` a second time without neighbors for "what the agent would do alone". i4sim's reciprocal profile (`labs/i4sim/src/simulation/mover_steering.cpp`) writes the same composition again, with another preferred velocity (`start.velocity + seek`, one step of seek at `dt = 1`). That composition holds no game rule; it is a gap in the engine that applications fill by hand ([ADR 0019](https://github.com/SMB-M87/Kinetra/wiki/2026-11-29-decision-0019-mechanisms-without-game-rules), [engine or application](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application)). The refactor program lists *`steer` combined with `avoid_collisions`* as the last of Demo's replacements after its split ([program, Demo row](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes)).

**Goals.** Kinetra offers the combination as one call, with the application's choices (the settings of both halves, the preferred velocity) as parameters, and its parts for a view. Demo can replace its composition with it **bit for bit**: no recorded result changes. Additive: no existing signature or result changes. Made general as ADR 0019 asks: tests run moved far from the origin, turned, and at other scales.

**Non-goals.** Lab's adoption is a separate Kinetra-Lab pull request, described at the end; i4sim's adoption is not planned here (see *Review notes*). No change to `steer`, `avoid_collisions`, `first_contact`, `Navigation` or `math.h`.

## Decisions

Settled by the implementing session within the brief of the refactor program and the coordinator's assignment (mechanism without game rules, Demo's values as parameters, adoption bit for bit where possible without tricks).

| Decision | Choice | Why |
| --- | --- | --- |
| What the mechanism is | `reciprocal_steer(agent, target, neighbors, dt, steering, avoidance, preferred)`: `steer`'s arrival without obstacles sets the preferred velocity, `avoid_collisions` keeps it clear of the neighbors; returns `AvoidanceResult` | Exactly the composition both labs write; the same bits as the two calls in turn, by construction (it runs the same `steer` code and the same expression `velocity + seek × time`), so Demo's adoption changes no recording |
| The agent | An `AvoidanceAgent`, as `avoid_collisions` takes it; seek reads its position and velocity | The caller chooses the envelope (Demo: a circle of `bounding_radius`; i4sim: its rectangle); `steer` without obstacles reads nothing of the body but position and velocity |
| The settings | Two parameters, `Steering` and `AvoidanceSettings`, not one merged struct | Demo copies `max_speed`, `max_acceleration` and `clearance` from one to the other; i4sim does the same with other values and adds `overlap_horizon`. Merging would fix that copy as a rule and break the existing settings types. `Steering`'s own avoidance fields take no part (documented, tested) but are validated as `steer` validates them |
| The preferred velocity | `enum class PreferredVelocity { response_time, update }`, default `response_time`: velocity plus seek over `Steering::response_time` (Demo: seek's desired velocity unless the acceleration cap holds it back) or over one update `dt` (i4sim: the velocity after one step of seek) | The one point where the two labs differ, so a parameter (ADR 0019). An `enum class` over a float time: both choices have a meaning, a float invites any; over a `bool` by the conventions' rule. With `update` and `dt = 1`, `seek × 1` is `seek` bit for bit |
| Diagnostics | `reciprocal_steer_forces` returns `ReciprocalSteerForces`: `desired`, `seek`, `preferred`, `alone` (what `avoid_collisions` chooses toward `preferred` with no neighbor) and the `result`, bit for bit; the neighbor to draw stays `first_contact`'s | The parts both labs record; Demo's FORCES layer records `alone` as seek and `result − alone` as avoidance, i4sim records `seek`. `first_contact` already exists and is computed only for the bodies a view draws, so it stays the caller's |
| Where it lives | `steering.h` (which now includes `avoidance.h`), implemented in `steering.cpp` beside `steer` | It reuses `steer`'s internal function, so it is `steer`'s code path without a copy; the dependency `steering → avoidance` is new and drawn in the module guide |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The same bits as the composition | `kinetra_reciprocal_steering`: 2,000 seeded scenes (400 per frame) of one to six circles and turned rectangles, cooperative or not, overlapping or not, targets inside and outside the arrival radii, capped and uncapped seek, both `MixedPairs`, two `dt`, both `PreferredVelocity` values: result and every part bit for bit against `steer`/`steer_forces` and `avoid_collisions` called in turn | Contract |
| The preferred velocity's two branches | At rest, far from the target, cap not binding: over the response time the preference is the desired velocity, over one update `dt / response_time` of it; `response_time` is the default | Contract |
| `alone` and what neighbors change | Without neighbors `alone` is the result; a fixed neighbor ahead changes the acceleration from `alone` while `alone` keeps the course | Contract |
| `Steering`'s own avoidance takes no part | Changing `lookahead`, `clearance`, separation, `rectangular_clearance` and `travel_speed` leaves the result bit for bit | Contract |
| Agents built on it move without touching and arrive | Two agents swap sides past a fixed turned wall (`MixedPairs::shapes`); eight cross a ring | Scenario |
| Translation, rotation and scale | Every case above in five frames: as built, moved to (1000, −500), turned by 0.7, turned −2.1 and at a hundredth of the scale, turned 2.5 and at ten times the scale | Contract, scenario |
| Invalid input | An unknown `PreferredVelocity`, a nonfinite target, invalid `Steering` (zero response time, negative lookahead), zero `dt`, invalid `AvoidanceSettings`, duplicate ids and a negative radius throw from both functions | Contract |
| Public API from outside | The consumer seeks past a turned wall with both functions | Consumer |
| Lab unchanged | Kinetra-Lab `main` against this branch | Scenario |
| Demo's adoption bit for bit | A trial adoption in Demo (not pushed) against this branch: every recording unchanged | Scenario |

## What and why

Kinetra gets `reciprocal_steer`, `steer`'s arrival as the preferred velocity of `avoid_collisions`, and `reciprocal_steer_forces` with its parts, in `steering.h`. `PreferredVelocity` names the time over which seek sets the preferred velocity: `response_time` (Demo's choice, the default) or `update` (i4sim's). The result is bit for bit the two functions called in turn, so Demo can drop its own composition without a new recording. Tests in a new suite `kinetra_reciprocal_steering`, the consumer seeks past a turned wall, and the contract is documented in `steering.h`, the [navigation page](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/navigation.md#reciprocal-local-avoidance), the simulation README (dependency diagram, mechanism and diagnostics tables, test map) and the test map.

Refs #122
Refs SMB-M87/Kinetra-Lab#237

## Verification

Level **Full** (public header, CMake, docs). Everything CI runs on Linux was run locally on Ubuntu 24.04 at the head (on `main` at `fde0b30`); the Windows MSYS2 jobs could not run here, see the libc++ stand-in and the pull request's checks.

| Check | Command | Result |
| --- | --- | --- |
| Dev build (Debug, `KINETRA_WARNINGS`) and tests | `cmake --build --preset dev -j8 && ctest --preset dev -j3` | Passed, 701/701, no warnings |
| CI workflow (Release, warnings as errors, graphics on software GL) | `xvfb-run -a cmake --workflow --preset ci` | Passed, 730/730 |
| ASan + UBSan | `cmake --workflow --preset asan` | Passed, 637/637 |
| Headless | `cmake --workflow --preset headless` | Passed, 637/637 |
| Clang 18 with libc++ (stand-in for Windows CLANG64), warnings as errors | `CC=clang-18 CXX=clang++-18 cmake -S . -B build-libcxx -G Ninja -DCMAKE_BUILD_TYPE=Debug -DKINETRA_BUILD_RUNTIME=OFF -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON -DCMAKE_CXX_FLAGS=-stdlib=libc++ -DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++`, build, `ctest` | Passed, 637/637 |
| External consumer | `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer` | Passed (exit 0; the new check returns 54 on failure) |
| clang-format 23.1.5 | CI's command over every tracked `.h` and `.cpp` | Passed |
| Docs, test input, tools, icon | `python3 tools/check_docs.py`; `python3 tools/check_test_input.py`; `python3 -B -m unittest discover -s tools/tests`; `python3 tools/make_icon.py --check` | Passed |
| **Lab unchanged** against this branch | Kinetra-Lab `main` (`deab517`): `cmake --preset headless -DKINETRA_SOURCE_DIR=<this checkout> && cmake --build --preset headless -j4 && ctest --preset headless -j4` | Passed, 511/511, no warnings |
| **Lab with Demo adopted** (trial, not pushed) | The same with the Demo patch under *Lab's adoption* (and i4sim's, see there) | Passed, 511/511, no warnings: every recorded characterization of Demo and i4sim unchanged |
| **The recordings watch this code** (counter-trial) | The same with `PreferredVelocity::update` in Demo and `response_time` in i4sim | 30 fail: 25 of Demo (15 scene and 4 crowd characterizations, 2 passing and 4 application cases) and 5 of i4sim's reciprocal pressure cases; the Lab clone was restored after |
| Failure evidence for the new suite | Mutations in `steering.cpp`, see *Review notes* | Each mutation fails at least one case; the suite reran green after every restore |

## Review notes

Author's review of the final diff against `main`, with the review checklist:

- **Bit for bit by construction, and checked.** `reciprocal_steer` runs `steer`'s own internal function (`steer_validated`) without obstacles, not a copy of its arithmetic, and forms the preferred velocity with the expression Demo writes (`velocity + seek × time`, in that order). The suite compares every part with the two public calls over 2,000 scenes; the Lab trials show the same for Demo's and i4sim's recordings, and the counter-trial shows those recordings would notice a change.
- **No body validation of its own.** `steer` validates its `Body`; here the agent is an `AvoidanceAgent`, which `avoid_collisions` validates (positive radius, finite position and velocity, a radius that encloses the rectangle). A nonfinite agent therefore throws from `avoid_collisions`, after seek has computed with it; nothing has changed by then, since the function is pure. The invalid-input case covers a negative radius.
- **`alone` is in the parts, not left to the caller.** Demo records it as its FORCES layer's seek; it costs one `avoid_collisions` without neighbors, only in `reciprocal_steer_forces`. i4sim's trial uses `reciprocal_steer_forces` on every step because it records `seek` always, so it would pay that call; whether i4sim adopts this at all is not decided here.
- **`PreferredVelocity::update` has no adopter yet in the program.** It exists because i4sim's reciprocal profile writes the same composition with that preferred velocity (bit for bit checked in the trial); without it the mechanism would hold Demo's choice as a rule. i4sim's adoption is not on the program's list (#237 names only its waypoints through `RouteFollower`), so it is no follow-up of this pull request; the coordinator can add it.
- **Mutations** (each made in `steering.cpp`, the suite run, then restored; it reran green):

| Mutation | Cases that fail |
| --- | --- |
| The time always `response_time` / always `dt` | 2: bit for bit, the two preferred velocities |
| No time (`velocity + seek`) | 3, also the swap past the wall |
| Preferred velocity = seek's desired velocity | 4, also both scenarios |
| `PreferredVelocity` not validated | The invalid-input case |
| `alone` computed with the neighbors | 2: bit for bit, a neighbor ahead |
| `desired` not filled | 2 |
| The result without neighbors | 5, also both scenarios |

- **Not done here:** the issue's label is left to the coordinator (#122 holds several items). No media: no picture changes, here or at the adoption.
- Merge order: this pull request first; Demo's adoption follows in its own Kinetra-Lab pull request after the pointer moves.

## Lab's adoption

A separate Kinetra-Lab pull request after this merges, in Demo's lane. **No recorded result changes**: the trial below, on Lab `main` (`deab517`) against this branch, passes all 511 tests with every characterization unchanged, so the adoption needs no new recording and no before/after table. The counter-trial (Demo with `PreferredVelocity::update` instead) fails 25 of Demo's recorded and scenario tests, so the recordings do watch this code.

1. **Pointer.** Move `external/Kinetra` to this pull request's merge commit (the `lab-pointer` workflow opens that move; the adoption builds on it).
2. **`local_acceleration`** (`labs/demo/src/world/tick.cpp`), the reciprocal branch: build `self` first, then `reciprocal_steer_forces(self, target, agents, dt, steering, avoidance)` when the tick records forces or aids, `reciprocal_steer(...)` otherwise; `aids->wanted` from `desired`, the FORCES record's seek from `alone`. `first_contact` for the aids stays as it is. The default `PreferredVelocity::response_time` is Demo's choice. `PrepareTick` keeps copying `max_speed`, `max_acceleration` and `clearance` into `AvoidanceSettings`: that is Demo's tuning.
3. **Docs:** Demo's README names the mechanism: line 22 (`steer` and reciprocal `avoid_collisions`) and *Steering*, line 292 ("Reciprocal avoidance asks `avoid_collisions` for a velocity…"): reciprocal avoidance seeks the target with `reciprocal_steer`, `steer`'s arrival as the preferred velocity of `avoid_collisions`, which keeps the horizon free of the snapshot's neighbors.
4. **No media, no allowlist change:** nothing drawn changes, and the removed lines hold no mathematics on `tools/math_check/allowlist.txt`.
5. **Order with the rotated-obstacles adoption** (Kinetra-Lab, after #148): both change `local_acceleration`, in different hunks (that one the terrain loop and `PrepareTick`, this one the seek and the forces). Whichever merges second merges Lab `main` first; neither changes the other's results.

The trial diff for Demo, as run:

```diff
diff --git a/labs/demo/src/world/tick.cpp b/labs/demo/src/world/tick.cpp
index b63b8a3..f3021f0 100644
--- a/labs/demo/src/world/tick.cpp
+++ b/labs/demo/src/world/tick.cpp
@@ -130,18 +130,17 @@ Vec2 local_acceleration(TickContext &context, std::size_t id, Vec2 target, Avoid
             aids->sensed.push_back({obstacle.position, bounding_radius(obstacle)});
     }
     if (reciprocal) {
-        // steer_forces() returns steer()'s acceleration bit for bit, and with it the velocity
-        // the body wants, for the aids and the recorded forces.
-        const auto seek =
-            aided || record.records_forces() ? steer_forces(body, target, {}, steering) : SteerForces{};
-        const auto preferred =
-            body.velocity +
-            (aided || record.records_forces() ? seek.acceleration : steer(body, target, {}, steering)) *
-                steering.response_time;
         const AvoidanceAgent self{id, body.position, body.velocity, bounding_radius(body)};
-        const auto result = avoid_collisions(self, preferred, agents, dt, avoidance);
+        // reciprocal_steer_forces() returns reciprocal_steer()'s result bit for bit, and with it
+        // the velocity the body wants and what it would do alone, for the aids and the recorded
+        // forces.
+        const auto steered = aided || record.records_forces()
+                                 ? reciprocal_steer_forces(self, target, agents, dt, steering, avoidance)
+                                 : ReciprocalSteerForces{.result = reciprocal_steer(self, target, agents, dt,
+                                                                                    steering, avoidance)};
+        const auto &result = steered.result;
         if (aids) {
-            aids->wanted = seek.desired;
+            aids->wanted = steered.desired;
             if (const auto contact = first_contact(self, agents, avoidance)) {
                 const auto &neighbor = agents[contact->neighbor];
                 Body outline;
@@ -154,12 +153,11 @@ Vec2 local_acceleration(TickContext &context, std::size_t id, Vec2 target, Avoid
             record.count_limited();
         if (record.records_forces()) {
             // Seek is what the agent would do alone, avoidance what its neighbors changed.
-            const auto alone = avoid_collisions(self, preferred, {}, dt, avoidance).acceleration;
-            record.set_forces(handle, SteerForces{.seek = alone,
+            record.set_forces(handle, SteerForces{.seek = steered.alone,
                                                   .separation = {},
-                                                  .avoidance = result.acceleration - alone,
+                                                  .avoidance = result.acceleration - steered.alone,
                                                   .acceleration = result.acceleration,
-                                                  .desired = seek.desired,
+                                                  .desired = steered.desired,
                                                   .encounter = std::nullopt});
         }
         return result.acceleration;
```

**i4sim** (not part of the program; for the `update` choice): its reciprocal profile in `labs/i4sim/src/simulation/mover_steering.cpp` becomes `reciprocal_steer_forces(self, target, around.agents, 1, recovery, avoidance, kinetra::PreferredVelocity::update)`, with `m.forces.seek = steered.seek` and `aids->wanted = steered.desired`. In the same trial every i4sim test passes unchanged; with `response_time` instead, 5 of its reciprocal pressure cases fail.

---
_Generated by [Claude Code](https://claude.ai/code)_
