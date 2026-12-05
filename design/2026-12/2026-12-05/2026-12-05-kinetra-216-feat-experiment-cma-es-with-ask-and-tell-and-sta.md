# feat(experiment): CMA-ES with ask and tell, and standard_normal (Kinetra-Lab#248 step 5)

*Pull request [SMB-M87/Kinetra#216](https://github.com/SMB-M87/Kinetra/pull/216), merged 2026-12-05 from `feat/cma-es`.*

Step 5 of [Optimization 6](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning) (SMB-M87/Kinetra-Lab#248): CMA-ES and `standard_normal` in Kinetra, API that nothing uses yet. Independent of steps 2 to 4; Lab's `kinetra_bench tune` (step 7) builds on it.

## Problem

Lab's tuning searches 5 to 10 parameters per lab against the harness by CMA-ES with ask and tell, parameters scaled to [0, 1] and kept there by reflection, Gaussian draws from a new `standard_normal` in `random.h`, deterministic per seed ([tuning by search](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#tuning-by-search), [D9](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d9-tuning-method), [D2](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-12-04-optimization-game-theory-tuning#d2-determinism)). Kinetra has the seeded uniform draws (`include/kinetra/simulation/random.h`: `uniform_unit`, `uniform_index`, … from the raw bits of `std::mt19937`), but no normal draw and no optimizer. A normal draw needs a logarithm, and `std::log` and `std::exp` differ between C libraries in the last bit, so a draw built on them would give different tuning runs on Linux and Windows.

**Goals** (the design's acceptance for step 5): sphere, ellipsoid and Rosenbrock in 2 to 10 dimensions reach 10⁻⁶ within a stated budget; never outside the bounds; the same result per seed. **Non-goals:** restarts (IPOP/BIPOP), negative weights, the tuning command, scores and parameter files (Lab, step 7).

## Decisions

The method (CMA-ES, ask and tell, the unit cube, reflection) and determinism per seed were settled with the user in SMB-M87/Kinetra-Lab#248. The rest is this pull request's:

| Decision | Choice | Why |
| --- | --- | --- |
| Reuse | `standard_normal` on the existing raw-bit convention of `random.h`; `math.h`'s `kinetra::exp` is float through `std::exp` and cannot serve doubles | One random source, as the design names it |
| `standard_normal` | Marsaglia's polar method on two 32-bit draws per attempt, exact in a double and never zero, returning a double; the second value of an attempt is dropped | Stateless like the uniform functions; 32-bit draws bound the tails at 9.4 σ, which a tuning never reaches |
| Portable ln and exp | `detail/portable_math.h`: fdlibm's form of ln (f − s(f − R), Taylor coefficients) and a range-reduced Taylor exp, from the basic operations, `frexp`, `ldexp` and `round` alone; within 1 ulp of glibc | The [review checklist](https://github.com/SMB-M87/Kinetra/blob/main/.agents/skills/pr-review/checklist.md#code-and-tests) bans C-library `exp` in results that must round alike. The flags the bits need are stated: no fused multiply-add (the x86-64 default; `-ffp-contract=off` elsewhere), checked by building with `-march=haswell`, which changes the pinned bits, and with `-ffp-contract=off` added, which restores them |
| Strategy | Hansen's tutorial (2016): (μ/μ_w, λ), λ = 4 + ⌊3 ln n⌋, positive log weights, CSA, rank-one and rank-μ updates with h_σ, eigenvectors by cyclic Jacobi rotations every generation | The design's; the decomposition per generation costs microseconds against runs of seconds |
| Reflection | The reflected point is what the caller evaluates and what the update learns from (the steps y_i are the reflected points' steps) | Mean, candidates and best stay in the cube; a raw point outside would be a parameter set nobody ran |
| Ranking | Stable sort: equal values keep their order in the generation; the best is the earliest on ties | Deterministic without a tie rule of its own |
| Stops | In this order: `degenerate` (condition > 10¹⁴, σ not finite, or a spread beyond 10¹⁰⁰ sides), `step_size` (σ·√max Cᵢᵢ < 10⁻¹²), `values` (the tutorial's TolFun: best values of the last 10 + ⌈30n/λ⌉ generations and the latest generation span < 10⁻¹²), `generations`, `evaluations` (never past the budget) | The design names generations, a step size and a budget. `values` was added on a measurement: once values differ only by rounding, at any minimum and at Rosenbrock's local one, the spread never reached 10⁻¹² and σ drifted, up to 100,000 evaluations on n = 8, seed 12 |
| Rosenbrock's goal | Narrowed: every seed reaches 10⁻⁶ within 1000 n evaluations *or* stops on `values` at the local minimum near x₁ = −1 (f between 3.7 and 4, n ≥ 4); at least 16 of 20 seeds reach 10⁻⁶ in every dimension | One run of CMA-ES settles there on a few seeds (measured 2–10 % over 100 seeds for n = 4 to 10); restarts are the caller's, and the design has none |
| Seed | `std::uint32_t`, as `BootstrapSettings` | Lab seeds it from the tuning file's seed and a tag (D2) |

### How it works

```mermaid
flowchart LR
    Ask["ask(): λ candidates<br/>x = reflect(m + σ B D z)"] --> Eval["caller evaluates<br/>(any threads)"]
    Eval --> Tell["tell(values)"]
    Tell --> Rank["stable rank, best"]
    Rank --> Update["mean, p_σ, p_c,<br/>C, σ"]
    Update --> Jacobi["C = B D² Bᵀ"]
    Jacobi --> Stop{"stop?"}
    Stop -- no --> Ask
    Stop -- yes --> Done["stopped(): reason"]
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Sphere to 10⁻⁶ within 200 n evaluations, n = 2…10 | `kinetra_cma_es`: 20 seeds per n | Unit |
| Ellipsoid (condition 10⁶) to 10⁻⁶ within 1000 n, n = 2…10 | `kinetra_cma_es`: 20 seeds per n | Unit |
| Rosenbrock to 10⁻⁶ within 1000 n, or its local minimum, n = 2…10 | `kinetra_cma_es`: 20 seeds per n, ≥ 16 reach | Unit |
| Never outside the bounds | First spread of 5 sides and minima past both faces: every candidate, mean and best in [0, 1] every generation; the best on the face | Unit |
| The same per seed | Two runs of one seed: equal candidates every generation, best, mean, σ; another seed differs; a copy continues the same sequence | Unit |
| The same on every platform | Bits pinned: first candidates, and mean and σ after 30 generations; `standard_normal`'s first values | Unit, on CI's Linux and Windows toolchains |
| `standard_normal` | Draws per attempt (2, and 4 after a rejection); mean, variance, kurtosis and tails over 200,000 values | Unit |
| Portable ln and exp | Within 2 ulp of the C library over 10⁻³⁰⁰…10³⁰⁰ (and near 1) and −700…700; edges | Unit |
| Stops and their order; ties; default population; invalid input | Constructed cases per stop, including generations before evaluations when both hold; invalid settings and values refused before any change; `ask`/`tell` after a stop | Unit |
| External consumer | `tests/consumer` runs ten generations and a normal draw | CI |

## What and why

- `include/kinetra/simulation/random.h`: `standard_normal()`; `include/kinetra/simulation/detail/portable_math.h`: `portable_log`, `portable_exp`.
- `include/kinetra/experiment/cma_es.h`, `src/experiment/cma_es.cpp`: `CmaEs`, `CmaEsSettings`, `CmaEsStop` in `Kinetra::Experiment`.
- Tests in `tests/cma_es_tests.cpp` (new suite `kinetra_cma_es`) and `tests/simulation_tests.cpp`; the consumer, the impact table, the experiment and simulation READMEs, the test map, the architecture and the overview.

Part of SMB-M87/Kinetra-Lab#248 (step 5); the issue stays open for the later steps.

## Verification

Full level (public headers, CMake). Locally, `dev` preset (GCC, Debug, `KINETRA_WARNINGS`), warning-free:

- `cmake --build --preset dev --target <core row targets> kinetra_cma_es_tests kinetra_runner_tests` and `ctest --preset dev -j8 -R '<core row regex>|^kinetra_runner:'`: **953/953 passed** (before merging `main`). After merging `main` (MCTS): `ctest --preset dev -R '^kinetra_(monte_carlo_search|cma_es|behavior):'` 155/155 passed.
- `python3 -B -m unittest discover -s tools/tests`: OK. `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run --Werror` on the changed C++ files: clean. `clang-tidy` on `cma_es.cpp` and its tests: no findings left.
- External consumer (`tests/consumer`, Release, no graphics) against this tree: exit 0.
- Pinned bits equal under GCC and Clang at `-O2` and under GCC `-march=haswell -ffp-contract=off`; GCC `-march=haswell` alone gives other bits (as documented).

Worst evaluations to 10⁻⁶ over the test's 20 seeds, against the budget (Release build):

| n | Sphere | Ellipsoid | Rosenbrock | Rosenbrock at its local minimum |
| --- | --- | --- | --- | --- |
| 2 | 168 / 400 | 708 / 2000 | 654 / 2000 | 0 of 20 |
| 4 | 408 / 800 | 1624 / 4000 | 1904 / 4000 | 0 of 20 |
| 6 | 630 / 1200 | 2700 / 6000 | 3735 / 6000 | 0 of 20 |
| 8 | 790 / 1600 | 3950 / 8000 | 5540 / 8000 | 2 of 20 |
| 10 | 910 / 2000 | 5950 / 10000 | 7130 / 10000 | 0 of 20 |

The other dimensions lie between their neighbors; n = 7 and 9 have 2 and 1 seeds at the local minimum.

Mutations, each restored afterwards, each failing the named cases: no reflection (bounds, pinned bits); ties ranked last-first (equal values); generation and evaluation stops swapped (stop order); no value stop (Rosenbrock, tolerances); no step-size adaptation (sphere, ellipsoid, Rosenbrock, bounds, pinned bits); no rank-μ update (pinned bits, degenerate covariance); budget allowed to overrun (limits); best taken from the latest tie (equal values).

CI on head 86905a3: `linux`, `windows (UCRT64)`, `windows (CLANG64)`, `changes` and `checks` all green, so the pinned bits hold on MSYS2 GCC and Clang too.

## Review notes

- Self-review against the checklist: draws only through `random.h` and raw bits; no C-library `exp`/`log` in pinned results; the floating-point flags the helper needs are stated and checked; C-library comparisons read their inputs through a volatile; the module README's test text names the new cases.
- `update()` was split into `recombine`, `adapt_step_path`, `adapt_covariance_path` and `adapt_covariance` to stay under the function-size rule; the pinned bits show the order of operations did not change.
- Found in review and fixed: a σ that drifted toward overflow could have produced a non-finite candidate; `degenerate` now also covers a spread beyond 10¹⁰⁰ sides, and `initial_step` is capped there.
- Limits: one run can settle in a local minimum (Rosenbrock above); a restart strategy is the caller's. Values must be finite: a failing candidate gets a large finite value, as the header says.
- Merged `main` (MCTS, #215) into the branch; the conflict in the core row of `tools/verify/impact.md` kept both new suites.

https://claude.ai/code/session_01PNJvEkcXx9t2XXDzW3rdxY

---
_Generated by [Claude Code](https://claude.ai/code)_
