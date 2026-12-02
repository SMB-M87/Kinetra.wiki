# feat(simulation): sleeping bodies in World

*Pull request [SMB-M87/Kinetra#144](https://github.com/SMB-M87/Kinetra/pull/144), merged 2026-12-02 from `feat/world-sleeping-bodies`.*

## Problem

`kinetra::World` has no notion of a sleeping body, so Demo in Kinetra-Lab keeps its own by hand. Its tick pipeline fixes every sleeping agent's body inside the world in `NavigateAgents` (`motion = fixed`, velocity and angular velocity zero, the whole body saved in `TickContext::sleeping`) and puts each saved body back after `World::step` in `StepWorld` (`labs/demo/src/world/tick.cpp`, `NavigateAgents::run` and `StepWorld::run`; `labs/demo/include/demo/world/tick.h`, `TickContext::sleeping`). That is a mechanism without a game rule that an application fills in by hand; the refactor program lists *sleeping bodies* among Demo's replacements after its split ([program, Demo row](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#lanes), [ADR 0019](https://github.com/SMB-M87/Kinetra/wiki/2026-11-29-decision-0019-mechanisms-without-game-rules), [engine or application](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application)). *When* an agent sleeps (outside the active area) is Demo's rule and stays in Demo.

**Goals.** A general, headless sleep facility in `World`: put a body to sleep and wake it, with what `step()` does with a sleeping body and the wake rules spelled out in `///` contracts. Additive: every existing caller builds and behaves unchanged, every existing Kinetra test and recording stays identical, and a world in which nothing sleeps steps exactly as before. Made general as ADR 0019 asks: its tests run translated and at other scales.

**Non-goals.** Lab's adoption (Demo using it instead of its fix and restore) is a separate Lab pull request, described at the end. No automatic sleep (a speed threshold) and no wake on contact; no change to `step()` for a world without sleepers.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where sleep lives | A flag per body in `World` (`std::vector<bool> asleep_`, parallel to `bodies_` and `handles_`), not a `Body` field or a `Motion` value | The free functions on a `Body` (`collide`, `resolve_contact`, `integrate`, the sweeps) have no use for sleep, so a field would be a fourth meaning they all ignore; and a flag outside the body is not lost when a caller assigns a whole body anew, which Demo does |
| API | `sleep(BodyHandle)`, `wake(BodyHandle)`, `asleep(BodyHandle)`; an unknown handle throws `std::out_of_range` and changes nothing; both setters are idempotent and change no field of the body | Handles are the stable name since #141; an index caller writes `world.sleep(world.handle(i))`. Two verbs rather than `set_asleep(bool)`, after the conventions' rule against boolean flag parameters |
| What a sleeping body does in `step()` | Takes part as a `Motion::fixed` body: not integrated, no gravity or acceleration, no impulse or correction moves or turns it, others collide with it as with a wall in its index's place in the order; not counted toward the swept-event budget | Exactly what Demo's hand-kept sleepers are today, so Demo can adopt it without a new recording; "still collides as static" is the behavior an application wants from a frozen body that others must not walk through |
| What it keeps | Every field bit for bit: `step()` saves the sleeper's motion, position, velocity and angular velocity, sets `motion = fixed`, and puts the four back when it ends, also when it throws (a scope guard) | Leaving the body alone is not enough: a contact adds zero times a fixed body's inverse mass to its position, velocity and angular velocity, which turns a `-0` into `+0`. The four are exactly the fields `step()` writes in a fixed body (its angle is never written; mutation tests below prove each of the four is needed and the angle is not). Velocity is not zeroed: `step()` never reads a fixed body's velocity (`linear_velocity`, `point_velocity` and `inverse_mass` all check the motion), so zeroing changes no bit |
| Wake rules | Only the caller wakes a body; a woken body goes on from its stored state plus whatever the caller changed in between. No automatic sleep, no wake on contact | When something sleeps is application policy (Demo: outside the active area), and an automatic rule would need thresholds that are tuning values. Demo's sleepers are never woken by contact either. A later automatic mode can be added as an option without changing this contract |
| Lifetime of the flag | Follows the body: swap-remove carries it with the moved body, `insert`/`add` give an awake body (also in a sleeper's freed slot), `clear` forgets it, a copy copies it | The same rule as handles: the state of a body is the body's, whatever its index |
| Where in `step()` | After validation, before the fixed index is checked | Validation first, so an invalid world throws before any change; before the check, so that a steady set of sleepers enters the fixed grid once and keeps it (as Demo's fix before `step` did) |

**How it works.**

```mermaid
flowchart LR
    V[validate every body] --> F["freeze: for each asleep_[i]<br/>save motion, position, velocity, angular velocity;<br/>motion = fixed"]
    F --> S["unchanged step: fixed-index check,<br/>substeps, sweeps, corrections"]
    S --> T["thaw (scope guard, also on throw):<br/>put the saved fields back"]
```

*Takeaway:* `step()` itself is unchanged; a sleeping body is a fixed body for its duration and its saved fields come back afterwards. A world without sleepers runs the same code plus one scan of a bit vector.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A sleeper keeps every field; a woken one goes on from it | `kinetra_world_sleep`: 30 steps under gravity with velocity, acceleration, angle and spin, compared bitwise; after `wake` one step equals a world that never slept | Contract |
| Physics with a sleeper equals the hand-kept fix and restore (Demo's replacement) | `kinetra_world_sleep`: a seeded 240-tick run of 33 bodies (circles, boxes, pentagons; dynamic, controlled, fixed interleaved) with random sleeps and wakes, a removal and an insertion, bit for bit against the same bodies fixed and restored by hand, statistics included; in place, translated to (1000, -500), and at 0.01 and 10 times the scale | Contract |
| Collides as static | A ball comes to rest on a sleeping dynamic shelf that neither falls nor moves (three frames); a sleeper the caller moves is met at its new pose | Contract |
| Every bit, signed zeros included | A sleeper with `-0` position, velocity, angle and angular velocity under a resting ball, first and second in the order | Contract |
| Lifetime | Swap-remove, `insert`/`add`, a sleeper's freed slot, `clear()`, copies | Contract |
| Invalid input | Unknown handles (default, removed, wrong generation, never given) throw from all three and change nothing; a throwing step leaves sleepers as they were | Contract |
| Additive | Every existing Kinetra suite (incl. `mixed_world_fingerprint`); Lab `main` built against this branch, unchanged | Contract, scenario |
| Public API from outside | The consumer sleeps a body under gravity and wakes it | Consumer |
| Lab's adoption keeps every recording | Lab `main` with Demo adopted locally (trial, not pushed) against this branch | Scenario |
| Performance | Release benchmark before and after, with fingerprints | Manual |

## What and why

Adds sleeping bodies to `kinetra::World` (`sleep`, `wake`, `asleep` by `BodyHandle`): during `step()` a sleeping body takes part as a fixed body and afterwards keeps every field bit for bit, so an application no longer has to fix and restore its sleepers around the step. The engine half of Demo's sleeping-agent replacement. Additive: no existing signature or behavior changes. Tests in a new suite `kinetra_world_sleep`, the consumer sleeps and wakes a body, and the contract is documented in `physics.h`, the [math and physics page](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/math-physics.md#sleeping-bodies) and the simulation README.

Refs #122
Refs SMB-M87/Kinetra-Lab#237

## Verification

Level **Full** (public header, CMake, docs). Everything CI runs on Linux was run locally on Ubuntu 24.04; the Windows MSYS2 jobs (UCRT64 GCC, CLANG64) could not run here, see the libc++ stand-in. The CI, ASan and headless workflows ran at `ac23a73`; the head `655ad12` only rewords a `///` comment in `physics.h`, and the dev build, libc++ build and consumer ran at the head.

| Check | Command | Result |
| --- | --- | --- |
| Dev build (Debug, `KINETRA_WARNINGS`) and tests | `cmake --build --preset dev -j4 && ctest --preset dev -j4` | Passed, 660/660, no warnings |
| CI workflow (Release, warnings as errors, graphics on software GL) | `xvfb-run -a cmake --workflow --preset ci` | Passed, 688/688 |
| ASan + UBSan | `cmake --workflow --preset asan` | Passed, 600/600 |
| Headless | `cmake --workflow --preset headless` | Passed, 600/600 |
| Clang 18 with libc++ (stand-in for Windows CLANG64), warnings as errors | `CXX=clang++-18 cmake -S . -B build-libcxx -G Ninja -DCMAKE_BUILD_TYPE=Debug -DKINETRA_BUILD_RUNTIME=OFF -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON -DCMAKE_CXX_FLAGS=-stdlib=libc++ -DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++`, build, `ctest` | Passed, 600/600 |
| External consumer | `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer` | Passed (exit 0; the new check returns 49 on failure) |
| clang-format 23.1.5 | `clang-format --dry-run --Werror include/kinetra/simulation/physics.h src/simulation/physics.cpp tests/world_sleep_tests.cpp tests/consumer/main.cpp` | Passed |
| Docs and copies | `python3 tools/check_docs.py`; `python3 tools/check_copies.py --term 'sleeping bodies' --term 'sleep' --term 'asleep'`; `git grep -n -i sleep` | Passed: all links resolve; every hit is the new text or unrelated (frame pacer, test rules) |
| **Lab unchanged** against this branch | Kinetra-Lab `main` (`647af28`, pointer `9ba28c4`): `cmake --preset headless -DKINETRA_SOURCE_DIR=<this checkout> && cmake --build --preset headless -j4 && ctest --preset headless -j4` | Passed, 510/510, no warnings |
| **Lab with Demo adopted** (trial, not pushed) | The same on `main` with the patch under *Lab's adoption* | Passed, 510/510: every recording identical |
| **Lab #312 with Demo adopted** (trial, not pushed) | The same on Kinetra-Lab#312's head `ba923d3` (Demo on handles), with the handle form of the patch | Passed, 511/511: every recording of #312 identical |

**The recordings do cover sleepers.** In the adopted trial on `main`, leaving the `sleep()` call out (sleepers then integrate) fails 6 tests: both crowd characterizations through streamed chunks, *Terrain under legacy steering*, *Terrain with passing*, *the player's route through streamed Terrain with teleports*, and the tick-systems case. So the 510/510 above is evidence, not a run that never sleeps.

**Failure evidence for the new tests** (each change made in `physics.cpp`, `kinetra_world_sleep_tests` run, then restored and rerun green):

| Mutation | Cases that fail |
| --- | --- |
| No freeze (sleep ignored by `step`) | 3, among them the bit-for-bit run against hand-kept sleep and the ball on the shelf |
| No thaw at all / motion not put back | 4, among them every-field-kept and the bit-for-bit run |
| Position, velocity or angular velocity not put back (each on its own) | *a sleeping body under a resting body keeps the sign of its zero fields* (the first version of this case passed for velocity and angular velocity; it now runs with the sleeper first and second in the order and `-0` in every field) |
| Swap-remove does not move the flag | *sleep moves with its body through swap-remove…* |
| `clear` keeps the flags | *sleep moves with its body through swap-remove…* |
| `insert` gives a sleeping body | 5 |
| Angle not saved and put back; velocity and angular velocity zeroed or not | No case fails: equivalent mutants, since `step()` never writes a fixed body's angle and never reads its velocity. Both were removed from the code (see *Decisions*) |
| Freeze after the fixed-index check instead of before | No case fails: equivalent in results; it only rebuilds the fixed grid every step |

**Performance** (Release `-O3`, 7 runs each, alternating, `main` at `4507e4c` against this branch; a scratch benchmark using only `add`, `body`, `step` and, on the branch, `sleep`):

| Scene | `main` median / min | Branch median / min | Fingerprint of the final state |
| --- | --- | --- | --- |
| 400 dynamic circles and boxes falling into a fixed bin, 600 steps | 4.21 s / 4.02 s | 4.27 s / 4.04 s | Identical (`80fdfce2e52db6ac`) |
| 48 controlled walkers among 600 fixed boxes, 2400 steps | 0.781 s / 0.739 s | 0.754 s / 0.743 s | Identical (`38e17174fc1c8c1f`) |
| The walkers with 12 asleep every step: `World::sleep` against fix and restore by hand | — | 0.621 s / 0.584 s against 0.599 s / 0.587 s | Identical to each other (`a3acd1062285f54f`) |

`step()` without sleepers runs the same code plus one scan of a bit vector, so the differences are run-to-run noise (minimums within 1 %). Sleep costs what the hand-kept version costs.

**GitHub Actions on head `655ad12`:** passed: `linux`, `windows (UCRT64)`, `windows (CLANG64)`, `changes` and `checks`.

## Review notes

Author's review of the final diff against `main`, with the review checklist:

- **Found and fixed: a contract that promised more than the code did.** The first draft zeroed a sleeper's velocity and angular velocity and saved its angle; mutation tests showed all three change no bit (a fixed body's velocity is never read, its angle never written). They were removed, and the `///` summary now says the velocity is not read instead of "zero velocity".
- **Found and fixed: a test that passed under its mutation.** See the signed-zero row under *Verification*.
- **Exception safety.** `step()` validates every body before freezing, so an invalid world throws with nothing changed; anything thrown later (`std::runtime_error` from a sweep, `std::bad_alloc`) still thaws every sleeper through a scope guard; `insert` rolls the flag back with the others. The throw-after-freeze path is not reached by a test (it needs a sweep that fails to reconstruct a contact).
- **Copies and moves.** `asleep_` and the scratch `frozen_` are vectors, so a copy keeps sleep and a moved-from world is an empty one, as with the other members (#141's rule).
- **Additive.** No existing signature, member meaning or step changes; Kinetra's suites, Lab `main` and Lab #312 are unchanged against this branch.
- **Not in scope:** automatic sleep after a time below a speed, and wake on contact. Both need tuning values (application policy today); they can come later as an option without changing this contract.
- Merge order: this pull request first; Lab's adoption follows in its own pull request with a pointer to the merge commit.

## Lab's adoption

A separate Kinetra-Lab pull request after this merges, in Demo's lane. Its trial is green on both Lab `main` and Kinetra-Lab#312 (steps above). Since #312 (Demo on handles) is open and touches the same files, the adoption is easiest **on top of #312** once it merges; the steps below are in #312's form, with the `main` form in brackets.

1. **Pointer.** Move `external/Kinetra` to this pull request's merge commit (the `lab-pointer` workflow opens that move on its own; the adoption builds on it).
2. **`BodyStore`** (`labs/demo/include/demo/world/body_store.h`): add `sleep(kinetra::BodyHandle body)` and `wake(kinetra::BodyHandle body)`, forwarding to `world_.sleep` / `world_.wake` [on `main`: `sleep(std::size_t id)` with `world_.handle(id)`].
3. **`NavigateAgents::run`** (`labs/demo/src/world/tick.cpp`): a sleeping agent calls `tick.bodies.sleep(agent.body())` and continues; an awake one calls `tick.bodies.wake(agent.body())` before it navigates. Nothing is fixed, zeroed or saved by hand any more. Setting the flag every tick keeps it right without tracking wake transitions, and survives `arrange`'s rebuild [and, on `main`, every rebuild].
4. **`StepWorld::run`** only steps: the restore loop goes. **`TickContext::sleeping`** goes from `tick.h`, and the comments of `NavigateAgents`, `StepWorld` and the tick in Demo's README (*Physics*: "Afterwards the sleeping agents get back their exact state" becomes "sleeping agents sleep in `World`, which keeps their state").
5. **`PrepareTick` stays as it is**: its snapshot still copies sleeping agents as fixed, still bodies for steering and passing, which read the snapshot, not the world (`passing_adapter.cpp` and `local_acceleration` were checked).
6. **Tests:** `world_classes_tests.cpp`, *the tick's systems hold the sleeping agents still…*: replace the `tick.sleeping` checks after `NavigateAgents` by `bodies.world().asleep(movers[1])` and `!bodies.world().asleep(movers[2])`; its checks after `StepWorld` stay and pass.
7. **Which recordings change: none.** Predicted from `kinetra_world_sleep`'s bit-for-bit case and confirmed by the trials: every Demo, Dotio and i4sim recording passes unchanged with the adoption (510/510 on `main`, 511/511 on #312), and the five recordings that run with sleeping agents fail when sleep is left out. So the adoption needs no new recording and no approval of one; it is a refactor with the same bits.

The trial diff on #312, as run:

```diff
--- a/labs/demo/src/world/tick.cpp
+++ b/labs/demo/src/world/tick.cpp
-        auto &body = tick.bodies.body(agent.body());
         if (!agent.active()) {
-            tick.sleeping.emplace_back(agent.body(), body);
-            body.motion = Motion::fixed;
-            body.velocity = {};
-            body.angular_velocity = 0;
+            tick.bodies.sleep(agent.body());
             continue;
         }
+        tick.bodies.wake(agent.body());
+        auto &body = tick.bodies.body(agent.body());
 ...
 void StepWorld::run(TickContext &tick) {
     tick.bodies.step(tick.dt);
-    for (const auto &[id, body] : tick.sleeping)
-        tick.bodies.body(id) = body;
 }
```

https://claude.ai/code/session_01X7aQDGF7WYNawwoiGFEVat

---
_Generated by [Claude Code](https://claude.ai/code)_
