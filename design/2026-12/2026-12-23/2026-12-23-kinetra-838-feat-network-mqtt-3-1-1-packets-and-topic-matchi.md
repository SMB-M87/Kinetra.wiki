# feat(network): MQTT 3.1.1 packets and topic matching

*Pull request [SMB-M87/Kinetra#838](https://github.com/SMB-M87/Kinetra/pull/838), merged 2026-12-23 from `feat/222-mqtt-packets`.*

## Problem

i4sim is to talk over MQTT (SMB-M87/Kinetra-Lab#484), and Kinetra has no code for that protocol. This is step E1 of [the plan](https://github.com/SMB-M87/Kinetra-Lab/pull/1494): only the bytes and the topics. The client with its socket is step E2.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| A module of its own | `Kinetra::Network` in `include/kinetra/network/` and `src/network/`, namespace `kinetra::mqtt`; it links no other module | The plan's step E1. A program that only needs the packets does not pull in the simulation |
| A partial packet and a damaged one | `decode` returns a status. `incomplete` comes with `bytes`, the size the stream must reach before another call can say more: the whole packet's size once its header is known. `malformed` comes with a reason, no packet and no size | A reader on a socket waits for the first and closes the connection on the second. It never throws on received bytes, because anyone can send anything |
| The limit on size | A required argument, `max_packet_bytes`, counted over the whole packet with its header. `too_large` is returned as soon as the header is there | The caller never has to buffer a body it will refuse. There is no default, so nobody forgets to choose |
| What the first byte and the length already prove | A reserved type, wrong flags, and a wrong length for a packet of fixed size are refused before the body arrives | Waiting for more bytes would not change the answer |
| Not supported: QoS 2 | A QoS 2 PUBLISH, PUBREC, PUBREL, PUBCOMP, a will with QoS 2 and a SUBACK that grants it give `unsupported`. Such a PUBLISH and every PUBREC, PUBREL and PUBCOMP are refused on their first byte, whatever follows. In a CONNECT or a SUBACK that is also damaged, `malformed` wins | The plan sends with QoS 0. `Qos` has only 0 and 1, so no caller can meet a level the module cannot carry out |
| A SUBSCRIBE that asks for QoS 2 | Read as asking for QoS 1, the highest level the module has | A broker may grant less than was asked, so a tool such as `mosquitto_sub -q 2` can still subscribe to the broker of step E3 |
| Not supported: other versions | A CONNECT of MQTT 3.1 or 5 gives `unsupported_version`, read before the fields that differ between versions | A broker (step E3) must answer it with return code 1, which it could not do if it looked damaged |
| UTF-8 | Overlong forms, surrogates, code points above U+10FFFF, cut-off sequences and U+0000 are refused. Control characters and U+FEFF are accepted | The first group is forbidden by MQTT 3.1.1, the second only advised against, and refusing it would cut off a client that follows the rules |
| Topic names and filters | A name (also a will's) is not empty and has no `+` or `#`; in a filter each wildcard is a whole level and `#` is the last. `topic_matches` gives `false` for a name or filter that is not valid, and a filter that starts with a wildcard does not match a name that starts with `$` | MQTT 3.1.1's rules |
| An empty client identifier without a clean session | `decode` accepts it, `encode` refuses it | A client may not send it, but a broker must be able to answer it with return code 2 |
| A remaining length written in more bytes than needed | Accepted, up to four bytes | MQTT 3.1.1 gives the longest form, not a shortest one |
| Packing a packet that breaks the protocol | `encode` throws `std::invalid_argument` with the reason | That is a mistake of the caller, not of the network |
| Payload and password | `std::string`, any bytes | i4sim's messages are text, and a `std::string` also holds binary data |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Every packet type both ways | 16 byte sequences, compared as hex after packing and as values after unpacking | Unit |
| Remaining length | Both sides of each step from one to four bytes, up to the largest value; five bytes refused | Unit |
| A cut-off stream | Every prefix of every example is `incomplete` with the right size | Unit |
| A damaged packet | 28 named damages, wrong first bytes, and every example cut short under a length that matches | Unit, asan |
| No read outside the bytes | 20,000 random and 40,000 damaged packets, seeded; what unpacks also packs and unpacks to the same value | Unit, asan |
| Topics | 35 filter and name pairs, valid and invalid names and filters | Unit |

**Where the bytes come from.** The examples were written by hand from MQTT 3.1.1's byte layout as the author knows it, not made by the encoder under test. The text of the standard could not be opened from this session (its site is blocked here), so no example is claimed to be a copy of one in the standard. The reviewer compared all 16 with packets from an independent library (`mqtt-packet` 10.0.0): equal byte for byte. The run against a real Mosquitto follows in step E3.

## What and why

Part of #222.

`Kinetra::Network` turns the eleven packets of MQTT 3.1.1 that QoS 0 and 1 need into bytes and back, and matches topics with `+` and `#`. It has no sockets and no threads, so it runs everywhere, also in a browser.

What a reader must learn, for the page about the network module that is written once the train lands:

- How to read a stream: call `decode` on the bytes so far; on `complete` drop `bytes` from the front and call again; on `incomplete` read on until there are `bytes`; on anything else close the connection.
- The difference between `malformed`, `unsupported`, `unsupported_version` and `too_large`, and what a client or broker does on each.
- What the module leaves out: QoS 2, other versions, sockets, sending again.
- The layers in `Work-conventions-layout.md` gain `network/`.
- The architecture page's list of modules and targets gains `Kinetra::Network`, which depends on nothing.

## Verification

Risk level: Full (verify skill, step 2: `include/kinetra/**` and `CMakeLists.txt`)

This is a train step, so CI runs only its light checks and the local run is the build evidence.

| Check | Result |
| --- | --- |
| `cmake --build --preset dev --target kinetra_mqtt_packet_tests`, `ctest --preset dev -R '^kinetra_mqtt_packet:'` | Passed, 29 of 29, no warnings |
| `cmake --build --preset asan --target kinetra_mqtt_packet_tests`, `ctest --preset asan -R '^kinetra_mqtt_packet:'` (AddressSanitizer and UndefinedBehaviorSanitizer) | Passed, 29 of 29 |
| `clang++ -std=c++20 -fsyntax-only` and `g++ -std=c++20 -O3 -DNDEBUG -c` with the shared warnings and `-Werror`, on both sources and the test | Passed |
| `cmake -S tests/consumer -B <dir> -G Ninja -DKINETRA_SOURCE="$PWD" -DCONSUMER_GRAPHICS=OFF`, build and run `consumer` | Passed, exit 0 |
| `clang-format --dry-run --Werror` on the changed C++ files | Passed |
| `check_docs.py`, `check_copies.py`, `check_comments.py` (both with `--base origin/integration/network`), `check_test_input.py` | Passed |
| `python3 -B -m unittest discover -s tools/tests` | Passed, 799 run, 1 skipped, in a checkout whose `origin` is `SMB-M87/Kinetra`. In a clone from `SMB-M87/kinetra` (lower case) 8 tests of `test_check_docs.py` fail on the spelling alone |
| The consumer with graphics, Windows, the web build, and Lab built on this engine | Not run; the train's pull request into `main` runs them |

## Review notes

- The largest packet is not in the suite, because it needs several hundred megabytes. The tester checked it by hand.
- The wiki is not changed here; the page follows when the train lands.

### For the next worker

- `decode` copies the packet out, so the buffer can be cut right after the call.
- A client that keeps its receive limit small sees `too_large` and must close: there is no way to skip one packet.
- For E3: a client that asks for QoS 2 in a SUBSCRIBE reads as asking for QoS 1; grant 0 or 1.

Sessions: [manager](https://claude.ai/code/session_01PNJvEm3b5pwnZavKqzh9tm) · step E1: subagent of the manager · [tester](https://claude.ai/code/session_01PNJvEnYJkkBS2fV3oH5psc) · [reviewer](https://claude.ai/code/session_01PNJvEmSdvBLjtpwgCi4sQP) · [orchestrator](https://claude.ai/code/session_01PNJvEnM2MdufZBFfMhvxbe)

Effort: counted by the orchestrator at the merge


---
_Generated by [Claude Code](https://claude.ai/code)_
