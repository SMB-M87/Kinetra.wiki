<!-- wiki_publish: wiki:raw/comments/lab/tools/verify/CMakeLists.txt.md -->
# Comments of tools/verify/CMakeLists.txt

*Published from [`raw/comments/lab/tools/verify/CMakeLists.txt.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/verify/CMakeLists.txt.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/verify/CMakeLists.txt` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````cmake
# The unit tests of verify_impact.py and of its table, as one CTest case. They need Python 3
````

Before: `find_package(Python3 COMPONENTS Interpreter)`

## Line 2

````cmake
# and run on Linux, where the tool runs; the Windows builds skip them.
````

Before: `find_package(Python3 COMPONENTS Interpreter)`
