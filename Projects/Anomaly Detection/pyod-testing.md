---
type: project
group: Anomaly Detection
status: prototype
stack:
  - Python
  - pandas
  - pyod
aliases:
  - pyod interpolation study
tags:
  - project/anomaly-detection
  - tech/pyod
  - tech/pandas
source: ANOMALY_DETECTION_README
---
# pyod-testing

> [!abstract] Summary
> This offshoot of [[anomaly-detection]] measures how interpolation changes pyod results. It then packages the best flow as classes. The notebooks run end to end on synthetic data. Git history: 2026-03-04 to 2026-03-07, 3 commits.

## Lineage and related

- [[Anomaly Detection Hub]]: the group hub and the lineage diagram.
- [[anomaly-detection]]: main project. It starts one week earlier. This project reuses its data generator.
- [[h3_ml]]: sibling folder for the H3 design. It has no direct link to the pyod classes.

> [!info] Lineage correction
> `pyod-testing` is not an earlier scratchpad. Its first commit is later than the first commit of `anomaly-detection`. It reuses the data generator of the main project.

## Purpose

| Project | Goal |
|-|-|
| All | Find unusual days in irregular count series. Use unsupervised methods, because no labels exist. Combine many weak detectors, because no single detector is reliable. |
| `pyod-testing` | Measure how interpolation changes pyod results. Package the best flow as classes. |

## Status

| Part | Status |
|-|-|
| Notebooks in `anomaly-detection/code/notebooks` and `pyod-testing` | Run end to end on synthetic data. |

## Architecture

The notebook layer is the same as in [[anomaly-detection]].

```mermaid
flowchart LR
    G[Synthetic generator] ==> S[Sparse series: one row per observed day]
    S ==> I[Daily series: reindex and interpolate]
    I ==> D[Detectors]
    S ==> D
    D ==> F[Filter flags back to real observation dates]
    F ==> V[Vote across detectors]
    V ==> H[High-confidence anomalies]
```

Main difference to the main project: `pyod-testing` collapses all sources into one mean series. `anomaly-detection` keeps each source as a column.

## Key modules

| Path | Content |
|-|-|
| `irregular_sample_time_series.py` | Generator `create_time_series`. Same logic as the ensemble generator, with an outer merge. |
| `pandas_interpolation.ipynb` | Linear, quadratic, cubic, barycentric interpolation on one series (rate 0.45, seed 42, floor 2). |
| `pyod_anomalies_exploration.ipynb` | Four pyod detectors on three interpolation variants. |
| `pyod_anomalies.ipynb` | Quadratic only, contamination 0.03, consensus 3. |
| `pyod_class.ipynb` | Functions plus `AnomalyDetector` and its own `TimeSeriesGenerator`. |
| `pyod_class_based.ipynb` | Final form: `TimeSeriesGenerator`, `TimeSeriesPreprocessor`, `AnomalyDetector`. |

## Implementation details

### Exploration notebook

Source: `pyod-testing/pyod_anomalies_exploration.ipynb`, cells 2, 3, 9 and 16.

```python
data = ists.create_time_series(
    start_date="2024-06-01",
    magnitude=15,    
    noise_scale=0.4, 
    floor=floor,        
    log_rates=[0.45, 0.225, 0.1125],
    seasonal_cycles={1: 0.15, 7: 0.225, 365.25: 0.2},
    seed=seed,
    y_label="source",
    plot=True,
)
value_cols = [c for c in data.columns if c != "time"]
data["mean"] = data[value_cols].mean(axis=1)
data = data[["time", "mean"]]
...
data_quadratic = data.set_index("time").reindex(full_index).interpolate(method="quadratic").interpolate(method="linear", limit_direction="both").clip(lower=floor).rename_axis("time").reset_index()
...
detectors = {
    "IForest": IForest(random_state=seed),
    "GMM": GMM(random_state=seed),
    "QMCD": QMCD(),
    "ECOD": ECOD(),
}
```

Flow: three sources, then one mean column, then three interpolations (linear, quadratic, cubic), then four detectors with `fit_predict`. A date with at least 2 flags is high confidence. Linear uses `limit_direction="both"`. Quadratic and cubic add a linear pass for the edges. All three clip at the floor.

### Interpolation study

Interpolation study, source: `pyod-testing/pandas_interpolation.ipynb`, cell 6.

```python
data_quadratic = data.set_index("time").reindex(pd.date_range(data["time"].min(), data["time"].max(), freq="D")).interpolate(method="quadratic").rename_axis("time")
data_quadratic = data_quadratic.clip(lower=2).reset_index()
```

Linear is not clipped. Quadratic, cubic and barycentric are clipped at 2, because higher-order methods can overshoot below the floor.

### Quadratic only

`pyod_anomalies.ipynb` narrows the study to quadratic. Source: cells 12, 13 and 15.

