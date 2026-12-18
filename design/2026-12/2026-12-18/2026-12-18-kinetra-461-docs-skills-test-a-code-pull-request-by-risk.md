# docs(skills): test a code pull request by risk

*Pull request [SMB-M87/Kinetra#461](https://github.com/SMB-M87/Kinetra/pull/461), merged 2026-12-18 from `docs/431-test-by-risk`.*

## What and why

Closes #431

A code pull request is now tested and reviewed at a cost that fits its risk. Since 2026-12-17 every code pull request got a tester session and then a reviewer session (#401, #405), each a new container with its own build and the full mandatory reading; of the four deliveries since 13:20 UTC on 2026-12-18, testers ($5.58) and reviewers ($5.87) were 48% of the cost. The verification levels already say how much a change can break, so they now decide who checks it:

| Level of the pull request | Who tests and reviews |
| --- | --- |
| Docs | Nobody: the worker merges once CI is green, as before |
| Targeted | One fresh check subagent of the worker: it tests and then reviews in the worker's checkout and build tree, from the issue, the public contract and the notes file, never the worker's reasoning |
| Full | A tester session and then a reviewer session, as before |

Changed: the worker skill (merging by risk level, the `Risk level:` and `Check:` lines, the *Sessions* line), the tester skill (new section *Targeted: test, then review*), `pr-review`'s reviewer mode (the review half of a check), the orchestrate skill (*0. Roles* and *4. Plan, go, review*, with the sprint-log record by kind; step 9 untouched, it is #433's), the brief template (*The check prompt*), the tester pitfall, `docs/agents.md`, `docs/github.md`, and the READMEs. This builds on #432 and leaves step 9 and the rule kernel to #433 and the session start to #434.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the level comes from | In Lab, the `Level:` line of `python3 tools/verify/verify_impact.py` (`--base <branch below>` on a stack). In Kinetra, the verify skill's step-2 table over the changed paths, with the impact table's rows. Both leave out the row "last verification of a branch that changed code: Full", which says what to run before the push, not how risky the change is. The worker writes the level in the pull request's *Verification* as `Risk level: <level> (<source>)`. It may raise the level and never lowers it | The issue: nobody argues about the level. Without that exclusion every code branch would be Full, and the split would do nothing |
| What the Targeted check is | One subagent (`Agent`, in the foreground) that runs the tester skill's steps 1 to 5 and then reviews as `pr-review`'s reviewer mode says, at the code-review depth of its levels table. It is a new section of the tester skill, *Targeted: test, then review*, so no new skill is added. `pr-review`'s reviewer mode gets one paragraph on being that second half | One start instead of two, with no container, setup or build of its own. The rules already exist, so the subagent reads two sections and no new skill |
| Independence | The prompt holds only the arguments: pull request, branch, worktree (the worker's checkout), verify block and the notes file's path. From the notes file it reads *Paths* and *Commands that work*, not the worker's reasoning. The form goes in `brief-template.md` as *The check prompt* | The reason for #401: tests from whoever wrote the code approve it. A fresh subagent has an empty context, which is the same independence as a fresh session |
| Where it works | In the worker's checkout and `build-dev` tree. The worker waits and pushes nothing in the meantime. The subagent commits its tests (`test(<scope>): …`) after `git pull` and pushes them | No second build. The worker blocks anyway while a tester works (#401), so working in its checkout costs nothing extra |
| Order inside the check | Test first, then review the whole diff, tests included, on the same head. One run, one returned line: `checked <sha>: <n> tests, <k> fail; review: approve \| changes: …` | One pass sees the code together with its tests. The reviewer's check that tests can fail stays part of the review |
| Posts | One comment on the pull request that opens with `**Agent review**`: the tests (behavior and mutation for each) and then the review findings, classified as in `pr-review` step 6. The same findings, dated, go under *Findings* in the notes file. No inline threads | The issue asks for the findings on the pull request and in the notes file. One comment keeps the subagent's posting short |
| After the fixes | The worker fixes each finding in new commits and replies under the comment. Only a *blocking* point gets a second fresh subagent, with the same prompt plus "confirm the fixes since <sha>". Should-fix points and nits are closed by the worker's replies and a green CI | A blocking point needs eyes that did not write the fix. Paying a second start for a nit is what this issue removes |
| Raising the level | When the subagent sees a risk that the paths do not show (simulation behavior, timing, threads, a contract that changes without a header changing), it returns `raise to Full: <why>`, and the worker starts the two sessions | The paths underestimate a risky change. Raising is always allowed, and the subagent is where the code gets read closely |
| Merge and report | No change: the worker reports `CI green on <sha>, approved` and the orchestrator merges with `merge_pr.py`. The *Sessions* line names a tester only at Full; at Targeted it says `check: subagent of the worker` | Merging stays in one place, and a Targeted check has no session to link |
| Cost in the ledger and the sprint log | The subagent's cost is already in the worker's totals (`docs/github.md`, `with`). `merge_pr.py` has no `--with`, and this pull request stays Docs, so it does not add one; a follow-up issue on the roadmap does that. The worker writes `Check: Targeted, <k> tokens (Agent total), <n> findings` in *Review notes*, and the orchestrator logs it per pull request, with the testers' and reviewers' costs at Full, for the first ten pull requests of each kind | The issue's *Done when* asks for this in the sprint log. Changing a script would make this pull request Full |
| Full | No change: a tester session and then a reviewer session, with the current fallbacks (a subagent after about 20 and 10 minutes of silence) and the roles `tester` and `reviewer` (#430) | The issue's scope. Merging them is the user's question 1 below |
| Proof and closing | This pull request closes #431. The orchestrator posts the first Targeted and the first Full pull request that go through the new rules as a comment on #431, and the sprint log holds the record of ten of each for the retro of v0.3.0 | A docs-only pull request cannot run a code pull request through itself. The issue's out-of-scope section leaves the decision to the retro |
| Left to other issues | Step 9 of the orchestrate skill and the rule kernel (#433), the session start (#434), and dropping the tester (the retro of v0.3.0) | The brief's boundaries |

### Questions for the user

Built on the recommended answers; both wait on the user and are easy to change before the merge.

1. **At Full, one session that tests and then reviews, or two sessions as now?** Built on **A: two sessions, as now** (recommended). A Full change crosses modules, headers or the runtime, where a second independent reader found should-fix points in 2 of 4 deliveries; ten Full pull requests in the ledger decide it at the retro of v0.3.0. B would be one session that tests and reviews (saves about $1.50 to $3 per pull request, loses the second reader); C one tester session with a reviewer subagent inside it.
2. **Tests and review before the merge, or after it with a new worker on the fixes?** Built on **A: before the merge, as now**, at the risk-based depth above (recommended). The findings never reach `main`, and a fix costs a commit, not a start. B would move Targeted after the merge (a red `main` blocks everyone, each fix costs a worker's start); C would move every code pull request after the merge.

## Verification

Risk level: Docs (only Markdown under `.agents/` and `docs/`)

- `python3 -B tools/check_docs.py`: All links resolve in 59 Markdown files.
- `python3 -B -m unittest discover -s tools/tests`: Ran 356 tests, OK.
- `python3 tools/check_copies.py --base origin/main`: 0 places still name 0 removed names.
- `python3 tools/check_copies.py --base origin/main --term "every code pull request gets" --term "the tester only for a code pull request"`: 0 places; no page still says that every code pull request gets a tester session.
- Read-through: the worker, tester, pr-review and orchestrate skills and the brief template name the same returned line (`checked <sha>: <n> tests, <k> fail; review: approve | changes: …`, or `raise to Full: <why>`) and the same *Sessions* wording.
- Proof after the merge (*Done when*): the orchestrator posts the first Targeted and the first Full code pull request under the new rules as a comment on #431.

## Review notes

- Follow-up issue for the roadmap (not in this pull request): `merge_pr.py --with`, so the roles of subagents (`"with":["tester","reviewer"]` for a check) land in a worker's totals; until then the worker's *Review notes* carry `Check: Targeted, <k> tokens (Agent total), <n> findings`.
- The orchestrate README's sequence diagram had the orchestrator start the reviewer; it now shows the worker starting the check or the reviewer.

### For the next worker

- `tools/check_copies.py` pairs inline code spans of at most 80 characters; a longer span (the worker skill's `Sessions:` line) shifts the pairing, so a new code span on the same line can make an untouched name look removed. Quote such text instead of adding a span there.
- Read a skill by its `## ` headings and edit with exact-string replacements: the sections are long single-line bullets.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkKeTFzjqGLVbB75mu)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
