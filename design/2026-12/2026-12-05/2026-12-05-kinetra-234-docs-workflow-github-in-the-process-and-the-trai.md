# docs(workflow): GitHub in the process and the trail of agent work

*Pull request [SMB-M87/Kinetra#234](https://github.com/SMB-M87/Kinetra/pull/234), merged 2026-12-05 from `ccr-efe99117-lhlbyg`.*

## Problem

Kinetra and Kinetra-Lab use GitHub for issues, pull requests, CI, the wiki and Lab's releases, but not for what else it offers: discussions, a Projects board, code scanning, Dependabot, private vulnerability reports, release provenance, Pages. Nothing written says how those parts relate across the two repositories, and the work of agents, who make most commits (132 of the last 184 in Kinetra), is only partly traceable: 14 of the last 30 commits carry no session link. The search command for issues in the agent guide and two skills misses `is:issue`, so the search API answers 422.

Goals: one page that says where each step of a change leaves its trace, how the two repositories link, and what agents can reach; rules that make agent work traceable; forms, template and policy for people in the browser; and every implementation step as an issue in the backlog's order. Non-goals: the workflows themselves (they are the issues below), and settings, which agents cannot change from their sessions (403).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Scope of this step | Docs and issues first: the process written down, every implementation an issue | The user: "eerst issues vastleggen en prioriteren, en de docs wijzigen, als fundering" |
| Place in the backlog | Block 2 of SMB-M87/Kinetra-Lab#505, after the videos | The user's choice; the agent proposed before the videos |
| Projects board | A view; the labels stay the source, a workflow fills the board (SMB-M87/Kinetra#229) | Agents cannot read a user's board from their sessions |
| Ideas | Stay issues with `idea` until agents have shown they can read and write discussions (SMB-M87/Kinetra#233) | The user: a place agents cannot reach makes no sense; the agent proposed discussions |
| Discussions | In both repositories, with linking rules for agents | The user's choice (the agent proposed Lab only), on the condition that agents know how items in both relate |
| Shared files | A copy in each repository | Agent's recommendation, accepted; no third repository |
| Settings | The user switches them on from a checklist (SMB-M87/Kinetra#226) | The user agreed to have them set now, but the session's proxy refuses settings writes |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every link and anchor resolves; the new page gets a free wiki name | `python3 tools/check_docs.py` | Docs |
| The new page lands in the wiki's *Way of working* | `WORKFLOW_PAGES` in `tools/wiki_publish.py`; `pytest tools/tests/test_wiki_publish.py` | Docs |
| The fixed search command works | The query run from this session | Docs |
| Every copy of a changed rule moved | `tools/check_copies.py --term 'search/issues'`, `git grep` | Docs |

## What and why

- **`docs/github.md`**, *GitHub in the process*: the trail of a change, what each GitHub part holds and how agents reach it (with its state: in use or planned, with the issue), linking rules across Kinetra and Lab, and the rules for tracing agent work.
- **Trace rules** in the agent guide (*Trace* under Git), the workflow's description template (*Sessions* at the end of *Review notes*), and `feature`, `pr-feedback`, `pr-review` and `roadmap`.
- **Discussions and backlog decisions in the rules**: the agent guide's *Discussions* rule (agents read discussions and post there only to link the issue or pull request a discussion led to); `roadmap` reads the discussions of both repositories in a brainstorm; `grilling` records a backlog decision in its issue with the date; `pr-review` checks the *Sessions* line; the documentation guide's *What goes where* names the new files.
- **Forms, template, community files**: `.github/ISSUE_TEMPLATE/` (*Idea*, *Bug*, *Work item*), `.github/pull_request_template.md`, `SECURITY.md`, and `CONTRIBUTING.md`, which only points to the rules and which GitHub shows next to the forms. Lab gets its own copies in SMB-M87/Kinetra-Lab#533.
- **Search fix**: `is:issue` in the three copies of the issue search.
- Issues opened for the implementation, in block 2 of SMB-M87/Kinetra-Lab#505: SMB-M87/Kinetra#226, #227, #228, #229, #230, #231, #232 (idea), #233, and SMB-M87/Kinetra-Lab#528, SMB-M87/Kinetra-Lab#529, SMB-M87/Kinetra-Lab#530, SMB-M87/Kinetra-Lab#531.

## Verification

- `python3 tools/check_docs.py`: all links resolve in 46 Markdown files.
- `python3 -m pytest -q tools/tests/test_wiki_publish.py`: 12 passed.
- `gh api -X GET search/issues -f q='repo:SMB-M87/Kinetra repo:SMB-M87/Kinetra-Lab is:issue github'`: answers; without `is:issue` it answers 422.
- `python3 tools/check_copies.py --term 'search/issues'`: every remaining hit has `is:issue`.

## Review notes

- My own review removed a rule I had written into the workflow's first step ("a request gets an issue first"): the user did not decide that, so the step now only asks the pull request to link where it came from.
- The first commit links `SECURITY.md`, which the second adds; the branch's head is consistent.
- The *Discussions* rule is the agent's proposal, not a decision of the user: answers to questions and announcements stay the user's unless the user asks the agent. SMB-M87/Kinetra-Lab#529 lets a workflow, not an agent, open release announcements.
- Lab's pull request records this branch and merges after it; `lab-pointer` moves Lab to the merge commit.

Sessions: https://claude.ai/code/session_01PNJvEmSpLWnnZdwiRrR3p3


---
_Generated by [Claude Code](https://claude.ai/code)_
