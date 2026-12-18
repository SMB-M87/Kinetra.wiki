# docs: the explaining pages leave main for a wiki branch mirrored to the wiki

*Pull request [SMB-M87/Kinetra#473](https://github.com/SMB-M87/Kinetra/pull/473), merged 2026-12-18 from `docs/docs-branch`.*

## Problem

The wiki is to be the one source of explanation (#428), but its pages are generated from Markdown on `main`, and a cloud session cannot push to a wiki (HTTP 403). The explaining pages need a home outside `main` that takes a pull request and a docs check, from which a workflow mirrors to the wiki, while every file a build, a test or an agent's tool reads stays on `main`.

Inventory of `main` (60 tracked Markdown files):

- **Leaves `main`, 31:** `docs/*.md` (15, `docs/engine/*` and `docs/media/README.md` included), `src/{control,experiment,runtime,simulation}/README.md`, `tests/README.md`, `tools/README.md`, `.agents/README.md`, `.agents/skills/README.md` and the 11 skills' `README.md`, `CONTRIBUTING.md`'s explanation.
- **Stays, with its reader:**

| File | Reader |
| --- | --- |
| `AGENTS.md`, `.agents/budget.txt` | the agent at start; `check_docs.py` budget, `test_check_docs.py::test_repository_budget_holds` |
| `.agents/skills/*/SKILL.md` (11) | the skill loader; budget |
| `.agents/skills/pr-review/checklist.md`, `orchestrate/brief-template.md`, `orchestrate/pitfalls.md` | loaded from the checkout by the pr-review, feature, orchestrate, worker and tester skills; pitfalls is in the budget |
| `tools/verify/impact.md` | `test_impact_table.py`, `ci.yml` (`read_anyway`), the verify skill, Lab's `verify_impact.py` |
| card blocks (today in `docs/documentation.md`) | `make_cards.py --check` in `ci.yml`, `test_make_cards.py`; generates `kinetra_cards.h` |
| `docs/media/*.gif` | root `README.md` images; the wiki links them at `blob/main` |
| `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/*.yml` | `test_check_record.py`; `check_docs.py` form check |
| `README.md`, `SECURITY.md`, `CONTRIBUTING.md` (one paragraph and a link) | GitHub's community files |
| `include/{glad,KHR}/README.md`, `third_party/doctest/README.md`, `resources/fonts/README.md` | vendored or asset notes, never published |

`docs/agent-map.md` is generated and ignored; `agent_map.py` (SessionStart hook) reads every `*.md` of the checkout.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| The branch's name | `wiki` (decided with the user on 2026-12-18, form at 19:16 UTC; first `docs` at 19:00, which Git refused: a branch `docs` cannot exist beside `docs/<topic>` branches, and `docs/<topic>` stays the branch form) | Names what it feeds; no `wiki/*` branches exist. `prune_branches.py` never deletes it (it is ahead of `main` and protected). The name lives once, in `DOCS_BRANCH` in `tools/wiki_publish.py` |
| The branch's protection | A ruleset on `wiki`: a pull request required with no approvals (a worker merges its docs-only pull request as on `main`), the status check `docs-check` required, no force-push, no deletion. The user sets it by hand from the steps in [this comment](https://github.com/SMB-M87/Kinetra/pull/473#issuecomment-7850457002); no session touches the settings (decided with the user on 2026-12-18) | The pull request and the check are the reasons for the branch; a mirror of a branch anyone can push is the wiki again |
| Layout of the branch | The wiki's own: one `<Page>.md` per page under the names `wiki_publish.py` gives today (`Home`, `Engine-navigation`, `Skill-worker`, …), plus `_Sidebar.md` and a `.github/workflows/docs-check.yml`, nothing else; an orphan history | The mirror becomes a copy, every page keeps its name and its address, and a page is edited where it is read |
| Links | Between pages: wiki links (`[x](Engine-navigation)`). From a page to code or media: absolute `blob/main` links. From `main` to a page: `https://github.com/SMB-M87/Kinetra/wiki/<Page>` | One form per direction, each checkable |
| The mirror | `wiki-history.yml` also runs on push to `wiki`; `wiki_publish.py publish` takes pages from a checkout of `wiki` and keeps publishing the files that stay on `main` and were pages (`SKILL.md` as `Skill-<x>-steps`, checklist, impact table, `README.md` as `Project-overview`, `SECURITY.md`); banners say "Edit it by a pull request against `wiki`". The design pages from pull request descriptions and the usage ledger are untouched | The wiki shows every page it showed before |
| The docs check | `check_docs.py --wiki <dir>`: wiki links name an existing page, titles, unique page names, `blob/main` links name a file that exists on `main`. It runs in `docs-check.yml` on every pull request against `wiki`, which checks out `main`'s tools beside the pages. On `main` it checks what stays, and that a wiki URL names a page of `origin/wiki` | Same tool, two roots; no code on the docs branch beyond the one workflow GitHub needs there |
| Card blocks | Leave the explanation, stay on `main` as data: `tools/cards/<module>.md` with only the blocks (`make_cards.py` reads them; the card's source link points at the wiki page) | They are a build input; the guide's section on writing a card moves with the guide |
| How an agent reads | `git worktree add ../Kinetra-wikisrc origin/wiki` (or `git clone --depth 1` of the wiki); `agent_map.py` lists each page from `origin/wiki` by one line; the kernel's routing table points at pages by name | The agent map stays the entry point, and the pages are one fetch away |
| Order and pull requests | This pull request: the tools, the workflows, the kernel, the `feature` and `doc-module` skills, the removal from `main` and the links rewritten. Before it merges, the worker pushes the `wiki` branch, made by a one-time `wiki_publish.py export` from this branch, with the documentation guide's new section on where a page lives. Lab follows in its own pull request after this merge (Kinetra before Lab), with Lab's pages that explain Kinetra's rules linking to Kinetra's wiki | The branch must exist before the files leave `main`; Lab's tools come from `external/Kinetra` |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| `export` gives every page `publish` gave, same names | `test_wiki_publish.py`: export a fixture tree, compare page sets and sidebar | Docs (tool tests) |
| The mirror reads `wiki` and the staying files on `main`, keeps record pages | `test_wiki_publish.py`, `test_wiki_history.py` | Docs |
| A broken wiki link, a missing title, a duplicate page name, a `blob/main` link to a missing file fail | `test_check_docs.py` on a fixture wiki root | Docs |
| A wiki URL from `main` to a missing page fails | `test_check_docs.py` | Docs |
| Cards build from `tools/cards/`, header unchanged | `make_cards.py --check`, `test_make_cards.py` | Targeted |
| The agent map lists the pages | `test_agent_map.py` | Docs |
| The wiki keeps every page | Dry run of `wiki-history` on this pull request; diff of the page list against today's wiki | Docs |
| `main` holds no other explaining Markdown | `git ls-files '*.md'` against the list above | Docs |

## What and why

Part of #428. Closes #436.

The explaining pages (35 files: `docs/*.md`, the module READMEs, `tools/README.md`, the agent guide, the skills' READMEs) leave `main` for the orphan branch `wiki` (pushed, 6260d64), in the wiki's own layout under the page names the wiki already has. `main` keeps 25 Markdown files, the "stays" list above; every link from `main` to a moved page now points at `https://github.com/SMB-M87/Kinetra/wiki/<Page>`.

- `wiki_publish.py`: `export` (main → wiki layout, plus the `docs-check` workflow from `tools/docs_branch/docs-check.yml`), `publish --docs <checkout>` (pages from `wiki`, the staying pages from `main`, same 57 files), `DOCS_BRANCH = "wiki"` in one place.
- `wiki-history.yml` runs on push to `main`, and after a successful *Docs check* `push` run on `wiki` (`workflow_run`, since a push to `wiki` cannot start a workflow that lives on `main`); it passes the `wiki` checkout when the branch exists; design pages and the ledger are untouched.
- The two branches check each other: CI on `main` fetches `origin/wiki`, checks every wiki URL's page and heading against it (failing when the ref is missing) and checks its pages' `blob/main` links; *Docs check* on `wiki` runs `--wiki` and `--pages` on `main`'s links.
- `check_docs.py --wiki <dir>` checks a page tree; on `main` it checks wiki URLs against `origin/wiki`.
- `make_cards.py` reads card blocks from `tools/cards/` (main had none beyond the guide's example; the header is unchanged).
- `agent_map.py` lists the pages of `origin/wiki`.
- The kernel, the `feature` and `doc-module` skills and the documentation guide say where a page lives and how it changes.

**Ride-along:** a review check, "when a lab's default world changes, keep a smoke or web run on every path the old default covered" (from the review of SMB-M87/Kinetra-Lab#1034), asked by the user on 2026-12-18.

**After the merge:** re-run the failed jobs of the last *Docs check* run on `wiki` (Actions → *Docs check* → the run → *Re-run failed jobs*; it failed because `main` had no `--wiki` yet, and a manual run cannot be offered off the default branch), then the user sets the ruleset by hand: Settings → Rules → New branch ruleset; name `wiki`, Active, no bypass; target `wiki`; Restrict deletions, Block force pushes, Require a pull request (0 approvals), Require status checks (`docs-check`); Create. Full steps in [the comment](https://github.com/SMB-M87/Kinetra/pull/473#issuecomment-7850457002). Lab follows in its own pull request.

## Verification

Risk level: Full (verify skill, step 2: `tools/*.py`).

- `python3 -B tools/check_docs.py`: all links resolve in 25 Markdown files (with `origin/wiki` fetched).
- `python3 -B tools/check_docs.py --wiki <checkout of origin/wiki>`: passes.
- `python3 -B -m unittest discover -s tools/tests`: 406 tests, OK (with the tester's 7, 797675b, and the review fixes).
- `CI=1 python3 -B tools/check_docs.py` with `origin/wiki` fetched; `check_docs.py --pages <wiki checkout>`: pass.
- `python3 tools/make_cards.py --check`: header matches 0 cards.
- `python3 tools/check_copies.py --base origin/main`: exit 0.
- C++ files changed in comments only: clang-format 23 `--dry-run --Werror` clean; the 7 affected test targets of the impact table built and passed (159/159).
- `wiki_publish.py publish --docs <wiki checkout>`: the same 57 files the wiki has today.
- The `wiki-history` dry run: in this pull request's CI.

## Review notes

The decisions changed course twice on the branch's name: `docs` (19:00 UTC) could not be pushed beside the `docs/<topic>` branches, so the user chose `wiki` (19:16, confirmed 19:26). A hold that followed came after the `wiki` branch and dd361fd were already pushed; the user kept both.

### For the next worker

- Git cannot hold a branch `X` beside branches `X/*`: name a long-lived branch after no `<type>` of the branch rule.
- The step that rewrote links also rewrote a file pattern in the verify skill's table into a URL (fixed in 788fef8): after a bulk relink, grep for URLs inside code spans.
- The feature skill (6138/6144 B) and the worker skill (22001/22016 B) are at their budgets.

Sessions: [worker](https://claude.ai/code/session_01PNJvEpiT1HALntSNfFm2bz) · [tester](https://claude.ai/code/session_01PNJvEnbKqEu2zunbUdpxqX) · [orchestrator](https://claude.ai/code/session_01PNJvEmn2Um17rgEjjg1Dc3)

Effort: 200.9k tokens written (≈ 309 pages) · 57.8M read · $20.72 at 2026-12 prices, 20:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpiT1HALntSNfFm2bz","role":"worker","written":200941,"read":57800867,"usd":20.71954592,"model":"opus","at":"2026-12-18T20:25:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
