# Seeded procedural terrain residency

*Moved from [`docs/wiki/2026-11-15-decision-0002-camera-driven-terrain.md`](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/wiki/2026-11-15-decision-0002-camera-driven-terrain.md) at commit 47087e7.*

Historical decision. The current repository boundary is defined by [0009](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0009-core-and-lab); application sources, tests and behavior guides now belong to Kinetra-Lab.


## Table of contents

- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](https://github.com/SMB-M87/Kinetra/wiki/2026-12-01-decision-index) · [Project overview](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/README.md) · [Documentation index](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/README.md)

## Context

Demo uses a seeded expandable world with repeatable obstacle geometry and bounded residency. The camera follows the player by default and supports a separate Ghost view.

## Decision

Each 32-unit terrain chunk derives its geometry independently from the seed and signed coordinate. Physics terrain is retained around the player at 1.25× maximum debug view; zoom and Ghost pan do not change that footprint. Ghost presentation uses a separate cached Terrain covering its visible view. It creates no distant physics or population.

## Consequences

Eviction forgets terrain and agent state. Terrain geometry regenerates identically on return, while population can be newly generated. On resident terrain/population changes, the scene restores compacted movers before appending fixed obstacles and remaps body handles. Storage is bounded by the view and population caps, without world saves. See [population policy](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0003-sandbox-navigation-and-population).
