# feat(tools): wiki_publish.py for Kinetra-Lab

*Pull request [SMB-M87/Kinetra#533](https://github.com/SMB-M87/Kinetra/pull/533), merged 2026-12-19 from `docs/1054-wiki-publish-lab`.*

## What and why

Part of SMB-M87/Kinetra-Lab#1054, step 2 of its [plan](https://github.com/SMB-M87/Kinetra-Lab/issues/1054#issuecomment-7865522416): `wiki_publish.py` works for Kinetra-Lab. What stays on `main` is a list per repository, a branch page replaces a wiki-only page of the same name, and the docs-check template runs from Lab with Kinetra's tools under `external/Kinetra` and Kinetra's wiki as `--other-pages`.

## Decisions
- What stays on `main` is a list per repository (`STAYS`, keyed by `owner/name`, case-insensitive); everything else that is published moves. Kinetra's list reproduces today's split exactly; an unknown repository uses Kinetra's. Lab's list is choice 3; `CONTRIBUTING.md` moves in both (a short one stays on `main`, as in Kinetra).
- `check_docs.main_pages` passes the root's repository, so Lab's `main` keeps its release texts and cards as main pages.
- A page on the wiki branch replaces a wiki-only page of the same name (choice 5): overwritten in place, or the old file removed when the branch puts it in another folder; `Home` is never replaced. The sidebar's History section keeps the branch's History lines and adds the remaining wiki-only pages (it used to overwrite them).
- `export --other` defaults to the other of Kinetra and Kinetra-Lab (Kinetra unchanged).
- One template for both repositories: the workflow looks for `main/tools/check_docs.py`; without it (Lab) it uses `main/external/Kinetra/tools` (checkout with `submodules: true`), fetches Kinetra's `wiki` into the submodule, archives it to `other-pages` and passes `--other-pages other-pages` to both checks. Both checks name `main` as the root.

## Verification
- Risk level: Full (verify skill step 2, impact table row `tools`: `tools/**`)
- `python3 -B -m unittest discover -s tools/tests`: 551 tests OK (6 new in `DocsBranchTest`, 1 in `RepositoryTest`)
- `python3 -B tools/check_docs.py`: all links resolve in 26 Markdown files; `--wiki <origin/wiki archived>`: 63 pages clean
- `python3 -B tools/check_comments.py`: exit 0; `python3 -B tools/check_copies.py --base origin/main`: 0 places; `python3 -B tools/wiki_publish.py check`: exit 0
- Kinetra unchanged: `export` and `publish --repo SMB-M87/Kinetra --wiki <Kinetra wiki clone> --docs <origin/wiki> --other SMB-M87/Kinetra-Lab --dry-run` give identical output with origin/main's tools and this branch's (1 page written of 680); the exported workflow differs only by the new steps
- Documented forms (Kinetra wiki, Tools page): `wiki_publish.py publish --repo SMB-M87/Kinetra --wiki ../Kinetra.wiki --other SMB-M87/Kinetra-Lab --dry-run` and `wiki_publish.py export ../docs-pages && check_docs.py --wiki ../docs-pages`: run, same output as origin/main's tools (62 removed; 3 problems: both forms are stale since #473, not this change)
- Lab (7f7474d), dry run with this branch's tools: `wiki_publish.py export <out> --repo SMB-M87/Kinetra-Lab --root .`: 50 pages; with the 8 history logs copied into `<out>/history/`: `check_docs.py --wiki <out> --other-pages <Kinetra wiki> .`: 25 problems (9 dead links into Kinetra's wiki, 16 diagram/table baseline lines); `check_docs.py --pages <out> --other-pages <Kinetra wiki> .`: all links resolve in 68 files; `wiki_publish.py publish --repo SMB-M87/Kinetra-Lab --wiki <copy of Lab wiki abf7bdb> --docs <out> --root . --dry-run`: 59 written, 0 removed of 111; real run then again: 0 written; the 8 logs replaced, Review-lessons kept wiki-only
- The template's shell step run locally against Lab (submodule fetch and archive of Kinetra's wiki work; TOOLS/OTHER set) and against Kinetra (TOOLS=main/tools; both checks clean)
- No C++ changed: no build

## Review notes

### For the next worker
- Lab's wiki branch needs this workflow and Lab's submodule at a Kinetra `main` with steps 1 and 2: the pinned Kinetra's `check_docs.py` has no `--other-pages` and fails with a usage error. Bump the pointer before (or in) step 3.
- Export Lab with `--repo SMB-M87/Kinetra-Lab --root <lab>`; the 8 history logs are not exported: copy them from Lab's wiki into the branch's `history/` and list them under a `History` section in `_Sidebar.md`, or publish puts them at the root folder of their sidebar section.
- Lab's wiki branch check before baselining: 9 dead links into Kinetra's wiki (Agents, External, Home, I4sim x2, Releases-newcomer-test x2, Tools-progress) and 16 baseline lines (5 diagram size, Evo-findings xychart-beta, 10 table pages incl. 7 history logs).
- Kinetra's own `wiki` branch still carries the old `docs-check.yml`; it changes only when someone re-exports it to that branch (a `wiki` pull request), if wanted.

Check: Full, tester and reviewer sessions follow.

Sessions: [manager](https://claude.ai/code/session_01PNJvEmPxRycsePo9wkkfMs) · [orchestrator](https://claude.ai/code/session_01PNJvEow41bq5n3Wrq5J7Wv)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
