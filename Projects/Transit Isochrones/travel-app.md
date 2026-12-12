---
type: project
group: Transit Isochrones
status: implemented
stack:
  - Python
  - NiceGUI
  - ferrobus
  - osmium
  - shapely
aliases:
  - Transit isochrone desktop tool
tags:
  - project/transit-isochrones
  - tech/nicegui
  - tech/ferrobus
  - tech/osmium
  - tech/shapely
  - tech/uv
source: TRANSIT_ISOCHRONES_README
---
# travel-app

> [!abstract] Summary
> `travel-app` is a working local desktop tool. The user clicks a map point and sees colored bands of travel time, on foot or with transit. It runs on the user's own [[OpenStreetMap]] and [[GTFS]] data. It samples many departure times, so one lucky connection does not decide the result.

## Lineage and related

- [[Transit Isochrones Hub]]: the group hub.
- [[gtfs-isochrones]]: the empty stub that came first. It states two intents: GTFS and OSM `.pbf` files in `data/`, and a NiceGUI interface. `travel-app` carries out both. It uses the same package layout (`src/` layout, `uv_build`, Python 3.14 or newer).

| Project | State |
|---|---|
| `travel-app` | Working local desktop tool. The user clicks a map point and sees colored bands of travel time, on foot or with transit. |

## Purpose

`travel-app` answers one question: how far can I get from this point in N minutes? The result is an [[Isochrone]].

- It runs fully on the local computer with the user's own data.
- It combines walking with bus, rail and ferry, and uses many agencies at once.
- A place counts as reachable only when many departure times reach it.
- Offline mode draws the base map from the input files.

## Architecture

One Python package, `travel_app`, one page, no server. NiceGUI opens a native desktop window.

```mermaid
flowchart LR
    subgraph Input["data/ (never modified)"]
        PBF[".pbf street network"]
        ZIP["GTFS .zip feeds"]
    end
    subgraph App["travel_app"]
        FILES["files.py<br/>paths, cache keys"]
        GTFS["gtfs.py<br/>read and derive feeds"]
        BASEMAP["basemap.py<br/>extent, offline layers"]
        ENGINE["engine.py<br/>networks, bands"]
        UI["ui.py<br/>NiceGUI page, Leaflet map"]
    end
    FERROBUS[("ferrobus<br/>routing core")]
    CACHE[("cache/&lt;CODE&gt;/")]

    ZIP --> GTFS
    PBF --> BASEMAP
    GTFS --> ENGINE
    BASEMAP --> ENGINE
    ENGINE --> FERROBUS
    UI --> ENGINE
    UI --> BASEMAP
    FILES --> CACHE
    GTFS --> CACHE
    ENGINE --> CACHE
    BASEMAP --> CACHE
```

| Rule | Detail |
|---|---|
| Only `engine.py` imports `ferrobus` | |
| Only `basemap.py` imports `osmium` | |
| Only `ui.py` imports NiceGUI | |
| Derived files go to `cache/` | Files in `data/` are read only. |

`travel-app/pyproject.toml`:

```toml
requires-python = ">=3.14"
dependencies = [
    "ferrobus>=0.2.1",
    "nicegui[native]>=3.18.0",
    "osmium>=4.3.2",
    "shapely>=2.2.0",
]

[project.scripts]
travel-app = "travel_app:main"

[dependency-groups]
dev = [
    "pytest>=9.1.1",
    "ruff>=0.17.2",
]
```

## Data flow

Inputs: one OSM `.pbf` that covers the transit area, and one GTFS `.zip` per agency. The app reads zips without unpacking them.

```mermaid
sequenceDiagram
    participant U as User
    participant UI as ui.py
    participant E as engine.py
    participant G as gtfs.py
    participant F as ferrobus
    U->>UI: choose .pbf and feeds
    UI->>G: read_feed (modes, bounding box, days)
    UI->>E: service_area
    U->>UI: click map, press Update
    UI->>E: isochrone(Request)
    E->>E: check limits and service area
    E->>E: result cache lookup
    alt cache miss
        E->>G: derive (one weekday, chosen modes)
        E->>F: create_transit_model
        E->>F: create_isochrone_index (H3 hexagons)
        loop each band edge
            E->>F: calculate_percent_access_isochrone
        end
        E->>E: union hexagons per band, write result file
    end
    E-->>UI: GeoJSON features
    UI->>U: draw bands and legend
```

