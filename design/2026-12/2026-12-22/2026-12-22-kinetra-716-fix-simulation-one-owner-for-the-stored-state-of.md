# fix(simulation): one owner for the stored state of a random engine

*Pull request [SMB-M87/Kinetra#716](https://github.com/SMB-M87/Kinetra/pull/716), merged 2026-12-22 from `fix/684-random-state`.*

## Problem

How a `std::mt19937` is stored is known in two places: Kinetra's `state.cpp` keeps an engine's next 624 words, Evo's `random_state.cpp` its last 624, each with its own copy of the mathematics. With GCC's library the check on a stored state also did nothing: 624 words no engine can draw were accepted, while libc++ refused them.

## Decisions

The approved plan: https://github.com/SMB-M87/Kinetra/issues/684#issuecomment-7936186586

| Decision | Choice | Why |
| --- | --- | --- |
| Where the mathematics lives | `src/simulation/random.cpp`, behind `last_words`, `next_words`, `engine_after` and `engine_before` in `random.h` | Both stored forms come from one place; `store_state` and `restore_state` build on it and keep their signatures and bytes |
| **Behaviour change:** words no engine draws | `restore_state` refuses them on every library and leaves the engine as it was. A hand-made state that a GCC build accepts today (624 ones, say) is now refused | The check compares the 624 next words of the engine it built with the words read; before, libstdc++ took any words as its current batch, so they always matched |
| States already written | All still restore: 7806 states written by the old `store_state` (6 seeds, 0 to 1300 draws each) restore, are written again byte for byte and draw on alike | The change may refuse only what `store_state` never wrote |
| The all-zero state | Refused in both forms; for `engine_after` also when only the 31 bits no draw uses are set | It would draw 0 forever, and no seed produces it |
| Where the last words come from | The engine's draws, not the text the library writes. **This departs from the plan** | The libc++ in emsdk 7.0.3 computes 624 words ahead and writes that next batch, rotated, without a position. The plan's table ("libc++ writes the last 624 words") does not hold for it, and CI's `web` job was red on it |
| The 31 bits of the oldest last word that no draw uses | Always the calculated ones: exact for an engine seeded with a number, after any number of draws. **This narrows the plan**, which promised to keep any value: a hand-made value there, or that of an engine seeded with a `seed_seq` that has not drawn, comes back calculated. No draw changes | The newer libc++ does not hold those bits. All streams Evo stores are seeded with a number. Accepted by the orchestrator on 2026-12-22 |
| A library that reads an engine in an unknown form | `std::logic_error` | It fails loudly instead of storing something wrong |
| Evo's lines of 625 numbers | Not here | Belongs to SMB-M87/Kinetra-Lab#1284 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Pinned states in both forms, on every library | `an engine's words are the same on every standard library` | Fast |
| Read back from either form, the engine draws on alike | `an engine read back from its last or next words draws on alike`, 3 seeds at 11 places in the batch | Fast |
| Words no engine draws, and all zero, are refused | `next words no engine draws are refused and leave the engine as it was`, `an engine that would only ever draw zero is refused in both forms` | Fast |
| The bits no draw uses change nothing; a seed comes back | `the bits of the oldest last word that no draw uses do not change the engine`, `an engine that has not drawn keeps its seed through its last words` | Fast |
| A global locale that groups digits | `an engine's words do not follow a locale that groups digits` | Fast |

## What and why

`random.h` converts an engine to its last or its next 624 words and back, the same on every standard library. Kinetra's stored states build on it, and Evo can drop its own copy in SMB-M87/Kinetra-Lab#1284. Both stored formats and `tests/state_tests.cpp` are unchanged.

Closes #684

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`, `CMakeLists.txt`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `ctest --preset dev-fast` (GCC) | 1951 of 1951 passed, on a995e0dc or earlier |
| `cmake --build --preset ci --target kinetra_random_tests kinetra_state_tests`, `ctest --preset ci -R '^kinetra_(random\|state):'` | 32 of 32 passed |
| On ed64af3f: both suites with GCC (`dev` and `ci`), with Clang and libc++ 18, and with libc++ 23's engine header (its vectorized form) laid over libc++ 18 | 44 of 44 passed on each |
| The same three libraries: 7806 states (6 seeds, 0 to 1300 draws) through both forms, 1300 draws each | all draw on alike; on the newer form the code before the fix failed all 7806 |
| Emscripten itself | not run locally; CI's `web` job |
| `tests/random_tests.cpp` with the address and undefined behaviour sanitizers | 8 cases passed, on a995e0dc or earlier |
| `tests/random_tests.cpp` with the comparison in `engine_before` taken out | 4 assertions fail, as they should |
| Old against new `store_state` and `restore_state`, a one-off program | The 7806 states above; the new code writes the same bytes with GCC's library and with libc++ |
| Lab's `origin/main` with `external/Kinetra` at an earlier head of this branch: the state, snapshot, replay, record, characterization, golden and metamorphic suites of Demo, Dotio, Evo and i4sim (`dev-fast`) | 1151 of 1151 passed, on a995e0dc or earlier |
| `clang-format --dry-run --Werror`, Clang syntax check, `check_copies.py`, `check_comments.py`, `check_test_input.py` | passed |
| `check_docs.py` | passed before the push; run again after it, three `origin/wiki` lines name files that are on `main` but not yet on `integration/scrub` (`scene_drawing_tests.cpp`, `scene.h`, `solids.h`). No link of this change |
| `python3 -B -m unittest discover -s tools/tests` | One failure at first, rows missing in the impact table; after the fix `test_impact_table.py` passes, also merged with today's `integration/scrub`. The other files were not run again |
| Windows, Node, the external consumer | not run locally; CI's gate |

**Lab's committed files.** I searched Lab's `origin/main` for lines of 600 numbers or more. One file holds engine states:

- `labs/evo/worlds/open.world`: seven `stream` lines, in Evo's form. A one-off program read each with `engine_after` and wrote it with `last_words`: its seven lines come back byte for byte, with GCC's library and with both forms of libc++ (repeated after the fix). Each stream also drew 3000 numbers alike through both forms.
- `labs/dotio/tests/data/replay-v1-seed-42.txt`, the committed replay, holds a seed and commands but no engine state. Dotio's replay suites, which play it, are in the run above.

## Review notes

- **MSVC is not tested by CI.** It rests on the plan's prototype, which ran Microsoft's engine class compiled with GCC, not MSVC itself.
- A hand-made state that GCC accepts today is refused (see *Decisions*).
- The check sees only damage to the 31 bits that tie words 1, 397 and 624 together. Damage elsewhere gives another valid engine and cannot be seen, as before.
- `kinetra_random_tests` stands in every impact row that names `kinetra_state_tests`, because it stores through `state_text.h`; the table's own test asks for that.

### For the writer

The contract of `last_words` and `engine_after`, as it now holds:

- For an engine seeded with a number, after any number of draws, `last_words` gives the exact last 624 words on every library, and `last_words(*engine_after(last)) == last`, all bits included.
- For any other last words, the engine draws on from them all the same. Only the low 31 bits of the oldest word, which no draw uses, may come back changed.
- Pinned by `an engine read back from its last or next words draws on alike`, `an engine's words are those of the recurrence the C++ standard defines` and `the bits of the oldest last word that no draw uses do not change the engine`.

### For the next worker

- SMB-M87/Kinetra-Lab#1284 needs `last_words` and `engine_after` only; `last_words` takes them from the draws and finds the seed of a stream that has not drawn. Evo's own copy still takes any 624 numbers a library writes for the last words, which is wrong on the newer libc++.
- An engine read back is not promised to be `==` to the original: libstdc++ also compares its position. Compare words or draws.

Sessions: [manager](https://claude.ai/code/session_01PNJvEno7zrPiXQmhaisJ8F) (step subagent) · [tester](https://claude.ai/code/session_01PNJvEmzBEDnRPH7MHKNuNk) · [reviewer](https://claude.ai/code/session_01PNJvEkLpPfQSGohZJ1EGp5) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 278.7k tokens written (≈ 429 pages) · 59.3M read · $33.44 at 2026-12 prices, 04:35 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEno7zrPiXQmhaisJ8F","role":"manager","model":"opus","step_model":"opus","written":278700,"read":59276791,"usd":33.4393826,"at":"2026-12-22T04:35:35Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
