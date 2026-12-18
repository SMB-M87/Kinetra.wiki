<!-- wiki_publish: wiki:raw/comments/src/runtime/ui/touch_controls.cpp.md -->
# Comments of src/runtime/ui/touch_controls.cpp

*Published from [`raw/comments/src/runtime/ui/touch_controls.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/src/runtime/ui/touch_controls.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `src/runtime/ui/touch_controls.cpp` at `f4c327b` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 5

````cpp
/// A square of `radius` screen pixels around `center`.
````

Before: `Rect around(Vec2 center, float radius) {`

## Line 10

````cpp
/// `style` round (its radius half the side, in panel pixels) when `theme` rounds its corners,
````

Before: `FrameStyle shaped(FrameStyle style, const Theme &theme, float radius, float scale) {`

## Line 11

````cpp
/// as it is otherwise: a pixel theme's controls stay square.
````

Before: `FrameStyle shaped(FrameStyle style, const Theme &theme, float radius, float scale) {`

## Line 17

````cpp
// namespace
````

Before: `void draw_touch_controls(Runtime &runtime, const Theme &theme, std::span<const TouchControlState> controls,`

## Line 23

````cpp
// The ring lets the scene show through; the knob is a control, lit while it points.
````

Before: `FrameStyle ring = shaped(control_frame(theme, false), theme, control.radius, scale);`

## Line 48

````cpp
// namespace kinetra::ui
````