### Routing constants

`src/travel_app/engine.py`:

```python
MAX_TRANSFERS = 3
NEAREST_STOPS = 100  # stops the start may walk to; the ferrobus default of 10 can miss rail behind dense bus stops
MARGIN = 0.02  # degrees (about 2 km) added around the feeds' stops to make the service area
# Longest walk at either end of a trip, and so the farthest that walking alone reaches. Raising it costs memory.
WALK_S = 20 * 60
DURATIONS = (15, 20, 30, 45, 60, 75, 90)  # time limits offered, in minutes
WINDOW_S = 30 * 60  # departures are sampled across this window after the chosen time
SAMPLE_S = 60
MEDIAN = 50  # a place is reached when at least this percent of the sampled departures reach it
RESOLUTIONS = (8, 9)  # H3 hexagon sizes offered; 10 freezes the window while its index builds and needs gigabytes
```

The hexagon sizes come from the [[H3 Spatial Index]]. Resolution 8 and 9 are offered.

| Item | Value |
|---|---|
| Hexagon resolution 8 | about 0.7 km2 ("Coarse") |
| Hexagon resolution 9 | about 0.1 km2 ("Medium") |
| Band edges | 5 minute steps up to 30 minutes, 15 minute steps above |
| Walking alone | at most 20 minutes |
| Default weekday | Wednesday |

### Service area and bands

`src/travel_app/engine.py`:

```python
def bands(max_min: int) -> list[int]:
    """Band edges in minutes: 5 minute steps up to 30 minutes, 15 minute steps above."""
    step = 5 if max_min <= 30 else 15
    return list(range(step, max_min + 1, step))

def service_area(pbf: Path, zips: tuple[Path, ...]) -> shapely.Polygon:
    """Box around every stop of the feeds plus a margin for walking, cut to the street network's extent."""
    west, south, east, north = zip(*(gtfs.read_feed(z).bbox for z in zips))
    area = shapely.box(min(west) - MARGIN, min(south) - MARGIN, max(east) + MARGIN, max(north) + MARGIN)
    extent = basemap.bounds(pbf)
    return area.intersection(shapely.box(*extent)) if extent else area
```

The UI draws the service area as a dashed box. It refuses clicks outside the box.

### Request and band computation

`src/travel_app/engine.py`:

```python
@dataclasses.dataclass(frozen=True)
class Request:
    """Everything that decides a result."""

    pbf: Path
    zips: tuple[Path, ...]
    weekday: str
    modes: frozenset[str]
    res: int
    lat: float
    lon: float
    depart_s: int
    max_min: int
```

`src/travel_app/engine.py` (core of `isochrone`, trimmed):

```python
    with _lock:
        model = _network(req.pbf, req.zips, req.weekday, req.modes, stamp)
        index = _index(req.pbf, req.zips, req.weekday, req.modes, req.res, stamp)
        t = time.perf_counter()
        origin = ferrobus.create_transit_point(req.lat, req.lon, model, WALK_S, NEAREST_STOPS)
        window = (req.depart_s, req.depart_s + WINDOW_S)
        edges = bands(req.max_min)
        band = {}  # hexagon outline -> (band edge, geometry); the first edge that reaches it wins
        for edge in edges:
            cells = ferrobus.calculate_percent_access_isochrone(
                model, origin, window, SAMPLE_S, MAX_TRANSFERS, edge * 60, index
            )
            for cell in json.loads(cells)["features"]:
                if cell["properties"]["percent_access"] >= MEDIAN:
                    band.setdefault(json.dumps(cell["geometry"]["coordinates"]), (edge, cell["geometry"]))
    features = []
    for low, high in reversed(list(zip([0, *edges], edges))):
        hexagons = [shapely.geometry.shape(g) for e, g in band.values() if e == high]
        if hexagons:
            ring = shapely.union_all(hexagons)
            geometry = json.loads(shapely.to_geojson(ring))  # lists, as a cached result reads back
            features.append({"type": "Feature", "geometry": geometry, "properties": {"from": low, "to": high}})
```

