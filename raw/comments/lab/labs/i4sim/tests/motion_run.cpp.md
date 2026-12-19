<!-- wiki_publish: wiki:raw/comments/lab/labs/i4sim/tests/motion_run.cpp.md -->
# Comments of labs/i4sim/tests/motion_run.cpp

*Published from [`raw/comments/lab/labs/i4sim/tests/motion_run.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/i4sim/tests/motion_run.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/i4sim/tests/motion_run.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 28

````cpp
// What the warm-up's last tick left: throughput and waiting count from there.
````

Before: `std::uint64_t warm_completed = 0, warm_active = 0;`

## Line 34

````cpp
// Counted, because a simulation that stops running ends the loop early.
````

Before: `for (; result.ticks < options.ticks && simulation.running(); ++result.ticks) {`

## Line 140

````cpp
// namespace i4sim::test
````
