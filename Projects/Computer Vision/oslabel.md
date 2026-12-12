---
type: project
group: Computer Vision
status: implemented
stack:
  - Python
  - Flask
  - folium
  - rio-tiler
  - rasterio
  - pystac
aliases:
  - Open satellite scene labeling app
tags:
  - project/computer-vision
  - tech/flask
  - tech/rasterio
  - tech/rio-tiler
  - tech/pystac
source: CV_README
---
# oslabel

> [!abstract] Summary
> oslabel is a local web app that draws labeled boxes on open satellite scenes. It reads scenes with HTTP range requests. Each label writes a full-resolution chip with [[STAC]] metadata. It works for five data vendors and has 5 commits (24 Nov 2026). No license is stated.

## Lineage and related

- [[Computer Vision Hub]]: the group of eight sibling projects that share one problem.
- [[open-annotate]]: a re-plan of the same goal. Its files are newer than the last oslabel commit.
- [[airplane-model]]: uses oslabel chips as ground truth for evaluation.
- [[umbra]]: Umbra is one of the five oslabel vendors.

> [!warning] Not verified
> The edge from oslabel to airplane-model and the edge from oslabel to open-annotate come from the lineage diagram in the README. The README says the dates show the order of work. They do not prove which design influenced which.

## Purpose

oslabel labels open satellite scenes with boxes. It does no tiling. A label writes one chip around the box.

## Architecture

```mermaid
flowchart TD
    IDX[index.py: scene index per vendor] ==> MAIN[main.py: Flask and folium]
    VEN[vendors.py: vendor table] ==> IDX
    VEN ==> MAIN
    MAIN ==>|tiles| IMG[imagery.py: rio-tiler]
    MAIN ==>|save label| LBL[labels.py]
    LBL ==>|crop| IMG
    LBL ==> OUT[(chips: tif, geojson, STAC Item)]
```

## Data flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as main.py
    participant L as labels.py
    participant I as imagery.py
    B->>M: POST /labels: scene_id, geometry, class_name
    M->>L: save_label(...)
    L->>I: write_crop(path, bbox)
    L->>L: write geojson and STAC Item
    M-->>B: 201 label_id
    B->>M: POST /scene/id/next
    M->>M: append vendor/scene_id to reviewed.txt
```

## Key modules

### Index and vendors

`oslabel/src/oslabel/vendors.py`

```python
@dataclass(frozen=True)
class Vendor:
    name: str
    title: str
    license: str
    attribution: str
    list_scenes: Callable[[], list[dict]]
    asset: Callable[[dict], str]
```

`oslabel/data/catalog/<vendor>.json`, one record, values replaced

```json
{"id": "<scene id>", "datetime": "<ISO time>", "item": "<STAC Item URL>", "asset": "<GEC image URL>"}
```

The `asset` key exists for umbra only. Maxar records hold `id`, `datetime` and `item`.

`oslabel/src/oslabel/index.py`

```python
    entries.sort(key=lambda e: (e["datetime"], e["id"]), reverse=True)
    ...
    tmp = path.with_suffix(".tmp")
    tmp.write_text(json.dumps(unique), encoding="utf-8")
    os.replace(tmp, path)
