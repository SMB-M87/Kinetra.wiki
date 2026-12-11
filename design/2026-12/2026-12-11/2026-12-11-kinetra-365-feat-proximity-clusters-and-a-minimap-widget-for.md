# feat: proximity clusters and a minimap widget for the UI kit

*Pull request [SMB-M87/Kinetra#365](https://github.com/SMB-M87/Kinetra/pull/365), merged 2026-12-11 from `feat/631-minimap-clusters`.*

## Problem

Evo's open world has no edge, and its creatures spread out of sight; the user could not find them again (SMB-M87/Kinetra-Lab#631). Finding them takes two mechanisms without a game rule: grouping points that lie near each other, and a map of a world larger than the screen that moves the camera. Dotio's maze needs the same map (SMB-M87/Kinetra-Lab#489), so both live in Kinetra.

```mermaid
flowchart LR
    PI["PointIndex::pairs_within()"] --> PC["proximity_clusters()<br/>union-find, largest first"]
    PC --> Evo["Evo: groups of creatures,<br/>dots on its map, G jumps"]
    MM["ui::minimap()<br/>areas, marks, camera outline"] --> Evo
    MM -.-> Dotio["Dotio's maze and fog (#489)"]
```

*Takeaway:* the engine groups points and draws a map; which points, their colors and what a jump does stay the application's.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Clustering | `proximity_clusters(points, reach)` in `simulation/clusters.h`: the connected components of the graph joining points at most `reach` apart (Euclidean, the reach included), by union-find over `PointIndex::pairs_within()` with a Euclidean filter. Per cluster its count, mean center (summed in double) and bounds; largest first, ties by the lowest point index; a label per point | `PointIndex` already lists the close pairs in one pass, so the cost is that pass plus a near-linear union-find. The union keeps the lower root, so the result depends only on the points' indices, never on the order the pairs come in |
| The minimap | `ui::minimap(frame, rect, view, card)` in `runtime/ui/minimap.h`: a framed map of `view.world` fitted with its aspect kept and centered (`MinimapFit`, Y up as `Camera2D`), the caller's `areas` (world boxes with a color), `marks` (dots of a fixed size in panel pixels) and the camera's view outlined in the accent, all cut at the map's edge. A press, and the drag after it while the button is held, return the world point under the pointer, clamped to the world | Immediate mode like every widget of the kit. It draws the map alone, so Evo puts a title and a button around it and Dotio its fog, from the kit's own panel and button |
| Its file | Its own header beside `widgets.h`, tested in `kinetra_ui_widgets` | The widget has a fit type of its own; one suite keeps the kit's tests together and the impact table as it was |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Clusters are connected components at the reach | `kinetra_clusters`: none and one point, a chain joined through its middle, the reach as a distance rather than along the axes, largest first with ties by the first point, points on top of each other at a reach of zero, labels against a flood over all pairs on three seeds and three reaches, the same under translation and another scale, refused reaches and points | Targeted |
| The map fits and answers | `kinetra_ui_widgets`: the fit keeps the aspect and centers, Y up maps to screen up, a round trip, a box's rectangle, a world of a point or a line; a press returns its world point, a drag beyond the map the clamped edge, release nothing; a press beside it dragged onto it nothing; the card registered | Targeted |
| Lab draws it | SMB-M87/Kinetra-Lab#836: Evo's map with its groups, headless and in screenshots | Full (Lab) |

## What and why

Part of SMB-M87/Kinetra-Lab#631: the engine half of Evo's map and its jump to the next group of creatures. Lab's pull request SMB-M87/Kinetra-Lab#836 uses both and records this branch until it merges.

## Verification

- `cmake --build --preset dev` and `ctest --preset dev-fast` for the impact rows of `clusters.h` and the runtime: `kinetra_clusters`, `kinetra_point_index`, `kinetra_launcher`, `kinetra_presentation`, `kinetra_settings_view`, `kinetra_sound` and `kinetra_ui_*`: 224 cases passed.
- clang-format 23.1.5 `--dry-run --Werror` and a Clang `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror` syntax check on every changed C++ file.
- `python3 -B -m unittest discover -s tools/tests` (the impact table names `kinetra_clusters_tests` in the rows of every header it includes), `python3 tools/check_docs.py`, `python3 tools/check_copies.py --base origin/main`.

## Review notes

- `proximity_clusters` reuses `PointIndex` with a cell of 1.25 reaches, because `pairs_within()` wants the reach below 0.99 of the cell.
- The minimap returns a point on every held frame, not only on a change: the caller centers its camera each frame of a drag.
- For the next worker: Dotio's #489 passes its explored passages as `areas` and its fog as the map's background; marks keep their size at every map scale.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmUkf8N3N7uYwkJe5W) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)

Effort: 141.9k tokens written (≈ 218 pages) · 67.0M read · $18.88 at 2026-12 prices, 15:06 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmUkf8N3N7uYwkJe5W","role":"worker","written":141909,"read":67000553,"usd":18.88,"at":"2026-12-11T15:06:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
