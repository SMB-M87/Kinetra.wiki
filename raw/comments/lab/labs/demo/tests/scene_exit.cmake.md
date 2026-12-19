<!-- wiki_publish: wiki:raw/comments/lab/labs/demo/tests/scene_exit.cmake.md -->
# Comments of labs/demo/tests/scene_exit.cmake

*Published from [`raw/comments/lab/labs/demo/tests/scene_exit.cmake.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/demo/tests/scene_exit.cmake.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/demo/tests/scene_exit.cmake` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````cmake
# Runs `PROGRAM --scene SCENE` and passes when it exits with 2, the code of a scene file that is
````

Before: `execute_process(COMMAND "${PROGRAM}" --scene "${SCENE}" RESULT_VARIABLE code OUTPUT_QUIET ERROR_QUIET)`

## Line 2

````cmake
# missing or has problems; CTest's PASS_REGULAR_EXPRESSION alone ignores the exit code.
````

Before: `execute_process(COMMAND "${PROGRAM}" --scene "${SCENE}" RESULT_VARIABLE code OUTPUT_QUIET ERROR_QUIET)`
