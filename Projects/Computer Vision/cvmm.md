---
type: project
group: Computer Vision
status: implemented
stack:
  - Python
  - Flask
  - SQLite
  - torchvision FCOS
aliases:
  - cvmm in-house FCOS active learning app
tags:
  - project/computer-vision
  - tech/flask
  - tech/sqlite
  - tech/torchvision
  - tech/fcos
source: CV_README
---

# cvmm

> [!abstract] Summary
> cvmm is one local web app. It trains a general model on labeled datasets of other sensors, scores unlabeled images of the new sensor, and trains a new model on the reviewed tiles.
> It is the most developed of the eight sibling projects. It has a full active learning loop with an in-house FCOS detector on torchvision.
> The project has 8 commits (30 Nov 2026). The license is not decided (non-commercial).

## Lineage and related

- [[Computer Vision Hub]]: overview, lineage diagram and shared concepts of all eight projects.
- [[cv-model-maker]]: shares the package name `cvmm` but no code. cvmm is a rewrite with a different design.
- [[refinedet]]: uses Ultralytics and carries AGPL-3.0. cvmm limits AGPL software to one optional model.

| Design axis | [[cv-model-maker]] | cvmm |
|---|---|---|
| Detector | LibreYOLO behind a `Detector` protocol | In-house torchvision FCOS |
| State | Key value SQLite | SQLite with migrations and a job runner |
| Review sample | Random pseudo-labeled tiles | [[Uncertainty Sampling]] |
| Score | Hand-labeled holdout | Review-based test set with bootstrap intervals |

## Purpose

cvmm is one local web app. It trains a general model on labeled datasets of other sensors, scores unlabeled images of the new sensor, and trains a new model on the reviewed tiles. See [[Human-in-the-loop Labeling]] for the review approach.

## Architecture

```mermaid
flowchart TD
    subgraph web[Flask app: cvmm.app, cvmm.web.*]
        P[pages.py]
        S[sources.py]
        L[labeling.py]
        T[settings.py]
    end
    JR[JobRunner: one worker thread]
    DB[(SQLite: cvmm.db)]
    IMG[ImageStore]
    DS[DatasetStore]
    LB[LabelStore]
    MD[ModelStore]
    RJ[RoundJobs and GeneralTrainer]
    DET[detector: model, data, train, metrics]

    web ==> JR
    web ==> DB
    JR ==> RJ
    JR ==> IMG
    JR ==> DS
    RJ ==> DET
    RJ ==> LB
    RJ ==> MD
    IMG ==> DB
    DS ==> DB
    LB ==> DB
    MD ==> DB
```

The `data` folder holds `cvmm.db`, tiles, overviews, models and an HTTP cache.

## Data flow

### Job chain

```mermaid
flowchart LR
    A[add-images or stac-add] ==> B[osm-select]
    G[import-dataset] ==> H[train-general]
    B ==> C[candidates]
    H ==> C
    C ==> R[review in the browser]
    R ==> N[train-new]
    N ==>|submits| C
    R ==> TC[test-candidates]
    TC ==> R
    R ==> AC[accuracy]
```

`cvmm/src/cvmm/app.py`

```python
    app.extensions["jobs"] = JobRunner(
        db,
        {
            "device-check": device_check_job,
            "add-images": store.add_images_job,
            "import-dataset": PlatformImporter(dataset_store, client).job,
            "train-general": trainer.job,
            "stac-events": stac_source.events_job,
            "stac-scan": stac_source.scan_job,
            "stac-add": stac_source.add_job,
            "osm-select": osm_selector.select_job,
            "candidates": rounds.candidates_job,
            "train-new": rounds.train_job,
            "test-candidates": rounds.test_candidates_job,
            "accuracy": rounds.accuracy_job,
        },
    )
```

`cvmm/src/cvmm/jobs.py`

```python
class JobContext:
    def submit(self, kind: str, params: dict | None = None) -> int:
        return self.submit_job(kind, params)

    def cancelled(self) -> bool:
        return self.cancel.is_set()

    def progress(self, fraction: float, message: str = "") -> None:
        with self.db.connect() as conn:
            conn.execute(
                "UPDATE jobs SET progress = ?, message = ? WHERE id = ?",
                (fraction, message, self.job_id),
            )
```

- SQLite runs in WAL mode with foreign keys on. Each call opens a short connection with a 30 second timeout.
- Migrations are a list of SQL scripts. The `user_version` pragma stores the applied count.
- One daemon thread runs one job at a time. On start, jobs in state `queued` or `running` become `failed` with the error `interrupted by restart`.

