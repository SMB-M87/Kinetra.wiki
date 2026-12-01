# docs: the ADRs move to the wiki; a decision lives in its pull request

*Pull request [SMB-M87/Kinetra#131](https://github.com/SMB-M87/Kinetra/pull/131), merged 2026-12-01 from `ccr-c4164fa0-y9ol3k`.*

## Problem

The design documents left the repository for the wiki, but the 20 ADRs and their index stayed in `docs/decisions/` as "current" documentation, published as a copy. Their own index already called them history: current behavior is in the guides, the architecture and the engine contracts. Keeping them in the repository cost a skill, an index and status lines to maintain, and a second place where a rule can live. Since 2026-12 every merged pull request becomes a wiki page with its description, so a decision in a pull request's *Decisions* already ends up in the wiki.

Goals: no ADRs in the repository; every rule that still held is in the current documentation; new decisions go into their pull request; links keep working. Non-goal: rewriting the decision text of the ADRs.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where a new decision goes | The *Decisions* of its pull request, which `wiki_design.py` records as a wiki page after the merge. A decision that sets a rule for later changes also goes into the architecture, the conventions or a contract page. The `adr` skill is removed. | Chosen by the user. A numbered ADR written to the outbox would need the wiki to pick a number, and its status could no longer be kept up to date. |
| Where the existing ADRs go in the wiki | Among the design documents: each as `YYYY-MM-DD-decision-NNNN-<topic>`, dated by the commit that added it, and the index as `2026-12-01-decision-index`. | Chosen by the user ("bij de design"). The outbox move files a dated page in `design/<month>/<day>/` and the design indexes list it with its status, so placing them needs no tool change. |
| Rules that still held | Written into `conventions.md` (a new *Engine or application* section from 0019, the include layout of 0015 was there already), `architecture.md` (what Kinetra and Lab own, from 0009 and 0010) and `development.md` (supported platforms, from 0020). 0011 to 0018 were already in the engine contracts. | A rule that agents and reviewers apply must be in the repository they read. |
| Links to an ADR | Kept where they explain *why*, pointed at the outbox page; the wiki-history run turns them into wiki URLs. | The mechanism the design documents used; no hand-written wiki URLs before the pages exist. |

```mermaid
flowchart LR
    ADR["docs/decisions/NNNN-topic.md"] -->|this pull request| Out["docs/wiki/YYYY-MM-DD-decision-NNNN-topic.md"]
    Out -->|wiki-history after the merge| Wiki["wiki design/YYYY-MM/YYYY-MM-DD/"]
    PR["pull request Decisions"] -->|wiki_design.py| Wiki
    PR -->|lasting rule| Docs["architecture, conventions, contracts"]
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every link resolves after the move; no page name clash | `tools/check_docs.py` | Docs |
| The publisher without a *Decisions* section | `python3 -m unittest discover -s tools/tests` | Docs |
| The 21 pages move into `design/`, links are relinked, the design index lists them | `tools/wiki_history.sh --dry-run` with both wikis, and a real `move` and `publish` on copies of the wiki and a worktree | Docs |
| No reference to `docs/decisions`, the `adr` skill or the decision index is left | grep in both repositories | Docs |
| Kinetra-Lab's links | SMB-M87/Kinetra-Lab#269 records this branch and passes its docs check | Docs |

## What and why

The ADRs and their index move to the wiki outbox as dated design pages; after the merge the wiki-history run puts them among the design documents and relinks every link to them. The rules that still held are now in the conventions, the architecture and the development guide. A decision is recorded in its pull request from now on: the `adr` skill is gone, and the agent guide, the workflow, the documentation guide and the `feature`, `grilling`, `doc-module` and `refactor` skills say so. The wiki publisher loses its *Decisions* section.

## Verification

- `python3 tools/check_docs.py`: all links resolve in 61 Markdown files.
- `python3 -m unittest discover -s tools/tests`: 24 tests OK.
- `REPO=SMB-M87/Kinetra OTHER_REPO=SMB-M87/Kinetra-Lab bash tools/wiki_history.sh --dry-run`: 21 pages would move; `docs/README.md`, `docs/architecture.md`, `docs/documentation.md`, both engine contract pages and `settings_view.h` would be relinked; the publisher would remove the 21 *Decisions* pages and the two `adr` skill pages.
- The same `move` and `publish` for real on a copy of the wiki and a worktree: the pages land in `design/2026-11/<day>/` and `design/2026-12/2026-12-01/`, the November index lists them with status *accepted*, links between them are wiki URLs, and `check_docs.py` passes on the result.
- No C++ behavior changes (one comment in `settings_view.h`), so no build.

## Review notes

- The wiki URLs of the ADRs change from `Decisions-NNNN-<topic>` to `YYYY-MM-DD-decision-NNNN-<topic>`. Only published pages linked the old names; history pages link pinned `github.com` URLs, which keep working.
- `2772c9e` removes two `.pyc` files an earlier commit of this branch added by mistake.
- SMB-M87/Kinetra-Lab#269 records this branch and merges after this one.

https://claude.ai/code/session_01PNJvEkn3gqH3wP9ZSrCNCh

---
_Generated by [Claude Code](https://claude.ai/code)_
