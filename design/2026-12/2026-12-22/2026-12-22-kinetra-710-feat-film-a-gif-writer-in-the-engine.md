# feat(film): a GIF writer in the engine

*Pull request [SMB-M87/Kinetra#710](https://github.com/SMB-M87/Kinetra/pull/710), merged 2026-12-22 from `fix/682-gif-writer`.*

## Problem

Kinetra-Lab's Evo has a GIF writer that holds no rule of Evo. The GIF button (SMB-M87/Kinetra-Lab#498) needs one for every lab, and applications never include each other's code.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The module that owns the writer | A new small library, `Kinetra::Film` (`include/kinetra/film/`, `src/film/`) | It must build where there is no SDL2 or OpenGL. `Kinetra::Runtime` is not built there (`headless` and `asan` presets), and the code computes nothing about a world, so it is no part of `Kinetra::Simulation`. Evo already keeps it in a target of its own, `kinetra_evo_film`. |
| Links | None, and no other module links it | It takes RGBA bytes and writes to a `std::ostream`. An application passes it the pixels of `FrameReader`. |
| Names | `kinetra::GifWriter`, `kinetra::shrunk` | Every module of the engine uses the namespace `kinetra`. |

The agent guide says that image writers stay in Lab. Issue #682 decides otherwise for this one, so that sentence changes with the merge (see *For the next worker*).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The moved tests pass headless | `kinetra_film_tests`, with the runtime off | `headless`, `asan` |
| The same frames give the same bytes as in Evo | Sizes and FNV-1a hashes pinned from Evo's own code | `dev`, `headless`, `asan` |
| An outside project can use it | The external consumer writes a GIF of one pixel | consumer |

## What and why

Closes #682

Any application can now write a GIF. `GifWriter` and `shrunk` come from Kinetra-Lab's `main` (`7c40b813`, `labs/evo/src/film/gif.cpp`, its header and `film_tests.cpp`).

Every difference from Evo's code:

- `gif.h` and `gif.cpp`: the namespace, `evo::film` to `kinetra`, and in `gif.cpp` the include path that goes with it. Two lines in `gif.cpp`, one in `gif.h`. Kinetra's checks demanded nothing more.
- `film_tests.cpp`: the same renames, and one new case with the pinned bytes. The first commit holds the plain move, the second the new case.

The pinned values were computed by Evo's code, not by the moved code. The same test file, with only the names changed back, was compiled against Evo's `gif.cpp` from Lab's `main` and passes there too:

| Frames | Bytes | FNV-1a, 64 bits |
| --- | --- | --- |
| Four frames of a moving block, two colors | 3511 | `88678f217647090a` |
| Three frames with more colors than a table holds, the last one still | 13600 | `74684e5dc90a6bdd` |
| Noise that fills the dictionary and starts it again | 11760 | `0d5a6758b9345a09` |
| An image shrunk by 5 | 1444 | `2cab3589a3c84065` |

The README and the impact table have a row for the new module.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_film_tests`, then `ctest --test-dir build-dev -R '^kinetra_film:'` | 7 of 7 passed, no warnings |
| The same target in `asan` (address and undefined behaviour sanitizers) and `headless`, both without the runtime | 7 of 7 passed in each; the headless program links no SDL or OpenGL |
| The same test file against Evo's own code, with both sanitizers | 7 of 7 passed |
| One changed number in the choice of the palette | only the pinned case fails; change undone |
| External consumer, with the runtime | built, exit code 0 |
| `clang-format --dry-run --Werror`, Clang syntax check of the three `.cpp` files | passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py`, `check_test_input.py`, `python3 -B -m unittest discover -s tools/tests` | passed |
| Windows, the browser build, Lab's build, the engine's other suites | not run locally; CI's gate |

**After the tester and CI:** `tests/film_tests.cpp` now has 12 cases, all passing in `dev` and in `ci` (the rows above with 7 of 7 are from before the tester's five). The test helper `image()` also differs from Evo's: it sizes its vector first, because GCC 13's release build warns about the original. Follow-up for two weaknesses that came along from Evo's writer: #715.

## Review notes

- No other suite was run: no existing source file of the engine changes, and nothing else links the new library.
- A recording of an Evo world was not compared here. That is part of Lab's switch, SMB-M87/Kinetra-Lab#1283.

### For the next worker

- For SMB-M87/Kinetra-Lab#1283: link `Kinetra::Film` instead of `kinetra_evo_film`, include `kinetra/film/gif.h`, and use `kinetra::GifWriter` and `kinetra::shrunk`. The arguments are the same.
- For the train's writer: `Engine-architecture` and `Engine-architecture-libraries` (also linked from `Engine` and `_Sidebar`) say *five libraries*; there are now six. `Work-conventions-layout` lists the engine's layers without `film/`. `Work-agent-guide` says image writers stay in Lab. The README's row for Film has no guide to link yet.

Sessions: [manager](https://claude.ai/code/session_01PNJvEno7zrPiXQmhaisJ8F) (step subagent) · [tester](https://claude.ai/code/session_01PNJvEpVuhtrnZi8M1bDz5i) · [reviewer](https://claude.ai/code/session_01PNJvEnQ8dzb5DwHjb1rgDL) · [orchestrator](https://claude.ai/code/session_01PNJvEkXZZDyzqGkPJdYoM2)

Effort: 180.2k tokens written (≈ 277 pages) · 35.9M read · $22.48 at 2026-12 prices, 03:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEno7zrPiXQmhaisJ8F","role":"manager","model":"opus","step_model":"opus","written":180220,"read":35861196,"usd":22.4763831,"at":"2026-12-22T03:38:51Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
