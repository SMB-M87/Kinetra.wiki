# feat(view): SyntheticInput, a scripted input device, and Kinetra's tests on it

*Pull request [SMB-M87/Kinetra#138](https://github.com/SMB-M87/Kinetra/pull/138), merged 2026-12-01 from `feat/synthetic-input`.*

## Problem

Kinetra's tests wrote the input of a frame by assigning the fields of an `Input`: 47 lines assigning `pressed[...]` or `clicked`, plus wheel steps, typed text and pointer positions, in `launcher_tests.cpp`, `settings_view_tests.cpp`, `runtime_tests.cpp` and `presentation_tests.cpp`, behind local helpers (`pressing`, `holding`). An `Input` filled by hand has two mistakes that the runtime cannot make: the same object passed to two frames reports its edge twice, and a key can be held without ever having been pressed (`pressing({Key::shift}, {Key::control})` after an empty frame). Lab's capture tool and Lab's tests do the same ([refactor program, the capture tool](https://github.com/SMB-M87/Kinetra-Lab/wiki/2026-11-30-refactor-program#the-capture-tool)).

Goals:

1. `kinetra::SyntheticInput` turns key, button and wheel state into one `Input` per frame, with each edge exactly once, and gives the `Input` the window fills for the same events.
2. No test in Kinetra makes or fills an `Input` itself, and CI keeps it so.

Non-goals, each a later step of #124: `DebugMenu::row_point` and `SettingsOverlay::row_point`, Lab's tests and capture tool on `SyntheticInput`, and `intercept_time`. `launcher_frame()` was dropped from the program and does not come.

## Decisions

The device and its contract come from the refactor program; the rest was settled with the user in the review of this pull request, on 2026-12-01.

| Decision | Choice | Why |
| --- | --- | --- |
| A device, not helpers | `kinetra::SyntheticInput` in `include/kinetra/view/synthetic_input.h`, header-only and headless | The refactor program: one way to write input, in the engine, for the tool and every test in both repositories |
| Which frame reports what | An event (a key or button going down, the wheel, typed text, a lost focus) is in the first `next_frame()` after it and in no other; a state (held keys and buttons, the pointer) stays until the caller changes it | The same split as `Window::poll()` |
| Something that is already down | `press`, `tap`, `press_button` and `click` throw `std::logic_error` and change nothing | As recommended. A keyboard cannot send it, so it is a mistake in the script; chosen over ignoring it and over giving an edge as the window does |
| Something that is already up | `release` and `release_button` throw `std::logic_error` too, also after `lose_focus()` released everything | **Differs from the recommendation** (a release of something up does nothing): the user wants every call that changes nothing to be a mistake |
| The call for a frame | `next_frame()` | As recommended. It consumes the events, which `frame()` did not say |
| Mouse buttons | `press_button(MouseButton)` and `release_button(MouseButton)`, with `click(button = left)`; keys keep `press`, `release` and `tap` | **Differs from the recommendation** (overloads of `press` and `release`): the call says whether it is a key or a button |
| The rule for tests | No test makes or fills an `Input` itself, also not one that only places the pointer or holds nothing; the frames that belong together come from one device | As recommended. Chosen over a rule for edges, wheel and text only |
| What guards the rule | `tools/check_test_input.py` in the `linux` job, with its own tests | As recommended. Chosen over a line in the review checklist |

How a test reads now:

```cpp
SyntheticInput keys;
CHECK_FALSE(overlay.update(keys.press(Key::control).next_frame(), camera)); // pressed and held
CHECK_FALSE(overlay.update(keys.next_frame(), camera));                     // held, no edge
CHECK(overlay.update(keys.release(Key::control).next_frame(), camera));     // released: the panel opens
```

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Each edge once; state stays; the refused calls in both directions, for keys and both buttons, with nothing changed; tap and click; wheel sums; text in order; focus loss; all events of one frame; a copy; `Key::count` | Suite `kinetra_synthetic_input` (16 cases), each rule checked by mutation | Full (public header) |
| The device gives the `Input` the window fills | Graphics case *a SyntheticInput gives the Input the window fills for the same events*: 13 frames of keys, both buttons, the wheel, text and two lost focuses, sent as SDL events and as calls, every field compared per frame; checked by mutation | Full |
| The header is usable by an external consumer | `tests/consumer/main.cpp` takes its frames from a device | Full |
| No test makes or fills an `Input` itself | `python3 tools/check_test_input.py` on `tests/`: no finding; on `main`'s `launcher_tests.cpp` and `settings_view_tests.cpp`: 131 findings | Full |
| The check finds what it should and nothing else | `tools/tests/test_check_test_input.py` | Full |
| Behavior of the tested code unchanged | The launcher, settings, presentation and runtime suites pass with no production code changed | Full |

## What and why

- `kinetra::SyntheticInput` and `kinetra::MouseButton` (`include/kinetra/view/synthetic_input.h`): a scripted keyboard, mouse and wheel that gives the `Input` of each frame as `Runtime::poll()` fills it, and refuses what a keyboard and a mouse cannot do. No production code changed besides the new header and one comment in `input.h`.
- Kinetra's tests take every `Input` from it. Each harness (`Harness`, `DebugHarness`, `Menu`, `TypingMenu`) holds one device for its case. The helpers `pressing`, `holding` and `click_in_debug_menu` are removed.
- Two cases changed their frames, not what they assert. *shift ctrl switches the debug mode on and shows the menu then hides it* held Ctrl after an empty frame without pressing it; it now presses Ctrl, checks that this alone does nothing, and then presses Shift. *the debug button opens captures and closes the debug menu* clicked again while the button was still down; it now releases first.
- `tools/check_test_input.py` with its tests, a step in the `linux` job, and a section in `tools/README.md`.
- `tools/check_docs.py`: an underscore inside a word is no longer stripped as emphasis when a heading's anchor is made. GitHub keeps it, and the heading `check_test_input.py` is the first with two.
- Documentation: *Scripted input* in `docs/engine/runtime.md`, the header and suite rows in `src/runtime/README.md`, `tests/README.md` and `docs/testing.md`, `SyntheticInput` among the header-only view utilities in `docs/architecture.md`, and the rule for tests in `docs/testing.md`.

Part of #124 (first step; the issue stays open for the row points). Engine part of SMB-M87/Kinetra-Lab#240.

## Verification

On the head `4f12190`, which has `main` at `825154b` (#139) merged in, Ubuntu, in a cloud session:

- `cmake --workflow --preset ci` (Release, warnings as errors, graphics cases on software OpenGL): 614 of 614 passed, no warning.
- `cmake --workflow --preset headless`: 526 of 526 passed.
- External consumer with `-DCONSUMER_GRAPHICS=ON`, as CI builds it: builds and exits 0.
- `python3 tools/check_test_input.py`: no finding. `python3 -B -m unittest discover -s tools/tests`: 36 tests pass. `python3 tools/check_docs.py`: all links resolve. `clang-format --dry-run -Werror` on the tests and the view headers: clean.
- Mutation of `synthetic_input.h`, each restored afterwards and the suites green again:

  | Mutation | What fails |
  | --- | --- |
  | `press` of a key that is down does not throw | *a key that is down cannot go down again, and the device is unchanged* |
  | `release` of a key that is up does not throw | *a key that is up cannot go up, and the device is unchanged* |
  | `press_button` of a button that is down does not throw | *a button that is down cannot go down again and one that is up cannot go up* |
  | `release_button` of a button that is up does not throw | The same case and the key case, which releases a button after a lost focus |
  | `next_frame()` keeps `pressed` | 6 cases of the device's suite |
  | `lose_focus()` keeps the buttons; `next_frame()` keeps the wheel; keeps the text; `release` keeps the key held | The comparison with the window, for each of the four |

Before this round, on `91d65b7`, the pull request's CI passed on Ubuntu and on Windows (UCRT64 and CLANG64). Pending: CI on the new head.

## Review notes

Own review of the final diff against `main`, with the review checklist:

- **The comparison with the window leaves the pointer out.** The window reads the position from the mouse, which no event places; the case copies the window's position into the device. On Windows with sdl2-compat, pushed text events crash, as the existing input case notes, so the frames compare without typed text there.
- **The check reads lines, not types.** It does not see an empty `{}` passed where a function takes an `Input`; none is left in the tests, by reading. `tools/README.md` lists this under *Open points*. Lab's tests are not checked until they have moved.
- **The count.** The issue says 53 hand-set edges; 47 lines assigned `pressed[...]` or `clicked`. The difference was not traced; every such line is gone, which the check shows.
- The refused calls test their condition before the first change, and `tap` and `click` are a press followed by a release, so a refused tap leaves no edge; cases cover both.
- A new field of `Input` needs a call on the device, a line in the comparison with the window and a name in the check; `src/runtime/README.md` says so under *How to change it*.
- No capture shows this change; no media to refresh.

Open points: the later steps of #124 (`row_point` on both panels; then Lab's tests and tool, tracked in Kinetra-Lab#240).

https://claude.ai/code/session_01X7aQDEQnNTBNSLwCwEdAY2

---
_Generated by [Claude Code](https://claude.ai/code)_
