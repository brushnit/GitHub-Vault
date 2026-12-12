---
type: project
group: Anomaly Detection
status: prototype
stack:
  - Python
  - pandas
  - adtk
  - pyod
  - scikit-learn
aliases:
  - Anomaly detection main project
tags:
  - project/anomaly-detection
  - tech/adtk
  - tech/pyod
  - tech/pandas
  - tech/h3
source: ANOMALY_DETECTION_README
---
# anomaly-detection

> [!abstract] Summary
> This is the main project of the group. It holds adtk and pyod notebooks, a daily per-airport pipeline sketch and H3 design documents. The notebooks run end to end on synthetic data. The pipeline sketch and the H3 documents are designs, not finished code.

## Lineage and related

- [[Anomaly Detection Hub]]: the group hub and the lineage diagram.
- [[pyod-testing]]: offshoot. Its first commit is one week later. It reuses the data generator of this project.
- [[h3_ml]]: builds a synthetic tensor for the H3 design documents of this project.

Git history of this project: 2026-02-27 to 2026-03-05, 13 commits.

## Purpose

The question: how do you find anomalies in unevenly spaced, seasonal count data, such as daily detections with gaps?

| Project | Goal |
|-|-|
| All | Find unusual days in irregular count series. Use unsupervised methods, because no labels exist. Combine many weak detectors, because no single detector is reliable. |
| `anomaly-detection` notebooks | Compare adtk and pyod detectors. Find a voting rule. |
| Pipeline sketch | Score each airport each day with context (day of week, cloud cover, aircraft type mix, sensor agreement). Suppress alerts that have a known cause. |
| H3 documents and `h3_ml` | Plan a system that scores a whole spatial pattern (a mosaic of H3 cells). |

## Status

| Part | Status |
|-|-|
| Notebooks in `anomaly-detection/code/notebooks` and `pyod-testing` | Run end to end on synthetic data. |
| `anomaly-detection/code/pipeline-example` | Design sketch. No data loader. The `__main__` block contains only `pass`. |
| H3 documents | Design text with pseudo-code. No H3 model code exists. |

## Architecture

### Notebook layer (anomaly-detection and pyod-testing)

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

### Daily pipeline sketch (anomaly-detection/code/pipeline-example)

```mermaid
flowchart TD
    O[Today observations per airport] ==> P["process_airport, parallel pool"]
    H["History, last 90 rows per airport"] ==> P
    B[Baseline pickle per airport] ==> P
    P ==> SC["score_airport_day: four signals and weighted ensemble"]
    SC ==> U["Baseline update, O of 1"]
    SC ==> R[AirportAnomaly records]
    R ==> SU["apply_suppression: neighbors, holidays, regime event"]
    SU ==> W[Parquet store]
    SU ==> HF[Hard flags that are not suppressed]
    CL[Monthly clustering] ==> P
```

```mermaid
sequenceDiagram
    participant R as run_daily_pipeline
    participant W as Pool workers
    participant S as apply_suppression
    participant P as Parquet store
    R->>R: holiday lookup and neighbor index (once)
    R->>W: "(airport_row, obs, last 90 history rows, holidays)"
    W->>W: "load baseline, score, update baseline, save pickle"
    W-->>R: "AirportAnomaly or None"
    R->>S: "records as dicts"
    S-->>R: "records with suppression fields"
    R->>P: "append all records"
    R->>R: "print scored count and hard flags not suppressed"
```

### H3 mosaic design (documents and h3_ml)

```mermaid
flowchart TD
    A[Sensor A event] ==> M[Mosaic construction service]
    M ==> Q[Query B and C for lookback period]
    Q ==> AG[H3 aggregation]
    AG ==> T[Fixed tensor: cells x features]
    T ==> FE[Spatial features or embedding]
    FE ==> AS[Anomaly score 0.0 to 1.0]
    AS ==> ST[Alert and datastore]
```

## Data flow

### Notebook data

```mermaid
flowchart LR
    A["create_time_series_ensemble: Int64 columns source_1..n, NA gaps"] ==> B["ts_sparse: index time"]
    B ==> C["ts_daily: reindex, interpolate, ffill, bfill"]
    C ==> D["detectors: sparse, daily or both"]
    B ==> D
    D ==> E["filter_to_sparse: drop flags on interpolated days"]
    E ==> F["ensemble_anomalies: vote count >= min_votes"]
```

Source: `anomaly-detection/code/notebooks/pyod/pyod_example.ipynb`, cells 3 and 5.

```python
def filter_to_sparse(anomalies: pd.DataFrame | pd.Series, sparse_index: pd.DatetimeIndex) -> pd.DataFrame:
    """Normalize to DataFrame and filter to original sparse observation timestamps."""
    if isinstance(anomalies, pd.Series):
        anomalies = anomalies.to_frame()
    mask = anomalies.index.isin(sparse_index) & anomalies.astype(bool).any(axis=1)
    return anomalies[mask]

daily_index = pd.date_range(ts_sparse.index.min(), ts_sparse.index.max(), freq="D")

ts_daily = (
    ts_sparse
    .reindex(daily_index)
    .interpolate(method="time")
    .ffill()
    .bfill()
)
```

