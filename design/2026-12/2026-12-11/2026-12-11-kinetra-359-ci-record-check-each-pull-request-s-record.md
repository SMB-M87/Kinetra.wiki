# ci(record): check each pull request's record

*Pull request [SMB-M87/Kinetra#359](https://github.com/SMB-M87/Kinetra/pull/359), merged 2026-12-11 from `ci/230-pr-check`.*

## Problem

Nothing checks the pull request description, the record of a change that becomes its wiki design page ([workflow](https://github.com/SMB-M87/Kinetra/blob/main/docs/workflow.md#the-pull-request-description)), nor whether agent commits link their session (16 of 30 commits on 2026-12-05 did, 14 did not). Goals: a PR whose description lacks a required section fails; agent commits without a session trailer are warned about; automation PRs (Dependabot, `chore/kinetra-pointer`, `chore/wiki-history`) pass untouched; an agent can run the same check locally. Non-goals: Lab's copy (a follow-up PR in Lab), changing the ruleset (the user's setting), checking the effort line.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the job runs | A workflow of its own, `.github/workflows/record.yml`, job `record`, on `pull_request` types `opened, edited, reopened, synchronize, ready_for_review`; concurrency per PR, cancel in progress | `edited` in `ci.yml` would restart the whole Linux and Windows build on every description edit, and `ci.yml`'s cancel-in-progress would cancel a running build |
| Required or not (the issue's open question) | Not added to the required `checks` and not required in the ruleset (orchestrator, 2026-12-11) | `merge_pr.py` already refuses a merge while any check run on the head (latest per name) is not success, so agent merges are blocked by a red `record` anyway. A required `record` would race `merge_pr.py`'s own body edit (placeholder → effort line), which starts a new `record` run right before the merge |
| What fails (docs-only pull requests too: `docs/github.md` asks no lighter sections of them) | `## What and why`, `## Verification` or `## Review notes` missing or empty; `## Problem` without non-empty `## Decisions` and `## Test plan`. Headings inside HTML comments and fenced code are ignored | the template opened in the browser has the headings but empty sections; an unfilled one should fail too |
| The effort line | Not checked; `Effort: counted by the orchestrator at the merge` and a full effort line both pass | `merge_pr.py` replaces the placeholder at the merge |
| What warns | Each commit with a `Co-Authored-By:` naming an agent (Claude/Anthropic, Copilot, Codex/OpenAI, Cursor, Devin, Gemini) and no `*-Session:` trailer; and agent commits with no `Sessions:` line in the description. As `::warning::` annotations and in the run's summary, exit 0 | the issue asks for a warning only; an agent whose tool adds no trailer names its session in the PR instead |
| What skips | Author `dependabot[bot]` or head `dependabot/…`; head `chore/kinetra-pointer` or `chore/wiki-history`. The job runs and passes with "skipped: <reason>" (logic in the script, tested) | Dependabot's #350 and SMB-M87/Kinetra-Lab#820 must stay green; the same list serves Lab's later copy |
| Inputs | `tools/check_record.py --event $GITHUB_EVENT_PATH` in CI (body, head ref, author, base and head sha from the payload; commits from `git log base..head` after a full-depth checkout); `--body <file> --range origin/main..HEAD` locally | no body passes through a shell or `${{ }}` expression, so no injection; one code path for CI and local runs |
| Permissions | `contents: read`, no secrets | runs on Dependabot and fork PRs alike |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Complete description passes, also with the effort placeholder or a filled effort line | `tools/tests/test_check_record.py` | unit |
| Each required section missing or empty fails, naming it | same | unit |
| `## Problem` without Decisions or Test plan fails; with both passes | same | unit |
| Headings inside comments and code fences do not count (the bare browser template fails) | same | unit |
| Agent commit without session trailer warns, with trailer does not, human commit does not; exit status stays 0 | same | unit |
| Dependabot, `chore/kinetra-pointer`, `chore/wiki-history` skip | same, with event payload fixtures | unit |
| Summary written to `$GITHUB_STEP_SUMMARY` when set | same | unit |
| The workflow runs on this PR and passes; the description of this PR passes locally | CI run, `python3 tools/check_record.py --body … --range origin/main..HEAD` | CI |

Docs: a `check_record.py` section in `tools/README.md`; `docs/github.md` (*Checked by CI* no longer planned, open points); a line in `docs/workflow.md` on running it before opening a PR; the workflow list in `docs/testing.md`.

## What and why

A pull request check, `Record / record`, that makes the record of each change complete before it merges: `tools/check_record.py` fails a description without its required sections and warns about agent commits that do not link their session. It runs on every pull request event including `edited`, in a workflow of its own so a description edit does not restart the build, and an agent runs the same script locally before opening a pull request. Kinetra-Lab's copy of the job follows in Lab after this merges.

Closes #230

## Verification

- `python3 -B -m unittest discover -s tools/tests`: 243 tests passed (26 new in `test_check_record.py`).
- `python3 -B tools/check_record.py --body <this description> --range origin/main..HEAD`: record complete, no warnings.
- `python3 -B tools/check_record.py --body <minimal body> --range origin/main~30..origin/main`: no commit warnings on the last 30 commits of `main`; one warning for the missing `Sessions:` line, as intended.
- `python3 -B tools/check_docs.py`: all links resolve; `python3 -B tools/check_copies.py --base origin/main`: nothing stale.
- `record.yml` parses as YAML; its first real run is on this pull request. Pending: Dependabot's open pull requests (#350, SMB-M87/Kinetra-Lab#820) are only checked by this run once they get a new event; the skip is covered by the unit tests.

## Review notes

- Not required on purpose: `merge_pr.py` edits the description (placeholder → effort line) right before it merges, which starts a new `record` run; as a required check that run could hold the merge. `merge_pr.py` already refuses a merge while any check run on the head (latest per name) is not success, so a red `record` stops agent merges anyway.
- The bare template from `.github/pull_request_template.md` fails only on its empty *Verification*: its *Review notes* holds `Sessions:` and its *Decisions* a table header, which count as text. Checking `Closes #<n>` was left out, since not every pull request closes an issue.
- Agent detection is by words in `Co-Authored-By:` (Claude, Anthropic, Copilot, Codex, OpenAI, Cursor, Devin, Gemini); any `*-Session:` trailer counts as the session link.
- The feature skill now names the local run (`.agents/skills/feature/SKILL.md`, step 4).

For the next worker: Lab's copy is a job calling `python3 -B external/Kinetra/tools/check_record.py --event "$GITHUB_EVENT_PATH"` after a checkout with `submodules: true` and `fetch-depth: 0`; the skip list already holds `chore/kinetra-pointer` and `chore/wiki-history`. Leave Lab's labs alone (SMB-M87/Kinetra-Lab#802).

Sessions: [worker](https://claude.ai/code/session_01PNJvEocP6qzqy6KGgYzoaB) · [orchestrator](https://claude.ai/code/session_01PNJvEmMcnan2K2PXfbr5Y9)
Effort: 35.7k tokens written (≈ 55 pages) · 6.1M read · $2.84 at 2026-12 prices, 13:38 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEocP6qzqy6KGgYzoaB","role":"worker","written":35743,"read":6104921,"usd":2.84,"at":"2026-12-11T13:38:00Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
