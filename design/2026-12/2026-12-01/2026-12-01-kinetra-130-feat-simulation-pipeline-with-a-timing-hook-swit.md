# feat(simulation): Pipeline with a timing hook, switches and Every<N, System>

*Pull request [SMB-M87/Kinetra#130](https://github.com/SMB-M87/Kinetra/pull/130), merged 2026-12-01 from `ccr-6a8c4736-vqho7a`.*

First step of the refactor program's base step ([Kinetra-Lab#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236)): `kinetra::Pipeline` with its timing hook, its switches and `Every<N, System>`. Kinetra only; no Lab change, since no lab uses it yet.

## Problem

Each lab writes its tick as a function of calls in a fixed order, with buffers shared between the parts: Dotio's `GameTick::run` (`labs/dotio/src/frame/tick.cpp:8-36`), with its own phase counter for the enemies' decision on every third tick, Demo's scene step and i4sim's `MotionStep`. The [refactor program](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline) settled on 2026-11-30 that every lab expresses its tick with one Kinetra template, with a time per system through an optional hook and a run-time switch per system.

Goals:

- A pipeline runs the systems of a tick in a compile-time order on the lab's context type, each checked by a concept.
- Every system can be switched off at run time; a switched-off system changes nothing unseen.
- An optional hook gives a time per system and costs nothing without it; timing writes nothing the simulation reads.
- `Every<N, System>` runs a system on every N-th tick and keeps its phase, counting as Dotio's `GameTick` does (on calls N, 2N, …).

Non-goals: `StateMachine`, `EventLog`, `ContactTracker` and `LayerSet` (the next steps of #236); moving any lab onto the pipeline (Dotio's step onto the base, then each lab's lane); the debug-menu rows for the switches, which the labs add when they adopt it.

## Decisions

Settled with the user on 2026-11-30 in the program's grilling and not asked again: `Pipeline<Context, Systems...>` with `run(Context&)` checked by a concept; a time per system through an optional hook that costs nothing without it; every system switchable at run time, guarded by [the pipeline's rules](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-pipeline); `Every<N, System>` keeps the phase, and whether it ran reaches the lab's context.

Details this step chose within that design, none of them load-bearing for a lab yet:

| Decision | Choice | Why |
| --- | --- | --- |
| Where | `include/kinetra/simulation/pipeline.h`, header-only | All three are templates; headless, so the simulation layer |
| A switched-off system | Not called at all, so its own state waits; an `Every`'s phase does not count while it is off | One meaning of "off" for every system; the alternative, a phase that counts on, needs the pipeline to tell a skipped system that a tick passed |
| Whether `Every` ran | The wrapped system writes what it did, that it ran included, to the context itself; `Every::ran()` also says it | `Every` cannot know the lab's context type's fields; Dotio's `Decide` sets `decided` in its context as `GameTick::run` returns it today |
| The hook | A `PipelineHook` concept: `before(i)` and `after(i)` around each system that runs; `run(context)` passes an empty, inlined hook | Simplest form a clock fits in; a system that is off is not reported, so a timer adds nothing for it |
| Timing | `SystemTimes<Count, Clock = steady_clock>` sums seconds per system until `clear()`; the clock is held by value | A frame runs several ticks, so a per-frame view wants their sum; a clock object lets tests step time by hand without global state |
| Switch API | `enable(i)`, `disable(i)`, `enabled(i)`, `all_enabled()`, throwing `std::out_of_range` for an index past the last system | No boolean parameter (conventions); `all_enabled()` is what a summary needs to say that a run had a system off |

```mermaid
flowchart LR
    T["tick: pipeline.run(context, hook)"] --> S0["system 0"]
    S0 --> S1["Every#lt;3, Decide#gt;<br/>Decide on calls 3, 6, …"]
    S1 --> S2["system 2"]
    S2 --> D["context: what the tick did"]
    H["hook: before(i), after(i)<br/>(SystemTimes reads a clock)"] -.-> S0 & S1 & S2
    X["disable(i): a debug switch"] -.->|skipped, state kept| S2
```

*Takeaway:* the order is fixed by the type; a switched-off system is not called at all, and the hook only watches.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Order, state between ticks, construction from systems, copies | `kinetra_pipeline` cases on a log context | Targeted |
| Switches: default on, skip, resume from kept state, invalid index | `kinetra_pipeline`, each mutation-checked | Targeted |
| Hook: around each system that runs, with its index; same run with and without; a throwing system | `kinetra_pipeline` | Targeted |
| `Every`: calls N, 2N, 3N; phase; `Every<1>`; context written; phase kept while off; `N <= 0` rejected | `kinetra_pipeline` and `static_assert`s on the concepts | Targeted |
| `SystemTimes`: sums, off adds nothing, `clear()`, only between `before` and `after`, invalid index | `kinetra_pipeline` with a clock stepped by hand | Targeted |
| Works from outside the repository | `tests/consumer` runs `Pipeline<int, Every<2, …>>` | Full |
| Warning-free on GCC and Clang, Linux and Windows | Local `-Werror` compile with both; CI | Full |

## What and why

Adds `kinetra::Pipeline`, `kinetra::Every` and `kinetra::SystemTimes` (with the `TickSystem` and `PipelineHook` concepts) in `simulation/pipeline.h`, the `kinetra_pipeline` suite, a pipeline in the consumer test, and the simulation guide's *Tick pipeline* section with the test maps. It is the mechanism every lab's tick moves onto in the refactor program; Dotio's `GameTick` follows with `Every<3, Decide>` in its step onto the base.

Part of SMB-M87/Kinetra-Lab#236, which stays open for `StateMachine`, `EventLog`, `ContactTracker`, `LayerSet`, the CI check and Dotio's step.

## Verification

- `cmake --build --preset dev --target kinetra_pipeline_tests && ctest --preset dev -R '^kinetra_pipeline'`: 23 of 23 passed.
- Mutation checks, each restored after: ignoring the switch fails 5 cases; `Every` running on its first call fails 5; not resetting the phase fails 4; dropping `hook.after` fails 6; a no-op `clear()` fails 1; `before()` without its index check fails 1 (the case was added for it).
- `g++` and `clang++` with `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `tests/pipeline_tests.cpp`: no warnings.
- External consumer (`cmake -S tests/consumer -DKINETRA_SOURCE=…`, without graphics): built and exited 0.
- Whole `dev` build and `ctest --preset dev`: 493 of 493 passed.
- `clang-format` 23.1.5 (CI's pin) `--dry-run --Werror` on the changed sources, `python3 tools/check_docs.py`, `git diff --check`: passed.
- Pending: the pull request's CI on Ubuntu and both Windows entries.

## Review notes

- **Wall clock in a simulation header.** `SystemTimes` reads `steady_clock`, which the determinism rule bans from simulation logic. It is a hook: it writes only its own sums, and a case shows a run with a hook gives the run without one. A lab must not read its times in a system.
- **Compiler messages.** A system that does not fit its context fails at the `TickSystem` constraint of the pipeline's template arguments, which names the system and the context; the program's open point on heavy messages stays to be judged when a lab adopts it.
- **Switch and `Every`.** Switching an `Every` off freezes its phase, so switching it on again shifts its ticks by the ticks it was off. That is a debug run, which the lab marks as such (`all_enabled()`).
- No README test counts to update; no captures change.

---
_Generated by [Claude Code](https://claude.ai/code)_
