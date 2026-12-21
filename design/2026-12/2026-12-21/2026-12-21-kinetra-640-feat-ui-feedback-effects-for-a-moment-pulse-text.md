# feat(ui): feedback effects for a moment: pulse, text pop, calm forms and strengths

*Pull request [SMB-M87/Kinetra#640](https://github.com/SMB-M87/Kinetra/pull/640), merged 2026-12-21 from `feat/639-feedback-effects`.*

## Problem

The labs of Kinetra-Lab need short feedback at a moment: hits, pickups, death, a wave cleared, an order done (SMB-M87/Kinetra-Lab#822: Dotio playful, i4sim tight, Demo neutral). Every effect must read `Theme::motion`, so calm mode switches all of them off in one place, and each needs a steady form in calm mode (an outline, a tint that holds).

What Kinetra already has, though #822 says otherwise: `Shake` (`view/motion.h`) and `ScopedShake` (`runtime/effects.h`) shake the camera and read `shake_scale`; `Flash` and `draw_flash` flash an area, read `flashes`, keep to `calm_flashes_per_second` and show a held border in calm mode. What is missing:

- **A pulse:** a swell and a spreading ring at a point (a pickup, an order done).
- **Text that moves only at a moment:** `TextEffects` holds an outline and a shadow, nothing that moves.
- **A steady form for a shake:** in calm mode a shake does nothing, so the hit is lost.
- **Named strengths**, so three labs share one tight, one neutral and one playful set instead of each guessing numbers.
- **A bug** found while making the pictures: `draw_flash`'s calm form drew its border with `FrameStyle`'s default fill, opaque black, so in calm mode a flashed area went black for the flash's time. The test drew on black and could not see it. Fixed in the first commit, with a test that draws on green.

**Pictures for the strengths:** [Feedback effect strengths](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3), drawn by the engine's renderer (desktop 1280×800 beside a 390×844 phone, 30 frames a second, a looping clip and a still per option). The pulse and the text pop there are prototypes in a scratch program; the shake and the flash are the engine's own. One link per option:

| Effect | Tight | Neutral | Playful | Calm form |
| --- | --- | --- | --- | --- |
| Shake | [4 px, trauma 0.5](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#shake-tight) | [8 px, 0.6](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#shake-neutral) | [14 px, 0.8](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#shake-playful) | [outline on the hit](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#shake-calm) |
| Flash | [0.10 s, 25%](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#flash-tight) | [0.18 s, 40%](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#flash-neutral) | [0.28 s, 60%](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#flash-playful) | [held border](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#flash-calm) |
| Pulse | [+12%, ring 1.6×, 0.25 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#pulse-tight) | [+25%, 2.2×, 0.40 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#pulse-neutral) | [+45%, 3×, 0.60 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#pulse-playful) | [still ring](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#pulse-calm) |
| Text pop | [from 1.15×, 0.20 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#text-tight) | [from 1.4×, 0.30 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#text-neutral) | [from 2×, 0.45 s](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#text-playful) | [accent outline](https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3#text-calm) |

### The mechanisms

State without drawing goes in `include/kinetra/view/motion.h` (headless, beside `Shake` and `Flash`); drawing goes in `include/kinetra/runtime/effects.h`. Every class advances by real seconds the application passes, so a run is deterministic for its frame times; no global state. An application starts an effect at the moment by one call, then advances and draws it each frame:

```cpp
const FeedbackStrength &look = feedback_playful;
Shake shake(seed, look.shake_offset, look.shake_fade_seconds);
Flash flash(look.flash_seconds);
Pulse pulse(look.pulse_seconds, look.pulse_growth, look.pulse_ring);
TextPop pop(look.text_seconds, look.text_from_scale);

shake.add(look.shake_trauma);
flash.trigger(motion);
pulse.trigger();
pop.start();

shake.advance(dt); flash.advance(dt); pulse.advance(dt); pop.advance(dt);
{
    const ScopedShake shaken(runtime, shake);
    draw_world();
    draw_pulse_ring(runtime, player_in_world, radius, pulse, accent);
}
draw_flash(runtime, flash, {1, 0.25f, 0.2f, look.flash_opacity}, play_area);
draw_text_pop(runtime, "WAVE CLEARED", screen_center, size, gold, pop, effects, accent);
```

| Mechanism | Reads | Moves | Steady form in calm mode |
| --- | --- | --- | --- |
| `Shake` (exists) + new `highlighted(motion)` | `shake_scale` | the camera, inside `ScopedShake`; the HUD stays put | `highlighted` is true while trauma is left and `shake_scale` is 0: the application outlines the hit target |
| `Flash` (exists) | `flashes` | a fading fill over an area | a held border, now without the black fill |
| `Pulse` (new) | `transition_scale` (its time stretches with it, like a `Transition`) | `scale(motion)` = 1 + growth × envelope; `ring_scale(motion)` from 1 to `ring` | `highlighted` for its time: `draw_pulse_ring` draws a still ring just outside the body |
| `TextPop` (new) | `transition_scale` | `scale(motion)` from `from_scale` down to 1, `opacity(motion)` from 0 to 1 in the first third, then the text stands still; `stop()` takes it away | the text at its size at once; `highlighted` for its time, `draw_text_pop` draws the highlight as its outline |
| `FeedbackStrength` (new) with `feedback_tight`, `feedback_neutral`, `feedback_playful` | | the numbers the user chooses from the pictures | |

Details: every class advances by real seconds alone and is asked with the motion, as `Flash` is, so switching calm mode on mid-effect takes hold at the next frame; a `Pulse`'s envelope rises in 0.05 s and falls with `ease_out_cubic`; `draw_text_pop` draws the text centred on a point and limits its start size to 96% of twice the distance to the nearer screen edge, so it never runs past the screen (at 2× the phone frame clipped "WAVE CLEARED" without it); the width of every steady outline is one function, `highlight_width(theme)`, the `2 × max(1, border_width)` that `draw_flash` uses today.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Build on what exists | Keep `Shake`, `ScopedShake`, `Flash`, `draw_flash`; add `Pulse`, `TextPop`, `Shake::highlighted`, the strengths | The camera shake and the flash exist and read `Theme::motion`; #822's "no shake, no flash" predates them |
| A text effect is a call at the moment, not a `TextStyle` property (#822's open question) | `TextPop`, started by the application | Decided with the user on 2026-12-20 (through the orchestrator). Text stands still and only a moment moves it (decided 2026-12-11); a property per role would move every text of that role |
| Strengths live in Kinetra as three named presets | `feedback_tight`, `feedback_neutral`, `feedback_playful` in `view/motion.h`, named for what they are, not for a lab; every number of every strength on those three lines, so the user's answer changes constants only | Decided with the user on 2026-12-20 (through the orchestrator). One place for the numbers, shared by three labs; a strength is a look, not a game rule |
| The strengths' values | The proposed values, unchanged: the user answered "good" for each of shake, flash, pulse and text (21:33 UTC on 2026-12-20, through the orchestrator) | Seen by the user: https://claude.ai/artifact/Ww6HGEQHPQJE8MQxqKNND3 on 2026-12-20 |
| A pulse and a text pop read `transition_scale` | 0 in calm mode stops them, 2 makes them twice as slow | `shake_scale` is for camera movement and `flashes` for brightness; a swell is a transition of size |
| A shake's steady form | `Shake::highlighted`, the application draws the outline | Only the application knows the hit target's shape |
| Fix `draw_flash`'s calm fill here | First commit, with a test on a green background | Found by these pictures; the calm form must not hide the area |
| Out of scope | The labs' use (#822's Lab steps), any game rule, Evo | The issue's scope |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `draw_flash`'s calm form leaves the area visible | `kinetra_engine_graphics`: the existing flash case draws calm on green, the centre stays green (failed before the fix) | graphics |
| A pulse rises, falls and ends in its time, stretched by `transition_scale` | `motion_tests`: envelope 0 before, 1 at the peak, 0 after `seconds × transition_scale`; NaN and negative steps ignored; invalid arguments throw | dev |
| Calm mode moves nothing and holds a steady form | `motion_tests`: with `calm_motion`, `Pulse::scale` and `TextPop::scale` are 1, `opacity` 1, `highlighted` true for the effect's time and false after; `Shake::highlighted` while trauma is left | dev |
| A text pop starts large and settles to stand still | `motion_tests`: `scale` from `from_scale` to 1, never rising, exactly 1 after its time | dev |
| The strengths are valid and ordered | `motion_tests`: each preset builds a `Shake`, `Flash`, `Pulse` and `TextPop` without throwing; tight ≤ neutral ≤ playful in every field | dev |
| The ring and the pop draw where they should | `kinetra_engine_graphics`: the ring's pixels at the grown radius mid-pulse and none after; calm draws the still ring; a popped text is wider at the start than at rest and stays inside the viewport; calm draws the highlight outline | graphics |
| The public names work from outside | the external consumer (`tests/consumer/main.cpp`) uses each new name | CI |

Risk level: Full (verify skill: `include/kinetra/runtime/**` and `include/kinetra/view/**` are public headers).

## What and why

Closes #639

The mechanisms for feedback at a moment: a pulse, a text pop, a steady form for a shake and named strengths beside the existing shake and flash, each reading `Theme::motion`. The user chose the strengths from the pictures and kept the proposed values.

## Release video

- **Title card** Feedback at a moment
- **Plain narration** A hit shakes the world, a pickup swells, a wave cleared pops in; with calm mode on, nothing moves and an outline marks the moment instead.
- **Programmer narration** `Shake`, `Flash`, `Pulse` and `TextPop` advance by the frame's real seconds and read `Theme::motion`; each has a steady form when calm mode sets the motion to zero.

Film the capture of the pictures (Dotio's scene once #822's Lab step lands), playful strength, then calm mode on.

## Verification

Risk level: Full (verify skill: public headers under `include/kinetra/view/**` and `include/kinetra/runtime/**`, and `src/runtime/**`).

After the review's fixes, on 3b123962: `kinetra_engine_graphics` 88 of 88 (the new edge case failed without its fix), the view row's dev suites 910 of 910, clang-format, Clang and the docs checks clean.

On ee4ecb0b, before the tester; after the tester's tests and the fix of its finding, on 18d66bc4: `kinetra_engine_graphics` 87 of 87, the view row's dev suites 910 of 910, clang-format, Clang and the docs checks clean.

- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`; `SDL_VIDEODRIVER=offscreen ctest --preset graphics -R '^kinetra_engine_graphics:'`: 84 of 84 passed. The flash case failed without the first commit's fix (1 of 9 assertions).
- The view row of `tools/verify/impact.md` (it covers the runtime row's dev suites): `cmake --build --preset dev --target` its 19 targets; `ctest --preset dev-fast -R '^kinetra_(actions|behavior|control|debug_steer|episodes|failure_artifacts|label_stack|launcher|layer_set|motion|particles|presentation|record|settings_view|synthetic_input|ui_explain|ui_layout|ui_touch_controls|ui_widgets):'`: 905 of 905 passed.
- The external consumer: `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, built and run: exit 0.
- `clang-format` 23.1.5 `--dry-run --Werror` on the six changed files; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on `effects.cpp`, `runtime_tests.cpp` and `motion_tests.cpp` (the header through them): clean.
- `python3 -B tools/check_comments.py`, `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: clean.

## Review notes

### For the next worker

- Kinetra has no demo program: the pictures came from a scratch program that links `Kinetra::Runtime`, draws a sample scene, reads each frame back with `runtime.reader()` under `SDL_VIDEODRIVER=offscreen`, and turns the frames into GIFs with ffmpeg. It took about ten minutes to write and is worth keeping in mind for any look decision.
- A pulse ring's centre is in world units, a text pop's in screen pixels; the parameter names say so (the tester's finding).
- For the module page's contracts (the reviewer's nits): a calm text pop's highlight is at most `font_spread` atlas pixels wide, about 1.24 × size screen pixels, so below size 1.6 it is thinner than `highlight_width`; when `text_available()` is false, `draw_text` falls back to bitmap text, which draws no outline, so the calm highlight is gone there.
- A text pop's width limit is twice the distance to the nearer screen edge, so a pop at a pickup stays on screen (the reviewer's finding).
- `FrameStyle{}`'s fill is opaque black (`Color{}` has `a = 1`): a frame meant as a border only must say `.fill = {0, 0, 0, 0}`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpBqFuAUepeamPu2Vx) · [tester](https://claude.ai/code/session_01PNJvEoFtKe6cShWtZL4Ckc) · [orchestrator](https://claude.ai/code/session_01PNJvEkJZiZxN7g6V1k5yRi)

Effort: 90.0k tokens written (≈ 138 pages) · 33.0M read · $13.67 at 2026-12 prices, 12:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpBqFuAUepeamPu2Vx","role":"worker","written":89982,"read":32985738,"usd":13.67,"model":"opus","at":"2026-12-21T12:25:14Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
