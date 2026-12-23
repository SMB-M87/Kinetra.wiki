# feat(network): the network train, MQTT packets, a client and a broker

*Pull request [SMB-M87/Kinetra#870](https://github.com/SMB-M87/Kinetra/pull/870), merged 2026-12-23 from `integration/network`.*

## What and why

The train `integration/network` brings `Kinetra::Network` into `main`: MQTT 3.1.1 (the protocol a broker passes messages on with) without a thread and without a library. Each step was tested and reviewed in its own pull request, where its decisions, limits and evidence are.

Part of #222

| Step | What it brings |
| --- | --- |
| #838 | The packets of MQTT to bytes and back, and the matching of topics with `+` and `#`; no sockets, so it also works in a browser |
| #840 | A client that a frame loop polls, and a stand-in in memory for tests. All socket code, that of `Kinetra::Control` included, moves to `src/network/tcp.cpp` |
| #845 | A small broker inside a program, on this computer only, polled in the same way; a suite against a real Mosquitto |

Its first user is i4sim, which publishes its state with `--mqtt` (SMB-M87/Kinetra-Lab#1532, part of SMB-M87/Kinetra-Lab#484).

Riding along:

- CI's Linux job installs Mosquitto, and a step of its own runs the suite against it and fails when Mosquitto or the suite is missing.
- `kinetra_add_doctest` takes `SKIP`, a text that makes CTest list a case as skipped. Without Mosquitto the suite uses it.
- Four checks marked as a trial in the reviewer's checklist, from the reviews of #840 and #845.
- The names of the video's files in the release-review skill.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**`, `CMakeLists.txt` and `.github/workflows/ci.yml`)

`main` at 52c1443f is in the train since f0d1189b, and at a2dd5455 its files are those of #845's last commit, 056d44bd. On that code:

- By #845's reviewer: the four MQTT suites, the Mosquitto suite with `KINETRA_REQUIRE_MOSQUITTO=1` and `kinetra_control`: 205 of 205 under `dev` and under `asan`.
- CI's light checks: green.
- CI's first full round, on a2dd5455: `linux` (with the step against Mosquitto), `web` and `lab` green. Both Windows jobs failed on one test of 2317, *a client that reads at once gets every large message*, which 96afdcdd repairs.

On 96afdcdd, which changes that test alone:

- CI's full round on this head: `linux` with the step against Mosquitto, `web`, `lab`, both Windows jobs and CodeQL green.
- `ctest --preset dev -R '^kinetra_mqtt_broker:'`: 61 of 61. GCC and Clang without warnings, clang-format clean.
- The old form fails on Linux too when the sockets' buffers are made small (4 KiB to 200 kB); the Windows form passes there at each size.
- The Linux form still fails 20 of 20 times when the broker does not write its backlog out before it drops a client.

## Review notes

The merge of `main` in f0d1189b had conflicts in two files, where both sides had added lines at the same place: `tests/consumer/main.cpp` and `tools/verify/impact.md`. Both sides' lines are kept; the consumer's exit codes after `main`'s new check go up by one. One commit was written for the train itself, 96afdcdd. The test's sender pushes 16 MB in a tight loop. A poll of the broker can take in about 500 kB of that, and Windows moves less than that to the reader between two such polls, so the backlog filled and the broker dropped the reader, as it promises. On Windows the test now keeps what is under way within the backlog. A check subagent of the manager reproduced the failure, read the commit and approved it.

**When a sender outruns the broker:** the broker takes in about 1 MiB of work per poll and leaves the rest in the socket, so the sender is slowed down, not refused. A receiver whose backlog is full is dropped: its connection closes, its last will goes out, `dropped()` goes up and `problem()` says "it reads too slowly and its backlog is full". What was in its backlog is lost. The receiver and the program that hosts the broker can see that; **the sender gets no sign**, also not with QoS 1, which only confirms that the broker has the message. The case *a client that reads too slowly is dropped at its backlog's limit, and the others get everything* asserts the drop, its text and the will on every system, Windows included.

**Known limit on Windows** (#872): in a burst of large messages this can also happen to a receiver that reads on every poll. 96afdcdd makes the large-message test weaker there: it no longer checks that a full backlog is written out before the drop. On other systems it checks what it did before.

### For the next worker

- Only the Linux form of that test guards the writing out of a full backlog. In use the limit is a burst of large messages, megabytes within a few frames; i4sim's state is small messages, at most twice per second each.

- The wiki waits for this merge: a page about the network module, the module in the architecture page, `network/` in Work-conventions-layout, and Engine-control-tests, which still names `src/control/socket.cpp` for what differs per system; that is `src/network/tcp.cpp` now. Each step's *What and why* says what a reader must learn.
- After #845's review one nit is open, for when this code changes again: a client that was late once and then speaks keeps its mark until a poll hears it out to the end (`mqtt_broker.cpp:466`).

Sessions: [manager](https://claude.ai/code/session_01PNJvEm3b5pwnZavKqzh9tm), then [its successor](https://claude.ai/code/session_01PNJvEmRgNdN31f2WC5H3bW) · testers and reviewers: in the steps' pull requests · check of 96afdcdd: subagent of the manager · [orchestrator](https://claude.ai/code/session_01PNJvEos3fLsL6k55sq74h1)

Effort: 45.8k tokens written (≈ 70 pages) · 13.6M read · $5.49 at 2026-12 prices, 05:55 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEmRgNdN31f2WC5H3bW","role":"manager","written":45805,"read":13603268,"usd":5.49,"model":"opus","at":"2026-12-23T05:55:00Z"} -->

https://claude.ai/code/session_01PNJvEmRgNdN31f2WC5H3bW

---
_Generated by [Claude Code](https://claude.ai/code)_