### Schema

```mermaid
erDiagram
    images ||--o{ tiles : has
    tiles ||--o{ detections : has
    tiles ||--o| tile_reviews : has
    new_classes ||--o{ detections : labels
    general_classes ||--o{ new_classes : parent
    datasets ||--o{ dataset_images : has
    dataset_images ||--o{ dataset_boxes : has
    datasets ||--o{ class_mappings : maps
    general_classes ||--o{ class_mappings : target
```

Other tables: `settings`, `jobs`, `models`, `review_events`, `stac_events`, `stac_items`.

`cvmm/src/cvmm/db.py`

```sql
CREATE TABLE detections (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tile_id INTEGER NOT NULL REFERENCES tiles (id) ON DELETE CASCADE,
    round INTEGER NOT NULL,
    source TEXT NOT NULL,
    score REAL NOT NULL,
    x1 REAL NOT NULL,
    y1 REAL NOT NULL,
    x2 REAL NOT NULL,
    y2 REAL NOT NULL,
    angle REAL NOT NULL DEFAULT 0,
    new_class_id INTEGER NOT NULL REFERENCES new_classes (id) ON DELETE CASCADE,
    status TEXT NOT NULL
);
CREATE TABLE tile_reviews (
    tile_id INTEGER PRIMARY KEY REFERENCES tiles (id) ON DELETE CASCADE,
    purpose TEXT NOT NULL,
    complete INTEGER,
    reviewed INTEGER NOT NULL DEFAULT 0,
    reviewed_at REAL,
    round INTEGER
);
```

### Tile pool and stretch

This project cuts scenes into tiles. See [[Image Tiling]]. The shared tiling, leakage and evaluation rules are in [[Computer Vision Hub]].

| Item | Value |
|---|---|
| Overview | Largest side 1024. A pixel is valid when the mask is above 0 and the band maximum is above 0. |
| `MIN_VALID_FRACTION` | 0.5. Tiles below it never enter the pool. |
| Stretch | `uint8`: 0 to 255. Other types: 2nd and 98th percentile of valid overview pixels, per band, stored per image. |
| Tile JPEG | Quality 95, written to a temporary file, then `os.replace`. |
| Remote COG | Read by window. GDAL merges range reads and retries HTTP errors 5 times. |
| Pixel size | Geographic CRS: 111320 m per degree of longitude times `cos(latitude)`, 110574 m per degree of latitude. |

Tiling method of cvmm: `axis_starts` spreads origins evenly. Defaults: size 640, overlap 64. The UI allows size 128 to 2048.

`cvmm/src/cvmm/raster.py`

```python
def axis_starts(length: int, size: int, overlap: int) -> list[int]:
    if length <= size:
        return [0]
    count = math.ceil((length - size) / (size - overlap)) + 1
    last = length - size
    return [round(last * index / (count - 1)) for index in range(count)]
```

### STAC rules

cvmm reads scenes from [[STAC]] catalogs.

`cvmm/src/cvmm/stac.py`

```python
OPERATORS = {
    "<": operator.lt,
    "<=": operator.le,
    ">": operator.gt,
    ">=": operator.ge,
    "==": operator.eq,
    "!=": operator.ne,
    "in": lambda value, allowed: value in allowed,
}

def keeps(properties: dict, rules: list[dict]) -> bool:
    for rule in rules:
        value = properties.get(rule["field"])
        if value is None:
            continue
        if not OPERATORS[rule["op"]](value, rule["value"]):
            return False
    return True
```

- Preset catalogs: Vantor and Maxar open data. Default asset: `visual`.
- A scan stores up to 200 items with scalar properties only. A field is `number`, `boolean` or `text` (at most 12 choices).
- Ordering operators on text fields raise an error. The add job takes the first 3 passing items.

### OpenStreetMap selection

The area of interest source is [[OpenStreetMap]] through Overpass. Tag filters such as `aeroway=aerodrome` select the areas.

`cvmm/src/cvmm/osm.py`

```python
    for tag in tags:
        key, _, value = tag.partition("=")
        selector = f'"{key}"="{value}"' if value else f'"{key}"'
        clauses += f"nwr[{selector}]({south:.6f},{west:.6f},{north:.6f},{east:.6f});"
    return f"[out:json][timeout:90];({clauses});out geom;"
```

