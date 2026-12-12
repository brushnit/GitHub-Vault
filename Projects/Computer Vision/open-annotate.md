---
type: project
group: Computer Vision
status: plan-only
stack:
  - Flask
  - Leaflet
  - rio-tiler
aliases:
  - Satellite annotation plan
tags:
  - project/computer-vision
  - tech/flask
  - tech/leaflet
  - tech/rio-tiler
source: CV_README
---
# open-annotate

> [!abstract] Summary
> open-annotate has no code. The folder holds `PLAN.md`, `CONTEXT.md` and an empty `README.md`. The plan re-states the goal of [[oslabel]]. The files date from 25 Nov 2026 and no license exists.

## Lineage and related

- [[Computer Vision Hub]]: the group of eight sibling projects that share one problem.
- [[oslabel]]: the working labeling app. open-annotate is a re-plan after oslabel.

> [!warning] Not verified
> The README says open-annotate is a re-plan after oslabel because its files are newer than the last oslabel commit. The dates do not prove which design influenced which.

## Purpose

open-annotate plans a web tool to label satellite scenes with rectangles. No part of it is built.

## Plan

| Plan item | Value |
|---|---|
| Stack | Flask, Leaflet, Leaflet-Geoman rectangle tool, rio-tiler |
| Sources | Vantor first, then Maxar, SAR later |
| Catalog | One-time crawl to `data/catalog/<source>.json` |
| Label file | `data/labels/<source>/<scene>.json`, atomic write. Pixel coordinates are the truth, lon/lat beside them. |
| Export | `chips/<source>/<scene>/<n>.tif` (window 512 px or larger), one COCO file, one metadata JSON per chip |
| Categories | aircraft, vessel, railcar, vehicle, structure |
| Maxar boxes | Enclosing rectangle of four native corners (UTM is rotated against Web Mercator) |

The plan lists open questions, for example rasterio wheels on Python 3.14 and Maxar overviews.

> [!note] Not shown
> The folder has no code, no results and no setup steps. The `README.md` file is empty.

> [!success] Lessons learned
> - Plans and READMEs drift from code. Read the code and the config together.
> - Write files atomically: a temporary file, then a replace. The plan uses an atomic write for label files.

## Concepts

- [[Synthetic Aperture Radar]]
- [[Human-in-the-loop Labeling]]
