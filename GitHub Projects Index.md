---
type: index
tags:
  - index
aliases:
  - Projects Index
  - Home
---

# GitHub Projects Index

Vault source on GitHub: [brushnit/GitHub-Vault](https://github.com/brushnit/GitHub-Vault)

> [!abstract] Summary
> This vault documents 20 projects in 5 groups. The notes carry the implementation context: code excerpts, diagrams, formats and parameters.

## Groups

### Computer Vision
Hub: [[Computer Vision Hub]]. Detectors and labeling tools for satellite and radar imagery.

| Project | Status | Role |
|---|---|---|
| [[cvmm]] | implemented | Current detector builder with uncertainty sampling and a held-out test set |
| [[cv-model-maker]] | implemented | Earlier, separate design of the same idea |
| [[refinedet]] | implemented | Oldest. CLI that refines a YOLO detector for one sensor |
| [[airplane-model]] | prototype | First YOLO experiment on satellite imagery |
| [[oslabel]] | implemented | Local labeling app that reads scenes over HTTP |
| [[open-annotate]] | plan-only | Plan for a browser annotation app |
| [[umbra]] | stub | SAR data exploration notes |
| [[ship-detections]] | stub | AIS data logger |

### Anomaly Detection
Hub: [[Anomaly Detection Hub]].

| Project | Status | Role |
|---|---|---|
| [[anomaly-detection]] | prototype | Time series anomaly pipeline and notebooks |
| [[pyod-testing]] | prototype | Offshoot with PyOD and interpolation studies |
| [[h3_ml]] | prototype | Synthetic data generator for the H3 design |

### Transit Isochrones
Hub: [[Transit Isochrones Hub]].

| Project | Status | Role |
|---|---|---|
| [[travel-app]] | implemented | Click-on-map walking and transit isochrones |
| [[gtfs-isochrones]] | stub | Empty first attempt |

### Personal Finance
Hub: [[Personal Finance Hub]].

| Project | Status | Role |
|---|---|---|
| [[fiduciary]] | prototype | Working OFX analysis notebook |
| [[finance-app]] | stub | Planned rewrite, does not run |

### Standalone
These projects have no group hub.

| Project | Status | Role |
|---|---|---|
| [[nlp]] | implemented | PDF to summary pipeline with a local LLM server |
| [[local-audio-files]] | implemented | Audio download, split archive and browser player |
| [[side-channel]] | prototype | Acoustic keystroke recovery notebooks |
| [[personal-site]] | implemented | Static GitHub Pages site |
| [[GitHub-Vault]] | implemented | This vault, published with Quartz on GitHub Pages |

## Concepts

> [!note] General background
> Concept notes hold general definitions. Their "Used in" sections hold the project facts.

- Computer vision: [[STAC]], [[Pseudo-labeling]], [[Uncertainty Sampling]], [[Image Tiling]], [[Average Precision]], [[Human-in-the-loop Labeling]], [[Synthetic Aperture Radar]], [[AIS]]
- Anomaly detection: [[Time Series Anomaly Detection]], [[H3 Spatial Index]], [[PyOD]], [[Detector Ensemble Voting]]
- Transit: [[GTFS]], [[Isochrone]], [[OpenStreetMap]]
- Finance: [[OFX]], [[Recurring Expense Detection]], [[Fuzzy Merchant Matching]], [[Marimo Notebook]]
- NLP: [[Local LLM Server]], [[Recursive Chunked Summarization]], [[PDF Text Extraction]]
- Audio and web: [[yt-dlp]], [[Split Archive Volumes]], [[IndexedDB]], [[GitHub Pages]]
- Side channel: [[Acoustic Keystroke Side Channel]], [[MFCC]], [[K-means Clustering]], [[UMAP]]
- Vault publishing: [[Quartz]]

## Reading guide

> [!tip] Where to start
> Start with [[Computer Vision Hub]] for the largest body of work. Read [[Anomaly Detection Hub]] next. The other groups are short.

> [!warning] Reading caveats
> Each project note marks unverified, derived and known-defect items with callouts. The READMEs behind these notes came from code reading only. No code was run.
