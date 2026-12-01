<!-- wiki_publish: sidebar -->
**[Home](Home)** · [Repository](https://github.com/SMB-M87/Kinetra)

<details open>
<summary><b>Overview</b> (2)</summary>

- [Kinetra](Project-overview)
- [Roadmap](Roadmap)

</details>

<details open>
<summary><b>Modules and tools</b> (4)</summary>

- [Runtime and launcher](Runtime)
- [Simulation](Simulation)
- [Core tests](Tests)
- [Tools](Tools)

</details>

<details open>
<summary><b>Architecture and guides</b> (6)</summary>

- [Architecture](Architecture)
- [Launcher, sessions and overlays](Engine-launcher-overlays)
- [Math and physics](Engine-math-physics)
- [Navigation and steering](Engine-navigation)
- [Runtime and rendering](Engine-runtime)
- [Shared UI in GIFs](Media)

</details>

<details open>
<summary><b>Way of working</b> (6)</summary>

- [Agent guide](Agent-guide)
- [C++ and CMake conventions](Conventions)
- [Development and verification](Development)
- [Documentation guide](Documentation)
- [Testing and verification](Testing)
- [Development workflow](Workflow)

</details>

<details>
<summary><b>Skills</b> (10)</summary>

- [Agent skills](Skills)
- [adr](Skill-adr) · [steps](Skill-adr-steps)
- [doc-module](Skill-doc-module) · [steps](Skill-doc-module-steps)
- [feature](Skill-feature) · [steps](Skill-feature-steps)
- [grilling](Skill-grilling) · [steps](Skill-grilling-steps)
- [pr-feedback](Skill-pr-feedback) · [steps](Skill-pr-feedback-steps)
- [pr-review](Skill-pr-review) · [steps](Skill-pr-review-steps) · [checklist](Skill-pr-review-checklist)
- [refactor](Skill-refactor) · [steps](Skill-refactor-steps)
- [roadmap](Skill-roadmap) · [steps](Skill-roadmap-steps)
- [verify](Skill-verify) · [steps](Skill-verify-steps)

</details>

<details>
<summary><b>Decisions</b> (21)</summary>

- [Architecture decisions](Decisions)
- [0001: Independent 2D engine and simulation modules](Decisions-0001-independent-2d-foundation)
- [0002: Seeded procedural terrain residency](Decisions-0002-camera-driven-terrain)
- [0003: Sandbox routes and player-active procedural agents](Decisions-0003-sandbox-navigation-and-population)
- [0004: Separate sandbox session policy from input and rendering](Decisions-0004-sandbox-application-boundaries)
- [0005: Keep sandbox agent lifecycle state together](Decisions-0005-sandbox-agent-lifecycle)
- [0006: Variants and Dotio boundaries](Decisions-0006-variants-and-dotio-port)
- [0007: Module tests and streamed Dotio world](Decisions-0007-module-tests-and-streamed-dotio)
- [0008: Public engine mechanisms and independent consumers](Decisions-0008-public-engine-and-consumers)
- [0009: Separate core library from Lab consumers](Decisions-0009-core-and-lab)
- [0010: Generic launcher in Kinetra](Decisions-0010-generic-launcher-in-core)
- [0011: Weighted navigation and priority steering](Decisions-0011-weighted-navigation-and-priority-steering)
- [0012: Occupancy-aware traffic admission](Decisions-0012-traffic-admission)
- [0013: Settings overlay in Kinetra](Decisions-0013-settings-overlay-in-kinetra)
- [0014: Session navigation requests](Decisions-0014-session-navigation-requests)
- [0015: Include layout by layer](Decisions-0015-include-layout)
- [0016: Predictive passing shares geometry](Decisions-0016-predictive-passing)
- [0017: A passing coordinator for applications without factory rules](Decisions-0017-passing-coordinator)
- [0018: Stall detection and remedies in the engine, and i4sim on the passing coordinator](Decisions-0018-stall-remedies-in-the-engine)
- [0019: A mechanism without game rules lives in the engine, also with one consumer](Decisions-0019-mechanisms-without-game-rules)
- [0020: Windows is supported, and required CI builds it with GCC and Clang](Decisions-0020-windows-supported-with-gcc-and-clang)

</details>

<details>
<summary><b>Design documents</b> (60)</summary>

- [Lifecycle and template](Design-guide)
- [Index of finished documents](Design-documents)
- 2026-12-01 [All documentation in the wiki, the repository as its source](2026-12-01-docs-in-the-wiki)
- 2026-12-01 [Finished history to the wiki](2026-12-01-wiki-history)
- 2026-12-01 [Relinked code comments follow the formatter](2026-12-01-wiki-relink-format)
- 2026-11-30 [Refactor program, base step 1: the math sweep](2026-11-30-math-sweep)
- 2026-11-30 [Windows in the required CI, with GCC and Clang](2026-11-30-windows-ci)
- 2026-11-29 [i4sim hotspot 18: stall progress, and the movers only at an onset](2026-11-29-stall-progress)
- 2026-11-28 [Engine hotspots of a long i4sim run](2026-11-28-i4sim-engine-hotspots)
- 2026-11-28 [i4sim hotspot 12: body validation and small grids](2026-11-28-i4sim-hotspot-12)
- 2026-11-28 [i4sim hotspot 16: valid bodies for the stall detector](2026-11-28-stall-valid-bodies)
- 2026-11-28 [i4sim hotspot 14: valid bodies and steering diagnostics on demand](2026-11-28-valid-bodies)
- 2026-11-26 [CI image measured: a shorter mirror budget instead](2026-11-26-ci-image-measurement)
- 2026-11-26 [Frame read-back on Runtime](2026-11-26-frame-read-back)
- 2026-11-26 [Headless timing outside `runtime/`](2026-11-26-headless-timing)
- 2026-11-26 [Shared predictive passing](2026-11-26-shared-passing)
- 2026-11-24 [Codex session settings](2026-11-24-codex-session-settings)
- 2026-11-24 [Engine hotspots](2026-11-24-engine-hotspots)
- 2026-11-24 [Lab previews in the launcher](2026-11-24-launcher-images)
- 2026-11-24 [Raster route target](2026-11-24-raster-route-target)
- 2026-11-24 [Review access and merges by the author](2026-11-24-review-access-and-agent-merges)
- 2026-11-24 [Vec2 equality in place of component comparisons](2026-11-24-vec2-component-comparisons)
- 2026-11-23 [Automatic Lab pointer pull request](2026-11-23-automatic-lab-pointer)
- 2026-11-23 [CI Linux matrix](2026-11-23-ci-linux-matrix)
- 2026-11-23 [CI mirror time budget and the remaining time limits](2026-11-23-ci-mirror-time-budget)
- 2026-11-23 [CI fails fast on a stalled install](2026-11-23-ci-stalled-install)
- 2026-11-23 [Copies check](2026-11-23-copies-check)
- 2026-11-23 [Docs-only pull requests, one design document, and less to read](2026-11-23-docs-only-pull-requests)
- 2026-11-23 [Roadmap: the shared UI in GIFs, images in the launcher menu and a leaner cycle](2026-11-23-roadmap-media-labs-cycle)
- 2026-11-22 [Agent inspector overlay](2026-11-22-agent-inspector-overlay)
- 2026-11-22 [Every copy of a changed rule](2026-11-22-copies-rule)
- 2026-11-22 [Graphics tests in CI](2026-11-22-graphics-tests-in-ci)
- 2026-11-22 [Linux beyond Arch](2026-11-22-linux-beyond-arch)
- 2026-11-22 [Pointer-only pull requests](2026-11-22-pointer-only-prs)
- 2026-11-22 [Review depth by the kind of change](2026-11-22-pr-review-levels)
- 2026-11-22 [Review loop and merges by agents](2026-11-22-pr-review-loop)
- 2026-11-22 [Pull request review skill and review lessons](2026-11-22-pr-review-skill)
- 2026-11-22 [Roadmap decisions of 2026-11-22](2026-11-22-roadmap-decisions)
- 2026-11-22 [Skill READMEs](2026-11-22-skill-readmes)
- 2026-11-21 [CI falls back to current Arch packages](2026-11-21-ci-mirror-fallback)
- 2026-11-21 [Contact response tests](2026-11-21-contact-response-tests)
- 2026-11-21 [Roadmap as a backlog](2026-11-21-roadmap-backlog)
- 2026-11-21 [Roadmap priorities](2026-11-21-roadmap-priorities)
- 2026-11-21 [Stacked pull requests](2026-11-21-stacked-pull-requests)
- 2026-11-21 [Weighted grid search for a cell with a property](2026-11-21-weighted-grid-search)
- 2026-11-20 [Include layout](2026-11-20-include-layout)
- 2026-11-20 [Navigation rebuild validates before it changes state](2026-11-20-navigation-rebuild-validation)
- 2026-11-20 [Local verification runs only graphics](2026-11-20-verify-locally-graphics)
- 2026-11-19 [Border corner slide](2026-11-19-border-corner-slide)
- 2026-11-19 [Debug menu steppers](2026-11-19-debug-menu-steppers)
- 2026-11-19 [Debug workbench: tree menu, restyled overlays, Shift+Ctrl and frame pacing](2026-11-19-debug-workbench)
- 2026-11-19 [Documentation cleanup](2026-11-19-docs-cleanup)
- 2026-11-19 [Frame times and interpolation helpers](2026-11-19-frame-times)
- 2026-11-19 [README icon](2026-11-19-readme-icon)
- 2026-11-19 [Static window titles](2026-11-19-static-window-titles)
- 2026-11-19 [Window icon](2026-11-19-window-icon)
- 2026-11-18 [Development process and agent rules](2026-11-18-development-process)
- 2026-11-18 [Settings overlay, glyphs and session navigation](2026-11-18-overlay-glyphs-navigation)
- 2026-11-18 [Skill documentation](2026-11-18-skill-documentation)
- 2026-11-18 [Tooling and CI](2026-11-18-tooling-and-ci)

</details>

<details>
<summary><b>History</b> (1)</summary>

- [Review lessons](Review-lessons)

</details>
