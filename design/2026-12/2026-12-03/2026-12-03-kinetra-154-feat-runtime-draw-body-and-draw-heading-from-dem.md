# feat(runtime): draw_body and draw_heading from Demo

*Pull request [SMB-M87/Kinetra#154](https://github.com/SMB-M87/Kinetra/pull/154), merged 2026-12-03 from `feat/demo-mechanisms-2`.*

Step 2 of 2 of the Kinetra half of Demo's part of #123; merge after #153, on which it is based. The plan and the decisions of the stack are in #153; this step adds its own decisions below.

## What and why

Demo's drawing of any `Body` in Kinetra, made general: the colors, the heading's width and which bodies show a heading are the caller's. Refs #123. Kinetra only and additive; Lab adopts it in a follow-up ([*Lab's adoption*](#labs-adoption)).

| In Kinetra | From Demo (Kinetra-Lab `main` at `1c37cb7e`) | What it draws |
| --- | --- | --- |
| `draw_body(runtime, body, color)` ([`kinetra/runtime/body_view.h`](https://github.com/SMB-M87/Kinetra/blob/feat/demo-mechanisms-2/include/kinetra/runtime/body_view.h), header-only) | The shape half of `draw_body` (`labs/demo/src/presentation/renderer.cpp:68-86`) | The body filled in a color at its pose: a circle, a box or its polygon, as its shape says |
| `draw_heading(runtime, body, width, color)` (same header) | Its heading line | A line from the center along the body's turned local X axis, `local_extents(body).x` long, `width` world units wide |

## Problem

Demo draws every body through its own `draw_body`: a dispatch on the shape to `Runtime::circle`, `box` or `polygon` (with the vertices turned and moved into the world), then, for a body that moves, a line from its center to its local X extent turned by its angle. Only the colors (by motion, and the player's) and the line's width and color are Demo's; the dispatch and the heading are the drawing of any `Body`, which every application with bodies writes again. By the [engine-or-application rule](https://github.com/SMB-M87/Kinetra/blob/main/docs/conventions.md#engine-or-application) it belongs in Kinetra's runtime layer, with Demo's values as arguments.

Goals: the drawing exists in Kinetra with `///` contracts; Demo can replace its code one for one with every capture unchanged, byte for byte; a graphics case draws each shape and heading at their poses, translated and at another scale; Lab keeps building at this pointer.

Non-goals: Demo's colors and which bodies show a heading (its presentation), its outlines and collision shapes (`draw_outline`, `draw_collision_shape`, whose widths differ by shape), and any change in Lab.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| One function or two | `draw_body` for the fill and `draw_heading` for the line, called in that order | Which bodies show a heading is the application's choice (Demo: whatever is not fixed). Two calls need no flag and no optional color; a caller that shows no headings calls one |
| The fill's color | An argument | Demo colors by motion and marks the player; another application colors by team or state |
| The heading's length | `local_extents(body).x`, as Demo | It ends on the edge of a circle or a box and at the widest point of a polygon, whatever the size, so it needs no argument |
| Where it lives | `include/kinetra/runtime/body_view.h`, header-only | It calls `Runtime`, so it is a runtime helper; header-only like the debug helpers. `Kinetra::Runtime` keeps not linking `Kinetra::Simulation`: `draw_body` reads only the body's fields, and a caller of `draw_heading`, which calls `local_extents()`, links Simulation itself, as every program that has bodies does. The architecture page says so |
| Validation | None; a polygon of fewer than three vertices throws from `Runtime::polygon()` | It runs for every body of every frame; Demo draws bodies the world validated. The contract says what invalid input gives |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A circle, a box turned upright and a triangle turned to point the other way are drawn at their poses, inside and not beyond their outlines | `kinetra_engine_graphics`, *a body draws its shape at its pose, and its heading over it*, pixels of a read-back frame | Full (CI) |
| Each heading runs from the center along the turned X axis to the local X extent, half the width on each side, over the fill; without `draw_heading` no line | The same case, with and without the headings | Full (CI) |
| Translation and another scale | The scene at the origin at 4 pixels per unit and moved by (−4000, 2500) at 250 times the size, the same pixels | Full (CI) |
| A polygon of two vertices throws | The same case | Full (CI) |
| Each case fails when its rule is left out | A mutation per clause | Reported under *Verification* |
| The functions draw Demo's pixels | A copy of Demo's `draw_body` against the adoption over seeded scenes, the frames compared byte for byte | Reported under *Verification* |
| An outside project can use the header, `local_extents()` linked | `tests/consumer/main.cpp` with `CONSUMER_GRAPHICS` | Full (CI) |
| Lab keeps building and passing at this branch; Lab's adoption changes no capture | Lab `main` at this branch, unchanged and with the adoption below | Reported under *Verification* |

## Verification

Local, Ubuntu 24.04, GCC 13.3, at `55b6fb6` (the head) unless noted:

| Command | Result | Note |
| --- | --- | --- |
| `cmake --preset ci && cmake --build --preset ci`, `xvfb-run -a ./build-ci/kinetra_engine_runtime_tests -tc="a body draws*"` | passed | Release, `KINETRA_WARNINGS_AS_ERRORS`, software Mesa: 61 assertions in both frames, with and without headings |
| `clang-format -i` (23.1.5) on every changed `.h` and `.cpp` | no change after | |
| `python3 tools/check_docs.py` | passed | All links resolve in 40 Markdown files |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=ON`, build, `./consumer` | passed | Exit 0; the addresses of `draw_body` and `draw_heading` link, `local_extents()` included |
| Pull request CI | passed | `checks`, with `linux`, `windows (UCRT64)`, `windows (CLANG64)` and `changes`, on `55b6fb6`; the Linux run shows *a body draws its shape at its pose, and its heading over it* among 763 of 763 and the graphics consumer |

**The new case detects a failure.** Four mutations, each built and run: the polygon not turned, the box not turned, the heading not turned, the heading as long as the local Y extent. Each fails *a body draws its shape at its pose, and its heading over it*.

**The functions draw Demo's pixels.** A copy of Demo's `draw_body` (Lab `main` at `1c37cb7e`, `renderer.cpp:68-86`) against the adoption below, on a real `Runtime` (640 × 480, offscreen under Xvfb, software Mesa), Release: 400 seeded scenes of 1 to 80 bodies (15,915 bodies: circles, boxes and regular polygons of 3 to 8 sides, every motion, some the player, angles in [−7, 7], zooms of 2 to 60 pixels per unit, centers up to 5,000 units away), each drawn by both and the read-back frames compared byte for byte: **0 frames differ**. The comparison is sensitive: a heading 0.06 wide instead of 0.05 makes 389 of the 400 frames differ.

**Lab keeps building and passing at this branch.** Lab `main` at `1c37cb7e`, unchanged, with `-DKINETRA_SOURCE_DIR=<a worktree at 55b6fb6>` and `external/Kinetra` linked to it: `cmake --preset ci`, `cmake --build --preset ci` without a warning, `xvfb-run -a ctest --preset ci`: 640 of 640; the Demo captures byte for byte as at Lab's own pointer.

**Lab's adoption changes no capture (trial, local, not pushed).** With the adoption below and that of #153: 640 of 640, and all 2,113 PNG files of every Demo scene byte for byte the same as with Lab unchanged ([#153, *Verification*](https://github.com/SMB-M87/Kinetra/pull/153)).

Not run: the Windows presets locally (CI runs them); Lab's Windows builds of the adoption (its pull request runs them).

## Review notes

The author's review of the diff against #153's branch, by the workflow's review and the review checklist:

- **Pixels.** `draw_body` makes the same `Runtime` calls with the same arguments as Demo's code, in the same order; `draw_heading` is Demo's `runtime.line` expression with the width and color as arguments. The `reserve` before the polygon's vertices changes no value. The seeded comparison shows the same bytes.
- **The link boundary.** `Kinetra::Runtime` still does not link `Kinetra::Simulation`. `body_view.h` is header-only; only `draw_heading` calls a Simulation function (`local_extents`), and the contract, the runtime guide and the architecture page say that its caller links both. The graphics suite now links `Kinetra::Simulation` for it.
- **Translation and scale.** The graphics case draws the same scene at the origin and moved by (−4000, 2500) at 250 times the size, and samples pixel centers at least a quarter unit from every edge, so rounding of the camera cannot move a sample across one.
- **A clause per case.** Each of the four mutations fails the case.

Remaining limits: `draw_body` validates nothing and allocates the turned vertices of a polygon per call, as Demo did; Demo's outlines (`draw_outline`, `draw_collision_shape`) stay in Demo, since their line widths differ by shape (two pixels for circles and boxes, one for polygons in the collision layer) and moving them would need a choice of its own.

Merge order: after #153; Lab's adoption follows the pointer. Not merged by the author: the coordinating session verifies and merges.

## Lab's adoption

Part of the one Lab pull request that [#153's *Lab's adoption*](https://github.com/SMB-M87/Kinetra/pull/153) describes, after both merge. The trial did exactly this, on Lab `main` at `1c37cb7e`:

1. **`labs/demo/src/presentation/renderer.cpp`.** Include `<kinetra/runtime/body_view.h>`. In Demo's `draw_body`, after the color is chosen, the shape dispatch becomes `kinetra::draw_body(runtime, body, color);` and the heading becomes
   ```cpp
   // Whatever moves shows which way it faces; terrain does not turn.
   if (body.motion != Motion::fixed)
       kinetra::draw_heading(runtime, body, 0.05f, {0.03f, 0.08f, 0.1f});
   ```
   The colors by motion and the player's stay Demo's. Demo's function keeps its name and its `bool` parameter, which no `Color` converts to, so the qualified calls are needed only for clarity.
2. **Docs and allowlist.** No Lab page names Demo's `draw_body`; `tools/math_check/allowlist.txt` has no line for the heading.
3. **Verification.** Every Demo capture byte for byte as on `main` (the trial: 2,113 PNG files).

https://claude.ai/code/session_01PNJvEoGciwGMVAiLaTDRTB

---
_Generated by [Claude Code](https://claude.ai/code)_
