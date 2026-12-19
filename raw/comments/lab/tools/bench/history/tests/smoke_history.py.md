<!-- wiki_publish: wiki:raw/comments/lab/tools/bench/history/tests/smoke_history.py.md -->
# Comments of tools/bench/history/tests/smoke_history.py

*Published from [`raw/comments/lab/tools/bench/history/tests/smoke_history.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/bench/history/tests/smoke_history.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/bench/history/tests/smoke_history.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""The experiment history end to end on real outputs: kinetra_bench runs each lab's smoke.json,
then record_point.py, append_point.py and build_page.py run as CI and the Site workflow run them.
Also checks that every column charts.json charts is a column of its lab's runs.csv.

Usage: python3 smoke_history.py --bench <kinetra_bench> --work <empty folder>
"""
````

Before: `from __future__ import annotations`
