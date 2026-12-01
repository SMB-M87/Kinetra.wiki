<!-- wiki_publish: docs/README.md -->
# Documentation

*Published from [`docs/README.md`](https://github.com/SMB-M87/Kinetra/blob/main/docs/README.md). Edit it there: this page is rewritten after every merge to `main`.*

Where each question about Kinetra is answered. Module guides explain the code they sit next to; the pages in this directory cover what spans modules: architecture, engine contracts, decisions, design documents and the way of working. All of them, with the finished design documents, can be read in the [wiki](https://github.com/SMB-M87/Kinetra/wiki), where this page is the home page; they are written here ([how](Documentation#the-wiki)).

## Table of contents

- [Modules](#modules)
- [Engine contracts](#engine-contracts)
- [Design and workflows](#design-and-workflows)
- [Applications](#applications)
- [Decisions](#decisions)

[Project overview](Project-overview)

Directory guides: [decisions](Decisions), [design](Design-guide), [media](Media).

## Modules

| Question | Authoritative page |
| --- | --- |
| What does the headless simulation contain, and how does it work? | [Simulation](Simulation) |
| How do the window, sessions, overlays and launcher work? | [Runtime and launcher](Runtime) |
| Which test suites exist, and how does the external consumer work? | [Core tests](Tests) |
| What exactly does one function promise? | The `///` summary in its header in [include/kinetra](https://github.com/SMB-M87/Kinetra/tree/main/include/kinetra) |
| What depends on what? Who owns objects? | [Architecture](Architecture) |

## Engine contracts

The detailed behavior of each subsystem: units, limits, edge cases and the reasons behind them.

| Question | Authoritative page |
| --- | --- |
| What are the geometry and physics contracts? | [Math and physics](Engine-math-physics) |
| How do pathfinding, steering, avoidance and traffic admission cooperate? | [Navigation](Engine-navigation) |
| How do window, input, rendering and timing work? | [Runtime](Engine-runtime) |
| How do sessions, the launcher and the overlays work? | [Launcher, sessions and overlays](Engine-launcher-overlays) |
| What do the launcher and the overlays look like, and when are their GIFs refreshed? | [Shared UI in GIFs](Media) |

## Design and workflows

| Question | Authoritative page |
| --- | --- |
| How does a change move from idea to commit? | [Workflow](Workflow) |
| How is C++ and CMake written here? | [Conventions](Conventions) |
| What do I test, and which checks does a change need? | [Testing](Testing) |
| How do I build with presets, set up clangd/clang-tidy, or run graphics or consumer checks? | [Development](Development) |
| What does CI check on a pull request? | [Testing: continuous integration](Testing#continuous-integration) |
| How are READMEs, diagrams and `///` comments written? | [Documentation guide](Documentation) |
| What is being changed now, and why? | The *Now* section of the [roadmap](Roadmap), and the design document its item links; the [design index](Design-guide) is for a search by topic |
| What is planned next, and which ideas are waiting? | [Roadmap](Roadmap) |
| What rules must agents follow? | [Agent guide](Agent-guide) and [agent skills](Skills) |
| Which mistakes did reviews find before? | The [review checklist](Skill-pr-review-checklist); its history in the [review lessons](https://github.com/SMB-M87/Kinetra/wiki/Review-lessons) |
| Which skill fits my situation, and what will it do? | [Skills overview](Skills) and each skill's README ([template](Documentation#skill-readme-template)) |
| Which development scripts exist? | [Tools](Tools) |

## Applications

Application behavior, concrete launcher registration and application tests are documented in [Kinetra-Lab](https://github.com/SMB-M87/Kinetra-Lab).

## Decisions

Why a boundary exists is recorded in an ADR. The [decision index](Decisions#decision-index) lists every ADR with its status and the decisions that superseded or amended it.
