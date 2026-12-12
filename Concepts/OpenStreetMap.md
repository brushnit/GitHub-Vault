---
type: concept
aliases: []
tags:
  - concept
  - geodata
---
# OpenStreetMap

> [!note] General background
> This definition is general background. It is not taken from the project source.

OpenStreetMap (OSM) is a community map database of roads, water, parks and places. Extracts are distributed as `.pbf` files. Routing tools use them as the street network.

## Used in

- [[travel-app]]: reads one OSM `.pbf` that covers the transit area as the street network. The `.pbf` is the walking network for ferrobus. `basemap.py` reads it once with `osmium.FileProcessor` (key filter `highway`, `waterway`, `natural`, `leisure`, `place`) to build the offline streets layer. The header extent cuts the service area. Offline mode draws the base map from this file.
- [[gtfs-isochrones]]: the stub states that `data/` holds OSM `.pbf` files.
- Also used in the Computer Vision projects. See [[Computer Vision Hub]].