### Pipeline sketch inputs and output

Source: `anomaly-detection/code/pipeline-example/pipeline.py`, `process_airport` (how `today_obs` is read).

```python
count        = today_obs["count"]
cloud_cover  = today_obs["cloud_cover"]
dow          = pd.Timestamp(today_obs["date"]).dayofweek
stream_counts = np.array(today_obs["stream_counts"])
stream_confs  = np.array(today_obs["stream_confidences"])
today_types   = today_obs.get("aircraft_types", {})
mean_conf     = float(np.nanmean(stream_confs))
low_conf_data = bool(np.sum(~np.isnan(stream_counts)) < 2)
```

| Input | Shape |
|-|-|
| `airports` | DataFrame: `airport_id`, `lat`, `lon`, `country_code`, optional `cluster_id`. |
| `today_observations` | `{airport_id: obs}`. `obs` keys: `date`, `count`, `cloud_cover` (0 to 100), `stream_counts`, `stream_confidences`, `aircraft_types` (`{type: count}`). |
| `history` | DataFrame with `airport_id` and `aircraft_types`. The worker keeps the last 90 rows per airport. Weekly retrain also needs `count`, `dow`, `cloud_cover`. |
| Output | One `AirportAnomaly` per airport and day, appended to `data/anomalies.parquet`. |

Source: `anomaly-detection/code/pipeline-example/anomaly_scoring.py`.

```python
AIRCRAFT_TYPES = ["commercial", "cargo", "GA", "military", "other"]
```

### H3 data contracts

> [!warning] Not verified
> From the H3 documents. These were not re-read for this revision.

| Item | Content |
|-|-|
| Mosaic JSON | A timestamp and a `cells` dict. Each cell holds `a`, `b` and `c` values. |
| Model input | Tensor (time, H3 cell, feature). A persisted index maps each H3 cell ID to a column. |
| Encoding rule (`H3_notes.docx`) | 0 means unobserved. NaN means unknown. |
| Model output | Timestamp, score 0.0 to 1.0, model version, H3 resolution, lookback period. |

## Key modules

| Path | Content |
|-|-|
| `README.md` | Links to pyod, adtk, gluonts, tods, ruptures, tslearn, stumpy. Design hint: time-aware features, Isolation Forest plus LOF, ensemble, spline residuals for contextual anomalies. |
| `code/notebooks/time_series_generator.ipynb` | First generator. polars. One series. |
| `code/notebooks/adtk/time_series_generator.py` | Pandas generator: `create_time_series`, `create_time_series_ensemble`. |
| `code/notebooks/pyod/time_series_generator.py` | Identical copy (verified with a file diff). |
| `code/notebooks/adtk/adtk_exploration.ipynb` | One series. Ten detector runs. Agreement analysis. |
| `code/notebooks/adtk/adtk_outlier_detection.ipynb` | Ensemble of four adtk detectors with voting. |
| `code/notebooks/pyod/pyod_outlier_detection.ipynb` | Port of the adtk ensemble with pyod models. |
| `code/notebooks/pyod/pyod_example.ipynb` | Cleaner pyod ensemble: standardize, smooth, MAD baseline. |
| `code/pipeline-example/` | `pipeline.py`, `preprocessing.py`, `baseline_models.py`, `anomaly_scoring.py`, `suppression.py`, `clustering.py`, `output_records.py`. |
| `files/` | HTML and PDF exports of the adtk notebooks. Text copy of the polars generator. No extra logic. |
| `H3_notes.docx` | Short plan (steps, output fields, service diagram). |
| `H3_architecture.docx`, `.odt` | Per-cell features, temporal state, triggers, caching. |
| `H3_aggregate_model.docx` | Whole-mosaic design: tensor, missing data, PCA plus Isolation Forest, autoencoder. |
| `H3_code_reference.docx`, `.odt` | Pseudo-code, coverage states, feature schema, Kafka and OpenShift primer. |

> [!warning] Not verified
> Assumption: the `.odt` files were not read. They match the `.docx` files with the same names.

## Implementation details

### Synthetic data generator

```mermaid
flowchart TD
    A["duration_days from start_date to end_date, ValueError if not positive"] ==> B["gt_signal: sum of amplitude * sin(2 pi t / period)"]
    B ==> C["per series: n_samples = min(Poisson(log_rate * duration_days), duration_days)"]
    C ==> D["choose n_samples distinct days"]
    D ==> E["y = (seasonal + N(0,1) * noise_scale) * magnitude + floor"]
    E ==> F["drop y below floor, average same day, round to int"]
    F ==> G["concat, pivot, cast to Int64"]
```

