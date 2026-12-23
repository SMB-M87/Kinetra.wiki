# fix(network): a publisher waits for receivers that keep up

*Pull request [SMB-M87/Kinetra#895](https://github.com/SMB-M87/Kinetra/pull/895), merged 2026-12-23 from `fix/872-broker-windows-burst`.*

## Problem

The broker reads on from a publisher while a receiver's backlog is nearly full, and drops that receiver at the first message that does not fit. On Windows the connection to a receiver moves less between two polls than one poll takes in, so a burst of large messages drops a receiver that empties its socket on every poll.

**Reproduced on Linux.** Windows cannot run in this container, so the first commit holds a test that forces the same condition everywhere: the reader takes at most 64 KiB per poll, while 40 messages of 400 kB arrive without a pause and the backlog is 2 MiB. The reader is dropped after 12 to 14 of 40 (three runs); Windows CI lost it after 12. The original case on both Windows CI jobs is the proof for Windows itself.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which option of the issue | **The publisher waits while its receivers catch up** | It removes the cause. A larger send buffer only moves the limit, and by an amount Windows decides. Only naming the limit leaves a reader that does its part being dropped |
| How it waits | A publish that does not fit in a receiver's backlog, also after writing out what the socket takes, stays with its sender; the broker reads no further from that sender | The broker already holds packets back this way for answers and takeovers. The sender then slows down through TCP |
| When it goes on | Once the receiver's backlog is down to half | Half always has room for the largest packet (`max_backlog_bytes` is at least twice `max_packet_bytes`), and it shows that the receiver catches up |
| How long at most | `BrokerOptions::catch_up_time`, 2.5 s by default, for one receiver to get down to half; after that the receiver is dropped as today, with the same reason | Half of `reply_timeout`, the same bound as a takeover. With the defaults that asks for about 210 kB/s on average, but a connection takes data in lumps: in the tester's runs a receiver at 250 kB/s was dropped once and one at 320 kB/s never. So count on 320 kB/s. At 0 the broker drops at once, as before |
| When that time starts | When the receiver stops taking anything in, or when the first message has to wait for it | A receiver that has hung for longer than that costs a publisher nothing more, and receivers that hang at the same time cost it the time only once |
| A program that stood still | One poll counts for at most a tenth of that time | Otherwise one long frame would drop a reader that had no chance to read |
| The keep-alive of a publisher that is held up | It does not run while a message waits, and starts again when that message goes on | The broker causes that wait, and a ping can be waiting behind the message (found by the tester and the review) |
| A takeover of a publisher that is held up | The newcomer waits at most half of `reply_timeout`, as before. Then the broker first passes on what the old connection had sent, up to 1 MiB, without waiting for receivers; one whose backlog is still full is dropped | Otherwise a `catch_up_time` above that half would lose messages |
| How fast a receiver can catch up | Each poll writes what its connection takes, until the backlog is down to half | With the usual 256 KiB per poll, a large backlog and few polls per second would drop a good reader |
| Last wills and retained answers | No change: wills still write the backlog out and then drop, and answers already wait | A will has no sender left to slow down |
| Public API | One new option, `catch_up_time` | The bound is part of the contract, so it has a name and a host can choose it |

**The price:** a publisher now goes at the pace of the slowest receiver of its messages, and so do the other receivers of those messages. Before, that receiver was dropped at once.

- **A receiver that hangs** with a full backlog costs this for at most `catch_up_time`, and then it is dropped. Receivers that hang one after another each cost their own time.
- **A receiver that is slow but keeps reading** costs it for as long as the publisher sends faster than that receiver reads, because each time it gets down to half in time, its time starts again.
- **The publisher's own pings wait in the same line.** Our own `Client` gives up after 5 s without an answer and connects again. That happens when more waits in front of the ping than the receiver reads in 5 s: about 1.6 MB at 320 kB/s.
- **Other publishers and their receivers go on,** and so do new connections, except in two cases. On a full broker a newcomer waits up to half of `reply_timeout` for its refusal. And when a publisher that is held up connects again under its own name, that connection and every newcomer after it wait as long.
- **One poll counts for at most a tenth of `catch_up_time`,** so a host that polls fewer than ten times in that time makes the wait longer.

**For the bidding over MQTT (SMB-M87/Kinetra-Lab#484):**

- `Client::publish` never waits, so a simulation step does not stall in it. What the broker does not take yet stays in the client's own backlog (1 MiB); once that is full, `publish` returns `false` and the message is lost.
- A step that waits for an answer to its bid can stall for up to `catch_up_time`, when a receiver of that bid hangs with a full backlog.
- That takes 1 MiB unread, on top of what the connection holds. With small messages a few times per second, a hung receiver is dropped after `reply_timeout` ("it stopped reading") long before that, and holds nobody up.
- A host that would rather lose a slow receiver than wait sets `catch_up_time` lower, or to 0.

**The lost Windows assertion** comes back as it was: the bound `most_under_way` goes, and *a client that reads at once gets every large message* sends all 40 without waiting on every platform. Because waiting could now hide a missing write-out, a separate test covers that: several wills in one poll, together larger than the backlog, all reach a reader that keeps up.

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| A reader that reads a little on every poll gets the whole burst | New test, `should_fail` removed | `kinetra_mqtt_broker` |
| The same burst on Windows, 40 messages without waiting | *a client that reads at once gets every large message*, without `most_under_way` | Both Windows CI jobs |
| A full backlog is written out before a drop | New test with wills in one poll | `kinetra_mqtt_broker`, also on Windows CI |
| A hung receiver holds its publisher up once, exactly until `catch_up_time`, and is then dropped | *a receiver that hangs holds its publisher up once…*: still there after 2.4 s, gone at 2.5 s, 40 more messages without a wait | `kinetra_mqtt_broker` |
| Everyone else goes on: another publisher, a healthy receiver, a newcomer | *while one receiver hangs, everyone but its publisher goes on*, with a clock that stands still | `kinetra_mqtt_broker` |
| Receivers that hang at the same time cost the time once | Own test, with two topics | `kinetra_mqtt_broker` |
| A receiver that comes back in time gets everything, also after a standstill of the program | Two tests: one hour in one step, and falling behind twice | `kinetra_mqtt_broker` |
| A receiver that reads too little for too long is dropped; one that leaves holds nobody up | Two tests | `kinetra_mqtt_broker` |
| A publisher that is held up and says goodbye, or is taken over, loses no message | Three tests, two of them with `catch_up_time` above half of `reply_timeout` | `kinetra_mqtt_broker` |
| A publisher keeps its connection during the wait and in the polls after it, although its ping waited | Two tests | `kinetra_mqtt_broker` |
| A large backlog and few polls per second do not make a good reader too slow | Own test, backlog 6 MiB at ten polls per `catch_up_time` | `kinetra_mqtt_broker` |
| `catch_up_time` 0 drops at once; below 0 or above a day is refused | Own test and *limits that cannot work are refused at once* | `kinetra_mqtt_broker` |

## What and why

Closes #872

A publisher now waits while a receiver that fell behind catches up, so a burst of large messages no longer drops a receiver that reads on every poll. The new option `BrokerOptions::catch_up_time` bounds that wait.

A reader of the wiki must learn, in *When a receiver cannot keep up* and *Its limits* of the broker's page: that a publisher waits, for how long, and every point of *The price* above; and that a takeover passes on what was still waiting. The paragraph about Windows goes.

## Verification

- `cmake --build --preset dev --target kinetra_mqtt_packet_tests kinetra_mqtt_client_tests kinetra_mqtt_broker_tests kinetra_mqtt_mosquitto_tests kinetra_mqtt_memory_tests` and `ctest --preset dev-fast -R '^kinetra_mqtt'`: pass; the Mosquitto cases were skipped here. The whole broker suite also passed four times at once.
- Breaking the fix on purpose, one part at a time (12 parts): the tests catch ten. Without checking a waiting message only once per poll, the tests did not finish in 50 s. Without writing out before a wait, they all pass: that only makes a burst slower.
- The tests that depend on timing also ran many times side by side under load (300 times the two that had failed now and then): no failure.
- clang-format, the Clang syntax check of the changed `.cpp` files, `check_docs.py`, `check_copies.py --base origin/main`, `check_comments.py` and `python3 -B -m unittest discover -s tools/tests`: pass.
- Windows, in [CI run 51310400603](https://github.com/SMB-M87/Kinetra/actions/runs/51310400603) on `a49a0ce`: both jobs (UCRT64 and CLANG64) pass, with *a client that reads at once gets every large message* sending all 40 without waiting, and *a backlog is written out before a last will drops a client that keeps up*. The Mosquitto cases pass in its `linux` job. The commit after it, with the points of the review, has its own run on this pull request.
- Each fix from the review was broken on purpose too: every one makes a test fail.
- *a client that stops reading is dropped after the timeout* failed now and then, also with the code of `main` once a pause was added. TCP's retry after about 200 ms let the broker write once more. The test now waits that out.

Risk level: Full (verify skill, a public header changed)

## Review notes

### For the next worker

- A test that needs a connection to be really full waits longer than 200 ms (`Rig::rest`, `Rig::answers`): TCP's first retry comes then.
- `Rig::send_until_held` in the broker tests fills a receiver until its publisher is held up, with a clock that stands still; tests of time then step the clock by 100 ms.
- One poll counts for at most a tenth of `catch_up_time`, so a test that jumps the clock ahead in one step does not reach the bound.

Sessions: [worker](https://claude.ai/code/session_01PNJvEnjvkikrztPymqSvcQ) · [tester](https://claude.ai/code/session_01PNJvEoD8dFki2dNL8F3hiR) · [reviewer](https://claude.ai/code/session_01PNJvEoAMBqmfkv97wW1hU8) · [orchestrator](https://claude.ai/code/session_01PNJvEmLWpXSYkVM29jGMWY)

Effort: 99.6k tokens written (≈ 153 pages) · 28.1M read · $9.71 at 2026-12 prices, 12:51 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnjvkikrztPymqSvcQ","role":"worker","written":99638,"read":28083131,"usd":9.71,"model":"opus","at":"2026-12-23T12:51:30Z"} -->

https://claude.ai/code/session_01PNJvEnjvkikrztPymqSvcQ

---
_Generated by [Claude Code](https://claude.ai/code)_
