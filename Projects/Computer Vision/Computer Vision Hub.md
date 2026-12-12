---
type: hub
group: Computer Vision
tags:
  - hub
  - project/computer-vision
---

# Computer Vision Hub

Back to [[GitHub Projects Index]].

> [!abstract] Summary
> Eight sibling projects explore one problem: build an object detector for satellite images of a new sensor with little human effort.
> This hub carries the implementation context without the source code. Parameter values come from the code. Where a value comes from a README or a plan, the text says so.
> Paths are relative to the folder that holds the projects. Placeholders such as `<API_KEY>` and `<DATA_DIR>` replace machine-specific values.

## Overview and lineage

| Project | Dates | Stack | License | State |
|---|---|---|---|---|
| [[ship-detections]] | 3 commits, Feb 2026 | Python script, AIS websocket | none stated | Logger only. Two request functions are placeholders. |
| [[umbra]] | file dates, 12 Nov 2026 | Flask stub, notebooks, `umbra_py` | none stated | Notes and two example notebooks. No model code. |
| [[oslabel]] | 5 commits, 24 Nov 2026 | Flask, folium, rio-tiler, rasterio, pystac | none stated | Working labeling app for five data vendors. |
| [[open-annotate]] | file dates, 25 Nov 2026 | none (plan only) | none | Two plan documents and an empty README. |
| [[airplane-model]] | file dates, 25 Nov 2026 | Ultralytics YOLO11 scripts | none stated | Early prototype: train, predict, evaluate, view. |
| [[refinedet]] | 1 commit, 26 Nov 2026 | Ultralytics YOLO11, DuckDB, Flask | AGPL-3.0 | Working command line pipeline with a review page. |
| [[cv-model-maker]] | 2 commits, 28 Nov 2026 | LibreYOLO families, Flask, SQLite | MIT | Working app. Detectors sit behind a protocol. |
| [[cvmm]] | 8 commits, 30 Nov 2026 | In-house FCOS on torchvision, Flask, SQLite | not decided (non-commercial) | Most developed. Full active learning loop. |

The dates show the order of work. They do not prove which design influenced which.

```mermaid
flowchart TD
    SD[ship-detections: AIS logger]
    UM[umbra: SAR notes and notebooks]
    OS[oslabel: labeling app]
    OA[open-annotate: plan only]
    AM[airplane-model: YOLO prototype]
    RD[refinedet: CLI with review page]
    CM[cv-model-maker: adapter protocol]
    CV[cvmm: in-house FCOS]

    OS ==>|label chips as ground truth| AM
    OS -.->|same goal, re-planned| OA
    AM ==>|YOLO training and AOI tiling ideas| RD
    RD ==>|brief: contract, cache cap, subclasses| CM
    CM ==>|rewrite, same package name| CV
```

> [!warning] Not verified
> The edges from airplane-model to refinedet and from refinedet to cv-model-maker are inferences. No document states them.

- [[cv-model-maker]] and [[cvmm]] share the package name `cvmm` but no code. cvmm is a rewrite with a different design.
- [[refinedet]] is the oldest trainer. `refinedet/NOTES.md` holds a project brief that cv-model-maker implements in part.
- [[open-annotate]] is a re-plan after [[oslabel]]. Its files are newer than the last oslabel commit.
- cvmm limits AGPL software to one optional model. refinedet uses Ultralytics and carries AGPL-3.0.
- [[umbra]] and [[ship-detections]] are independent sandboxes.

| Design axis | cv-model-maker | cvmm |
|---|---|---|
| Detector | LibreYOLO behind a `Detector` protocol | In-house torchvision FCOS |
| State | Key value SQLite | SQLite with migrations and a job runner |
| Review sample | Random pseudo-labeled tiles | Uncertainty sampling |
| Score | Hand-labeled holdout | Review-based test set with bootstrap intervals |

### Common loop of the three trainers

The three trainers are [[refinedet]], [[cv-model-maker]] and [[cvmm]]. They follow one loop. See [[Human-in-the-loop Labeling]] and [[Pseudo-labeling]].

```mermaid
flowchart LR
    SRC[Labeled source datasets] ==> GEN[General model]
    NEW[Unlabeled scenes of the new sensor] ==> TILES[Tiles inside areas of interest]
    GEN ==> CAND[Candidate boxes]
    TILES ==> CAND
    CAND ==> REV[Human review: accept or reject]
    REV ==> FT[Train or fine-tune]
    FT ==> CAND
    REV ==> EVAL[Evaluate on held-out tiles]
    FT ==> EVAL
```

The person never draws a box in the normal path. The person accepts or rejects boxes and says whether a tile is complete.

## Projects

| Project | Status | Purpose |
|---|---|---|
| [[cvmm]] | implemented | Local web app with a full active learning loop and an in-house FCOS detector. |
| [[cv-model-maker]] | implemented | Adapts a detector to a new optical sensor with no labels. Detectors sit behind a protocol. |
| [[refinedet]] | implemented | Command line pipeline that trains YOLO11, predicts scenes and collects review answers. |
| [[airplane-model]] | prototype | Tests whether a YOLO model trained on airplane datasets finds airplanes in open satellite imagery. |
| [[oslabel]] | implemented | Local web app that draws labeled boxes on open satellite scenes of five vendors. |
| [[open-annotate]] | plan-only | Re-plan of the labeling app. No code exists. |
| [[umbra]] | stub | Sandbox for Umbra SAR open data. No model code. |
| [[ship-detections]] | stub | AIS data logger. No detector exists. |

