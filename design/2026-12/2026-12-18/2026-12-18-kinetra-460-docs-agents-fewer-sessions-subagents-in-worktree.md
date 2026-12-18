# docs(agents): fewer sessions, subagents in worktrees and a shared notes file (#432)

*Pull request [SMB-M87/Kinetra#460](https://github.com/SMB-M87/Kinetra/pull/460), merged 2026-12-18 from `docs/432-fewer-sessions`.*

## Problem

Every pull request in a sprint costs a session, and so does every step of a manager's task, every tester and every reviewer. A session pays a container, a setup, a build and the mandatory reading before it does anything: a form session that asked one question held 81k tokens of context and cost $0.19, and a one-line docs fix in a worker of its own costs several times that ([the user's ideas, 2026-12-18 13:47 UTC](https://github.com/SMB-M87/Kinetra/issues/428#issuecomment-7842318660)). A manager today starts a fresh session per step ([worker skill, how you manage](https://github.com/SMB-M87/Kinetra/blob/main/.agents/skills/worker/SKILL.md#how-you-manage)), so a three-step task pays four start-ups before its testers and reviewers.

The user asked on 2026-12-18 (#432) for: sessions only where they buy something (the orchestrator, one worker per pull request), subagents in git worktrees for the rest, and a local text file that a session and its subagents share. This pull request holds the plan and the changed skills.

```mermaid
flowchart LR
    subgraph Today
        O1[Orchestrator] --> M1[Manager]
        M1 -->|session| S1[Step 1]
        M1 -->|session| S2[Step 2]
        M1 -->|session| S3[Step 3]
    end
    subgraph After["After this pull request"]
        O2[Orchestrator] --> M2["Manager: one session"]
        M2 -->|"subagent, worktree"| A1[Step 1]
        M2 -->|"subagent, worktree"| A2[Step 2]
        M2 -->|"itself: under one start-up"| A3[Step 3]
        N[("notes file in .git")] <--> M2
        N <--> A1
        N <--> A2
    end
```

*Takeaway:* the manager's steps stop paying a session start-up each; what they learn travels through one local file instead of through briefs.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| 1. Session, subagent or yourself | **Yourself** when the task costs less than one start-up (about 80k tokens, $0.19): a few tool calls, one section of one file, nothing to isolate. **A subagent** for work inside one pull request's session that would grow its context: a manager's step, a measurement, a broad search, the writer of a wiki page. **A session** for each pull request the orchestrator delegates (a worker or a manager), and for a step that needs a context or a stall of its own (below). The rule goes into the worker skill as a short table with the reason per row. | The user's threshold ("when starting a session or subagent costs more"), with the start-up as the unit. A subagent also starts from an empty context, so it pays for itself only when its work would otherwise stay in the caller's context. |
| 2. A manager's steps | **One subagent per step, one at a time** (a step smaller than a start-up the manager does itself), each in its own worktree on the step's branch; the manager opens the step's pull request, merges a docs-only step, and starts the tester and reviewer sessions of a code step. A manager may start **at most two worker sessions** for steps that need their own context: a code step with CI rounds that would hold the manager, or two steps the plan marks independent that touch different files. | The cap decided with the user on 2026-12-18 ("at most two workers under it"). A subagent returns once; the manager stays subscribed to the step's pull request, so CI and review events wake the manager, which fixes small findings itself or starts a new subagent that reads the notes file. |
| 3. Worktrees | The session adds them itself: `git worktree add ../wt-<issue>-<step> -b <step branch> origin/main` (or the stack base), and the subagent's prompt names the path. A subagent that writes on the session's own branch while the session waits works in the checkout itself, without a worktree. The Agent tool's built-in `isolation: "worktree"` is not used. | The step's branch needs a name and a base the plan sets; the built-in one picks its own. |
| 4. The build tree | Each worktree builds in its own `build-<preset>` (CMake's `binaryDir` is `${sourceDir}/build-${presetName}`), warmed by the shared ccache with `CCACHE_BASEDIR` set to the directory that holds the checkout and its worktrees. | The issue says "share the worker's build tree"; a CMake build tree is bound to one source directory, so the closest is a shared compiler cache. This narrows the issue's wording, not its goal. |
| 5. The notes file | `$(git rev-parse --git-common-dir)/kinetra-notes/<repo>-<issue>.md`: inside `.git`, so untracked by construction, visible from every worktree, and never trips the stop hook. Four headings: *Paths*, *Commands that work*, *Tried and failed*, *Findings* (one dated entry per subagent, with its step). A subagent reads it first and appends before it returns; a prompt names the path and never pastes the content. | Sessions share no local files, so the file works between a session and its subagents. It dies with the container, which is right: what must outlive the session goes to GitHub (decision 6). |
| 6. What goes where | One table in the worker skill: the **notes file** (this container's working facts), the **issue** (task, goals), the **pull request** (plan, decisions, verification, *For the next worker*), the **sprint log** (sessions, cost, limits), **pitfalls** (lessons for any work). A fact is written once, in the first place that outlives its reader. | The issue's scope: "say in the skill what goes where". |
| 7. The cap | "Up to 3 active workers" becomes **up to 3 workstreams**: a manager, or a worker alone, with at most two worker sessions under it; testers, reviewers and subagents do not count. Changed in the orchestrate skill's step 0 and step 3, and in `docs/agents.md`. | Decided with the user on 2026-12-18 (#428). Step 9 of the orchestrate skill, its diagram's node included, is left to #433 (the manager's answer). |
| 8. Counting the cost | A step subagent's cost lands in its manager's totals, and a subagent's step merges without usage numbers. Cost per merged pull request of a manager task = the manager's last totals plus its testers' and reviewers', divided by the merged steps (`docs/github.md`). | `merge_pr.py` writes a block only from a session's numbers, and a subagent has none of its own; the ledger keeps the maximum per session, so the manager counts once. No code change. |
| 9. Testers and reviewers | Stay sessions, as today. The tester skill only learns to read and append the notes file when it runs as a subagent (its existing fallback). | Whether testing and review merge, run by risk or after the merge is #431's, which follows. |

### The user's ideas of 13:47 UTC

| Idea | Answer here |
| --- | --- |
| "Small tasks are picked up by the session above, when starting a session or subagent costs more" | **Workers and managers: yes**, decision 1, with one start-up as the threshold. **The orchestrator:** option (a) below is built as the default; (b) waits for the user. |
| "Agents use tokens only when really needed: a caveman skill" | #433's. Nothing here. |
| Test and review: one session, or after the merge | #431's. Decision 9 leaves both as sessions so #431 decides freely. |
| "Give workers smaller contexts" | #434's and #433's. A subagent's prompt here names a plan section and the notes file only, in line with it, and changes nothing at a session's start. |

### Questions for the user

Passed to the orchestrator by the manager; (a) is built as the default, and (b), if chosen, lands in a follow-up commit or #433.


1. **May the orchestrator do a small task itself?** Today it writes no product code, a small change gets its own worker, and Claude Code's auto-mode check refuses an orchestrator that pushes its own diff or starts a worker only to push it ([orchestrate, roles](https://github.com/SMB-M87/Kinetra/blob/main/.agents/skills/orchestrate/SKILL.md#0-roles)). That check lives in Claude Code, not in this repository, so a skill text cannot lift it. Options:
   - **(a) Keep the boundary; a small task rides along (recommended).** The orchestrator hands a small task of the same area to a worker that is already running, as an extra commit in that worker's pull request; the orchestrator closes the small issue at the merge, as it closes every issue but the worker's own. No start-up, no boundary change.
   - **(b) The orchestrator may make a docs-only change of one file itself.** Saves the most, but every push waits on the user's approval of a permission prompt, because the auto-mode check refuses it.

### Coordination, answered by the manager

- Step 9 of the orchestrate skill stays entirely with #433; step 0, step 3 and `docs/agents.md` change here.
- `Closes #432`: the proof run is the rest of this workstream (#431, #433, #434, #447), run by the new rule after this merge, its cost logged by the orchestrator.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The skills say when a subagent and when a session, with the reason | The worker skill's table (decision 1) and its manager section read as a step-by-step; a fresh reader can run a three-step task from it | Docs, read by the reviewer of the proof run |
| A task of several steps runs as one session with a subagent per step | The proof run after the merge: the rest of #428's workstream, its sessions counted from the sprint log | After the merge |
| Cost per merged pull request, before and after | The sprint log's figure for the last manager task with step sessions, next to the proof run's | After the merge |
| The notes file stays untracked and is shared by worktrees | `git worktree add` twice in a scratch clone, write the file from each, `git status --short` empty in all three | Docs (a shell check, recorded in Verification) |
| Links, tables of contents and copies hold | `python3 -B tools/check_docs.py`, `python3 -B -m unittest discover -s tools/tests`, `python3 tools/check_copies.py --base origin/main` | Docs |

**Files:** `.agents/skills/worker/SKILL.md` (a new section *Session, subagent or yourself* with decisions 1, 3–6 and the ride-along; *How you manage* rewritten with its diagram; a rule for a step subagent), `.agents/skills/orchestrate/SKILL.md` (roles, step 3: the ride-along and the workstream), `.agents/skills/orchestrate/brief-template.md` (the step prompt; the step brief stays for the two step sessions), `.agents/skills/tester/SKILL.md` (the notes file as a subagent), `.agents/skills/orchestrate/pitfalls.md` (the notes file lives in `.git`), the worker and orchestrate READMEs, `docs/agents.md` (who is who, the cap's node), `docs/github.md` (a manager's steps in the ledger). **Lab:** no change; `check_copies.py` finds no copy of a removed name.

## What and why

Closes #432

Fewer sessions: subagents in worktrees for a manager's steps and for work inside a pull request, a notes file that a session shares with its subagents, small tasks done by the session above, and the cap counted in workstreams.

## Verification

Docs level, on `3db8536`:

- `python3 -B tools/check_docs.py`: all links resolve in 59 Markdown files.
- `python3 -B -m unittest discover -s tools/tests`: OK.
- `python3 -B tools/check_copies.py --base origin/main`: 0 places name a removed name.
- The notes file: in a scratch clone with two worktrees, `git rev-parse --path-format=absolute --git-common-dir` gave the same `.git/kinetra-notes/Kinetra-432.md` from all three, each wrote to it, and `git status --short` stayed empty in each. Without `--path-format=absolute` the main checkout gets a relative `.git`, now a pitfall.

## Review notes

### For the next worker

- The first manager task under the new rule is the proof: note its cost per merged pull request in the sprint log next to the last manager task with step sessions.
- A worker's `get_session` shows no usage, so a manager cannot read its own totals; the orchestrator counts them at the manager's last merge.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnLzs7XtN2UE3crFwi) · [manager](https://claude.ai/code/session_01PNJvEkKeTFzjqGLVbB75mu)

Effort: 33.9k tokens written (≈ 52 pages) · 8.7M read · $3.17 at 2026-12 prices, 14:25 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnLzs7XtN2UE3crFwi","role":"worker","written":33920,"read":8671513,"usd":3.16746156,"model":"opus","at":"2026-12-18T14:25:59Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
