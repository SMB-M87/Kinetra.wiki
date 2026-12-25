# feat(runtime): the third lit scene train, far shadows that stay and a steadier edge

*Pull request [SMB-M87/Kinetra#948](https://github.com/SMB-M87/Kinetra/pull/948), merged 2026-12-25 from `integration/lit-scene-3`.*

## What and why

The train `integration/lit-scene-3` brings two engine steps into `main`. Each was tested and reviewed in its own pull request, where its decisions and evidence are.

| Step | What it brings a player | Issue |
| --- | --- | --- |
| #936 | With up to 24 groups of riders, a board far from the eye keeps its shadow while the others ride; before, it came and went from ten groups on. The shadow map of moving pieces now has parts of two sizes | SMB-M87/Kinetra#913 |
| #937 | The front edge of a resting board's shadow stays in place, or steps far less, when the map pixel under it changes size. A place now looks for the sun along the sun's own ray | SMB-M87/Kinetra#911, in part |

Closes #913

Part of #911: its goal of 4 mm a frame is met only with the sun at 45° and few riders close together. The rest is SMB-M87/Kinetra#946.

**Known limits:**

- **The front edge** (largest step in one frame, before and now):

  | Scene | Sun at 45° | Default sun, 34.8° |
  | --- | --- | --- |
  | Two riders, seven others far away | 9.6, 3.5 mm | 14.2, 8.8 mm |
  | Nine boards on 20x20 m | 28.5, 10.2 mm | 29.0, 12.8 mm |
  | 40 boards on 20x20 m | 66.4, 23.8 mm | 75.3, 48.6 mm |

- **Above 24 groups** a far shadow still comes and goes, three to four times a second at 60 frames per second with 64 pieces on 40x40 m. Accepted, because the Skatepark has eight riders (SMB-M87/Kinetra#938).

**To judge by eye in the Skatepark, with its default sun:** more light gets through at the foot of thin walls and rails, accepted in return for the steadier edge. Still walls thinner than two map pixels let up to 19 mm more through than before (pixels of 35 mm, the size a park of 37 x 71 m has by default). Moving walls two pixels thick let up to 7.3 mm through, where it was nothing (pixels of 10 mm); they are tight from a little over three pixels. Nobody has looked at this in the Skatepark yet.

Not measured on a phone or a real graphics card.

**Changed against `main`** at 486b1b24:

| Part | Files |
| --- | --- |
| The lit renderer and its shadow maps | `src/runtime/lit_renderer.cpp`, `src/runtime/shadow_map.cpp`, `include/kinetra/runtime/detail/shadow_map.h` |
| Their tests | `tests/cast_shadows_tests.cpp` |
| Outside these parts | None |

## Release video

- **Title card:** A shadow that stays put
- **Plain narration:** Riders meet and part, and the shadow of the board at rest keeps its place and its edge.
- **Programmer narration:** The shadow map gives far groups a small part of their own instead of joining them, and each place looks for the sun along the sun's own ray. Film a board at rest from close by, sun at 45°, while two riders meet and part behind it; then a far board while twelve others ride.

## Verification

Risk level: Full (Kinetra's impact table, row `runtime`). Run locally on the head, fe88b8f7, which holds `main` at 486b1b24 (Linux, GCC, software OpenGL offscreen):

| Command | Result |
| --- | --- |
| `cmake --build --preset dev --clean-first`, then `ctest --preset dev-fast -j4` | no warnings; 3067 tests, none failed, 7 skipped (`kinetra_mqtt_mosquitto`: mosquitto is not installed there) |
| `cmake --build --preset graphics --target kinetra_scene_drawing_tests kinetra_engine_runtime_tests`, then `SDL_VIDEODRIVER=offscreen ctest --preset graphics -j4 -L graphics` | 459 passed |
| `cmake --build --preset gles3 --target kinetra_scene_drawing_tests`, then `SDL_VIDEODRIVER=offscreen ./build-gles3/kinetra_scene_drawing_tests -sf='*cast_shadows*'` | 100 passed |
| `python3 -B -m unittest discover -s tools/tests` | 812 run, 1 skipped, none failed |
| `python3 -B tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_comments.py --base origin/main` | passed |
| `clang-format --dry-run --Werror` (23.1.5) on the four changed files; Clang `-fsyntax-only` with the warnings of the pitfalls page on the three `.cpp` files | passed |
| Lab d3c0c345 with this engine: `dev` build, `ctest --preset dev-quick -j4` | no warnings; 3473 passed |
| Lab d3c0c345, the Skatepark tests of the `graphics` preset (command in the [handover](https://github.com/SMB-M87/Kinetra/pull/937#issuecomment-8058555385)) | 54 passed, on 4e9a00bc: the same files but for `schedule.h`, its tests and `impact.md`, on which no object of Lab's graphics build depends |

- Not run locally on this head: web, Windows, the other OpenGL ES 3 cases and Lab's other graphics tests. CI's full round covers the builds, the tests and Lab; its outcome is in the checks of the head.
- No change in Lab is needed.

## Review notes

The merge with `main` gave no conflicts; no file changed on both sides, and no other commit was written for the train itself. No existing test was loosened, skipped or re-seeded for #937, which its reviewer checked against the base. #936 widened the bound of one test that its tester had written, from 2.01 to 2.04 times, with the reason in its *Decisions*.

- The bounds for two riders in the default-sun test, 6.5 and 7.6 mm, lie 0.1 mm above what software OpenGL gave here. If another driver version turns that test red, look there first.
- Decided by the orchestrator on 25 December, on the user's leave of that day: the default sun and crowds go to SMB-M87/Kinetra#946, the light at thin walls and the limit above 24 groups are accepted.
- For the writer: the wiki page `Engine-ui-camera-views-lit-shadows` still has the 3 by 3 parts above nine groups and the front edge that jumps by up to about 3 cm.

Sessions: [manager](https://claude.ai/code/session_01PNJvEprQVbjMGT2puyVEQu), after [the manager before](https://claude.ai/code/session_01X7aQDDTYnZxifAXwmKnmF7) · #937: [tester](https://claude.ai/code/session_01PNJvEm9bjJtj9Rau1DSU75), [reviewer](https://claude.ai/code/session_01PNJvEpTKBFeEu6FXoGJY1o) · #936: in its own description · [orchestrator](https://claude.ai/code/session_01PNJvEnSzXAjvR9guKdMwUY)

Effort: 68.9k tokens written (≈ 106 pages) · 12.3M read · $6.53 at 2026-12 prices, 17:13 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEprQVbjMGT2puyVEQu","role":"manager","written":68927,"read":12344447,"usd":6.53,"model":"opus","at":"2026-12-25T17:13:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