```

| Vendor | Scene is | Image | Index build |
|---|---|---|---|
| umbra | Folder with GEC image and STAC sidecar | `_GEC.tif` | Anonymous S3 listing. Date from the first 19 characters of the folder name. |
| capella | One GEC STAC Item | Polarization asset | One collection file. Date from a 14-digit timestamp in the file name. |
| iceye | One STAC Item | `grd-cog` | One collection file. Summary items skipped. |
| maxar | One STAC Item | `visual` | Three-level crawl. Ids and dates come from item URLs. Scene id: `<utm>_<quadkey>_<catalog id>`. |
| vantor | One STAC Item | `visual` | A pystac walk for item links. One fetch per item for its date. |

Licenses: Umbra, Capella and ICEYE are CC BY 4.0. Maxar and Vantor are CC BY-NC 4.0. The license and attribution go into every label. HTTP retries: 2, backoff 2, on 5xx.

### Chips and labels

`oslabel/src/oslabel/imagery.py`

```python
MAX_CROP_SCENE_FRACTION = 0.25
MAX_CROP_PIXELS = 4096 * 4096

    xs, ys = transform(
        "EPSG:4326",
        crs,
        [bbox[0], bbox[2], bbox[0], bbox[2]],
        [bbox[1], bbox[1], bbox[3], bbox[3]],
    )
    cols, rows = zip(*(~affine @ (x, y) for x, y in zip(xs, ys)))
    c0, c1 = max(math.floor(min(cols)), 0), min(math.ceil(max(cols)), src.width)
    r0, r1 = max(math.floor(min(rows)), 0), min(math.ceil(max(rows)), src.height)
    ...
    win = Window(c0, r0, c1 - c0, r1 - r0)
```

On a rotated grid (Umbra GEC) the chip covers more ground than the box. ICEYE has ground control points and no CRS, so the code uses `from_gcps`. The chip profile is deflate GeoTIFF with predictor 2 (integers) or 3 (floats). YCbCr photometric becomes RGB.

`oslabel/src/oslabel/labels.py`

```python
    tif, geojson, item_path = (
        folder / f"{label_id}{ext}" for ext in (".tif", ".geojson", ".json")
    )
    ...
        LabelExtension.add_to(item)
        LabelExtension.ext(item).apply(
            label_description=f"{class_name} label on scene {scene['id']}",
            label_type=LabelType.VECTOR,
            label_properties=["class"],
            label_classes=[LabelClasses.create(classes=classes, name="class")],
            label_tasks=["detection"],
        )
        ...
        item.add_link(pystac.Link("source", scene["asset_href"]))
        if scene.get("item_href"):
            item.add_link(
                pystac.Link("derived_from", scene["item_href"], media_type="application/json")
            )
```

A failed write removes all three files and the empty folder. The label id is `uuid4().hex`. The scene id must be a safe path component.

`oslabel/data/ontology.json`

```json
{
  "classes": [
    {"name": "vessel", "definition": "A watercraft such as a ship or boat."},
    {"name": "aircraft", "definition": "A fixed-wing or rotary-wing flying machine parked or moving on the ground."},
    {"name": "vehicle", "definition": "A wheeled or tracked land vehicle."},
    {"name": "building", "definition": "A permanent roofed structure."}
  ]
}
```

A one-band raster gets a 2nd to 98th percentile stretch of a preview (maximum size 1024). A raster with three or more bands needs 8-bit data. The tile layer stops above native zoom. Tiles carry `Cache-Control: max-age=86400`.

## Design decisions

- `REFACTOR.md` is a rebuild plan. Nothing in it is built.
- The plan proposes boxes in source pixels and lon/lat, SQLite as the one store, YOLO tile export at 640 px and a versioned two-level ontology.
- oslabel keeps its data facts in `vendors.py`, `index.py` and `imagery.py`, apart from the UI.

## Setup and run

```
cd oslabel
uv sync
uv run python -m oslabel.index --vendor umbra
uv run oslabel --vendor umbra
```

The index needs network access. The app serves port 5000. Run `uv run pytest`. The tests use synthetic GeoTIFFs and fake catalogs.

> [!warning] Not verified
> The README gives index build times: umbra about 80 s, maxar about 6.5 min, vantor about 20 s. The guide did not measure them.

> [!success] Lessons learned
> - Keep source-independent modules apart from the UI. oslabel keeps its data facts in `vendors.py`, `index.py` and `imagery.py`.
> - Write files atomically: a temporary file, then a replace. The scene index uses this rule.

## Concepts

- [[STAC]]
- [[Synthetic Aperture Radar]]
- [[Human-in-the-loop Labeling]]
