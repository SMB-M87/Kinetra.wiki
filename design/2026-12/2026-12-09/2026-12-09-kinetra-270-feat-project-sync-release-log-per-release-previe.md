# feat(project-sync): release log per release, previews included

*Pull request [SMB-M87/Kinetra#270](https://github.com/SMB-M87/Kinetra/pull/270), merged 2026-12-09 from `evo/268-release-log`.*

## Problem

Since 2026-12-09 every milestone of work ends in a public preview (v0.2.1, v0.2.2, …) while the milestone v0.3.0 stays open until the official tag (SMB-M87/Kinetra-Lab#699). The board's *Release log* groups by milestone and filters on `horizon:Released`, so it shows nothing of the previews.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Field type of *Release* | Single select, one option per published release, newest first by version | A table can group by a text field, but its groups then sort as text (v0.10.0 before v0.2.0) with no control. A single select groups in option order, which the workflow writes |
| Keeping values | New options are sent together with the existing ones and their ids; an option the board already has is never dropped | An option sent without its id is a new option, and its items would lose their value |
| Which release | The first release of Kinetra-Lab with `published_at` at or after the issue's `closed_at`; a prerelease is "<tag> (preview)"; drafts do not count | The user's decision on the issue: what reached users first |
| Who gets one | Issues the board holds (open, or closed with a milestone) that closed as `completed`; not planned, open and not-yet-released get none; an item whose issue left the plan loses it, as it loses Horizon | Same set as the rest of the board |
| Horizon | Unchanged: Released still means "in a version whose milestone is closed" | Orchestrator's note; the view just switches field |
| Token | `PROJECT_TOKEN`, as for the issues; no workflow change | Kinetra-Lab is public, so a classic token with scope `project` reads its releases |
| Order of a closed issue | Never set, changed or cleared by the sprint's list; only open sprint issues get places | The user's feedback of 2026-12-09: a re-ordered list rewrote the Order of done issues (Lab#648 → 52, #651 → 12) and shuffled Done |
| Dry run | Action lines `set the release of X to v0.2.0`, `Would create the field Release with the options …`, and a section *Release log* (per release, newest first, its issues) in every mode | The issue's "done when", and an agent reads the board from the log |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Drafts skipped, prerelease named "(preview)", first release after closing, none for open / not planned / unreleased | `ReleaseTest` | Unit |
| Options newest first by version (v0.10.0 before v0.9.3 (preview)) | `test_options_go_newest_first_by_version` | Unit |
| Set, change and clear; no releases given leaves Release alone | `ReleaseTest` plan tests | Unit |
| A sync makes the field, sets every Release, and a second run writes nothing | `test_sync_brings_the_board_in_step_and_a_second_run_writes_nothing` | Fake board |
| A new release adds an option and keeps the ids of the others; no item is written again | `test_a_new_release_adds_an_option_and_keeps_the_ids_of_the_others` | Fake board |
| A field Release that is no single select stops the run | `test_a_release_field_that_is_no_single_select_stops_the_run` | Fake board |
| A closed sprint issue keeps its Order when the list changes | `test_a_closed_sprint_issue_keeps_its_order_when_the_list_changes` | Unit |
| The real board: the Release of each closed issue of v0.2.0 | This PR's own `project-sync` dry run (the workflow runs on a PR that changes `tools/project_sync.py`) | Live, read-only |

## What and why

Closes #268

`tools/project_sync.py` gets the board field **Release**: each closed, completed issue of both repositories gets the first release of Kinetra-Lab published after it closed, previews included. `docs/github.md#the-board` describes the field, why the release log needs it, and the new *Release log* view; `tools/README.md#project_syncpy` the same in short. A closed issue now keeps its *Order*, and the docs say the sprint's list lives in Kinetra-Lab's milestone only.

**The user's step after the merge** (views have no API): on the board, set the view *Release log* to group by *Release* (the groups follow the option order, newest first) and filter `has:release`. Please check that filter when setting it; `-no:release` is the alternative if `has:` is not offered.

## Release video

None: the board is not part of the lab.

## Verification

- `python3 -B -m unittest discover -s tools/tests`: 118 tests OK.
- `python3 tools/check_docs.py`: all links resolve.
- The `project-sync` dry run of this PR: see its summary page for the *Release log* section.

## Review notes

- `Board` in the tests now keys option attributes on the field's name, so Release reuses the fake's Status/Horizon paths.
- When Lab has no published release, the field is not made (GitHub makes no single select without options).
- **For the next worker:** Lab's `release.yml` creates every `v*` release as official; a preview is only "(preview)" here if its release is marked prerelease. The Lab PR for this issue adds that for tags vX.Y.Z with Z ≠ 0.

Sessions: https://claude.ai/code/session_01X7aQDFg1SyDkmEqM686kaf

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01X7aQDFg1SyDkmEqM686kaf

---
_Effort (a token is about ¾ of a word; a page about 650 tokens): the worker session 37k written (≈ 57 pages), 8.8M read, $3.48 at 2026-12 prices, as measured at the merge, 22:05 UTC_
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDFg1SyDkmEqM686kaf","role":"worker","written":36934,"read":8849214,"usd":3.4772,"at":"2026-12-09T22:05:57Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
