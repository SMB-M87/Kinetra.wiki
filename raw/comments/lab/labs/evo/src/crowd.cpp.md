<!-- wiki_publish: wiki:raw/comments/lab/labs/evo/src/crowd.cpp.md -->
# Comments of labs/evo/src/crowd.cpp

*Published from [`raw/comments/lab/labs/evo/src/crowd.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/evo/src/crowd.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/evo/src/crowd.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 10

````cpp
/// `count` scaled by `share`, rounded to the nearest whole number.
````

Before: `int scaled(int count, double share) {`

## Line 15

````cpp
// namespace
````

Before: `WorldSettings crowd_settings(WorldSettings base, int population) {`

## Line 21

````cpp
// Area grows with the share, so each side with its square root: the density stays.
````

Before: `const auto side = static_cast<float>(std::sqrt(share));`

## Line 39

````cpp
// namespace evo
````
