# ci: mirror code-scanning alerts into issues

*Pull request [SMB-M87/Kinetra#348](https://github.com/SMB-M87/Kinetra/pull/348), merged 2026-12-11 from `ci/227-alert-mirror`.*

## Problem

Agent sessions get 403 on `code-scanning/alerts`, so a person has to relay each CodeQL alert (Kinetra#345's was). Both repositories run CodeQL through GitHub's default setup (`code-scanning/default-setup` reads `configured`, weekly, `actions,c-cpp,python`, checked on 2026-12-11 for both). This change mirrors each open code-scanning alert on `main` into an issue that a session can read and pick up like any other. `docs/github.md` still calls CodeQL "planned".

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the logic lives | `tools/alert_mirror.py` in Kinetra (stdlib only, `urllib`, like `project_sync.py`); Lab's workflow checks out Kinetra's `tools/` at the commit Lab records, as `discussion.yml` does | One copy of the logic, tested once; Lab passes `--exclude external/Kinetra/` |
| Triggers | `workflow_run` of default setup's `CodeQL` workflow (completed, `main`), `schedule` daily, `workflow_dispatch`; a pull request that changes the workflow or the tool runs it with `--dry-run` | Default setup's analysis is a dynamic workflow named `CodeQL`. `code_scanning_alert` was the first choice but is a webhook event, not a workflow trigger: GitHub rejected the file (fixed in 240f03a). Whether `workflow_run` fires for a dynamic workflow cannot be tried before the merge; each run syncs every alert of `main`, so the daily run covers it either way |
| Permissions | `security-events: read`, `issues: write`, and `contents: read` for the checkout of `tools/` | The brief's two, plus the one `actions/checkout` needs |
| Finding an issue | A hidden marker `<!-- code-scanning-alert: <number> <fingerprint> -->` in the body, matched over all issues (open and closed) with `area:ci` | Idempotent; never a second issue for one alert. A closed mirror issue whose alert opens again is reopened, not duplicated |
| Issue content | Title `Code scanning: <rule id> in <path>`; body: rule id and description, file and line, message, severity (security severity when present, else the rule's severity), link to the alert, and that dismissing stays with the user | Issue's decision comment 7614333029 |
| Labels and milestone | `area:ci` + `next` and the current version's milestone (the open milestone with the lowest `vX.Y.Z` title), set only when the issue is created | After creation the issue is the session's: the mirror never moves its state label or milestone |
| Updates | A fingerprint of what the body shows (rule, file, line, severity, message, ref) sits in the marker; the body is rewritten only when it changes, so edits stay until the alert moves; notes belong in comments | The issue stays true to the alert without overwriting what sessions write (review of 240f03a) |
| Closing | An open mirror issue whose alert is no longer open on `main` gets a comment with the alert's state (`fixed` or `dismissed`, with the reason) and is closed (`state_reason: completed` for fixed, `not_planned` for dismissed) | The issue's rule; the workflow never dismisses an alert |
| Left out | Alerts under vendored `third_party/` in both repositories, and `external/Kinetra/` in Lab; the log names each | Vendored code is not ours to fix (the orchestrator, 2026-12-11); Kinetra scans its own code |
| Concurrency | One group per repository, `cancel-in-progress: false` | Two runs never create the same issue twice |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| New alert makes one issue with the fields, labels and milestone | `test_alert_mirror.py` with a fixture of the alerts API response and a fake client | Unit |
| A second run changes nothing | Same, run twice, no writes | Unit |
| Fixed and dismissed alerts close their issue with a comment | Same | Unit |
| Reopened alert reopens its closed issue | Same | Unit |
| Excluded path makes no issue | Same, `--exclude external/Kinetra/` | Unit |
| Milestone choice | Lowest open `vX.Y.Z` | Unit |
| Workflow file is valid | YAML load; the pull request's own dry run of the workflow | Targeted |
| First real run | Happens on `main` after the merge (sessions get 403 on the alerts API); the worker starts it by `workflow_dispatch` and reads the run's log | Manual, after merge |

## What and why

Part of SMB-M87/Kinetra#227. Agent sessions cannot read code-scanning alerts (403), so a workflow mirrors each open alert on `main` into an issue they can pick up: `tools/alert_mirror.py`, its tests with a fixture of the alerts API's answer, `.github/workflows/alert-mirror.yml`, and the docs (`docs/github.md#code-scanning`, the Security row that still said CodeQL was "planned", the open point on blocking merges, `tools/README.md#alert_mirrorpy`). Kinetra-Lab's pull request follows once Lab's pointer includes this; it runs this tool with `--exclude external/Kinetra/` and closes the issue.

The first real run happens on `main`: sessions get 403 on the alerts API, so only the workflow's token reads it. This pull request's own run of the workflow is a dry run that does read it.

## Verification

- `code-scanning/default-setup` reads `configured` (weekly; `actions`, `c-cpp`, `python`) in both repositories, 2026-12-11.
- `python3 -B -m unittest discover -s tools/tests`: 217 tests OK, 16 of them new (`test_alert_mirror.py`: one issue per alert with its fields, labels and milestone; a second run writes nothing; dry run writes nothing; fixed, dismissed and vanished alerts close their issue; a reopened alert reopens it; a moved alert rewrites only the body; paging; excluded paths; lowest open version milestone).
- `python3 -B tools/check_docs.py`: all links resolve. `python3 -B tools/check_copies.py --base origin/main`: clean.
- Workflow: loads as YAML; `actionlint` is not available in the session. The pull request's dry run on GitHub ([run](https://github.com/SMB-M87/Kinetra/actions/runs/48756445610)) read the real alerts with the workflow's token: `would open an issue for alert #1: Code scanning: cpp/use-after-free in third_party/doctest/doctest/doctest.h`, `1 open alert(s) on refs/heads/main, 0 mirror issue(s), 1 write(s) planned`.
- No C++ changed, so no build.

## Review notes

- The mirror never dismisses an alert and never changes an issue's labels or milestone after creating it.
- Issues are found among those with `area:ci`; a session that removes that label from a mirror issue would make the next run open a second one. Documented as the marker's rule; say if a dedicated label is preferred.
- After the merge: start the workflow once by hand (`workflow_dispatch`) and read its log. The dry run on aea236f left out the only open alert, already judged a false positive in `third_party/doctest/README.md#code-scanning` (SMB-M87/Kinetra#345), so the user can dismiss it with that reason: `leave out alert #1 (cpp/use-after-free at third_party/doctest/doctest/doctest.h:8264): excluded path`, `0 open alert(s) on refs/heads/main, 0 mirror issue(s), 0 write(s) planned`.
- Check after the next CodeQL run on `main` that it started this workflow (`workflow_run` on a dynamic workflow is untried).

For the next worker:

- Lab's workflow copies this one, with Kinetra's `tools/` checked out at the commit Lab records (as Lab's `discussion.yml`), so Lab's pull request waits for the `lab-pointer` bump that includes this.
- `actionlint` cannot be installed in a session; rely on the pull request's dry run. A workflow file GitHub rejects shows only as a failed `push` run named after its path, with no jobs and no readable error.
- `code_scanning_alert` is not a workflow trigger.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoF7w6Uvyi2X6sTUVk) · [orchestrator](https://claude.ai/code/session_01PNJvEm8cxCuPspVsS5Vypb)

Effort: 60.6k tokens written (≈ 93 pages) · 16.6M read · $5.92 at 2026-12 prices, 09:52 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoF7w6Uvyi2X6sTUVk","role":"worker","written":60594,"read":16588831,"usd":5.92,"at":"2026-12-11T09:52:58Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