Source: `anomaly-detection/code/notebooks/adtk/time_series_generator.py`, `create_time_series_ensemble`.

```python
    # Shared ground-truth signal on integer day grid
    gt_t = np.arange(duration_days, dtype=float)
    gt_signal = _seasonal_component(gt_t, seasonal_cycles)

    dfs = []
    for i, log_rate in enumerate(log_rates):
        col = f"{y_label}_{i + 1}"

        n_samples = min(rng.poisson(log_rate * duration_days), duration_days)
        time_numeric = np.sort(rng.choice(gt_t, size=n_samples, replace=False))
        time = (start + pd.to_timedelta(time_numeric, unit="D")).normalize()

        seasonal = gt_signal[time_numeric.astype(int)]
        noise = rng.standard_normal(n_samples) * noise_scale

        # Keep as float; single round+cast happens after groupby aggregation
        y_float = (seasonal + noise) * magnitude + floor

        mask = y_float >= floor
        time, y_float = time[mask], y_float[mask]
```

Source: same file, signature.

```python
def create_time_series_ensemble(
    start_date,
    end_date=None,
    magnitude=10.0,
    noise_scale=1.0,
    floor=0.0,
    log_rates=[1.0],
    seasonal_cycles={},
    seed=None,
    y_label="source",
    plot=False,
):
```

Source: `anomaly-detection/code/notebooks/pyod/pyod_example.ipynb`, cell 4. This call is typical for the example notebooks.

```python
ts_raw = create_time_series_ensemble(
    start_date="2024-06-01",
    magnitude=15,    
    noise_scale=0.4, 
    floor=2,        # minimum 2 always present
    log_rates=[0.5, 0.3, 0.2],
    seasonal_cycles={1: 0.3, 7: 0.45, 365.25: 0.4},
    seed=int(time.time_ns()),
    y_label="source",
    plot=True,
)
```

- All series share one ground truth. They differ in sampling rate and noise. This models several sensors with different revisit rates.
- `seed=int(time_ns())` gives a new series on every run. `pyod-testing` uses seed 42 in the exploration notebooks and 500 in `pyod_class.ipynb`.
- The generator ends at today unless you pass `end_date`.
- The polars generator is the first version. It makes one series and clips values at zero.

### adtk notebooks

`adtk_exploration.ipynb`, cell 3: one series (start 2024-01-01, magnitude 5, floor 5, rate 0.25, cycles 7 days at 0.01 and 365.25 days at 0.001).

| Detector | Parameters | Input |
|-|-|-|
| `SeasonalAD` | `freq=7` | daily |
| `AutoregressionAD` | `n_steps=2, step_size=3` | daily |
| `QuantileAD` | `high=0.99, low=0.01` | daily and raw |
| `InterQuartileRangeAD` | `c=1.5` | daily and raw |
| `GeneralizedESDTestAD` | `alpha=0.3` | daily and raw |
| `PersistAD` | `c=3.0, side='positive'` | daily and raw |

Source: `anomaly-detection/code/notebooks/adtk/adtk_exploration.ipynb`, cells 61 and 66 (consensus rule).

```python
exclude = {"PersistAD (interp)", "IQR (interp)", "QuantileAD (interp)", "AutoregressionAD"}
filtered_series = {name: series for name, series in anomaly_series.items() if name not in exclude}
...
def is_high_confidence(row):
    f, e = row["filtered_count"], row["excluded_count"]
    return (f >= 3) or (f >= 2 and e >= 2) or (f >= 1 and e >= 4)
```

Source: same notebook, cell 70.

```python
s_transformed = (
    ClassicSeasonalDecomposition(freq=7)
    .fit_transform(s)
    .loc[real_index]
    .rename("Seasonal decomposition residual and trend")
)
```

Author notes (cell 0 of `adtk_exploration.ipynb`):

| Note | Meaning |
|-|-|
| adtk main branch is outdated | The notebook names a maintained fork. |
| Two seasons break `SeasonalAD` | One seasonal period per series works. |
| Do not use interpolated data for IQR | Undecided for Quantile and ESD. |
| AutoregressionAD and PersistAD | The author rates both as poor. |
| Next step | Chain `ClassicalSeasonalDecomposition` with `QuantileAD` in an `adtk.pipe`. |

Source: `anomaly-detection/code/notebooks/adtk/adtk_outlier_detection.ipynb`, cells 7, 10 and 13.

```python
seasonal_anomalies = filter_to_sparse(SeasonalAD(7).fit_detect(ts_daily), ts_sparse.index)
quantile_anomalies = QuantileAD(high=0.99, low=0.01).fit_detect(ts_sparse)
iqr_anomalies      = InterQuartileRangeAD(c=1.5).fit_detect(ts_sparse)
esd_anomalies      = filter_to_sparse(GeneralizedESDTestAD(alpha=0.3).fit_detect(ts_daily), ts_sparse.index)
...
def ensemble_anomalies(
    anomaly_sets: list[pd.DataFrame],
    min_votes: int = 2,
) -> pd.DataFrame:
    ...
    combined = sum(
        df.reindex(index=all_indices, columns=all_columns)
          .fillna(False)
          .astype(int)
        for df in anomaly_sets
    )
    return combined >= min_votes
...
vote_iqr_anomalies = InterQuartileRangeAD(c=1.5).fit_detect(validate_series(vote_scores))
```