- Nodes become points. Closed ways become polygons. Open ways become lines. Relations use `polygonize`.
- Buffer: 100 m default, 5000 m maximum. The code uses 111320 m per degree, a coarse value away from the equator.
- A prepared union of the buffered shapes tests each tile outline in EPSG:4326. The result is `tiles.in_pool`.
- Without tags, or without a CRS, the whole image stays in the pool.

## Key modules

### Detector

`cvmm/src/cvmm/detector/model.py`

```python
def build_detector(
    num_classes: int,
    backbone: str = "resnet50",
    pretrained: str = "none",
    trainable_layers: int = 3,
    score_thresh: float = 0.05,
    max_detections: int = 300,
) -> FCOS:
    ...
    network = resnet_fpn_backbone(
        backbone_name=backbone,
        weights=IMAGENET_WEIGHTS[backbone] if pretrained == "imagenet" else None,
        norm_layer=FrozenBatchNorm2d,
        trainable_layers=5 if pretrained == "none" else trainable_layers,
        returned_layers=[2, 3, 4],
        extra_blocks=LastLevelP6P7(256, 256),
    )
    anchor_generator = AnchorGenerator(
        sizes=tuple((stride,) for stride in STRIDES), aspect_ratios=((1.0,),) * len(STRIDES)
    )
    head = MaskedFCOSHead(network.out_channels, anchor_generator.num_anchors_per_location()[0], num_classes)
```

| Item | Value |
|---|---|
| Backbones | `resnet50`, `resnet18`. COCO weights exist for `resnet50` only. |
| `pretrained` | `none`, `imagenet`, `coco`. COCO loading drops only the class output layers when shapes differ. |
| Strides | 8, 16, 32, 64, 128. One anchor per location. |
| Transform | `NoResizeTransform` (identity resize). `pad_to_size` pads to a fixed square, the tile size, at least 128. |
| Inference | Score threshold 0.05, 300 detections, top-k `max(1000, max_detections)`. |

### Masked loss

An unmarked object must not teach the model that the area is background. cvmm masks the loss per class (`negatives_valid`). Rejected boxes still teach background in their own area.

`cvmm/src/cvmm/detector/model.py`, inside `MaskedFCOSHead.compute_loss`

```python
        one_hot = torch.zeros_like(cls_logits)
        one_hot[foreground, class_targets[foreground]] = 1.0
        negatives_valid = torch.stack(
            [
                target.get(
                    "negatives_valid",
                    torch.ones(cls_logits.shape[-1], dtype=torch.bool, device=cls_logits.device),
                )
                for target in targets
            ]
        )
        weights = (negatives_valid[:, None, :] | foreground[:, :, None]).to(cls_logits.dtype)
        for index, target in enumerate(targets):
            rejected = target.get("negative_boxes")
            if rejected is None or len(rejected) == 0:
                continue
            centers = (anchors[index][:, :2] + anchors[index][:, 2:]) / 2
            inside = (
                (centers[:, None, 0] > rejected[None, :, 0])
                & (centers[:, None, 0] < rejected[None, :, 2])
                & (centers[:, None, 1] > rejected[None, :, 1])
                & (centers[:, None, 1] < rejected[None, :, 3])
            ).any(dim=1)
            weights[index, inside & ~foreground[index]] = 1.0
        loss_cls = (sigmoid_focal_loss(cls_logits, one_hot, reduction="none") * weights).sum()
```

- Box loss: generalized IoU on foreground locations. Centerness: binary cross entropy. All losses divide by `max(1, foreground count)`.
- The head counts boxes that got no location. A box smaller than the stride-8 grid can get none.
- `negatives_valid` for a review tile: the reviewer answer `complete`, for every class.
- `negatives_valid` for a source tile: true for mapped classes. A visible box of an unmapped class makes the tile incomplete for all classes.

`cvmm/src/cvmm/labels.py`

```python
            kept = [r for r in tile["detections"] if r["status"] in ("accepted", "auto") and r["new_class_id"] in position]
            rejected = [r for r in tile["detections"] if r["status"] == "rejected"]
            samples.append(
                Sample(
                    tile["path"],
                    np.array([[r["x1"], r["y1"], r["x2"], r["y2"]] for r in kept], dtype=np.float32).reshape(-1, 4),
                    np.array([position[r["new_class_id"]] for r in kept], dtype=np.int64),
                    np.full(len(classes), tile["complete"], dtype=bool),
                    np.array([[r["x1"], r["y1"], r["x2"], r["y2"]] for r in rejected], dtype=np.float32).reshape(-1, 4),
                )
            )
```

