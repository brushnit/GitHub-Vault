---
type: project
group: Computer Vision
status: implemented
stack:
  - Python
  - Ultralytics YOLO11
  - DuckDB
  - Flask
aliases:
  - refinedet YOLO11 command line pipeline
tags:
  - project/computer-vision
  - tech/ultralytics
  - tech/yolo11
  - tech/duckdb
  - tech/flask
source: CV_README
---

# refinedet

> [!abstract] Summary
> refinedet trains YOLO11 on seed datasets, predicts new scenes, collects yes or no review answers and trains again. It is a command line pipeline with one review web app.
> It has 1 commit (26 Nov 2026) and carries the AGPL-3.0 license. It is a working pipeline with a review page.

## Lineage and related

- [[Computer Vision Hub]]: overview, lineage diagram and shared concepts of all eight projects.
- [[airplane-model]]: earlier prototype. refinedet takes the YOLO training and area of interest tiling ideas from it.
- [[cv-model-maker]]: implements in part the project brief in `refinedet/NOTES.md`. refinedet is the oldest trainer of the three.
- [[cvmm]]: limits AGPL software to one optional model. refinedet uses Ultralytics and carries AGPL-3.0.

> [!warning] Not verified
> The edge from airplane-model to refinedet is an inference. No document states it.

## Pipeline

```mermaid
flowchart TD
    SEED[Seed datasets] ==> PREP[prepare]
    REV[(reviews/scene.json)] ==> PREP
    PREP ==> TRAIN[train]
    TRAIN ==> EVAL[evaluate]
    EVAL ==>|best.json| PRED[predict]
    DISC[discover: scenes touching an AOI] ==> PRED
    DISC ==> SPLIT[(splits.json: train or val per AOI)]
    PRED ==> WEB[review web app]
    WEB ==> REV
    SPLIT ==> PREP
```

`refinedet/src/refinedet/cli.py`

```python
    parser.add_argument("-c", "--config", required=True, help="YAML config file of the project")
    parser.add_argument("--device", help="auto, cpu, a device number or an Ultralytics device string; replaces the config")
    steps = parser.add_subparsers(dest="step", required=True)

    step = steps.add_parser("discover", help="find new scenes that show an area of interest")
    step.add_argument("--max", type=int, help="new scenes to add (default: target.max_new_scenes)")

    step = steps.add_parser("prepare", help="build the training dataset")
    step.add_argument("--cap", type=int, help="training tiles per seed dataset, replaces every non-zero cap")
    ...
    step = steps.add_parser("predict", help="predict the queued scenes")
    step.add_argument("--weights", help="weights path relative to the workspace, overrides best.json")
    step.add_argument("--scene", help="only this scene id")
    step.add_argument("--rerun", action="store_true", help="also predict scenes that are already predicted")
    step.add_argument("--fill-val", action="store_true", help="only make the predictions of val scenes exhaustive, no model")
```

The step `migrate` moves data of the first layout into the workspace and writes zip backups. A second run changes nothing.

## Configuration

`refinedet/configs/vantor-aircraft.yaml`

```yaml
project: vantor-aircraft
workspace: workspaces/vantor-aircraft  # relative to the folder where refinedet runs
device: <DEVICE>  # auto, cpu, a device number or an Ultralytics device string

target:  # where the scenes come from
  catalogs:
    vantor: https://vantor-opendata.s3.amazonaws.com/events/catalog.json
    maxar: https://maxar-opendata.s3.amazonaws.com/events/catalog.json
  asset: visual
  bands: [1, 2, 3]  # the three image bands (1-based), in RGB order
  value_range: null  # null = the data is 8-bit; [min, max] scales the values to 0..255
  gsd: 0.4  # nominal Vantor pixel size in metres; only used to scale the seed images
  max_cloud: 40  # percent
  max_new_scenes: 3  # per discover run

aoi:  # areas of interest: scenes must show one, predictions stay near one
  overture_release: "2026-11-18.0"  # pinned so results are reproducible
  theme: base
  type: infrastructure
  subtype: airport
  priority_classes: [international_airport, military_airport]  # their scenes come first
  max_scenes_per_aoi: 3
  buffer_m: 100  # blocks and exhaustive val tiles reach this far (metres) beyond the area
```

`refinedet/configs/vantor-aircraft.yaml`

```yaml
classes:  # class index = position; size_m is the smallest and largest object size, used by seeds with gsd auto
  aircraft: {size_m: [10, 70]}

seeds:  # other datasets that give the first training tiles; cap 0 skips a dataset
  - url: https://platform.ultralytics.com/ultralytics/datasets/xview
    cap: 750
    gsd: 0.3
    classes: {aircraft: {include: "aircraft|airplane|plane|helicopter", exclude: "hangar"}}

evaluate:
  min_target_objects: 200  # the best run is picked on the reviewed target val tiles once they hold this many objects

train:
  model: yolo11n-obb.pt  # yolo11n.pt, yolo11s.pt, yolo11n-obb.pt or yolo11s-obb.pt (OBB: backbone weights only)
  time_hours: 0.25  # wall clock cap of a run
```