`vote_score_series` keeps the raw vote count. The second IQR pass on the vote counts marks unusual vote density.

### pyod notebooks

`pyod_outlier_detection.ipynb` is a direct port. The variable names still describe adtk detectors.

Source: `anomaly-detection/code/notebooks/pyod/pyod_outlier_detection.ipynb`, cell 7.

```python
def pyod_detect(model_cls, data, cols, **kwargs):
    """Run a pyod detector per column, return DataFrame of bools."""
    out = pd.DataFrame(index=data.index, columns=cols)
    for col in cols:
        model = model_cls(**kwargs)
        X = data[[col]].values
        model.fit(X)
        preds = model.labels_
        out[col] = preds.astype(bool)
    return out

# Use different pyod models to mimic adtk detectors
seasonal_anomalies = filter_to_sparse(pyod_detect(IForest, ts_daily, source_cols), ts_sparse.index)
quantile_anomalies = filter_to_sparse(pyod_detect(KNN, ts_daily, source_cols, method='largest', n_neighbors=5), ts_sparse.index)
iqr_anomalies      = filter_to_sparse(pyod_detect(LOF, ts_daily, source_cols, n_neighbors=10), ts_sparse.index)
esd_anomalies      = filter_to_sparse(pyod_detect(ECOD, ts_daily, source_cols), ts_sparse.index)
```

The vote uses `min_votes=2`. Then `pyod_detect(LOF, vote_scores, source_cols, n_neighbors=5)` runs on the vote counts.

`pyod_example.ipynb` is the better version. Source: `anomaly-detection/code/notebooks/pyod/pyod_example.ipynb`, cell 7.

```python
def pyod_detect(model_cls, data, cols, contamination=0.05, **kwargs):
    out = pd.DataFrame(index=data.index, columns=cols)
    for col in cols:
        X = data[[col]].dropna().values
        idx = data[[col]].dropna().index
        X_std = standardizer(X)
        model = model_cls(contamination=contamination, **kwargs)
        model.fit(X_std)
        preds = pd.Series(model.labels_.astype(bool), index=idx)
        out.loc[idx, col] = preds
    return out

def smooth_df(df, window=3):
    return df.rolling(window=window, min_periods=1, center=True).mean()
...
mad_anomalies = filter_to_sparse(mad_outliers(ts_sparse_smoothed, source_cols), ts_sparse.index)
...
vote_threshold_anomalies = ensemble_anomalies(
    [iforest_anomalies, knn_anomalies, lof_anomalies, ecod_anomalies, mad_anomalies],
    min_votes=3
)
```

Same cell, MAD baseline:

```python
def mad_outliers(df, cols, thresh=3.5):
    out = pd.DataFrame(False, index=df.index, columns=cols)
    for col in cols:
        x = df[col].dropna()
        med = x.median()
        mad = (np.abs(x - med)).median()
        score = np.abs(x - med) / (mad + 1e-8)
        out.loc[x.index, col] = score > thresh
    return out
```

| Model | Parameters | Input |
|-|-|-|
| `IForest` | contamination 0.03 | smoothed daily |
| `KNN` | `method='largest'`, `n_neighbors=5` | smoothed sparse |
| `LOF` | `n_neighbors=9` | smoothed sparse |
| `ECOD` | contamination 0.03 | smoothed daily |
| MAD | threshold 3.5 | smoothed sparse |

- Vote of at least 3 out of 5 marks an anomaly.
- The vote counts of the four pyod models (without MAD) go through `pyod_detect(LOF, vote_scores, source_cols, n_neighbors=5)`. This call uses the default contamination 0.05.
- The cell comments list four intents: use contamination, raise the vote threshold, keep a MAD baseline, smooth first.

> [!info] Derived
> Each pyod model sees one feature per run. It cannot see seasonality unless a transformation removes it.

### Daily pipeline sketch

#### Orchestration (`pipeline.py`)

Source: `anomaly-detection/code/pipeline-example/pipeline.py`, config.

```python
ANOMALY_STORE_PATH  = "data/anomalies.parquet"
BASELINE_STORE_PATH = "data/baselines/"      # one pickle per airport_id
HISTORY_PATH        = "data/history.parquet"
NEIGHBOR_RADIUS_KM  = 300.0
HARD_FLAG_THRESHOLD = 0.7
COMPOSITION_SHIFT_THRESHOLD = 0.3
MIN_HISTORY_DAYS    = 28
```