Each result feature is one polygon with `from` and `to` in minutes. The list goes farthest band first. The UI colors bands from dark (near) to light (far).

`src/travel_app/ui.py`:

```python
PALETTE = ["#bd0026", "#f03b20", "#fd8d3c", "#feb24c", "#fed976", "#ffffb2"]  # near (dark) to far (light)
```

## Key modules

| File | Role |
|---|---|
| `src/travel_app/__init__.py` | Entry point `main`. Reads the optional `offline` argument, prunes old cache, starts a native NiceGUI window. |
| `src/travel_app/files.py` | Lists `data/*.pbf` and `data/*.zip`. Cache keys, fingerprints, atomic writes, prune. |
| `src/travel_app/gtfs.py` | Reads feeds. Maps `route_type` to a mode. Picks service days. Writes derived feeds. Extracts shapes and stations. |
| `src/travel_app/engine.py` | Builds ferrobus networks and hexagon indexes. Computes and caches bands. |
| `src/travel_app/basemap.py` | Reads the `.pbf` header extent. Builds offline map layers as GeoJSON files. |
| `src/travel_app/ui.py` | The only page. A left drawer holds the controls. A Leaflet map fills the rest. |

### Entry point

`src/travel_app/__init__.py`:

```python
def main() -> None:
    offline = is_offline()  # before importing nicegui, so a usage error shows straight away
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(message)s", datefmt="%H:%M:%S")
    logging.getLogger("ferrobus_core").setLevel(logging.ERROR)  # it reports every file a derived feed leaves out

    from nicegui import ui

    import travel_app.ui  # registers the page
    from travel_app import files

    files.prune()  # what older versions of the code cached
    travel_app.ui.OFFLINE = offline
    # A desktop window on this computer only; closing it ends the program.
    ui.run(title="Travel isochrones", native=True, window_size=(1400, 900), dark=True, reload=False)
```

### gtfs.py: feed reading

`src/travel_app/gtfs.py`:

```python
WEEKDAYS = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday")
MODES = ("Bus", "Rail", "Ferry")
REQUIRED = ("stops.txt", "routes.txt", "trips.txt", "stop_times.txt")
DAY_S = 24 * 3600
# The latest result ends at 23:45 plus a 30 minute window plus 90 minutes, 02:15, so the next day's trips are only
# needed until 03:00.
NEXT_DAY_UNTIL_S = 3 * 3600
SUFFIX = {-1: "-1d", 0: "", 1: "+1d"}  # added to the trip_id of a trip moved from the day before or after
```

```python
def mode_of(route_type: int) -> str | None:
    """Group a GTFS route_type (basic or extended) into Bus, Rail or Ferry. Other types are ignored."""
    if route_type in (3, 11, 800) or 700 <= route_type < 800:
        return "Bus"
    if route_type in (0, 1, 2, 5, 6, 7, 12, 1400) or any(lo <= route_type < lo + 100 for lo in (100, 400, 900)):
        return "Rail"
    if route_type in (4, 1200) or 1000 <= route_type < 1100:
        return "Ferry"
    return None
```

### gtfs.py: one date per weekday

A feed covers a date range. For each weekday, `service_days` picks the date with the most trips. This skips holidays and dates at the feed edge.

`src/travel_app/gtfs.py`:

```python
def service_days(folder: zipfile.Path) -> dict[str, Day]:
    sets = _active_services(folder)
    trips = Counter(r["service_id"] for r in _rows(folder / "trips.txt"))
    count = {d: sum(trips[s] for s in services) for d, services in sets.items()}
    days = {}
    for d in sorted(count, key=lambda d: (-count[d], d)):
        name = WEEKDAYS[d.weekday()]
        if count[d] and name not in days:
            days[name] = Day(d, sets[d])
    return days
```

