<!-- wiki_publish: sidebar -->
**[Home](Home)** · [Repository](https://github.com/SMB-M87/Kinetra) · [Issues](https://github.com/SMB-M87/Kinetra/issues)

<details open>
<summary><b>Overview</b> (2)</summary>

- [Kinetra](Project-overview)
- [Security policy](SECURITY)

</details>

<details open>
<summary><b>Modules</b> (1)</summary>

- [Fonts](Resources-fonts)

</details>

<details open>
<summary><b>Engine</b> (97)</summary>

- [Overview](Engine)
- [Architecture](Engine-architecture)
- [Overview](Engine-simulation)
- [Where to find a mechanism](Engine-simulation-map)
- [Routing a box around boxes](Engine-simulation-box-routes)
- [Planning in space and time](Engine-simulation-reservations)
- [Dividing work and finding deadlocks](Engine-simulation-fleet)
- [Searching a game](Engine-simulation-game-search)
- [Searching over several frames](Engine-simulation-game-search-slices)
- [Monte Carlo tree search](Engine-simulation-monte-carlo)
- [The pursuit game](Engine-simulation-pursuit)
- [Solving a game backwards](Engine-simulation-retrograde)
- [A body that must turn](Engine-simulation-heading)
- [Points near each other](Engine-simulation-neighbors)
- [Cells and chunks](Engine-simulation-cells)
- [Building a tick](Engine-simulation-tick)
- [Looking at a paused simulation](Engine-simulation-diagnostics)
- [Same seed, same run](Engine-simulation-determinism)
- [Scaling a scene](Engine-simulation-scaling)
- [Tolerances and exact signs](Engine-simulation-tolerances)
- [Rules and open points](Engine-simulation-rules)
- [Simulation tests](Engine-simulation-tests)
- [Overview](Engine-control)
- [Commands and answers](Engine-control-commands)
- [Connecting a run](Engine-control-connecting)
- [Run records and replay](Engine-control-records)
- [Playing many runs](Engine-control-episodes)
- [Changing and testing Control](Engine-control-tests)
- [Experiment](Engine-experiment)
- [Overview](Engine-math-physics)
- [Vectors, angles and aiming](Engine-math-physics-vectors)
- [Bodies](Engine-math-physics-bodies)
- [Bodies in a world](Engine-math-physics-world)
- [What happens in a step](Engine-math-physics-step)
- [Moving with time](Engine-math-physics-integration)
- [Contacts and sweeps](Engine-math-physics-contacts)
- [Moving boxes yourself](Engine-math-physics-box-moves)
- [Distance and time of impact](Engine-math-physics-shapes)
- [Finding what may touch](Engine-math-physics-broad-phase)
- [Overview](Engine-navigation)
- [Finding a route](Engine-navigation-planning)
- [Following a route](Engine-navigation-following)
- [Smoothing a route](Engine-navigation-smoothing)
- [Planning on a weighted grid](Engine-navigation-grids)
- [Steering to a target](Engine-navigation-steering)
- [The bounded escape](Engine-navigation-escape)
- [Why the escape has these rules](Engine-navigation-escape-faults)
- [Priority and tangent steering](Engine-navigation-priority)
- [Reciprocal avoidance](Engine-navigation-avoidance)
- [Guaranteed avoidance](Engine-navigation-guarantee)
- [Passing head-on](Engine-navigation-passing)
- [Noticing a stuck mover](Engine-navigation-stalls)
- [Who goes first](Engine-navigation-traffic)
- [Crowds, formations and flocks](Engine-navigation-crowds)
- [Moving the origin and saving](Engine-navigation-state)
- [Overview](Engine-runtime)
- [Opening, closing and the inside](Engine-runtime-lifecycle)
- [Drawing and reading frames back](Engine-runtime-drawing)
- [Keyboard, mouse and controller](Engine-runtime-input)
- [Letting the player open a file](Engine-runtime-file-dialog)
- [Scripted input](Engine-runtime-scripted-input)
- [Actions and bindings](Engine-runtime-actions)
- [Fingers and gestures](Engine-runtime-touch)
- [On-screen controls](Engine-runtime-touch-controls)
- [From frame time to ticks](Engine-runtime-clocks)
- [Pause, step and slow motion](Engine-runtime-time-control)
- [Frame times and pacing](Engine-runtime-pacing)
- [Sound](Engine-runtime-sound)
- [OpenGL ES and the web build](Engine-runtime-web)
- [Runtime and launcher: module](Engine-runtime-module)
- [Tests of the runtime, kit and launcher](Engine-runtime-module-tests)
- [Overview](Engine-launcher-overlays)
- [Sessions and their host](Engine-launcher-overlays-sessions)
- [The launcher's menu](Engine-launcher-overlays-menu)
- [The launcher's loop](Engine-launcher-overlays-loop)
- [Settings panel](Engine-launcher-overlays-settings)
- [Toolbar, shortcuts and panel layout](Engine-launcher-overlays-toolbar)
- [Debug menu](Engine-launcher-overlays-debug-menu)
- [Changing rows from a program](Engine-launcher-overlays-steering)
- [Debug layers](Engine-launcher-overlays-layers)
- [Agent inspector](Engine-launcher-overlays-inspector)
- [Overview](Engine-ui)
- [One frame of widgets](Engine-ui-frame)
- [Theme, calm mode and colors](Engine-ui-theme)
- [Motion and feedback](Engine-ui-motion)
- [Particles and effects](Engine-ui-particles)
- [Drawing panels and text](Engine-ui-drawing)
- [Layout, fingers and screen density](Engine-ui-sizing)
- [Panels a player moves](Engine-ui-moving)
- [Widgets](Engine-ui-widgets)
- [End screen](Engine-ui-end-screen)
- [Statistics, messages and errors](Engine-ui-messages)
- [Explain mode](Engine-ui-explain)
- [Camera and debug drawing](Engine-ui-camera)
- [Looking at the world at an angle](Engine-ui-camera-views)
- [Drawing the world at an angle](Engine-ui-camera-views-drawing)
- [Shared UI in GIFs](Engine-media)

</details>

<details>
<summary><b>Tools</b> (16)</summary>

- [Tools](Tools)
- [Testing and verification](Tools-testing)
- [Core tests](Tools-tests)
- [Checking the documentation](Tools-check-docs)
- [The small checks](Tools-checks)
- [Preparing a session](Tools-session)
- [The browser smoke test](Tools-web-smoke)
- [Generated icon, font and cards](Tools-generated)
- [CMake helpers](Tools-cmake)
- [Merging, and a red main](Tools-merge)
- [Keeping Lab in step](Tools-lab)
- [Writing the roadmap board](Tools-board)
- [Collecting the usage ledger](Tools-ledger)
- [Alerts, branches and discussions](Tools-github)
- [How the wiki is published](Tools-wiki)
- [Verification by impact: Kinetra's table](Tools-verify-impact)

</details>

<details open>
<summary><b>Way of working</b> (23)</summary>

- [Overview](Work)
- [One change](Work-workflow)
- [Roles](Work-roles)
- [Agent guide](Work-agent-guide)
- [How agents work here](Work-agents)
- [C++ and CMake conventions](Work-conventions)
- [Development and verification](Work-development)
- [Overview](Work-documentation)
- [Writing to teach](Work-documentation-writing)
- [Changing a wiki page](Work-documentation-wiki)
- [Templates for pages](Work-documentation-templates)
- [Explain cards](Work-documentation-cards)
- [Overview](Work-github)
- [Planning by version](Work-github-planning)
- [The roadmap board](Work-github-board)
- [What a cloud session reaches](Work-github-sessions)
- [Code scanning and Dependabot](Work-github-security)
- [Linking and templates](Work-github-linking)
- [The gate](Work-gate)
- [The automation](Work-automation)
- [Tokens, effort and limits](Work-usage)
- [Previews and releases](Work-releases)
- [Troubleshooting as an agent](Work-workbench)

</details>

<details>
<summary><b>Skills</b> (14)</summary>

- [All skills](Skills)
- [doc-module](Skill-doc-module) · [steps](Skill-doc-module-steps)
- [feature](Skill-feature) · [steps](Skill-feature-steps)
- [grilling](Skill-grilling) · [steps](Skill-grilling-steps)
- [orchestrate](Skill-orchestrate) · [steps](Skill-orchestrate-steps) · [brief-template](Skill-orchestrate-brief-template) · [pitfalls](Skill-orchestrate-pitfalls)
- [pr-feedback](Skill-pr-feedback) · [steps](Skill-pr-feedback-steps)
- [pr-review](Skill-pr-review) · [steps](Skill-pr-review-steps) · [checklist](Skill-pr-review-checklist)
- [refactor](Skill-refactor) · [steps](Skill-refactor-steps)
- [release-review](Skill-release-review) · [steps](Skill-release-review-steps)
- [roadmap](Skill-roadmap) · [steps](Skill-roadmap-steps)
- [tester](Skill-tester) · [steps](Skill-tester-steps)
- [verify](Skill-verify) · [steps](Skill-verify-steps)
- [worker](Skill-worker) · [steps](Skill-worker-steps)
- [writer](Skill-writer) · [steps](Skill-writer-steps)

</details>

<details>
<summary><b>Design documents</b> (328)</summary>

- [All design documents](Design-documents)
- [December 2026](Design-2026-12) (253)
- [November 2026](Design-2026-11) (75)

</details>

<details>
<summary><b>History</b> (2)</summary>

- [Review lessons](Review-lessons)
- [Usage](Usage)

</details>
