# feat(runtime): sounds that last as long as you hold them

*Pull request [SMB-M87/Kinetra#776](https://github.com/SMB-M87/Kinetra/pull/776), merged 2026-12-22 from `ext/693-held-sounds`.*

## Problem

`SoundMixer` only plays effects with a fixed end. An application that wants a sound for as long as something happens, following how fast it happens, has nothing to hold on to.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a held tone sounds | In places of its own (8 at once), beside the 16 of the effects | The plan counted one of the 16 per sound. With places of their own, an effect can never take a held tone, and a new held tone never cuts off an effect, which would click |
| What can change while it plays | Pitch, volume, the filter's cutoff and its resonance (`HeldControls`). The wave, the duty and the kind of filter are fixed at the start (`HeldTone`) | A jump to another wave cannot be made without a click; two held tones can cross over instead |
| No clicks | Every change runs in a straight line to its new value in 20 ms (`held_glide_seconds`), start and stop included. While a tone is silent, a new pitch or filter holds at once | Longer than a frame at 60 per second, so a value set each frame sounds as one movement. A silent tone has nothing to glide from, and would start with a sweep |
| Sound off, or another volume | A held tone fades there in the same 20 ms and is then exactly silent. It stays held and is heard again when sound goes on. Effects still go silent at once, as before | The sound still belongs to something that is happening |
| Who stops it | `Audio::hold` returns a `HeldSound`, which stops the tone when it is destroyed or replaced | A session that ends takes its sounds with it, without a call that can be forgotten |
| A ninth held tone | Refused: `held()` is false and the handle does nothing | Taking another one's place would silence a sound that somebody still holds |
| More tones fading than there are places (16, held ones included) | The fading tone that started first gives up its place, and what it last sounded fades out in 20 ms | Without a click at any rate of replacing, with a fixed amount of work per sample; more places would only move the limit |
| Sound off at the start | `hold` opens no device; `apply` opens it once sound goes on | The device still opens only for a sound that can be heard |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No click at start, change, stop, mute or a new volume | The largest step between two samples stays near that of the sine itself, with and without a filter | `kinetra_sound` |
| Effects do not take a held tone, nor the other way round | 48 effects beside one held tone: its samples are the same as alone | `kinetra_sound` |
| Muted means silent | Exactly 0 while muted, by the switch and by volume 0, then back | `kinetra_sound` |
| Stopping the lab stops it | A session in `SessionHost` that holds a sound: replaced, and back to the menu | `kinetra_engine_graphics` |
| Refused, stale, invalid and outlived handles | Eight held and a ninth, an old id, NaN and infinity, a handle that outlives its `Audio`, no device | Both |
| Existing effects do not change | A hash of 400 varied tones and palette effects, before and after | Once, by hand |

## What and why

Closes #693
Part of SMB-M87/Kinetra-Lab#262

A sound can now last as long as something happens:

```cpp
rolling = runtime.audio().hold({.wave = Waveform::noise, .filter = Filter::bandpass, .controls = {.hz = 9000.0f}});
rolling.change({.hz = 12000.0f, .volume = 0.4f, .cutoff_hz = 900.0f});
rolling.stop();
```

What a reader must learn: the difference between an effect you play and a tone you hold; that the `HeldSound` is the owner, so keep it as a member of the session; what can change while it plays; and what sound off does to it. The sound page's *How it is mixed* and *Limits* change with it.

The oscillator and the filter moved into two small structs inside `SoundMixer`, so effects and held tones share them.

## Verification

- Risk level: Full (the `runtime` row of `tools/verify/impact.md`).
- `cmake --build --preset graphics` without warnings; `ctest --preset graphics`: 2679 of 2679 pass, the tester's tests included.
- `clang++ -fsyntax-only` with the strict warnings on `audio.cpp`, `sound_tests.cpp` and `runtime_tests.cpp`: clean.
- `clang-format` 23.1.5 `--dry-run --Werror`, `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py --base origin/main`: clean.
- `python3 -m unittest discover -s tools/tests`: 799 pass (1 skipped) with the remote's name spelled `Kinetra`; with this clone's lower-case remote, 8 tests of `check_docs.py` fail on that spelling.
- Existing effects: the hash of 400 varied tones and the palette's effects, at 44.1 and 48 kHz, is the same before and after.
- Cost: eight held tones with a filter take 5 ms per second of sound on a cloud machine.
- Not run locally: the `dev` preset (the same suites ran in `graphics`), Windows, web and Lab. CI has them.

## Review notes

- Stays within `sound.h`, `audio.h`, `audio.cpp` and their tests; the only other file is the review checklist, with the one line the review proposed.
- `Audio` now makes its mixer at the start instead of with the device, so a tone can be held before a device is open.
- `SoundMixer::stop()` fades the held tones instead of cutting them; effects still stop at once.

### For the next worker

- Step L6: keep each `HeldSound` as a member of the session. The launcher destroys the session on the way back to the menu, and that stops the sound.
- Nothing stops a held tone while the session exists: on pause, set its volume to 0 yourself, and hold nothing in a preview or a silent run.
- With eight tones held, `sound = audio.hold(tone)` is refused, because the new tone is asked for before the old one stops, and then the old one stops too. Call `sound.stop()` first. The limit counts in the same way when a new session is made while the old one still sounds, as `SessionHost::start` over a running session does; the launcher itself never does that.
- `change` takes all four controls; one you leave out goes back to its default. Keep one `HeldControls` and change its fields.
- In a web build a held tone can go on in a hidden tab: SMB-M87/Kinetra#779, worth doing before the lab is shown on the web.
- For noise, `hz` is how often a new random value comes (up to 21,600), so it sets the brightness; `cutoff_hz` with a `bandpass` gives the surface its color.
- `kinetra_lab::SoundCues` has no way to hold yet, and its `silent` switch must cover held sounds too.
- The clone that `add_repo` names has `kinetra` in lower case in its remote, and eight tests of `check_docs.py` compare that name.

Sessions: [worker](https://claude.ai/code/session_01X7aQDCK2J1awbSQXeRThRe) · [tester](https://claude.ai/code/session_01X7aQDGWRGVwJo2Wtyizp5J) · [reviewer](https://claude.ai/code/session_01X7aQDGekaAHFF1n8RmhEnq) · [orchestrator](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 44.2k tokens written (≈ 68 pages) · 11.9M read · $4.70 at 2026-12 prices, 16:57 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDCK2J1awbSQXeRThRe","role":"worker","written":44174,"read":11917142,"usd":4.7,"model":"opus","at":"2026-12-22T16:57:40Z"} -->

https://claude.ai/code/session_01X7aQDCK2J1awbSQXeRThRe

---
_Generated by [Claude Code](https://claude.ai/code)_
