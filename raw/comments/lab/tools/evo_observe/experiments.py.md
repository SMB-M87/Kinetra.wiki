<!-- wiki_publish: wiki:raw/comments/lab/tools/evo_observe/experiments.py.md -->
# Comments of tools/evo_observe/experiments.py

*Published from [`raw/comments/lab/tools/evo_observe/experiments.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/evo_observe/experiments.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/evo_observe/experiments.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 36

````python
"""What makes a run: identical setups are the same runs, since a run is deterministic."""
````

Before: `world: tuple[str, ...]`

## Line 47

````python
# A sweep: the quantity it ranks by, and per variant its label and setup.
````

Before: `measure: str | None = None`

## Line 53

````python
"""The world with one option set: a text sets `option value`, true adds the bare option, false removes it.

    An option's value is the token after it that does not start with `--`.
    """
````

Before: `result: list[str] = []`

## Line 89

````python
"""An experiment from its file; a control file lends only its world (and name), never its seeds."""
````

Before: `try:`

## Line 144

````python
"""A directory name per distinct setup, after the first experiment that names it."""
````

Before: `names: dict[Setup, str] = {}`
