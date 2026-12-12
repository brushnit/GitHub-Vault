---
type: project
group: Computer Vision
status: implemented
stack:
  - Python
  - LibreYOLO
  - Flask
  - SQLite
aliases:
  - cv-model-maker adapter protocol app
tags:
  - project/computer-vision
  - tech/libreyolo
  - tech/flask
  - tech/sqlite
source: CV_README
---

# cv-model-maker

> [!abstract] Summary
> cv-model-maker adapts a detector to a new optical sensor with no labels. It loops pseudo-label, review, fine-tune and holdout scoring. Reviewers may add subclasses.
> It is a working app with 2 commits (28 Nov 2026) and an MIT license. Detectors sit behind a `Detector` protocol.

## Lineage and related

- [[Computer Vision Hub]]: overview, lineage diagram and shared concepts of all eight projects.
- [[refinedet]]: the oldest trainer. `refinedet/NOTES.md` holds a project brief (contract, cache cap, subclasses) that cv-model-maker implements in part.
- [[cvmm]]: a rewrite with the same package name `cvmm` but no shared code. cvmm uses an in-house FCOS detector.

> [!warning] Not verified
> The edge from refinedet to cv-model-maker is an inference. No document states it.

| Design axis | cv-model-maker | [[cvmm]] |
|---|---|---|
| Detector | LibreYOLO behind a `Detector` protocol | In-house torchvision FCOS |
| State | Key value SQLite | SQLite with migrations and a job runner |
| Review sample | Random pseudo-labeled tiles | [[Uncertainty Sampling]] |
| Score | Hand-labeled holdout | Review-based test set with bootstrap intervals |

## Architecture

The loop uses [[Pseudo-labeling]] and a human review step. See [[Human-in-the-loop Labeling]].

```mermaid
flowchart TD
    ING[Ingest: STAC, OSM, datasets, weights] ==> POOL[Window queue in SQLite]
    POOL ==> CACHE[(Tile cache with disk cap)]
    CACHE ==> PL[pseudo_label]
    MODEL[(Current model)] ==> PL
    PL ==> REV[review_sample: random tiles]
    REV ==> FT[fine_tune]
    FT ==> MODEL
    CACHE ==> HO[(Holdout tiles)]
    HO ==> MAP[holdout_map: mAP50 at parent level]
    MODEL ==> MAP
```

`loop.Project` is the core object. The UI and the pipeline see only the `Detector` protocol.

## Key modules

| File | Role |
|---|---|
| `detector.py` | `Box`, `Sample`, `TrainSet`, `Ontology`, `Detector`, `DETECTORS`. |
| `libreyolo_detector.py` | One adapter for all LibreYOLO families, network guard. |
| `pipeline.py` | [[STAC]] search, Nominatim, Overpass, tiling, cache, queue. |
| `sources.py` | YOLO, COCO and NDJSON readers, source tiling. |
| `loop.py` | `Project`: the adaptation loop. |
| `detections.py` | Tile boxes to scene boxes, merge, CSV and GeoJSON. |
| `state.py`, `store.py` | `State` with `SqliteState`. `Storage` with `LocalStorage`. |

## Data flow

### Call order of `loop.Project`

```mermaid
flowchart LR
    I[ingest_labeled] ==> F[fetch_pretrained]
    F ==> T[train_general or use_pretrained or use_model]
    T ==> S[search, find_areas, queue_scenes, fetch_tiles]
    S ==> P[pseudo_label]
    P ==> R[review_sample, save_review]
    R ==> FT[fine_tune]
    FT ==> H[record_holdout]
    H ==> D[detect]
```

### Tiling

The method is [[Image Tiling]]. `tile_starts` steps by `size - overlap` and anchors the last tile to the scene edge. Defaults: 640 and 64. The window is `round(tile / scale)` pixels, resized to the tile.

`cv-model-maker/src/cvmm/pipeline.py`

```python
def tile_starts(length: int, size: int, stride: int) -> list[int]:
    """Tile origins along one axis. The last tile is anchored to the edge, so none is smaller."""
    if length <= size:
        return [0]
    xs = list(range(0, length - size + 1, stride))
    if xs[-1] != length - size:
        xs.append(length - size)
    return xs
```

### Area of interest source

Overpass plus Nominatim place search. See [[OpenStreetMap]].

## Detector contract

`cv-model-maker/src/cvmm/detector.py`

