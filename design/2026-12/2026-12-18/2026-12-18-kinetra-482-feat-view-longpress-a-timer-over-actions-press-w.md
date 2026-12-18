# feat(view): LongPress, a timer over Actions::press whose lift is no tap

*Pull request [SMB-M87/Kinetra#482](https://github.com/SMB-M87/Kinetra/pull/482), merged 2026-12-18 from `feat/1053-long-press`.*

## Problem

Evo on a phone places a tool where one finger rests (SMB-M87/Kinetra-Lab#1053; the user chose "hold to place" in a form on 2026-12-18). SMB-M87/Kinetra#481 brings `Gestures::press` / `Actions::press`: the free finger at rest that would tap if it lifted, with a `touch` number that stays the same while that finger rests. What a long press still needs is a clock, and a way to drop the tap of its lift. Doing that in every application would repeat an engine mechanism.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| One mechanism for one gesture | `Actions::press` (#481) is the gesture, and `LongPress` is only a timer over it | Agreed with the #481 worker and the orchestrator on 2026-12-18. The first version of this pull request read raw fingers, so a thumb on the move stick ended the hold. `press` sees only free fingers. |
| What it keeps | The press's `touch`, the time held, and the touch that fired | No finger, slop or company rule of its own: those are `press`'s. `touch` is new for every touch, so a reused finger id cannot inherit a hold. |
| The lift | `released()` in the frame the fired press ends; the caller drops that frame's tap | `read_gestures()` reads a still lift as a tap. |
| Hold time | 0.4 s by default; a value that is not positive and finite is 0.4 | The sketch the user chose |
| Base | `fix/478-touch-two-thumbs` until #481 merges | The diff shows only this timer; GitHub retargets to `main` once #481's branch is gone |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| At rest for 0.4 s: one long press, released with the lift's tap | `kinetra_actions` "a long press times Actions::press" | Targeted |
| A tap, a drag, a drag after the long press, a second finger, a new touch with the same id, focus loss, bad elapsed and hold times | same | Targeted |
| A finger at rest beside a held stick presses long once while the stick goes on moving | `kinetra_ui_touch_controls` "a finger held still beside a held stick presses long once" | Targeted |
| A press that ends as another begins in the same frame, fired or on its way | `kinetra_actions` "a press that ends as another begins in the same frame" (check) | Targeted |
| A hold beside the stick goes on timing while a thumb takes and leaves the stick; a second free finger ends it | `kinetra_ui_touch_controls`, two cases (check) | Targeted |

## What and why

Until #481 merges, the diff also shows `tools/project_sync*`: that is main's #477, which #481's branch does not have yet, and it leaves the diff when this pull request targets `main`.

Adds `kinetra::LongPress` in `view/long_press.h`, a timer fed `Actions::press` and the frame's elapsed seconds. It fires once per touch, `pressing()` gives the progress for a ring, and `released()` tells the caller to drop the tap of the lift. Evo uses it in SMB-M87/Kinetra-Lab#1055. Wiki: #484.

## Verification

Risk level: Targeted (impact table, row view). `kinetra_action_tests` and `kinetra_ui_touch_controls_tests` pass, 49 of 49 (`ctest --preset dev-fast -R '^kinetra_(actions|ui_touch_controls):'`). `clang++ -fsyntax-only` with CI's warning flags is clean on both test files: the web job's `-Wbraced-scalar-init` from 0ce7b2a is gone with the rewrite. clang-format, `tools/check_docs.py` and `tools/check_copies.py --base origin/main` are clean.

## Review notes

The first version, up to 0ce7b2a, was checked twice: 215k tokens for the two check subagents together, 5 findings, all fixed. The rewrite was checked at 9398d6f: approved, 112k tokens. The check added four tests in e034319, each failing on a mutation it names in the notes. Its should-fix was that the header claimed a tap, a drag and a long press "never mix", while `released()` only keeps away the tap. Its nit was that `share` could round up to 1.0f. Both are fixed in f55fbcf: the header now says what the caller keeps (`LongPressed::touch`) and drops, and `share` stays below 1. Accepted: if the fired finger lifts and another finger taps in the same frame, the caller drops that second tap.

### For the next worker

- Merge order: #481, then this pull request, then #484 (wiki), then Lab's pointer.
- An application that strips the long-press finger after it fires (as Evo does, by `Finger::went_down == touch`) sees `released()` in the next frame with no tap. That is harmless.

Sessions: [worker](https://claude.ai/code/session_01PNJvEp4TWHVG6SK5XsD4MV) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEpVb771fafXmLjqFoX)

Effort: 232.3k tokens written (≈ 357 pages) · 80.8M read · $25.69 at 2026-12 prices, 22:01 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEp4TWHVG6SK5XsD4MV","role":"worker","written":232295,"read":80776238,"usd":25.69,"model":"opus","at":"2026-12-18T22:01:12Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
