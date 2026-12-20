# feat(control): an episode runner over a run factory and a policy

*Pull request [SMB-M87/Kinetra#633](https://github.com/SMB-M87/Kinetra/pull/633), merged 2026-12-20 from `feat/623-episode-runner`.*

## Problem

Nothing runs whole episodes (gap G3 of SMB-M87/Kinetra-Lab#1191): each lab would write its own loop that drives a run in the process from a policy, per seed, to an outcome or a tick cap, in parallel, keeping each episode's sparse run record. Step 2 of the two steps of #623; step 1 (#624) gave the queries, `ControlValue` and the outcome part this runner reads.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Where it lives | `include/kinetra/control/episodes.h`, `src/control/episodes.cpp` in `Kinetra::Control`, which now links `Kinetra::Experiment` privately for `run_parallel` | It drives a `ControlInterpreter` and writes a `RunRecord`; the experiment library stays free of the channel, and no header of Control names Experiment |
| What a lab gives | A subclass of `EpisodeRun` (`target()` with time, tick and outcome; `frame()`; `fingerprint()`; `header()` with kind, version, config), made per seed by an `EpisodeFactory` | It mirrors Lab's `RecordedRun` (target, frame, fingerprint, header), so a lab's controlled run adapts in a few lines; the runner sets the record's seed, `sparse` and start |
| What a policy sees | An `EpisodeChannel`: `execute(line)` returns the answer text (a `step` or `run-to` returns after its frames ran), `ask(line)` parses it and throws on `"ok":false`, `seed()`, `tick()` | The agent uses the very lines a socket client sends, in the process, so it runs on the web too (the plan's decision) |
| One policy per episode | `EpisodePolicyFactory`: `std::function<EpisodePolicy(seed)>` | Episodes run on several threads; a policy made per episode keeps its own memory without locks |
| How time moves | Paused from the start; after each decision the runner runs `step min(decision_ticks, cap - tick)` through the channel, unless the decision already moved the tick; it stops when `outcome().ended` or at the tick cap; a step that is still running when the outcome ends stops at that frame | The cap holds exactly for policies that do not step; the step is a recorded command, so the record replays as a socket session would |
| The record | Sparse, with `checkpoint_ticks` (60 by default) as checkpoints; queries and `outcome` are never in it; `record = false` keeps none | Sparse records stay small over a 20-minute cap; a policy's reads replay nothing |
| Results | `EpisodeResult{seed, outcome, capped, ticks, decisions, fingerprint, record}`, in seed order whatever the jobs | Deterministic for a seed: the same vector on one thread or on several |
| Refused | A cap of 0, `decision_ticks` 0, no jobs, a recorded run without a checkpoint interval, a factory that makes no run or no policy, a run without time, tick or outcome, a frame that runs no tick while a step waits, a decision that moves no tick while the outcome is open | Each would hang or record something that cannot replay |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A policy reads through the channel and reaches the outcome; results in seed order | `episodes run a policy per seed until the outcome ends, in seed order` | Full |
| The tick cap holds exactly, in decisions of several ticks | `an episode stops exactly at its tick cap, in decisions of a few ticks` | Full |
| A policy that steps itself gets no extra step | `a policy may step itself, and the runner then adds no step` | Full |
| One thread and four threads give the same results and records | `episodes are the same on one thread and on several, records included` | Full |
| The sparse record replays to the last tick with the same fingerprint; no query in it | `an episode keeps a sparse run record that replays to its last tick` | Full |
| Bad settings, bad runs, a frame without progress, a failing command | `an episode refuses bad settings, a bad run and a failing policy` | Full |
| A run whose frames take the steps but never move the tick fails instead of looping | `a run whose frames take the steps but never move the tick fails instead of looping` | Full |
| An outcome that ends inside a decision of several ticks stops the episode there, and the record still replays | `an outcome that ends inside a decision of several ticks stops the episode at once` | Full |
| The tester's cases: an ended start, the cap from tick zero, a later start that replays, the run's own `executed`, `run-to`, a failing command, a policy per seed | 7 cases in `tests/episodes_tests.cpp` (19a663f3) | Full |

## What and why

Closes #623

The new interface, and how Lab calls it (kinetra/control/episodes.h, linked through `Kinetra::Control`):

```cpp
struct DotioEpisode final : kinetra::EpisodeRun { /* target(), frame(), fingerprint(), header() over ControlledRun */ };
const auto results = kinetra::run_episodes(
    [&](std::uint64_t seed) { return std::make_unique<DotioEpisode>(seed, difficulty); },
    [&](std::uint64_t) { return RulePlayer(weights); },
    {.seeds = {1001, 1002}, .tick_cap = 20 * 60 * 60, .decision_ticks = 6, .jobs = kinetra::default_jobs()});
```

A `RulePlayer` is a callable `void(kinetra::EpisodeChannel &)` that calls `channel.ask("observe").at("data")` and `channel.execute("go 1 0")`. Each `EpisodeResult` holds the `ControlOutcome` (`number("seconds")`), whether it was capped, and the sparse record text, which `read_run_record` and `replay` (or Lab's `--replay`) play back.

## Verification

Risk level: Full (verify skill's table: the `build` row of `tools/verify/impact.md` for `CMakeLists.txt`; the `control` row alone is Targeted).

- `cmake --build --preset dev` (everything) and `ctest --preset dev-fast -j8`: 1793 of 1793 passed on 1481609d; after the tester's cases and the fix, `ctest --preset dev-fast -R '^kinetra_(control|record|episodes):'`: 109 of 109.
- `clang-format --dry-run --Werror` on the three new files: clean. Clang strict syntax check (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion -Werror`) of `src/control/episodes.cpp` and `tests/episodes_tests.cpp`: clean.
- `python3 -B -m unittest discover -s tools/tests` (692, impact table included), `tools/check_docs.py`, `tools/check_copies.py --base origin/main`, `tools/check_comments.py`: clean.
- Not run here: the web build and libc++ (none in the container); CI's `web` and `windows` jobs cover them.

## Review notes

Tester ([report](https://github.com/SMB-M87/Kinetra/pull/633#issuecomment-7893195749)): 7 cases, all passing; one point fixed: an outcome that ended inside a multi-tick decision was noticed only after the step, so the runner now stops the step at the frame the outcome ends (the `step` answer still names the ticks asked). The note on `run-to` is in *For the next worker*.

Reviewer ([first review](https://github.com/SMB-M87/Kinetra/pull/633#pullrequestreview-6432179897)): one blocking point, a frame that takes its steps without moving the tick looped forever; fixed in 03d4a9f9 ([reply](https://github.com/SMB-M87/Kinetra/pull/633#issuecomment-7893504702)); [approved](https://github.com/SMB-M87/Kinetra/pull/633#pullrequestreview-6432228416) on 03d4a9f9.

### For the next worker

- A frame of the runner consumes one tick per pending `step` (`TimeControl::mode()` returns `single_tick`); a run whose frame ignores the time control makes the runner throw "a frame of the episode ran no tick".
- `run-to` works only when the run's `frame()` also handles `RunMode::running` (with `TimeControl::limit` and `ran`); a run that handles only `single_tick` makes the runner throw "a frame of the episode ran no tick". Policies should `step`.
- A decision (with the runner's own step) that moves no tick while the outcome is open throws "a decision of the episode ran no tick": the check sits on the decision, not on each frame, because a `run-to` frame may rightly run no tick while its budget fills.
- A policy that steps past the cap itself ends capped with `ticks` above the cap; only the runner's own steps are clipped.

Sessions: [manager](https://claude.ai/code/session_01PNJvEkNQ9pLt83C6yGj97H) · [tester](https://claude.ai/code/session_01PNJvEknnLmbn7DBr7H12C6) · [orchestrator](https://claude.ai/code/session_01PNJvEooFTC1HSPDcoht783)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
