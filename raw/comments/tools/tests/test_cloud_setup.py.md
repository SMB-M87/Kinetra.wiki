<!-- wiki_publish: wiki:raw/comments/tools/tests/test_cloud_setup.py.md -->
# Comments of tools/tests/test_cloud_setup.py

*Published from [`raw/comments/tools/tests/test_cloud_setup.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/tools/tests/test_cloud_setup.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/tests/test_cloud_setup.py` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Runs tools/tests/check_cloud_setup.sh, the stubbed checks of tools/cloud_setup.sh, so the
unittest run of the tools' tests in CI covers them too; no network, no root.

Run: python3 -m unittest discover -s tools/tests
"""
````

Before: `from __future__ import annotations`

## Line 21

````python
# The trace (-x) shows the failing check.
````

Before: `self.assertEqual(result.returncode, 0, result.stdout + result.stderr[-4000:])`
