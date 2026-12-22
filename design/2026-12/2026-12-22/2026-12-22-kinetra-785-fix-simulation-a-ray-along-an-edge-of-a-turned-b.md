# fix(simulation): a ray along an edge of a turned block no longer passes its corner

*Pull request [SMB-M87/Kinetra#785](https://github.com/SMB-M87/Kinetra/pull/785), merged 2026-12-22 from `ext/747-ray-corner`.*

## What and why

Closes #747

A ray (`SolidScene::cast`, and `sweep` with radius 0) that ran almost along an edge of a turned block could pass through the corner, up to 0.24 mm deep in the runs here and a few millimeters in the issue.

**Cause.** A sweep steps towards the nearest surface, and stops looking once the path moves away from it. From an edge it allows for an error of 1e-3 in the direction of that surface. A ray has no radius, so it comes within 0.01 mm of the corner, where the rounding of single floats turns that direction by up to 5e-3. The search then took the ray to be moving away and answered "no hit".

**Fix.** For a ray and a `Block`, `touch_block` in `solid_scene.cpp` computes where the ray crosses the block's sides directly. There is no direction to misjudge and no stepping. A ray that goes deeper than half the scene's tolerance is a hit, and the hit is where it enters the surface.

**What a reader must learn:** a ray against a block is computed exactly; balls, and rays against the other shapes, still step.

**What changes in results**

- Sweeps with a radius above 0: nothing, they run the same code. 300,000 random sweeps each at radius 1 mm, 3 cm and 30 cm through 40 turned blocks gave identical distances and centers before and after.
- Rays against blocks: the same number of hits in 300,000 random rays, with distances that differ in rounding.
- A ray whose reach ends between half a tolerance and one tolerance below a flat side: a hit now, nothing before (3 µm past the top of a cube with half extents of 1, found by the check).
- No recorded fingerprint changes; the sky light's and the rolling body's pass as they are.

## Verification

Risk level: Targeted (one private source file and its test, Kinetra's verify table)

| Command | Result |
| --- | --- |
| New case "a ray almost along an edge of a turned block does not pass through its corner", without the fix | Fails at ray 137 |
| `ctest --preset dev-fast -j4 -R '^kinetra_(camera_rig\|rolling_body\|rolling_body_property\|solid_scene\|surface_mesh):'` | 185 of 185 passed |
| Rays built to pass through a corner, deeper than the tolerance, `g++ -O2`, other seeds | Without the fix 4,123 of 751,797 missed; with it 0 of those and 0 of 663,194 closer to the edge |
| Rays aimed near corners, depth computed in doubles, at the origin and at 30 m | Without the fix 93 of 215,305 and 0 of 120,509 missed; with it none |
| `clang++ -fsyntax-only` with the shared warnings on both files, clang-format 23.1.5, `check_docs.py`, `check_copies.py`, `check_comments.py` | Clean |
| `python3 -B -m unittest discover -s tools/tests` | 799 run, 1 skipped, 8 failed: cases of `test_check_docs.py` that fail the same on `main` in this clone, whose remote is spelled `kinetra` |
| The check's five new cases with the suites above, on b7f92b8 | 190 of 190 passed; it then shortened one case and `kinetra_solid_scene` passed again, 39 of 39 |
| Tests labelled `slow` or `soak`, Windows, web | Not run here |

## Review notes

- **The test builds its rays through a point inside the corner**, 1 to 8 times the test's rounding from each side, and skips a ray unless the scene itself says that point is inside. It requires more than 10,000 such rays. A second case checks that a ray just above a side goes on.
- **Not changed: `nearest_surface`.** Beside a corner its direction for an edge is still rounded, by about 5e-4 as SMB-M87/Kinetra#712 says, and by up to 5e-3 within 0.01 mm. It is the same cause, but only a ray came close enough for it to matter.
- **Known limit: balls with a radius of about 0.03 mm or less** can still pass a corner this way. From 0.1 mm up none of about 580,000 to 650,000 aimed sweeps per run did. Accepted by the orchestrator, without an issue: wheels and cameras are centimeters. The writer adds it, with the radius, to the known limits on the page that describes the scene of solids.
- **Other shapes:** the same aim at a corner of a `Curve` and of a `Basin`'s slab missed nothing in 94,525 and 290,655 rays, so they keep stepping.

- **Another fault, not closed here:** a ray exactly along the seam between two touching solids passes between them, with and without this change (SMB-M87/Kinetra#791).
- **Check:** Targeted, 145k tokens (Agent total), 2 findings, both about this description and both corrected in it.

### For the next worker

- To aim at this kind of fault, build the ray through a known point inside the corner with a tilt of 1e-4 to 3e-4 against the edge: about 1 in 180 missed, against 1 in 2,300 for rays aimed loosely near corners.

Sessions: [worker](https://claude.ai/code/session_01X7aQDGH5qLFUE5tcx179F1) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01X7aQDCNWetKyrPBsUvWh9B)

Effort: 62.7k tokens written (≈ 97 pages) · 12.2M read · $5.70 at 2026-12 prices, 19:27 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01X7aQDGH5qLFUE5tcx179F1","role":"worker","written":62748,"read":12234823,"usd":5.7,"model":"opus","at":"2026-12-22T19:27:28Z"} -->

https://claude.ai/code/session_01X7aQDGH5qLFUE5tcx179F1

---
_Generated by [Claude Code](https://claude.ai/code)_
