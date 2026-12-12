---
type: concept
aliases: []
tags:
  - concept
  - anomaly-detection
---
# Detector Ensemble Voting

> [!note] General background
> The definition below is general background. It is not taken from the project source.

Detector ensemble voting combines the flags of many weak detectors. A point is an anomaly if enough detectors flag it. A weighted variant combines detector scores into one confidence value. Voting reduces false positives, because one detector rarely decides alone.

## Used in

- [[anomaly-detection]]: `ensemble_anomalies` marks a point when the vote count is at least `min_votes`. The adtk notebook uses `min_votes=2`. `pyod_example.ipynb` uses `min_votes=3` of 5 detectors. A second detector runs on the vote counts. The consensus rule in `adtk_exploration.ipynb` is `(f >= 3) or (f >= 2 and e >= 2) or (f >= 1 and e >= 4)`. The pipeline sketch uses weights zscore 1.5, seasonal 1.2, composition 1.0 and divergence 0.6. Its hard flag threshold is 0.7.
- [[pyod-testing]]: a date with at least 2 flags is high confidence in the exploration notebook. `pyod_anomalies.ipynb` uses four detectors and a consensus of 3. `pyod_class_based.ipynb` uses `consensus_threshold=3`. `pyod_class.ipynb` has the default `consensus_threshold=2`.
