# Variants and Dotio boundaries

*Moved from [`docs/wiki/2026-11-15-decision-0006-variants-and-dotio-port.md`](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/wiki/2026-11-15-decision-0006-variants-and-dotio-port.md) at commit 47087e7.*

Historical decision. The current repository boundary is defined by [0009](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0009-core-and-lab); application sources, tests and behavior guides now belong to Kinetra-Lab.


Ownership status: superseded in part by [0008](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0008-public-engine-and-consumers). The original decision below remains historical; application behavior is maintained in the guides.

## Table of contents

- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](https://github.com/SMB-M87/Kinetra/wiki/2026-12-01-decision-index) · [Project overview](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/README.md) · [Documentation index](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/README.md)

## Context

The launcher selects Demo or Dotio and creates a fresh session with independent input, camera and application state. Dotio adds an Easy/Medium/Hard selection screen.

## Decision

A small Session interface owns concrete application adapters. Each adapter consumes shared debug-menu input before translating its variant controls. Dotio retains its game-specific AI, math compatibility, fuzzy decisions and A*/HideStar locally. Generic geometry, integration and contacts belong to Kinetra and are called through an explicit pixel/frame adapter.

## Consequences

The port retains source author attribution and does not depend on the upstream checkout. Updates and rendering run sequentially on the owning thread. M discards the current session. Dotio static raster storage permits one active world at a time; there are no resume slots. See the [Dotio guide](https://github.com/SMB-M87/Kinetra-Lab/blob/main/launcher/dotio/README.md).
