<!-- wiki_publish: wiki:raw/comments/lab/labs/dotio/include/dotio/entities/bolt.h.md -->
# Comments of labs/dotio/include/dotio/entities/bolt.h

*Published from [`raw/comments/lab/labs/dotio/include/dotio/entities/bolt.h.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/dotio/include/dotio/entities/bolt.h.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/dotio/include/dotio/entities/bolt.h` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 1

````cpp
//
````

Before: `#pragma once`

## Line 2

````cpp
// Created by vpack on 2024-04-04.
````

Before: `#pragma once`

## Line 3

````cpp
//
````

Before: `#pragma once`

## Line 10

````cpp
/// The player's bolt: flies at constant velocity until Simulation::update_bolts stops it at a wall,
````

Before: `struct Bolt : MovingObject {`

## Line 11

````cpp
/// a crate or an enemy.
````

Before: `struct Bolt : MovingObject {`

## Line 13

````cpp
/// Radius of the visible bolt, in legacy pixels; hits count from its edge.
````

Before: `static constexpr float radius = 5.f;`

## Line 15

````cpp
/// A bolt at `position` flying at `velocity` legacy pixels per update; inactive until its
````

Before: `explicit Bolt(kinetra::Vec2 position, kinetra::Vec2 velocity);`

## Line 16

````cpp
/// pool slot activates it.
````

Before: `explicit Bolt(kinetra::Vec2 position, kinetra::Vec2 velocity);`

## Line 23

````cpp
// namespace dotio
````
