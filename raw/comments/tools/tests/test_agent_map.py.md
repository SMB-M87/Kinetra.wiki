<!-- wiki_publish: wiki:raw/comments/tools/tests/test_agent_map.py.md -->
# Comments of tools/tests/test_agent_map.py

*Published from [`raw/comments/tools/tests/test_agent_map.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/tools/tests/test_agent_map.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/tests/test_agent_map.py` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Tests of tools/agent_map.py on text and on a temporary Git repository; no build.

Run: python3 -m unittest discover -s tools/tests
"""
````

Before: `from __future__ import annotations`

## Line 191

````python
# no map yet
````

Before: `self.run_tool()`
