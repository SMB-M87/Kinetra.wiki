# docs: the wiki's structure checks: diagrams, table pages, themes

*Pull request [SMB-M87/Kinetra#480](https://github.com/SMB-M87/Kinetra/pull/480), merged 2026-12-18 from `docs/437-wiki-structure`.*

## Problem

The wiki is to be ergonomic and self-evident (#437): a page where a reader expects it, small diagrams that are right, few table pages, and themes in their own folder instead of a prefix on every title. Since #473 the explaining pages live on the `wiki` branch, flat (36 pages and `_Sidebar.md`); `wiki_publish.py publish` puts each in a wiki folder (`guides/`, `skills/`, `history/`, …) chosen by its sidebar section, and `check_docs.py --wiki` checks titles, unique names and links, nothing about diagrams or tables.

Measured on `origin/wiki` today (rough script, to be replaced by the real check): 53 Mermaid diagrams (42 flowcharts, 6 sequence, 4 state, 1 class). Flowchart node counts: median 8; 9 above 12 nodes (`Simulation` 50, `Runtime` 21, `Engine-navigation` 15, `Agents` 14 and 13, `Engine-runtime` 14, `Skills` 14, `Engine-math-physics` 13, `Workflow` 13), 3 above 15. Table pages (more than half table lines): `Home` (35 of 69), `Tests` (90 of 137).

## Decisions

Q1 and Q2 decided by the user (form, 2026-12-18 20:41 UTC); Q3–Q5 by the orchestrator (2026-12-18).

| Decision | Proposal | Why |
| --- | --- | --- |
| **Q1. Folder layout** — decided by the user, 2026-12-18 20:41 UTC | Folders on the `wiki` branch are the truth: `engine/` (Simulation, Control, Experiment, Runtime, Engine-*), `tools/` (Tools, Tests, Testing), `way-of-working/` (Agent guide, Agents, Workflow, Conventions, Development, Documentation, Github, Workbench, Contributing), `skills/` (Skills, Skill-*), each with an index page named after the folder's theme; `Home` at the root. `publish` keeps a page's branch folder instead of deriving it from the sidebar section (the first commit already reads pages from folders). Alternative: keep the branch flat and let the sidebar keep choosing the wiki folder | A page is edited where it is read; the folder and the theme are one fact, not two that must agree |
| **Q2. Unique page names** — decided by the user, 2026-12-18 20:41 UTC | A wiki's page names are one flat namespace, so a page in a theme folder is named `<Theme>-<page>` (`Evo-decisions`, `Skill-worker`), the folder's index `<Theme>`; `check_docs.py --wiki` enforces the prefix and the uniqueness it already checks. The prefix still shows in the page's title bar (GitHub takes the title from the file name), but the sidebar and the index pages show the short label (`Decisions` under a folded *Evo*). Alternative: short file names (`Decisions`) with only the uniqueness check, which breaks at the second lab with a `Decisions` page | The rule makes uniqueness structural; GitHub offers no way to hide the file name in the title |
| **Q3. Diagram size limit** — decided by the orchestrator, 2026-12-18 | 12 nodes for flowchart, state and class diagrams; 8 participants for a sequence diagram. At 12, 6 of 42 flowcharts fail today (the parser's count; the rough script said 9), and the one class diagram (18). A rule with its measurement: the v0.3.0 retro looks again | The user's "small diagrams"; 12 fits one screen without scrolling |
| **Q4. How the new checks gate** — decided by the orchestrator, 2026-12-18 | New checks fail the `docs-check` gate, except for the pages named in a baseline file on the `wiki` branch (`.docs-baseline`, one `page: check` per line), which may only shrink; the baseline is the list the two page issues work down. Alternative: warn only until the page issues are done | The gate holds for every new page at once, and the debt is a visible list, like Lab's math allowlist |
| **Q5. "A Mermaid diagram that parses"** — decided by the orchestrator, 2026-12-18 | Own Python parser in `check_docs.py` for the four kinds the wikis use (flowchart, sequence, state, class): syntax, node count, loose nodes; an unknown kind fails with "use one of these four"; a test per kind against diagrams GitHub is known to render. It cannot catch: Mermaid's full grammar (styles, `classDef`, click handlers, directives are skipped, not validated), label text that Mermaid's lexer rejects (unbalanced quotes inside labels aside), layout problems, or a diagram that parses but renders wrong. Alternative: real Mermaid (npm, with jsdom) in `docs-check.yml` only, which catches every syntax error but adds a Node toolchain to the gate | Own code before a library; the same parse gives the size and loose-node checks |
| Themes as data | The wiki branch holds `.docs-themes`, one line per folder: `<folder>: <prefix> <index page>` (`engine: Engine Engine`, `tools: Tools Tools`, `way-of-working: Work Work`, `skills: Skill Skills`). `--wiki` fails a page in a listed folder whose name is neither the index nor `<prefix>-…`, and a page in an unlisted folder | Lab's wiki has its own themes (a folder per lab), so the table is the branch's data, not Kinetra's code |
| Renamed pages keep their old address | A page whose name changes (such as `Workflow` → `Work-workflow`) leaves a stub under its old name in `moved/`, with its old headings, each linking to the new page and heading; the prefix rule skips `moved/`. `main`'s ~200 wiki links then move to the new names in their own pull request; the stubs stay for links from issues, pull requests and Lab | `main` and `wiki` check each other's links, so neither can rename first without stubs; GitHub wikis have no redirects |
| Table page | A page whose lines are more than half table rows fails with "draw it or split it" | The issue's rule; `Home` and `Tests` today |
| Loose node | A flowchart node on no edge fails, subgraph titles excepted | The issue's rule |
| The guide | The documentation guide gets a section: which diagram for which question, a screenshot where a picture explains faster (from the capture tool, on the `wiki` branch), a table only for a short lookup | The rules behind the checks, in one place |
| Lab | A follow-up step after Lab has its own wiki branch (Lab's part of #436): the same structure and checks come through `external/Kinetra`. Filed as an issue, not in these pull requests | Kinetra before Lab; Lab's tools are Kinetra's |

## Plan: steps and pull requests

1. **This pull request, on `main`:** the checks of Q3–Q5 (done), the theme and prefix rule from `.docs-themes`, `moved/` stubs skipped by it, `wiki_publish.py` keeping branch folders in `publish` and `export`, `agent_map.py` listing pages in folders; tests for each (`Part of #437`).
2. **A pull request against `wiki`:** the pages into theme folders under their new names with index pages, `moved/` stubs for every renamed page, `.docs-themes`, the folded sidebar with short labels, the guide's section on diagrams, screenshots and tables, and `.docs-baseline` with today's failures, which go into the two page issues (`Part of #437`).
3. **A pull request on `main`:** `main`'s wiki links to the new names (`Closes #437`).
4. **Lab:** SMB-M87/Kinetra-Lab#1054.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A page in a folder of `wiki` is published in that folder | `test_wiki_publish.py` (first commit) | Docs (tool tests) |
| A bad Mermaid block, a loose node, a 13-node flowchart, a 9-participant sequence, a table page fail with their advice | `test_check_docs.py` on fixture pages | Docs |
| A page in a theme folder without its prefix fails; a duplicate name fails | `test_check_docs.py` | Docs |
| A baselined failure passes; a baseline entry that no longer fails is reported as stale | `test_check_docs.py` | Docs |
| The agent map lists pages in folders | `test_agent_map.py` | Docs |
| The restructured `wiki` passes `--wiki` with its baseline; publish keeps every page name | `docs-check` on step 2; a publish dry run | Docs |

## What and why

Part of #437.

- `wiki_publish.py` reads pages from folders of the `wiki` branch (983f7fc).
- `check_docs.py --wiki` checks every Mermaid block with an own parser for flowchart, sequence, state and class diagrams, loose flowchart nodes, the size limits (12 nodes, 8 participants) and table pages; a shrink-only `.docs-baseline` (`page: check-id`) on the wiki branch holds today's failures, and a stale entry is reported (c6d07ec, 009daab). The checks run only with `--wiki`, so `main`'s own check stays green before the branch has its baseline.
- The parser reads all 53 diagrams on `origin/wiki` without a syntax error. It refuses `-->>` in a flowchart and `A@{ shape }` nodes, which no page uses.
- Today on `origin/wiki`: diagram-size 7 pages (Agents, Architecture's class diagram of 18, Engine-navigation, Engine-runtime, Runtime, Simulation, Skills), loose-node on Simulation (11 lines), table-page 2 (Home, Tests), mermaid-parse 0: 10 baseline entries for step 2.
- `--wiki` reads `.docs-themes`: a page in a listed folder is its index or `<prefix>-…`; an unlisted folder or a missing index fails; root pages, `_` pages and `moved/` stubs are exempt; no file, no rule (744322e).
- `publish --docs` keeps a page's folder from the wiki branch (banner `wiki:engine/X.md`); a page at the branch root still goes to its sidebar section's folder, so today's flat branch publishes as before. `export` stays flat: it writes only files that leave `main`, and `main` has none left.
- `agent_map.py` lists the branch's pages as `folder/Page`, skipping hidden folders, `_` pages and `moved/` (fd4085a).

## Verification

Risk level: Full (verify skill, step 2: `tools/*.py`).

- `python3 -B tools/check_docs.py`: all links resolve in 25 Markdown files.
- `python3 -B -m unittest discover -s tools/tests`: 444 tests, OK (with the tester's 11, 424332e, and the fixes 0098a91, 80293bc, 814a507).
- `python3 -B tools/check_docs.py --wiki <checkout of origin/wiki>`: 20 problems on 10 page/check pairs, as listed above (expected until step 2's baseline; no `.docs-themes` yet, so no theme problems).
- `python3 tools/check_copies.py --base origin/main`: exit 0.

## Review notes

Merges after #486, which put `.docs-baseline` on `wiki` (7870dec), so `docs-check` there stays green. Tester: 11 tests, 5 findings, fixed (0098a91; one test's line number corrected in 80293bc, accepted). Reviewer: two rounds, one should-fix (a lone `;` crashed the check) and the workflow's header, fixed in 814a507; approved.

### For the next worker

- The real parser counts 6 flowcharts above 12 nodes, not the rough script's 9; `Simulation` has a subgraph and a node both named `Geometry` (counted as the subgraph).
- The published wiki already has folders, chosen by the sidebar section (`SECTION[...].folder` in `wiki_publish.py`); the `wiki` branch is flat. Once a page sits in a folder on the branch, `publish --docs` keeps that folder instead.

**For step 2** (pages into theme folders, a pull request against `wiki`):

- Work from `git worktree add ../Kinetra-wiki origin/wiki`; check with `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` from `main` (with this pull request merged). The content and theme checks run only with `--wiki`.
- `.docs-baseline` is on `wiki` since #486 (7870dec), 10 entries; a line that stops failing is reported as stale, so a page fixed in step 2 also loses its line. Theme problems cannot be baselined.
- `.docs-themes` format: `<folder>: <prefix> <index page>`, e.g. `engine: Engine Engine`, `tools: Tools Tools`, `way-of-working: Work Work`, `skills: Skill Skills`. Pages in a listed folder must be the index or `<prefix>-…`; root pages (`Home`), `_` pages and `moved/` are exempt; the index counts only directly in its folder.
- Renaming breaks links both ways: `main` has about 200 wiki URLs (most to `Github`, `Agent-guide`, `Agents`, `Architecture`, `Testing`, `Workflow`, `Documentation`), and `docs-check` on `wiki` checks `main`'s links against the pages, so each renamed page needs a stub in `moved/<Old-name>.md` with the old page's headings, each linking to the new page and heading. Step 3 then moves `main`'s links.
- The 53 diagrams parse; the parser refuses `-->>` in a flowchart and `A@{ shape }` nodes. `Simulation` has a subgraph and a node both named `Geometry` (counted as the subgraph).
- `export` stays flat (it writes only files leaving `main`, none left); `agent_map.py` lists pages as `folder/Page` and skips `moved/`.
- Today's failures (the baseline) go into the two page issues, per the issue's *Done when*.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmaUi1sgTZRmD53soE) · [tester](https://claude.ai/code/session_01PNJvEmx6xK1Ma3YdJYnyQD) · [reviewer](https://claude.ai/code/session_01PNJvEoyC1ASndX5RZ281Qb) · [orchestrator](https://claude.ai/code/session_01PNJvEmn2Um17rgEjjg1Dc3)

Effort: 90.2k tokens written (≈ 139 pages) · 21.0M read · $8.03 at 2026-12 prices, 21:05 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmaUi1sgTZRmD53soE","role":"worker","written":90166,"read":21027955,"usd":8.03,"model":"opus","at":"2026-12-18T21:05:00Z"} -->

https://claude.ai/code/session_01PNJvEmaUi1sgTZRmD53soE

---
_Generated by [Claude Code](https://claude.ai/code)_
