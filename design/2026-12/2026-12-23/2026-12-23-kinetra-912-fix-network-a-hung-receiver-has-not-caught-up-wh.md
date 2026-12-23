# fix(network): a hung receiver has not caught up when Windows takes one large send

*Pull request [SMB-M87/Kinetra#912](https://github.com/SMB-M87/Kinetra/pull/912), merged 2026-12-23 from `fix/908-broker-catch-up-windows`.*

## Problem

`main` is red: on Windows, `kinetra_mqtt_broker` fails now and then in *receivers that hang at the same time cost a publisher the time to catch up only once*, at `REQUIRE_FALSE(rig.answers(sender))` (jobs 158606927671 and 158625086199 on `main`, 158637788833 on #894). A publisher that a hung receiver should hold up is let go, while the test's clock stands still.

**The broker is wrong, not the test's timing.**

- With the clock standing still, only one thing lets that publisher go while the hung receiver stays connected: its backlog of 16 MiB got down to half. The receiver read nothing, so the connection itself took about 8 MB.
- Winsock's documented rule allows that: it takes a send of any size while at most one earlier send still waits. For a receiver that must catch up, the broker offered everything above half the backlog in **one** send (since 609538b7 in #895). One place that opens in the connection is then enough to "catch up".
- For the publisher that means: it goes on, fills the backlog again, and is held up for the whole `catch_up_time` a second time by a receiver that never read.

**Reproduced on Linux.** A preloaded `send` that follows that rule, with small socket buffers, gives the same test the numbers of the Windows logs: 33 messages until the publisher is held up, and with one place that opens later the same failure at line 1414 after exactly 151 good assertions of 152. The one send then holds 7,864,608 bytes. With the repair that failure is gone at every moment tried.

What opens the place on Windows after about 0.6 s was not measured; the repair does not depend on it.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Repair | A receiver that must catch up gets its backlog in pieces of a tenth of half the backlog, not in one send | One place that opens now counts for a tenth, so a hung receiver stays behind until its time is up |
| Why a tenth | One poll counts for at most a tenth of `catch_up_time`. Nine polls that each pass on two pieces still reach half in time; with one piece per poll the tenth comes too late and the receiver is dropped. A reader at the documented 320 kB/s frees more than one piece per poll of 250 ms, so it is not affected | A smaller piece would drop a good reader on a host that polls seldom; a larger one lets a hung receiver go sooner. The broker still writes as many pieces per poll as the connection takes |
| What is left | A connection that takes enough pieces without its receiver reading still counts as caught up: ten when the backlog is full, fewer when the connection had already taken part of it | The broker cannot see what a receiver reads, only what the connection takes. Then the publisher can still be held up a second time |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| One more send that the connection takes is no catching up | New: *a receiver that hangs has not caught up when its connection takes one more send*, for two backlogs; fails without the repair | `kinetra_mqtt_broker`, not on Windows |
| Receivers that hang at the same time cost the time once | Rewritten test, on every platform; fails when the broker lets the time run for one receiver at a time | `kinetra_mqtt_broker` |
| The time runs before a publisher waits for that receiver | New, from the old test; fails when the time runs only for a receiver somebody waits for | `kinetra_mqtt_broker`, not on Windows |

## What and why

Closes #908

**The repair** is one line in `Broker::State::write`.

**A new tool in the test:** `FullConnections` defines `send` in the test program. A connection that the test names takes two sends whole and then nothing, by Winsock's rule, until the test lets one finish; the system's buffers play no part. On Windows the system's own `send` cannot be replaced this way, so the two tests that use it do not run there.

**What changed in the tests, and why:**

- *receivers that hang at the same time…* now has two publishers, each held up by its own hung receiver and with a message waiting for the other's. Both must go on after exactly 2.5 s. The old form had a second weakness: its second receiver was stalled, but nobody waited for it yet. If its connection takes anything during the loop, its time rightly starts again, and the test would fail without a fault in the broker (seen with the repaired broker under the rule above, when the place opens after 825, 875 or 925 ms).
- That stalled receiver has its own test now, *the time to catch up of a receiver that hangs runs before a publisher waits for it*, on connections that the test keeps full. So the old scenario is still checked exactly, on Linux; it no longer runs on Windows.
- *a receiver that takes nothing in is dropped after the reply timeout…* had the same weakness: anything the connection takes starts the timeout again. It now checks that the drop comes after 1 s and before 3 s, with the same reason, long before the minute the receiver may take to catch up.
- *a large backlog and few polls…* let 100 ms pass on its clock per poll, but gave the connection only microseconds. The reader now also gets 5 ms of real time per poll.
- The other tests of #895 with exact times hold up a publisher first, and there a place that opens does not start the time again: no change.

## Verification

Risk level: Targeted (verify skill: a `.cpp` within one module, and its tests)

| Check | Result | Note |
| --- | --- | --- |
| Network suites, presets `headless`, `dev-fast`, `ci` and `asan` | passed | 181 tests each at the head; those that need Mosquitto are skipped here |
| New tests without the repair | fail, as they should | Without it the hung receiver is still there after its 2.5 s |
| Broker that charges per receiver, or only while somebody waits | tests fail, as they should | Two mutations of `advance` |
| Changed tests under Winsock's rule, a place opening at 13 moments; whole suite with up to three | passed | Run at 097a5347, before the two later test commits. Three older tests fail there before and after the repair: the preloaded `send` loses what waits when a connection closes, unlike Windows |
| Repeats of `kinetra_mqtt_broker` | 200 of 200 passed | Whole suite in `ci` at 097a5347; 48 of 48 for the 21 cases that wait for receivers, twelve at a time (load average 4.4 on 4 cores). At the head, in `headless`: 200 of 200 for the changed tests beside 16 of 16 for the whole suite, half of those with the runner's buffer sizes |
| Changed tests with 20 pairs of socket buffer sizes | 18 passed | With a send buffer of 16 KiB, far below any default, one pair fails as the old tests do, and one was stopped after 60 s |
| clang-format, Clang syntax check, `check_docs.py`, `check_copies.py`, `check_comments.py`, tests of `tools/` | passed | |
| CI at 097a5347 and 57ebca09 | both Windows jobs passed twice, `linux` failed twice | Only in the new test *a receiver that hangs has not caught up…*, at a backlog of 128 KiB. With the runner's socket buffers the connection had taken several pieces before the publisher was held up, so one more rightly reached half. Reproduced here with a send buffer of 256 KiB. The test now starts from a full connection; the broker did not change |
| CI at the head | pending, see the checks | The old failure came only now and then, so one green Windows run is weak evidence |

## Review notes

### For the next worker

- On Windows a successful send says nothing about how much the connection can hold: never offer a hung connection more in one call than you are willing to count as read.
- CI's Linux job runs `headless` first, and its sockets hold less than those of a cloud container: a test that fills a connection must not count on the size of its buffers.
- For the writer: the broker's page may say that each poll writes what the connection takes, down to half the backlog; that is still so, now in pieces.

Check: Targeted, 128k tokens (Agent total), 2 findings (nits; the first corrected in *Decisions*, the second, a test for the size of a piece, left for a later change to the broker)

Sessions: [worker](https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA) · check: subagent of the worker · [orchestrator](https://claude.ai/code/session_01PNJvEnV8mEcAJrkqcXh2EP)

Effort: 658.6k tokens written (≈ 1013 pages) · 112.4M read · $84.88 at 2026-12 prices, 16:33 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEpWVvoEv4y7UurbkJA","role":"manager","written":658568,"read":112361737,"usd":84.88,"model":"opus","at":"2026-12-23T16:33:00Z"} -->

https://claude.ai/code/session_01PNJvEpWVvoEv4y7UurbkJA

---
_Generated by [Claude Code](https://claude.ai/code)_
