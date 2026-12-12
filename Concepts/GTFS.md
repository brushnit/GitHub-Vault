---
type: concept
aliases: []
tags:
  - concept
  - transit
---
# GTFS

> [!note] General background
> This definition is general background. It is not taken from the project source.

GTFS (General Transit Feed Specification) is a format for public transit schedules. An agency publishes a `.zip` file of text files, such as `stops.txt`, `routes.txt`, `trips.txt` and `stop_times.txt`. Each route has a `route_type` that gives the vehicle kind.

## Used in

- [[travel-app]]: reads one GTFS `.zip` per agency from `data/` without unpacking it. `mode_of` groups `route_type` into Bus, Rail or Ferry. `service_days` picks, for each weekday, the date with the most trips. `derive` writes a reduced copy of each feed with prefixed IDs, one service per feed tag, and day-shifted trips (`-1d`, `+1d`). The required files are `stops.txt`, `routes.txt`, `trips.txt` and `stop_times.txt`. `shapes.txt` is optional.
- [[gtfs-isochrones]]: the stub states that `data/` holds GTFS data.
