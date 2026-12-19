<!-- wiki_publish: wiki:raw/comments/lab/labs/i4sim/include/i4sim/simulation/event_log_entry.h.md -->
# Comments of labs/i4sim/include/i4sim/simulation/event_log_entry.h

*Published from [`raw/comments/lab/labs/i4sim/include/i4sim/simulation/event_log_entry.h.md`](https://github.com/SMB-M87/Kinetra/blob/wiki/raw/comments/lab/labs/i4sim/include/i4sim/simulation/event_log_entry.h.md) on the `wiki` branch. Edit it by a pull request against `wiki`: this page is rewritten after every merge there.*

Raw material, not published: the comments removed from `labs/i4sim/include/i4sim/simulation/event_log_entry.h` at `ad1b0b31` (SMB-M87/Kinetra#438).
A page issue explains what still matters on a wiki page and then deletes this file.

## Line 10

````cpp
/// The run log's category of the simulation's events (SMB-M87/Kinetra#402).
````

Before: `inline constexpr std::string_view events_category = "i4sim.events";`

## Line 13

````cpp
/// `event` as a record of the run log (kinetra::write_events): its kind as the message, and as
````

Before: `inline kinetra::LogEntry log_entry(const SimulationEvent &event) {`

## Line 14

````cpp
/// fields the movers, the passing plan when it has one, and what the kind adds (the end of a
````

Before: `inline kinetra::LogEntry log_entry(const SimulationEvent &event) {`

## Line 15

````cpp
/// passing plan or of MAKE WAY, a stall's reason and blocker, whether the other side is a border).
````

Before: `inline kinetra::LogEntry log_entry(const SimulationEvent &event) {`

## Line 16

````cpp
/// The record's tick is the log's (Log::set_time), so the event's own tick is not repeated.
````

Before: `inline kinetra::LogEntry log_entry(const SimulationEvent &event) {`

## Line 49

````cpp
// namespace i4sim
````
