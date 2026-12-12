---
type: project
group: Computer Vision
status: stub
stack:
  - Python
  - Flask
  - umbra_py
  - notebooks
aliases:
  - Umbra SAR sandbox
tags:
  - project/computer-vision
  - tech/flask
  - tech/umbra-py
source: CV_README
---
# umbra

> [!abstract] Summary
> umbra is a sandbox for Umbra [[Synthetic Aperture Radar]] open data (GEC GeoTIFF only). It holds notes and two example notebooks. No model code exists. The files date from 12 Nov 2026 and no license is stated.

## Lineage and related

- [[Computer Vision Hub]]: the group of eight sibling projects that share one problem.
- [[ship-detections]]: the other independent sandbox. Neither sandbox depends on a sibling.
- [[oslabel]]: Umbra is one of the five oslabel vendors.

## Purpose

The folder collects ideas and example code for Umbra SAR data. The main plan is a U-Net trained on masks rasterized from [[OpenStreetMap]].

## Data flow

```mermaid
flowchart LR
    S1[snapshot] ==> S2[select scenes]
    S2 ==> S3[chip]
    S3 ==> S4[fetch OSM]
    S4 ==> S5[rasterize]
    S5 ==> S6[amplitude to dB]
    S6 ==> S7[tile filter]
    S7 ==> S8[split by scene or location]
    S8 ==> S9[train small U-Net]
    S9 ==> S10[evaluate IoU and F1]
```

The diagram follows `docs/OSM.md`, a plan for a U-Net trained on masks rasterized from OpenStreetMap. Tasks run from water (easiest) to roads and land use. Constraints: label noise, layover, class imbalance, boundary pixels, resolution from 16 cm to 1 m.

> [!warning] Not verified
> The pipeline is a plan. No code implements it.

## Key modules

`umbra/README.md` lists seven ideas: speckle filtering, land-cover clustering, change detection, self-supervised features, weak segmentation from OSM masks, few-shot detection and anomaly detection. `docs/OSMROADS.md` is a five-line outline. `src/umbra/main.py` is a Flask app that returns one line of text.

`umbra/src/notebooks/hello_umbra.py`

```python
from umbra_py import UmbraCatalog
catalog = UmbraCatalog()
items = list(
    catalog.search(
        start="2024-01-01",
        end="2024-12-31",
        product_types=["GEC"],  # geocoded, north-up amplitude GeoTIFF
        max_per_task=1,  # one pass per site keeps the walk short
        limit=1,
    )
)
item = items[0]
...
feature = item.to_geojson()
...
png = save_quicklook(
    item,
    "hello_umbra.png",
    db=True,
    colormap="magma",
    max_size=512,  # small, fast overview
)
```

`download_and_open_gec.py` also streams a downsampled array to xarray in dB, plots a histogram and downloads the GEC asset.

## Setup and run

Run `cd umbra` and `uv sync`. Then run the cell scripts.

> [!note] Not shown
> The folder has no model, no training results and no evaluation numbers.

> [!success] Lessons learned
> - Split by place, not by scene or tile. Random tile splits leak because tiles overlap and scenes repeat.
> - Plans and READMEs drift from code. Read the code and the config together.

## Concepts

- [[Synthetic Aperture Radar]]
- [[OpenStreetMap]]
