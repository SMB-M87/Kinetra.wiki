# feat(simulation): stable body handles in World with swap-remove

*Pull request [SMB-M87/Kinetra#141](https://github.com/SMB-M87/Kinetra/pull/141), merged 2026-12-02 from `feat/world-stable-handles`.*

## Problem

`kinetra::World` has no removal: its contract was "Body indices remain stable until clear(); no removal API" (`include/kinetra/simulation/physics.h` on `main`). Demo's `BodyStore` in Kinetra-Lab therefore removes a mover by rebuilding the whole world: `remove()` copies the movers it keeps, `clear()`s, adds them back and returns a remap that every holder of a body id applies (`labs/demo/src/world/body_store.cpp`), and terrain streaming rebuilds the same way. The refactor program decided to replace that rebuild by stable handles with free slots and swap-remove in the engine, accepting a new Demo recording ([decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#demo): the user chose the faster handles over removal that keeps the order).

**Goals.** A general, headless API in `World`: a handle type, add, remove and lookup by handle, with the iteration order and determinism rules spelled out in `///` contracts, in particular what swap-remove does to the order `step()` visits. Additive: every existing caller (Demo, Dotio, i4sim through Lab's pointer) builds and behaves unchanged, every existing Kinetra test and recording stays identical, and `step()` costs the same.

**Non-goals.** Lab's adoption (Demo's `BodyStore` on handles, with a new recording) is a separate Lab pull request, described at the end. No order-preserving removal, no sleeping bodies, no change to `step()`.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Removal | Swap-remove: the last body moves into the removed body's index, every other index stays | Set by the refactor program (user's choice over an order-keeping removal with a remap). O(1) and only one body changes index |
| Storage | A slot map beside the existing dense `bodies_`: `handles_` parallel to `bodies_`, a slot table (index, generation) and a free-slot stack | `bodies_` stays the dense sequence `step()` and `bodies()` use, so the step code is untouched and costs the same |
| Handle type | `struct BodyHandle { std::uint32_t slot, generation; }`, `==` only, the default `{0, 0}` names no body (generations start at 1) | A small value type a caller can copy, store and print; 32-bit fields keep it 8 bytes |
| API | Existing `add(Body) -> index` unchanged; new `insert(Body) -> BodyHandle`, `remove(BodyHandle)`, `contains`, `index(handle)`, `handle(index)`, `handles()` (parallel to `bodies()`), `body(BodyHandle)` | Additive: no existing signature or meaning changes. `add` and `insert` append alike, so `handle(add(b))` equals what `insert(b)` returns |
| Stale handles | A generation per slot, bumped on removal; `contains` compares the handle stored at the slot's index with the whole handle, so an old generation and a free slot are rejected alike; lookups throw `std::out_of_range` | The module's rule: invalid input throws `std::out_of_range` for indices; `contains` lets a caller ask first |
| Slot reuse order | Most recently freed first (a stack); `clear()` frees from the last index to the first, so the next body gets the slot of the old index 0 | Deterministic and simple: the handles follow only from the order of calls |
| Generation wrap | A slot whose generation reaches `UINT32_MAX` is retired on removal, never reused | No handle ever names two bodies; costs one slot per 4 billion reuses of one slot |
| Exception safety | Strong for `insert`/`add` (allocation failure undoes the appends), `remove` (the one allocation, the free-stack push, comes before any change) and `clear` (reserves first) | Agent guide: entry points validate before changing state |
| Moved-from world | Every piece of handle state is a `std::vector`, so a moved-from world is consistent as it was with `bodies_` alone | An earlier draft kept the free-list head in a scalar, which a move would leave pointing at a slot the emptied table no longer has |

**How it works.**

```mermaid
flowchart LR
    H["BodyHandle {slot, generation}"] --> S["slots_[slot]: {index, generation}"]
    S --> B["bodies_[index] / handles_[index]"]
    R["remove(h)"] --> M["bodies_[i] = bodies_[last]; handles_[i] = handles_[last];<br/>slots_[moved.slot].index = i"]
    M --> P["pop_back; generation + 1; push slot on the free stack"]
```

