<!-- wiki_publish: wiki:raw/comments/lab/labs/shared/tests/control_session.py.md -->
# Comments of labs/shared/tests/control_session.py

*Published from [`raw/comments/lab/labs/shared/tests/control_session.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/shared/tests/control_session.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/shared/tests/control_session.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 36

````python
# Reads every line, so a program that logs to stderr never blocks on a full pipe.
````

Before: `for line in process.stderr:`
