<!-- wiki_publish: wiki:raw/comments/tools/tests/test_wiki_design.py.md -->
# Comments of tools/tests/test_wiki_design.py

*Published from [`raw/comments/tools/tests/test_wiki_design.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/tools/tests/test_wiki_design.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/tests/test_wiki_design.py` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Tests of tools/wiki_design.py on temporary wiki clones; no network.

Run: python3 -m unittest discover -s tools/tests
The fixtures are dated 2000, so a relink of this repository never matches them.
"""
````

Before: `from __future__ import annotations`

## Line 47

````python
# closed without a merge
````

Before: `pull(5, "2000-01-03T11:00:00Z", ref="chore/wiki-history"),`

## Line 50

````python
# before SINCE
````

Before: `pull(8, "2000-01-04T09:00:00Z", body=None),`
