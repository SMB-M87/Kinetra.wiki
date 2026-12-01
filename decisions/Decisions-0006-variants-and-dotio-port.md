<!-- wiki_publish: docs/decisions/0006-variants-and-dotio-port.md -->
# Variants and Dotio boundaries

*Published from [`docs/decisions/0006-variants-and-dotio-port.md`](https://github.com/SMB-M87/Kinetra/blob/main/docs/decisions/0006-variants-and-dotio-port.md). Edit it there: this page is rewritten after every merge to `main`.*

Historical decision. The current repository boundary is defined by [0009](Decisions-0009-core-and-lab); application sources, tests and behavior guides now belong to Kinetra-Lab.


Ownership status: superseded in part by [0008](Decisions-0008-public-engine-and-consumers). The original decision below remains historical; application behavior is maintained in the guides.

## Table of contents

- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](Decisions) · [Project overview](Project-overview) · [Documentation index](Home)

## Context

The launcher selects Demo or Dotio and creates a fresh session with independent input, camera and application state. Dotio adds an Easy/Medium/Hard selection screen.

## Decision

A small Session interface owns concrete application adapters. Each adapter consumes shared debug-menu input before translating its variant controls. Dotio retains its game-specific AI, math compatibility, fuzzy decisions and A*/HideStar locally. Generic geometry, integration and contacts belong to Kinetra and are called through an explicit pixel/frame adapter.

## Consequences

The port retains source author attribution and does not depend on the upstream checkout. Updates and rendering run sequentially on the owning thread. M discards the current session. Dotio static raster storage permits one active world at a time; there are no resume slots. See the [Dotio guide](https://github.com/SMB-M87/Kinetra-Lab/wiki/Launcher-dotio).