```python
class Detector(Protocol):
    box_kind: str  # "hbb" in v1
    names: list[str]

    def train(
        self,
        data: TrainSet,
        out_dir: Path,
        hours: float,
        init: Path | None = None,
        learning_rate: float | None = None,
        progress: Progress | None = None,
        cancel: Cancel | None = None,
        max_epochs: int = 50,
    ) -> Path:
        ...

    def predict(self, images: list[np.ndarray], conf: float = 0.25) -> list[list[Box]]:
        """Predict on RGB uint8 HxWx3 tiles."""
        ...

    def save(self, path: Path) -> None: ...
```

`cv-model-maker/src/cvmm/detector.py`

```python
DETECTORS: dict[str, str] = {
    "yolov9": "cvmm.libreyolo_detector:YoloV9",
    "yolov9_e2e": "cvmm.libreyolo_detector:YoloV9E2E",
    "rtmdet": "cvmm.libreyolo_detector:RtmDet",
    "dfine": "cvmm.libreyolo_detector:DFine",
    "yolox": "cvmm.libreyolo_detector:YoloX",
}
```

A class list that differs from the checkpoint rebuilds the class head and keeps other weights.

## Ontology

`cv-model-maker/src/cvmm/detector.py`

```python
    def add_subclass(self, sub: str, parent: str) -> None:
        """Add `sub` below `parent`. The parent must already exist."""
        ...
        root = self.parent_of(parent)
        if sub in self.classes and self.parent_of(sub) != root:
            raise ValueError(f"{sub!r} is already a class under {self.parent_of(sub)!r}")
        if sub not in self.classes:
            self.classes.append(sub)
        if sub != root:
            self.parent[sub] = root
```

A subclass of a subclass flattens to the root parent.

## State and storage

`cv-model-maker/src/cvmm/state.py`

```sql
create table if not exists kv(k text primary key, v text);
create table if not exists windows(
  id integer primary key, scene text, href text,
  x int, y int, w int, h int, done int default 0,
  unique(scene, x, y));
create table if not exists tiles(
  id integer primary key, window_id int unique, key text,
  status text default 'new', boxes text default '[]',
  resident int default 1, size int default 0, last_used real);
create table if not exists metrics(id integer primary key, label text, value real, at real);
```

```mermaid
stateDiagram-v2
    [*] --> new: fetch_tiles
    new --> pseudo: pseudo_label
    pseudo --> pseudo: new model
    new --> reviewed: save_review
    pseudo --> reviewed: save_review
    new --> holdout: save_holdout
    pseudo --> holdout: save_holdout
```

A reviewed tile cannot become holdout, and the reverse. Evicted `new` and `pseudo` tiles are fetched again on demand.

## Leakage and holdout

A holdout tile and a training tile must share no ground. `pipeline.overlaps` tests shared pixels in one scene and shared lon/lat boxes across scenes.

`cv-model-maker/src/cvmm/pipeline.py`

```python
def overlaps(a: dict, b: dict) -> bool:
    if a["href"] == b["href"]:
        return a["x"] < b["x"] + b["w"] and b["x"] < a["x"] + a["w"] and a["y"] < b["y"] + b["h"] and b["y"] < a["y"] + a["h"]
    ga, gb = [a.get(k) for k in ("gx1", "gy1", "gx2", "gy2")], [b.get(k) for k in ("gx1", "gy1", "gx2", "gy2")]
    if None in ga or None in gb:
        return False
    return ga[0] < gb[2] and gb[0] < ga[2] and ga[1] < gb[3] and gb[1] < ga[3]
```

`cv-model-maker/src/cvmm/loop.py`

```python
def split_spatial(tiles: list[dict], frac: float = 0.2) -> tuple[list[dict], list[dict]]:
    """Train and validation tiles. A validation tile shares no ground with any training tile."""
    order = sorted(tiles, key=lambda t: t["id"])
    random.Random(0).shuffle(order)
    val: list[dict] = []
    for t in order:
        if len(val) >= max(1, round(len(order) * frac)):
            break
        if not any(pipeline.overlaps(t, v) for v in val):
            val.append(t)
    train = [t for t in order if not any(pipeline.overlaps(t, v) for v in val) and t not in val]
    return train, val
```

- Review sampling skips tiles that overlap a holdout tile. Holdout sampling skips tiles that overlap a reviewed tile and takes only tiles on disk.
- `fine_tune` needs `MIN_REVIEWED` (5) reviewed tiles that do not overlap a holdout tile. It scores the start model first when no score exists.

### Evaluation

