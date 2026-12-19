<!-- wiki_publish: wiki:raw/comments/lab/tools/coverage/tests/test_coverage_report.py.md -->
# Comments of tools/coverage/tests/test_coverage_report.py

*Published from [`raw/comments/lab/tools/coverage/tests/test_coverage_report.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/coverage/tests/test_coverage_report.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/coverage/tests/test_coverage_report.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Unit tests of coverage_report.py: the modules of the files, the totals and the table, and
a gcovr JSON summary turned into summary.md."""
````

Before: `import json`

## Line 58

````python
# Tests and Kinetra are not counted.
````

Before: `self.assertEqual(counts["Total"]["line_covered"], 80 + 10 + 50 + 3 + 1)`

## Line 83

````python
# a real count of CI's run on 2026-12-05
````

Before: `self.assertLess(threshold, 2**63)`

## Line 84

````python
# still stops at a negative count read as unsigned
````

Before: `self.assertIn("/src/labs/i4sim", command)`
