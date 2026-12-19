<!-- wiki_publish: wiki:raw/comments/lab/labs/evo/src/clusters.cpp.md -->
# Comments of labs/evo/src/clusters.cpp

*Published from [`raw/comments/lab/labs/evo/src/clusters.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/evo/src/clusters.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/evo/src/clusters.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 38

````cpp
// max_element keeps the first of equals: the lowest tribe wins a tie.
````

Before: `const auto largest = std::max_element(cluster.tribes.begin(), cluster.tribes.end());`

## Line 46

````cpp
// namespace evo
````
