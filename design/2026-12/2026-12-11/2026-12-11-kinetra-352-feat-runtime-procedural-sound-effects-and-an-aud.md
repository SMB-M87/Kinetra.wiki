# feat(runtime): procedural sound effects and an audio device

*Pull request [SMB-M87/Kinetra#352](https://github.com/SMB-M87/Kinetra/pull/352), merged 2026-12-11 from `feat/223-audio`.*

## Problem

Kinetra has no audio: the runtime starts SDL with video only (`src/runtime/window.cpp`) and there is no mixer. Lab wants sound for UI feedback and for Dotio's death moment (SMB-M87/Kinetra-Lab#476), later for a gift picked up and the hunter that comes near. This pull request is the engine side; Lab's use of it is a follow-up issue.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Source of sound | Procedural: a `SoundEffect` is up to four `Tone`s (waveform sine, square, triangle, saw or noise; an exponential pitch slide; a linear attack-hold-release envelope; a delay), synthesized while it plays | No sound files to make, license or package; fits Dotio's pixel-art style (SMB-M87/Kinetra-Lab#482); an effect is a reviewable constant |
| Library | Own code for synthesis and mixing; SDL2's audio device (already linked) as the only backend. No SDL_mixer, miniaudio or sfxr port | A few hundred lines cover tones and noise; a library would add a dependency to the runtime and the web build for loading files we do not have |
| Split | `kinetra/runtime/sound.h`: `Tone`, `SoundEffect`, the palette `sounds::` and `SoundMixer` — header-only and free of SDL, so it is tested in `dev` without a device. `kinetra/runtime/audio.h`: `Audio`, reached through `Runtime::audio()` like `renderer()`, `pacer()` and `reader()`, owning the SDL device in `src/runtime/audio.cpp` | Keeps the device thin and the sound testable; follows the runtime's existing part pattern |
| Mixer | Mono, 32-bit float, 48 kHz asked for (SDL converts to what the device has). At most 16 voices; a 17th sound replaces the oldest. Master volume 0–1 and mute; output clamped to [-1, 1]. Noise from a per-voice xorshift seeded by a play counter, so the same calls give the same samples. Mixing a buffer in chunks gives the same samples as in one piece | Bounded work in the audio callback, no allocation there; deterministic output makes the mixer testable and leaves the door open for recording sound with captures |
| Threading | SDL's callback runs the mixer on the audio thread; `Audio::play()` and the volume setters take `SDL_LockAudioDevice` for the few instructions that add a voice. Not `SDL_QueueAudio` from the frame loop | A slow or stalled frame (a window drag) would starve a queue fed per frame; the callback keeps sound smooth |
| When the device opens | On the first `play()`, not with the window: `SDL_InitSubSystem(SDL_INIT_AUDIO)` and `SDL_OpenAudioDevice`. On failure (no device, CI, `SDL_AUDIODRIVER` unknown) the runtime stays silent: `available()` is false and `error()` holds SDL's message; nothing throws. The device closes before the window's `SDL_Quit` | A program that plays nothing opens nothing; a missing sound card must never stop a lab |
| Determinism | The simulation never sees audio: applications call `runtime.audio().play(...)` from presentation code, as they draw | Runs stay deterministic and headless builds silent, as the issue asks |
| Palette | `sounds::click()` (UI feedback), `sounds::hit()`, `sounds::pickup()` (a gift), `sounds::death()`, `sounds::warning()` (the hunter near); tuned from classic chiptune shapes (a square blip, a rising arpeggio, a falling slide with noise) | The issue's moments; mechanism in Kinetra, which sound a lab plays where stays Lab's |
| Settings | `SoundSettings { bool on; float volume; }` that an application keeps for the run and applies with `audio().apply(settings)`; while sound is off, `play()` does nothing and opens no device, and `sound_row(SoundSettings &)`: a `ToggleRow` "SOUND" for the settings panel, like `calm_mode_row()`. A volume row in the panel is a follow-up | Reuses the existing check-box row; volume is an API now and a row when Lab asks for it |
| Defaults | Sound on, volume 0.3: the defaults of `SoundSettings`, and so of `SoundMixer` and `Audio` before `apply()` | Decided by the user on 2026-12-11, through the orchestrator: it changes the program for everyone |
| Web build (#218) | Not built yet. SDL2's Emscripten backend opens the device but browsers keep the AudioContext suspended until a tap or key; noted in the README's open points for #218 | Nothing to build against today |
| Captures and the release video | Out of scope; a follow-up issue: render the mixer offline next to the captured frames | The mixer's determinism makes this possible later |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A tone lasts `delay + attack + hold + release` and is silent before and after | `kinetra_sound_tests`: render one tone, find the first and last non-zero sample | dev |
| The envelope peaks at `volume` at the end of the attack and falls linearly | `kinetra_sound_tests`: samples of a constant-level square at chosen times | dev |
| Pitch: a sine at f Hz crosses zero about 2f times a second; a slide ends at `end_hz` | `kinetra_sound_tests`: count zero crossings in windows | dev |
| Mute gives zeros; volume scales linearly; output stays in [-1, 1] with 16 loud voices | `kinetra_sound_tests` | dev |
| A 17th sound replaces the oldest; finished voices free their slot | `kinetra_sound_tests` | dev |
| Same calls give the same samples; chunked mixing equals one piece | `kinetra_sound_tests`: two mixers, compare buffers | dev |
| Invalid input (negative times, NaN volume, frequency above Nyquist) gives no NaN and no crash | `kinetra_sound_tests` | dev |
| The palette's effects are short (under 1.5 s) and not silent | `kinetra_sound_tests` | dev |
| `Runtime::audio().play()` opens SDL's dummy driver and reports `available()`; an unknown driver leaves it silent without throwing; a runtime that plays nothing opens no audio | `kinetra_engine_runtime_tests` with `SDL_AUDIODRIVER` set per case | graphics |
| The palette sounds right | No speaker in the worker's container: checked by its envelope and pitch numbers here, heard by the user in Lab's follow-up | manual |

## What and why

Closes #223

The engine side of sound: procedural effects, a mixer and the runtime's audio device. Lab maps its events to effects in a follow-up issue.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_tour|ui_widgets):'`: 209 passed, the 9 new `kinetra_sound` cases among them.
- `cmake --build --preset graphics` and `SDL_VIDEODRIVER=offscreen ctest --preset graphics -R '^kinetra_engine_graphics:'`: 46 passed, the new audio case (dummy driver, unknown driver, sound off) among them.
- clang-format 23 `--dry-run --Werror` on every changed `*.h` and `*.cpp`; `clang++ -std=c++20 -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` on `audio.cpp`, `runtime.cpp` and the three test files.
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests` (217 OK; the impact table's runtime row names `kinetra_sound_tests`).
- Not run: hearing the palette. The container has no speaker; the effects are checked by their envelope, pitch and loudness numbers, and are heard first in Lab's follow-up.

## Review notes

- Where to look: `SoundMixer::play()` and `next_sample()` in `include/kinetra/runtime/sound.h` (sanitizing, the slide as one factor per sample, voice stealing), and the lock and teardown order in `src/runtime/audio.cpp` with `Runtime::Impl` (the audio device closes before the window's `SDL_Quit()`).
- Public API: `Runtime::audio()`, `Audio`, `SoundMixer`, `SoundEffect`, `Tone`, `Waveform`, `SoundSettings`, `sounds::` and `sound_row()`. No SDL type in a header.
- Follow-ups (issues to be filed by the orchestrator): Lab maps its events to effects and keeps a `SoundSettings` (Dotio's death, SMB-M87/Kinetra-Lab#476, and UI clicks); a volume row in the settings panel; sound in captures and the release video; resuming the AudioContext after the first tap or key in the browser build (#218).

**For the next worker:** the graphics suite runs here with `SDL_VIDEODRIVER=offscreen` and `cmake --preset graphics`; the audio case sets `SDL_AUDIODRIVER` with `SDL_setenv` (also on Windows) before the Runtime is made, because SDL reads it when the audio subsystem starts. Lab's use: keep one `SoundSettings` next to `Accessibility`, add `sound_row()` to the settings rows, call `audio().apply()` after the overlay changes it, and `audio().play(sounds::...)` from the session's render or event handling, never from the simulation.

Sessions: [worker](https://claude.ai/code/session_01PNJvEofztkbXYQ3q2fH8eu) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 67.8k tokens written (≈ 104 pages) · 17.2M read · $6.52 at 2026-12 prices, 13:28 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEofztkbXYQ3q2fH8eu","role":"worker","written":67798,"read":17228110,"usd":6.52,"at":"2026-12-11T13:28:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