### gtfs.py: derived feeds

`derive` writes a reduced copy of each feed so that many agencies fit one ferrobus model.

```mermaid
flowchart TD
    A["Feed zip (read only)"] --> B["Keep routes of chosen modes"]
    B --> C["Keep trips running on day -1, 0 or +1"]
    C --> D["Prefix every ID with the feed tag"]
    D --> E["Day 0: copy stop times"]
    D --> F["Day -1: keep times from 24:00, move back 1 day"]
    D --> G["Day +1: keep times before 03:00, move forward 1 day"]
    E --> H["Write trips.txt, one service per tag"]
    F --> H
    G --> H
    H --> I["Write calendar.txt, one model date"]
    I --> J["cache/CODE/feeds/KEY"]
```

| Problem | Fix |
|---|---|
| Feeds reuse stop and route IDs | Prefix of the file name (`tag`) on every ID |
| Many services | All trips run under one service, `tag`, on one model date |
| Trips across midnight | Shifted trips get a `-1d` or `+1d` suffix. A moved trip needs two or more stop times. |
| Walking only | Stops stay, no trips. `_stop_times` writes only the header. |
| Huge `stop_times.txt` | Streamed row by row |

`src/travel_app/gtfs.py`:

```python
    dst = files.CACHE / "feeds" / files.cache_key(files.fingerprint(feed.zip), weekday, sorted(modes), model_date)
    if dst.exists():
        return dst
    tag, i = feed.tag, WEEKDAYS.index(weekday)
    services = {}  # day shift -> the services running on the day before (-1), the day (0) or the day after (1)
    for shift in SUFFIX:
        day = feed.days.get(WEEKDAYS[(i + shift) % 7])
        services[shift] = day.services if day else frozenset()
    ...
        routes = {r["route_id"] for r in _rows(folder / "routes.txt") if mode_of(int(r["route_type"])) in modes}
        _rewrite(folder / "routes.txt", tmp / "routes.txt", tag, ("route_id",), lambda r: r["route_id"] in routes)
        trips = [r for r in _rows(folder / "trips.txt") if r["route_id"] in routes]
        shifts = {}  # trip_id -> the day shifts it runs in
        for r in trips:
            if days := [s for s in SUFFIX if r["service_id"] in services[s]]:
                shifts[r["trip_id"]] = days
        moved = _stop_times(folder / "stop_times.txt", tmp / "stop_times.txt", tag, shifts)
```

`src/travel_app/gtfs.py` (generated `calendar.txt`):

```python
    with open(tmp / "calendar.txt", "w", newline="", encoding="utf-8") as f:  # ferrobus needs one
        w = csv.writer(f)
        w.writerow(["service_id", *(d.lower() for d in WEEKDAYS), "start_date", "end_date"])
        day = f"{model_date:%Y%m%d}"
        w.writerow([tag, *(int(d == model_date.weekday()) for d in range(7)), day, day])
    tmp.rename(dst)
```

`src/travel_app/gtfs.py` (time shift in `_stop_times`):

```python
                t = _seconds(r[depart] or r[arrive])
                if t is not None and (t >= DAY_S if shift < 0 else t < NEXT_DAY_UNTIL_S):
                    row[arrive], row[depart] = (_moved(v, shift) for v in (r[arrive], r[depart]))
                    moved[r[trip], shift].append(row)
        for kept in moved.values():
            if len(kept) > 1:
                w.writerows(kept)
```

### engine.py: caching and concurrency

`src/travel_app/engine.py`:

```python
_lock = threading.Lock()  # one computation at a time, so a network is never built twice at once

@functools.lru_cache(maxsize=2)
def _network(pbf: Path, zips: tuple[Path, ...], weekday: str, modes: frozenset[str], stamp: str):
    feeds = [gtfs.read_feed(z) for z in zips]
    model_date = min(f.days[weekday].date for f in feeds if weekday in f.days)
    paths = [str(gtfs.derive(f, weekday, modes, model_date)) for f in feeds]
    ...
    model = ferrobus.create_transit_model(str(pbf), paths, model_date)
```

