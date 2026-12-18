# fix(touch): a tap beside a held control, and two thumbs on the web

*Pull request [SMB-M87/Kinetra#481](https://github.com/SMB-M87/Kinetra/pull/481), merged 2026-12-18 from `fix/478-touch-two-thumbs`.*

## Problem

On the user's Android phone (Brave, web build at d720008) touch feels slow, worst with two thumbs. What the code and the measurements show:

1. **A tap beside a held control was lost** (the bug, now fixed). `ui::TouchControls::read()` hid the fingers that hold a control from `read_actions()`, but each free finger kept its `Finger::company`, counted over *all* fingers down. `read_gestures()` reads a tap only with `company == 0`, so while one thumb rested on a stick or button, the other thumb's tap was never a tap. Evo works around it by reading raw fingers; that is the first point of #358.
2. **Thumbs that take turns within one frame lost their tap too**, also without controls: `read_gestures()` read a tap only when the frame held one finger, so one thumb lifting and the other landing in the same frame (16 ms) read as neither.
3. **A drag beside a held control already panned**, and two fingers on neighbouring controls each take their own (the nearest free one within reach). Unchanged, now pinned by tests.
4. **The engine is not slow to read a touch.** On the web build in headless Chromium, the frame that reads a touch runs 1–4 ms after the page's touch handler gets it, also with the CPU four times slower: no frame is lost between the browser and the engine. The browser cancels nothing it should not: no emulated mouse event reaches the page, and `touchstart`/`touchmove` arrive cancelled (no zoom, pull-to-refresh or long-press menu).
5. **A first touch on a hidden control moves nothing** (found by the web check): the controls take a finger only when the frame before's device was touch, so the first thumb on the stick of a session only shows the controls. Not fixed here: #485.

### Latency, measured

On an emulated phone (412×915 CSS pixels, Playwright's touch emulation through CDP), headless Chromium with WebGL on SwiftShader (software rendering, so frame times are upper bounds, not a phone's):

| Page | CPU | Frame (median) | Browser: input to page handler | Page handler to the frame that reads it |
| --- | --- | --- | --- | --- |
| Smoke touch page (`--touch`) | 1× | 16.7 ms | median 46 ms, max 59 ms | median 1.0 ms, max 2.7 ms |
| Smoke touch page | 4× slower | 33.4 ms | median 106 ms, max 135 ms | median 0.2 ms, max 1.2 ms |
| Evo (Lab main, `--variant evo --seed 2026`), thumb on the stick, taps beside it | 1× | 33.3 ms (p90 33.4) | | |
| Evo | 4× slower | 50.0 ms (p90 66.7) | | |
| Dotio, the same | 1× | 16.8 ms (p90 33.4) | | |
| Dotio | 4× slower | 50.0 ms (p90 50.1) | | |

*Takeaway:* the engine reads a touch in the next frame, so what a player feels is the browser's delivery plus one frame. Evo's frame is twice Dotio's here, and at 4× slower both reach 50 ms, which adds up to a felt delay; that is Evo's frame cost on the web (SMB-M87/Kinetra-Lab#841), not the input path. The browser's delivery in headless emulation is no phone's number. The phone test says whether a delay is still felt after the tap fix.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the tap beside a control is fixed | In `TouchControls`: the free fingers it hands to `read_actions()` have company only from other free fingers | The controls are the only place that knows which fingers are taken; `read_gestures()` stays a pure function of one frame |
| How "shared the screen with another free finger" is known exactly | `Input` numbers its touch events (`Input::touch_events`); each `Finger` carries `went_down` and `went_up`, and `overlapped(a, b)` says whether two fingers of a frame were ever down together. `TouchControls` marks free fingers that overlapped, by `went_down`, until they leave | Two overlapping fingers always share a frame, so a mark per frame with exact order misses none; marks by event number survive a reused finger id. Deterministic, no global state |
| What a long press reads (sketch B) | `Actions::press`, a resting finger with an identity, no timer in the engine | The engine has no clock in `read_actions()`; the application owns its time and its threshold (0.4 s is Evo's choice) |
| Turn-taking thumbs without controls | `read_gestures()` reads a tap for any finger that ended still and alone (exact `company`), not only when the frame holds one finger; a drag is the one finger down | The same two-thumb pattern without controls; the frame-level rule was coarser than the data |
| A first touch while the controls are hidden | Unchanged here; #485 | It is a choice of behaviour (invisible controls on a touch laptop) with its own test; this pull request keeps to two fingers |
| `tap_slop` (10 logical px) | Unchanged | Wider than Android's own touch slop (8 dp) |
| Latency on the phone | Measured as above; no cause in the engine's input path. Evo's frame cost is Lab's (SMB-M87/Kinetra-Lab#841) | Measure before fixing |
| #358 | Refs: this does its first point (a tap aware of the touch controls, so labs need not read raw fingers for it). Its second point (a finger-aware `beside_tour()`) remains | One issue, one pull request; the orchestrator trims #358 after the merge |

### For Evo's touch sketches (SMB-M87/Kinetra-Lab#1053)

| Sketch | What the engine gives after this change | Test |
| --- | --- | --- |
| A: pick a tool, then tap the meadow | A tap beside a held stick or tool button is `Actions::point.started` at the tap, in the frame it ends; Evo's raw-finger landing can become `actions.point` | "a tap beside a held stick or button is a tap, in the frame it ends" |
| B: hold a finger about 0.4 s on the meadow (the user's choice) | `Actions::press` (`Gestures::press`): the one finger at rest that would tap if it lifted now, beside held controls too, with its position and `touch` (its `went_down`, the same while the same finger rests). Evo times the press by its own clock while `press->touch` stays the same, places at 0.4 s, and ignores the tap that lifting it reads afterwards. A drag ends the press and pans the camera (`Actions::pan`), as before | "a finger at rest presses, the same touch from frame to frame, until it drags, shares or lifts"; "a finger held still beside a held stick points where it is, and lifting it taps" |
| C: press a tool button and slide onto the meadow, lifting places | A finger that leaves its button keeps it held, pans nothing and taps nothing; another finger still taps meanwhile. Where it lifts is not in `Actions`: the app reads that finger from `Input::fingers` by the id in `TouchControlState::finger`, or the engine gains a "released at" for a button if C is chosen | "a drag that leaves a button keeps it, moves no view and taps nothing, and a free finger still taps" |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Two fingers on neighbouring controls each take their own | `ui_touch_controls_tests` | Targeted |
| A stick or button held, the other finger taps: `point.started` at the tap, in the frame it ends (also a tap within one frame) | `ui_touch_controls_tests` | Targeted |
| A free finger held still beside a held stick; a drag that leaves a button | `ui_touch_controls_tests` | Targeted |
| Two free fingers beside a held stick pinch, neither taps; the mark leaves with the finger (id reused) | `ui_touch_controls_tests` | Targeted |
| Thumbs that take turns within one frame each tap, with and without a held stick; in the other order neither | `ui_touch_controls_tests`, `action_tests` | Targeted |
| A resting finger presses, the same touch while it rests; a drag, a second finger or a lift ends it | `action_tests` | Targeted |
| Event numbers in order; `overlapped()` | `synthetic_input_tests` | Targeted |
| Without controls nothing else changes | `action_tests` as they were, all green | Targeted |
| On the web: two touch points at once, timings, no emulated mouse events, cancelled touch events, and the same at CPU 4× | `tests/web_smoke.cpp` (`--touch`), `tools/web_smoke.mjs`, CI's `web` job | Full |
| The user's phone | After the Lab pointer pull request, see below | Proof |

**The user's phone test** (Lab's site after the pointer pull request): in Evo, hold the move stick with the left thumb and tap the meadow with the right; hold a tool button (1–5) and tap the meadow; tap quickly with alternating thumbs. In Dotio, hold the move stick and the FIRE stick at once and move both. The first touch of a session still only shows the controls (#485).

## What and why

Closes #478
Refs #358

A second thumb now works while the first holds an on-screen control: its tap is a tap, its drag pans, two free fingers pinch. Thumbs that alternate fast no longer lose taps. The web build gets a durable two-finger check with timings, which showed that the engine reads a touch in the next frame and that the browser makes no emulated mouse events or gestures.

## Release video

- **Title card** Two thumbs at once
- **Plain narration** Hold the stick with one thumb and tap with the other: both act, at once.
- **Programmer narration** The on-screen controls take their fingers out of the gesture reading, and touch events are numbered, so a tap beside a held stick, and thumbs that take turns within one frame, read as taps.
- What to film: Evo, seed 2026, on a phone-sized window with touch: the left thumb on the move stick, the right thumb tapping the meadow and a tool button.

## Verification

Risk level: Full (the runtime row of `tools/verify/impact.md`: `include/kinetra/runtime/**`, `tests/web_smoke.cpp`).

- `cmake --build --preset dev` (all targets, no warnings) and `ctest --preset dev-fast -j8`: 100% of 1559 tests passed on b5a1257; CI green on 177f78e (with the tester's tests of 945ad3e).
- `ctest --preset dev-fast -R '^kinetra_(ui_touch_controls|actions|synthetic_input):'`: 57 passed. With `alone_among_free()` disabled, 5 of the new `ui_touch_controls` tests fail.
- `clang-format --dry-run --Werror` (23.1.5) on every changed `.h`/`.cpp`; Clang `-fsyntax-only -Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` on the three changed test files.
- Web: emsdk 7.0.3 with SDL 2.32.10 as a local port (`EMCC_LOCAL_PORTS`, the port's zip download is blocked here), `cmake --preset web`, `cmake --build --preset web --target kinetra_web_smoke` (warnings as errors), then `node tools/web_smoke.mjs build-web` with the pre-installed Playwright: 16 PASS, 0 FAIL. With `alone_among_free()` disabled the touch check fails ("no tap beside the held stick").
- `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`, `python3 -B -m unittest discover -s tools/tests`: green.
- Lab's frame times: Lab main built with `cmake --preset web` and `--target kinetra`, measured with a Playwright script of the same emulation (not committed).
- Docs: the wiki side is #483 (against `wiki`), to merge after this one.

## Review notes

### For the next worker

- Chromium's CDP `Input.dispatchTouchEvent`: a `touchEnd` lifts exactly the points it lists; a `touchMove` that leaves a point out lifts nothing. The emulated input reaches the page 45–50 ms after its `timeStamp` in headless mode, so time from the handler, not from the event.
- CTest splits a doctest name at `;`: no semicolons in test names.
- The emsdk port download of SDL is blocked in this container; `git clone --depth 1 --branch release-2.32.10 https://github.com/libsdl-org/SDL.git` and `EMCC_LOCAL_PORTS=sdl2=<dir>` build the web page.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmpucSBR9Famrk8qPL) · [tester](https://claude.ai/code/session_01PNJvEm31bsyTLxSFN6Z3vs) · [reviewer](https://claude.ai/code/session_01PNJvEnz35VpYuexhH4dNP6) · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 103.4k tokens written (≈ 159 pages) · 36.9M read · $11.24 at 2026-12 prices, 21:21 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmpucSBR9Famrk8qPL","role":"worker","written":103423,"read":36851967,"usd":11.2369,"model":"opus","at":"2026-12-18T21:21:10Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
