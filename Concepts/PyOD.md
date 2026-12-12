---
type: concept
aliases: []
tags:
  - concept
  - anomaly-detection
---
# PyOD

> [!note] General background
> The definition below is general background. It is not taken from the project source.

PyOD is a Python library for outlier detection. It offers many detector classes with one interface. A detector has `fit`, `labels_` and `decision_scores_`. A `contamination` parameter sets the expected share of outliers.

## Used in

- [[anomaly-detection]]: `pyod_outlier_detection.ipynb` runs `IForest`, `KNN` (`method='largest'`, `n_neighbors=5`), `LOF` (`n_neighbors=10`) and `ECOD` per column through `pyod_detect`. `pyod_example.ipynb` standardizes the input and uses `contamination=0.05` as the function default. Its models are `IForest` (0.03), `KNN` (`n_neighbors=5`), `LOF` (`n_neighbors=9`) and `ECOD` (0.03). A MAD baseline with threshold 3.5 joins them.
- [[pyod-testing]]: the detectors are `IForest`, `GMM`, `QMCD` and `ECOD`. The later notebooks use contamination 0.03. `pyod_anomalies.ipynb` sets `model.threshold_ = IQR().eval(model.decision_scores_)`. The class `AnomalyDetector` wraps the detectors.
