# Sandbox routes and player-active procedural agents

*Moved from [`docs/wiki/2026-11-15-decision-0003-sandbox-navigation-and-population.md`](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/wiki/2026-11-15-decision-0003-sandbox-navigation-and-population.md) at commit 47087e7.*

Historical decision. The current repository boundary is defined by [0009](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0009-core-and-lab); application sources, tests and behavior guides now belong to Kinetra-Lab.


Ownership status: superseded in part by [0008](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0008-public-engine-and-consumers). The original decision below remains historical; application behavior is maintained in the guides.

## Table of contents

- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](https://github.com/SMB-M87/Kinetra/wiki/2026-12-01-decision-index) · [Project overview](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/README.md) · [Documentation index](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/README.md)

## Context

Demo combines continuous player and agent motion, exact free click targets, occupied-target projection and seeded wandering through loaded terrain.

## Decision

Application-owned eight-neighbor A* uses a one-unit grid, cached swept links and connected regions. Clearance uses a conservative 0.85-unit circular envelope against circles and rotated boxes. Occupied goals resolve to the nearest reachable free node; free endpoints remain exact. Route following shortens visible segments and looks ahead around corners. A body pushed into the planning margin can first depart outward from nearby surfaces before resuming its route.

## Consequences

Moving-body avoidance stays local. Commands expire after 20 active simulated seconds, and agents resume wandering on arrival. Agents freeze outside 1.75× maximum normal player view, clear paths and ignore goals. Beyond 1.25× maximum debug player view, their bodies are evicted and handles compacted. Current zoom and Ghost pan do not affect these bounds. Population is capped at 1,200; navigation at 262,144 cells. Conservative clearance can reject physically passable gaps; moving crowds can still prevent arrival.
