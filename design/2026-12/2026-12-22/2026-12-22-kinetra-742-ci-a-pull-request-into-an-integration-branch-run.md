# ci: a pull request into an integration branch runs the light checks only

*Pull request [SMB-M87/Kinetra#742](https://github.com/SMB-M87/Kinetra/pull/742), merged 2026-12-22 from `ci/741-light-ci-on-steps`.*

## Problem

Related pull requests merge onto an `integration/<concept>` branch so that CI runs once for all of them, but `ci.yml` started the full matrix on every pull request, whatever its base. On 2026-12-22 at 08:04 UTC Lab had 13 runs queued, the oldest for 34 minutes.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| What a pull request into `integration/*` (a *train step*) runs | `changes` (comment check, documentation links, actionlint when a workflow changed) and the gate; `linux`, `windows`, `web` and `lab` never start, also when `changes` fails | Decided with the user on 2026-12-22 (SMB-M87/Kinetra#741). Without the last part, a red light check would start the full matrix, as it does for a docs-only pull request |
| Where it is decided | The jobs' own `if`, on `github.event.pull_request.base.ref`; `skip_build` keeps meaning docs-only | A job's `if` does not depend on another job's output, and the two reasons to skip stay apart |
| The name of a train step's gate | `checks (train step)`, not `checks` | `main`'s ruleset requires `checks`. CI does not run on a change of base, so a train step moved to `main` (also by GitHub, when its integration branch is deleted) keeps its head without the required check, and GitHub reports it `blocked`. That stops who has no bypass; the ruleset lets a repository admin bypass it in a pull request, so for a session with that role the refusal of `merge_pr.py` is the lock |
| `merge_pr.py` | Into `integration/*` it needs one of the two gates on the head, into `main` it needs `checks`. For another base it refuses a head that has only `checks (train step)`, which is never docs-only; once `checks` is there, the old gate does not count | No ruleset covers `integration/*`, so the tool is the only guard there; a moved step must first get a run for its new base |
| A red `main` | Blocks a train step unless it is the repair or pointer-only; a docs-only step waits too | A step's skipped builds do not show that it is docs-only, and the issue asks that none is taken for one by accident |
| Runs of the train's pull request | No change: the concurrency group is per pull request and cancels the superseded run | Steps that merge while it is open do not pile up runs. The orchestrate skill now says to open it after the last step, which saves the cancelled ones too |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A train step starts no heavy job, whatever `changes` gives | `test_ci_train_step.py`, which evaluates the jobs' `if` | Python tests |
| Into `main`, a stack base and on a push: as before; docs-only as before | same | Python tests |
| The gate's name and verdict per kind | same, runs the gate's script | Python tests |
| `merge_pr.py`: step merges, red step or one without a gate refused, step moved to `main` refused before any write, allowed after a run for `main`, never docs-only | `TrainStep` in `test_merge_pr.py` | Python tests |
| The rule on GitHub | A throwaway pull request into `integration/ci-test`, then moved to `main` | GitHub |

## What and why

Closes #741

A pull request into `integration/*` now runs only the light checks; the builds and tests run once, on the train's pull request into `main`. The skills say what replaces CI on a step: the worker's local verification run, written with its commands and results in *Verification*, which the tester and the reviewer read as the build evidence.

A pointer-only pull request exists only in Lab, where `merge_pr.py` recognises it by its files; that path is unchanged. SMB-M87/Kinetra-Lab#1353 mirrors the workflow condition in Lab (SMB-M87/Kinetra-Lab#1352); until it merges, a Lab step still runs the full CI under `checks`.

The open integration branches get the new workflow by merging `main` in, after this merges.

## Verification

Risk level: Full (verify skill, step 2: `tools/*.py`).

| Command | Result |
| --- | --- |
| `python3 -B -m unittest discover -s tools/tests` | passed, 790 tests, 1 skipped |
| `actionlint -shellcheck= -pyflakes=` (1.7.12) | passed |
| `python3 -B tools/check_docs.py` | passed |
| `python3 -B tools/check_comments.py` | passed |
| `python3 tools/check_copies.py --base origin/main --term docs-only --term 'one CI run' --term skipped` | read; stale copies changed |
| C++ build | not run locally: no C++ or CMake changed; CI runs the full matrix on this pull request |
| The rule on GitHub, with the throwaway SMB-M87/Kinetra#743 (one line in `CMakeLists.txt`, head `df9196b3`, closed without a merge) | passed, see below |

On the throwaway, into `integration/ci-test`, [the CI run](https://github.com/SMB-M87/Kinetra/actions/runs/51009040288) skipped `linux`, `windows`, `web` and `lab`, and `changes` and `checks (train step)` passed. GitHub gave `mergeable_state: clean`, and `merge_pr.py --dry-run` (at `d381fa23`) said `would merge`. Moved to `main`, the same head gave `blocked`, and `merge_pr.py --dry-run` refused: `CI ran only the light checks of a train step on this head, not the builds; merge main into the branch and push`. The branches `integration/ci-test` and `ci/741-throwaway` still exist; a worker does not delete branches.

## Review notes

The tester found one gap, fixed: `merge_pr.py` merged a step before its gate had reported. The review found two places in the skills without the train step's exception, fixed; of its nits, `merge_pr.py` now also asks for `checks` into `main`. A `checks` that turned red before a pull request moved into `integration/*` still refuses until a push, which fails safe.

### For the next worker

- The wiki pages that must follow (the writer's work): *The gate that guards the main branch* (the glance diagram, "It passes in two cases only"), *Merging a pull request* (what the tool asks), the merge rule in the agent guide, *Roles*, *Skill-orchestrate* and *Skill-worker*. The merge rule's wording: "the required checks are green on the current head; for a train step, a pull request into `integration/*`, those are CI's light checks, and its local run in *Verification* is the build evidence"; and "while the issue `CI red on main` is open, only its repair, a docs-only (not a train step) and a pointer-only pull request merge".
- For those pages: `main`'s ruleset has an admin bypass for pull requests (`bypass_actors`, mode `pull_request`), so `blocked` does not stop an admin's merge call. Merge with `merge_pr.py` only.
- The condition for Lab's `ci.yml`: `!startsWith(github.event.pull_request.base.ref, 'integration/')` in each heavy job's `if`, and the gate's `name` exactly as here, because `merge_pr.py` reads `checks (train step)` in both repositories.

Sessions: [worker](https://claude.ai/code/session_01PNJvEkbTxkn2PuKoYgUBuR) · [tester](https://claude.ai/code/session_01PNJvEo5KKAMBmPowtfu6EL) · [reviewer](https://claude.ai/code/session_01PNJvEpnvtnNiATmW7Up1go) · [orchestrator](https://claude.ai/code/session_01PNJvEpdB1LV4hanqhgNeCW)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01PNJvEkbTxkn2PuKoYgUBuR

Effort: 39.6k tokens written (≈ 61 pages) · 15.3M read · $5.29 at 2026-12 prices, 09:02 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEkbTxkn2PuKoYgUBuR","role":"worker","written":39635,"read":15251401,"usd":5.29,"model":"opus","at":"2026-12-22T09:02:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
