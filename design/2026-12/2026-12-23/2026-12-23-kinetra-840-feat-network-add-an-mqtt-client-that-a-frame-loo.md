# feat(network): add an MQTT client that a frame loop polls without waiting

*Pull request [SMB-M87/Kinetra#840](https://github.com/SMB-M87/Kinetra/pull/840), merged 2026-12-23 from `feat/222-mqtt-client`.*

## Problem

i4sim is to talk over MQTT (SMB-M87/Kinetra-Lab#484). Step E1 (#838) made the packets; nothing in Kinetra could yet send them. This is step E2 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1494): a client that a frame loop polls and that never makes a frame wait.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| One place for system calls | `include/kinetra/network/detail/tcp.h` and `src/network/tcp.cpp`. `ControlSocket` and the client both use them, and every Winsock difference is in that `.cpp` | The plan's step E2. The header names no system type. `Kinetra::Control` therefore links `Kinetra::Network` |
| `ControlSocket` | Same public header and the same system calls in the same order; its tests are unchanged | The brief. The move is a commit of its own |
| One interface | `Messenger`: `poll(now)`, `publish`, `subscribe`, `unsubscribe`, `connected`, `connections`. `Client` is the network, `MemoryMessenger` on a `MemoryBus` is the stand-in | i4sim's rules can be tested without a socket |
| Time | The caller passes `now` to `poll`. Time that runs back counts as standing still | No test waits for a timeout, and there is no hidden clock |
| All input and output is in `poll` | It returns the messages that arrived. It reads and writes at most 256 KiB each per call; the last read may go 16 KiB over | A flood from the broker cannot hold a frame, and no inbox can grow unseen |
| A full backlog | The newest message is refused: `publish` returns `false` and `dropped()` counts it. What was accepted is never cut or reordered | The caller knows at once and can send a newer state in a later frame. Throwing away the oldest could cut a message that is half sent |
| No connection | `publish` returns `false` and keeps nothing. `connections()` rises at each new connection | Old state and old bids are worth nothing later. A publisher that sees the number rise sends its whole state again |
| A message above `max_packet_bytes` | Skipped as it streams in and counted in `oversized()`; the connection stays | The plan: a message that is too large is ignored. If it closed the connection, one large retained message would keep the client out forever |
| Another packet above that limit | A SUBACK may be as long as the longest subscription still waiting for its answer. Anything else closes the connection | A refused subscription is always named, and the broker cannot make the client store more than it asked for |
| Any other breach by the broker | The connection closes, `problem()` says why, and the client tries again. A message with QoS 1 is a breach too, because the client asks for QoS 0 only | There is no safe way to read on |
| A dead broker | A ping goes out when nothing was sent **or** nothing was received for `keep_alive`. No answer within `reply_timeout` of the moment the ping left the backlog ends the connection, and so does a broker that reads nothing for that long | A client that keeps publishing would otherwise never ping, and never notice |
| A program that stood still | `poll` reads before it looks at the time | An answer that was waiting still counts |
| Pauses between attempts | They double from 0.5 s to 30 s, and start again at 0.5 s only after a connection that lasted at least the longest pause | A broker that accepts and closes at once does not get a fast loop |
| Last will | `disconnect()` only starts leaving: the state is `leaving`, and nothing goes out before the next `poll`. Each `poll` then sends what is left of the backlog and the goodbye, and reads on until the broker closes. After that the state is `closed`, and `left_cleanly()` is true when the broker closed after the goodbye had gone out and the system reports no error on the connection. It ends as not clean when the broker takes nothing for `reply_timeout`, or stays open that long after the goodbye. Destroying the client says no goodbye, so the will is sent | Closing at once with input still arriving resets the connection and loses the last state. The safe case needs no code: a program that ends in any way is reported as gone |
| A write that fails | The client stops writing and reads on until nothing is left, then counts the connection as lost | What the broker sent before it left still arrives |
| Subscriptions | Kept as a list of filters: each is announced once per connection, and before any message published after it. A refused one is named in `problem()` | Subscribing twice, or offline, needs no care from the caller |
| Addresses | An IPv4 address or `localhost`; anything else throws `std::invalid_argument` | The plan: looking up a name can hold a frame |
| Web | The constructor throws `std::runtime_error`, as `ControlSocket` does; the interface and the version in memory work there | A browser has no TCP |
| User name and password | No options for them | The plan leaves them out of this version |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| The control socket is as before | Its suites, unchanged | Unit, asan |
| Connect, last will, order, QoS 0, retain | A scripted peer in the test, on port 0 | Unit, asan |
| Half a packet, a dropped connection, a broker that reads nothing, a connection that hangs | The same peer; a call that waited would hang the test | Unit, asan |
| Keep-alive, timeouts and pauses, to the millisecond | Time passed in | Unit, asan |
| Subscribing again after a reconnect | What is still wanted, in one packet | Unit, asan |
| Full backlog, messages that are too large, a flood | Every accepted message arrives whole and in order; one poll stays within its share | Unit, asan |
| The stand-in follows the same rules | Wildcards, retained messages, will, drop and restore | Unit, asan |

## What and why

Part of #222.

`Kinetra::Network` gains an MQTT client with a stand-in in memory. Neither has a thread. One small fix to E1's code rides along, from its review: a wrong SUBACK code and reserved bits in a SUBSCRIBE are now refused with their real cause instead of "QoS 3 does not exist".

What a reader must learn, for the page about the network module that is written once the train lands:

- How to use it in a frame: `poll(now)` once, handle what it returns, then publish. What is published leaves at the next `poll`.
- The rule of the full backlog, and why a publisher watches `connections()`.
- The difference between `disconnect()` and destroying the client, and that a program polls until `closed` to leave cleanly.
- The page Engine-control-tests still says to keep everything that differs per system in `src/control/socket.cpp`; that is `src/network/tcp.cpp` now.
- That a `MemoryBus` must outlive its messengers, that a `MemoryMessenger` is connected from the start, and that `drop()` and `restore()` play a lost connection.
- The architecture page: `Kinetra::Control` now links `Kinetra::Network`, which holds all socket code.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

This is a train step, so CI runs only its light checks and the local run is the build evidence.

| Check | Result |
| --- | --- |
| `cmake --build --preset asan --target kinetra_mqtt_client_tests kinetra_mqtt_memory_tests kinetra_mqtt_packet_tests kinetra_control_tests kinetra_record_tests kinetra_episodes_tests`, `ctest --preset asan -R '^kinetra_(mqtt_client\|mqtt_memory\|mqtt_packet\|control\|record\|episodes):'` | Passed, 171 of 171: client 25, memory 4, packets 30, control, record and episodes 112 |
| The same with `dev` | Passed, 171 of 171, no warnings |
| After the review's findings were fixed: `cmake --build --preset dev`, `ctest --preset dev-fast` | Passed, 2648 of 2648 |
| After the same fix: the client, memory, packet and control suites under `asan` | Passed, 135 of 135 |
| The client suite 60 times, eight at once, under `asan`, and the new case about unread messages 200 times each under `dev` and `asan`, before a reconnect was added to that case; the client suite 60 times more under `asan` on the last commit | Passed each time |
| Each part of the fixes after the tester's round removed once | At least one case fails for each, except the two named in *Review notes* |
| `kinetra_mqtt_client_tests` 80 times, eight at once, under `asan` | Passed each time |
| `clang++ -std=c++20 -fsyntax-only` with the shared warnings and `-Werror` on the network and control sources and the new tests, before E1's fix was added | Passed |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=OFF`, build and run `consumer` | Passed, exit 0 |
| `clang-format --dry-run --Werror` on the changed C++ files; `check_docs.py`, `check_copies.py` and `check_comments.py` (both with `--base origin/integration/network`), `check_test_input.py` | Passed |
| `python3 -B -m unittest discover -s tools/tests` | Passed, 799 run, 1 skipped, on 9923930a in a checkout whose `origin` is `SMB-M87/Kinetra` |

**Windows was not built with the project's presets, and nothing ran there.** What was done instead: MinGW's cross compiler on Linux compiled and linked the client, packet and control suites without warnings. How Winsock behaves is still unproven.

**The web build was not made.** The three network sources pass a syntax check with `__EMSCRIPTEN__` defined, no more.

Also not run: the consumer with graphics, and Lab built on this engine. The train's pull request into `main` runs them.

## Review notes

- Three things to look at first on Windows: `attempt_of` in `src/network/tcp.cpp` (a refused connect shows up in `select`'s third set), a refused port, which Windows reports only after about two seconds, and `disconnect()`.
- `left_cleanly()` keeps one narrow gap: a broker that closed for a reason of its own, with input still unread here, and whose reset is still under way when that input has been read. On one computer the reset is there at once.
- Two parts have no case of their own. The failed `shutdown` and the pending error cover each other on one computer; with both removed, the case about a broker that was gone fails. The end of a broken write on `would_block` is a safety net: a scripted peer always gives `closed` or `failed` there.
- On Windows a reset connection throws away what had arrived, so there a failed write can still lose messages; nothing on our side can prevent it.
- Three client cases run on Linux only: messages left unread at a reset, which are counted in `/proc/net/tcp`; a connection that hangs needs Linux's way of ignoring a full queue; and the case of the program that stood still needs an answer that is there at once.
- `wait_readable` and `wait_writable` still use `select`, as `ControlSocket` did, so on Linux they cannot take a handle of 1024 or higher. The client does not call them.
- A ping counts as sent once the operating system has taken it. On a link so slow that the system's own send buffer takes longer than `reply_timeout` to empty, a working broker can still be dropped; a longer `reply_timeout` is the way out. No test covers this.
- There is no random part in the pauses: many clients of one broker would come back at the same moments.

### For the next worker

- For the broker (E3): `tcp::Socket::listen` and `accept` are ready, but `accept` leaves small packets waiting for each other (Nagle's algorithm), because `ControlSocket` shares it. In a test this held a second small message back.
- `decode` with a small limit gives `too_large` without a size. The client asks again with the largest limit and only the header, which gives `incomplete` with the size to skip.

Sessions: [manager](https://claude.ai/code/session_01PNJvEm3b5pwnZavKqzh9tm) · step E2: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEmAfyKkbVHprmPn7Et) · [reviewer](https://claude.ai/code/session_01PNJvEpSkh1wVK2oCknvgsV) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
