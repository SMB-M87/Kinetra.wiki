# docs: the backlog in issues, the plan in the pull request, design pages per day in the wiki

*Pull request [SMB-M87/Kinetra#129](https://github.com/SMB-M87/Kinetra/pull/129), merged 2026-12-01 from `ccr-ed2aa283-6blyda`.*

## Problem

Keeping all documentation in the repository cost every change time and context. Every code branch needed a design document with an index row, which was moved to the wiki after the merge. Every backlog change needed a commit and often a pull request (`docs/roadmap.md`: 14 items here, 30 in Lab). The workflow page alone was 3,410 words and repeated rules from the agent guide and the skills.

Goals:
1. The backlog lives in GitHub issues, one per repository, by label.
2. A change's plan lives at the top of its pull request, and only for a design choice; after the merge the description becomes the change's page in the wiki.
3. The wiki's *Design documents* shows what happened per day, week and month: a page per day, week and month, plus an index. The ~170 older design documents move into their day folder.
4. Every rule is in one place, and the way-of-working pages are shorter.

Non-goals: trimming the module READMEs. That is phase 2, SMB-M87/Kinetra-Lab#242.

## Decisions

These were settled with the user in two rounds of forms:

| Decision | Choice | Why |
| --- | --- | --- |
| Backlog | GitHub Issues per repository, without a Project board; labels `now`, `next`, `later`, `idea`, `area:<name>`, `with-kinetra` / `with-lab` | The user's choice; no commits or pull requests for backlog work |
| Work in both repositories | One issue, where most of the work is, with the other part as a section | Recommended and chosen; no duplicate text that drifts |
| Design documents | The plan goes in the pull request; after the merge, the workflow copies the description of **every** merged pull request except the bots' to the wiki | The user's choice: the wiki holds the full history |
| When a plan is required | Only for a design choice (a new mechanism or public API, a boundary, a data format, real alternatives) | Recommended and chosen |
| Design indexes | A day page, an ISO week page and a month page, plus the main index; day folders `design/YYYY-MM/YYYY-MM-DD/` | The user's choice: no giant index |
| Sidebar | Main index plus the months | Recommended and chosen |
| Way-of-working docs | Merge and shorten: the agent guide holds the rules, the skills the steps, and the pages are short reference | Recommended and chosen |
| Phasing | Process now; README trimming as phase 2 | Recommended and chosen |

How it works: `wiki_history.sh` now runs four steps. `wiki_history.py move` handles only the `docs/wiki/` outbox; a dated page goes to its day folder. `wiki_design.py record` writes the pages for the pull requests. `wiki_publish.py publish` writes the current pages, the day, week and month indexes and the sidebar. Then the wiki is pushed. Pull requests are recorded from `SINCE` = 2026-12-01T11:00Z, the cutover. Page names are `YYYY-MM-DD-<repo>-<number>-<title>`.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| 2. Merged pull requests of people become pages; open, unmerged, bot and pre-cutover ones are skipped; reruns are idempotent; dry run | New `tools/tests/test_wiki_design.py` (4 cases) | Docs |
| 3. Day, week and month indexes, the index page, the sidebar months, ISO weeks across a year boundary | `test_design_indexes`, `test_layout`, `test_sidebar` in `test_wiki_publish.py` | Docs |
| 3. History pages move into day folders from the top or flat `design/`, and the hand-kept index is dropped | `test_history_moves_into_its_folders` in `test_wiki_history.py` | Docs |
| The outbox still moves and relinks, also old `docs/design/` links and links through a submodule | The rewritten `test_wiki_history.py` (8 cases) | Docs |
| 1–4. No link points at the removed files | `check_docs.py` in both repositories; `check_copies.py --term 'design document' --term 'roadmap.md'` | Docs |
| The real wikis | `wiki_history.sh --dry-run` for both repositories | Manual |

## What and why

This is phase 1 of the lean documentation decided on 2026-12-01. The roadmap is now issues: SMB-M87/Kinetra#121–#128 and SMB-M87/Kinetra-Lab#236–#265. Duplicate items were merged; the README trimming is SMB-M87/Kinetra-Lab#242. `docs/roadmap.md` and `docs/design/` are removed. The feature, roadmap, grilling, adr, pr-review, pr-feedback, refactor and doc-module skills follow the new rules.

Word counts, before → after:
- `docs/workflow.md`: 3,410 → 1,569
- `docs/documentation.md`: 2,256 → 1,894
- `docs/testing.md`: 2,531 → 2,232
- the skills: 15,200 → about 14,250
- `conventions.md` and `development.md` are unchanged: they are reference without overlap.

## Verification

- `python3 -B -m unittest discover -s tools/tests`: 24 tests OK.
- `python3 tools/check_docs.py`: all links resolve, including the wiki name check. Lab's check passes on its branch.
- `REPO=SMB-M87/Kinetra OTHER_REPO=SMB-M87/Kinetra-Lab bash tools/wiki_history.sh --dry-run`: 0 pages move, 0 pull requests are recorded (none merged since the cutover), and 45 pages would be written. *Design-guide* and *Roadmap* would be removed. Lab's dry run moves its two current designs through the outbox.
- The manual run of `record` and `publish` on a copy of Kinetra's wiki with `--since 2026-11-30` gave the index, month and day pages shown in the session. The sidebar showed *All design documents*, *December 2026 (7)* and *November 2026 (71)*.

## Review notes

- I reviewed the final diff. Two links found by `check_docs.py` were fixed: `#review-access` and `#6-review` now point at `#review`.
- A test fixture had named the real *Review-lessons* page; a relink would have rewritten it. Fixtures now use names dated 2000 and starting with `Fixture-`.
- Way-of-working goal: the target was about half. `workflow.md` was halved, and `documentation.md` and `testing.md` shrank. The total over those pages is about 20% less, not half, because `conventions.md` and `development.md` are reference without duplicates; I did not cut them blindly.
- GitHub's own *Pages* list in the wiki still shows every design page; the sidebar and the indexes are the overview.
- Merge before SMB-M87/Kinetra-Lab's pull request of the same branch, with a merge commit.

---
_Generated by [Claude Code](https://claude.ai/code)_