*Takeaway:* the handle goes through one slot to the dense index; removal touches only the removed slot and the last body's slot.

**Order and determinism, as the `///` contract states it.** `step()` visits `bodies()` in index order: equal-time contacts and the Gauss-Seidel correction passes follow it. `add`/`insert` append; `remove` moves the last body into the gap; `clear` empties. So a removal changes the order of the remaining bodies, and with it later results, exactly as adding them in the new order would (a test proves this bit for bit). Without `remove`, every index and result is as before. The order, the handles and the results follow only from the bodies and the order of the calls; a copied world copies its slots. The broad phase needs no change: the fixed bodies' index already compares its body indices and geometry with the stored copies every step, so a fixed body that a removal moved or removed is reindexed at the next step.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Handle stability across removal (before, after, last, random sequences) | `kinetra_world_handles`: swap-remove order, last-body removal, a seeded 200-round run checking every handle each round | Contract |
| Free-slot reuse, generations, stale and forged handles, `clear()` | `kinetra_world_handles`: LIFO reuse with next generation, removed handle after its slot is reused, handles never given (incl. a forged one on a free slot), invalid body takes no slot, clear's slot order | Contract |
| Interaction with the broad phase and collision passes | A fixed platform moved by a removal still holds a resting body (with a far body at the platform's old index), a removed one no longer does; a world after removals steps bit for bit as one built in its order (fixed and moving bodies interleaved, contacts, the fixed index built before the removals) | Contract |
| Determinism | The same seeded script of inserts, removals and steps gives the same order, handles and states; a copy replays the same removals alike | Contract |
| Existing behavior and recordings unchanged | Every Kinetra suite (incl. `mixed_world_fingerprint`); Lab's full test set built against this branch | Contract, scenario |
| Public API from outside | The consumer names a body by handle across a removal | Consumer |
| Performance | Release benchmark of existing-style scenes before and after, with fingerprints | Manual |

## What and why

Adds stable body handles with free slots and swap-remove to `kinetra::World` (`BodyHandle`, `insert`, `remove`, `contains`, `index`, `handle`, `handles`, `body(BodyHandle)`), the engine half of Demo's first replacement. Additive: `add`, `body(index)`, `bodies()`, `clear` and `step` keep their behavior; `clear` moved out of line. Tests in a new suite `kinetra_world_handles`, the consumer uses a handle, and the contract is documented in `physics.h`, the [math and physics page](https://github.com/SMB-M87/Kinetra/blob/main/docs/engine/math-physics.md#bodies-in-a-world-indices-and-handles) and the simulation README.

Refs #122
Refs SMB-M87/Kinetra-Lab#237

## Verification

Level **Full** (public header, CMake, docs). GitHub Actions is degraded today, so everything CI runs on Linux was run locally on Ubuntu 24.04 at head `c2905ef`; the Windows MSYS2 jobs (UCRT64 GCC, CLANG64) could not be run here, see the libc++ stand-in below.

| Check | Command | Result |
| --- | --- | --- |
| Dev build (Debug, `KINETRA_WARNINGS`) and tests | `cmake --build build-dev -j4 && ctest --preset dev -j4` | Passed, 617/617, no warnings |
| CI preset (Release, warnings as errors, graphics on software GL) | `cmake --preset ci && cmake --build --preset ci -j4 && ctest --preset ci -j4` | Passed, 645/645 |
| ASan + UBSan | `cmake --preset asan && cmake --build --preset asan -j4 && ctest --preset asan -j4` | Passed, 557/557 |
| Headless | `cmake --preset headless && cmake --build --preset headless -j4 && ctest --preset headless -j4` | Passed, 557/557 |
| Clang 18 with libc++ (stand-in for Windows CLANG64), warnings as errors | `CXX=clang++-18 cmake -S . -B build-libcxx -G Ninja -DCMAKE_BUILD_TYPE=Debug -DKINETRA_BUILD_RUNTIME=OFF -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON -DCMAKE_CXX_FLAGS=-stdlib=libc++ -DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++` then build and `ctest` | Passed, 557/557 |
| External consumer | `cmake -S tests/consumer -B build-consumer -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON && cmake --build build-consumer && ./build-consumer/consumer` | Passed (exit 0; new check returns 46 on failure) |
| clang-format 23.1.5 | `clang-format --dry-run --Werror include/kinetra/simulation/physics.h src/simulation/physics.cpp tests/world_handles_tests.cpp tests/consumer/main.cpp` | Passed |
| Docs and copies | `python3 tools/check_docs.py`; `python3 tools/check_copies.py --term 'no removal' --term 'removal API' --term 'stable until' --term 'Stable indices'`; `git grep -n -i "no removal\|removal api\|until clear\|stable until"` | Passed: all links resolve; 0 stale copies; the one grep hit is the new contract |
| **Lab unchanged** (Demo, Dotio, i4sim and every recording) against this branch | In Kinetra-Lab `main` (pointer `94b3792`, this branch's base): `cmake --preset headless -DKINETRA_SOURCE_DIR=<this checkout> && cmake --build --preset headless -j4 && ctest --preset headless -j4` | Passed, 510/510, soak cases included (Demo's scene and crowd characterizations, Dotio's and i4sim's golden runs) |

**Failure evidence for the new critical tests** (each branch flipped in `physics.cpp`/`physics.h`, the suite run, then restored and rerun green):

| Mutation | Case that fails |
| --- | --- |
| The fixed index ignores body indices (`fixed_ids_[k] != i` dropped) | *a fixed body that a removal moved still blocks* (the first version of this case passed by reading the popped body's memory; it now puts a far body at the platform's old index) |
| `remove` does not update the moved body's slot | 4 cases, among them the seeded removal run and the free-slot order |
| `remove` does not move the last body | 5 cases, among them swap-remove order and the moved platform |
| No generation bump on release | 4 cases: removed handle after reuse, free-slot order, invalid body, clear |
| `remove` frees no slot | 4 cases |
| `clear` frees slots in ascending order | *clear makes every handle name no body…* |
| `contains` compares only the generation, or a free slot keeps its old index | No case fails: each is an equivalent mutant, since `contains` checks both the handle stored at the index and (through it) the generation; the forged-handle case covers the combination |

**Performance** (Release `-O3`, median of 7 runs, two rounds each, `main` at `94b3792` vs this branch; scratch benchmark using only `add`, `body` and `step`):

| Scene | `main` | Branch | Fingerprint of the final state |
| --- | --- | --- | --- |
| 400 dynamic circles and boxes in a fixed container, 600 steps | 1.18 s / 1.11 s | 1.22 s / 1.13 s | Identical (`d614aff9f1874805`) |
| 48 controlled walkers among 600 fixed boxes, 2400 steps | 0.264 s / 0.235 s | 0.239 s / 0.236 s | Identical (`d07aa97723f8cfae`) |
| 200 000 `add` calls | 21.2 ms / 21.5 ms | 19.3 ms / 20.9 ms | — |

`step()` is unchanged code, so the differences are run-to-run noise (the minimums differ by under 2 %). For the replacement itself: the walkers scene with 4 movers leaving and 4 arriving every 30 steps took 0.208 s / 0.204 s by handle against 0.219 s / 0.209 s by Demo-style rebuild (`clear` and add everything again); both are dominated by `step()`, and a swap-remove that moves a fixed body into a mover's index rebuilds the fixed index at the next step, as the rebuild does.

**Not run:** GitHub Actions (degraded; the Windows UCRT64 and CLANG64 jobs have no local equivalent beyond the libc++ build above). Verified only when the pull request's CI passes on the current head.

## Review notes

Author's review of the final diff against `main`, with the review checklist:

- **Found and fixed: moved-from world.** A draft kept the free-list head in a scalar member, so a moved-from `World` (emptied vectors, scalar kept) would reuse a slot its empty table no longer had. Every piece of handle state is now a `std::vector` (the free list is a stack), so a moved-from world is consistent as before.
- **Found and fixed: a test that passed under its mutation.** See the fixed-index row under *Verification*.
- **Strong exception safety** holds for `insert`/`add`, `remove` and `clear`; the allocation-failure rollback in `insert` is not reached by a test (it needs a throwing allocator, which `World` does not take).
- **Not tested:** slot retirement at generation `UINT32_MAX` (it needs about 4 billion reuses of one slot) and `std::length_error` at 2^32 - 1 slots. Both are one-line branches with a *why*-comment.
- **Order is the visible contract change for callers that remove.** Without `remove`, every index, order and result is as before (proved by the unchanged fingerprints and Lab's 510 tests). With it, the order `step()` visits changes; the contract says so in `physics.h` and on the math-physics page, and a test proves a world after removals equals a fresh world built in its order.
- `clear()` moved out of line (it now frees slots); `add()` moves its body into the world instead of copying it.
- Merge order: this pull request first; Lab's adoption follows in its own pull request with a pointer to the merge commit.

## Lab's adoption

A separate Kinetra-Lab pull request after this merges, in Demo's lane, with the recordings before and after compared and the new recording approved by the user ([decision](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-program)). What it must change:

1. **Pointer.** Move `external/Kinetra` to this pull request's merge commit (the `lab-pointer` workflow opens that move on its own; the adoption builds on it).
2. **`BodyStore` on handles** (`labs/demo/include/demo/world/body_store.h`, `src/world/body_store.cpp`): drop the rebuild. Movers and terrain are inserted with `World::insert` and named by `kinetra::BodyHandle`; `remove(discard)` becomes `world_.remove(handle)` per evicted mover and returns no remap; terrain streaming removes the unloaded terrain bodies and inserts the newly loaded ones instead of `keep_only` + `load_terrain`; `arrange` may still `clear()` and insert movers then terrain. `player()` becomes a handle.
3. **The mover-first layout goes.** Swap-remove moves the last body (often terrain) into a removed mover's index, so "ids `0` to `moving_count() - 1` are movers" no longer holds. Replace `movers()` (a prefix span) and `moving_count()` by the store's list of mover handles, and `moving_body(id)`'s range check by a membership check on that list (or a mover flag per slot). Update the README's *Mover-first layout* invariant and class diagram.
4. **Holders of body ids** switch to handles: `Agent::body_id()` and `remap_body` (and the remap loop in `Population::evict`), `Selection`, the ids `PassingAdapter` gives the passing coordinator, the player walker, `Trails` (`src/debug/trails.cpp`), and the renderer's lookups (`src/presentation/renderer.cpp`: the followed body, routes by body, the player test). Where a per-tick array is indexed by body id (`TickContext`'s `tick.cooperative`, `SteeringRecord::begin_tick(moving_count, …)` forces and aids, the renderer's `routes`), index it by `World::index(handle)` over `bodies().size()`, or by the mover's position in the mover list; pick one and say it in the README.
5. **Which recordings change.** Every run that removes a body: eviction and terrain streaming. Expected to change: the crowd characterizations through streamed chunks (`labs/demo/tests/crowd_characterization_tests.cpp`), the streamed scenes in `scene_characterization_tests.cpp` (Terrain under each steering and with passing, the player's route through streamed Terrain with teleports), and any `world_classes_tests.cpp` case that pins `BodyStore::remove`'s remap. Scenes that only `arrange` once and never evict (most authored scenarios) should keep their bits if `arrange` inserts movers first and terrain after, as today; the adoption runs all of them before and after and lists exactly which changed, with their old and new values. Dotio and i4sim do not use `World` removal and keep their recordings.
6. **Tests in Lab:** an evicted agent's handle names no body and its slot's next body is a different agent; the player and selection survive the eviction of other movers and terrain reloads; per-tick arrays line up with the bodies after a removal.

---
_Generated by [Claude Code](https://claude.ai/code)_