Source: same file, `run_daily_pipeline` (core).

```python
    ### PARALLEL SCORING, embarrassingly parallel
    with Pool(n_workers) as pool:
        results = pool.map(process_airport, args)

    records = [r._asdict() for r in results if r is not None]

    ### SUPPRESSION LAYER
    records = apply_suppression(
        records,
        neighbor_index=neighbor_index,
        holiday_dates=holiday_lookup,
        total_airports=len(airports),
    )

    anomalies = [AirportAnomaly(**r) for r in records]
    write_anomalies(anomalies, ANOMALY_STORE_PATH)

    hard_flags = [a for a in anomalies if a.is_hard_flag and not a.suppressed]
```

The default is `n_workers=8`. The holiday lookup uses the `holidays` package for the current year. A failed country code gives an empty set.

`process_airport` rules:

| Step | Rule |
|-|-|
| Skip | Return `None` if there is no observation or fewer than 28 history rows. The airport is not flagged. |
| Baseline | Load the pickle or create an empty baseline. |
| Low confidence | `low_conf_data` is true if fewer than two streams have a value. The baseline does not update. |
| Type mix | Baseline type mix is the mean of the per-day type dicts in the history. |
| Record | `is_hard_flag = ensemble_confidence >= 0.7`. `composition_shift = composition_anomaly_score > 0.3`. `stream_disagreement` copies the stream score. Suppression fields start false or zero. |

#### Baseline (`baseline_models.py`)

```mermaid
flowchart TD
    A["expected(dow, cloud_cover)"] ==> B{"cell has n >= 7?"}
    B ==>|yes| C["cell mean, max(cell std, 1.0)"]
    B ==>|no| D["mean of all cell means, max(mean of all cell stds, 1.0)"]
    D ==> E["no cells: NaN"]
```

Source: `anomaly-detection/code/pipeline-example/baseline_models.py`.

```python
CLOUD_BINS = [0, 25, 50, 75, 100]  # cloud cover percentile buckets

def _cloud_bin(cloud_cover: float) -> int:
    return int(np.digitize(cloud_cover, CLOUD_BINS[1:-1]))
...
    def update(self, count: float, dow: int, cloud_cover: float) -> None:
        """Incremental O(1) update with a new observation."""
        key = self._key(dow, _cloud_bin(cloud_cover))
        cell = self.cells.get(key, {"mean": count, "std": 0.0, "n": 0})
        n = cell["n"] + 1
        delta = count - cell["mean"]
        cell["mean"] += delta / n
        cell["std"] = np.sqrt(((n - 1) * cell["std"] ** 2 + delta * (count - cell["mean"])) / n)
        cell["n"] = n
        self.cells[key] = cell

    def expected(self, dow: int, cloud_cover: float) -> tuple[float, float]:
        """Return (mean, std) for given conditions. Falls back to global stats."""
        key = self._key(dow, _cloud_bin(cloud_cover))
        cell = self.cells.get(key)
        if cell and cell["n"] >= 7:
            return cell["mean"], max(cell["std"], 1.0)
        # fallback: average across all cells
        all_means = [c["mean"] for c in self.cells.values()]
        all_stds  = [c["std"]  for c in self.cells.values()]
        return np.mean(all_means), max(np.mean(all_stds), 1.0)
```

- Cell key is `"{dow}_{cloud_bin}"`. Up to 7 x 4 = 28 cells per airport.
- `update` is Welford's method. The stored standard deviation is the population value (divide by `n`).
- `retrain_baseline_cells` clears the cells and replays a history window through `update`. Its docstring says weekly, 90 days.
- `retrain_seasonal` fits `SeasonalAD(period)` on a trailing window. The pipeline does not call it.
- Design: the cell split removes weekday and cloud cover from the count. The update needs no history. One pickle per airport keeps workers independent.

#### Scoring (`anomaly_scoring.py`)

Source: `anomaly-detection/code/pipeline-example/anomaly_scoring.py`.

```python
DETECTOR_WEIGHTS = {
    "zscore":      1.5,
    "seasonal":    1.2,
    "composition": 1.0,
    "divergence":  0.6,
}
...
    cv = stream_counts[valid].std() / (stream_counts[valid].mean() + 1e-6)
    cloud_penalty = max(0.0, 1.0 - cloud_cover / cloud_threshold)
    return float(cv * cloud_penalty)
...
def ensemble_score(signal_scores: dict[str, float]) -> float:
    """Weighted sum of detector signals, normalized to [0, 1]."""
    total_weight = sum(DETECTOR_WEIGHTS[k] for k in signal_scores)
    raw = sum(
        DETECTOR_WEIGHTS[k] * min(abs(v), 3.0) / 3.0   # clip z-scores at 3σ
        for k, v in signal_scores.items()
        if k in DETECTOR_WEIGHTS
    )
    return float(raw / total_weight) if total_weight > 0 else 0.0
```

