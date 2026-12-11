# ci: catch a Kinetra change that breaks Lab before it merges

*Pull request [SMB-M87/Kinetra#370](https://github.com/SMB-M87/Kinetra/pull/370), merged 2026-12-11 from `ci/369-lab-pointer`.*

## Problem

After each merge to Kinetra `main`, the `lab-pointer` workflow opens Kinetra-Lab's `chore(external): record Kinetra main at <sha>` pull request with auto-merge on. On 2026-12-11 that pull request went red four times (Lab #798, #801, #837, #839): `linux (build)` and both `windows` jobs fail at *build and test*, because a Kinetra change broke Lab code. The red pull request then blocks Lab work that needs the new Kinetra (Lab #836 waited on it).

**Root cause.** Nothing checks Lab before a Kinetra change merges, and the one guard that exists sees only what is already open:

1. Kinetra's CI builds Kinetra alone. A change that renames or removes public API Lab uses is green in Kinetra.
2. `tools/lab_pointer.sh` waits while an *open* Lab pull request changes `external/Kinetra`. A Lab fix that is only *planned* is invisible to it. Kinetra #364 is the clean case: its description says it breaks `LauncherBindings{std::nullopt, false}` and that "the Lab pointer pull request (`chore/802-kinetra-pointer`) is a separate later step". When #364 merged, that Lab pull request was not open, so the workflow moved the pointer straight onto the break, within the hour.
3. The written rule ([git rules](https://github.com/SMB-M87/Kinetra/blob/main/.agents/README.md#git), [workflow](https://github.com/SMB-M87/Kinetra/blob/main/docs/workflow.md#changes-across-kinetra-and-lab)) already says the Lab pull request is open and linked before Kinetra merges. Nothing enforces it, and a stepwise plan ("Lab follows in step N+1") breaks it without anyone noticing.

So the fix has to make a Lab break **visible on the Kinetra pull request**, while the author still holds the context.

## Options

| # | Option | Catches the break before `main`? | Cost | Verdict |
| --- | --- | --- | --- | --- |
| A | **Kinetra CI job `lab`**: on each Kinetra code pull request, build Kinetra-Lab and its tests against the pull request's merge commit. If an open Lab pull request links this Kinetra pull request and changes `external/Kinetra`, build that Lab branch instead of Lab `main`. Required through `CI / checks`. | Yes, enforced | One more Linux job per code pull request, in parallel with the others (timings under Verification); no secret, both repositories are public | **Chosen** |
| B | **Merge rule only**: a Kinetra pull request that changes public API names its Lab pull request, which rides the same train. | Only if people remember | Docs only | Already the rule in substance; it failed four times in one day. Kept as the docs half of A, not on its own. |
| C | **Pointer pull request speaks up**: when the pointer pull request is red, the hourly run comments once with the failing job and the Kinetra pull requests in the range. | No, diagnosis after the fact | Small script change | Useful, but does not meet "Done when". Follow-up issue, not this pull request. |
| D | **Pointer only when Lab builds**: the pointer workflow builds Lab against the new Kinetra first and opens the pull request only when green. | No: hides the break, Lab drifts behind `main` silently | A full Lab build in the pointer workflow every hour | Rejected. |
| E | **Lab fix first, Kinetra keeps the old API one step longer** (deprecate, then drop in a later step after Lab moved). | Yes, by discipline | Every API removal becomes two Kinetra steps | A good habit for big removals; job A makes it a choice rather than a requirement. Mentioned in the docs as the alternative when the Lab fix cannot be ready. |

Why A: it is the only option that turns the existing rule into a check, at the moment the author can still fix it, and it needs no new convention. A Lab pull request already links its Kinetra pull request ([workflow](https://github.com/SMB-M87/Kinetra/blob/main/docs/workflow.md#changes-across-kinetra-and-lab)); the job only follows that link. An intentional break stays possible: open the Lab fix (pointer at the Kinetra branch commit), and the job builds that pair and goes green. Once Kinetra merges, the pointer workflow already waits for that open Lab pull request, so the automatic pointer pull request never sees the break.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where the check runs | New job `lab` in `.github/workflows/ci.yml`, `needs: changes`, only when `changes` says code changed (skipped for docs-only, like `linux`); on pull requests and on a push to `main` (next rows) | A push to `main` happens after the merge, too late to help; docs-only pull requests stay fast |
| Required or visible | Required: `checks` needs `lab` | A visible-only check is the rule we have today, and it was ignored |
| Which Kinetra commit | The pull request's merge ref (`actions/checkout`'s default) | Lab `main`'s pointer may be newer than the pull request's base; the merge ref avoids false reds |
| Which Lab commit | An open Lab pull request **from a branch of Kinetra-Lab itself** (never a fork's: the `main` run saves the cache every pull request restores; review finding) whose description links `SMB-M87/Kinetra#<n>`, `Kinetra#<n>` or the URL and that changes `external/Kinetra`; else Lab `main`. More than one match: the newest, with a notice. Lab's own `chore/kinetra-pointer` pull request is skipped | Follows the existing linking rule; no new field in the template |
| Push to `main` | The job also runs there, building the pair of the merged pull request, and saves the `ccache-lab-` cache | Gives the baseline for point "red, not this change", and the cache pull requests restore |
| What runs | On the `ubuntu-24.04` runner itself (not the container: the image already has GCC, CMake, Python and the Azure mirror; it adds `nlohmann-json3-dev` for Lab): Lab's `dev` preset with `external/Kinetra` replaced by the Kinetra checkout, **every target built, tests included, no tests run** (orchestrator, 2026-12-11, option a) | Measured on this pull request: build 3 min 24 s cold, 24 s warm (ccache 99% hits); Lab's 1295 `dev-fast` tests 20 min serial and 17.5 min with `--parallel 4`, because the slow ones use several threads. Running them would more than triple the pull request's CI time (~6 min). Every failure seen on 2026-12-11 was a compile error. A behaviour break is still caught only by Lab's pointer pull request, as the docs say. Running Lab's quick tests (1136 tests in 94 s) is #371, once Lab can select them without a hand-kept list. Windows stays in Lab's own CI |
| How Lab is read | The workflow's own `GITHUB_TOKEN`, no secret | Both repositories are public (orchestrator, 2026-12-11), so fork pull requests run the job like any other |
| Red, not this change | No second baseline build. On failure the job writes one annotation and a step summary: the Lab ref and commit, the Kinetra merge commit and base it built, and "if the `lab` job of the latest CI run on `main` is red too, Lab `main` is already broken: re-run after it is fixed", with a link to the docs | The run on `main` already is the baseline; a second build would double the job's time |
| The resolver | `tools/lab_ref.py` (urllib, no `gh`), unit tests in `tools/tests/test_lab_ref.py` against a fake GitHub. A failed read falls back to Lab `main` with a warning | Testable without CI; the workflow stays thin; a read failure must not block a pull request on its own |
| Docs | Git rules in `.agents/README.md`, a new [The Lab check](https://github.com/SMB-M87/Kinetra/blob/ci/369-lab-pointer/docs/workflow.md#the-lab-check) in `docs/workflow.md`, `docs/testing.md` (CI table), `tools/README.md` (`lab_pointer.sh` and `lab_ref.py`), the API budget in `docs/github.md`, and the pitfall | "Done when" names the git rules and the pointer workflow's README |
| Kinetra-Lab files | None. This pull request's own `lab` run confirms that Lab's `dev` preset configures with a replaced `external/Kinetra` | Lab is only read |
| Out of scope | Option C (comment on a red pointer pull request): #372. Lab's quick tests in the job: #371 | Follow-up issues |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The job builds Lab `main` against an unbreaking Kinetra change | This pull request's own `lab` job is green | CI |
| A Kinetra change that breaks Lab is caught, with its message | A temporary commit on this branch that breaks a public API Lab uses, then its revert; the red `lab` run is linked under Verification (a `workflow_dispatch` cannot run before the workflow is on `main`) | CI |
| Time | Cold run (no cache) and warm run (cache of the first run, saved on this branch by a temporary commit, since reverted) | CI, under Verification |
| A paired Lab pull request is built instead of `main` | Resolver unit test with recorded API answers: one linked pull request, none, two, one that links but does not touch `external/Kinetra` | `python3 -B -m unittest discover -s tools/tests` |
| Docs-only pull request skips the job, `checks` still green | The `lab` job has the `linux` job's condition, and `checks` accepts `lab` skipped only on the docs-only path | Review |
| Docs | `check_docs.py`, `check_copies.py --base origin/main` with `--term 'pointer-only'` and `--term 'lab-pointer'` | Docs |

## What and why

Closes #369

The automatic Lab pointer pull request kept failing because Kinetra changes that break Lab merged without a Lab fix open. This pull request makes Kinetra's CI build Lab against every Kinetra code pull request, following the Lab pull request that links it, so a compile break shows up before the merge.

- `tools/lab_ref.py` (new, with `tools/tests/test_lab_ref.py`): which Lab commit to build.
- `.github/workflows/ci.yml`: the `lab` job, required through `checks`.
- Docs: [The Lab check](https://github.com/SMB-M87/Kinetra/blob/ci/369-lab-pointer/docs/workflow.md#the-lab-check), the git rule in `.agents/README.md`, `docs/testing.md`, `tools/README.md`, the API budget in `docs/github.md`, a pitfall.

## Verification

- `python3 -B -m unittest discover -s tools/tests` (13 new tests in `test_lab_ref.py`), `python3 -B tools/check_docs.py`, `python3 -B tools/check_copies.py --base origin/main`: pass. No C++ file changes against `main`, so no local build or clang-format.
- **Cold run** ([run 48821913099](https://github.com/SMB-M87/Kinetra/actions/runs/48821913099)): `lab` green on Lab `main`, build 3 min 24 s; the dev-fast tests it still ran then took 19 min 56 s, serial.
- **Warm run** ([run 48826812753](https://github.com/SMB-M87/Kinetra/actions/runs/48826812753)): build 24 s, ccache 285/287 hits; tests with `--parallel 4` 17 min 36 s. Kinetra's other jobs took 2 to 6 min in the same run.
- **Red demo** ([run 48830564430](https://github.com/SMB-M87/Kinetra/actions/runs/48830564430), commit `03b0612`, reverted in `5d42a31`): `LauncherBindings` renamed at every use in Kinetra (its other jobs were cancelled by the revert push, so not shown green). `lab` failed at `lab/launcher/include/launcher/applications.h:100: 'LauncherBindings' in namespace 'kinetra' does not name a type`, with the annotation: "Built Lab main at 27c7fc1 with external/Kinetra at this pull request's merge commit c268472 (Kinetra main 864eb5b plus this change). If the lab job of the latest CI run on main is red as well (…), Lab main already fails against Kinetra main and this change is not the cause: re-run this job after Lab main is fixed. Otherwise open the Lab fix as a pull request that links this one and moves external/Kinetra, then re-run this job (…)". The title now reads "Lab does not build against this Kinetra", since the job no longer runs tests.
- **Final job** on `5d42a31` (build only, warm cache): 54 s from start to end, inside Kinetra's `linux` job (1 min 51 s); `checks` green.
- The resolver chose Lab `main` in every run ("No open SMB-M87/Kinetra-Lab pull request links SMB-M87/Kinetra#370 …"); the paired case is covered by the unit tests only.

## Review notes

- No secret: both repositories are public, and the workflow's own token reads Lab.
- The first commit's pitfall and the follow-up issues #371 (Lab's quick tests) and #372 (option C) are part of this change.
- Kinetra-Lab was not attached to this session (the request was refused), so Lab #837/#839 and the handover's "Rules learned" come from the issue and Kinetra #364's description; Lab's needs were found from the job's own logs (`nlohmann_json` was missing on the first run).

For the next worker: Lab's packages are not written down in Kinetra. A configure error in the `lab` job names the missing one; add it to the job's install step. Lab's `dev-fast` tests do not speed up with `ctest --parallel`, because the slow ones are multithreaded. The paired-Lab-pull-request path has not run in CI yet; the first Kinetra pull request that breaks Lab with its fix open is its real test.

Sessions: [worker](https://claude.ai/code/session_01PNJvEmodyA8NSS1ia7h2gj) · [orchestrator](https://claude.ai/code/session_01PNJvEm3CWgJ8cvGYiJfqY2)

Effort: 78.8k tokens written (≈ 121 pages) · 23.3M read · $7.62 at 2026-12 prices, 17:20 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmodyA8NSS1ia7h2gj","role":"worker","written":78803,"read":23346656,"usd":7.62,"at":"2026-12-11T17:20:22Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
