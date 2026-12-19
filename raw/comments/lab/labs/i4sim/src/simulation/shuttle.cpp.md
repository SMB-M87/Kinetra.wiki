<!-- wiki_publish: wiki:raw/comments/lab/labs/i4sim/src/simulation/shuttle.cpp.md -->
# Comments of labs/i4sim/src/simulation/shuttle.cpp

*Published from [`raw/comments/lab/labs/i4sim/src/simulation/shuttle.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/i4sim/src/simulation/shuttle.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/i4sim/src/simulation/shuttle.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 9

````cpp
// A new member is under way, so a pause that was running no longer holds.
````

Before: `arrived_.reset();`

## Line 21

````cpp
// Arrival turns a manual goal automatic, so only a moving mover still needs a manual
````

Before: `std::erase_if(members_, [&](const Member &member) {`

## Line 22

````cpp
// one; an automatic goal while moving means production or parking took the mover.
````

Before: `std::erase_if(members_, [&](const Member &member) {`

## Line 50

````cpp
// namespace i4sim::detail
````
