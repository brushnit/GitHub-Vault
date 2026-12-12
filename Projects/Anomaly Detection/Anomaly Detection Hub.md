---
type: hub
group: Anomaly Detection
tags:
  - hub
  - project/anomaly-detection
---
# Anomaly Detection Hub

> [!abstract] Summary
> This hub groups three sibling folders about anomaly detection in unevenly spaced, seasonal count data. The data is synthetic, such as daily detections with gaps. The folders are [[anomaly-detection]], [[pyod-testing]] and [[h3_ml]]. Return to the [[GitHub Projects Index]].

The question: how do you find anomalies in unevenly spaced, seasonal count data, such as daily detections with gaps?

## Lineage

```mermaid
flowchart TD
    A[anomaly-detection notebooks: adtk and pyod exploration] ==> B[anomaly-detection pipeline-example: daily per-airport scoring sketch]
    A ==> C[pyod-testing: interpolation study and class-based pyod ensemble]
    A ==> D[anomaly-detection H3 documents: mosaic design]
    D ==> E[h3_ml: synthetic mosaic tensor]
```

> [!info] Lineage correction
> `pyod-testing` is not an earlier scratchpad. Its first commit is later than the first commit of `anomaly-detection`. It reuses the data generator of the main project.

| Folder | Git history | Role |
|-|-|-|
| `anomaly-detection` | 2026-02-27 to 2026-03-05, 13 commits | Main project. adtk and pyod notebooks, a daily pipeline sketch, H3 design documents. |
| `pyod-testing` | 2026-03-04 to 2026-03-07, 3 commits | Offshoot. Starts one week after the main project. Compares interpolation methods and builds pyod classes. |
| `h3_ml` | No git repository | One notebook. Makes a synthetic tensor (time x H3 cell x feature) for the H3 design. |

## Status of the parts

| Part | Status |
|-|-|
| Notebooks in `anomaly-detection/code/notebooks` and `pyod-testing` | Run end to end on synthetic data. |
| `anomaly-detection/code/pipeline-example` | Design sketch. No data loader. The `__main__` block contains only `pass`. |
| H3 documents | Design text with pseudo-code. No H3 model code exists. |
| `h3_ml/generate_data.ipynb` | Builds the input tensor only. No model. |

## Projects

| Project | Status | Purpose |
|-|-|-|
| [[anomaly-detection]] | prototype | Main project. adtk and pyod notebooks, a daily pipeline sketch, H3 design documents. |
| [[pyod-testing]] | prototype | Offshoot. Compares interpolation methods and builds pyod classes. |
| [[h3_ml]] | prototype | Makes a synthetic tensor (time x H3 cell x feature) for the H3 design. |

## Shared concepts

- [[Time Series Anomaly Detection]]
- [[PyOD]]
- [[Detector Ensemble Voting]]
- [[H3 Spatial Index]]

## Reading order

1. [[anomaly-detection]]: the main project and the source of the data generator.
2. [[pyod-testing]]: the interpolation study and the class-based pyod ensemble.
3. [[h3_ml]]: the synthetic tensor for the H3 design.
