<!-- wiki_publish: docs/decisions/README.md -->
# Architecture decisions

*Published from [`docs/decisions/README.md`](https://github.com/SMB-M87/Kinetra/blob/main/docs/decisions/README.md). Edit it there: this page is rewritten after every merge to `main`.*

ADRs preserve the context and trade-offs behind Kinetra's boundaries: what was decided, which alternatives were rejected and why. They are history. Current behavior is described by the module guides, the [architecture](Architecture) and the [engine contracts](Home#engine-contracts).

## Table of contents

- [Decision index](#decision-index)
- [Reading and maintenance](#reading-and-maintenance)

[Project overview](Project-overview) · [Documentation index](Home)

## Decision index

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](Decisions-0001-independent-2d-foundation) | Independent 2D engine and simulation modules | Historical; the repository boundary is now [0009](Decisions-0009-core-and-lab); the platform line amended by [0020](Decisions-0020-windows-supported-with-gcc-and-clang) |
| [0002](Decisions-0002-camera-driven-terrain) | Seeded procedural terrain residency | Historical; the terrain is application code in Kinetra-Lab ([0009](Decisions-0009-core-and-lab)) |
| [0003](Decisions-0003-sandbox-navigation-and-population) | Sandbox routes and player-active procedural agents | Historical; planner ownership superseded by [0008](Decisions-0008-public-engine-and-consumers) |
| [0004](Decisions-0004-sandbox-application-boundaries) | Separate sandbox session policy from input and rendering | Historical; the sandbox lives in Kinetra-Lab ([0009](Decisions-0009-core-and-lab)) |
| [0005](Decisions-0005-sandbox-agent-lifecycle) | Keep sandbox agent lifecycle state together | Historical; the sandbox lives in Kinetra-Lab ([0009](Decisions-0009-core-and-lab)) |
| [0006](Decisions-0006-variants-and-dotio-port) | Variants and Dotio boundaries | Historical; session ownership amended by [0008](Decisions-0008-public-engine-and-consumers) |
| [0007](Decisions-0007-module-tests-and-streamed-dotio) | Module tests and streamed Dotio world | Historical; Dotio lives in Kinetra-Lab ([0009](Decisions-0009-core-and-lab)) |
| [0008](Decisions-0008-public-engine-and-consumers) | Public engine mechanisms and independent consumers | Accepted; repository placement and packaging superseded by [0009](Decisions-0009-core-and-lab) |
| [0009](Decisions-0009-core-and-lab) | Separate core library from Lab consumers | Accepted; launcher ownership superseded by [0010](Decisions-0010-generic-launcher-in-core); what belongs in the core amended by [0019](Decisions-0019-mechanisms-without-game-rules) |
| [0010](Decisions-0010-generic-launcher-in-core) | Generic launcher in Kinetra | Accepted; amended by [0014](Decisions-0014-session-navigation-requests) |
| [0011](Decisions-0011-weighted-navigation-and-priority-steering) | Weighted navigation and priority steering | Accepted |
| [0012](Decisions-0012-traffic-admission) | Occupancy-aware traffic admission | Accepted |
| [0013](Decisions-0013-settings-overlay-in-kinetra) | Settings overlay in Kinetra, built from application rows | Accepted |
| [0014](Decisions-0014-session-navigation-requests) | Session navigation requests and configurable launcher bindings | Accepted; amends [0010](Decisions-0010-generic-launcher-in-core) |
| [0015](Decisions-0015-include-layout) | Include layout by layer and one directory rule | Accepted |
| [0016](Decisions-0016-predictive-passing) | Predictive passing shares geometry | Accepted; plan lifecycle amended by [0017](Decisions-0017-passing-coordinator) |
| [0017](Decisions-0017-passing-coordinator) | A passing coordinator for applications without factory rules | Accepted; amended by [0018](Decisions-0018-stall-remedies-in-the-engine) |
| [0018](Decisions-0018-stall-remedies-in-the-engine) | Stall detection and remedies in the engine, and i4sim on the passing coordinator | Accepted; amends [0017](Decisions-0017-passing-coordinator) |
| [0019](Decisions-0019-mechanisms-without-game-rules) | A mechanism without game rules lives in the engine, also with one consumer | Accepted; amends [0009](Decisions-0009-core-and-lab) |
| [0020](Decisions-0020-windows-supported-with-gcc-and-clang) | Windows is supported, and required CI builds it with GCC and Clang | Accepted; amends the platform line of [0001](Decisions-0001-independent-2d-foundation) |

*Reading the table:* 0001 to 0007 were written while the applications lived in this repository; their application rules now belong to Kinetra-Lab. [0009](Decisions-0009-core-and-lab) defines the current boundary between Kinetra and Lab, and [0019](Decisions-0019-mechanisms-without-game-rules) says which Lab code belongs on Kinetra's side of it.

## Reading and maintenance

- Read an ADR's status line and the decisions that supersede or amend it before applying it to current code.
- Write a new ADR with the `adr` skill when a decision is hard to reverse, surprising without context and the result of a real trade-off. Number it after the highest number here and add a row to the index in the same commit.
- When a new ADR replaces or amends an older one, update the older ADR's status line and its row here. Never rewrite the decision text of an older ADR: it records what was decided then.