Unknown keys and wrong types raise `ConfigError` with the key name. Defaults: `review_conf` 0.1, `max_det` 5000, batch 32, `random_share` 0.1, `margin_tiles` 1, `block_tiles` 8, `empty_fraction` 0.1, `own_val_share` 0.1.

## Workspace layout

```
workspaces/<name>/
  reviews/         reviews/<scene>.json and splits.json
  cache/           scenes.json, http/, airports/, predictions/, review_tiles/,
                   dataset/, validation/, errors/, best.json
  runs/            runs/<run>/weights/best.pt and history.csv
```

The reviews are the labels. The workspace is not in git. Back up `reviews/`.

## Discovery and area of interest query

The area of interest (AOI) source is Overture Maps GeoParquet on public S3, read with DuckDB. Scenes come from [[STAC]] catalogs.

- Pass one looks for AOIs of `priority_classes`. Pass two accepts any AOI class.
- An item needs the asset, a geometry and a cloud value at or below `target.max_cloud`.
- `walk_near` skips child collections whose extent misses the AOI union.

`refinedet/src/refinedet/aoi.py`

```python
    source = f"s3://overturemaps-us-west-2/release/{aoi.overture_release}/theme={aoi.theme}/type={aoi.type}/*.parquet"
    rows = _connection().execute(f"""
        SELECT id, class, names.primary, ST_AsWKB(geometry)
        FROM read_parquet('{source}', hive_partitioning=1)
        WHERE subtype = '{aoi.subtype}' AND class IN ({classes})
          AND ST_GeometryType(geometry) IN ('POLYGON', 'MULTIPOLYGON')
          AND bbox.xmin <= {east} AND bbox.xmax >= {west} AND bbox.ymin <= {north} AND bbox.ymax >= {south}
    """).fetchall()
```

DuckDB loads `httpfs` and `spatial`. Answers cache by SHA-1 of release and bounding box.

## Splits and leakage control

The split is by area of interest (AOI), never by scene. A split never changes after `discover` assigns it.

`refinedet/src/refinedet/splits.py`

```python
def assign_splits(splits, groups, names, share):
    total = sum(n for _, n in groups)
    val = sum(n for ids, n in groups if any(splits.get(a, {}).get("split") == "val" for a in ids))
    new = []
    for ids, n in groups:
        missing = [a for a in ids if a not in splits]
        if not missing:
            continue
        known = {splits[a]["split"] for a in ids if a in splits}
        if known:
            split = known.pop() if len(known) == 1 else "train"  # both splits already: the scene stays "mixed"
        else:
            split = "val" if n > 0 and val < share * total else "train"
            val += n if split == "val" else 0
        for a in missing:
            splits[a] = {"split": split, "name": names.get(a, ""), "assigned": time.strftime("%Y-%m-%d")}
        new += missing
    return new
```

`splits.val_share` is 0.2. `split_of` returns `train`, `val`, `mixed` or `unassigned`. Mixed scenes are unused.

## Prediction

This step uses [[Image Tiling]]. The review grid has no overlap. Prediction reads blocks of 8 x 8 tiles with a margin of one tile. Seed images use overlap 64.

`refinedet/src/refinedet/predict.py`

```python
def block_list(grid, area, tile, block_tiles, margin_tiles):
    """Blocks whose core touches the area, as (core, read window). Windows are (x0, y0, x1, y1) in grid pixels."""
    size, margin = block_tiles * tile, margin_tiles * tile
    blocks = []
    for bc in range(math.ceil(grid["cols"] / block_tiles)):
        for br in range(math.ceil(grid["rows"] / block_tiles)):
            core = (bc * size, br * size, min((bc + 1) * size, grid["width"]), min((br + 1) * size, grid["height"]))
            if not box(*core).intersects(area):
                continue
            read = (max(core[0] - margin, 0), max(core[1] - margin, 0),
                    min(core[2] + margin, grid["width"]), min(core[3] + margin, grid["height"]))
            blocks.append((core, read))
    return blocks
```

`refinedet/src/refinedet/geometry.py`

```python
def in_core(xyxy, core):
    """True when the box center is inside the core window (x0, y0, x1, y1), open on the far edges."""
    cx, cy = (xyxy[0] + xyxy[2]) / 2, (xyxy[1] + xyxy[3]) / 2
    return core[0] <= cx < core[2] and core[1] <= cy < core[3]
```

`refinedet/src/refinedet/predict.py`

```python
def choose_empty_tiles(candidates, detection_ids, split, random_share, rng):
    empty = sorted(set(candidates) - set(detection_ids))
    if split == "val":
        return empty
    wanted = max(1, round(random_share * len(detection_ids)))
    return rng.sample(empty, min(wanted, len(empty)))
```

