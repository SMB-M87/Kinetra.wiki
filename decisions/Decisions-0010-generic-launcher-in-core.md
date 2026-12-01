<!-- wiki_publish: docs/decisions/0010-generic-launcher-in-core.md -->
# Generic launcher in Kinetra

*Published from [`docs/decisions/0010-generic-launcher-in-core.md`](https://github.com/SMB-M87/Kinetra/blob/main/docs/decisions/0010-generic-launcher-in-core.md). Edit it there: this page is rewritten after every merge to `main`.*

Status: accepted; amended by [0014](Decisions-0014-session-navigation-requests). Kinetra owns the generic launcher menu, host and loop.

## Table of contents

- [Decision](#decision)
- [Consequences](#consequences)

[Directory guide](Decisions) · [Project overview](Project-overview) · [Documentation index](Home)

## Decision

Supersede the generic launcher portion of [0009](Decisions-0009-core-and-lab). Kinetra owns `kinetra/runtime/launcher.h`, its implementation and generic tests. `Kinetra::Launcher` builds with `KINETRA_BUILD_RUNTIME` and depends only on `Kinetra::Runtime`.

## Consequences

Lab consumes the public target and owns concrete application registration, CLI parsing, executables and application integration tests. Public API names and behavior remain unchanged. Headless builds remain independent of SDL/OpenGL and Lab. External consumer coverage exercises the launcher header and linking without a window.
