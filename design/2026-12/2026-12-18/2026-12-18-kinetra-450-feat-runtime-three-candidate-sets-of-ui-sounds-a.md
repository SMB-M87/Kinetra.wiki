# feat(runtime): three candidate sets of UI sounds and a WAV renderer

*Pull request [SMB-M87/Kinetra#450](https://github.com/SMB-M87/Kinetra/pull/450), merged 2026-12-18 from `feat/421-ui-sound-sets`.*

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| First round rejected | The user heard the first wood, glass and felt sets (plain sines and triangles with linear releases) and rejected them on 2026-12-18; they chose to extend the mixer first, then rebuild the sets inspired by established UI sound design ([#421 comment](https://github.com/SMB-M87/Kinetra/issues/421#issuecomment-7839832311)) | The mixer could not make a struck sound: no exponential decay, no filter, and too few tones for a transient plus a body |
| Mixer features | `Tone::decay` (`Decay::linear` or `exponential`, -60 dB at the release's end, offset to end at exact silence), `Tone::filter` (`Filter::none`, `lowpass`, `bandpass`, `highpass`) with `cutoff_hz` and `resonance`, and `max_tones` from 4 to 8 | The standard recipes for UI clicks: a bandpassed noise transient, partials that ring out exponentially. The issue allows mixer features when a set cannot be made without them |
| The filter | A topology-preserving state-variable filter (Zavalishin), coefficients fixed in `play()` | Stable at any cutoff below Nyquist, three outputs from one structure, no allocation and no transcendental call in the sample loop |
| Defaults | The new members default to a linear release and no filter | Every existing effect, the palette and Lab's, sounds as before, sample for sample (the existing tests are unchanged) |
| The three characters | `wood` (a woodblock or marimba knock: partials at the free bar's 1 : 2.76, heavily damped), `glass` (a tapped glass: a wine glass's 1 : 2.32 : 4.25, ringing longer), `felt` (the muted tap of a touch screen: a low sine thump with a fast pitch drop) | Modal ratios from Perry Cook's modal synthesis notes and Csound's modal frequency table; the user judged the second round good enough to choose from |
| Where the sets live | `sounds::ui_sets::{wood,glass,felt}::{click,hover,start,error}()` in `sound.h`, with the helpers `ui_sets::partial()` and `ui_sets::transient()` | Beside the palette as the issue asks; one namespace per set, so the chosen set's names carry over and the other two go in one cut |
| Rendering to WAV | A `wav_bytes()` helper and a test case in `sound_tests.cpp` that writes the WAVs into `KINETRA_SOUND_WAV_DIR` when set, and does nothing otherwise | Headless and deterministic through `SoundMixer`, with no new tool target or public API for a one-off listening page |

## What and why

Closes #421
Part of SMB-M87/Kinetra-Lab#946

Step 2 of SMB-M87/Kinetra-Lab#946: three candidate sets of UI sounds (click, hover, start, error) that the user compares by ear, so one becomes the default and UI sounds go back on. The sets are `SoundEffect` constants with `///` contracts, wired to no event; `SoundSettings::ui` stays `false`. For that, `SoundMixer` gains an exponential release, resonant filters and eight tones per effect. Listening page (the three sets side by side, today's click as reference), rendered by the new test helper: https://claude.ai/artifact/H2PGGpHTx597auePtxfmcM

## Verification

Code, Targeted (runtime row of the impact table):

- (on `ce88f7c`) `cmake --build --preset dev --target kinetra_launcher_tests kinetra_settings_view_tests kinetra_presentation_tests kinetra_sound_tests kinetra_ui_widgets_tests kinetra_ui_explain_tests kinetra_ui_touch_controls_tests`, then `ctest --preset dev-fast -R '^kinetra_(launcher|presentation|settings_view|sound|ui_explain|ui_touch_controls|ui_widgets):'`: 319 of 319 passed.
- `clang-format --dry-run --Werror` and a Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror -fsyntax-only` check of `sound.h` and `sound_tests.cpp`: clean.
- `check_docs.py`, `check_copies.py --base origin/main`, `unittest discover -s tools/tests`: OK.

## Review notes

The new tests: an exponential release falls to -20 dB and -40 dB at a third and two thirds and ends silent; each filter kind passes what it keeps at unit gain and cuts the rest; invalid cutoffs and resonances stay finite; all eight tones sound. For the sets, each effect stays within the tone limits and differs from `sounds::click()`, ends within half a second, is audible and peaks at 0.5 at most; a hover is quieter and shorter than its click; every effect renders the same samples and WAV bytes twice; the WAV header and sample encoding.

### For the next worker

- The second pull request (after the user's choice) removes the two other sets, moves the chosen one out of `ui_sets`, plays it where `SoundSettings::ui` is checked and sets `ui` back to `true`, with Lab's half.
- `max_tones` went from 4 to 8: a Lab effect that sized an array by it still compiles, but check Lab's build when the pointer moves.
- WAVs: `KINETRA_SOUND_WAV_DIR=<dir> build-dev/kinetra_sound_tests -tc='*WAV files*'`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmziU7CtfH2BQrHonq) · [tester](https://claude.ai/code/session_01PNJvEkmesyMM6EXUSthm9v) · [orchestrator](https://claude.ai/code/session_01PNJvEkrtQD1so5tizTV2js)

Effort: 60.9k tokens written (≈ 94 pages) · 20.7M read · $6.59 at 2026-12 prices, 12:29 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmziU7CtfH2BQrHonq","role":"worker","written":60901,"read":20705839,"usd":6.59217282,"at":"2026-12-18T12:29:40Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
