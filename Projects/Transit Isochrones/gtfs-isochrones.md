---
type: project
group: Transit Isochrones
status: stub
stack:
  - Python
aliases:
  - GTFS isochrones idea note
tags:
  - project/transit-isochrones
  - tech/uv
  - tech/nicegui
source: TRANSIT_ISOCHRONES_README
---
# gtfs-isochrones

> [!abstract] Summary
> `gtfs-isochrones` is an empty stub. It has a package skeleton and a README of reference links. It has no implementation. It states two intents, and [[travel-app]] carries them out.

## Lineage and related

- [[Transit Isochrones Hub]]: the group hub.
- [[travel-app]]: the working tool that came after this idea note. It keeps the same package layout (`src/` layout, `uv_build`, Python 3.14 or newer).

## State

| Project | State |
|---|---|
| `gtfs-isochrones` | Empty stub. A package skeleton and a README of reference links. No implementation. |

`gtfs-isochrones` came first as an idea note. It states two intents: [[GTFS]] and [[OpenStreetMap]] `.pbf` files in `data/`, and a NiceGUI interface.

## Source

`gtfs-isochrones/src/gtfs_isochrones/__init__.py` (complete source):

```python
def main() -> None:
    print("Hello from gtfs-isochrones!")
```

`gtfs-isochrones/README.md` (links only, the last two lines state the intents):

```text
https://fabmazz.github.io/blog/2024/gtfs-isochrones/  
https://geospatialstuff.com/posts/2025/08/20/street-level-isochrones/index.html  
https://github.com/c2g-dev/city2graph  
https://github.com/kyleloving/graphways/tree/main  
https://github.com/MattM178/Open-Trip-Planner-Isochrones  
https://github.com/daudee215/transit-isochrone
https://github.com/chingiztob/ferrobus  

/data/ holds gtfs data and osm .pbf  
GUI for app will use NiceGUI
```

## Setup and run

`gtfs-isochrones` has no run step. Its console script points at a `main` that only prints a greeting.

> [!success] Lessons learned
> Start with the idea and the links (`gtfs-isochrones`), then build the working tool in a new project. The stub never grew.

## Concepts

- [[GTFS]]
- [[OpenStreetMap]]
- [[Isochrone]]
