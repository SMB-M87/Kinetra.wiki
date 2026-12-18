# test(support): a failed test leaves its log, seed and inspector trace in CI

*Pull request [SMB-M87/Kinetra#455](https://github.com/SMB-M87/Kinetra/pull/455), merged 2026-12-18 from `feat/423-failure-artifacts`.*

## What and why

Part of #423

Step 2a of the workbench plan (#422, "Step 2: a failed run leaves its evidence in CI"), Kinetra's part: an agent that reads a red CI run gets the failed test's log ring, seed and last inspector trace without running it again.

- **Helper:** `kinetra::testing::FailureArtifacts` in `<kinetra/testing/failure_artifacts.h>` (`tests/support/`), target `Kinetra::TestArtifacts`, defined even with this project's tests off so Kinetra-Lab's suites link it through `add_subdirectory`. Declared after the log in a `TEST_CASE`, it takes `seed()`, `log(ring)`, `inspector(snapshot)` (the last one kept), `file(name, text)` and `copy(path)`; when the case ends after a failed check or with an exception leaving it, it writes `evidence.json`, `seed.txt`, `log.jsonl`, `inspector.txt` and the further files into `$KINETRA_ARTIFACTS/<file stem>.<case>/`. Unset variable: nothing written.
- **CI:** `linux` and `windows` set `KINETRA_ARTIFACTS` to `failure-evidence/` in the workspace and upload it with `if: failure()` as `failure-evidence-linux` and `failure-evidence-windows-<MSYSTEM>`, kept 14 days.
- **Docs:** `docs/workbench.md#evidence-of-a-failed-test`, the test map and the impact table.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| How a failure is seen | A doctest listener in the helper's library counts the current case's failed checks (not WARN); the object's destructor also sees an exception leaving the case through `std::uncaught_exceptions()` | doctest has no public "has this case failed"; a listener needs no change to the shared `main()`, and the object reaching the listener's function keeps its file linked |
| Folder name | `<file stem>.<case>`, only `A-Z a-z 0-9 - _ .`; over 120 bytes, the first 111 and a hash of the whole name | Unique across suites of both repositories without knowing the executable; short on Windows. One source built into two suites (`scaling_bodies` and its `_relative` build) shares a folder: the later failure's evidence replaces the earlier's |
| When it writes | Only for checks that failed while the object lived, or an exception leaving its scope; the folder emptied first; further file names only of the folder name's bytes | From the review: a later passing subcase kept the earlier one's evidence; stale files; `upload-artifact` refuses `: * ? " < > \|` |
| Where the helper lives | `tests/support`, its own static target, not `include/` | Keeps doctest out of the engine's public headers |
| Web job | No upload | The suites run under Node, where the process environment does not reach `getenv` |
| Kinetra's own users | Only the helper's own suite | No other Kinetra suite owns a run log (`kinetra::Log` appears only in `log_tests.cpp`, which tests the log itself); Lab's labs are the users, in step 2b |

## Verification

- `cmake --build --preset dev --target kinetra_failure_artifacts_tests`; `ctest --preset dev-fast -R '^kinetra_failure_artifacts:'`: 21/21, also with `KINETRA_ARTIFACTS` set (writes nothing).
- clang-format 23.1.5 `--dry-run --Werror` and the Clang syntax check (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`) on the three new files.
- `python3 -B -m unittest discover -s tools/tests` (impact table), `tools/check_docs.py`, `tools/check_copies.py --base origin/main`.
- Proof in CI: throwaway draft #454 (branch `throwaway/423-failure-proof`, closed unmerged) adds one case that fails on purpose. Run 50302869266 uploaded `failure-evidence-linux`, `failure-evidence-windows-UCRT64` and `failure-evidence-windows-CLANG64` (1328 bytes each, 14 days). This container's proxy refuses the artifact store, so a throwaway job of run 50304697864 (`read-evidence`) downloaded `failure-evidence-linux` with `actions/download-artifact` and printed it:

  ```text
  failure_artifacts_tests.throwaway_a_run_that_fails_leaves_its_evidence/
  evidence.json  {"test":"throwaway: a run that fails leaves its evidence","seed":424242,"log_records":1,"log_dropped":0,"files":["seed.txt","log.jsonl","inspector.txt"]}
  inspector.txt  Agent 4 [locked] / ## Motion / speed: 2.5 m/s / id: 4
  log.jsonl      {"tick":17,"frame":0,"level":"warn","category":"test.throwaway","message":"speed above the limit","fields":{"speed":3.5}}
  seed.txt       424242
  ```

## Review notes

- Cases marked `expected_failures(1)` fail on purpose; doctest counts them as passed.
- The tester's subcase case was changed with the review's finding 1 (it pinned the old behaviour); the folder-name case's 121-byte line follows the hash of finding 4.

### For the next worker

- Helper: `kinetra::testing::FailureArtifacts`, header `<kinetra/testing/failure_artifacts.h>`, link `Kinetra::TestArtifacts`. Declare it after the `Log` (or ring) it reads; `copy(path)` takes a `RunLog` file (`<lab>-<seed>-<time>.jsonl`) as it is at the end of the case.
- Variable: `KINETRA_ARTIFACTS`; folder `$KINETRA_ARTIFACTS/<file stem>.<case>/`.
- Artifact names: `failure-evidence-linux`, `failure-evidence-windows-<MSYSTEM>`; Lab can use `failure-evidence-lab` or per job alike. Path `failure-evidence/` in the workspace, set via `$GITHUB_ENV` (on MSYS2 through `cygpath -m`).
- CI runs only on `pull_request` and `push` to main: a throwaway proof needs a draft pull request. A cloud container cannot download artifacts (the store's host is refused): read them in a throwaway job with `actions/download-artifact`.

Sessions: [worker](https://claude.ai/code/session_01PNJvEoDC6FqXo8ds9KVPxR) · [tester](https://claude.ai/code/session_01PNJvEkhEj4ozpXSXrHSbAx) · [orchestrator](https://claude.ai/code/session_01PNJvEnpKuxLbDMdUgbsStR)
Effort: 66.1k tokens written (≈ 102 pages) · 24.8M read · $7.62 at 2026-12 prices, 13:49 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEoDC6FqXo8ds9KVPxR","role":"worker","written":66060,"read":24844772,"usd":7.61893476,"model":"opus","at":"2026-12-18T13:49:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
