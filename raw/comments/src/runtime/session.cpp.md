<!-- wiki_publish: wiki:raw/comments/src/runtime/session.cpp.md -->
# Comments of src/runtime/session.cpp

*Published from [`raw/comments/src/runtime/session.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/src/runtime/session.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `src/runtime/session.cpp` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 11

````cpp
// `previous` lives in the step, which run_frames() keeps: a browser calls the step after
````

Before: `return detail::run_frames(`

## Line 12

````cpp
// this function was left.
````

Before: `return detail::run_frames(`

## Line 20

````cpp
// A menu has no meaning without a launcher, so every request ends the run.
````

Before: `if (session.request() != SessionRequest::none)`

## Line 29

````cpp
// namespace kinetra
````
