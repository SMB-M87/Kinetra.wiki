# feat(tools): a workflow keeps the Projects board in step with the issues

*Pull request [SMB-M87/Kinetra#239](https://github.com/SMB-M87/Kinetra/pull/239), merged 2026-12-06 from `claude/evo-habitats-release-strategy-doro1w`.*

## Problem

On 2026-12-06 the user chose a Projects board as the overview of both repositories, in place of the plan's issue (SMB-M87/Kinetra-Lab#505), on one condition: agents must be able to work with it (SMB-M87/Kinetra#229). A cloud session cannot open a board: a board belongs to an account, and a session reaches only the REST API of its repositories ([reach](https://github.com/SMB-M87/Kinetra/blob/main/docs/github.md#what-a-cloud-session-reaches)).

Goals:

- The board holds an item for every open issue of Kinetra and Kinetra-Lab, with a *Status* that follows the issue's label.
- An agent can read the board's state without opening the board.
- Nothing an agent needs lives on the board alone.

Non-goals: Lab's copy of the workflow (it follows through the pointer), the board's views (no API makes them; the user gets the clicks), and closing SMB-M87/Kinetra-Lab#505 (after the first sync is checked).

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the facts live | In the issue: the label is its state, the milestone its version, the parent its bundle. The board shows them | Decided with the user: agents must be able to work with it, and a session reads and writes those fields |
| What the script writes | An item per issue, and *Status* from the label; the options of *Status* when one is missing | Milestone, labels and parent are the issue's own fields, which a board shows by itself; *Status* is the one field that lives on the board alone |
| How an agent reads the board | Every run ends with the board as a table, in the log and on the summary page | A session reads the logs of a run and can start a workflow |
| Pull requests | Left out | An issue's card shows the pull request linked to it; Lab merges dozens a day, and each would be an item. This replaces the advice in SMB-M87/Kinetra#229 to add them |
| Closed issues | An item becomes Done; a closed issue in a version that is still open is added | A version in the making shows what it already delivered |
| Removing | Never | A note that the user adds to the board by hand stays |
| The token | The secret `PROJECT_TOKEN`: a classic token with the scope `project` alone, which also reads the public issues | A workflow's own token cannot reach a user's board; the scope gives no access to code |
| Finding the board | By its title, *Kinetra roadmap*, with the board's owner | The user made the board; a session cannot see its number |

```mermaid
flowchart LR
    I["Issues of Kinetra and Lab<br/>label, milestone, parent"] -->|read| S["project_sync.py"]
    S -->|"add item, set Status"| B["Board: Kinetra roadmap"]
    B -->|read back| S
    S --> L["Run log and summary:<br/>the board as a table"]
    A["Agent session"] -->|"writes label, milestone, parent"| I
    A -->|"starts the workflow, reads the log"| L
```

*Takeaway:* the agent never touches the board; it changes issues and reads the run.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Status follows the label; closed is Done; no state label is no status | `StateTest`, `PlanTest` | Targeted |
| An in-step board gets no write; a second sync writes nothing | `PlanTest`, `RunTest.test_sync_brings_the_board_in_step_and_a_second_run_writes_nothing` | Targeted |
| check and dry-run write nothing | `RunTest` on a board in memory that records every write | Targeted |
| Missing options of Status are set first | `RunTest.test_sync_sets_the_options_first_when_one_is_missing` | Targeted |
| A pull request is no item; a hand-made note is left alone | `RunTest`, `PlanTest` | Targeted |
| The token reaches the real board | This pull request's own run of *Project sync*, a dry run with the secret | On GitHub |
| The first sync fills the board | The run started after the merge, read from its log | On GitHub |

## What and why

- `tools/project_sync.py` with its tests, and its section in the tools page.
- `.github/workflows/project-sync.yml`: after a change to an issue, hourly and by hand; a pull request that changes it or the script runs a dry run.
- `docs/github.md` names the workflow as the board's writer.

Part of SMB-M87/Kinetra#229. It stays open for Lab's copy of the workflow, the views and the end of SMB-M87/Kinetra-Lab#505.

## Verification

- `python3 -B -m unittest discover -s tools/tests`: 65 tests pass, 22 of them new.
- `python3 tools/check_docs.py`: all links resolve.
- The dry run of this pull request against the real board ([run 47648306436](https://github.com/SMB-M87/Kinetra/actions/runs/47648306436)): the token is the user's, the board *Kinetra roadmap* is found (number 8, public, linked to both repositories), it has the field *Status* with the options Todo, In Progress and Done, and it holds no items. A sync would set the options and add 87 issues, each with its status.

## Review notes

- A session has no GraphQL, so the dry run of this pull request was the first real run of the reading calls; they all answered. The writing calls run for the first time in the sync after the merge. The schema, read in the dry run, has what they use: `UpdateProjectV2FieldInput` takes `singleSelectOptions`, and an option takes `id`, `name`, `color` and `description`.
- From that, one fix on this branch: an option that stays (Done) is sent with its id, so the items in it keep their Status, and the script reads the board again after changing the options instead of assuming what the change did.
- The options Todo and In Progress go at the first sync; the board holds no item that uses them.
- A sync writes with a pause between calls and tries a call again after a rate limit.

*Sessions:* https://claude.ai/code/session_01X7aQDEWDZEdFe1ssRphRt1

https://claude.ai/code/session_01X7aQDEWDZEdFe1ssRphRt1

---
_Generated by [Claude Code](https://claude.ai/code)_
