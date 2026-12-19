<!-- wiki_publish: wiki:raw/comments/lab/tools/capture/shorts/v0_2_0/short33.py.md -->
# Comments of tools/capture/shorts/v0_2_0/short33.py

*Published from [`raw/comments/lab/tools/capture/shorts/v0_2_0/short33.py.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/capture/shorts/v0_2_0/short33.py.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/capture/shorts/v0_2_0/short33.py` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````python
"""Short 33, "Four robots, no map": i4sim's H crossing.

One idea: four movers swap diagonal corners of the original H floor through its two-cell bar
without path planning: each steers straight at its goal, slides along the walls in its way and
avoids the others by steering alone. That works on an open floor only. The picture is i4sim's
own showcase clip from the gallery.
"""
````

Before: `import showcases as sc`
