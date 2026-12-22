# feat(runtime): a lit scene with a sky

*Pull request [SMB-M87/Kinetra#777](https://github.com/SMB-M87/Kinetra/pull/777), merged 2026-12-22 from `ext/690-lit-scene`.*

## Problem

A world seen from inside needs what `Solids` cannot give: a board that tilts and rolls freely, a whole park as meshes, light from the sky in its corners, a sky where the horizon is in view, and an edge of the world that nobody sees. `Solids` promises exactly the lab's color on a top face, so lit drawing cannot go in there.

Step K6 of the plan in SMB-M87/Kinetra-Lab#1295; its first user is the first ride in 3D, L3.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The interface | A plain value, `LitScene` (light, fixed pieces, moving pieces), and one call: `runtime.draw(scene, eye)` with K5's `EyeCamera` | Everything is known before anything is drawn, so cast shadows can draw their map first without a change for the caller. There is no scope to nest, and the caller keeps its list from frame to frame. The same `EyeCamera` answers where a point is on the screen |
| Fixed pieces | Joined into one mesh on the graphics card, made again only when a piece changes | A park of 30 parts is 1 draw call, of the plan's 40. The comparison that finds a change also tells a shadow map when to redraw |
| Moving pieces | A `Pose` (place and any rotation) each; pieces with the same `LitMesh` are one draw call | Wheels and riders share their meshes |
| Surface | A struct `Surface` with only a color; `LitMesh` keeps the places in metres but does not send them yet | Materials add a member with a default, so existing calls keep compiling |
| Sky light | `sky * seen + ground * (1 - seen)`, `seen` from K4's `sky_seen` per vertex. The mesh stores which part of the sky its normal could see is open, so the same mesh is right after it turns. `LitPiece::sky` darkens a whole piece, for a rider in a bowl | The ground's light reaches every face, so none is black |
| Haze | Goes to the color of the sky in the same direction, spread evenly over the rows of the picture from `begins` to `full`. It is always full at the camera's farthest sight; `begins` stays where the caller put it, unless the camera's sight ends too near for that: then haze begins earlier, but never before half that sight | Spread over distance instead, the whole change fell on a few pixels at the horizon: 55 of 255 in one row, now at most 12 in the test |
| Colors | Colors are screen colors as everywhere; light is added up in linear space | |
| Opacity | The scene fades as a whole, through the buffer of smooth edges | Fading each piece would show the sky through the park. A driver that refuses that buffer (one warning in the log, as for smooth edges) draws the scene at full strength until the opacity is 0: accepted, because only a fade in progress looks different there |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A face turned away is never black | All six faces of a block, and a face that sees no sky | Full, both dialects; one face in the browser |
| The sky meets the haze without a line | The steepest step between two rows, 8 directions, with and without smooth edges, also when the camera sees less far than the haze; the browser's smoke scene checks a ground of its own | Full, both dialects and the browser |
| No drawing state leaks into the 2D interface | 2D shapes, image, text and scenes of solids after a lit scene equal the same frame without it, byte for byte | Full, both dialects |
| Other labs' pixels do not change | The existing drawing suites, unedited, and CI's `lab` job | Full |
| A board tilts and rolls freely | A moving piece in four poses equals the same piece as a fixed one | Full, both dialects |
| Cost | Counted draw calls and uploads: 30 fixed and 32 moving pieces are 2 calls besides the sky, and nothing fixed is sent again | Full |

## What and why

Closes #690

Part of SMB-M87/Kinetra-Lab#262

Adds `kinetra/runtime/lit_scene.h`: `LitMesh`, `Surface`, `LitPiece`, `Daylight`, `Haze`, `LitScene`, and `Runtime::draw(const LitScene &, const EyeCamera &)`. What a reader must learn: how to fill a `LitScene`; that fixed pieces are cheap while they do not change, and all of them are sent again when one does; that the sky's share per vertex comes from `sky_seen`; that back faces are not drawn, so an open sheet is seen from one side; and that the sun gives no light once it is below the horizon.

## Verification

Risk level: Full (impact table: `include/kinetra/runtime/**`, `src/runtime/**`)

- With `main` at the merge of SMB-M87/Kinetra#776 and later: `ctest --preset graphics -L graphics`: 291 of 291; `ctest --preset gles3`: 291 of 291 (software driver).
- `ctest --preset dev-fast` with the runtime row's regex: 604 of 604.
- The external consumer with graphics builds and runs.
- The browser's smoke scene, run natively with a stand-in for `emscripten.h`: passes, and fails with a line of 154 when the haze is moved out of sight. CI's `web`, `lab`, `linux` and both `windows` jobs were green on 3269c037; the last head has its own run.
- Eight faults put in on purpose (no haze, no sky light, normals not turned, state left on, and so on) each fail at least one new test.
- `clang++ -fsyntax-only` with the shared warnings on the changed runtime sources and the new test, `clang-format`, `check_docs.py`, `check_copies.py`, `check_comments.py`: clean.
- `python3 -m unittest discover -s tools/tests`: 8 cases of `test_check_docs.py` fail in this clone, whose remote is spelled `kinetra`, a known fault of the clone listed in the plan; the rest pass.
- Not measured: the speed on a phone. Step L3 does that.

## Review notes

Shared files changed, each as little as possible: `engine.h` (one entry and two forward declarations), `batch_renderer` (owns the new renderer), `scene_target` (`close` takes an opacity, default 1), `web_smoke.cpp`, `tests/consumer/main.cpp`, `CMakeLists.txt` and the impact table. The merge of `main` conflicted only in the impact table; both sides are kept.

### For the next worker

- **L3:** keep one `LitScene`; fill `fixed` once and only change `moving` and `light` per frame. Changing one fixed piece sends the whole park again, so swap in the meshes with their share of the sky together, not one per frame. `LitMesh` takes open meshes too (grass), where `SolidMesh` refuses them. Make the camera with `EyeCamera{view, runtime.camera.viewport}`; labels go over it afterwards with `eye.screen(point)`. Let the ground reach beyond `haze.full`, or its edge shows.
- **K7:** a see-through piece in `fixed` is drawn with the moving ones and sent again every frame, so `keep_fixed` does not see it. Draw the map in `LitRenderer::prepare`, which runs before the smooth-edges buffer opens. `keep_fixed` finds an unchanged park by itself; redraw its map when that or `toward_sun` changes. The shadow multiplies only the sun's part in the piece shader; the light and camera are in the uniform block `Air`, which both shaders share.
- **K8:** add members to `Surface` and to `Vertex`/`Instance`; compare them in `same`, or a change does not reach the card. The places are in `LitMesh::places()`, empty when the mesh has none.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDVvR3DgYHwAp4Zv2R) · [tester](https://claude.ai/code/session_01X7aQDEBxwUc3yY6FsqrgYz) · [reviewer](https://claude.ai/code/session_01X7aQDFs6S9eskNvPtZrurJ) · [manager](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 77.7k tokens written (≈ 120 pages) · 25.4M read · $8.75 at 2026-12 prices, 17:42 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDVvR3DgYHwAp4Zv2R","role":"worker","written":77712,"read":25396428,"usd":8.75,"model":"opus","at":"2026-12-22T17:42:59Z"} -->

https://claude.ai/code/session_01X7aQDDVvR3DgYHwAp4Zv2R

---
_Generated by [Claude Code](https://claude.ai/code)_
