# docs(skills): a writer after every merge (#439)

*Pull request [SMB-M87/Kinetra#501](https://github.com/SMB-M87/Kinetra/pull/501), merged 2026-12-19 from `docs/439-writer`.*

## Problem

Code and its explanation live in two places since #436: `main` and the `wiki` branch. Until now every worker updated the pages itself (`feature` skill, step 4), which meant reading the 19 KB documentation guide in a context that also holds the code, on every later turn. #428 decided a writer per pull request: a subagent that reads the guide once, after the merge, and leaves with that reading.

## Decisions

Settled with the manager on 2026-12-19.

| Decision | Choice | Why |
| --- | --- | --- |
| D1. The writer's skill | A new `writer` skill; `doc-module` stays the deep pass for a new module or a page that only lists files, which the writer names as a follow-up | `doc-module` reads every header and `.cpp` of a module: right for a first page, far too wide for one pull request's delta |
| D2. Which pull requests | Every merged worker pull request against `main`; the writer's first step is the cheap exit `nothing to explain: <why>`. `effort` `low`, `medium` when the change adds a concept; it changes pages only, never code | Skill, tool and workflow changes have pages too (`Skill-<name>`, `Tools`), which go stale like module pages |
| D3. The trigger | The worker starts the writer (`Agent`, in the background) when its pull request's merge event wakes it, with a 20-minute timer; it posts `Writer: <line>, <k> tokens (Agent total)` on its pull request (usage block `"with":["writer"]`, #430) and reports `merged #<n>, writer done`, or `writer late on #<n>`. The orchestrator archives a worker only after that line | The worker holds the notes file and the change; a subagent pays no container; the comment is the issue's one line and the sprint log's measurement at once; at the merge the pages describe merged code |
| D4. A manager's steps | One writer per merged step, started by the manager | *Done when* counts merged pull requests; small wiki pull requests |
| D5. The writer's merge | `merge_pr.py` after `docs-check` finished, while the `wiki` branch has no required check (today: no ruleset); auto-merge once the user adds that check. The skill tells the two apart with `rules/branches/wiki` | A subagent cannot wait for events; auto-merge needs a required check to wait for |
| D6. The worker skill's budget | Trimmed, not raised: three lines the pitfalls and the kernel already hold (force-push, fetch and shas; stop hook; own code first; push before the reviewer) made room for the writer's bullet; 22005 of 22016 bytes | #433: a limit rises only with its measurement |

## What and why

Part of #439 (until the ten pull requests of *Done when* are counted): a writer subagent brings the wiki up to date after each merge, so a worker no longer reads the documentation guide.

- `.agents/skills/writer/SKILL.md`: the new skill: triage with a one-line exit, the pages by the guide's sections, `check_docs.py --wiki`, a pull request against `wiki` that it merges (D5).
- `worker/SKILL.md`: *The writer* bullet (D3), the docs-only merge and the manager's step merge start it (D4); trimmed (D6).
- `orchestrate/SKILL.md` step 6.1: archive after the writer's line; `brief-template.md`: *The writer prompt*.
- `feature/SKILL.md`: step 4 names what a reader must learn instead of editing pages; step 5.5 starts the writer.
- `doc-module/SKILL.md`: its description names it the deep pass the writer hands on.

**Step 2, Kinetra `wiki`:** the pages (`Skill-writer`, `Skills`, `Work-documentation` *Where a page lives*, `Work-workflow`, `Skill-worker`, `Skill-feature`) are the writer's first run, on this pull request after its merge.

**Step 3, follow-up for Lab (`with-lab`), not built here:** Lab gets the skill with the pointer. Still to do there: one writer for a change across both repositories opens a pull request in each docs branch with a changed page; Lab's `AGENTS.md` names its docs branch; Lab's orchestrator archives after the writer's line. Needs a Lab issue, which this session cannot open (Lab is not attached).

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Skills link and stay in budget | `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests` | Docs |
| No stale copy of a removed name | `python3 tools/check_copies.py --base origin/main` | Docs |
| The writer works end to end | Its first run on this pull request (step 2), then the ten pull requests of *Done when* | Proof |

## Verification

Risk level: Docs (verify skill, step 2: only `.agents/skills/**` changed).

- `python3 -B tools/check_docs.py`: all links resolve in 26 Markdown files; the budget holds.
- `python3 -B -m unittest discover -s tools/tests`: OK.
- `python3 tools/check_copies.py --base origin/main`: 3 hits, all intended (`doc-module` named by the writer; `git fetch` in the pitfalls and pr-review, where it now lives).

## Review notes

### For the next worker

- The worker skill has 11 bytes left under its budget: a line added there needs a trim.
- The `wiki` branch has no ruleset yet, so `docs-check` is not required there; the writer uses `merge_pr.py` until it is. `merge_pr.py` refuses a `wiki` pull request while `main` is red, since its docs-only exemption reads CI's `changes` job, which a `wiki` pull request does not run: the writer then returns `blocked`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkNkDzvkrDauUzqyov) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
