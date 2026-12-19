<!-- wiki_publish: wiki:raw/comments/lab/labs/dotio/src/entities/crates.cpp.md -->
# Comments of labs/dotio/src/entities/crates.cpp

*Published from [`raw/comments/lab/labs/dotio/src/entities/crates.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/dotio/src/entities/crates.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/dotio/src/entities/crates.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 11

````cpp
// One crate in each loaded room; no AI or navigation state belongs to these bodies.
````

Before: `for (int row = 6; row < Grid::rows - 6; ++row)`

## Line 50

````cpp
// Iterative contacts let crates transfer momentum and settle against walls.
````

Before: `for (int pass = 0; pass < 6; ++pass) {`

## Line 85

````cpp
// namespace dotio
````
