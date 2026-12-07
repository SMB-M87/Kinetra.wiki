# Show the sprint's order on the roadmap board

*Pull request [SMB-M87/Kinetra#247](https://github.com/SMB-M87/Kinetra/pull/247), merged 2026-12-07 from `ccr-b0337612-fhch69`.*

## Problem

The order in which an agent picks up the sprint's issues lives only in the description of the sprint's milestone (SMB-M87/Kinetra-Lab milestone `v0.3.0`). The *Sprint* view of the [Kinetra roadmap](https://github.com/users/SMB-M87/projects/8) board shows its columns in whatever order GitHub keeps, so the user cannot see on the board what comes next. The view also shows the columns Idea and Later, which are always empty there: a sprint issue is shaped (`next` or `now`, docs/github.md#planning-by-version).

Goal: the board carries the sprint's order as a field that the *Sprint* view sorts by, kept in step by `project-sync` from the milestone's description, which stays the source. Non-goals: changing views from code (no API makes or changes a view), ordering the next version or the backlog.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the order is shown | A number field *Order* on the board, written by `project_sync.py`; the user sorts the *Sprint* view by it once | Agreed with the user on 2026-12-07. Like *Status* and *Horizon*, the board only shows what an issue or milestone holds |
| What gives the order | The issue references in the list items (`1. …`, `- …`) of the sprint milestone's description, in the order they are named; `#n` is the milestone's own repository, `owner/name#n` the other | The description already holds the order in that form; a reference in a paragraph (such as an issue that moved to v0.4.0) must take no place |
| Sprint issues the list does not name | They follow the listed ones, oldest first | The rule the `roadmap` skill already picks by: where nothing orders two issues, the oldest comes first |
| Issues outside the sprint | No order; a value left from an earlier sprint is cleared | The field only means "place in the version in the making" |
| When it runs | Also on a milestone event in Kinetra (created, edited, closed, opened, deleted); Lab's milestones are caught up by the hourly run | Editing the order is a milestone edit, which raises no issue event |
| Idea and Later columns | Hidden in the *Sprint* view by hand; the labels and the Status options stay | The labels are the state model and the *Backlog* view sorts by Status |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Only list items count; links and anchors are no references | `OrderTest.test_list_items_name_the_order_and_a_paragraph_does_not`, `test_a_link_or_an_anchor_is_no_reference` | Unit |
| Listed first, the rest oldest first, other versions none | `OrderTest.test_listed_issues_come_first_and_the_rest_of_the_sprint_follows_oldest_first`, `test_without_a_sprint_nothing_has_an_order` | Unit |
| An order is set, changed and cleared, also for an item closed outside the versions | `OrderTest.test_an_order_is_set_changed_and_cleared`, `PlanTest.test_an_item_whose_issue_closed_outside_the_versions_becomes_done_without_a_horizon` | Unit |
| The run creates the field, writes the order, a second run writes nothing; a field of another type stops it | `RunTest.test_sync_creates_the_order_field_when_the_board_lacks_it`, `test_sync_brings_the_board_in_step_and_a_second_run_writes_nothing`, `test_an_order_field_that_is_no_number_stops_the_run` | In-memory board |
| The log's table shows and sorts by the order | `TableTest.test_within_a_state_the_order_comes_first` | Unit |
| The real milestone gives the intended order | `orders()` on the live issues of v0.3.0, read-only | Manual |
| The workflow and GraphQL work against the real board | The pull request's `project-sync` dry run | CI |

## What and why

`tools/project_sync.py` writes a number field *Order* for each sprint issue, from the list in the sprint milestone's description, and creates the field when the board lacks it. The log's table gets an *Order* column and sorts by it within a state. The workflow also runs on milestone events. `docs/github.md`, `tools/README.md` and the `roadmap` skill describe the field, and the *Sprint* view is documented as sorted by *Order* with Idea and Later hidden.

After the merge the user, by hand on the board, in the *Sprint* view: sort by *Order* and hide the columns Idea and Later.

## Verification

- `python3 -B -m unittest discover -s tools/tests`: 93 tests OK (39 in `test_project_sync.py`).
- The new test file against the old script: 5 failures and 11 errors, so the new tests catch a missing order.
- `orders()` on the live issues of v0.3.0 (read with `gh api`, nothing written): Kinetra-Lab#648 = 1, #649 = 2, #626 = 3 … #644 = 29, then #487 (named in item 6) and #536 (closed, not listed) — the order of the milestone's list.
- `python3 tools/check_docs.py`: all links resolve. `python3 tools/check_copies.py`: no stale copies.
- The `project-sync` dry run of this pull request against the real board: *Would create the number field Order*, and 31 orders for the sprint (Kinetra-Lab#648 = 1, #649 = 2, #626 = 3 … #644 = 29, #487 = 30, #536 = 31). CI green.
- Pending: the first sync after the merge, which creates *Order* and writes it.

## Review notes

- Self-review: a reference in a paragraph of the description takes no place, so the moved issues named under *Decided* (#483, #503 …) cannot shift the order. #487 (the version's video) gets place 30 because item 6 names it; it belongs to #644's step, so that is right.
- The descriptions are read in the order of the repositories (Kinetra first). Kinetra's `v0.3.0` milestone has no list today; the version's whole order is Lab's, Kinetra's issues included as `SMB-M87/Kinetra#n`.
- A change to Lab's milestone reaches the board within the hour, or at once by starting the workflow.

Sessions: https://claude.ai/code/session_01PNJvEpPbwdVE1HTkCj32nm

https://claude.ai/code/session_01PNJvEpPbwdVE1HTkCj32nm

---
_Generated by [Claude Code](https://claude.ai/code)_
