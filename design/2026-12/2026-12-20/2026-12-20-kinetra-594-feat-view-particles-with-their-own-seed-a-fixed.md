# feat(view): particles with their own seed, a fixed cap and exact drag (#334 step 2)

*Pull request [SMB-M87/Kinetra#594](https://github.com/SMB-M87/Kinetra/pull/594), merged 2026-12-20 from `feat/334-particles`.*

## Problem

Step 2 of the [plan for #334](https://github.com/SMB-M87/Kinetra/issues/334#issuecomment-7878413380): Kinetra has no particles, and nothing reads `Theme::Motion::particle_scale` (added in #592). The engine needs a headless particle mechanism that a lab owns and steps, that stays out of the simulation, and that behaves the same on Linux, Windows and the web build.

## Decisions

The plan's Decisions table holds the load-bearing choices (clock, out of the simulation, particles under calm, cap and cost). Choices made inside this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Random draws | The field's own `std::mt19937` (seeded by the caller), read only through `uniform_signed_unit` / `uniform_between` from `random.h`; a direction is a point drawn in the unit disc by rejection and divided by `std::sqrt` of its squared length. No `std::*_distribution`, no `sin`/`cos` | `mt19937`'s output is fixed by the standard; the standard distributions and the trigonometric functions differ between libstdc++, MSVC's library and Emscripten's; `sqrt` is correctly rounded everywhere |
| Gravity and drag | Set at construction (`ParticleField(seed, gravity, drag, capacity)`), validated. `advance` uses the exact solution of `v' = g − k v` in a form that stays right for every drag, zero included: over a step `t`, with `x = k t`, `v ← keep·v + travel·t·g` and `p ← p + travel·t·v + fall·t²·g`, where `drift_over` gives `keep = e^(−x)`, `travel = (1 − e^(−x))/x` and `fall = (x − 1 + e^(−x))/x²`: by a 16-term series below `x = 0.5`, and by `detail::portable_exp` above. At `k = 0` the series gives the exact parabola, so there is no separate no-drag branch | Frame-rate independent by construction (one 0.1 s step matches ten 0.01 s steps); the series avoids the cancellation that lost gravity for a small drag (tester on #594, `k = 1e-6`); `portable_exp` gives the same bits on every platform where `std::exp` may not |
| Oldest replaced | Particles live in a vector in emission order; a dead particle leaves by a stable `std::erase_if`; a burst into a full field erases the oldest from the front first. A burst larger than the capacity emits `capacity` particles | Keeps "oldest" exact with no age bookkeeping; the cost below shows the copies are cheap |
| `particle_scale` | Read in `emit(burst, motion)`: count = `round(count × scale)`, the scale read in [0, `max_particle_scale` = 4], NaN and negative as 0 (as `motion.h` reads its scales) | Calm (0) emits none; a scale above 1 is "more particles", capped so a bad theme cannot flood the field |
| What a particle carries | `position`, `velocity`, `size`, `color` (the view's `Color`), `age`, `life`, and `progress()` = age / life in [0, 1] | Step 3 draws each as one box and fades it by `progress()` |
| `mix64` | Not moved: the field draws from `mt19937` and needs no hash mixer | The brief moves it only if this step needs one; the reviewer's nit on #592 stays open for the manager |
| Bad input | The constructor throws on non-finite gravity, negative or non-finite drag, capacity outside 1..4096; `emit` throws on a non-finite value, a negative count, or speeds or lives out of order (`min_life` > 0); `advance` ignores a frame time that is not positive and finite | Same contract as `motion.h`: a programming error throws, a bad frame time is a frame that did not happen |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The cap holds; a full field replaces its oldest; a burst over the cap keeps the cap; default 512, at most 4,096 | `kinetra_particles:a field holds at most its capacity …` | unit |
| Same seed and frame times give the same field, another seed another | `kinetra_particles:the same seed and frame times give the same field …` | unit |
| The same seed gives the same bits on Linux, Windows and the web build | `kinetra_particles:the same seed gives the same field on every platform` (a fixed fingerprint; CI's `linux`, `windows` and `web` jobs run it) | unit |
| `particle_scale` 0 (calm) emits none; 0.5 halves; NaN and negative 0; capped at 4 | `kinetra_particles:the particle scale sets how many …` | unit |
| A burst starts at its position, within its speeds and lives, in no favoured direction | `kinetra_particles:a burst's particles start …` | unit |
| Exact parabola without drag; terminal speed `g/k` and the exact curve with drag | two `kinetra_particles:…` cases | unit |
| Frame-rate independence with gravity and drag | `kinetra_particles:a field does not depend on the frame rate` | unit |
| A particle leaves at the end of its life; a bad frame time moves nothing; bad settings throw | three `kinetra_particles:…` cases | unit |
| The simulation's fingerprints are the same with particles and shake on, off and calm | `kinetra_particles:a run gives the same fingerprints …`: a `World` with bouncing balls and its own random kicks, 300 ticks; a presentation driver emits a burst and adds trauma on each bounce (it saw bounces, particles and a shaken offset) | unit |

## What and why

Part of #334

`include/kinetra/view/particles.h`, header-only like the rest of `view`: `Burst` (where, how many, speeds, lives, size, colour), `Particle`, and `ParticleField` (fixed capacity, `emit(burst, motion)` reading `particle_scale`, `advance(real_seconds)` with gravity and drag, oldest replaced, its own seeded generator). New test target `kinetra_particles_tests`, in the `view` row of `tools/verify/impact.md`, the core `simulation` row (it includes `random.h` and `physics.h`) and the fingerprint row. Nothing uses the field yet: step 3 draws it.

**Headless cost** (the plan's measurement; `g++ 13.3 -O2 -DNDEBUG`, Xeon 2.3 GHz, best of five, 1,000 frames of 1/60 s with gravity and drag, no particle dying):

| Particles | `advance` per frame | `emit` of all at once |
| --- | --- | --- |
| 512 | 1.06 µs | 7.2 µs |
| 4,096 | 8.41 µs | 60.9 µs |

`advance` for 4,096 particles takes under 1 % of the 1 ms budget, so the update leaves the default (512) and the cap (4,096) to step 3's draw measurement.

## Verification

Risk level: Full (verify skill step 2: `include/kinetra/**` and `CMakeLists.txt`; the plan's step said Targeted, the table raises it). Block `code`, on `ff9fea21`, in `build-dev`:

- `cmake --build --preset dev --target kinetra_debug_steer_tests kinetra_failure_artifacts_tests kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_layer_set_tests kinetra_label_stack_tests kinetra_action_tests kinetra_motion_tests kinetra_particles_tests kinetra_synthetic_input_tests kinetra_tests kinetra_ui_layout_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests kinetra_control_tests kinetra_record_tests`: no warnings.
- `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|failure_artifacts|label_stack|launcher|layer_set|motion|particles|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 772 of 772 passed.
- `clang-format` 23.1.5 `--dry-run --Werror` on `include/kinetra/view/particles.h` and `tests/particles_tests.cpp`: clean.
- `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on both files: clean.
- The fixed fingerprint also holds with `clang++ -O0` and `-O2` (as well as GCC in `build-dev`).
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py`, `python3 -B -m unittest discover -s tools/tests`: all pass.
- Not run here: the graphics suite, the `windows` and `web` jobs and the external consumer (CI).

## Review notes

Look at `ParticleField::advance` (the exact drag solution) and the fixed fingerprint test, which is what holds the platforms together.

### For the next worker

- A build that fuses multiply and add (`-march=x86-64-v3`, or GCC's default `-ffp-contract=fast` on an FMA target such as arm64) gives other bits in the fixed-fingerprint test: checked here with GCC and Clang at `-march=x86-64-v3`. CI's targets (x86-64 baseline, wasm) have no FMA, so it holds there; the simulation has the same exposure and no build flag pins it. Issue #596 for `-ffp-contract=off` engine-wide.
- Step 3 draws a `Particle` as one box sized `size`, faded by `1 - progress()`; the field's units are the caller's (world units for a lab).
- `ParticleField` advances on whatever time the caller passes: real time for UI, real time × the time control's rate for a lab's world effects (the plan's clock decision).
- A new test target that includes `fingerprint.h` also goes into the fingerprint row of the impact table; `test_impact_table` names the row.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnJ4FidszABbnjMdiG) (step subagent of the manager) · tester: started by the manager at Full · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 147k tokens written (≈ 226 pages) · 25.2M read · $13.58 at 2026-12 prices, 02:30 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnJ4FidszABbnjMdiG","role":"worker","model":"opus","step_model":"opus","written":147132,"read":25164099,"usd":13.58262326,"at":"2026-12-20T02:30:47Z"} -->


---
_Generated by [Claude Code](https://claude.ai/code)_
