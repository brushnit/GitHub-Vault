---
type: concept
aliases: []
tags:
  - concept
  - anomaly-detection
---
# Time Series Anomaly Detection

> [!note] General background
> The definition below is general background. It is not taken from the project source.

Time series anomaly detection finds points or periods that differ from the normal pattern of a series. Normal patterns often include trend and seasonality. Unevenly spaced series need extra care, because many methods expect a regular grid. Without labels, unsupervised methods score each point against a model of normal behavior.

## Used in

- [[anomaly-detection]]: the data is unevenly spaced, seasonal count data, such as daily detections with gaps. The sparse series is reindexed to a daily series with `interpolate(method="time")`, `ffill` and `bfill`. Detectors run on the sparse series, the daily series or both. Flags on interpolated days are dropped with `filter_to_sparse`. The pipeline sketch scores each airport each day against a baseline split by day of week and cloud cover.
- [[pyod-testing]]: measures how linear, quadratic, cubic and barycentric interpolation change pyod results. Contamination is 0.03 in the later notebooks.
