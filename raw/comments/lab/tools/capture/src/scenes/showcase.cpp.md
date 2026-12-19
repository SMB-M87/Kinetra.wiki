<!-- wiki_publish: wiki:raw/comments/lab/tools/capture/src/scenes/showcase.cpp.md -->
# Comments of tools/capture/src/scenes/showcase.cpp

*Published from [`raw/comments/lab/tools/capture/src/scenes/showcase.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/capture/src/scenes/showcase.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/capture/src/scenes/showcase.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 16

````cpp
/// Longest cycle the measurement waits for, in seconds of steps; the showcase scenes take
````

Before: `constexpr double longest_cycle_seconds = 120;`

## Line 17

````cpp
/// about a quarter of it.
````

Before: `constexpr double longest_cycle_seconds = 120;`

## Line 19

````cpp
// namespace
````

Before: `int showcase_cycle_steps(const std::filesystem::path &blueprint) {`

## Line 31

````cpp
// The session's frame without open panels, in debug mode as in the capture.
````

Before: `const auto advance = [&](const kinetra::Input &input) {`

## Line 36

````cpp
// A scene loads running: no Space. The first step matches the clip's step before it records.
````

Before: `kinetra::SyntheticInput idle;`

## Line 40

````cpp
// A restart builds a new simulation whose movers set off at once, so both repeat modes
````

Before: `bool standing = false;`

## Line 41

````cpp
// end a cycle with a departure after a standstill.
````

Before: `bool standing = false;`

## Line 57

````cpp
// namespace capture
````
