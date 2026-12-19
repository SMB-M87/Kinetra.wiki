<!-- wiki_publish: wiki:raw/comments/lab/labs/i4sim/tests/invariants.cpp.md -->
# Comments of labs/i4sim/tests/invariants.cpp

*Published from [`raw/comments/lab/labs/i4sim/tests/invariants.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/i4sim/tests/invariants.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/i4sim/tests/invariants.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 13

````cpp
/// The text of a vector for a report, in millimeters.
````

Before: `std::string text(kinetra::Vec2 v) {`

## Line 19

````cpp
// namespace
````

Before: `std::string_view invariant_name(Invariant invariant) {`

## Line 38

````cpp
// The spacing of floats at the floor's largest coordinate bounds the length of a carry.
````

Before: `const float far = std::max(floor.x, floor.y);`

## Line 68

````cpp
// The simulation counts every touching pair once per tick, before it pushes the pair
````

Before: `const auto contact_ticks = simulation.motion().contact_ticks();`

## Line 69

````cpp
// apart; with SAFETY STOP on there is none, as each move stops short of the gap.
````

Before: `const auto contact_ticks = simulation.motion().contact_ticks();`

## Line 117

````cpp
// The first fault of the tick is the one reported; a tick counts once.
````

Before: `const auto fault = [&]() -> std::string {`

## Line 168

````cpp
// namespace i4sim::test
````
