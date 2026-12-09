# docs(agents): write to teach, visual first, and an orchestrate skill

*Pull request [SMB-M87/Kinetra#258](https://github.com/SMB-M87/Kinetra/pull/258), merged 2026-12-09 from `evo/257-write-to-teach`.*

## What and why

Everything this project writes should teach: readers come away knowing what happens and why, and find their own way. This adds the rules once and records the orchestrator workflow of Kinetra-Lab's v0.3.0 sprint as a reusable skill. Docs only.

```mermaid
flowchart TD
  A["docs/documentation.md<br/>Writing to teach"] -->|the one place for the rules| B[".agents/README.md<br/>one rule pointing to it"]
  D[".agents/skills/orchestrate/<br/>SKILL, README, brief template, pitfalls"] -->|follows| A
  D --> O[".agents/skills/README.md<br/>row and cycle diagram"]
```

- **Part A**, `docs/documentation.md`: a new section *Writing to teach* (goal, visual first, tables for reference, teacher tone, form per medium, session answers, existing tables, a before/after example). The old *Diagrams* section is now its last subsection, with a note on quoting labels for GitHub's renderer.
- **Part B**, `.agents/README.md`: one rule next to the language rule, linking there.
- **Part C**, `.agents/skills/orchestrate/`: `SKILL.md` (steps 0–10: roles, set-up, decide or ask, start a worker, plan/go/review, merge alone or by train, close a worker, course, usage limits, learn, retro, with seven diagrams), `README.md` after the skill README template, `brief-template.md` (fill-in with `<issue>`, `<repo>`, `<orchestrator session id>` and a verification block per repository) and `pitfalls.md` (general lessons only; the sprint's subject-specific ones stay out). Listed in the skills overview and its cycle diagram.

Closes #257

## Decisions

Decided with the user on 2026-12-09 (grilling, two rounds plus a confirmation; recorded in #257).

| Decision | Choice | Why |
| --- | --- | --- |
| Where the rules live | One section in `docs/documentation.md`, one pointer in the agent guide | One place per concept |
| Tables | Only for reference and the Decisions table; existing tables converted only when a page is touched | A process in rows hides order and loops; no clean-up pass |
| Form per medium | Mermaid on GitHub, text diagrams in chat, picture plus caption in videos | The chat shows Mermaid as source |
| Merging related work (Q5) | A merge train on `integration/<concept>` plus smart CI per coherent concept; independent PRs merge alone. **Differs from the orchestrator's first recommendation** | One CI run on a coherent whole; fewer re-merges of long-lived parallel PRs |
| Usage limits (C5, Q9) | Delivery first; on `allowed_warning` or doubt, **ask the session starter for the limit percentage through a form**, then 80/95% thresholds. **Differs from the first recommendation** | The session shows only a status, never a percentage |
| Learning (C9) | **Self-learning, with oversight chosen by the orchestrator**: it updates pitfalls itself, reviews skill PRs, and asks the user only about its own boundaries. **Differs from the first recommendation** | Lessons land without waiting on the user; boundaries stay the user's |
| Autonomy (C3) | Look and feel, course changes, irreversible steps outside the repositories and changed defaults go to the user in a form; the rest the orchestrator decides and records | Keeps the user on the choices only they can make |

## Release video

None: docs only.

## Verification

- `python3 tools/check_docs.py`: all links resolve in 52 Markdown files.
- `python3 -m unittest discover -s tools/tests`: 93 tests OK.
- Mermaid: kept to the `flowchart`, `stateDiagram-v2` and `sequenceDiagram` forms already in `docs/workflow.md`; a static lint quoted every node and edge label that holds `<br/>`, `/`, `:`, `?` or parentheses, and state labels carry no quotes. A render in headless Chromium with the mermaid package was refused by the session's permission check, so the rendering on GitHub is checked by viewing the PR's files.
- No C++ build: docs only.

## Review notes

- Self-review: placeholders such as `<sha>` outside code spans would vanish as HTML on GitHub; wrapped them in backticks. `SKILL.md` is 156 lines, imperative steps beside their diagrams; detail lives in README, brief template and pitfalls.
- New wiki pages: `Skill-orchestrate`, `Skill-orchestrate-steps`, `Skill-orchestrate-brief-template`, `Skill-orchestrate-pitfalls` (each has a `# ` title; `check_docs.py` passes the wiki check).
- Out of scope, as the issue says: workflow and template changes (CI concurrency, path filters, a PR template section, an issue template for briefs).

**For the next worker**
- The issue body plus its first comment are 40 KB: read them from the saved tool output rather than in one view.
- Rendering Mermaid locally (npm + headless Chromium) was refused by the permission check; lint labels statically instead and view the PR on GitHub.
- `<placeholder>` text outside backticks disappears in GitHub's Markdown.

Sessions: https://claude.ai/code/session_01X7aQDEHe1Mq8T6qTDJaY39

---
_Generated by [Claude Code](https://claude.ai/code)_
