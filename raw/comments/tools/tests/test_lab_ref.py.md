<!-- wiki_publish: wiki:raw/comments/tools/tests/test_lab_ref.py.md -->
# Comments of tools/tests/test_lab_ref.py

*Published from [`raw/comments/tools/tests/test_lab_ref.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/tools/tests/test_lab_ref.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/tests/test_lab_ref.py` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Tests for tools/lab_ref.py: which Kinetra-Lab commit CI's `lab` job builds, against a fake
GitHub; no network.

Run: python3 -B -m unittest discover -s tools/tests -p test_lab_ref.py
"""
````

Before: `from __future__ import annotations`

## Line 30

````python
"""Answers the GETs lab_ref.py makes; records them."""
````

Before: `def __init__(self, pulls: list[dict], files: dict[int, list[str]] | None = None,`

## Line 103

````python
# The push to main resolves Kinetra#369, so the --commit case reaches the fork filter.
````

Before: `api = FakeGitHub([fork], {842: [lr.POINTER_PATH]},`
