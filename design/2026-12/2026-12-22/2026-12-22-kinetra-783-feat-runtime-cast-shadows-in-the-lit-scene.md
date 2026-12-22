# feat(runtime): cast shadows in the lit scene

*Pull request [SMB-M87/Kinetra#783](https://github.com/SMB-M87/Kinetra/pull/783), merged 2026-12-22 from `ext/691-cast-shadows`.*

## Problem

In a world seen from inside, nothing says how high a board is above the ground: that is what its shadow is for. The lit scene of SMB-M87/Kinetra#777 has one sun and no shadows.

Step K7 of the plan in SMB-M87/Kinetra-Lab#1295; its first user is the Skatepark lab.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The interface | One new member with defaults: `LitScene::shadows`, a `Shadows{fixed_pixels = 2048, moving_pixels = 1024}`. 0 leaves that kind of shadow out | A caller that sets nothing keeps compiling and gets shadows. A phone sets a smaller map; with both at 0 the pieces are drawn by the program without shadows, so nothing is paid |
| Two maps | One for what stands still, kept with the park's mesh and drawn again only when its pieces, the sun or its size change; one for what moves, drawn every frame. A place is in the sun when neither map blocks it | The plan's budget: 8 MB and 2 MB (16 bits), and the park is drawn once per frame |
| What the park's map covers | All fixed pieces, except those wider than `haze.full` | The ground must reach beyond the haze; fitting it in the map would leave metres per pixel. It still receives shadows, and its own hills cast theirs within the covered part. Depth is held at the ends of the map per pixel, so a hill nearer to the sun than the park still blocks it |
| What the moving map covers | The spheres around the moving pieces, except those beyond the haze; its width steps by powers of two and its middle by whole pixels | One rider gets millimetres per pixel, eight spread over a park about 6 cm, too coarse for a board on the ground: SMB-M87/Kinetra#788. The steps keep the edge of a shadow from crawling while a rider moves |
| No stripes | The place that asks for light is moved along its normal by the width of the soft edge, more on a slope, and a little toward the sun; no depth offset in the map | The width follows from the size of a pixel, so it holds for every map and slope. Without it, 24 of the 36 slopes in the test show stripes |
| Soft edge | Four filtered samples per map | About three map pixels wide |
| See-through pieces | Receive shadows and cast none | A map knows only blocked or not |
| A driver that refuses | One warning, `runtime.scene`, and the scene is drawn without shadows from then on | As smooth edges do |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A block's shadow falls where the sun says | Four suns, fixed and moving: dark up to the computed end, light beyond and beside it; a board at four heights; a board turning on the spot | Full, both dialects; one block in the browser |
| No stripes on a slope | Six slopes, three suns, fixed and moving: the picture equals the one without shadows, to 2 of 255 | Full, both dialects |
| The fixed map is not redrawn while nothing changes | Counted draws while the eye and a board move, then after a change of sun, piece and size | Full |
| A driver without it | No texture, and a framebuffer it does not support: equals the picture without shadows, one warning | Full, both dialects |
| Nothing else changes | A lit scene in a part of the window leaves every pixel outside it and the 2D interface as they were; the existing drawing suites | Full, both dialects |
| Shadows hold in what the author did not think of | The tester's 12 cases: two suns in one frame, a sun overhead, far from the middle, single sheets, a hill in the ground, no crawling | Full, both dialects |
| Cost | No question to OpenGL and no new map in a settled frame; a replaced park reuses the map | Full |

## What and why

Closes #691

Part of SMB-M87/Kinetra-Lab#262

Adds cast shadows to `Runtime::draw(const LitScene &, const EyeCamera &)`, in the new `detail/shadow_map.h`, and `Shadows` to `kinetra/runtime/lit_scene.h`. What a reader must learn: shadows are on by default; give the ground as a piece of its own, wider than `haze.full`, or the park's map gets coarse; a sun that moves every frame redraws the park's map every frame; scenes drawn in one frame use the same `Shadows`, or their maps are made again every frame; `Shadows` is the setting for a phone.

## Release video

- **Title card:** Shadows
- **Plain narration:** Now you see how high the board is: its shadow leaves it when it takes off.
- **Programmer narration:** Two shadow maps from one sun. The park's is drawn once and kept; the riders' small one follows them every frame.

## Verification

Risk level: Full (impact table: `include/kinetra/runtime/**`, `src/runtime/**`)

- `ctest --preset graphics -L graphics`: 318 of 318; `ctest --preset gles3`: 318 of 318 (software driver).
- `ctest --preset dev-fast` with the runtime row's regex: 614 of 614.
- The external consumer with graphics builds and runs.
- `check_docs.py`, `check_copies.py`, `check_comments.py`, the impact table's test, clang-format, and a Clang syntax check of the changed files.
- The browser's smoke scene did not run here; CI's web job passed with it on `d376b8dd`. Nothing is measured on a phone.

## Review notes

- Shared files: `BatchRenderer` now remembers the part of the window it draws in, because drawing a map changes it; `tests/web_smoke.cpp` gets a ground under its lit block.
- One existing test changed: the draw calls of a park with moving pieces went from 2 to 3 per frame, because moving pieces are drawn twice.
- On coarsely divided round shapes the edge between light and shade follows the triangles, as in every shadow map.

### For the next worker

- **K8:** the piece shader exists twice, with and without shadows: `piece_program` joins `piece_fragment_shader` with a `sun_reaching` function. Change `piece_fragment_shader` once and both have it. Texture units 1 and 2 hold the shadow maps; unit 0 is free for the murals. The maps take 10 MB of the 16 MB.
- **WATCH:** with riders 30 m or more apart, a board on the ground loses its shadow (SMB-M87/Kinetra#788); within 15 m it is fine.
- **L4, surroundings:** the park's map covers every fixed piece narrower than `haze.full`, however far away it stands, and a low piece loses its shadow when the map gets coarse. Calculated by the reviewer at 2048 pixels: 37 x 71 m (the reference park) keeps pieces from about 10 cm high, 150 x 150 m from 28 cm, 300 x 300 m from 55 cm. So join far trees and houses to the wide land piece; do not add them as pieces of their own.
- **L4, phone:** on a phone set `scene.shadows.moving_pixels` (512 is 0.5 MB); `fixed_pixels` stays, as the order of retreat says. Set it once: a new size makes a new map.

Sessions: [worker](https://claude.ai/code/session_01X7aQDDx2J8zibteKhyAtAx) · [tester](https://claude.ai/code/session_01X7aQDGYciWXx1gE7sjGMAH) · [reviewer](https://claude.ai/code/session_01X7aQDGZCCh81S5YAji7sQY) · [manager](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 70.2k tokens written (≈ 108 pages) · 12.8M read · $5.56 at 2026-12 prices, 19:21 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDDx2J8zibteKhyAtAx","role":"worker","written":70238,"read":12835813,"usd":5.56,"model":"opus","at":"2026-12-22T19:21:13Z"} -->

https://claude.ai/code/session_01X7aQDDx2J8zibteKhyAtAx

---
_Generated by [Claude Code](https://claude.ai/code)_
