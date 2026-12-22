# docs(view): plan for 2.5D and 3D views of a 2D world

*Pull request [SMB-M87/Kinetra#673](https://github.com/SMB-M87/Kinetra/pull/673), merged 2026-12-22 from `feat/128-plan`.*

**This is the plan of SMB-M87/Kinetra#128, written before the code. Every step is now built.** This pull request holds the design and the project's one-line description, and merges last.

| Step | Pull request | Reached `main` |
| --- | --- | --- |
| 1, the math, the camera and the meshes | SMB-M87/Kinetra#677 | By itself |
| 2, the first view, 2.5D | SMB-M87/Kinetra#700 | By itself |
| 3, the switch | SMB-M87/Kinetra#717 | With the train SMB-M87/Kinetra#752 |
| 4, 3D | SMB-M87/Kinetra#718 | With the train |
| 4b, what the labs still missed | SMB-M87/Kinetra#721 | With the train |
| 4c, the ellipse | SMB-M87/Kinetra#735 | With the train |
| 5, smooth edges and the budget | SMB-M87/Kinetra#739 | With the train |

The text below is the plan as it was carried out; each step's own decisions are in its pull request.

## Problem

Kinetra draws flat. `BatchRenderer` sends every vertex as `vec4(point,0,1)` (`src/runtime/batch_renderer.cpp`), the window asks for no depth buffer (`src/runtime/window.cpp`), and `Camera2D` can only move and zoom (`include/kinetra/view/camera.h`). The user decided on 2026-12-22 that 2.5D and 3D both enter v0.3.0, with a switch between 2D, 2.5D and 3D in every lab.

**One obstacle shapes the design.** The interface goes through the world camera too: text, panels and cards are placed with `camera.screen_to_world(...)` and drawn by the same `Renderer` (`bitmap_text.h`, `overlay_style.h`, `ui/draw.cpp`, `ui/cards.cpp`). Tilting `Camera2D` itself would tilt every panel. So the angle has to be something the world's drawing enters and leaves.

**Goals**

1. A lab draws its world in 2D, 2.5D or 3D from one drawing path, and can switch while the simulation runs.
2. The simulation stays 2D and does not know the view: same seed, same fingerprint.
3. 2D stays as it is, pixel for pixel.
4. A pointer finds the right place on the floor, and the right object, in every view.
5. It works in OpenGL 3.3, OpenGL ES 3.0 and WebGL 2, inside the frame budget below.

**Not in this issue:** 3D physics (SMB-M87/Kinetra#221), textures, model files, cast shadows, a sky, a free-flying camera.

## Decisions

Settled with the user before: real meshes and a depth buffer, simulation stays 2D, live switching, own math without glm (2026-12-05); all of it in v0.3.0 (2026-12-22). The rows below are this plan's choices.

| Decision | Choice | Why |
| --- | --- | --- |
| One renderer or two | One `Renderer`. Inside a **scene scope** its flat shapes lie on the floor of the chosen view; a new `Solids` next to it draws blocks with depth | A lab's floor, routes, rings and arrows work in 2.5D and 3D unchanged. A second renderer would mean writing every overlay twice |
| Where the angle lives | A new value `SceneCamera` = the existing `Camera2D` + a `SceneView` (mode, tilt, turn, field of view) | `Camera2D` stays the shared state: its `position` is the point you look at and `pixels_per_unit` the zoom there. Panning, zooming, following and fitting keep working, and a switch keeps your place |
| Axes | x and y as now, z up from the floor | Looking straight down is then exactly today's picture |
| 2D mode | `Solids` forwards to today's `box`, `circle` and `polygon` | One drawing path in a lab, and unchanged 2D pixels |
| Order | Call order stays the rule: later covers earlier. Only solids sort among themselves, by depth | Floor, then solids, then arrows and rings on top: the order labs already draw in |
| Many objects | One mesh per shape on the graphics card, one instanced call per run of equal shapes | Instancing is core in both OpenGL 3.3 and ES 3.0, and our loader already has it |
| Color and light | Flat colors, one fixed light, normalized so a top face has exactly the lab's color; sides are darker | Legends, color-vision checks and the 2D palette stay true in every view |
| Library | None; own `Vec3`, `Mat4`, `Ray3` | About 150 lines. glm would be a first dependency of the headless half, and gives no control over equal results per compiler |
| Quaternions | Not yet | Nothing here turns freely; they come with SMB-M87/Kinetra#221, their first user |
| Smooth edges | 4x multisampling in a buffer of the scene's own, only in 2.5D and 3D | Asking the window for it would change every 2D pixel and charge 2D for it. Copying from a multisampled buffer straight to the window can fail in WebGL 2 on a format mismatch, so it goes through a texture |

### For the user's review: how it looks and is operated

Built in the recommended option, open to change after trying it. Each is one constant or one setting.

| Choice | Built | Other option |
| --- | --- | --- |
| Angle of 2.5D | 45° from straight down, not turned | 30° (more floor, flatter) or turned about 20° (more depth, but "up" on the keys is no longer up on the screen) |
| Angle of 3D | 50° from straight down, field of view 45° as in Skatepark, not turned | A lab may set its own turn |
| The switch | A row VIEW with 2D, 2.5D and 3D in the settings panel, for mouse, touch and controller; TAB goes to the next view. TAB was the one key no lab and no Kinetra overlay used, until Evo's WORLD RULES panel took it for its next slider on 2026-12-22 (SMB-M87/Kinetra-Lab#1324). Built: TAB switches the view in every lab, and Evo's panel gets another key | The row alone; or TAB stays with Evo's panel while that is open |
| Going from one view to another | The camera tips over in 0.4 s; in calm mode it jumps | Always jump |
| Start view | 2D, until someone switches; the lab remembers the choice | 2.5D as the start |
| Turning the 3D camera | The engine offers it, no control is bound yet: Q and E are taken in i4sim and Demo, a right click holds a mover in i4sim | A lab picks a control in SMB-M87/Kinetra-Lab#481 |

### What we take from Skatepark

Read at its current `main`: `skatepark/src/` and `skatepark/resource/shader/`.

| Skatepark | Here |
| --- | --- |
| Generates cuboid, prism, cylinder and sphere from code, with a normal per face or per vertex | **Taken:** the same shapes, generated once at unit size and scaled per object |
| Perspective with a 45° field of view and a look-at camera | **Taken**, as the 3D view |
| Walk and drone camera, each remembering its place when you switch | **Taken as an idea:** the three views share the place and the zoom, so there is nothing to lose |
| A sun with diffuse and specular light | **Partly:** diffuse only. Its diffuse term goes negative on faces turned away; ours is clamped and has a base light |
| Every object has its own shader program, buffers and draw call, and looks up at least nine uniforms by name per frame | **Not taken:** fine for a park, too much for hundreds of movers in a browser. One program, instanced |
| Normals turned with the model matrix, right because it scales evenly | **Adapted:** our blocks scale per axis, so the normal is divided by the size |
| The camera moves a fixed distance per drawn frame | **Not taken:** speed would depend on the screen |
| glm, GLEW, freeglut, BMP textures, shader files, `#version 460` for the sky | **Not taken:** own code, no files at run time, and ES 3.0 has no 4.6 |

### How it works

```mermaid
flowchart LR
    C["Camera2D<br/>place and zoom"] --> SC[SceneCamera]
    V["SceneView<br/>2D, 2.5D or 3D"] --> SC
    SC -->|matrix| Scope["Scene scope in the Runtime"]
    SC -->|"floor point, screen box, ray"| Pick["The lab's picking and labels"]
    Scope --> Floor["Renderer: flat shapes on the floor"]
    Scope --> Solids["Solids: blocks with depth"]
    Floor --> Frame[The frame]
    Solids --> Frame
    UI["Interface, outside the scope"] --> Frame
```

*Takeaway:* one value describes the view; drawing and picking both read it, so they cannot disagree, and the interface never sees it.

```cpp
const SceneCamera eye{runtime.camera, view};
{
    const auto scene = runtime.scene(view);
    draw_floor(runtime);
    runtime.solids().box(center, half_extents, angle, {base, height}, color);
    draw_routes(runtime);
}
draw_labels(runtime, eye);
```

**The camera.** 2.5D is an orthographic view under a tilt: the floor gets shorter from top to bottom by the cosine of the tilt, and heights rise straight up. 3D puts the eye at the distance where the zoom at the point you look at equals `pixels_per_unit`, so switching does not change the size of what is in the middle. The engine keeps tilt plus half the field of view at 80° or less. The horizon then never enters the window: every pixel hits the floor, so asking for a floor point always has an answer and no sky is needed.

**Flat shapes in the scope** are sent in world units with the matrix, so the graphics card does the clipping. Dividing by distance on the CPU goes wrong for a floor that passes behind the eye.

**Text and images in the scope throw `std::logic_error`, in every mode.** They belong on the screen, after the scope. An error in 2D as well means a lab finds the mistake before anyone switches.

**Fading** (`ScopedOpacity`, used by the launcher's previews): faded solids are drawn twice, first depth only and then color, so no hidden face shines through.

### What a lab supplies

| What | How | In i4sim, the first user |
| --- | --- | --- |
| Heights | A base and a height per solid, in world units; the engine has no default | Movers low, products on top, producers tall, blocked cells as low blocks (`labs/i4sim/src/presentation/world_view.cpp`) |
| Drawing in three runs | Floor, then all solids, then what lies over them. A flat shape between two solids splits the instanced call | `draw_movers` now alternates block, route start, arrows and ring per mover: split that loop |
| Floor points | `eye.ground(pixel)` instead of `camera.screen_to_world(pixel)` | `FactoryController::handle_pointer` and `pick` |
| Object boxes | `screen_bounds(eye, box, base, height)`, a rectangle around the solid on the screen, nearest first | `target_screen_box`; `touch_hit` returns the first rectangle that holds the point, so order decides |
| Labels and tags | After the scope, with `eye` | The label in `draw_aids_over`, and `DebugLabels` |
| The switch | A `ViewSwitch` in the session, the VIEW row in its settings, the choice in its saved settings | `labs/shared` for the row and the saved value, so every lab gets it at once |

Dotio aims at `screen_to_world(mouse)`, which becomes `ground(mouse)`.

### Frame budget

| Part | Budget | What it rests on |
| --- | --- | --- |
| Upload | 48 bytes per solid; 2,000 solids are 96 KB per frame | Computed. Today's 2D box is 144 bytes, and a circle at least 5,184 (24 segments of 9 vertices of 24 bytes), so solids send less than the shapes they replace |
| Draw calls | At most 16 per scene in i4sim | One per run of equal shapes; the lab's three runs keep it low |
| CPU on the web | At most 1 ms per frame for 2,000 solids | A throwaway WebGL 2 sketch submitted 2,000 blocks in 0.03 ms and 10,000 in 0.22 ms per frame, in Chromium in this container. That is the script's side only, on a software driver |
| Graphics card, phone | 60 frames per second in i4sim's largest factory in 3D, on the user's phone | **Not measured, and cannot be here.** Step 5 gives the numbers a software driver can, the user's playtest gives the real one |

If a phone does not make it, the order of retreat is: smooth edges off on touch devices (`renderer().smooth_edges(false)`), then fewer segments per cylinder. Neither changes a lab.

**What step 5 measured** (the tables and the method are in SMB-M87/Kinetra#739):

| Budget | Result |
| --- | --- |
| CPU on the web, 1 ms for 2,000 solids | 0.37 ms with smooth edges for blocks and cylinders: inside it. Prisms (`Solids::polygon`) take 3.9 ms, because each is built again every frame: about 500 fill the budget (SMB-M87/Kinetra#740) |
| Draw calls | Smooth edges add one per scene, to lay the picture over the window. i4sim's own count follows in SMB-M87/Kinetra-Lab#481 |
| Graphics card, phone | **Still not measured.** Open for the user's playtest |
| Free meshes in 2D (no budget was set) | 2,000 balls take 161 ms in the browser, and 18 ms as `circle`: draw balls with `circle` there (SMB-M87/Kinetra#740) |

**What the sketch showed.** With tilt 0 the matrix gives the same place as `Camera2D` (largest difference 4e-8 of the window's half width or height). In 3D one unit at the middle measured 0.3 pixels for a zoom of 0.3. It drew blocks and cylinders with instancing and depth in GLSL ES 3.00 without an error.

## Steps

Each step is one pull request (steps 1 and 2 against `main`, the later ones against `integration/128-views`), says `Part of #128`, and is **Full** (public headers and runtime sources): a tester, then a reviewer.

### Step 1: the math, the camera and the meshes (no window)

- **Branch** `feat/128-scene-camera`. **Depends on** nothing.
- **Files:** `include/kinetra/simulation/math3.h` (`Vec3`, `Mat4`, `Ray3`), `include/kinetra/view/scene_camera.h` (`ViewMode`, `SceneView`, `SceneCamera` with `matrix`, `screen`, `ground`, `ray`, `pixels_per_unit`, and `screen_bounds`), `include/kinetra/view/mesh.h` (`Mesh`, `box_mesh`, `cylinder_mesh`, `prism_mesh`), `tests/scene_camera_tests.cpp`, `tests/mesh_tests.cpp`, `CMakeLists.txt`, `tools/verify/impact.md`.
- **Both projections are here**, so the camera is reviewed once.
- **Tests:** in 2D `screen` and `ground` equal `Camera2D` exactly; `ground(screen(p)) == p` within a tolerance for every mode, tilt and turn; the zoom at the middle; the 80° limit; refused values (not finite, no viewport); every mesh is closed, faces outward and has unit normals.
- **For the next step:** `matrix()` is column-major as OpenGL reads it. Lab can already change its picking to `SceneCamera` after this step, in 2D mode, without a visible change.

### Step 2: the first view, 2.5D. **This unblocks SMB-M87/Kinetra-Lab#481**

- **Branch** `feat/128-angled-view`. **Depends on** step 1.
- **Files:** `src/runtime/window.cpp` (24 bits of depth, else 16, which ES 3.0 guarantees), `src/runtime/batch_renderer.cpp` (the floor program with a matrix), new `src/runtime/solid_renderer.cpp`, `include/kinetra/runtime/scene.h` and `solids.h`, `engine.h` (`scene`, `solids`), overloads with a `SceneCamera` in `debug_shapes.h` (labels), `ui/widgets.h` (`tag`) and `ui/explain_mode.h`, `tests/runtime_tests.cpp`, `tests/web_smoke.cpp`.
- **Tests:** existing graphics tests unchanged; a near block hides a far one whatever the call order; a flat shape after a solid lies over it; a top face has exactly the given color; 2D mode gives the same pixels as today's calls; text in a scope throws; a scene inside `draw_into` stays in its rectangle and leaves depth clean; a faded scene shows no hidden face; no OpenGL state leaks into the next 2D shape; **under a turned 2.5D view** (20° and 45°) floor points, screen boxes and depth order are right too, so that a turned view is one constant to change after the user's review. All on both dialects, and one scene in the browser test.
- **For Lab:** the whole table *What a lab supplies* works in 2.5D, except the VIEW row, which is step 3. Until then a lab can set `SceneView` from a debug row.

### Step 3: the switch

- **Branch** `feat/128-view-switch`. **Depends on** step 2; independent of 4 and 5.
- **Files:** `include/kinetra/view/view_switch.h` (`ViewSwitch`: the chosen mode and the way there), the action for TAB in `actions.h`, a `ChoiceRow` and `view_row` in `settings_view.h` and `.cpp`, a card in `kinetra_cards.h`, tests for both.
- **Tests:** the way from each mode to each other one is continuous and ends exactly on the target; reversing halfway does not jump; calm mode jumps; at rest in 2D the 2D path runs; the row works by mouse, finger and controller; TAB goes round the three views, also in a browser, where it must not move the page's focus.
- **From 2.5D to 3D** the field of view grows from 0.05°, where perspective and orthographic look alike.

### Step 4: 3D

- **Branch** `feat/128-perspective`. **Depends on** step 2.
- **Files:** `solid_renderer.cpp`, `scene.h`, `mesh.h` (`sphere_mesh`), `solids.h` (`mesh`, for a free mesh of a lab's own), `scene_camera.h` (`turned`, which turns and tilts within the limits), tests.
- **Tests:** a floor that passes behind the eye draws without gaps or flipped triangles; near blocks are larger; picking agrees with the drawn pixel for a grid of points; a tall block close to the eye is cut, not smeared; depth holds at the farthest and nearest zoom.
- **For Lab:** no change; a lab that works in 2.5D works in 3D.

### Step 4b: what the labs still miss

Added on 2026-12-22, after the manager of SMB-M87/Kinetra-Lab#481 read the drawing, picking and camera code of i4sim, Demo and Dotio against step 2. Lab holds no math of its own, so these belong here.

- **Branch** `feat/128-lab-needs`, a stack on step 4. **Depends on** step 4.
- **Files:** `scene_camera.h` or a new header next to it, `scene.h`, `solids.h`, `batch_renderer.cpp`, `solid_renderer.cpp`, `ui/frame.h`, `view/ui/explain.h`, `ui/explain_mode.h`, tests.

| What | How it behaves |
| --- | --- |
| **Flat shapes at a height** | A scope inside a scene, such as `const auto top = runtime.raised(height)`, in which the flat shapes of `Renderer` lie at that height instead of on the floor: arrows, rings and glyphs on a body's top. They lie over every solid drawn before, as now; with an option they are hidden by solids in front of them, and then a shape at the height of a top lies on that top without speckles. In 2D nothing changes |
| **Picking a solid** | The nearest solid under a pixel from a list of solids, without a window, exact on the solid and not on its screen rectangle. A finger's wider aim stays with `screen_bounds` and `touch_hit` |
| **Explaining a solid** | An explained shape can have a base and a height; the nearest one under the pointer comes first, by the same picking. Without a height it lies on the floor, as now |
| **The floor in view** | The bounds of the floor that the window shows, as an `Aabb`; in 2D today's value |
| **Fitting a box** | The place and zoom at which a floor box with solids of a given height fits an area of the screen, in every view; in 2D today's fit |
| **The point under a pixel at a height** | As `ground`, on a plane at a height: a pointer aims at a body's top |
| **A body and a line as solids** | A `draw_body` with a base and a height next to the flat one, for every shape a body can have, and `Solids::line`, which in 2D is exactly `Renderer::line` |

- **Tests:** a raised shape stands where `screen` puts that height, in every view, turned too; both ways of hiding; its cost is one draw call per run; picking agrees with the drawn pixel for a grid of points; the floor in view holds the floor point of every pixel; a fitted box lies inside the area and touches two opposite sides.
- **For Lab:** each row above is one call.

### Step 4c: a filled ellipse

A small task that rides along: SMB-M87/Kinetra#723, whose issue holds the scope.

- **Branch** `feat/723-filled-ellipse`, a stack on step 4b. **For Lab:** Reversi's disc flip.
- In a tilted view the ellipse lies on the floor, or at a height, as the circle does.

### Step 5: smooth edges, and the budget measured

- **Branch** `feat/128-smooth-edges`. **Depends on** step 2; best after 4.
- **Files:** a new `src/runtime/scene_target.cpp`, `runtime.cpp`, a benchmark scene under `tests/`, tests.
- **Tests:** an edge pixel is a mix of both sides; 2D allocates no buffer and keeps its pixels; resizing and `draw_into` keep the size right; a driver that refuses the buffer falls back to hard edges with a warning in the log; `read_back` returns the finished picture.
- **Measures:** CPU time per frame for 200, 2,000 and 10,000 solids in a release build and in the browser, next to the budget above. Also free meshes in 2D, where each is sent as loose triangles (a sketch: 24 ms for 2,000 balls), and whether that needs more than the advice to draw balls with `circle` there.

**Order.** 1, 2, then 3 and 4 side by side (they touch different files), then 5. Agreed with the orchestrator on 2026-12-22, who also checked *What a lab supplies* against the text of SMB-M87/Kinetra-Lab#481: it fits. Which view Lab's captured media show is Lab's to decide.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| One path, three views; live switching | Graphics tests of steps 2 to 4, `ViewSwitch` tests of step 3 | Full |
| The simulation does not know the view | No header of `simulation/` includes one of `view/`; Lab's fingerprint tests stay green in CI's `lab` job | Full |
| 2D unchanged | Existing graphics tests unedited, and a comparison of a frame drawn with and without a 2D scope | Full |
| Picking agrees with drawing | Round trips in step 1; picked place against drawn pixel in steps 2 and 4 | Full |
| Both OpenGL dialects and the browser | Presets `graphics` and `gles3`, the web smoke test | Full |
| Frame budget | Step 5's benchmark; the phone by the user | Full, and open for the user |

## What and why

Closes #128, when it merges after the steps.

This pull request changes one line: the README's description, which now says that the runtime draws the world flat, at an angle or in perspective. A reader of the wiki must learn from this whole issue that Kinetra simulates in 2D and can show that world in three ways; the identity in the agent guide and the home page change with it, by the writer.

## Verification

Risk level: Docs. At 0c4fe01971347ab992a46cffedee070cd16e56cb, with `main` at aaf2f849 merged in (one conflict, in the README's description; both sides kept):

- `python3 -B tools/check_docs.py`: all links resolve in 27 Markdown files.
- `python3 -B tools/check_copies.py --base origin/main`: 0 places name a removed name.
- `python3 -B -m unittest discover -s tools/tests`: 790 tests, OK (1 skipped).

The numbers in the table under *Frame budget* that rest on a sketch were made before the code; what was measured stands below that table.

## Review notes

- **Main risk:** state leaking between the solids and the 2D batch (depth test, culling, bound buffers). Step 2 sets it on entry and restores it on exit, with a test for it.
- **Second risk:** a lab that draws text inside the scope. It throws in every mode, so it shows up in 2D.
- **Kept out on purpose:** shadows. A lab can already lay a soft `faded_polygon` on the floor under a solid.
- **Risk level:** Docs for this pull request; Full for each step.

### For the next worker

- `SceneCamera` must stay free of the runtime: Lab's controllers pick without a window.
- `docs/agent-map.md` is generated; the new headers appear in it by themselves.

Sessions: [manager](https://claude.ai/code/session_01PNJvEocrdepXUJXgApiMd3) · [first manager](https://claude.ai/code/session_01PNJvEkgJuk37oFKXWrzVPy) · [orchestrator](https://claude.ai/code/session_01PNJvEkKp7uWsnxLGCVuBRJ) · [first orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 50.5k tokens written (≈ 78 pages) · 9.8M read · $4.75 at 2026-12 prices, 10:50 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEocrdepXUJXgApiMd3","role":"manager","written":50543,"read":9846706,"usd":4.75,"model":"opus","at":"2026-12-22T10:50:13Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