Source: same file, `score_airport_day` (core).

```python
    signals = {
        "zscore":      z,
        "seasonal":    3.0 if seasonal_anomaly else 0.0,
        "composition": score_composition_anomaly(today_types, baseline_types),
        "divergence":  score_stream_divergence(stream_counts, stream_confidences, cloud_cover),
    }

    confidence = ensemble_score(signals)
    ...
        "detectors_fired":          [k for k, v in signals.items() if abs(v) > 1.0],
        "is_hard_flag":             confidence >= 0.7,
```

| Signal | Computation |
|-|-|
| `zscore` | Baseline z-score `(count - mean) / std`. |
| `seasonal` | 3.0 if `seasonal_anomaly` is true, else 0.0. |
| `composition` | `scipy.spatial.distance.jensenshannon` between today's type mix and the baseline mix. Empty mixes become uniform. |
| `divergence` | Coefficient of variation across valid streams times the cloud penalty. The penalty reaches 0 at 60 percent cloud. |

Divergence rule: disagreement between streams on a clear day points to a sensor problem. On a cloudy day it is expected.

> [!info] Derived
> Derived notes (arithmetic only, the code was not run):
>
> | Fact | Value |
> |-|-|
> | `pipeline.py` does not pass `seasonal_anomaly` | The seasonal signal is always 0.0. It still counts in the weight sum 4.3. |
> | `jensenshannon` maximum with the natural log | Square root of ln 2, about 0.83. The docstring says 0 to 1. |
> | Composition term maximum | 1.0 x 0.83 / 3 = about 0.28 |
> | Divergence term maximum | 0.6 x min(cv, 3) / 3. For 3 streams, cv is at most 1.41, so about 0.28. |
> | Best confidence with seasonal off | (1.5 + 0.28 + 0.28) / 4.3 = about 0.48 |
> | Same, with unlimited streams | (1.5 + 0.28 + 0.6) / 4.3 = about 0.55 |
>
> The 0.7 hard flag cannot fire in the current wiring. With seasonal on, the maximum is above 0.7.

#### Suppression (`suppression.py`)

```mermaid
flowchart TD
    R["records with is_hard_flag"] ==> F["flagged_today"]
    F ==> N["neighbor_correlation >= 0.4: likely_weather_event"]
    F ==> G["flagged share above 0.15: regime_event"]
    H["date in country holiday set: is_public_holiday"] ==> S
    N ==> S{"any true?"}
    G ==> S
    S ==>|yes| X["suppressed = True"]
```

Source: `anomaly-detection/code/pipeline-example/suppression.py`.

```python
def build_neighbor_index(
    airports: pd.DataFrame,   # columns: airport_id, lat, lon
    radius_km: float = 300.0,
) -> dict[str, list[str]]:
...
def neighbor_correlation(
    airport_id: str,
    neighbor_index: dict[str, list[str]],
    flagged_today: set[str],
) -> float:
    """Fraction of geographic neighbors also flagged today."""
    nbrs = neighbor_index.get(airport_id, [])
    if not nbrs:
        return 0.0
    return sum(n in flagged_today for n in nbrs) / len(nbrs)
...
    flagged_today = {r["airport_id"] for r in records if r.get("is_hard_flag")}
    global_regime = is_regime_event(flagged_today, total_airports, global_threshold)

    for r in records:
        ...
        r["likely_weather_event"] = r["neighbor_correlation"] >= neighbor_threshold
        country = r.get("country_code", "")
        r["is_public_holiday"] = date in holiday_dates.get(country, set())
        r["regime_event"] = global_regime

        r["suppressed"] = (
            r["regime_event"]
            or r["likely_weather_event"]
            or r["is_public_holiday"]
        )
```

- Suppression adds context. It never deletes a record.
- The neighbor index uses haversine distance (Earth radius 6371 km). Its cost is quadratic in the airport count. The pipeline builds it once per run.

> [!bug] Known defect
> The final alert list is `is_hard_flag and not suppressed` (in `pipeline.py`). The field `is_hard_flag` is set before suppression and suppression does not change it. The comment in `output_records.py` says "and not suppressed", which does not match the code.

- Design: a real anomaly at one airport usually stands alone. A cluster points to weather. A holiday points to a known traffic change. Many airports point to a data or system problem.

#### Preprocessing (`preprocessing.py`)

Source: `anomaly-detection/code/pipeline-example/preprocessing.py`.

```python
def aggregate_streams(
    stream_counts: np.ndarray,
    stream_confidences: np.ndarray,
    min_valid: int = 0,
) -> tuple[float, float, bool]:
    """
    Confidence-weighted mean across streams.
    Returns (aggregated_count, mean_confidence, low_confidence_flag).
    """
...
def nan_audit(stream_counts: np.ndarray) -> str:
    """
    Classify NaN pattern for downstream handling.
    Returns: 'ok' | 'low_confidence' | 'no_data'
    """
...
def type_composition_vector(
    type_counts: dict[str, float],
    aircraft_types: list[str] = ("commercial", "cargo", "GA", "military", "other"),
) -> dict[str, float]:
    """Normalize raw type counts to a probability distribution."""
```