```python
    req = dataclasses.replace(req, lat=round(req.lat, 4), lon=round(req.lon, 4))  # about 10 m, so the key repeats
    if not req.modes:  # walking ignores timetables, so one network and result serve every day and time
        weekday = gtfs.served_days([gtfs.read_feed(z) for z in req.zips])[0]
        req = dataclasses.replace(req, weekday=weekday, depart_s=0)
    sources = [files.fingerprint(req.pbf), *(files.fingerprint(z) for z in req.zips)]
    parts = [req.weekday, sorted(req.modes), req.res, req.lat, req.lon, req.depart_s, req.max_min]
    path = files.CACHE / "results" / f"{files.cache_key(sources, *parts)}.json"
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    stamp = files.cache_key(sources)
```

| Item | Detail |
|---|---|
| `_network`, `_index` | `lru_cache(maxsize=2)`. A `stamp` from file fingerprints rebuilds after a file change. |
| Lock | One computation at a time |
| UI call | `engine.isochrone` runs through `run.io_bound`, so the page stays responsive |
| Start coordinates | Rounded to 4 decimals, about 10 m |
| Walking only | Weekday and time fixed, so one result serves all days and times |
| Memory | A network build uses about 3.5 GB for a moment. At most two networks and two indexes stay. |

### files.py: cache keyed to the code

`src/travel_app/files.py`:

```python
ROOT = Path(__file__).resolve().parents[2]  # the project folder; this file is src/travel_app/files.py
DATA = ROOT / "data"
CODE = hashlib.sha1(
    json.dumps(
        [version("ferrobus"), version("osmium")]
        + [p.read_text(encoding="utf-8") for p in sorted(Path(__file__).parent.glob("*.py"))]
    ).encode()
).hexdigest()[:12]
CACHE = ROOT / "cache" / CODE

def cache_key(*parts) -> str:
    """Short stable hash of JSON-serializable parts."""
    return hashlib.sha1(json.dumps(parts, sort_keys=True, default=str).encode()).hexdigest()[:12]

def fingerprint(path: Path) -> tuple:
    """Changes whenever the file is replaced or edited."""
    st = path.stat()
    return (path.name, st.st_size, st.st_mtime_ns)

def write_atomic(path: Path, text: str) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_name(path.name + ".partial")
    tmp.write_text(text, encoding="utf-8")
    tmp.replace(path)
```

Cache layout under `cache/<CODE>/`:

| Folder | Content |
|---|---|
| `feeds/<key>` | Derived feeds |
| `results/<key>.json` | Band results |
| `basemap/streets-<key>.json` | Streets layer, depends only on the `.pbf` |
| `basemap/transit-<key>.json` | One transit layer per feed zip |

`files.prune` deletes old `<CODE>` folders at start. Deleting `cache/` is always safe.

### basemap.py: offline map

`streets` reads the `.pbf` once with `osmium.FileProcessor`. `transit` builds one layer per feed from the optional `shapes.txt`.

`src/travel_app/basemap.py`:

```python
ROADS = ("motorway", "trunk", "primary", "secondary")
PLACES = ("city", "town", "suburb")
TOLERANCE = 0.0001  # degrees (about 10 m) that simplifying may move a line
PRECISION = 1e-5  # degrees (about 1 m) that coordinates are rounded to
MIN_AREA = 2e-6  # square degrees (about 2 hectares); smaller parks and water are left out
```

```python
    wkb = osmium.geom.WKBFactory()
    lines, areas, places = defaultdict(list), defaultdict(list), []
    keys = osmium.filter.KeyFilter("highway", "waterway", "natural", "leisure", "place")
    for o in osmium.FileProcessor(str(pbf)).with_locations().with_areas().with_filter(keys):
        ...
```

```python
def _area_feature(shapes: list[shapely.Geometry], **properties) -> dict:
    parts = shapely.get_parts(shapes)
    parts = shapely.simplify(parts[shapely.area(parts) > MIN_AREA], TOLERANCE)  # each polygon on its own
    return _feature(shapely.orient_polygons(shapely.MultiPolygon(list(parts))), **properties)
```

