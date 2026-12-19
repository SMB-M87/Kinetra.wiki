# docs(wiki): tools grouped with their flows and contracts, CI drawn (#440 step 12)

*Pull request [SMB-M87/Kinetra#516](https://github.com/SMB-M87/Kinetra/pull/516), merged 2026-12-19 from `docs/440-12-tools`.*

## What and why

Closes #440. Step 12 of 12, the last, of the [plan](https://github.com/SMB-M87/Kinetra/issues/440#issuecomment-7858425198): the tools. `Tools` was 25 sections of one script each; it is now four groups (docs and checks, generated assets with the CMake helpers, GitHub and process, wiki), each with one small flow that shows how its scripts work together, and every script's contracts from its 1,042 raw comments. `Tools-testing`'s *Continuous integration* now draws the CI path (`changes`, the builds, `checks`) and says why each job does what it does. Kinetra's raw material is gone from `raw/`: only Lab's part (`raw/comments/lab/`, `raw/names-lab.md`) is left, for SMB-M87/Kinetra-Lab#1003.

## Decisions

**Grouping.** The four groups of the plan, with `check_record.py` and `web_smoke.mjs` under docs and checks (they are checks of a pull request) and `cloud_setup.sh` under GitHub and process (it prepares a session). Every script heading stays `###` with its old text, so every `Tools#<script>` anchor that `main` and the wiki link still resolves (`check_docs.py --pages` passes). `format_changes.sh` and *CMake helpers* got sections of their own, and *Tests of the tools* holds what a tools suite guards beyond its script's contract (decision 3).

**Per raw file: what moved where, and what was dropped (term a)**

- `.github/workflows/ci.yml` (115) → `Tools-testing` *Continuous integration*: the `changes` decision and why it fails closed (`--no-renames`, the self-check of its own filter, status 0/1/doubt, empty `skip_build` is a full run), the Azure mirror and why, the 90-second bound and why the install has none, `Error-Mode=any`, the venv with system site packages, the `windows` matrix without fail-fast, Mesa's `opengl32.dll` and the negative test without it, the pinned Emscripten and its cache, the `lab` job's no-tests reason (17–20 min against 24 s), the cache-on-`main`-only reason (10 GB), the concurrency groups (#394) and `always()` in `checks`. Three steps the table lacked (`check_comments.py`, the font and cards `--check`) are added. Dropped: `sed` against `head`'s SIGPIPE, the container workspace path, the full-history fetch (shell plumbing).
- `alert-mirror`, `discussion`, `lab-pointer`, `project-sync`, `prune-branches`, `record`, `usage`, `wiki-history` `.yml` (126) → each script's section; the shared facts (one run at a time per group, dry run on a change, GitHub's 60-day stop of a scheduled run) once in *GitHub and process*. New: why project-sync skips label events (the #435 measurement), alert-mirror's CodeQL trigger, usage's no-secret reason and rebase on a lost race, wiki-history's `workflow_run` start from *Docs check* and why. Dropped: the git identity in the usage clone's config.
- `cmake/KinetraIcon`, `KinetraTesting`, `KinetraWarnings`, `KinetraWeb` (60) → *CMake helpers*: each function's signature and contract, why functions and cached paths (an embedding project's scope), why doctest's `PROPERTIES` are set after discovery, why `-Wsign-conversion` is named, the absolute icon path, the GLAD link flag.
- `tools/check_docs.py` (56) → *check_docs.py*: what runs on `main` and with `--wiki`, record pages and non-page addresses, the baseline (where, stale and repeated lines, what cannot be baselined), parser edges, themes, the anchor underscore rule, exit status. The diagram and theme rules link to `Work-documentation`, their one home.
- `tools/project_sync.py` (52) → *project_sync.py*: state label precedence, version sorting and horizons, Release from the milestone's version first (the page said only "first release after close"), the order's list-item and reference forms with their edge cases, what a write changes and leaves, the option ids and why, paced writes, the schema print of `check`.
- `tools/usage_ledger.py` (37), `tools/merge_pr.py`, `tools/lab_pointer.sh` (39), `tools/lab_ref.py`, `tools/prune_branches.py`, `tools/discussion.py`, `tools/alert_mirror.py`, `tools/check_record.py`, `tools/check_test_input.py`, `tools/check_copies.py`, `tools/agent_map.py` → their sections: budget guard and the mark, block filtering and model family, cost ordering; run ordering; the API commit and the 128 KiB argument limit, the token variables, forward-only `main`; Lab's own numbers; fork heads and case; the 60,000-character limit and the equality rule; the fingerprint hash; exit 2 and the section rules; the field list and exit 2; NUL and undecodable bytes; front matter, declaration parsing, `-z`.
- `tools/make_font.py` (37), `make_icon.py`, `make_cards.py` → their sections: each bake constant with its reason (32 px/em sharp to 2.5×, the spread, padding, flatness, the 2 % kerning cut and its 2,600 of 6,550 pairs), the cmap and cap-height fallbacks, the GPOS subtable rule and why (Nunito's `Yo`), the texel convention; supersampling, alpha, the `.ico` 0-means-256 and the check's decoder limits; the card id form and the fence rule.
- `tools/web_smoke.mjs` (53) → *web_smoke.mjs*: the audio resume check, the phone profile and slack, and the two-finger touch test (#478), which the page lacked entirely: three-frame limit, frame attribution, no emulated mouse, cancelled gestures, CPU ×4.
- `tools/cloud_setup.sh` (38), `wiki_history.sh` (37), `wiki_history.py`, `wiki_design.py`, `wiki_publish.py` (34), `format_changes.sh` → their sections: the hook writes no log; `wiki_history.sh`'s variables, waits, 100-PR window and failure rule; status-line forms, dated names as designs, tracked regular files only; `SINCE` and skipped branches; `DOCS_BRANCH` as the one place, links to `main` and why, banner and folder rules.
- `tools/tests/*` (21 files, 167) → *Tests of the tools*, one line per suite that guards more than its script (concurrency evaluator, impact table, workflow triggers, fixture dates, the HTTP layer, the stubbed cloud setup). Dropped: run instructions and fake-GitHub docstrings.
- `raw/names.md` (194 lines): every line was a "must" or "own" in a comment above; nothing extra. Deleted with the raw files; `raw/README.md` and `Work-documentation`'s raw paragraph now say that only Lab's part remains.
- Dropped everywhere: docstrings that restate a function (`Every page of a list.`, `GitHub refused a call.`), section dividers, `noqa` and `shellcheck` reasons.

**Added after the audit (term b).** Two sonnet subagents compared halves of the raw against every wiki page (106k and 120k tokens). Of their 41 points, 16 already stood on the pages and 14 went in: the venv's site packages, the anchor underscore rule, the 128 KiB argument limit, GitHub's single-select rule, the implied on-curve point, the `.ico` 0-means-256 and the decoder's limits, web_smoke's frame attribution and first-tap rule, the session's last model, the run ordering tie, dated names as designs, tracked regular files only, and the hook's missing log. The other 11 restate the code or the shell (SIGPIPE, `bash -c` for `timeout`, the workspace path, the full-history fetch, the clone's git identity, a pipe under `pipefail`, GitHub's `-1` anchors, an issue link that redirects, an empty `closes` entry) and were dropped.

**raw/ after this step (closing check 1).** `raw/comments/` holds only `lab/`, `raw/names.md` is gone, and `raw/` holds `README.md`, `comments/lab/` and `names-lab.md`: Kinetra-Lab's comments, the scope of SMB-M87/Kinetra-Lab#1003, not #440.

## Verification

Risk level: Docs (wiki pages only).

- `python3 -B tools/check_docs.py --wiki ../Kinetra-wiki` (from `main`): all links resolve in 58 wiki pages, no diagram, table or theme failure; `.docs-baseline` had no line of this step's pages.
- `python3 -B tools/check_docs.py --pages ../Kinetra-wiki .`: all links resolve in 26 Markdown files (every `Tools#…` and `Tools-testing#…` anchor `main` links is kept).
- `python3 -B tools/check_docs.py`: pass. `python3 -B -m unittest discover -s tools/tests`: 525 tests, OK.
- No line of either page over 1,000 characters outside tables. Table rows: `Tools` 6 of 340 non-empty lines, `Tools-testing` 25 of 152 (under a quarter, decision 6).
- Diagrams checked against the code:
  - `Tools` *wiki_history.py* (8 nodes) against `tools/wiki_history.sh` and `.github/workflows/wiki-history.yml`: the trigger now includes the passed *Docs check* on a push to `wiki` (`workflow_run`), the publish names `--docs`, and the pull request comes only when something moved (`[[ $move == true ]] || exit 0`, then `format_changes.sh`).
  - *Docs and checks* (6) against `check_docs.py`'s docstring and `tools/docs_branch/docs-check.yml` (`--wiki pages`, `--pages pages main`).
  - *Generated assets* (5) against the `linux` job's three `--check` steps.
  - *GitHub and process* (8) against the triggers of `record.yml`, `lab-pointer.yml`, `wiki-history.yml` and `project-sync.yml`.
  - `Tools-testing` CI flow (5) against `ci.yml`'s `needs:` and `if:` lines and the `changes` job's steps.
- Newcomer check (Agent, sonnet, wiki only): all three questions "answered", 3 tool calls, 83k tokens. Its first remark, that *Docs check*, `docs-check` and "the branch check" read as three names, is fixed in the third commit.

## Review notes

### For the next worker

- Rename candidates: none in this step, nor in #505–#515, so no rename issue is filed (decision 7). Missing picture: explain mode (#514), filed as a capture issue.
- A pull request against `wiki` runs no `ci.yml` (the branch holds only *Docs check*), so "CI green" here is *Docs check*.
- The audit subagents claimed 16 points missing that the pages already held; check each point against the page before adding it.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoHWHoc24wgWkYW46U) · [manager](https://claude.ai/code/session_01PNJvEpMWgUsgCkJQf8JQDg)

Effort: counted by the orchestrator at the merge

---
_Generated by [Claude Code](https://claude.ai/code)_
