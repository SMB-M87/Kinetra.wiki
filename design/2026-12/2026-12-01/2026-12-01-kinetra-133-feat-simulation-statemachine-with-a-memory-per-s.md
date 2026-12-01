# feat(simulation): StateMachine with a Memory per state, EventLog and ContactTracker

*Pull request [SMB-M87/Kinetra#133](https://github.com/SMB-M87/Kinetra/pull/133), merged 2026-12-01 from `ccr-22333c44-isgi18`.*

Second step of the refactor program's base step ([Kinetra-Lab#236](https://github.com/SMB-M87/Kinetra-Lab/issues/236)), after `Pipeline` (#130): `kinetra::StateMachine` with a `Memory` per state, `kinetra::EventLog` and `kinetra::ContactTracker`. Kinetra only; no Lab change, since no lab uses them yet.

## Problem

Every lab writes three mechanisms by hand ([refactor program, shared work](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#shared-work-that-every-lab-writes-by-hand)):

- **Closed sets of states.** Dotio's `EnemyState` is an enum with a table and two `switch`es (`labs/dotio/src/ai/state.cpp:257-285`); the data of one visit (`pursuit_cycles_used_`) is reset by hand on each change (`reset_pursuit()`), while Recover's `failed_shelter` must survive a visit (`state.cpp:218-227`). Demo's `Agent` keeps five flags.
- **Events.** i4sim's `detail::EventLog` (`labs/i4sim/include/i4sim/simulation/detail/event_log.h`), Dotio's passing events (`labs/dotio/src/ai/passing.cpp:49-127`) and Demo's each keep their own log.
- **Contacts.** i4sim keeps a sorted list of the previous tick's pairs and counts a start with `binary_search` (`labs/i4sim/src/simulation/motion_step.cpp:755-770`).

Goals:

- A state machine over a `std::variant` of the application's state types, with enter and exit hooks, a `Memory` per state that outlives a visit, and the current state through `visit`; a state's own decision can change the state from inside a visit, as Dotio's `decide_*` functions do.
- A typed event log that only observes, can be paused, and builds an event only while it records.
- A contact tracker that reports which pairs start and end, in a fixed order, and gives i4sim's starts with the same order and set.

Non-goals: `LayerSet` and the CI check (the next steps of #236); moving any lab onto these (Dotio's step onto the base, then each lab's lane); counters such as i4sim's `collisions_`, which stay in the lab.

## Decisions

Settled with the user on 2026-11-30 in the program's follow-up round and not asked again: a `std::variant` of state types for every closed set of states; `kinetra::StateMachine<States...>` in Kinetra without game rules, with enter and exit hooks, a `Memory` per state kept by the owner in a tuple beside the variant and given to a state on entry, the current state through `visit`; `kinetra::EventLog<Event>` over the lab's event type and a `kinetra::ContactTracker` of pairs that start and end, the order and content of events unchanged in the labs.

Details this step chose within that design, none of them load-bearing for a lab yet:

| Decision | Choice | Why |
| --- | --- | --- |
| Where | `simulation/state_machine.h` and `simulation/events.h` header-only; `simulation/contacts.h` with `src/simulation/contacts.cpp` | The first two are templates; the tracker is not, and the program's list names headers for pipeline, events and contacts |
| How a state declares memory | A nested `Memory` type and a public member `memory` of it (`StateWithMemory`); the machine moves it in on entry and back on exit; `memory<State>()` reads or sets it from outside | A state's code reads its memory as its own member, with no plumbing; the owner can still clear it, as on a respawn |
| Hooks | Optional `on_enter` and `on_exit`, called with the context passed to `change<Next>(context, args...)` when they take one, else without arguments; a hook that takes a context of another type fails to compile | Every user (Dotio's enemy, Demo's agent, i4sim's mover) has an owner the hooks act on; a silently skipped hook would be a bug |
| A change during a visit | Holds at once (hooks run, `is` and nested visits see the new state); the visited state object stays alive in a `std::list` until the outermost visit returns | Dotio's decisions change the state and return; destroying the running state would be undefined behavior, and refusing the change would make every decision return its next state instead |
| A hook that changes the state | Throws `std::logic_error`, before changing anything | Nested changes would leave the outer change half done |
| Exceptions in a change | Building the next state or its exit hook throws: nothing changed. Its enter hook throws: the machine is in the new state. States must move without throwing | The machine moves states after a visit, in a destructor, where an exception has nowhere to go |
| The first state | From the constructor, without hooks (no context yet), keeping the memory it was built with | |
| Event log | Records from the start; `stop()`, `start()`, `add`, `add_from(make)`, `events()` as a span, `clear()` | No boolean parameter (conventions); i4sim stops it until `--events` asks, Dotio clears it each tick |
| Contact tracker | `update(pairs)` once per tick with every touching pair; `touching()`, `started()`, `ended()` ascending; a pair and its reverse are one contact, a repeat counts once, a pair of an id with itself throws `std::invalid_argument` before changing anything | A batch keeps the order independent of the caller's search order. i4sim finds its pairs ascending, so it pays no sort and its starts come in the order it logs them today |

```mermaid
sequenceDiagram
    participant O as owner (context)
    participant M as StateMachine
    participant R as Recover (current)
    participant P as Pursue (next)
    O->>M: visit(decide)
    M->>R: decide(...)
    R->>M: change#lt;Pursue#gt;(owner)
    M->>R: on_exit(owner), memory back to the machine
    M->>P: memory of Pursue in, on_enter(owner)
    Note over M: is#lt;Pursue#gt;() from here on
    R-->>M: decide returns
    M->>M: Recover destroyed, Pursue stored
```

*Takeaway:* a state can change the state from its own code; the change holds at once, and the state that made it lives until its visit returns.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Start state, visits, hooks and their order, fresh data per change | `kinetra_state_machine`, mutation-checked | Targeted |
| Memory across visits, given before the enter hook, set from outside, kept by the first state | `kinetra_state_machine`, mutation-checked | Targeted |
| Change during a visit: at once, visited state alive, two changes, a throwing visit | `kinetra_state_machine` under ASan and UBSan; a mutation that destroys the visited state fails | Targeted |
| Refused and failing changes; copies, also during a visit | `kinetra_state_machine` | Targeted |
| Event log: order, stop and start, lazy build, clear, move-only events | `kinetra_events`, mutation-checked | Targeted |
| Contact tracker: start, end, reversed and repeated pairs, invalid pair, clear | `kinetra_events`, mutation-checked | Targeted |
| i4sim's starts unchanged | A seeded 200-tick run against i4sim's sorted search, with sorted and shuffled input | Targeted |
| Works from outside the repository | `tests/consumer` uses all three | Full |
| Warning-free on GCC and Clang, Linux and Windows | Local `-Werror` compile with both; CI | Full |

## What and why

Adds `kinetra::StateMachine` (with `StateWithMemory`, `memory_of`, `NoMemory` and `MachineState`), `kinetra::EventLog` and `kinetra::ContactTracker` with `ContactPair`, the `kinetra_state_machine` and `kinetra_events` suites, all three in the consumer test, and the simulation guide's *State machines, events and contacts* section with the test maps. They are the mechanisms that Dotio's step onto the base uses first: `EnemyState` as a variant on `StateMachine` with Recover's `Memory`, its passing events on `EventLog`; then i4sim's contacts on `ContactTracker` and `EventLog` in its lane.

Part of SMB-M87/Kinetra-Lab#236, which stays open for `LayerSet`, the CI check and Dotio's step.

## Verification

- `cmake --preset dev && cmake --build --preset dev && ctest --preset dev`: 523 of 523 passed (493 before, 17 state machine and 13 event and contact cases added).
- `g++` 13.3 and `clang++` 18.1 with `-std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on both new suites: no warnings, all cases pass.
- Both suites under `g++ -fsanitize=address,undefined`: pass, no reports.
- Mutation checks, each restored after: settling during a visit (destroys the visited state) fails 1 case; not keeping memory on exit fails 4; not giving it on entry 3; not reading the live memory 3; dropping the exit hook 6; the enter hook 7; the hooks without a context 1; the re-entry guard 1; the settle after a visit 2; the log ignoring `stop()` in `add` 1, in `add_from` 1; a no-op `clear()` 1; no pair ordering 3; no merge of repeats 1; no sort 3; no self-pair check 1; no ended pairs 3. One mutation survived, `previous_.clear()` in `ContactTracker::clear()`: the line was dead and is removed.
- External consumer (`cmake -S tests/consumer -DKINETRA_SOURCE=…`, without graphics): built and exited 0.
- `clang-format` 23.1.5 (CI's pin) `--dry-run --Werror` on the changed sources, `python3 tools/check_docs.py`, `git diff --check`: passed.
- Pending: the pull request's CI on Ubuntu and both Windows entries.

## Review notes

- **The visited state stays alive.** A change during a visit appends the new state to a `std::list` and destroys the old one only when the outermost visit returns. A reference into the old state that a visit returns dangles afterwards; the header says so. Moving a machine during a visit of it moves the running state, which the header forbids; copying is safe.
- **Memory handed on mid-visit.** After a change inside a visit, the visited state's `memory` is already with the machine: a decision writes its memory before it changes the state, as Dotio's `decide_recover` does today.
- **One allocation per change during a visit**, for the list node; a change outside a visit allocates nothing. Dotio's enemies change state a few times per second at most.
- **Contact ids.** The tracker compares ids as given; i4sim numbers borders after its movers, so a change in the number of movers shifts border ids, as it does today. `clear()` is for that case.
- **`const_cast` in a const visit.** A state is entered during a const visit only through a non-const path to the machine, so the machine is not a const object when the settle after the visit writes to it.
- No README test counts to update; no captures change.

---
_Generated by [Claude Code](https://claude.ai/code)_
