---
type: project
group: Computer Vision
status: prototype
stack:
  - Python
  - Ultralytics YOLO11
aliases:
  - airplane-model YOLO prototype
tags:
  - project/computer-vision
  - tech/ultralytics
  - tech/yolo11
source: CV_README
---

# airplane-model

> [!abstract] Summary
> airplane-model is an early prototype. It tests whether a YOLO model trained on airplane datasets finds airplanes in open satellite imagery.
> It has scripts for train, predict, evaluate and view (file dates 25 Nov 2026). No license is stated.

## Lineage and related

- [[Computer Vision Hub]]: overview, lineage diagram and shared concepts of all eight projects.
- [[oslabel]]: its labeled chips serve as ground truth for the evaluation step.
- [[refinedet]]: later project. It takes the YOLO training and area of interest tiling ideas from airplane-model.

> [!warning] Not verified
> The edge from airplane-model to refinedet is an inference. No document states it.

## Data flow

```mermaid
flowchart LR
    AIR[Airbus aircraft dataset] ==> TILE[tile_airbus.py]
    TILE ==> TR[train.py]
    TR ==>|runs/name/weights/best.pt| PR[predict.py]
    STAC[STAC collection and WKT AOI] ==> PR
    PR ==>|items.json, detections.geojson| EV[evaluate.py]
    PR ==> VW[viewer.py]
    OSL[oslabel chips] ==> EV
```

`train.py` and `predict.py` use `# %%` cells. They run as scripts or cell by cell.

## Configuration

The area of interest is a WKT polygon in `config.toml`. Scenes come from a [[STAC]] collection.

`airplane-model/config.toml`

```toml
[train]
data   = "<DATA_DIR>/airbus-aircraft-640/data.yaml"   # tiled by tile_airbus.py, 640 px at 0.5 m, train list has 10% empty tiles
model  = "yolo11s.pt"
epochs = 30
patience = 10              # stop early when validation stops improving
imgsz  = 640
batch  = 16
name   = "airbus-s"        # run folder runs/<name>/
single_cls = true          # merges Airplane and Truncated_airplane into one "airplane" class

[predict]
weights = "airplane"       # run folder name, reads runs/<weights>/weights/best.pt
invert  = "both"          # "none" or "both". "both" also runs each tile with inverted colors (255-x) and merges the boxes before NMS
aoi = "POLYGON((<lon> <lat>, ...))"
max_cloud = 40     # skip items with eo:cloud_cover (percent of the whole scene) above this
gsd       = 0.35   # meters per pixel, every chip is resampled to this
plane_m   = [7, 100]   # keep boxes whose long side in meters is in this range
tile      = 640    # tile size in pixels, keep equal to train.imgsz
overlap   = 160    # tile overlap in pixels
conf      = 0.05   # minimum detection confidence, low on purpose, evaluate.py picks the threshold
iou       = 0.5    # NMS IoU threshold across overlapping tiles
```

## Key modules

### Training

`airplane-model/src/airplane_model/train.py`

```python
class AirplaneTrainer(DetectionTrainer):
    def get_dataset(self):
        """single_cls renames the class to "item"; keep "airplane" so the pretrained COCO airplane head row is copied."""
        data = super().get_dataset()
        if SINGLE:
            data["names"] = {0: "airplane"}
        return data
```

### Prediction and tiling

The method is [[Image Tiling]]. The step is `tile - overlap`. Prediction uses 640 and 160. Edge tiles pad with gray 114.

`airplane-model/src/airplane_model/predict.py`

```python
            part = img[y:y+TILE, x:x+TILE, ::-1]
            tile = np.full((TILE, TILE, 3), 114, np.uint8)
            tile[:part.shape[0], :part.shape[1]] = part
            tiles = [tile]
            if INVERT == "both":   # invert before padding, so the padding stays 114 in both
                inv = np.full((TILE, TILE, 3), 114, np.uint8)
                inv[:part.shape[0], :part.shape[1]] = 255 - part
                tiles.append(inv)
            for r in model.predict(tiles, conf=CONF, imgsz=TILE, verbose=False):
                b = r.boxes.cpu()
                xyxy.append(b.xyxy + torch.tensor([x, y, x, y])); conf.append(b.conf); cls.append(b.cls)
    xyxy, conf, cls = torch.cat(xyxy), torch.cat(conf), torch.cat(cls)
    keep = batched_nms(xyxy, conf, cls, IOU)   # tiles overlap, so one airplane can be found twice
```

`airplane-model/src/airplane_model/predict.py`

```python
    size_m = (xyxy[keep, 2:] - xyxy[keep, :2]).max(1).values * GSD   # box long side, one pixel is GSD meters
    n = len(keep); keep = keep[(size_m >= MIN_M) & (size_m <= MAX_M)]
```

| Topic | Fact |
|---|---|
| Source tiling | 640 px, overlap 64. The box center decides which tile owns a box. Train list: all tiles with aircraft plus 10% empty tiles. |
| Chip reading | `read_chip` resamples the AOI part of a COG to 0.35 m. It needs a lon/lat COG. Native pixel size comes from the WGS84 geodesic. |
| Why invert | COCO airplanes are darker than the sky. Satellite airplanes are lighter than tarmac. |
| Outputs | `items.json` (every chip), `detections.geojson` (`conf`, `item`, `date`), a copy of `config.toml`. |
| Evaluation | Labels are [[oslabel]] GeoJSON (class `aircraft`). Greedy match by confidence at IoU 0.3 on polygons. |

### Leakage control

Tuning chips and test chips are separate scenes in the config. Test chips score once.

### Evaluation

The method is a confidence sweep 0.05 to 0.50 on tuning chips. Best F1 at IoU 0.3 picks the confidence. See [[Average Precision]] for the general metric.

`airplane-model/src/airplane_model/evaluate.py`

```python
for conf in [round(0.05 * k, 2) for k in range(1, 11)]:
    tp, fp, fn, p, r, f1 = score(ev["tune"], conf)
    print(f"{conf:4.2f} {tp:5d} {fp:5d} {fn:5d}  {p:9.2f} {r:7.2f} {f1:6.3f}")
    if f1 > best[0]: best = (f1, conf)
```

## Setup and run

```
cd airplane-model
uv sync
uv run src/airplane_model/train.py
uv run src/airplane_model/predict.py
uv run src/airplane_model/evaluate.py test
uv run src/airplane_model/viewer.py
```

`tile_airbus.py` and `train.py` need `ULTRALYTICS_API_KEY=<API_KEY>` in `.env`. The viewer serves port 5000.

> [!note] Not shown
> There are no tests.

> [!success] Lessons learned
> - Split by place, not by scene or tile. Here the tuning chips and the test chips are separate scenes.
> - Plans and READMEs drift from code. Read the code and the config together.

## Concepts

- [[Image Tiling]]
- [[Average Precision]]
- [[STAC]]
