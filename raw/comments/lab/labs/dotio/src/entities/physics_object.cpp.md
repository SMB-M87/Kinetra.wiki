<!-- wiki_publish: wiki:raw/comments/lab/labs/dotio/src/entities/physics_object.cpp.md -->
# Comments of labs/dotio/src/entities/physics_object.cpp

*Published from [`raw/comments/lab/labs/dotio/src/entities/physics_object.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/dotio/src/entities/physics_object.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/dotio/src/entities/physics_object.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 20

````cpp
// Legacy steering supplies a velocity change, not a force in newtons.
````

Before: `kinetra::apply_body_impulse(body, force * body.mass, body.position);`

## Line 41

````cpp
// namespace dotio
````