- `stream_divergence` returns the coefficient of variation across valid streams, or 0.0 for fewer than two streams.
- `preprocess_time_series` is a stub. It calls the synthetic ensemble generator and returns `(source_cols, ts_sparse, ts_daily)`. Comments list the real ingest steps.

> [!bug] Known defect
> The file imports `utils.time_series_generator`. No `utils` folder exists in `pipeline-example`.

- Author comments mark undecided choices: "dont know how i feel about this" (`stream_divergence`), "maybe return confidence weight?" (`nan_audit`), "need to define/standardize this" (`type_composition_vector`).

#### Clustering (`clustering.py`)

Source: `anomaly-detection/code/pipeline-example/clustering.py`.

```python
    features = {
        "airport_id":       airport_id,
        "log_mean_count":   np.log1p(ts.mean()),
        "cv":               ts.std() / (ts.mean() + 1e-6),
        "weekly_amplitude": ts.resample("W").mean().std(),   # placeholder
        "annual_amplitude": ts.resample("ME").mean().std(),  # placeholder
        "peak_dow":         weekday.idxmax(),
        "weekend_ratio":    weekday.iloc[[5, 6]].mean() / (weekday.iloc[:5].mean() + 1e-6),
        "zero_rate":        (ts == 0).mean(),
        "p99_p50_ratio":    ts.quantile(0.99) / (ts.median() + 1e-6),
    }
...
    feature_cols = [c for c in df.columns if c != "peak_dow"]
    X = StandardScaler().fit_transform(df[feature_cols])

    ### CLUSTER, swap KMeans for HDBSCAN for better density handling
    labels = KMeans(n_clusters=n_clusters, random_state=42, n_init="auto").fit_predict(X)
    # labels = HDBSCAN(min_cluster_size=10).fit_predict(X)
```

- Defaults: `n_clusters=8`, `min_history_days=30` (accepted and not used). Cadence: monthly.
- `assign_cluster` puts a new airport on the nearest centroid (cold start).
- The pipeline copies `cluster_id` into the record. No code uses the cluster to share baselines yet.

#### Output (`output_records.py`)

Source: `anomaly-detection/code/pipeline-example/output_records.py`. `AirportAnomaly` is a `NamedTuple` with 27 fields. The excerpt elides some fields.

```python
class AirportAnomaly(NamedTuple):
    # Identity
    airport_id:               str
    date:                     pd.Timestamp
    lat:                      float
    lon:                      float
    country_code:             str
    cluster_id:               int

    # Observed state
    observed_count:           float
    expected_count:           float
    ...
    low_confidence_data:      bool

    # Anomaly signals
    deviation_sigma:          float
    count_anomaly_score:      float
    ...
    detectors_fired:          list[str]

    # Aircraft composition
    dominant_type_today:      str
    dominant_type_baseline:   str
    composition_shift:        bool       # JS divergence > threshold

    # Suppression context
    is_public_holiday:        bool
    ...
    suppressed:               bool

    # Final verdict
    is_hard_flag:             bool       # confidence >= 0.7 and not suppressed
```

`write_anomalies` reads the whole store, appends the new rows and rewrites the file. A comment names date partitioning as the intended layout. `load_anomalies(path, since)` filters by date.

### H3 design documents

> [!warning] Not verified
> From the documents. They were not re-read for this revision.

```mermaid
flowchart LR
    A["A event: live listener"] ==> Q["query B, C, D by cell, grid_disk k-ring, time window"]
    Q ==> C[("cache: cell, time bucket, source")]
    C ==> F["feature block per source"]
    F ==> M["Isolation Forest on standardized features"]
    M ==> O["score, feature snapshot, model version"]
    SC[Scheduled scan] ==> Q
```

| Per-event design (`H3_architecture.docx`, `H3_code_reference.docx`) | Detail |
|-|-|
| Windows | B 30 days. C 7 or 14 days. D 90 days. |
| Feature block per source | count, mean, standard deviation, last value, time since last observation, neighbor mean, deviation from neighbors. Category sources give fractions. |
| Coverage states | Outside coverage, covered with no observation, observation available, query failure. |
| Scheduled scan | Catches absence anomalies, because an event-only design cannot see a missing observation. |
| Primer | Kafka topics, consumer groups, OpenShift. General guidance, not project code. |

