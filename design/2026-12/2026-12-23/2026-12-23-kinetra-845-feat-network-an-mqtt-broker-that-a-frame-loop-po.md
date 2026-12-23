# feat(network): an MQTT broker that a frame loop polls

*Pull request [SMB-M87/Kinetra#845](https://github.com/SMB-M87/Kinetra/pull/845), merged 2026-12-23 from `feat/222-mqtt-broker`.*

## Decisions

These are the choices the plan ([SMB-M87/Kinetra-Lab#1494](https://github.com/SMB-M87/Kinetra-Lab/pull/1494), step E3) left open.

| Decision | Choice | Why |
| --- | --- | --- |
| A client that reads too slowly | It is dropped when its backlog is full, or when it takes in nothing for `reply_timeout`; its last will goes out | The plan drops a slow client. Losing single messages without a word would leave it with a wrong picture |
| A client that asks a lot and does not read the answers | Above half a backlog the broker stops reading from it until it catches up. Below that, a packet whose answer would not fit, such as a subscribe that brings all retained messages, waits too | One client cannot fill its own backlog with answers |
| A connect that takes over an identifier, or needs a place when all are taken | It waits until everything those clients had sent has been read, at most half of `reply_timeout`, so that a client with the same timeout still hears the answer. Connects that came earlier go first. A client that takes in nothing is not waited for | A client that restarts between two polls would otherwise lose its last messages, and its last will would go out after a goodbye |
| A filter named more than once in one packet | Matched once against the retained messages, answered each time | One packet could hold up a frame for seconds |
| Too many clients | The connect is answered with return code 3, "server unavailable" | The client can show why. A known identifier may still take over its own place |
| A message above the size limit | Its sender is dropped | MQTT 3.1.1 has no way to refuse one message |
| A retained message above the limits | It is passed on but not kept, and the older one on that topic goes too | An old state that looks current is worse than none |
| Limits on retained messages | Both a number and a number of bytes | The bytes keep one subscription within a backlog, the number keeps the search for matches short |
| A client that asks for a kept session (`clean_session` 0) | It is accepted, and always hears "no session present" | The broker keeps no sessions, and the answer says so |
| A write to a client that fails | The broker stops writing to it and first reads what it had sent | A goodbye that had already arrived still counts, so no last will goes out by mistake |
| A client that is late: silent, not reading, no connect | Dropped when two polls in a row find it late | After a program stood still, its own client first gets a turn, whichever of the two is polled first |
| A client that asks for a name the broker gave to an unnamed one | It gets the name; the unnamed client gets another | The two have nothing to do with each other |
| User name and password | Accepted and ignored | The plan: this computer only, no password in this version |

## What and why

Part of #222, step E3: an MQTT 3.1.1 broker inside a program, so that i4sim can host its own and nobody has to install one. It builds on #840, which is in `integration/network`.

`kinetra::mqtt::Broker` (`network/mqtt_broker.h`) listens on 127.0.0.1 only. The caller calls `poll(now)` once per frame; there is no thread, and `poll` never waits.

**What a reader must learn from the wiki:**

- **Use:** `Broker{BrokerOptions{.port = 1883}}`, or port 0 for a free one, which `port()` then tells. A port that is taken throws `std::runtime_error` with a text to show, such as "The MQTT broker cannot listen on port 1883: the port is in use or not allowed". On the web the constructor throws that the broker is not available.
- **What it shows:** `connected()` and `identifiers()` give the clients in the order they came; a client without a name gets one, such as `client-1`, which changes when another client asks for that name. `problem()` is the last thing that went wrong, with the client's name; `dropped()` counts the clients the broker refused or closed.
- **What it does with QoS:** it delivers with QoS 0. A subscription that asks for more is granted 0, a message with QoS 1 is confirmed and passed on with 0, and a message with QoS 2 closes the connection.
- **Its limits**, all in `BrokerOptions`:

| Limit | Default | What happens there |
| --- | --- | --- |
| `max_clients` | 64 | A new client is refused with return code 3 |
| `max_packet_bytes` | 64 KiB | The sender is dropped |
| `max_subscriptions`, per client | 64 | That one subscription is refused, the others stand |
| `max_retained`, `max_retained_bytes` | 1024, 512 KiB | The message is passed on but not kept |
| `max_backlog_bytes`, per client | 1 MiB | The client is dropped |
| `reply_timeout` | 5 s | For the first connect, and for a client that takes in nothing: dropped |
| Keep-alive | The client's own | Silent for more than one and a half times that long: dropped |
| `max_greeting` (fixed) | 16 | Newer connections wait until one of those that have not sent a connect is done |
| `max_work_per_poll` (fixed) | 1 MiB | The rest waits for the next poll, and another client goes first |

`tcp::Socket` gains `send_small_packets_at_once()`, which the client's connect already did inside `tcp.cpp`. `accept` does not call it, so `ControlSocket` behaves as before.

**The check against Mosquitto** is the suite `kinetra_mqtt_mosquitto`: our client against a real Mosquitto broker, and `mosquitto_sub` and `mosquitto_pub` against ours. Without Mosquitto, CTest lists its cases as *Skipped*. With `KINETRA_REQUIRE_MOSQUITTO` set, a missing Mosquitto is a failure. CI's Linux job now installs Mosquitto and has a step of its own that sets it and also fails when the suite is gone.

A train step into `integration/network` gets only the light checks and skips that step. While this pull request was stacked on `feat/222-mqtt-client` the full CI ran on c05adaeb, and the step passed. It runs again in the train's own pull request into `main`.

Riding along: two checks each from the reviews of #840 and of this pull request, in the reviewer's checklist; the names of the video's files in the release-review skill; and one repair of CI: the documentation check failed without a word when the wiki moved during the job, the same fault as SMB-M87/Kinetra-Lab#1490.

## Verification

Risk level: Full (`include/kinetra/**` and `CMakeLists.txt`, the verify skill's table)

After the second round, on 056d44bd, with Kinetra's `main` (52c1443f) merged in through the train:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `KINETRA_REQUIRE_MOSQUITTO=1 ctest --preset dev-fast` | Passed, 2849 of 2849 |
| The MQTT suites, the Mosquitto suite and `kinetra_control` under `asan` | Passed, 205 of 205 |
| `kinetra_mqtt_broker_tests` 40 times, four at once, under `asan` | Passed each time |
| The new case about silent clients under load, on the broker as it was | Fails: none of the 17 is dropped |
| `tests/consumer` without graphics, on the merge fd17d661 | Built and passed, exit 0 |

After the first round, on f19bd707 (the commit after it changes only the reviewer's checklist):

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `KINETRA_REQUIRE_MOSQUITTO=1 ctest --preset dev-fast` | Passed, 2715 of 2715 |
| The MQTT suites, the Mosquitto suite and `kinetra_control` under `asan` | Passed, 202 of 202 |
| `kinetra_mqtt_broker_tests` 40 times, four at once, under `asan` | Passed each time |
| The new cases on the broker as it was | Six of the seven fail; the seventh, a newcomer after a stall, passed there too |
| `python3 -B -m unittest discover -s tools/tests` on ecfd6d0b | Passed, 799 run, 1 skipped |
| `clang-format`, `check_docs.py`, `check_copies.py`, `check_comments.py` | Passed |

After these runs only the case about a packet that waits was made smaller, to take less time; the broker suite then passed again under `dev` and `asan`, 60 of 60. **Windows and the web have not run on this code or on the newer head.** The train's pull request into `main` runs them.

The full CI ran on c05adaeb, before the train existed. Its job `lab` failed on three skatepark tests, not through this change: Lab's `main` recorded an engine from before #818, which SMB-M87/Kinetra-Lab#1500 has repaired since.

The other jobs:

| Job | Result |
| --- | --- |
| `linux`: `headless`, `ci`, `gles3`, the external consumer with graphics, and the step *MQTT against Mosquitto* | Passed; the Mosquitto step 7 of 7 |
| `windows (UCRT64)`, `windows (CLANG64)` | Passed, the broker's suite included; the Mosquitto suite is not built there |
| `web` | Passed, the broker's own case for the web included |
| `lab` | **Failed**, 3 of 2585, as above |

The local runs below were made on the same commit, with #840 at 7ada77e6 merged in and Mosquitto 2.0.18 installed.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_mqtt_packet_tests kinetra_mqtt_client_tests kinetra_mqtt_broker_tests kinetra_mqtt_mosquitto_tests kinetra_mqtt_memory_tests kinetra_control_tests kinetra_record_tests kinetra_episodes_tests`, `KINETRA_REQUIRE_MOSQUITTO=1 ctest --preset dev -R '^kinetra_(mqtt_broker\|mqtt_client\|mqtt_memory\|mqtt_mosquitto\|mqtt_packet\|control\|episodes\|record):'` | Passed, 231 of 231, no warnings: broker 36, Mosquitto 7, `kinetra_control` 48 |
| The same with `asan` | Passed, 231 of 231 |
| The broker and Mosquitto suites in a Release build with warnings as errors | Passed, 36 and 7 |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=OFF`, build and run `consumer` | Passed, exit 0 |
| `clang-format --dry-run --Werror` on all C++ files; `check_docs.py`; `check_copies.py` and `check_comments.py` with `--base origin/feat/222-mqtt-client` | Passed |
| `python3 -B -m unittest discover -s tools/tests` | Passed, 799 run, 1 skipped, in a clone whose `origin` is `SMB-M87/Kinetra` |

After the tester's findings, on 9c1c3917:

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `KINETRA_REQUIRE_MOSQUITTO=1 ctest --preset dev-fast` | Passed, 2708 of 2708 |
| The MQTT suites, the Mosquitto suite and `kinetra_control` under `asan` | Passed, 195 of 195 |
| `kinetra_mqtt_broker_tests` 40 times, eight at once, under `asan` | Passed each time |
| Each part of these fixes removed once | At least one case fails for each, except the one named in *Review notes* |
| `python3 -B -m unittest discover -s tools/tests` on ee01d4b4 | Passed, 799 run, 1 skipped |

The first two rows ran before one case, about a client that never stops sending, was cut from 20 polls to 5 to make it quicker; after that the MQTT suites passed again, 147 of 147 under `dev`, and the 40 rounds ran on the final text. An earlier form of this fix, 6a54e235, failed 35 of 40 such rounds: with tight limits it took one packet per poll.

After #840's review, on 72d933e5: dd704e79 merged in, and the broker hears a client out when it can no longer write to it. The commit after it changes only the reviewer's checklist. Windows and the web have not run on this code yet; on a7d03861, one merge earlier, `linux` and `web` passed and the Windows jobs were stopped by a newer push.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev`, `ctest --preset dev-fast` | Passed, 2692 of 2692 |
| The four MQTT suites, the Mosquitto suite and `kinetra_control` under `asan` | Passed, 179 of 179 |
| The new case about the goodbye, on the broker as it was | Fails: 4954 of 10000 messages heard, and the will sent |

Before the merge of 7ada77e6, on the broker code of c05adaeb:

| Check | Result |
| --- | --- |
| `kinetra_mqtt_broker_tests` 120 times, twelve at once, under `asan` | Passed each time |
| `kinetra_mqtt_mosquitto_tests` 40 times, eight at once, under `asan` | Passed each time |
| The Mosquitto suite with its programs moved away | 7 of 7 *Skipped*; with `KINETRA_REQUIRE_MOSQUITTO=1` they fail |
| `clang++ -std=c++20 -fsyntax-only` with the shared warnings and `-Werror` on the new and changed sources and tests | Passed |
| The longest `poll`, `-O2`, 60 clients that all hear a flood from four of them, with 1 or 64 filters each and empty or 60 kB messages | 1.2 to 4.0 ms |

## Review notes

- Look first at `serve`, `take_packets` and `busy` in `src/network/mqtt_broker.cpp`: they share out the work of one poll, and they decide when a client is not read. A client that was not read in a poll is not judged on its keep-alive.
- One part has no case of its own: a client that takes in nothing, has less than half a backlog and a packet waiting for room is not waited for. Without that part its successor waits until half of `reply_timeout` instead. The fixed amount of work per read, and forgetting that a client stalled once its connection has ended, have none either.
- A standstill of the program counts as waiting: when a client sent more than one poll takes, left, and its successor connected just before a standstill of about 3 s or more, part of its messages is lost and its will goes out.
- `must_wait` and `heard_out` decide when a connect waits for others; `serve` counts a client that has nothing more to say as progress, so that a waiting connect gets another turn in the same poll.
- Sixty-four deep filters against 1024 deep topics can still take roughly a quarter of a second in one poll, by the tester's measurement. Only programs on this computer can connect.
- `tcp::Socket::attempt()` tells a refused connection once; a second call says `done`. `Client` calls it once.
- A last will goes out through a queue, so a will that makes another client's backlog overflow cannot start a delivery inside a delivery.
- On Windows `kinetra_mqtt_mosquitto_tests` is an empty target, so the impact table's build command works there.
- `max_work_per_poll` is checked between packets. One packet with a topic of tens of kilobytes, matched against thousands of filters, still takes as long as it takes. No test covers this.
- `mosquitto_pub -q 2` keeps coming back after the broker closes its connection. The test sees the connection closed and the message delivered nowhere, then stops the program.
- A client that speaks MQTT 5 gets the 3.1.1 answer with return code 1. `mosquitto_sub -V mqttv5` does not understand it and keeps trying without a message. Mosquitto's tools speak 3.1.1 unless told otherwise.
- The test for Mosquitto asks for a free port and then gives it to Mosquitto. Another program could take it in between; the test then fails with Mosquitto's own message.

- The case about a goodbye that still counts runs on Linux only: on Windows a reset connection throws away what had arrived.

### For the next worker

- A program that hosts the broker and also talks through it uses a `Client` to 127.0.0.1, and polls both each frame. That client is in `connected()` and `identifiers()` too, so leave it out of a list of listeners.
- Destroying the broker sends no last wills: its clients see a lost connection.
- The broker forgets retained messages when it is destroyed, so publish the state again when `Client::connections()` goes up.
- Identifiers come from outside and may be long or hold odd characters: shorten and clean them before drawing.

Sessions: [manager](https://claude.ai/code/session_01PNJvEm3b5pwnZavKqzh9tm) · step E3: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEmootSHQHtbFESPyLs) · [reviewer](https://claude.ai/code/session_01PNJvEn6fQTrYKLYcf1xFt8) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
