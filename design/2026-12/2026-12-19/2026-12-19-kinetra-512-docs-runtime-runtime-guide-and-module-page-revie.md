# docs(runtime): runtime guide and module page reviewed and redrawn (#440 step 8)

*Pull request [SMB-M87/Kinetra#512](https://github.com/SMB-M87/Kinetra/pull/512), merged 2026-12-19 from `docs/440-8-runtime`.*

## What and why

Part of #440, step 8 of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the runtime's window, input, sound and timing. `Engine-runtime` is now the one home of the runtime's contracts. `Engine-runtime-module` is the module's overview (decision 2): purpose, concepts, three structure diagrams, the headers by area, the invariants, *Changing this module*, *Tests* and *Open points*. Its *How it works* is now a short list of links into the guides. The 32 raw comment files of the step (1,125 comments) and their 26 blocks in `raw/names.md` are gone, as are the step's two `.docs-baseline` lines.

## Decisions

- **What moved between the pages.** From the module page's *How it works* to `Engine-runtime`: *Inside Runtime* (now *Inside the Runtime*), *Sound* (device, buffer, callback), *Rendering*, *The OpenGL ES 3.0 path* and *The web build* (now *OpenGL ES and the web build*). The *Hosts* paragraph moved to *Sessions and timing*. The *Settings overlay* paragraph (layout before click, `navigate()`) moved to `Engine-launcher-overlays#settings-overlay` as **Layout and picking**, since that page is its home. Links that pointed at `Engine-runtime-module#how-it-works` now point at the exact section: `Engine-architecture` (2), `Tools` (1) and `Work-development` (1). The heading stays, so `moved/Runtime` and any Lab link still resolve.
- **Tables.** The *Input and drawing* table (12 rows) became prose sections: *Drawing* (with *Text*, *Images*, *A frame inside a frame*), *Read-back* and *Input*. The module page's file table (14 rows) and header table (27 rows) became bullet lists by area. Table rows: `Engine-runtime` 44 of 285 lines (15 %), `Engine-runtime-module` 9 of 167 (5 %), both under a quarter (decision 6). No paragraph on either page is over 1,000 characters.
- **The UI kit stays as overview.** Its entries in the module page are bullets now, with the text unchanged and long entries split at a sentence. Step 10 owns them.
- **Raw files, what went where.** Every throw condition, range, edge case, unit, owner and why in these files is now on a page, except what only restates the code (getters, private fields, `namespace` lines):
  - `inc/runtime/audio.h`, `src/runtime/audio.cpp`: *Sound*, under **The device** (play latency, gain, `available()`/`error()`, no retry, thread, 48 kHz/512 and why).
  - `inc/runtime/sound.h`: *Sound*, under **Effects**, **Settings** and **Mixing** (every clamp and default, decay −60 dB, the SVF and why, the xorshift seed and why, voice rules, muting, determinism, no allocation).
  - `inc/runtime/renderer.h`, `src/runtime/renderer.cpp`: *Drawing*, *Text* and *Images* (every throw, units, the opacity rules, segments and why, the faded band, premultiply and why, overflow-free check).
  - `inc/runtime/detail/batch_renderer.h`, `src/runtime/batch_renderer.cpp`: *Inside the Runtime* (clip space, atlas UVs, inset in drawable pixels from the bottom left), *Text* (edge 128/255, outline conversion, kept failure, flush before an image) and *Images* (pending error, upload reuse).
  - `inc/runtime/frame_reader.h`, `inc/runtime/detail/frame_reader.h`, `src/runtime/frame_reader.cpp`: *Read-back* (every throw, layout, alpha and why, why before the swap, the saved read state, `GL_DRAW_BUFFER0` and why, the row flip).
  - `inc/runtime/frame_pacer.h`, `inc/runtime/detail/frame_pacer.h`, `src/runtime/frame_pacer.cpp`, `inc/view/timing.h`: *Frame times* and *Frame pacing* (every throw, when the limiter's series restarts, 1.5 ms and why, where the time is measured); `RateCounter` and `timed_ticks` under *Clocks*.
  - `inc/runtime/frame_time_graph.h`: *Frame times* (sizes, ceiling, colors with 5 % jitter, position and why).
  - `inc/runtime/detail/window.h`, `src/runtime/window.cpp`, `src/runtime/runtime.cpp`: *Lifecycle* (the order of throws, version check and why, icon and why, own log and why), *Inside the Runtime* (member order and why), *Input* (Escape alone and why, text input and why, wheel `preciseY` and why, controllers, focus) and *Touch* (fraction to pixels, touch-made mouse events), plus *A frame inside a frame* (throws, the camera given back).
  - `inc/runtime/detail/frame_loop.h`, `src/runtime/frame_loop.cpp`, `inc/runtime/session.h`, `src/runtime/session.cpp`: *Sessions and timing* and *The web build* (the step's ownership, the count, the swap and why, the destroy-then-cancel order and why, title rules, `close_on_escape`, any request ends `run_session`).
  - `inc/runtime/ui/touch_controls.h`, `src/runtime/ui/touch_controls.cpp`: *On-screen controls* (style numbers, `touch_scale` range, state units and Y axes, company rule and skipped frames, focus loss, a tap presses once, drawing).
  - `inc/view/actions.h`, `inc/view/gestures.h`, `inc/view/input.h`: *Actions*, *Touch* and *Input* (chords, `Key::count` throws, the device rule, `read` as "no frame before", the controller column of `UiAction`, `Finger` fields, `overlapped`, the touch helpers, `without_keys`).
  - `inc/view/long_press.h`: *Long press* (defaults for bad values, the first frame, the end of a press, `released()`/`pressed()`, the share kept below 1, the "once per touch" guarantee).
  - `inc/view/synthetic_input.h`: *Scripted input* (all throws, `Key::count`, new device, copy semantics, a second `next_frame()`).
  - `inc/view/time_control.h`, `inc/view/slowdown.h`: *Time control and slow-down* (every operation, the queue rules and why, `run_to` and why, throws, before-start results, the integral).
  - `inc/view/frame_rate.h`: *Frame pacing*, under **Choosing a frame rate** (range, why the first `apply()` reads, `interval()` and why 60, not copyable and why).
  - Dropped as restating the code: getters and member descriptions of `detail::BatchRenderer`, `detail::FrameReader`, `detail::FramePacer`, `SoundMixer`'s voice state, `TouchControls`' private helpers, and the `namespace` and "not reached" lines.
- **Audit (term b).** A sonnet subagent read the condensed raw (105 kB) and the pages: 178k tokens, 9 items. Four were missing and are now added: the `detail::FramePacer` constructor's throw, the xorshift seed and why, `begin_inset`'s pixels from the bottom left, and glyph UVs. Five were already on the page: the `RateCounter` throws, `rate()` before the first window, `draw_into` restoring on an exception, the destroy-first order on the web, and the title cache.

## Verification

Risk level: Docs (docs-only, wiki branch).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki8` (from `main` at `64a5095`) reports "All links resolve in 57 wiki pages", with no baseline failure left for either page.
- `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- Diagrams checked against the code:
  - *Lifecycle*, construction (7 nodes): `Runtime::Impl` in `src/runtime/runtime.cpp` and `Window::open` in `src/runtime/window.cpp`.
  - *Lifecycle*, one frame (8 nodes): `run_session` in `src/runtime/session.cpp`, `Runtime::poll/begin/end` in `runtime.cpp`, and `run_frames` in `src/runtime/frame_loop.cpp`.
  - *Actions* (7 nodes, gestures and the previous frame added): `read_actions` in `inc/view/actions.h`.
  - *Structure*, split from 15 nodes into three diagrams of 8, 10 and 11 nodes: the `#include` lines of `include/kinetra/runtime/`, `runtime/detail/`, `runtime/ui/` and `include/kinetra/view/`, and of `src/runtime/{runtime,session,launcher}.cpp`.
- **Newcomer check (term c).** A sonnet subagent with the wiki only used 87k tokens and answered all three questions correctly. It named five gaps, and four of them are answered in the last commit: a paragraph on how many ticks a frame runs, where `poll()` and an application's `read_actions()` meet, when read-back and audio open, and that `run_session` leaves a request to its caller. The fifth, "Evo" with no link, now says it is Kinetra-Lab's.

## Review notes

### For the next worker

- Step 9: the module page's settings-overlay paragraph now stands as **Layout and picking** at the end of `Engine-launcher-overlays#settings-overlay`, so fold it into that section as you see fit. `Engine-launcher-overlays` has 11 paragraphs over 1,000 characters and is 51 % table rows, which is its baseline failure to fix.
- Step 10: the UI kit's part of `Engine-runtime-module` (*Public headers by area*, **The UI kit**) is bullets now, with the text unchanged. It is the obvious seed of an `Engine-ui` page. Three of its bullets are continuations of the one before, split only for length.
- The audit read 105 kB of condensed raw at 178k tokens, after the pages were written. More than half its list was already on the page, so check each item before you add it.
- Rename candidates: none. No missing picture.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpngWf81MV2WJqa6GT) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)
Effort: 78.1k tokens written (≈ 120 pages) · 13.1M read · $5.41 at 2026-12 prices, 02:46 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpngWf81MV2WJqa6GT","role":"worker","model":"opus","written":78071,"read":13132338,"usd":5.4100184,"at":"2026-12-19T02:46:27Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
