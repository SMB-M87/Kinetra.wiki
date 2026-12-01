# Generic launcher in Kinetra

*Moved from [`docs/wiki/2026-11-15-decision-0010-generic-launcher-in-core.md`](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/wiki/2026-11-15-decision-0010-generic-launcher-in-core.md) at commit 47087e7.*

Status: accepted; amended by [0014](https://github.com/SMB-M87/Kinetra/wiki/2026-11-18-decision-0014-session-navigation-requests). Kinetra owns the generic launcher menu, host and loop.

## Table of contents

- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](https://github.com/SMB-M87/Kinetra/wiki/2026-12-01-decision-index) · [Project overview](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/README.md) · [Documentation index](https://github.com/SMB-M87/Kinetra/blob/47087e7b60be785d5eb2b5cb407ff207635c8e5f/docs/README.md)

## Decision

Supersede the generic launcher portion of [0009](https://github.com/SMB-M87/Kinetra/wiki/2026-11-15-decision-0009-core-and-lab). Kinetra owns `kinetra/runtime/launcher.h`, its implementation and generic tests. `Kinetra::Launcher` builds with `KINETRA_BUILD_RUNTIME` and depends only on `Kinetra::Runtime`.

## Consequences

Lab consumes the public target and owns concrete application registration, CLI parsing, executables and application integration tests. Public API names and behavior remain unchanged. Headless builds remain independent of SDL/OpenGL and Lab. External consumer coverage exercises the launcher header and linking without a window.
