# feat(simulation): the board train, a board that meets the ground and a rolling body that asks less

*Pull request [SMB-M87/Kinetra#897](https://github.com/SMB-M87/Kinetra/pull/897), merged 2026-12-23 from `integration/board-827`.*

## What and why

The train `integration/board-827` brings three engine steps into `main`, all in the rolling body: its board now meets the ground, and the two steps on top take back more than that costs. Each was tested and reviewed in its own pull request, where its decisions and evidence are.

| Step | What it brings a player | Issue |
| --- | --- | --- |
| #860 | The underside of a rolling body's board collides. A board that comes down on a thin lip lies on it and can roll off again, where it used to hang with the wall between the wheels and the board through the concrete. In the engine's rides into a pipe without a deck the falls go from 62, 188 and 63 to 9, 3 and 38 of 300; no height is gained; the state names the contact as `board_contact` | SMB-M87/Kinetra#827 |
| #861 | A rolling body asks the scene for each sweep once. Every ride stays the same, bit for bit | SMB-M87/Kinetra#847 |
| #869 | A rolling body asks only the solids that can be in its reach for their distance. Skatepark's eight riders have three to ten times fewer ticks over 1 ms; every ride stays the same, bit for bit | SMB-M87/Kinetra#864 |

- The board alone makes a tick of eight riders 8% longer by its median and 10% by its mean (#860's table); #861 and #869 on top take more back, by the figures in their descriptions.
- A limit of the board that stays: a solid thinner than the 2.5 cm between a wheel and its bar can hold a body for a few steps or move it by 3 cm. It is SMB-M87/Kinetra#885; Skatepark has nothing that thin.
- The Lab half, in which Skatepark's rider reads `board_contact`, is SMB-M87/Kinetra-Lab#1556. It carries the pointer and is the pull request the `lab` job pairs with.

This pull request ends no issue by itself: the orchestrator handles SMB-M87/Kinetra#827, SMB-M87/Kinetra#847 and SMB-M87/Kinetra#864 by hand after the merge.

**Changed against `main`** at 653d4173, twelve files:

| Part | Files |
| --- | --- |
| The rolling body | `src/simulation/rolling_body.cpp`, `include/kinetra/simulation/rolling_body.h` (the setting `board_height` and the state's `board_contact`, both from #860) |
| Its tests | `tests/rolling_body_tests.cpp`, `tests/rolling_body_board_tests.cpp` and `tests/rolling_body_board_contract_tests.cpp` (new, #860), `tests/rolling_body_contract_tests.cpp`, `tests/rolling_body_inside_tests.cpp` |
| Outside the rolling body | `src/simulation/solid_scene.cpp` (a sweep meets only the outer walls of a field near the path, #861), `tests/solid_scene_tests.cpp`, `tests/solid3_tests.cpp` (a solid's distance rule from a start inside it, #869), `CMakeLists.txt` and `tools/verify/impact.md` (the two new test files, #860) |

## Verification

Risk level: Full (Kinetra's impact table, row `simulation`). On the tree of the head, 3a873bbc, which holds `main` at 653d4173 (Linux, GCC 13.3):

| Command | Result |
| --- | --- |
| `python3 tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_comments.py --root .` | passed |
| `cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DKINETRA_BUILD_RUNTIME=OFF -DKINETRA_WARNINGS=ON -DKINETRA_WARNINGS_AS_ERRORS=ON`, built outside the repository: `kinetra_rolling_body_tests`, `kinetra_rolling_body_property_tests`, `kinetra_rounded_ridge_tests`, `kinetra_solid_scene_tests`, `kinetra_distance_field_tests` | built, no warning |
| The five test programs, run one by one | 257 of 257 passed: 136 rolling body, 8 slow property tests, 16 rounded ridge, 52 solid scene, 45 distance field |

- Each step's own runs are in its pull request: #860 on aeccf143 (128 rolling body cases with GCC and Clang, the 8 slow ones, 144 of 144 `dev-fast`), #861 and #869 on their restacked heads.
- Not run locally on this head: the other test suites, Windows, the web build and Lab.
- CI's full round on this pull request covers those, the paired `lab` job with SMB-M87/Kinetra-Lab#1556 among them; its outcome is in the checks of the head.

## Review notes

The merge with `main` gave no conflicts and holds no manual resolution. `main` brought the distance field's repairs (#873, #892) and the launcher's pixel canvas (#888); no file changed on both sides. No commit was written for the train itself.

### For the next worker

The pinned fingerprints in `tests/rolling_body_tests.cpp` moved with #860 and not with #861 or #869; a step that moves them again changes rides.

Sessions: [worker of #860, who lands the train](https://claude.ai/code/session_01X7aQDEUvumywBPNTtQUHok) · #860: [tester](https://claude.ai/code/session_01X7aQDF4E8jicoSnhJjk53J), [reviewer](https://claude.ai/code/session_01X7aQDCeXpA9ymx5LHMRjgY) · #861 and #869: [worker](https://claude.ai/code/session_01X7aQDFU3cHnGkGNGJSZb33), #869's [tester](https://claude.ai/code/session_01X7aQDEESmfYrYaF4PRJ3dk) · orchestrators: [first](https://claude.ai/code/session_01X7aQDDheMrZ9vWtgGtHxFY), [second](https://claude.ai/code/session_01X7aQDCSxHhMTn4Xi9Kb9pP), [third](https://claude.ai/code/session_01X7aQDGT7atjuRCEqCXawii)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01X7aQDEUvumywBPNTtQUHok

Effort: 14.8k tokens written (≈ 23 pages) · 11.0M read · $3.59 at 2026-12 prices, 10:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDEUvumywBPNTtQUHok","role":"worker","written":14809,"read":11045212,"usd":3.59,"model":"fable","at":"2026-12-23T10:51:34Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
