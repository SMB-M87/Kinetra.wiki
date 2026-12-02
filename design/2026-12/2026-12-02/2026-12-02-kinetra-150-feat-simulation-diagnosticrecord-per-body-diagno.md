# feat(simulation): DiagnosticRecord, per-body diagnostics that follow a choice made while paused

*Pull request [SMB-M87/Kinetra#150](https://github.com/SMB-M87/Kinetra/pull/150), merged 2026-12-02 from `feat/diagnostic-record`.*

## Problem

Kinetra-Lab #320 made the AIDS and FORCES layers of Demo, i4sim and Dotio follow a selection or layer change made while the simulation is paused. Demo and i4sim did that with the same rule-free mechanism, written twice (SMB-M87/Kinetra-Lab#322):

- **The choice.** `demo::AidedBodies` (`labs/demo/include/demo/world/motion_aids.h`) and `i4sim::AidedMovers` (`labs/i4sim/include/i4sim/simulation/motion_aids.h`) are the same enum: none, the selected body, every body.
- **The bookkeeping.** `demo::SteeringRecord` (`labs/demo/include/demo/world/steering_record.h`) keeps per body the forces and aids of the last tick, what they were filled for (`filled_forces_`, `filled_aids_`, the aided body) and says through `current(selected)` whether that is still the choice; `restart()` begins it again for the same movers. `i4sim::detail::MoverSteering` (`labs/i4sim/include/i4sim/simulation/detail/mover_steering.h`) keeps the aids per mover with `filled_diagnosis_`, `filled_aids_` and `filled_mover_`, and makes the same decision inside `refill()`.
- **The refill outside the pipeline.** `demo::Simulation::refresh_record()` (from `Application::advance`) and `MotionStep::refill_steering()` (from `i4sim::Simulation::advance`) run beside the tick's `kinetra::Pipeline`, not as a named step.
- **Three policies.** i4sim keeps its inputs opt-in, Demo always, Dotio records everything always; no rule says which a lab should do.

Under [ADR 0019](https://github.com/SMB-M87/Kinetra/wiki/2026-11-29-decision-0019-mechanisms-without-game-rules) a rule-free mechanism with two users belongs in Kinetra, made general, with the labs' values as parameters (SMB-M87/Kinetra#123, [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#decisions)).

Goals:

1. One record of per-body diagnostics in Kinetra that knows the choice it was filled for (forces on or off; aided bodies none, selected or all, with the selected one), says whether it is current, and begins again for a new choice.
2. A named step for the refill, which fits `Pipeline` as a tick system.
3. Demo and i4sim can replace their own code one for one, with no change in a recorded result or capture; the steps are in *Lab's adoption*.
4. One documented rule for when a lab keeps its inputs (always or opt-in) and when it records everything always.

Non-goals: Lab's adoption itself (its own pull request, after this merges); the replay of a tick's steering, which reads each lab's own inputs and stays in the lab; Dotio, which keeps recording always under the rule.

## Decisions

The coordinating session handed the design to this session within the brief of Lab #322; no question was left for the user.

| Decision | Choice | Why |
| --- | --- | --- |
| Where | `kinetra/simulation/diagnostic_record.h`, header-only in `Kinetra::Simulation` | The record is simulation state that a tick fills and a view reads, like `EventLog`; it is headless and needs no view type. Beside `pipeline.h`, whose `TickSystem` the step uses |
| What the record holds per body | The application's `Aids` and, optionally, its `Forces`; `NoForces` for an application that keeps its forces in its own bodies | Demo keeps both in its record; i4sim writes forces into `Mover::forces`, which the motion itself reads, and keeps only the aids |
| Key | A template parameter with a `DiagnosticSlot`: `BodyHandle` (its slot) by default, `std::size_t` for an index | Demo names movers by handle, i4sim by index. An entry stores its key, so a stale handle in a reused slot finds nothing |
| The choice | `DiagnosticChoice<Key>`: `forces`, `aided` (`AidedBodies`: `none`, `selected`, `all`) and `selected`; equality ignores `selected` unless it counts | Both labs' enum and selection in one value. The selection is part of the choice (`select()`), as in i4sim's `record_aids(movers, selected)`, instead of an argument of each call, as in Demo |
| When it is current | `filled() == choice()`. Switching forces or aids off drops them and is current at once; switching on, or another selection under `selected`, needs a fill | Demo's rule. i4sim kept its diagnostic forces when switched off and skipped the refill on the way back on; under the shared rule it refills then, which gives the same values (the replay is a function of the kept inputs) |
| Refilling | `begin(bodies, DiagnosticInputs::kept)` keeps the keys; `needs_refill()` is `replayable() && !current()`; `restart()` begins again for the kept keys; `forget()` drops entries and keys when the bodies change | The record can then say on its own whether a refill is due, so the step needs only the record and the replay |
| The named step | `RefillDiagnostics<Replay>`: a tick system that, when the record needs a refill, calls `restart()` and the lab's `Replay::run(context)`; `Replay::record(context)` names the record (`DiagnosticReplay` concept). It runs once per frame after the frame's ticks, in a `Pipeline` of frame steps or directly | The refill must run in a frame without a tick, so it cannot be a system of the tick's pipeline; as a tick system it reads like one and takes `SystemTimes`. A replay that throws leaves the record forgotten, so a view never shows half a choice |
| Keep or record always | One rule in the module guide: replay by default; keep always unless keeping costs a measurable share of a headless tick, then opt-in, switched on by the interactive view; record always only when a fill cannot be replayed without moving the world and recording every body costs next to nothing | Matches the three labs as they are: Demo moves its snapshot (no copy), i4sim's copies cost 4 % in its large benchmark, Dotio's update moves enemies |

How it works:

```mermaid
sequenceDiagram
    participant V as debug view
    participant R as DiagnosticRecord
    participant T as tick (Pipeline)
    participant F as RefillDiagnostics
    V->>R: choose / record_aids / select
    T->>R: begin(bodies, kept)
    T->>R: start_aids, set_forces for aided() bodies
    Note over V,F: paused: no tick runs
    V->>R: select(other body)
    F->>R: needs_refill()? yes
    F->>R: restart()
    F->>F: Replay::run(context): steer again from kept inputs
    F->>R: start_aids, set_forces
    R-->>V: aids(body), forces(body)
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The choice: aids per body, equality that ignores a selection that does not count | `diagnostic_record_tests.cpp` | Targeted |
| A fill over several bodies records only what is chosen; lookups by handle, a stale handle in a reused slot, a body outside the fill | `diagnostic_record_tests.cpp` | Targeted |
| Current and needs_refill through alternating choices (forces on and off, none, selected A, selected B, no selection, all); switching off drops at once | `diagnostic_record_tests.cpp` | Targeted |
| Handles after a change: forget(), a new fill whose slot holds a later generation, fewer bodies | `diagnostic_record_tests.cpp` | Targeted |
| Index keys with `NoForces`, as i4sim uses it | `diagnostic_record_tests.cpp` | Targeted |
| Invalid input: unknown enum values, start_aids or set_forces outside the choice or the fill, restart without kept inputs; nothing changes | `diagnostic_record_tests.cpp` | Targeted |
| `RefillDiagnostics`: a paused run through alternating choices gives, after each refill, exactly the record a tick under that choice gives; no refill when current or not kept; a throwing replay forgets; in a `Pipeline` with a hook | `diagnostic_record_tests.cpp` | Targeted |
| An external consumer uses the header | `tests/consumer/main.cpp` | Full |
| Lab builds and passes its tests unchanged with this branch as `external/Kinetra` | Lab dev preset, all CTest entries | Full |
| Every platform | CI `checks` on Ubuntu and Windows | Full |

## Lab's adoption

Lab follows in its own pull request on Lab #322, after this merges and the pointer moves. No step changes what a tick computes, so every recorded result and capture stays; the lab's own tests of #320 (paused selection and layers against a copy that recorded everything) are the check. Kinetra's names match Demo's, so most calls keep their name.

**Demo**

1. `demo::AidedBodies` becomes `kinetra::AidedBodies` (same values); remove it from `world/motion_aids.h`.
2. `SteeringRecord` becomes `kinetra::DiagnosticRecord<MotionAids, kinetra::SteerForces>` (key `BodyHandle`, the default). `record_forces`, `record_aids`, `records_forces`, `aided_bodies`, `aided`, `start_aids`, `set_forces`, `forces`, `aids` and `forget` keep their names and meaning. `avoidance_limited`/`count_limited` move out of the record: a counter in `TickContext` that `SteerAgents` adds to and `Simulation` keeps after the tick, so a refill still cannot count.
3. `record_.begin_tick(movers, selected)` in `Simulation::update` becomes `record_.select(selected_body()); record_.begin(bodies_.movers(), kinetra::DiagnosticInputs::kept);` (Demo keeps always under the rule: its inputs are the tick's snapshot, moved, not copied).
4. `refresh_record()` becomes the named step: `kinetra::RefillDiagnostics<ReplaySteering>`, where `ReplaySteering::record(context)` returns the record and `ReplaySteering::run(context)` is today's `record_steering` loop (each `steered` body with `record.diagnosed(handle)` through `local_acceleration`). `Application::advance` selects (`record.select(selected_body())`) and runs the step once per frame after the ticks, where it calls `refresh_record()` now. `current(selected)` and `restart(movers, selected)` disappear: the step asks `needs_refill()` and calls `restart()`, which uses the movers the tick began with (the same ones; streaming, `arrange` and eviction call `forget()`).
5. Fold `SteeringScope` into the tick's context, so `local_acceleration` reads one context in a tick and in the replay (issue #322).
6. Tests: `world_classes_tests.cpp` cases on `SteeringRecord` become cases on the counter and the replay; the Kinetra record has its own suite. After `forget()` the record is not refilled (Demo restarted it empty); both show nothing until the next tick.

**i4sim**

1. `i4sim::AidedMovers` becomes `kinetra::AidedBodies` (same values: `none`, `selected`, `all`); `Simulation::record_aids(AidedBodies, std::optional<std::size_t>)` keeps its shape.
2. In `MoverSteering`, `aided_`, `aided_mover_`, `aids_`, `filled_diagnosis_`, `filled_aids_`, `filled_mover_` and `diagnose_forces_` become one `kinetra::DiagnosticRecord<MoverAids, kinetra::NoForces, std::size_t> record_`. The forces stay in `Mover::forces`, which the motion reads; `NoForces` leaves them there.
3. `diagnose_forces(on)` → `record_.record_forces(on)`, `diagnosing_forces()` → `record_.records_forces()`; `record_aids(movers, selected)` → `record_.record_aids(movers); record_.select(selected);`; `aids(mover)` → `record_.aids(mover)`.
4. `begin_tick`: `record_.begin(std::views::iota(std::size_t{0}, movers), keep_inputs_ ? kinetra::DiagnosticInputs::kept : kinetra::DiagnosticInputs::dropped)` (opt-in under the rule: 4 %). `run`/`steer`: `aided(index)` → `record_.aided(index)`, `aids_[index].emplace()` → `record_.start_aids(index)`, `diagnose_forces_` → `record_.records_forces()`.
5. `refill` becomes the named step `kinetra::RefillDiagnostics<ReplaySteering>` with `record(context)` returning `record_` and `run(context)` the loop over `kept_` with `record_.diagnosed(i)`; `MotionStep::refill_steering` runs it, and `Simulation::advance` still calls it after the ticks.
6. Two differences that change no value: switching diagnosis off and on again while paused now refills once more (the shared rule drops the fill's forces on off; the replay writes the same `Mover::forces` from the same kept inputs). And when `keep_steering(true)` comes after a tick that kept nothing, the record stays that tick's until the next tick instead of clearing its aids; the controller turns keeping on before the first tick, so no run reaches it.

**Dotio** stays as it is: under rule 4 it records always, because its `Enemy::update` moves the enemy and its neighbors.

## What and why

New header-only `kinetra/simulation/diagnostic_record.h`: `DiagnosticRecord<Aids, Forces, Key>`, the per-body record of what a tick diagnosed for the debug views, which knows the choice it was filled for (`DiagnosticChoice`: forces on or off, `AidedBodies` none, selected or all, and the selected body), says whether it is current, and begins again for a new choice from the tick's kept bodies; and `RefillDiagnostics<Replay>`, the named step that fills it again once per frame, also while paused. The module guide gains the section *Diagnostics of a paused simulation* with the one rule for when a lab keeps its inputs (always, opt-in) and when it records always. Lab's Demo and i4sim replace their own copies in a later pull request (*Lab's adoption*). Refs SMB-M87/Kinetra-Lab#322, SMB-M87/Kinetra#123.

## Verification

- `cmake --preset dev && cmake --build --preset dev && ctest --preset dev -j3`: 100 % of 712 tests passed, no warnings (`KINETRA_WARNINGS`).
- New suite `kinetra_diagnostic_record`: 10 cases, 210 assertions. Failure evidence: with `current()` comparing only the aided kind, 4 cases fail (10 assertions), the paused refill among them.
- External consumer: `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer`: exit 0 (new check 55).
- Kinetra-Lab unchanged (main `5b472b1`) with `external/Kinetra` at this branch (`0ba61a0`, the only commit that touches code Lab compiles): `cmake --preset dev && cmake --build --preset dev -j4 && ctest --preset dev -j4`: built without warnings, 100 % of 580 tests passed, soak tests included.
- `python3 tools/check_docs.py`: all links resolve; `clang-format --dry-run --Werror` on the changed C++ files.
- CI `checks` on Ubuntu and Windows: see the checks of the head commit.

## Review notes

- **Not a geometry move.** The record holds no unit or tolerance, so the rule to test under translation and another scale does not apply; the paused-refill case runs a `World` of five movers instead.
- **The choice is read during a fill.** `aided()` and `records_forces()` answer for the choice now; begin() fixes `filled()` to it, and a lab does not change the choice during a fill. `start_aids` and `set_forces` throw outside the choice or the fill, which also catches that mistake.
- **i4sim differences**, both without a changed value, are listed in *Lab's adoption*, i4sim step 6.
- **Memory** grows with the largest slot of a fill, as Demo's record did; i4sim's indices and World slots are dense.


---
_Generated by [Claude Code](https://claude.ai/code)_