The score is own mAP50 at parent-class level on hand-labeled holdout tiles. It is recorded after each fine-tune. See [[Average Precision]].

`cv-model-maker/src/cvmm/loop.py`

```python
        parents = onto.parents()

        def pidx(name: str) -> int | None:
            return parents.index(onto.parent_of(name)) if name in onto.classes else None
        ...
        aps = ap50_per_class(preds, truth)
        return {"value": float(np.mean(list(aps.values()))), "n": len(tiles), "boxes": n_boxes,
                "per_class": {parents[c]: ap for c, ap in aps.items()}}
```

The result is `None` without a hand-labeled holdout box. Predictions run at confidence 0.05.

### Incomplete labels

cv-model-maker drops the tile from training when it is incomplete.

## Cache

`cv-model-maker/src/cvmm/pipeline.py`

```python
def enforce_cap(state: State, storage: Storage, cap: int) -> int:
    """Evict unreviewed tiles, least recently used first, until the cache fits `cap`. Returns the bytes used."""
    used = state.cache_bytes()
    while used > cap:
        batch = state.eviction_candidates(200)
        if not batch:
            break
        for c in batch:
            if used <= cap:
                break
            storage.delete(c["key"])
            state.set_resident(c["id"], False)
            used -= c["size"]
    return used
```

Eviction stops at `0.95 * cap`. Reviewed and holdout tiles never leave. A failing window retries up to 3 times. Five failures in a row stop the run.

## Network guard and safe files

`cv-model-maker/src/cvmm/libreyolo_detector.py`

```python
@contextlib.contextmanager
def no_network():
    """Make any non-loopback socket connection raise in this thread for the duration of a detector call."""
    _install()
    _local.depth = getattr(_local, "depth", 0) + 1
    try:
        yield
    finally:
        _local.depth -= 1
```

The patch wraps `socket.connect`, `connect_ex` and `getaddrinfo`. Blocked hosts go into `BLOCKED`. `_check_file` runs `load_untrusted_torch_file` and refuses a file that holds more than tensors.

## Other decisions

| Topic | Fact |
|---|---|
| Training call | Writes YOLO splits, hard links images, `eval_interval=1`. A patched `BaseTrainer.__init__` captures the trainer. Fine-tune rate is 0.1 times the library default. |
| Radiometry | `scene_stretch`: 2nd and 98th percentile of a 512 x 512 overview. 8-bit data stays as is. |
| Cloud | Filter on `eo:cloud_cover` and `tile:clouds_percent`. `TileCloud` has one implementation that returns 1.0. |
| Source tiling | Box needs 50% area and 3 pixels. Empty tiles up to 1.0 times tiles with objects. |
| Source split | `val`, else `test`, else every tenth image by path. Under 10 images, the last image. |
| Detect | 4 reader threads, chunks of 16, `merge` with `batched_nms` at IoU 0.5 per scene and class. |
| Settings | `max_hours` 0.25, `max_epochs` 50, `scale` 1.0, `conf` 0.25. |
| Errors | `clean_error` cuts URL query strings so signed tokens stay out of the UI. |

## Setup and run

`cv-model-maker/cvmm.example.toml`

```toml
workdir = ".cvmm"
cache_cap_gb = 50          # disk cap for tiles. Unreviewed tiles are evicted LRU and re-fetched on demand.
tile_size = 640
tile_overlap = 64
detector = "libreyolo"
model_size = "s"

[credentials]
# ultralytics_api_key = ""
# kaggle_username = ""
# kaggle_key = ""
# hf_token = ""
```

```
cd cv-model-maker
uv sync
uv run cvmm
```

Copy the example to `cvmm.toml`. The environment may supply `ULTRALYTICS_API_KEY`, `KAGGLE_USERNAME`, `KAGGLE_KEY` and `HF_TOKEN`. Run `uv run pytest`. The README lists `box_kind` for later oriented boxes. The code sets `hbb` only.

> [!success] Lessons learned
> - Split by place, not by scene or tile. Random tile splits leak because tiles overlap and scenes repeat.
> - Evict only unreviewed tiles from caches. A user never loses labeled work to a disk limit.
> - Write files atomically: a temporary file, then a replace.
> - Plans and READMEs drift from code. Read the code and the config together.

## Concepts

- [[Pseudo-labeling]]
- [[Image Tiling]]
- [[STAC]]
- [[Average Precision]]
- [[Human-in-the-loop Labeling]]
- [[OpenStreetMap]]
