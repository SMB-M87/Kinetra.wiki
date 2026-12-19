<!-- wiki_publish: wiki:raw/comments/lab/tools/evo_observe/tests/test_pace.py.md -->
# Comments of tools/evo_observe/tests/test_pace.py

*Published from [`raw/comments/lab/tools/evo_observe/tests/test_pace.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/evo_observe/tests/test_pace.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/evo_observe/tests/test_pace.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Tests of tools/evo_observe/pace.py on a small observed run written by hand.

Run: python3 -B -m unittest discover -s tools/evo_observe/tests -v   (CTest: kinetra_evo_observe_seeds)
"""
````

Before: `from __future__ import annotations`

## Line 23

````python
# Ten ticks to the second keeps the arithmetic by hand.
````

Before: `TICK = 0.1`

## Line 54

````python
# A hunter's death leaves the line's count alone.
````

Before: `]`

## Line 74

````python
# the first hut, not the second
````

Before: `self.assertNotIn("FIELD", found.steps)`

## Line 110

````python
"""Cases from the contract in tools/evo_observe/README.md#the-pace-of-one-line."""
````

Before: `def setUp(self):`

## Line 155

````python
# The observatory writes a tick's deaths before its births (observatory.cpp).
````

Before: `found = self.found(`

## Line 168

````python
# A run of 630 s: minutes 1 to 10, then the end. A run of 570 s never sees minute 10.
````

Before: `minutes = [{"seconds": 60.0000031 * minute, "role": "grazer", "living": minute} for minute in range(1, 11)]`
