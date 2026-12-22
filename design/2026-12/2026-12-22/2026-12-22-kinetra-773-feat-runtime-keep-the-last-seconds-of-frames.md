# feat(runtime): keep the last seconds of frames

*Pull request [SMB-M87/Kinetra#773](https://github.com/SMB-M87/Kinetra/pull/773), merged 2026-12-22 from `feat/772-frame-history`.*

## Problem

The GIF button (SMB-M87/Kinetra-Lab#498) needs the last seconds of what was on screen at the moment someone presses it. The runtime can read a whole frame with `FrameReader`, but that waits for the graphics card and gives the full window size, so doing it all the time would slow the game.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the picture is shrunk | On the graphics card, by a box average of whole blocks | Only the small picture is read back. At the right and bottom edge, columns and rows that do not fill a whole block are left out, always fewer than one block (2 and 2 of a 1919x1079 window) |
| When it is read | Into one of three pixel buffers, collected on a later frame once its fence has passed | The game never waits for the graphics card. When all three are still busy, the frame is skipped and the picture before it fills its place |
| Time | Slots of `1 / frames_per_second` on the time the frames took. Every frame is copied on the graphics card when it is drawn, and gets its slot once it is presented | The film runs at the game's pace on any display. How long a picture stood is known only at the next present, so a slow stretch repeats the last kept picture before it, for at most one second |
| Memory | The smallest shrink factor that keeps the longest side and the byte budget (640 pixels and 100 MB by default) | The budget holds for the kept pictures at any window size. One full-size copy on the graphics card comes on top, about 33 MB at 3840x2160 |
| Another window size | The history starts again | A GIF has one size |
| A note over the frame | `Runtime::draw_over()` draws after the frame is kept and before `FrameReader` reads it | A note about a saved GIF is on the screen and in a screenshot, and never in the next GIF. The function is for one frame, so it cannot outlive the session that gave it |
| A driver that refuses the buffers or the shader | One warning in the log, and the history stays empty. The copy is tried once at the setup too | The game goes on without it, and no OpenGL error is left for the next image |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The last seconds in order, also before they are full, after a slow stretch and with frames that arrive late or never | `kinetra_frame_history` | dev |
| Shrink factor and byte budget at any window size | `kinetra_frame_history` | dev |
| A kept frame is the drawn frame (compared with `FrameReader`), its top row first; the drawn frame is the same with the history on and off | `kinetra_engine_graphics` | graphics, gles3 |
| What `draw_over` draws is on the screen and not in the history | `kinetra_engine_graphics` | graphics, gles3 |
| Another window size starts the history again | `kinetra_engine_graphics` | graphics, gles3 |
| A frame is kept in a browser, with the right color | `web_smoke` | web |

## What and why

`Runtime::history()` keeps the last seconds of finished frames, shrunk, and gives them back as small pictures; it is off until an application calls `keep()`. `Runtime::draw_over()` draws on top of a frame after it was kept. Nothing uses either yet: no button, no key, nothing a player sees. It is step 1 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1388) for SMB-M87/Kinetra-Lab#498.

Closes #772

## Verification

Risk level: Full (public headers and `src/runtime/**` in the verify skill's table; the runtime rows of the impact table)

| Check | Result |
| --- | --- |
| `ctest --preset dev-fast` | passed, 2406 tests, before the fixes from the test and the review; `kinetra_frame_history` passed again after them |
| `ctest --preset graphics -R '^kinetra_(engine\|scene)_graphics:\|frame_history'`, software drawing | passed, 274 tests |
| `ctest --preset gles3 -R '^kinetra_engine_graphics:'`, software drawing | passed, 153 tests |
| `tools/web_smoke.mjs` in Chromium, software drawing | passed; a frame was kept after 4 frames |
| External consumer with graphics | passed |
| clang-format, Clang syntax check, `check_docs.py`, `check_copies.py`, `check_comments.py` | passed |
| `python3 -B -m unittest discover -s tools/tests` | 8 of 799 fail here, the same 8 as on `main`: they compare the repository's name with the clone's folder, which is `kinetra` in lower case here. The impact table's tests pass |

Time in `end()` for a 1280x800 window, 300 frames each, the frame limit out of the way:

| | Off | History on | `FrameReader` every fifth frame, shrunk on the processor |
| --- | --- | --- | --- |
| Desktop OpenGL, mean / 95% / worst | 2.5 / 3.2 / 12 ms | 6.9 / 9.0 / 49 ms | 5.2 / 17.4 / 22 ms |
| Chromium, mean / 95% / worst | 0.2 / 0.3 / 1.9 ms | 0.9 / 3.2 / 11 ms | 3.4 / 17.8 / 20 ms |

On the desktop the 4 ms more come from copying every frame, which here the processor does. Before the fix of the tester's first finding only the kept frames were copied, and the mean was 2.8 ms, no more than with the history off.

Both ran on software drawing, so they compare the three ways and say nothing about a real graphics card or a phone. **Not measured:** those two, and Safari and Firefox.

## Review notes

- Look first at `src/runtime/frame_history.cpp` (the state it leaves behind for the renderer) and at the order in `Runtime::end()`.
- A browser cannot map a buffer for reading, so the web build uses `glGetBufferSubData` there.
- A function given to `draw_over` is drawn over one frame: the caller gives it again for the next one. The next `poll()` drops it when a frame never ended.
- `keep()` holds until `keep(std::nullopt)`, also after a session. Whoever turned it on turns it off; in Lab that is `WithGif`, around the launcher and every lab, so it stays on while the program runs.

### For the next worker

- If a phone shows that copying every frame costs too much, copy only when the next slot is near: a wrong guess then misses one picture after a hitch.
- The kept frames are `shared_ptr`s to unchanging pictures: take `frames()` once and write the GIF from it over several frames while the history goes on.
- The offscreen SDL surface never grows, so a graphics test of another window size has to make the window smaller.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmHjt3kVevzXGyeBkw) · [tester](https://claude.ai/code/session_01PNJvEnBxA79VtETHT53hHf) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ)

Effort: 155.5k tokens written (≈ 239 pages) · 34.0M read · $14.49 at 2026-12 prices, 17:08 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmHjt3kVevzXGyeBkw","role":"worker","written":155479,"read":34002190,"usd":14.49,"model":"opus","at":"2026-12-22T17:08:27Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
