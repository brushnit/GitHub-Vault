---
type: project
group: Anomaly Detection
status: prototype
stack:
  - Python
  - h3
  - shapely
  - numpy
aliases:
  - H3 synthetic tensor
tags:
  - project/anomaly-detection
  - tech/h3
  - tech/shapely
source: ANOMALY_DETECTION_README
---
# h3_ml

> [!abstract] Summary
> This folder holds one notebook, `generate_data.ipynb`. It makes a synthetic tensor (time x H3 cell x feature) for the H3 design of [[anomaly-detection]]. It builds the input tensor only. No model exists. The folder has no git repository.

## Lineage and related

- [[Anomaly Detection Hub]]: the group hub and the lineage diagram.
- [[anomaly-detection]]: its H3 design documents define the tensor, the encoding rule and the model plan.
- [[pyod-testing]]: sibling folder. It does not use the tensor.

## Purpose

| Project | Goal |
|-|-|
| H3 documents and `h3_ml` | Plan a system that scores a whole spatial pattern (a mosaic of H3 cells). |

## Status

| Part | Status |
|-|-|
| `h3_ml/generate_data.ipynb` | Builds the input tensor only. No model. |

## Data contract

The encoding follows the H3 design documents of [[anomaly-detection]].

> [!warning] Not verified
> From the H3 documents. These were not re-read for this revision.

| Item | Content |
|-|-|
| Model input | Tensor (time, H3 cell, feature). A persisted index maps each H3 cell ID to a column. |
| Encoding rule (`H3_notes.docx`) | 0 means unobserved. NaN means unknown. |

## Key modules

| Path | Content |
|-|-|
| `generate_data.ipynb` | Eight cells (the last is empty). Builds a synthetic tensor. |

## Architecture and data flow

```mermaid
flowchart LR
    P["WKT polygon box"] ==> H["h3.geo_to_cells(h3_poly, 8)"]
    H ==> S["per-cell scalar: Beta(2, 5), clip 0 to 1"]
    T["36 timestamps, Gamma(2, 1) gaps"] ==> X
    S ==> X["tensor (36, n_cells, 3)"]
    X ==> R["x1 NaN to 0; x2 and x3 floor to 2 decimals, NaN rule"]
```

## Implementation details

Source: `h3_ml/generate_data.ipynb`, cell 2. The WKT value is replaced by a placeholder (a box of about 0.07 by 0.05 degrees).

```python
# GET H3 CELLS FOR BBOX TARGET
bbox = 'POLYGON((<lng> <lat>, ... ))' # target
geom = wkt.loads(bbox)
outer = [(lat, lng) for lng, lat in list(geom.exterior.coords)[:-1]]
h3_poly = h3.LatLngPoly(outer)
h3_cells = h3.geo_to_cells(h3_poly, 8)
```

Source: cells 3 and 4.

```python
dist = np.random.beta(2, 5, len(h3_cells))                # left-heavy on [0, 1]
...
values = np.clip(dist, low, high)
h3_scalar = dict(zip(h3_cells, values))
...
start = pd.Timestamp("2025-10-17 00:00")
end   = pd.Timestamp("2026-09-30 00:00")
n = 36

gaps = np.random.gamma(shape=2, scale=1, size=n - 1)
df = pd.DataFrame({"timestamp": [start, *(start + (end - start) * x for x in np.cumsum(gaps)[:-1] / gaps.sum()), end]})
```

Source: cell 5.

```python
x1_scalar = 0.3
x2_scalar = 0.01
x3_scalar = 0.05
...
tensor = np.random.rand(len(df), len(h3_cells), len(features))
tensor *= np.array(list(h3_scalar.values()))[None, :, None]
tensor *= x_scalar[None, None, :]
tensor = np.clip(tensor, low_val, high_val)

# 2. SET X1 NULLS TO 0, FLOOR ALL TO 2 DECIMAL PLACES
tensor[:, :, 0] = np.nan_to_num(tensor[:, :, 0], nan=0.0)
tensor[:, :, 1:] = np.floor(tensor[:, :, 1:] * 100) / 100

for idx in [1, 2]:
    slice_feat = tensor[:, :, idx]

    if not np.any(slice_feat >= 0.01):
        # If no value in this feature is >= 0.01, set all to NaN
        tensor[:, :, idx] = np.nan
    else:
        # Else, set null or negative values to 0.0
        tensor[:, :, idx] = np.where(
            np.isnan(slice_feat) | (slice_feat < 0),
            0.0,
            slice_feat
        )
```

- The notebook uses `np.random.seed(42)`. It does not save the tensor. The timestamps only set the first axis length.
- The encoding follows `H3_notes.docx`: 0 means unobserved, NaN means unknown.

> [!note] Not shown
> The notebook does not save the tensor. The README shows no tensor values.

> [!info] Derived
> The product for `x2` is strictly below 0.01, so flooring gives 0.00 everywhere. The `x2` feature is therefore all NaN. The `x3` feature keeps values. This is arithmetic only, the notebook was not run.

## Design decisions

| Decision | Reason |
|-|-|
| Synthetic data first | Known ground truth (sines plus noise) and controlled sparsity. No real data in these folders. |
| H3 as the spatial backbone, not the model | Cell index and mosaic tensor are the stable interface. PCA, Isolation Forest or an autoencoder can replace each other. |

## Setup and run

No folder has a requirements file, lock file or package definition. Versions are not recorded. The list comes from import statements.

| Scope | Packages |
|-|-|
| `h3_ml` | `h3` (version 4 API: `LatLngPoly`, `geo_to_cells`), `shapely` |

Create a virtual environment in each folder. Start Jupyter in the notebook's own folder, because the notebooks import the generator by file name.

Notebook to run:

```
h3_ml/generate_data.ipynb
```

> [!success] Lessons learned
> - Unsupervised detectors depend on data quality more than on model choice.
> - Mark missing data with explicit rules. The H3 notes separate zero (unobserved) from NaN (unknown).

## Concepts

- [[H3 Spatial Index]]
