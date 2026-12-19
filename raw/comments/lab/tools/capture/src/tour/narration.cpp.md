<!-- wiki_publish: wiki:raw/comments/lab/tools/capture/src/tour/narration.cpp.md -->
# Comments of tools/capture/src/tour/narration.cpp

*Published from [`raw/comments/lab/tools/capture/src/tour/narration.cpp.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/tools/capture/src/tour/narration.cpp.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `tools/capture/src/tour/narration.cpp` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 14

````cpp
/// Characters a second the tour counts on: the voices tried speak fifteen to nineteen. A voice
````

Before: `constexpr double characters_per_second = 15;`

## Line 15

````cpp
/// that is faster leaves a short silence after a line; one that is slower would still speak
````

Before: `constexpr double characters_per_second = 15;`

## Line 16

````cpp
/// when the next line starts, which the voice tool refuses (tour_voice.py).
````

Before: `constexpr double characters_per_second = 15;`

## Line 18

````cpp
/// The breath between two lines, and the shortest time kept for any line.
````

Before: `constexpr double breath_seconds = 0.35, shortest_line_seconds = 1;`

## Line 25

````cpp
/// `text` as a JSON string. Callers hold printable ASCII, so only two characters need an escape.
````

Before: `std::string json_string(std::string_view text) {`

## Line 36

````cpp
/// `frame` in seconds with three decimals, which holds a frame of any common rate.
````

Before: `std::string seconds(long frame, int frames_per_second) {`

## Line 42

````cpp
// namespace
````

Before: `double speech_seconds(std::string_view text) {`

## Line 128

````cpp
// namespace capture
````
