# feat(runtime): open the system's file dialog and answer in the frame's input

*Pull request [SMB-M87/Kinetra#678](https://github.com/SMB-M87/Kinetra/pull/678), merged 2026-12-22 from `feat/668-open-file-dialog`.*

## Problem

A desktop application can take a file only when a person drops it on the window (`Input::dropped`). Lab needs an OPEN A FILE button beside that, and Kinetra builds on SDL2, which has no file dialog.

## Decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Which dialog | The system's own: `zenity` or `kdialog` on Linux, `IFileOpenDialog` on Windows | No new library, and no change to SDL3 |
| Windows API | `IFileOpenDialog` with `FOS_NOCHANGEDIR` | Microsoft documents `OFN_NOCHANGEDIR` as ineffective for `GetOpenFileName`, and the working directory must stay |
| Where the answer arrives | `Input::file`, for one frame, beside `Input::dropped` | An application reads all its input in one place, and a test scripts it with a `SyntheticInput` |
| Starting the program | `posix_spawn` with the full path from the `PATH` and an argument list, never a shell | A title or a filter's name is only text: a title sits in `--title=…`, and kdialog's filters come after `--` |
| Which program | `kdialog` first when `XDG_CURRENT_DESKTOP` names KDE, else `zenity` first; the other one when the first is missing. Relative folders on the `PATH` are skipped | The dialog fits the desktop, and no program is taken from the working directory |
| No display | Without `DISPLAY` and `WAYLAND_DISPLAY` there is no dialog | Neither program can show one, and zenity then ends as if the person cancelled |
| When it is looked up | Once, when the window opens | An application may ask in every frame |
| Letters in a filter | An extension matches in capitals and small letters everywhere. zenity gets each letter as a set, `*.[tT][xX][tT]`; kdialog and Windows get `*.txt` | GTK matches a pattern by case, so zenity hid `RUN.TXT`; the other two ignore case themselves |
| An end that cannot be seen | When the application runs with `SIGCHLD` ignored, the answer comes from the program's output: a path is chosen, nothing is cancelled | The kernel then keeps no exit code. A program that breaks without output reads as a cancel there |
| The agent channel's sockets | Close-on-exec | The dialog is the first program the engine starts; after a crash an open dialog would keep the port |
| No owner window | The dialog is a window of its own on both systems | On Windows an owned dialog on another thread sends messages to the main thread, which can block while the application closes |
| Closing while it is open | Linux: the program's process group is killed and the program is waited for. Windows: the dialog's thread gets `WM_CLOSE` on its dialogs until it ends, for at most five seconds | No child and no thread stays, and a dialog that hangs cannot hold the application |

## Test plan

| Goal or scenario | Check | Level |
| --- | --- | --- |
| Chosen, cancelled and failed each last one frame | `kinetra_synthetic_input`, `kinetra_control` (scripted), `kinetra_engine_graphics` (a `Runtime` with a stand-in program) | unit, graphics |
| A second request is refused while one is open | `kinetra_file_dialog` with a stand-in program and on Windows' own dialog, `kinetra_engine_graphics` | unit, graphics |
| Filters and titles with spaces, quotes, a leading dash, separators | `kinetra_file_dialog`: the argument lists, and what a stand-in program received | unit |
| Linux: chosen, cancelled, failed, spaces and non-ASCII, no program, no display, closing while open | `kinetra_file_dialog` with stand-in programs | unit |
| Filters ignore case, and a choice or a cancel arrives with `SIGCHLD` ignored | `kinetra_file_dialog` | unit |
| The agent channel's port stays out of started programs | `kinetra_control` | unit |
| Windows: chosen with a non-ASCII path, cancelled, working directory kept, closing while open | `kinetra_file_dialog` drives the system's real dialog with window messages, in CI | unit |

## What and why

Closes #668

Part of SMB-M87/Kinetra-Lab#475 (step K1 of the plan in SMB-M87/Kinetra-Lab#1225).

An application can now let the person choose a file in the system's own dialog, while its frames go on:

1. **Ask** `runtime.can_open_file()` before showing a button. It says no on the web, and on a Linux desktop without `zenity` and `kdialog`; keep the hint to drop a file there.
2. **Request** `runtime.open_file({"OPEN A REPLAY", {{"Replays", {"txt"}}, {"Every file", {}}}})`. A filter is a name and its extensions without the dot; no extensions means every file. It returns `false` while a dialog is open or where none exists, and throws `std::invalid_argument` on a filter without a name or an extension with other characters than letters, digits and `. _ - +`.
3. **Read** `input.file` in a later frame: a `FileAnswer` that is `chosen` with its `path`, `cancelled`, or `failed` with its `reason`. It is there for one frame. The runtime also logs a failure as a warning in `runtime.file_dialog`.

For tests, `SyntheticInput` has `choose_file(path)`, `cancel_file()` and `fail_file(reason)`, and the interpreter has `input choose-file <path>`, `input cancel-file` and `input fail-file <reason>`.

A reader must also learn: a filter finds an extension in capitals and small letters alike; the path is UTF-8 on Windows and the file system's own bytes on Linux; the answer goes to whoever reads the next frame's input, as a dropped file does.

## Verification

Risk level: Full (Kinetra's impact table: a public header and more than one module)

On `8d09e62d`, with `main` at `a3142b92` merged in:

- `cmake --build --preset dev`, `ctest --preset dev-fast -j4`: 1932 of 1932 pass.
- `cmake --build --preset graphics --target kinetra_engine_runtime_tests`, `ctest --preset graphics -R '^kinetra_engine_graphics:'`: 102 of 102 pass.
- Each fix of the review round failed its test first: the choice and the cancel with `SIGCHLD` ignored, zenity's filters, the sockets without close-on-exec.
- `kinetra_file_dialog` built with AddressSanitizer and UndefinedBehaviorSanitizer: three runs, clean.
- clang-format 23.1.5; a Clang syntax check and a MinGW compile, warnings as errors, on the four C++ files of the review round; `check_comments.py`, `check_test_input.py`, `check_docs.py`, `check_copies.py`: clean.
- `python3 -B -m unittest discover -s tools/tests`: of 721 tests, 8 fail and 1 is skipped here; the 8 are in `test_check_docs.py`, which reads the repository's name from this clone's remote, written in lower case. In CI all pass.

The real programs, zenity 4.0.1 and kdialog 23.08.5, in the container on a virtual screen (Xvfb):

- In the first round: both showed a filter named `-Replays (old) \n; "x"` as text (its `;` as a comma), gave back a path with a space and `é`, reported a cancel, and left no process after closing while open.
- In the review round, started by hand with the filters the code writes: zenity's `*.txt *.tar.gz` hid `RUN.TXT` and `Mixed.Tar.Gz`, its sets show both; kdialog, here with Qt's own dialog, shows both with the plain patterns. KDE's own dialog in a Plasma session was not seen.

CI is green on `8d09e62d`: Linux, Windows (UCRT64 and CLANG64), web and the Lab check. Both Windows jobs' logs show the three cases on the system's own dialog passing: chosen with a non-ASCII path, cancelled, and closed while open, the last in under half a second for two dialogs.

**What only a person's desktop can still show:** whether the dialog opens in front of the application and gets the keyboard (Windows, and Linux under a real window manager or Wayland), and how it looks there.

## Review notes

- The dialog has no owner window, so a person can click the application while it is open; a second request is then refused.
- The review round changed one thing outside the dialog: `src/control/socket.cpp`, for the port.
- If the application crashes instead of closing, on Linux the dialog stays until the person closes it.

### For the next worker

- `can_open_file()` and `open_file()` are on `Runtime`, which a `Session` sees in `render()`; `advance()` gets the answer in its `Input`. So keep the click until the next `render()`, or pass a function in when the session is made.
- The answer has no sender: when the person leaves a session while its dialog is open, the menu or the next session reads it, and until that dialog ends `open_file()` returns `false` there too. Judge the file by its content, as for a dropped one.
- Do not send a request in a test's real `Runtime`: script the answer with `SyntheticInput`.

Sessions: [manager](https://claude.ai/code/session_01PNJvEnbqaqYG4bghuu53sw) · [tester](https://claude.ai/code/session_01PNJvEnY7qqEB35gwUKv68z) · [orchestrator](https://claude.ai/code/session_01PNJvEp1xSTVFXk52Mv3Nzd)

Effort: 200.1k tokens written (≈ 308 pages) · 37.0M read · $25.24 at 2026-12 prices, 02:04 UTC
<!-- kinetra-usage {"kind":"post","session":"session_01PNJvEnbqaqYG4bghuu53sw","role":"manager","written":200052,"read":37042951,"usd":25.23598944,"model":"opus","step_model":"opus","at":"2026-12-22T02:04:30Z"} -->

---
_Generated by [Claude Code](https://claude.ai/code)_