### Class mapping and head transplant

- General classes are a named list. Each source dataset maps its class indices to a general class or to nothing.
- A new class has a name and a parent. The text `large fixed wing : plane` sets a subclass. A name without a colon is its own parent.
- A general detection of class `g` becomes the first new class with parent `g`. The reviewer changes it with keys 1 to 9.

`cvmm/src/cvmm/detector/model.py`

```python
def transplant(target: FCOS, source: FCOS, row_sources: list[int | None]) -> None:
    class_keys = sorted(CLASS_OUTPUT_KEYS)
    own, other = target.state_dict(), source.state_dict()
    target.load_state_dict(
        {key: value for key, value in other.items() if key not in class_keys}, strict=False
    )
    rows = {key: own[key].clone() for key in class_keys}
    for key in class_keys:
        for row, origin in enumerate(row_sources):
            if origin is not None:
                rows[key][row] = other[key][origin]
    target.load_state_dict(rows, strict=False)
```

A new class takes the row of its parent. A class with no source row keeps random values. Start `general` maps by parent name. Start `previous` maps by class name.

### Training loop

`cvmm/src/cvmm/detector/train.py`

```python
WARMUP_ITERATIONS = 100
FINAL_LEARNING_RATE_SHARE = 0.01
MAX_GRADIENT_NORM = 10.0
MAX_SKIPPED_STEPS = 10

def learning_rate_share(iteration: int, total: int) -> float:
    warmup = min(WARMUP_ITERATIONS, max(1, total // 10))
    if iteration < warmup:
        return (iteration + 1) / warmup
    progress = (iteration - warmup) / max(1, total - warmup)
    cosine = 0.5 * (1 + math.cos(math.pi * progress))
    return FINAL_LEARNING_RATE_SHARE + (1 - FINAL_LEARNING_RATE_SHARE) * cosine
```

- AdamW, weight decay 1e-4. More than 10 skipped non-finite steps raise an error.
- `max_seconds` limits wall clock. Progress is the larger of iteration share and time share.
- Augmentation: random dihedral transform. It moves boxes and rejected boxes. Boxes with a side under 2 pixels are dropped.
- The loader drops the last incomplete batch. Images are 8-bit RGB divided by 255, then ImageNet mean and deviation.

### Review queue

This is [[Uncertainty Sampling]] in a [[Human-in-the-loop Labeling]] loop. The tile ranking uses `MIN(ABS(2 * score - 1))` per tile. With probability `random_share` (0.15) the queue returns a random pool tile.

A test tile blocks every tile that overlaps it in pixels. Blocked tiles leave the review queue and the training set.

```mermaid
stateDiagram-v2
    [*] --> pending: candidates job
    [*] --> auto: score at or above auto_accept
    pending --> accepted: reviewer accepts
    pending --> rejected: reviewer rejects
```

`cvmm/src/cvmm/labels.py`

```python
            rows = conn.execute(
                "SELECT detections.tile_id, MIN(ABS(2 * score - 1)) AS certainty FROM detections "
                "JOIN tiles ON tiles.id = detections.tile_id LEFT JOIN tile_reviews ON tile_reviews.tile_id = detections.tile_id "
                "WHERE detections.status = 'pending' AND tile_reviews.tile_id IS NULL AND in_pool = 1 "
                "GROUP BY detections.tile_id ORDER BY certainty, detections.tile_id"
            ).fetchall()
        blocked = self.overlapping(self.test_tile_ids()) | exclude
        ranked = [row["tile_id"] for row in rows if row["tile_id"] not in blocked]
        if rng.random() < self.setting("random_share"):
            picked = self.random_pool_tile(rng, exclude)
            if picked is not None:
                return picked
        return ranked[0] if ranked else None
```

`cvmm/src/cvmm/labels.py`

```python
DEFAULTS = {
    "auto_accept": None,
    "warn_after": 20,
    "min_accept_rate": 0.3,
    "max_incomplete_share": 0.5,
    "review_conf": 0.3,
    "random_share": 0.15,
    "target_map": None,
    "test_tiles": 100,
    "round": 1,
}
```

- `save_review` needs a mark for every pending box. A drawn box needs a side of at least 2 pixels. `complete` comes from "Are all objects marked?".
- The page counts actions and active milliseconds into `review_events`. `effort()` groups them by purpose and round.
- Early warning: after `warn_after` reviewed training tiles of round 1, the model "works" when accept rate is at least 0.3 and the incomplete share is at most 0.5.

