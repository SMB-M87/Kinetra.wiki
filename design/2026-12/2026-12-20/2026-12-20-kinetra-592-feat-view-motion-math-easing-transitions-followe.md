# feat(view): motion math: easing, transitions, follower, shake and flash

*Pull request [SMB-M87/Kinetra#592](https://github.com/SMB-M87/Kinetra/pull/592), merged 2026-12-20 from `feat/334-motion`.*

## Problem

Kinetra has no easing, tween or spring helper (only `lerp`), and nothing reads `Theme::Motion`. Step 1 of the [plan for #334](https://github.com/SMB-M87/Kinetra/issues/334#issuecomment-7878413380) adds the headless motion math that steps 2 (particles) and 3 (runtime wiring) build on, and the `particle_scale` field the plan decided.

## Decisions

The plan's Decisions table holds the load-bearing choices (clock, out of the simulation, `transition_scale`, `shake_scale`, `flashes`, `particle_scale`). Choices made inside this step:

| Decision | Choice | Why |
| --- | --- | --- |
| Time type | `advance(double real_seconds, …)`, state in `double`, values out as `float` | Same as `Slowdown`, `EndScreenState` and `LongPress`; frame times summed in `double` keep one 0.1 s step equal to ten 0.01 s steps |
| Follower's parameter | A **half-life**: from rest it covers half the way in that time (rate `1.67835 / half_life`, the root of `(1 + x) e^-x = 0.5`); the exact critically damped solution, so it does not depend on the frame rate. It never passes its target: `follow` drops a speed that points away from the new target, and a step that would cross the target ends on it with no speed (the exact curve crosses at most once, so every frame rate stops on the same frames' values) | A bar's designer thinks in "how quickly", not in a spring constant; a bar must not show a value past the real one (tester, after a retarget) |
| Shake noise | Value noise in two axes: knots `frequency` times a second (default 15) each knot hashed (splitmix64 finaliser) from the seed and its index, smoothstep between knots; the noise always advances, trauma or not | Deterministic for a seed on every platform (integer arithmetic), `advance` takes constant time however long the frame (a sequential generator drew once per knot: `advance(1e7)` took 3.6 s), and one long frame lands on the same knots as many short ones |
| Where `shake_scale` is read | In `offset(motion)`, not in `advance` | Turning calm on mid-shake stops it on the next frame |
| Flash spacing | A flash only when more than 1/3 s (plus 1 µs) has passed since the last one let through, so any one-second window holds at most three; a flash lasts at most that interval (`Flash(seconds)` throws above it) | `calm_flashes_per_second`; the 1 µs keeps a frame time summed to exactly 1/3 s on the safe side |
| Flash under `flashes = false` | `trigger` returns `false`, intensity stays 0, and `highlighted(motion)` holds for the flash's seconds | The plan's "the event shows as a steady highlight instead"; how it is drawn is step 3's |
| Where `flashes` is read | In `trigger(motion)`, `intensity(motion)` and `highlighted(motion)`: under calm a fading flash reads 0 and shows as the highlight for its remaining time | Calm switched on mid-flash stops it on the next frame, as with `shake_scale` |
| A flash held back by the spacing | `trigger` returns `false` and starts the steady highlight; `highlighted` is false while a flash is still showing | Every event leaves a trace on screen; the fading flash already is one |
| Bad scales | `transition_scale` is read in [0, `max_transition_scale` = 4], `shake_scale` in [0, 1]; NaN and negative read as 0 (calm); the easing curves map NaN to 0 | `+inf` no longer jumps to the end; the cap is above 1 because a scale of 2 (slower) is a tested use; a shake never exceeds `max_offset` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each curve's ends and monotony, clamped outside 0..1 | `kinetra_motion:each easing curve runs from 0 to 1 …` | unit |
| A transition reaches its end in its seconds, runs back, ignores bad frame times | `kinetra_motion:a transition reaches its end …` | unit |
| `transition_scale` stretches the duration; 0 jumps on the first frame | `kinetra_motion:a transition's scale stretches …` | unit |
| Follower: half the way in its half-life; one 0.1 s step equals ten 0.01 s steps; never past the target; 0 scale snaps | three `kinetra_motion:a follower …` cases | unit |
| Shake: linear fade, offset within `max × trauma²`, same seed same offsets, other seed other, coarse equals fine steps | three `kinetra_motion:… shake …` cases | unit |
| `shake_scale` scales the amplitude, calm gives none | `kinetra_motion:the shake scale sets the amplitude …` | unit |
| At most three flashes in any second at 30, 60 and 144 Hz; fade; steady highlight without flashes | three `kinetra_motion:… flash …` cases | unit |
| Calm motion has `particle_scale` 0, the plain theme 1 | `kinetra_ui_layout:calm mode takes the theme's shake, flashes, transitions and particles away …` | unit |

## What and why

Part of #334

`include/kinetra/view/motion.h`, header-only like the rest of `view`: `smoothstep`, `ease_out_cubic`, `ease_in_out_cubic`; `Transition` (progress 0..1 over a duration, reversible, reads `transition_scale`); `Follower` (critically damped, reads `transition_scale`); `Shake` (trauma, own seeded noise, reads `shake_scale`); `Flash` (rate limiter, reads `flashes`). `Theme::Motion` gains `float particle_scale{1}`, 0 in `calm_motion`. New test target `kinetra_motion_tests`, in the `view` row of `tools/verify/impact.md` and in the core `simulation` row (it includes `math.h` and `random.h`). Nothing uses the mechanisms yet: steps 2 and 3 do.

## Verification

Risk level: Full (verify skill step 2: `include/kinetra/**` and `CMakeLists.txt`; the plan's step said Targeted, the table raises it). Block `code`, on `8629ca88` (code) and `9eaf1b66` (impact table only), in `build-dev`:

- `cmake --build --preset dev --target kinetra_debug_steer_tests kinetra_failure_artifacts_tests kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_layer_set_tests kinetra_label_stack_tests kinetra_action_tests kinetra_motion_tests kinetra_synthetic_input_tests kinetra_tests kinetra_ui_layout_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests kinetra_control_tests kinetra_record_tests`: no warnings.
- `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|failure_artifacts|label_stack|launcher|layer_set|motion|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 739 of 739 passed.
- `clang-format` 23.1.5 `--dry-run --Werror` on the four changed C++ files: clean.
- `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `tests/motion_tests.cpp` and `tests/ui_layout_tests.cpp`: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py`, `python3 -B -m unittest discover -s tools/tests` (692 tests): all pass on `9eaf1b66`. On `8629ca88` CI's `linux` job failed `test_impact_table` (the suite was missing from the core `simulation` row); fixed in `9eaf1b66`.
- Not run here: the graphics suite and the external consumer (CI).

## Review notes

Look at `Follower::advance` (the exact solution) and `Flash::trigger` (the spacing and its margin).

### For the next worker

- `Shake` and `Flash` advance without a `Motion`; they read it in `offset(motion)`, and in `trigger(motion)`, `intensity(motion)` and `highlighted(motion)`. `Transition` and `Follower` read it in `advance`.
- `Shake`'s offset is in the caller's units (`max_offset`, default 8); step 3 converts it to world units for `ScopedCameraShift`.
- A new test target that includes `simulation/math.h` or `random.h` also goes into the core `simulation` row; run `python3 -B -m unittest discover -s tools/tests -p test_impact_table.py` before the push.
- `particle_scale` exists but nothing reads it: step 2's `ParticleField::emit` does.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnJ4FidszABbnjMdiG) (step subagent of the manager) · tester: the manager starts it (Full)

Effort: 110.6k tokens written (≈ 170 pages) · 17.4M read · $10.07 at 2026-12 prices, 02:24 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnJ4FidszABbnjMdiG","role":"manager","written":110646,"read":17359704,"usd":10.073,"model":"opus","at":"2026-12-20T02:24:09Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
