<!-- wiki_publish: wiki:raw/comments/lab/labs/evo/tests/tournament.cmake.md -->
# Comments of labs/evo/tests/tournament.cmake

*Published from [`raw/comments/lab/labs/evo/tests/tournament.cmake.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/evo/tests/tournament.cmake.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/evo/tests/tournament.cmake` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````cmake
# Compare the legs of a three-entry tournament to the same duels called separately.
````

Before: `file(REMOVE_RECURSE "${TEST_DIR}")`

## Line 47

````cmake
# A tournament glides, as the school does (#713); a duel founds bodies unless told.
````

Before: `run_evo(duel --duel "${first}" "${second}" ${rules} --movement glide)`

## Line 103

````cmake
# One second leaves every entry level. Every pair plays twice, for four draws per entry.
````

Before: `run_evo(draws --tournament "${first}" "${first}" "${first}" --seconds 1)`

## Line 119

````cmake
# A snapshot containing just a hunter can give the same shareable code as a living hunter.
````

Before: `string(REPEAT "00000000" 435 genes)`