## Shared concepts

### Tiling

See [[Image Tiling]].

| Project | Method |
|---|---|
| cvmm | `axis_starts` spreads origins evenly. Defaults: size 640, overlap 64. The UI allows size 128 to 2048. |
| cv-model-maker | `tile_starts` steps by `size - overlap` and anchors the last tile to the scene edge. Defaults: 640 and 64. Window is `round(tile / scale)` pixels, resized to the tile. |
| refinedet | Review grid has no overlap. Prediction reads blocks of 8 x 8 tiles with a margin of one tile. Seed images use overlap 64. |
| airplane-model | Step is `tile - overlap`. Prediction uses 640 and 160. Edge tiles pad with gray 114. |
| oslabel | No tiling. A label writes one chip around the box. |

The code of `axis_starts` is in [[cvmm]]. The code of `tile_starts` is in [[cv-model-maker]].

### Leakage control

| Project | Rule |
|---|---|
| cvmm | A test tile blocks every tile that overlaps it in pixels. Blocked tiles leave the review queue and the training set. |
| cv-model-maker | `pipeline.overlaps` tests shared pixels in one scene and shared lon/lat boxes across scenes. |
| refinedet | The split is by area of interest (AOI), never by scene. A split never changes after `discover` assigns it. |
| airplane-model | Tuning chips and test chips are separate scenes in the config. Test chips score once. |

### Uncertainty sampling

See [[Uncertainty Sampling]].

| Project | Rule |
|---|---|
| cvmm | Rank by `MIN(ABS(2 * score - 1))` per tile. With probability `random_share` (0.15) return a random pool tile. |
| refinedet | `uncertainty = min \|conf - display_conf\|` per tile. Every `review.random_every` place (10) is an empty tile. |
| cv-model-maker | None. It draws random pseudo-labeled tiles. |

### Incomplete labels

An unmarked object must not teach the model that the area is background.

- cvmm masks the loss per class (`negatives_valid`). Rejected boxes still teach background in their own area.
- refinedet and cv-model-maker drop the tile from training when it is incomplete.

### Evaluation

See [[Average Precision]].

| Project | Method |
|---|---|
| cvmm | Own all-point AP at IoU 0.5 on reviewed complete test tiles. 200 bootstrap resamples give 95% intervals. |
| cv-model-maker | Own mAP50 at parent-class level on hand-labeled holdout tiles. Recorded after each fine-tune. |
| refinedet | Ultralytics validation. Best run has the best mAP50-95. |
| airplane-model | Confidence sweep 0.05 to 0.50 on tuning chips. Best F1 at IoU 0.3 picks the confidence. |

Recall is an upper bound in cvmm and refinedet. Objects that no candidate finds never enter the truth.

### Area of interest sources

See [[OpenStreetMap]] for the Overpass source.

| Project | Source |
|---|---|
| cvmm | OpenStreetMap through Overpass. Tag filters such as `aeroway=aerodrome`. |
| cv-model-maker | Overpass plus Nominatim place search. |
| refinedet | Overture Maps GeoParquet on public S3, read with DuckDB. |
| airplane-model | A WKT polygon in `config.toml`. |

### Concept notes

- [[STAC]]
- [[Pseudo-labeling]]
- [[Uncertainty Sampling]]
- [[Image Tiling]]
- [[Average Precision]]
- [[Human-in-the-loop Labeling]]
- [[Synthetic Aperture Radar]]
- [[AIS]]

## Lessons learned

> [!success] Lessons learned
> - Split by place, not by scene or tile. Random tile splits leak because tiles overlap and scenes repeat.
> - Keep "not marked" and "background" as different facts. cvmm masks the loss per class. Dropping the tile wastes labeled boxes.
> - Ask the reviewer a completeness question. Even then, recall is an upper bound.
> - Keep source-independent modules apart from the UI. oslabel keeps its data facts in `vendors.py`, `index.py` and `imagery.py`.
> - Write files atomically: a temporary file, then a replace.
> - Pin sources of randomness per unit. refinedet seeds each seed dataset on its own key.
> - A library detector speeds the first prototype but limits loss control. cvmm wrote its own FCOS head for per-class negative masks.
> - Plans and READMEs drift from code. Read the code and the config together.
> - Evict only unreviewed tiles from caches. A user never loses labeled work to a disk limit.

## Reading order

1. This hub, for the overview and the shared concepts.
2. [[cvmm]], the most developed project.
3. [[cv-model-maker]], the project that cvmm rewrites.
4. [[refinedet]], the oldest trainer.
5. [[airplane-model]], the early prototype.
6. [[oslabel]] and [[open-annotate]], the labeling app and its re-plan.
7. [[umbra]] and [[ship-detections]], the independent sandboxes.
