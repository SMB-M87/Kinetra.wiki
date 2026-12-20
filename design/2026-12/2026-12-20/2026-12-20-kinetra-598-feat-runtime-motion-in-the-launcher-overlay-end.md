# feat(runtime): motion in the launcher, overlay, end screen and bars, with particle, shake and flash drawing

*Pull request [SMB-M87/Kinetra#598](https://github.com/SMB-M87/Kinetra/pull/598), merged 2026-12-20 from `feat/334-animation`.*

## Problem

Step 3 of the plan in https://github.com/SMB-M87/Kinetra/issues/334#issuecomment-7878413380: steps 1 and 2 (#592, #594) gave Kinetra headless motion math and particles, but nothing draws them, nothing reads `Theme::Motion` on screen, and calm mode never reaches the launcher's theme. This step wires them into the runtime and moves the four screens the user chose.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which screens move (the user's form, 2026-12-20 01:58 UTC) | **All four, for everyone, all off in calm mode:** the switch between the launcher menu and an application, the card overlay, the end screen's fade on `Theme::Motion`, every `named_bar` following its value | The user's answer: "Overgang menu ↔ applicatie, Kaart-overlay, Eindscherm, Balken volgen hun waarde" |
| Platforms (the user) | Motion must behave the same on Linux, Windows and the web build. Every effect steps on the frame time the launcher already measures with `std::chrono::steady_clock`; no platform branch, no wall clock inside a mechanism, nothing in the simulation | The user: "er moet compatibiliteit worden gegarandeerd voor Linux het is niet allemaal voor windows" |
| A transition never takes a tap (the user) | **Input goes to the screen being shown at once:** a fade only changes how the frame draws (`ScopedOpacity` around the draw), never which screen reads input or when. The overlay's hit areas are its final layout from the first frame of its fade; a test clicks START 0.1% into the fade | A tap on a phone in the web build must never be swallowed or delayed |
| Menu ↔ application switch | A **0.25 s fade in from the new screen's background** (`screen_fade_seconds`, ease-out cubic), in **one place**: `LauncherLoop::switch_screen()` (theme, fade) called once wherever a switch happened. The first application of a run opens without a fade | Cheap (no second screen drawn), and SMB-M87/Kinetra-Lab#1136 (EXIT on the web build returns to the menu) changes only the trigger, not the switch |
| Card overlay | **0.18 s fade and a 12 px slide up** (`card_overlay_seconds`, `card_overlay_slide`), on opening and on closing. `LaunchMenu::advance(real_seconds, motion)` steps it; a menu that is never advanced shows its overlay at once, as before | Keeps every existing caller of `LaunchMenu` unchanged |
| End screen | `EndScreenState::opacity(motion)`: the fade takes `fade × transition_scale`; the lock is not scaled | The lock guards against a stray tap, which calm mode must not shorten |
| `named_bar` | Follows its **share of the maximum** (so a new maximum moves it too) with a half-life of 0.08 s (`named_bar_half_life`) through `Frame::follow`, kept in `FrameState` by widget id. It moves only when the owner keeps the `FrameState` across frames and calls `advance(real_seconds)` once per frame; a state made fresh every frame, as Lab's HUD panels do today, keeps the old jump. A value not drawn for a frame is forgotten. The number shows the true value | No change for a caller that does not opt in; the text never lies |
| Calm reaches the theme | `LauncherBindings::accessibility` (`shared_ptr<const Accessibility>`): the launcher applies `theme_for` to the menu and to an application's theme, and again when calm changes | The plan's decision; Lab already shares one `Accessibility` between its applications |
| Draw helpers | `kinetra/runtime/effects.h`: `draw_particles` (one `Renderer::box` per particle, alpha × (1 − progress)), `ScopedShake` (moves `runtime.camera` by the shake's pixel offset for the drawing only), `draw_flash` (fills its area by the flash's intensity; with `flashes` off a steady border holds the event) | The plan's helpers; a lab owns its own `ParticleField`, `Shake` and `Flash` |
| One duration rule | `transition_seconds(seconds, motion)` in `view/motion.h`, used by `Transition`, `Follower` and the end screen | One place for what `transition_scale` means |
| Particle cap (the plan: the default stays only if 4,096 update and draw in under 1 ms) | **Kept: default 512, at most 4,096.** 4,096 particles: advance + draw calls best 0.167 ms, average 0.193 ms over 60 frames; whole frame (software GL, 640 × 400, uncapped) average 1.07 ms | Measured by the graphics test below, release build, this container |
| #594 nit | `Particle::progress()` reads 1 (finished) for a life of 0 or less, not NaN | The reviewer's point on #594 |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A particle without a life | `kinetra_particles`: progress 1 for life 0 and below | dev |
| End screen on `Theme::Motion` | `kinetra_ui_widgets`: opacity at scale 1, 2, 0.5 and calm; the lock holds | dev |
| Bars follow | `kinetra_ui_widgets`: no follow without `advance`; moves toward the target; one 0.1 s step equals ten 0.01 s steps; two frames in one step advance once; calm snaps; a skipped frame forgets; a new maximum moves the bar | dev |
| Overlay fade, and taps during it | `kinetra_launcher`: fades in, out, calm at once, never-advanced menu at once; START takes a click 0.1% into the fade | dev |
| Particles, shake, flash draw | `kinetra_engine_graphics`: pixels of a box that fades with age; calm emits none; the shaken box moves and the camera comes back; calm does not shake; flash fills and fades; calm draws a border only | graphics |
| Menu ↔ application fade | `kinetra_engine_graphics`: through `run_launcher`, the switch frame draws at opacity 0, then rises, then 1 after 0.25 s; calm draws every frame at 1 and the session sees `transition_scale` 0 | graphics |
| Draw cost of 4,096 particles | `kinetra_engine_graphics`: reports the cost (no time assertion: CI runners vary) | graphics |
| Same on Linux, Windows and web | CI's linux, windows (UCRT64, CLANG64) and web jobs | CI |

## What and why

Closes #334

Step 3 of 3: the runtime draws particles, a shaken scope and a flash; calm mode reaches the launcher; the launcher fades between menu and application and fades its card overlay in and out; the end screen fades on `Theme::Motion`; a `named_bar` follows its value. Steps 1 and 2 merged in #592 and #594.

Screenshot (offscreen render, SDL offscreen and software GL, made with the calls the graphics tests use): https://claude.ai/artifact/DoGsHzfbyrmD9LVbLiWFRM. It shows 1,200 particles in three bursts, five boxes shaken over their place at rest, the card overlay 45% into its fade and slide, and the menu 20% into the screen fade.

## Release video

- **Title card** Calm motion: screens fade, bars glide, calm mode keeps it all still.
- **Plain narration** Pick a lab and it fades in; hover a card and its overlay rises; the census bars glide to their new values. Turn on calm mode in the settings and everything snaps at once.
- **Programmer narration** Every effect steps on the real frame time and reads `Theme::Motion`; calm mode sets each scale to 0. Input never waits for a fade: the new screen takes the tap on its first frame. Film the launcher with any seed: hover a card, start a lab, open the settings, toggle calm, go back to the menu.

## Verification

Risk level: Full (verify skill step 2: `include/kinetra/**`, `src/runtime/**` and `CMakeLists.txt`; impact table rows view and runtime: "Runtime and launcher: always Full").

Run on head `26f4134a`, in the worktree's `build-dev` and `build-graphics` (`CCACHE_BASEDIR=/home/user`):

- `cmake --build --preset dev` (whole tree, no warnings) and `ctest --preset dev-fast -j8`: 1710/1710 passed.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests` and `ctest --preset graphics -L graphics`: 78/78 passed (SDL offscreen, software GL).
- `clang-format` 23.1.5 `--dry-run --Werror` on every changed `*.h` and `*.cpp`: clean.
- Clang syntax check (`clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only`, flags from `compile_commands.json`; headers with `-x c++ -Wno-pragma-once-outside-header`) of each of the 16 changed files: clean.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B tools/check_comments.py`, `python3 -B tools/check_test_input.py`, `python3 -B -m unittest discover -s tools/tests`: all pass.
- Not run here: the Windows and web builds (CI's jobs).

## Review notes

- The fade wraps the whole draw in `ScopedOpacity`, so overlapping translucent panels show through each other for the 0.25 s of the fade (visible in the screenshot's overlay quarter). A cross-fade from the old screen would need two screens drawn per frame; I judged the plain fade enough.
- `EndScreenState::opacity()` keeps a default `Motion{}`, so Lab's calls compile and behave as before.
- `Frame::follow` makes `named_bar` call `Frame::id(label, card)`, which counts occurrences: a later widget with the same label and card gets the next occurrence.
- Lab follow-up: SMB-M87/Kinetra-Lab#1147, opened by the orchestrator (this session may not write to Kinetra-Lab). It must also make dotio (`session.cpp:418`, `:440`) and i4sim (`session.cpp:352`) pass `theme().motion` to `opacity()` before dotio's `fade = 0` is dropped. Its scope: pass the guide memory's `Accessibility` to `run_launcher` (`launcher/src/main.cpp`, `alone.cpp`); keep each HUD panel's `FrameState` (evo's census first) across frames with `advance(elapsed)`; drop dotio's `fade = 0` for calm in `end_screen_state`; particles and shake in the Demo from its own seed; check captures that cross a switch between menu and application, which now fade for 0.25 s.

### For the next worker

- SMB-M87/Kinetra-Lab#1136 (EXIT on the web build returns to the menu): change only the trigger in `LauncherLoop::frame` (`SessionStep::exit` on the web build); the switch itself (theme and fade) is `switch_screen()`.
- `run_launcher` tests that count renders after a switch: `ScriptedApplication::request_at` applies to every session it creates, so a test that starts a second session resets `request` in `on_create`.
- `ctest --preset graphics` without `-L graphics` lists the dev-only targets of that tree as "Not Run" and reports them as failures.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnJ4FidszABbnjMdiG) · tester: started by the manager at Full · [orchestrator](https://claude.ai/code/session_01PNJvEkHN3AuRVNDbHFQgzM)

Effort: 302.3k tokens written (≈ 465 pages) · 69.8M read · $31.81 at 2026-12 prices, 04:09 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnJ4FidszABbnjMdiG","role":"worker","written":302285,"read":69773522,"usd":31.814,"model":"opus","at":"2026-12-20T04:09:13Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