### Test set and accuracy

Accuracy uses [[Average Precision]]: own all-point AP at IoU 0.5 on reviewed complete test tiles. 200 bootstrap resamples give 95% intervals.

`cvmm/src/cvmm/detector/metrics.py`

```python
def average_precision(scores: np.ndarray, matched: np.ndarray, num_truth: int) -> float:
    order = np.argsort(-scores, kind="stable")
    true_positive = np.cumsum(matched[order])
    false_positive = np.cumsum(~matched[order])
    recall = true_positive / num_truth
    precision = true_positive / (true_positive + false_positive)
    recall = np.concatenate([[0.0], recall])
    precision = np.concatenate([[precision[0]], precision])
    precision = np.maximum.accumulate(precision[::-1])[::-1]
    return float(np.sum((recall[1:] - recall[:-1]) * precision[1:]))
```

`cvmm/src/cvmm/detector/metrics.py`

```python
    ious = box_iou(pred_boxes, truth_boxes).numpy()
    taken = np.zeros(len(truth_boxes), dtype=bool)
    for index in np.argsort(-pred_scores.numpy(), kind="stable"):
        candidates = np.where(taken, -1.0, ious[index])
        best = int(candidates.argmax())
        if candidates[best] >= iou_threshold:
            taken[best] = True
            matched[index] = True
```

- `sample_test_tiles` shuffles tiles with valid fraction at least 0.5. It skips tiles that overlap reviewed, labeled or chosen test tiles.
- `test_candidates_job` scores at 0.1 with the general and the new model. `_deduplicate` merges them with `batched_nms` at IoU 0.5 per tile and class.
- Only reviewed tiles with `complete = 1` give truth. `accuracy_job` predicts at score 0.05. Precision and recall use threshold 0.5.
- The bootstrap draws tile indices with replacement 200 times with seed 0. The interval is the 2.5th and 97.5th percentile.
- Recall is an upper bound. Objects that no candidate finds never enter the truth.

### Source datasets, models, local rules

| Topic | Fact |
|---|---|
| Platform import | `ULTRALYTICS_API_KEY` from the environment, then `.env`. The key goes only to the API host. |
| Export format | NDJSON. First line: header with `class_names` and `task`. Image lines: signed URL, split, annotations. |
| Box format | `[class, cx, cy, w, h]` normalized. Oriented boxes are polygons. The importer also stores an enclosing box. |
| Download | 3 worker threads, `https` only, unlabeled images skipped, `max_train` and `max_val` cut each split. |
| Source tiling | Size 640, overlap 64. A box counts at 50% visible area. Empty tiles at most 25% of tiles with boxes. |
| Model files | `model.safetensors` plus `config.json`. Import limits: config 1 MB, weights 2 GB. |
| Local only | Binds `127.0.0.1`. Other host name gives 400. Foreign `Origin` on a non-safe request gives 403. |
| HTTP cache | JSON cached by SHA-1 of the URL. 0.2 s wait, 5 retries, backoff 2, timeout 120 s. |

## Setup and run

```
cd cvmm
uv sync
uv run cvmm
```

`cvmm/src/cvmm/app.py`

```python
    parser = argparse.ArgumentParser(prog="cvmm")
    parser.add_argument("--port", type=int, default=5000)
    parser.add_argument("--data-dir", type=Path, default=Path("data"))
```

Open `http://127.0.0.1:5000`. For Platform datasets, put `ULTRALYTICS_API_KEY=<API_KEY>` in `.env`. Run `uv run pytest`. The tests need no network and no GPU.

> [!note] Not shown
> The review page JavaScript has no browser test.

> [!success] Lessons learned
> - Keep "not marked" and "background" as different facts. cvmm masks the loss per class. Dropping the tile wastes labeled boxes.
> - A library detector speeds the first prototype but limits loss control. cvmm wrote its own FCOS head for per-class negative masks.
> - Split by place, not by scene or tile. Random tile splits leak because tiles overlap and scenes repeat.
> - Ask the reviewer a completeness question. Even then, recall is an upper bound.
> - Write files atomically: a temporary file, then a replace.

## Concepts

- [[STAC]]
- [[Pseudo-labeling]]
- [[Uncertainty Sampling]]
- [[Image Tiling]]
- [[Average Precision]]
- [[Human-in-the-loop Labeling]]
- [[OpenStreetMap]]
