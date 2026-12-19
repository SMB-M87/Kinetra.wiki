<!-- wiki_publish: wiki:raw/comments/lab/labs/shared/src/run_log.cpp.md -->
# Comments of labs/shared/src/run_log.cpp

*Published from [`raw/comments/lab/labs/shared/src/run_log.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/shared/src/run_log.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/shared/src/run_log.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 27

````cpp
// The log checks the category's form; a probe refuses a malformed one here, before the run.
````

Before: `if (equals != std::string_view::npos)`

## Line 111

````cpp
// Reporting must not throw out of a noexcept function either.
````

Before: `try {`

## Line 120

````cpp
// namespace kinetra_lab
````