```python
detectors = {
    "IForest": IForest(contamination=0.03),
    "GMM": GMM(contamination=0.03),
    "QMCD": QMCD(contamination=0.03),
    "ECOD": ECOD(contamination=0.03),
}
...
    model.fit(X)
    model.threshold_ = IQR().eval(model.decision_scores_)
    indices = np.where(model.labels_ == 1)[0]
...
high_confidence_quadratic = [date for date, count in Counter(all_flagged).items() if count >= 3]
```

> [!info] Derived
> Derived note: the code reads `labels_` after the fit. The labels come from the fit step, not from the new `threshold_`. This follows from how pyod sets `labels_`. It was not tested.

### Class-based form

```mermaid
classDiagram
    class TimeSeriesGenerator {
        +generate()
    }
    class TimeSeriesPreprocessor {
        +raw
        +interpolated
    }
    class AnomalyDetector {
        +fit(interpolated, raw)
        +consensus()
        +plot()
        +plot_consensus()
    }
    TimeSeriesGenerator ..> TimeSeriesPreprocessor : data
    TimeSeriesPreprocessor ..> AnomalyDetector : interpolated and raw
```

Source: `pyod-testing/pyod_class_based.ipynb`, cells 1, 3 and 5.

```python
class TimeSeriesGenerator:
    def __init__(self, domain, range, frequency, volatility = 1.0, seasonality = {}, seed = None):
...
        scale = (y_max - y_min) / 2
        y = (self._ground_truth[indices] + self.rng.standard_normal(n) * self.volatility) * scale + y_min
...
class AnomalyDetector:
    def __init__(self, contamination=0.03, consensus_threshold=3):
...
    def consensus(self):
        all_flagged = [t for result in self.anomalies.values() for t in result["times"]]
        high_confidence = [t for t, count in Counter(all_flagged).items() if count >= self.consensus_threshold]
...
preprocessor = TimeSeriesPreprocessor(data, x_col="x", floor=2)
detector = AnomalyDetector(contamination=0.03, consensus_threshold=3)
detector.fit(preprocessor.interpolated, preprocessor.raw)
```

- `pyod_class.ipynb` signature: `AnomalyDetector(detector_classes=DEFAULT_DETECTORS, contamination=0.03, consensus_threshold=2)`. It uses `x_range` and `y_range` in its generator.
- The preprocessor averages sources, reindexes to daily, interpolates quadratic then linear, then clips at the floor.
- Main difference to `anomaly-detection`: `pyod-testing` collapses all sources into one mean series. `anomaly-detection` keeps each source as a column.

Seeds: the exploration notebooks use seed 42. `pyod_class.ipynb` uses seed 500.

## Design decisions

| Decision | Reason |
|-|-|
| Synthetic data first | Known ground truth (sines plus noise) and controlled sparsity. No real data in these folders. |
| Keep irregular sampling | Sparse series is the truth. Interpolation is a helper. Flags on interpolated days are dropped. adtk notes say raw data works better for IQR. |
| Many detectors and a vote | No single detector worked on every run. Vote with at least 2 or 3 detectors. Run a second detector on the vote counts. |
| Per-source detection (main) or one mean series (`pyod-testing`) | Per-source keeps the source that caused the flag. The mean reduces noise and gives one feature. |
| Contamination 0.03 in later pyod notebooks | Forces about 3 percent of points to be flagged. It is a tuning choice, not a measured rate. |

## Setup and run

No folder has a requirements file, lock file or package definition. Versions are not recorded. The list comes from import statements.

| Scope | Packages |
|-|-|
| Notebooks | `numpy`, `pandas`, `matplotlib`, `seaborn`, `jupyter` |
| pyod notebooks and `pyod-testing` | `pyod` |

Create a virtual environment in each folder. Start Jupyter in the notebook's own folder, because the notebooks import the generator by file name.

Notebooks to run:

```
pyod-testing/pandas_interpolation.ipynb
pyod-testing/pyod_anomalies_exploration.ipynb
pyod-testing/pyod_anomalies.ipynb
pyod-testing/pyod_class.ipynb
pyod-testing/pyod_class_based.ipynb
```

> [!success] Lessons learned
> - Unsupervised detectors depend on data quality more than on model choice.
> - Interpolation changes results. Filter out flags on interpolated days. Use a fixed seed to compare interpolation methods and detectors.
> - Voting reduces false positives. A second detector on the vote counts checks for unusual agreement.
> - A univariate pyod model does not know seasonality. Remove the seasonal part first, or add time features.
> - Keep one copy of shared code. The generator exists in four places: two copies in `anomaly-detection/code/notebooks`, one text copy in `anomaly-detection/files` and a variant in `pyod-testing`.

## Concepts

- [[PyOD]]
- [[Time Series Anomaly Detection]]
- [[Detector Ensemble Voting]]