| Item | Detail |
|---|---|
| Streets layer | Main roads, rivers, water, parks, place names. About 10 s to build. |
| Transit layer | Rail and ferry lines by route color, and stations |
| Polygon winding | Outlines and holes wind in opposite directions, so overlaps fill as one area and holes stay empty |
| Delivery | Static URLs. A JavaScript function in `ui.py` draws them in a Leaflet pane below the bands (z-index 250, bands 400). |

### ui.py: state of the page

```mermaid
stateDiagram-v2
    [*] --> Loading: timer calls data_changed
    Loading --> NoData: no .pbf or no feed
    Loading --> Ready: feeds read, service area drawn
    NoData --> Loading: Rescan
    Ready --> Ready: control change (no compute)
    Ready --> PointSet: click inside dashed box
    PointSet --> PointSet: click moves marker
    PointSet --> Computing: Update
    Computing --> PointSet: bands drawn or error shown
```

Rules: a control change computes nothing. Only Update computes. A caption shows the real date each feed uses for the chosen weekday. A spinner shows while the network builds.

`src/travel_app/ui.py`:

```python
TIMES = {h * 3600 + m * 60: f"{h:02d}:{m:02d}" for h in range(24) for m in range(0, 60, 15)}
HEXES = {8: "Coarse (0.7 km²)", 9: "Medium (0.1 km²)"}
```

```python
        try:
            features = await run.io_bound(engine.isochrone, req)
        except Exception as err:
            ui.notify(f"Could not compute from that point: {err}", type="negative")
            return
        finally:
            update_button.enable()
            status.visible = False
        draw(features, req.max_min)
```

## Design decisions

| Decision | Reason |
|---|---|
| Local first | No server, no cloud routing. Only map tiles need the internet, and offline mode removes that need. |
| Percent of departures | One departure makes results depend on one connection. The app samples a 30 minute window, one departure per minute, and needs 50 percent. |
| Hexagon grid | H3 cells are cheap to compute and simple to merge. The edge is blocky. Resolution 10 freezes the window and needs gigabytes. |
| Derive feeds | Input zips stay untouched. A reduced copy per weekday and mode set is cached. The model stays small. |
| Real date per weekday | The date with the most trips avoids holiday timetables. |
| Compute on demand | The Update button prevents heavy work on each control change. |
| Cache keyed to the code | A code edit makes a new `cache/<CODE>/` folder. A cached file always matches its code. |
| Atomic writes | A `.partial` name then a rename. A crash leaves no half file. |
| One module per heavy dependency | Tests replace the cache folder and use small made-up data. |
| Overlapping feeds | The app does not detect two feeds with the same service. Their trips count twice. The user must avoid this. |

## Setup and run

