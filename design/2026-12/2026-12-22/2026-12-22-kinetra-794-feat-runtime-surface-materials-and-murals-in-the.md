# feat(runtime): surface materials and murals in the lit scene

*Pull request [SMB-M87/Kinetra#794](https://github.com/SMB-M87/Kinetra/pull/794), merged 2026-12-22 from `ext/692-surface-materials`.*

## Problem

A lit scene draws each piece in one plain color. The Skatepark lab (SMB-M87/Kinetra-Lab#262) needs surfaces that look like concrete, asphalt, metal, wood, grass and sand, and murals, without image files.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a pattern comes from | Noise in space, from the place in the world for a fixed piece and in the piece itself for a moving one | Parts that meet share one pattern, so there is no seam to hide, and a board carries its pattern along |
| Direction of wood and metal | The grain runs along the piece's own x | A turned rail or plank has its grain turned too |
| What the color means | The color stays the mean of the surface; the pattern goes lighter and darker around it. `made_of(material)` gives a material with its own color | A lab can paint concrete, and far away a surface keeps its color |
| Far away | Each layer of a pattern fades to its mean before it gets smaller than a pixel | No flicker, and no work for a layer that cannot be seen |
| Place of a mural | Projected on the piece: a center and the sides `across` and `up`, in the piece's own space, on the faces that look its way, within `depth` | `LitMesh::places()` starts again on each flat face and slants on a narrowing deck, so a mural by place would show on several faces |
| Image of the murals | One `RgbaImage` per scene; each mural takes a part of it | One texture for all murals, so the draw calls stay as they were |
| Phone | `LitScene::fine_grain = false` leaves out the smallest layers | The order of retreat of the plan; large patches, joints and murals stay |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| No seam where two parts meet | The same floor in one piece and in three, for each material; a turned slab of concrete | graphics |
| No flicker far away | Four pictures from an eye that glides 6 cm differ by at most 4 of 255 | graphics |
| The materials can be told apart | `find_clash` under all four color visions, on the colors and on the pictures: near, far, in sun and in shade | graphics |
| Murals | Colors and direction, one face only, fixed and moving, no bleeding between parts of the image, sent once | graphics |
| Browser | A mural on wood in the web smoke | CI's `web` job |

## What and why

Closes #692

Part of SMB-M87/Kinetra-Lab#262, step K8 of the plan in SMB-M87/Kinetra-Lab#1295. A stack on #783: its branch is the base until it merges.

What a reader must learn: `Surface` now has a `material` and an optional `mural`; `LitScene` has `murals` (the image) and `fine_grain`. How a pattern, its fading and a mural's projection work is in `surface_shader.cpp`.

[Pictures of the test scene](https://claude.ai/artifact/1yEQnGFsNLTWjKYySAxKfu) (a private page of the user): all six materials and a mural, near, far, in sun, in shadow and without fine grain.

## Release video

- **Title card:** Concrete, asphalt, metal, wood, grass and sand
- **Plain narration:** Every surface in the park is made by the program itself. There is not one photo in it.
- **Programmer narration:** Each pattern is noise in space, so parts join without a seam, and each layer fades before it is smaller than a pixel.

Film it in the Skatepark lab once its look (L4) is in.

## Verification

Risk level: Full (`src/runtime/**` and `include/kinetra/**` in the impact table)

- `ctest --preset graphics -L graphics`: 348 of 348 passed, the tester's 12 tests included; `ctest --preset gles3`: 348 of 348.
- `ctest --preset dev-fast` with the runtime row's expression: 614 of 614 passed.
- clang-format, a Clang syntax check of the changed runtime sources and the new tests, `check_docs.py`, `check_copies.py` and `check_comments.py`: clean.
- `python3 -B -m unittest discover -s tools/tests`: 8 of 799 fail in this container, and the same number on the base. The messages differ only in the repository's name, which this clone's address spells `kinetra`.
- `web_smoke.cpp` was not built with Emscripten here; its session ran natively at 320 × 240. CI's `web` job is its first real run.
- **A scene without materials:** 16 pictures of 320 × 240 against the base are the same but for one channel of one pixel, by 1 of 255. The data sent to the card has the same values, and the old shaders with the new vertex layout give the same difference, so it is the software driver's rounding. Compared again after the review's fixes: the same.
- **Cost, before the review's fixes, software driver, 1280 × 720, a floor that fills the view:** 16.9 ms plain, 19.4 to 24.6 ms with a material, 19.0 to 20.4 ms without fine grain. This says nothing about a phone, which is **not measured**.

## Review notes

- Shared files changed: `renderer.h` (one friend line and its declaration, so that the pixels of an `RgbaImage` can be read), `CMakeLists.txt`, `impact.md` and `web_smoke.cpp`. Nothing of the shadows changed.
- A fixed vertex grows from 44 to 96 bytes: 50,000 vertices take 4.8 MB.
- The widths of a pattern and of a mural in pixels come from values that are not `centroid`: at a partly covered pixel the derivatives of a `centroid` value are wrong, which let a neighbour's color in at a silhouette's corner.
- Where two pieces of wood or metal with another turn meet, the direction of the grain changes, as it does in a real joint.

### For the next worker

- **L4, materials:** `made_of(Material::concrete)` is a surface; set `color` after it to paint it. Wood and metal have their grain along the piece's own x, so give a rail or plank as a mesh along x with a pose, not as a mesh already placed in the world. Concrete has joints every 3 m in x and y, at 1.5 m from the origin.
- **L4, murals:** draw one image at the start, put it in `scene.murals`, and set `surface.mural`. `cross(across, up)` points to the one who looks at it; for the deck's underside that is down. `depth` keeps it off a face further on that looks the same way. An image of 1024 × 1024 takes 5.3 MB with its smaller copies; with the 10 MB of shadow maps that stays within 16 MB. Keep the same `shared_ptr`, because a new one is sent again.
- **L4, a picture over two panels:** give both panels the whole picture as their mural, each with its own `center`. With a mural exactly as wide as its panel, the soft edge lets the panel's color through at the join. A part of the image may start at any texel.
- **L4, phone:** `scene.fine_grain = false`. It is one value per frame, so it can change at any time.
- **L4, metal** mirrors the sky and the sun, not the park. In shadow it mirrors the sky without the sun and its glow.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGc9Jm2kULWU7CYzrW) · [tester](https://claude.ai/code/session_01X7aQDDjeAwL2QebyGddzod) · [reviewer](https://claude.ai/code/session_01X7aQDDvTnTbRu2mwnkTie4) · [manager](https://claude.ai/code/session_01X7aQDCEQjxaojR9CgJ1fH9)

Effort: 109.3k tokens written (≈ 168 pages) · 23.0M read · $9.51 at 2026-12 prices, 20:10 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGc9Jm2kULWU7CYzrW","role":"worker","written":109288,"read":23025763,"usd":9.51,"model":"opus","at":"2026-12-22T20:10:29Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
