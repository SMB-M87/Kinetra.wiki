<!-- wiki_publish: wiki:raw/comments/lab/labs/evo/src/school/school_run.cpp.md -->
# Comments of labs/evo/src/school/school_run.cpp

*Published from [`raw/comments/lab/labs/evo/src/school/school_run.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/evo/src/school/school_run.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/evo/src/school/school_run.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 9

````cpp
/// Thrown from a graduation while the run is stopping, to leave the job early.
````

Before: `struct Stopped {};`

## Line 11

````cpp
// namespace
````

Before: `SchoolRun::SchoolRun(Job job, std::size_t pupils, Start start) : pupils_(pupils), start_(start) {`

## Line 31

````cpp
// Left before its end: nobody takes founders from it.
````

Before: `founders_.clear();`

## Line 36

````cpp
// Release: what the job wrote is seen by the thread that reads done() as true.
````

Before: `done_.store(true);`

## Line 65

````cpp
// namespace evo::school
````