Requirement: [uv](https://docs.astral.sh/uv/). It installs Python 3.14 and all dependencies.

```sh
cd travel-app
uv sync
uv run travel-app            # internet map tiles
uv run travel-app offline    # map drawn from the files in data/
```

1. Put one OSM `.pbf` and one GTFS `.zip` per agency in `data/`.
2. Press Rescan in the app, or restart it.
3. Click inside the dashed box. Choose modes, day, departure window, time limit and hexagon size. Press Update.

| Timing on the sample data | Value |
|---|---|
| First result for new data, new day or new mode set | about 20 to 25 s (network build) |
| More results on the same network | under 1 s |
| Repeated result, also after restart | instant |
| First offline map for a `.pbf` | about 10 s |

```sh
uv run pytest            # fast tests, about 2 s
uv run pytest -m slow    # real data: builds a network and offline map, about 35 s
uv run ruff check
uv run ruff format
```

## Tests

Tests are in `travel-app/tests/`. A pytest marker skips slow tests by default.

`travel-app/pyproject.toml`:

```toml
[tool.pytest.ini_options]
markers = ["slow: builds a real network and offline map from data/ (about 35 s)"]
addopts = "-m 'not slow'"
```

| File | Covers |
|---|---|
| `conftest.py` | Synthetic street grid as a `.pbf`. Line feeds as zips. Temporary cache per test. |
| `test_engine.py` | Band edges, durations, service area cut, nested rings, equal IDs, 50 percent rule, next-day trains, walking alone, refused requests, result cache. One slow test. |
| `test_gtfs.py` | Mode mapping, feed reading, holiday skipping, replaced files, invalid zips, derived feeds, midnight trips, lines and stations. |
| `test_files.py` | Project root, prune, atomic write, cache keys, fingerprints. |
| `test_offline.py` | Command line flag, layer building, merged shapes, polygon winding, layer cache. One slow test. |
| `test_ui.py` | Window label and color spread only. The page has no automated test. |

The synthetic grid is about 1 km by 17 km. Walking across takes hours and only transit crosses in minutes.

`tests/conftest.py`:

```python
LATS = [round(99.900 + 0.002 * i, 3) for i in range(6)]
LONS = [round(-99.100 + 0.004 * j, 3) for j in range(51)]
CALENDAR = (
    "service_id,monday,tuesday,wednesday,thursday,friday,saturday,sunday,start_date,end_date\n"
    "S,1,1,1,1,1,1,1,20261102,20261115\n"
)


@pytest.fixture(autouse=True)
def cache(tmp_path, monkeypatch):
    """Every test caches into its own folder."""
    monkeypatch.setattr(files, "CACHE", tmp_path / "cache")
    return tmp_path / "cache"
```

`tests/test_engine.py`:

```python
START = (38.904, -77.096)  # the west end of the grid, at the rail stop
RAIL_END = shapely.Point(-77.000, 38.904)  # 8 km east: 6 minutes by rail, over 90 minutes on foot
BUS_END = shapely.Point(-76.904, 38.904)  # 8 km further: only by changing from rail to the other agency's bus
EVERY_10_MIN = list(range(8 * 60, 9 * 60 + 31, 10))

@pytest.mark.parametrize(
    ("max_min", "edges"),
    [
        (15, [5, 10, 15]),
        (20, [5, 10, 15, 20]),
        (30, [5, 10, 15, 20, 25, 30]),
        (45, [15, 30, 45]),
        (90, [15, 30, 45, 60, 75, 90]),
    ],
)
def test_bands(max_min, edges):
    assert engine.bands(max_min) == edges
```

`tests/fixtures/tiny-gtfs/` (first lines of each file):

```text
calendar.txt
service_id,monday,tuesday,wednesday,thursday,friday,saturday,sunday,start_date,end_date
weekday,1,1,1,1,1,0,0,20261102,20261115
weekend,0,0,0,0,0,1,1,20261102,20261115

calendar_dates.txt
service_id,date,exception_type
weekday,20261111,2
holiday,20261111,1

routes.txt
route_id,agency_id,route_short_name,route_type
B1,A,B1,3
R1,A,Red,1

stops.txt
stop_id,stop_name,stop_lat,stop_lon,location_type
S1,First,38.80,-77.10,0
S2,Second,38.85,-77.05,0
S3,Third,38.90,-77.00,0
E1,Entrance,,,2

trips.txt
route_id,service_id,trip_id
B1,weekday,t1
R1,weekday,t2
B1,weekend,t3
B1,holiday,t4
```

> [!success] Lessons learned
> - A hash of the source code in the cache path removes stale-cache bugs. It costs a rebuild after each code edit. This is acceptable for a local tool.
> - Feeds from different agencies reuse IDs. Prefix every ID before you merge feeds.
> - Trips past midnight matter. Without the day shift, late departures show no transit.
> - A single departure time gives unstable isochrones. A sampled window with a percent threshold gives stable ones.
> - Fine hexagon sizes cost much more memory and time than they add in detail.
> - Keep each heavy library behind one module. Tests then use small made-up data.
> - Start with the idea and the links (`gtfs-isochrones`), then build the working tool in a new project. The stub never grew.

## Concepts

- [[Isochrone]]
- [[GTFS]]
- [[OpenStreetMap]]
- [[H3 Spatial Index]]
