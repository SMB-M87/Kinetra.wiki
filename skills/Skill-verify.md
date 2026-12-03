<!-- wiki_publish: .agents/skills/verify/README.md -->
# verify

*Published from [`.agents/skills/verify/README.md`](https://github.com/SMB-M87/Kinetra/blob/main/.agents/skills/verify/README.md). Edit it there: this page is rewritten after every merge to `main`.*

Use `verify` to find out which checks a change needs and what actually passed. The report names the commands, results and any checks still blocked or pending.

## Table of contents

- [Use cases](#use-cases)
- [When not to use it](#when-not-to-use-it)
- [How it works](#how-it-works)
- [Related skills](#related-skills)

[Skills overview](Skills) · [Instructions for agents](Skill-verify-steps) · [Project overview](Project-overview) · [Documentation index](Home)

## Use cases

| Situation | Example request | Result |
| --- | --- | --- |
| Only a skill README changed | “/verify Controleer de links van de nieuwe skillgids.” | The Docs check reports broken file links and heading anchors or confirms that they resolve. |
| A CI job is renamed | “/verify Controleer de verwijzingen naar de hernoemde CI-job.” | The copies check lists pages that still use the old job name. |
| A Lab pointer moves to a Kinetra commit | “/verify In Kinetra is alleen de Codex-configuratie gewijzigd.” | Check the committed engine range and use the Docs level if Lab's verification rules allow it. |
| One private simulation implementation changed mid-branch | “/verify Controleer de wijziging in de gewogen zoekroutine.” | A targeted build and the relevant CTest cases, provided the rest of the diff also qualifies. |
| A public navigation header changed | “/verify Controleer de branch met de gewijzigde navigatie-API.” | Targeted builds and tests of the changed areas locally, then the pull request's CI results, graphics cases included. |
| The settings panel's layout changed | “/verify Ik heb de rijen van het settings-paneel verschoven.” | Besides the checks, a screenshot for the pull request and the captures that the media guides name for the panel, refreshed from Kinetra-Lab: `ui-settings` and `ui-inspector`, and no other GIF. |

## When not to use it

On a stack, verification uses the pull request’s actual base and includes any affected scenarios from changed dependencies. Use `feature` for a bug fix or for the author’s review of an implementation. For a requested independent review of an open pull request, use `pr-review`.

## How it works

1. The agent examines committed, uncommitted and untracked changes in each affected repository. The highest-impact file determines the level. Final verification of a code branch uses Full. The targets and tests come from each repository's impact table ([Kinetra's](Tools-verify-impact)); in Kinetra-Lab, its `verify_impact.py` reads both tables and prints, or runs, the commands.
2. At every level it runs `tools/check_copies.py` to find old names and wording, and `git grep` for each key word the change makes stale, which also finds code comments. Then it runs the checks for that level. For Full it checks the pull request CI on Ubuntu and on Windows (GCC and Clang), and reports any checks still pending. A visual change also gets a screenshot and refreshed captures as required by the media guides. [Verification levels](Testing#verification-levels) · [Media rules](Agent-guide#repository-documentation)
3. You get a result per command, with the failing test or blocker where applicable.

## Related skills

[Feature](Skill-feature) uses verification before handover, [refactor](Skill-refactor) after each step, [doc-module](Skill-doc-module) for documentation and [pr-feedback](Skill-pr-feedback) after review fixes.