- Block core is 8 x 640 = 5120 px. A block of all zeros is skipped. A box lands in every tile that shows at least 3 pixels of it.
- Boxes are stored as lon/lat polygons. A review file stays valid while the grid key (`target_gsd`, `scale`) matches.
- `fill-val` adds empty val tiles without a model. It refuses a partial prediction, another grid or a larger buffer.
- `check_classes` stops when model class names differ from the config.

## Review

The review queue uses [[Uncertainty Sampling]]: `uncertainty = min |conf - display_conf|` per tile. Every `review.random_every` place (10) is an empty tile. See [[Human-in-the-loop Labeling]].

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as review/app.py
    participant W as Workspace
    B->>A: POST save: scene, tile_id, created, statuses, complete
    A->>W: load_prediction(scene)
    A-->>B: 409 when created differs
    A->>A: lock, replace the tile entry
    A->>W: save_review(review_file)
    A-->>B: ok
```

`refinedet/src/refinedet/review/app.py`

```python
            present = True if "accepted" in statuses else (False if complete else None)
        ...
        entry = {
            "tile_id": tile_id, "kind": tile["kind"], "model": prediction["model"],
            "reviewed_at": datetime.now(timezone.utc).isoformat(), "complete": complete, "object_present": present,
            "boxes": [{"geometry": b["geometry"], "conf": b["conf"], "class": b["class"], "status": s} for b, s in zip(tile["boxes"], statuses)],
        }
```

| Tile | Question | Training use |
|---|---|---|
| Detection | Mark each box right or wrong. "Does every object of these classes have a green box?" | Complete tiles only. Red boxes alone teach an empty area. |
| Empty | Is an object present? | Answer no is used. Answer yes in a val AOI is a known miss. |

Incomplete labels: refinedet drops the tile from training when it is incomplete.

## Seed datasets, training, evaluation

`refinedet/src/refinedet/seed.py`

```python
def pick(tiles, limit, rng, empty_fraction):
    """Seeded sample of up to limit tiles: tiles with objects first, empty tiles make up empty_fraction of the result."""
    full = [t for t in tiles if t["lines"]]
    empty = [t for t in tiles if not t["lines"]]
    n_full = min(len(full), round(limit * (1 - empty_fraction)))
    n_empty = min(len(empty), round(n_full * empty_fraction / (1 - empty_fraction)))
    return rng.sample(full, n_full) + rng.sample(empty, n_empty)
```

| Topic | Fact |
|---|---|
| Class rule | Per project class: regular expression `include`, optional `exclude`, case-insensitive. A dataset class that matches two project classes is an error. |
| Scale | `seed_gsd / target.gsd`. `auto` uses the median over boxes of `mean(size_m) / longest box side`. `INTER_AREA` shrinks, `INTER_LINEAR` enlarges. |
| Tiles | 640 px, overlap 64, box needs `min_visible` area and 3 px. |
| Random seed | Key `random_seed:name` per dataset, so one dataset never moves another val split. |
| Training | `epochs` 100, `time` = `train.time_hours` (0.25). `train.platform: false` removes the API key from the environment. |
| Best run | Highest mAP50-95. |
| Reported confidence | The point of the best mean F1 curve. |
| Error layer | `analyse` matches greedily by confidence at `match_iou` 0.5 and writes `tp`, `fp`, `fn` GeoJSON. |

Evaluation uses Ultralytics validation. The best run has the best mAP50-95. See [[Average Precision]]. Recall is an upper bound, because objects that no candidate finds never enter the truth.

`refinedet/src/refinedet/evaluate.py`

```python
    min_boxes = config.evaluate.min_target_objects
    # The best run is picked on the reviewed target val tiles once they hold enough objects, else on all val tiles
    # (mostly Ultralytics imagery). Below it, a few objects would decide the pick by chance.
    by_target = target_boxes >= min_boxes
```

## Setup and run

```
cd refinedet
uv sync
uv run --env-file .env refinedet -c configs/vantor-aircraft.yaml prepare
uv run refinedet -c configs/vantor-aircraft.yaml train
uv run refinedet -c configs/vantor-aircraft.yaml evaluate
uv run refinedet -c configs/vantor-aircraft.yaml discover
uv run refinedet -c configs/vantor-aircraft.yaml predict
uv run refinedet -c configs/vantor-aircraft.yaml review
```

`prepare` needs `ULTRALYTICS_API_KEY=<API_KEY>` in `.env`. The review page is at `http://localhost:5000/review`. Run `uv run pytest`. The tests need no network and no GPU.

> [!success] Lessons learned
> - Split by place, not by scene or tile. refinedet splits by AOI.
> - Keep "not marked" and "background" as different facts. refinedet drops an incomplete tile, which wastes labeled boxes.
> - Ask the reviewer a completeness question. Even then, recall is an upper bound.
> - Pin sources of randomness per unit. refinedet seeds each seed dataset on its own key.

## Concepts

- [[Pseudo-labeling]]
- [[Uncertainty Sampling]]
- [[Image Tiling]]
- [[Average Precision]]
- [[Human-in-the-loop Labeling]]
- [[STAC]]
