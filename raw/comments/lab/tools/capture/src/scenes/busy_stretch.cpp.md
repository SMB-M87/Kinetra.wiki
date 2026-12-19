<!-- wiki_publish: wiki:raw/comments/lab/tools/capture/src/scenes/busy_stretch.cpp.md -->
# Comments of tools/capture/src/scenes/busy_stretch.cpp

*Published from [`raw/comments/lab/tools/capture/src/scenes/busy_stretch.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/capture/src/scenes/busy_stretch.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/capture/src/scenes/busy_stretch.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 18

````cpp
// Built anew for every click: a click opens and closes sections and lists.
````

Before: `const auto menu = controller.menu();`

## Line 32

````cpp
// The session's frame without open panels, in debug mode as in the capture.
````

Before: `const auto advance = [&](const kinetra::Input &input) {`

## Line 37

````cpp
// Space starts the floor, as in the capture: down for one step, up for the next.
````

Before: `kinetra::SyntheticInput input;`

## Line 71

````cpp
// namespace capture
````