| Whole-mosaic design (`H3_aggregate_model.docx`, `H3_notes.docx`) | Detail |
|-|-|
| Fixed once | Area of interest, H3 resolution, global cell list, B and C lookback. Persist the cell index and the neighbor graph. |
| Tensor | Each mosaic is an array (cells, 3) filled with NaN. Stack to (time, cells, 3). |
| Missing data | Option 1: NaN means zero. Option 2: keep a second `observed` tensor. |
| Baseline 1 | Flatten, PCA (50 components in the example), Isolation Forest. |
| Baseline 2 | Spatial statistics per mosaic (totals, means, maxima, active cell count, spatial variance, neighbor discontinuity), Isolation Forest. |
| Baseline 3 | Autoencoder. Reconstruction error is the score. Per-cell error locates the anomaly. |
| Rules | Offline and online paths share preprocessing code. The model service is stateless. Model day-of-week, hour and season effects. |
| Output | Timestamp, score, model version, H3 resolution, lookback, optional contribution of A, B and C. |

## Design decisions

| Decision | Reason |
|-|-|
| Synthetic data first | Known ground truth (sines plus noise) and controlled sparsity. No real data in these folders. |
| Keep irregular sampling | Sparse series is the truth. Interpolation is a helper. Flags on interpolated days are dropped. adtk notes say raw data works better for IQR. |
| Many detectors and a vote | No single detector worked on every run. Vote with at least 2 or 3 detectors. Run a second detector on the vote counts. |
| Per-source detection (main) or one mean series (`pyod-testing`) | Per-source keeps the source that caused the flag. The mean reduces noise and gives one feature. |
| Contamination 0.03 in later pyod notebooks | Forces about 3 percent of points to be flagged. It is a tuning choice, not a measured rate. |
| Context before scoring | Baseline splits by weekday and cloud cover. Suppression uses neighbors, holidays and system-wide counts. |
| Suppress and annotate, never delete | A person can review every record. |
| Incremental baseline state | Constant-time update and one pickle per airport allow a parallel pool. |
| H3 as the spatial backbone, not the model | Cell index and mosaic tensor are the stable interface. PCA, Isolation Forest or an autoencoder can replace each other. |
| Same code for training and inference | The H3 documents state this as a rule. |

## Setup and run

No folder has a requirements file, lock file or package definition. Versions are not recorded. The list comes from import statements.

| Scope | Packages |
|-|-|
| Notebooks | `numpy`, `pandas`, `matplotlib`, `seaborn`, `jupyter` |
| adtk notebooks | `adtk` (the notebook asks for a maintained fork) |
| pyod notebooks and `pyod-testing` | `pyod` |
| First generator notebook | `polars` |
| Pipeline sketch | `scikit-learn`, `scipy`, `pyarrow` or `fastparquet`, `holidays`, `adtk` |

Create a virtual environment in each folder. Start Jupyter in the notebook's own folder, because the notebooks import the generator by file name.

Notebooks to run:

```
anomaly-detection/code/notebooks/adtk/adtk_exploration.ipynb
anomaly-detection/code/notebooks/adtk/adtk_outlier_detection.ipynb
anomaly-detection/code/notebooks/pyod/pyod_outlier_detection.ipynb
anomaly-detection/code/notebooks/pyod/pyod_example.ipynb
```

- `anomaly-detection/code/notebooks/time_series_generator.ipynb` is stand-alone and needs `polars`.
- Saved notebook outputs and `anomaly-detection/files` come from earlier runs.
- Pipeline sketch: run modules from `anomaly-detection/code/pipeline-example`, because modules import each other by plain name.
- `python pipeline.py` does nothing. Write loaders for the airports table, observations and history. Then call `run_daily_pipeline(airports, today_observations, history)`. Create `data/baselines/` first.
- `preprocessing.py` needs a `utils` package that exposes `time_series_generator`. Copy the generator into `utils/`.
- Cadence in the docstrings: pipeline daily (cron), `cluster_airports` monthly, `retrain_baseline_cells` weekly. The code has no scheduler.

> [!success] Lessons learned
> - Unsupervised detectors depend on data quality more than on model choice.
> - Interpolation changes results. Filter out flags on interpolated days. Use a fixed seed to compare interpolation methods and detectors.
> - Voting reduces false positives. A second detector on the vote counts checks for unusual agreement.
> - A univariate pyod model does not know seasonality. Remove the seasonal part first, or add time features.
> - Check an ensemble score against its weight limits before you pick a threshold. In the pipeline sketch, the 0.7 threshold lies above the highest reachable score.
> - Name variables for what they hold. In `pyod_outlier_detection.ipynb` the names still describe adtk detectors.
> - Keep one copy of shared code. The generator exists in four places: two copies in `anomaly-detection/code/notebooks`, one text copy in `anomaly-detection/files` and a variant in `pyod-testing`.
> - Mark missing data with explicit rules. The H3 notes separate zero (unobserved) from NaN (unknown).
> - Design the output record early. The `AirportAnomaly` fields let a reviewer see why a flag fired or was suppressed.

## Concepts

- [[Time Series Anomaly Detection]]
- [[PyOD]]
- [[Detector Ensemble Voting]]
- [[H3 Spatial Index]]
