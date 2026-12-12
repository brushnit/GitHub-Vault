---
type: concept
aliases: []
tags:
  - concept
  - transit
---
# Isochrone

> [!note] General background
> This definition is general background. It is not taken from the project source.

An isochrone is a line or area that joins all places reachable from one start point in the same travel time. A set of nested isochrones forms colored bands of travel time. Transit isochrones also depend on timetables and departure time.

## Used in

- [[travel-app]]: answers the question of how far a user can get from a clicked point in N minutes. Time limits offered are 15, 20, 30, 45, 60, 75 and 90 minutes. Band edges use 5 minute steps up to 30 minutes and 15 minute steps above. A place is reached when at least 50 percent of the sampled departures reach it. Departures are sampled once per minute across a 30 minute window. Each band is the union of H3 hexagons, drawn from dark (near) to light (far).
- [[gtfs-isochrones]]: the stub is an idea note for this goal. It holds links only.
