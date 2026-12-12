---
type: project
group: Standalone
status: prototype
stack:
  - Python
  - Jupyter
  - librosa
  - scikit-learn
  - UMAP
aliases:
  - Keystroke audio side-channel attack
tags:
  - project/standalone
  - tech/librosa
  - tech/scikit-learn
  - tech/umap
  - tech/jupyter
source: SIDE_CHANNEL_README
---
# side-channel

> [!abstract] Summary
> This project tests an [[Acoustic Keystroke Side Channel]] attack on keyboard typing. The input is a recording of typing. The goal is to recover the typed text from sound alone, with no labeled training data. The method uses no LLM. It uses signal processing, clustering and a text-statistics search.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists all projects.
- [[Acoustic Keystroke Side Channel]]: the attack class that this project tests.
- [[MFCC]]: the main audio feature in both notebooks.
- [[K-means Clustering]]: the clustering method in `audio.ipynb`.
- [[UMAP]]: the dimension reduction in `sidechannel.ipynb`.

## Purpose

This project tests an acoustic side-channel attack on keyboard typing. The input is a recording of typing. The goal is to recover the typed text from sound alone, with no labeled training data. The method uses no LLM. It uses signal processing, clustering and a text-statistics search.

Both notebooks have the title "Side-Channel Attack using Unlabled Keystroke Audio, With Non-LLM Approaches". They link to an arXiv paper (2607.22094), a SILM 2023 acoustic paper, the EchoCrypt repository and a live keyboard pipeline example. Comments in `sidechannel.ipynb` cite sections and equations of the paper.

> [!warning] Not verified
> The project is probably a re-implementation of the paper. This is an inference. The README does not state it.

| Notebook | Method | Ends at |
| --- | --- | --- |
| `audio.ipynb` | K-means and letter-frequency search | decoded text string |
| `sidechannel.ipynb` | paper-style features, UMAP, agglomerative clustering | clusters and space-key detection |

Both notebooks run on one recording only: `audio_3.wav` with ground truth from `text_3.txt`.

## Architecture

The project has two notebooks and one input folder. It has no package and no scripts.

```
side-channel/
  audio.ipynb          first attempt, ends in decoding
  sidechannel.ipynb    second attempt, ends in clustering
  inputs/
    audio/             audio_1.wav, audio_1a.wav, audio_3.wav
    text/              text_1.txt, text_2.txt, text_3.txt
```

| Library | Use |
| --- | --- |
| librosa | load audio, STFT, onset detection, MFCC, spectral features |
| scipy.signal | Butterworth filter, peak finding, peak prominence |
| scipy.ndimage | percentile filter (noise floor) |
| noisereduce | stationary noise reduction (`sidechannel.ipynb`) |
| scikit-image | Otsu threshold (`sidechannel.ipynb`) |
| scikit-learn | StandardScaler, KMeans, AgglomerativeClustering |
| umap | dimension reduction (`sidechannel.ipynb`) |
| wordfreq, symspellpy | language scoring (`audio.ipynb`) |
| matplotlib, numpy | plots and arrays |
| ipywidgets | click-to-select widget (`sidechannel.ipynb`) |

## Data flow

### Input formats

- Audio: WAV, loaded with `sr=None` and `mono=True`. `audio_3.wav` has 44100 Hz, 2977792 samples, 67.52 s.
- Text: the notebooks read line index 1 (second line) as ground truth. For `text_3.txt` it has 304 characters. The notebooks do not say why they use line 2.
- `audio_1.wav`, `audio_1a.wav`, `text_1.txt` and `text_2.txt` are not used by any cell.
- Ground truth is for evaluation and purity checks only. It is not used to train or decode.

### Parameters

| Item | `audio.ipynb` | `sidechannel.ipynb` |
| --- | --- | --- |
| Sample rate | native (44100 Hz) | native (44100 Hz) |
| Filter | high-pass, order 4, 500 Hz | low-pass in practice: low 0 Hz, high 20480 Hz, order 4 |
| Noise reduction | none | first 1.0 s as noise clip, strength 0.8 |
| Detection | `onset_detect`, delta 0.0675, wait 5, merge gap 0.06 s | energy peaks, Otsu prominence, min gap 0.01 s |
| Segment | 90 ms from onset | 8192 samples centered on peak |
| MFCC | 13 coefficients | 128 coefficients, FFT 4096, hop 512, 128 mels |
| Feature size | 42 | 902 |
| Reduction | none | UMAP, 5 components, random state 42 |
| Clusters | K-means, 27, random state 42, n_init 10 | agglomerative, 29 (paper uses 25) |
| Detected strokes | 306 | not shown |

### Signal processing pipeline in `audio.ipynb`

```mermaid
flowchart TD
    A["Load WAV, sr=None, mono"] --> B["Normalize by max abs"]
    B --> C["High-pass 500 Hz, order 4"]
    C --> D["onset_detect: 306 onsets"]
    D --> E["Merge onsets closer than 0.06 s: still 306"]
    E --> F["90 ms segment per onset: 306"]
    F --> G["42 features per segment"]
    G --> H["StandardScaler"]
    H --> I["K-means, 27 clusters"]
    I --> J["Symbols s0 to s26"]
```

Trim start 0 and end None in cell 9 cut nothing.

```python
# audio.ipynb, cell 11
from scipy.signal import butter, sosfilt

def highpass(signal, cutoff, sample_rate):
    sos = butter(
        N=4,
        Wn=cutoff,
        btype="highpass",
        fs=sample_rate,
        output="sos"
    )
    return sosfilt(sos, signal)

audio = highpass(audio, cutoff=500, sample_rate=sample_rate)
```

```python
# audio.ipynb, cell 14
ONSET_DELTA = 0.0675
ONSET_WAIT = 5

onset_frames = librosa.onset.onset_detect(
    y=audio,
    sr=sample_rate,
    units="samples",
    backtrack=False,
    delta=ONSET_DELTA,
    wait=ONSET_WAIT,
)
```

```python
# audio.ipynb, cell 15
MERGE_THRESHOLD_SEC = 0.06

merged = [onset_frames[0]]
for onset in onset_frames[1:]:
    if (onset - merged[-1]) / sample_rate > MERGE_THRESHOLD_SEC:
        merged.append(onset)

onset_frames = np.array(merged)
```

```python
# audio.ipynb, cell 17
WINDOW_MS = 90
WINDOW = int(sample_rate * WINDOW_MS / 1000)

keystrokes = []

for onset in onset_frames:
    start = onset
    end = min(start + WINDOW, len(audio))

    keystrokes.append(audio[start:end])
```

```python
# audio.ipynb, cell 19 (42 values: 13 + 13 + 13 + 3)
for stroke in keystrokes:
    mfcc = librosa.feature.mfcc(y=stroke, sr=sample_rate, n_mfcc=13)

    n_frames = mfcc.shape[1]
    delta_width = min(9, n_frames if n_frames % 2 == 1 else n_frames - 1)

    if delta_width >= 3:
        delta_mfcc = librosa.feature.delta(mfcc, width=delta_width)
        delta_feat = delta_mfcc.mean(axis=1)
    else:
        delta_feat = np.zeros(mfcc.shape[0])
    # ... spectral_centroid, spectral_bandwidth, spectral_rolloff
    feature = np.concatenate([
        mfcc.mean(axis=1), mfcc.std(axis=1),
        delta_feat,
        [centroid.mean(), bandwidth.mean(), rolloff.mean()],
    ])
```

```python
# audio.ipynb, cell 21
N_CLUSTERS = 27

model = KMeans(
    n_clusters=N_CLUSTERS,
    random_state=42,
    n_init=10,
)

labels = model.fit_predict(X)
```

### Decode flow in `audio.ipynb`

```mermaid
flowchart TD
    A["Symbol sequence from K-means"] --> B["Count symbols, most common first"]
    B --> C["Assign letters in English frequency order"]
    C --> D["decode: join letters"]
    D --> E["score_decoded"]
    E --> F["Hill climb: swap two symbols, keep if score rises"]
    F --> G["10 random restarts, keep best mapping"]
    G --> H["Final decode and accuracy check"]
```

```python
# audio.ipynb, cells 29 to 31
english_frequency = [
    " ",
    "e",
    "t",
    # ... a o i n s h r d l c u m w f g y p b v k j x q
    "z",
]

mapping = {}

observed = [
    symbol
    for symbol, _
    in symbol_freq.most_common()
]

for symbol, letter in zip(observed, english_frequency):
    mapping[symbol] = letter

def decode(symbol_sequence, mapping):
    return "".join(mapping[s] for s in symbol_sequence)
```

```python
# audio.ipynb, cell 28 (space candidate check)
space_candidate = symbol_freq.most_common(1)[0][0]
n_spaces = symbol_freq[space_candidate]
implied_avg_word_len = len(symbol_sequence) / n_spaces if n_spaces else float("inf")
```

```python
# audio.ipynb, cell 32 (score)
def score_decoded(decoded):
    word_score = sum(decoded.count(word) for word in COMMON_WORDS)
    bigram_score = sum(decoded.count(bg) for bg in COMMON_BIGRAMS)
    trigram_score = sum(decoded.count(tg) for tg in COMMON_TRIGRAMS)
    length_score = word_length_score(decoded)
    freq_score = wordfreq_score(decoded)
    seg_score = segmentation_agreement_score(decoded)
    return (
        word_score * 3 + bigram_score + trigram_score
        + length_score + freq_score + seg_score
    )
```

Each list holds 10 entries. `AVG_WORD_LEN` is 4.7. `wordfreq_score` is the mean zipf frequency times 3, minus 5 for each double, leading and trailing space. `segmentation_agreement_score` strips spaces, re-segments with `symspellpy` and compares space positions (scaled by 15).

```python
# audio.ipynb, cell 34 (swap search)
random.seed(42)

best_mapping = dict(mapping)
best_score = score_decoded(decode(symbol_sequence, best_mapping))

symbols_list = list(best_mapping.keys())

N_ITERS = 5000
STALL_LIMIT = 500  # stop early if no improvement for this many tries
stall = 0

for _ in range(N_ITERS):
    if stall >= STALL_LIMIT:
        break

    a, b = random.sample(symbols_list, 2)

    candidate = dict(best_mapping)
    candidate[a], candidate[b] = candidate[b], candidate[a]

    candidate_score = score_decoded(decode(symbol_sequence, candidate))

    if candidate_score > best_score:
        best_mapping = candidate
        best_score = candidate_score
        stall = 0
    else:
        stall += 1
```

Cell 35 repeats this search 10 times from a shuffled letter list (5000 iterations, stall limit 1000) and keeps the best mapping. Cells 37 and 38 print accuracy only if the decoded length equals the ground-truth length. Otherwise they print the length mismatch.

### Signal processing pipeline in `sidechannel.ipynb`

```mermaid
flowchart TD
    A["Load WAV and ground truth"] --> B["Noise reduction, first 1.0 s as noise clip"]
    B --> C["Butterworth filter"]
    C --> D["STFT 1024, hop 256: energy curve"]
    D --> E["Subtract 10th percentile noise floor, clip at 0"]
    E --> F["Normalize to 0..1"]
    F --> G["Otsu threshold on peak prominences"]
    G --> H["find_peaks"]
    H --> I["8192 sample segment per peak"]
    I --> J["902 features per segment"]
    J --> K["StandardScaler"]
    K --> L["UMAP, 5 dims"]
    L --> M["Agglomerative clustering, 29"]
    L --> N["Space-key detection by distance"]
```

```python
# sidechannel.ipynb, cell 8 (filter)
def bandpass_sos(x, sr, low=128, high=20480, order=4):
    nyq = 0.5 * sr
    low_norm = low / nyq if low is not None and low > 0 else 0
    high_norm = high / nyq if high is not None and high < nyq else 1.0

    if low_norm <= 0 and high_norm >= 1.0:
        return x
    elif low_norm <= 0:
        sos = butter(N=order, Wn=high_norm, btype="lowpass", output="sos")
    elif high_norm >= 1.0:
        sos = butter(N=order, Wn=low_norm, btype="highpass", output="sos")
    else:
        sos = butter(N=order, Wn=[low_norm, high_norm], btype="band", output="sos")

    return sosfilt(sos, x)

if FILTER_NOISE:
    noise_clip = audio[:int(NOISE_CLIP_SEC * sample_rate)] if NOISE_CLIP_SEC else None
    audio = nr.reduce_noise(
        y=audio, sr=sample_rate, y_noise=noise_clip,
        stationary=True, prop_decrease=NOISE_REDUCE_STRENGTH,
    )
```

```python
# sidechannel.ipynb, cell 11 (onset detection, plots omitted)
stft = librosa.stft(audio, n_fft=STFT_WIN_LEN, win_length=STFT_WIN_LEN)
hop = STFT_WIN_LEN // 4  # librosa's default hop when unspecified
energy_curve = np.sum(np.abs(stft) ** 2, axis=0)
# ...
baseline_frames = max(int((ENERGY_BASELINE_WINDOW_SEC * sample_rate) / hop), 1)
energy_baseline = percentile_filter(energy_curve, percentile=BASELINE_PERCENTILE, size=baseline_frames)
energy_curve = np.clip(energy_curve - energy_baseline, a_min=0, a_max=None)
# ...
energy_norm = energy_curve / energy_curve.max()

min_distance_frames = int((MIN_KEYSTROKE_GAP_SEC * sample_rate) / hop)

all_peaks, _ = find_peaks(energy_norm, distance=max(min_distance_frames, 1))
all_prominences = peak_prominences(energy_norm, all_peaks)[0]
PEAK_PROMINENCE = threshold_otsu(all_prominences)
# ...
peak_frames, _ = find_peaks(
    energy_norm,
    prominence=PEAK_PROMINENCE,
    distance=max(min_distance_frames, 1),
)
peak_samples = librosa.frames_to_samples(peak_frames, hop_length=hop)
# ...
half = SEGMENT_LEN // 2
keystroke_segments = np.array([
    audio[p - half : p + half]
    for p in peak_samples
    if p - half >= 0 and p + half <= len(audio)
])
```

```python
# sidechannel.ipynb, cell 12 (feature extraction, 902 values)
def extract_features(segment, sr):
    mfcc = librosa.feature.mfcc(
        y=segment,
        sr=sr,
        n_fft=FFT_LEN,
        hop_length=HOP_LEN,
        n_mels=N_MELS,
        n_mfcc=N_MFCC,
    )  # shape: (128, F)

    m_mean = mfcc.mean(axis=1)
    m_var = mfcc.var(axis=1)
    m_max = mfcc.max(axis=1)
    m_min = mfcc.min(axis=1)
    m_med = np.median(mfcc, axis=1)
    # ... centroid, rolloff, zcr -> z (mean and var of each)
    delta = librosa.feature.delta(mfcc, order=1)
    delta2 = librosa.feature.delta(mfcc, order=2)
    delta_mean = delta.mean(axis=1)
    delta2_mean = delta2.mean(axis=1)

    feature = np.concatenate([
        m_mean, m_var, m_max, m_min, m_med,  # 5 x 128 = 640
        z,                                    # 6
        delta_mean, delta2_mean,              # 2 x 128 = 256
    ])
    return feature

scaler = StandardScaler()
features_standardized = scaler.fit_transform(features)
```

### Clustering and space-key stages in `sidechannel.ipynb`

```mermaid
flowchart LR
    A["features_standardized"] --> B["UMAP: embedding (N, 5)"]
    B --> C["AgglomerativeClustering: cluster_labels"]
    B --> D["Click a peak: SEED_INDEX"]
    D --> E["Distance to seed in UMAP space"]
    E --> F["Distance <= TAU_SPACE: space key"]
    C --> G["2-D scatter plot"]
    F --> G
```

```python
# sidechannel.ipynb, cell 13
reducer = umap.UMAP(
    n_components=UMAP_N_COMPONENTS,
    random_state=UMAP_RANDOM_STATE,
)

embedding = reducer.fit_transform(features_standardized)
```

```python
# sidechannel.ipynb, cell 14
clustering = AgglomerativeClustering(
    n_clusters=N_CLUSTERS,
)

cluster_labels = clustering.fit_predict(embedding)
cluster_sequence = cluster_labels
```

```python
# sidechannel.ipynb, cell 16 (space-key detection)
SEED_INDEX = 109
space_mask = None
seed_embedding = None

if FIND_SPACEBAR:
    seed_embedding = embedding[SEED_INDEX]

    distances = np.linalg.norm(embedding - seed_embedding, axis=1)
    space_mask = distances <= TAU_SPACE
    space_indices = np.where(space_mask)[0]
```

`TAU_SPACE` is 1.0. The user sets `SEED_INDEX` by hand after a click on the energy plot in cell 15 (`%matplotlib widget`). The cluster sequence keeps typing order.

## Key modules

There are no modules. The code sits in notebook cells. Cell numbers count from 0 and include markdown cells.

### `audio.ipynb` (39 cells)

| Cells | Content |
| --- | --- |
| 0 to 3 | title, imports, input paths |
| 4 to 12 | load, ground truth, waveform, normalize, trim, spectrogram, high-pass filter |
| 13 to 18 | onset detection, merge, plot, 90 ms segments, sample plots |
| 19 to 20 | features, standardization |
| 21 to 24 | K-means, purity per true character, label dump, count check |
| 25 to 28 | symbol mapping, symbol frequency, space candidate check |
| 29 to 31 | English letter order, frequency mapping, decode function |
| 32 to 33 | scoring functions, score breakdown |
| 34 to 35 | hill-climb search, random-restart search |
| 36 to 38 | final decode, accuracy or mismatch report, error list |

### `sidechannel.ipynb` (23 cells)

| Cells | Content |
| --- | --- |
| 0 to 2 | title and links, imports |
| 3 to 4 | configuration, ground truth |
| 5 to 9 | load audio, raw spectrogram, noise reduction and filter, playback |
| 10 to 11 | energy-based detection and segmentation |
| 12 | features and standardization |
| 13 | UMAP |
| 14 | agglomerative clustering |
| 15 to 16 | space-key seed selection, space-key identification |
| 17 | UMAP scatter plot |
| 18 to 21 | "Old Code": commented-out mel and MFCC block, commented-out delta stack, histogram of peak gaps |
| 22 | empty |

## Results as observed in the notebooks

Only saved outputs count. "Not shown" means the notebook has no saved output.

### `audio.ipynb`

| Item | Saved output |
| --- | --- |
| Strokes against characters | 306 detected, 304 true (2 extra) |
| Feature matrix | (306, 42) |
| K-means purity | 0.12 to 0.50 in the visible values |
| Most frequent symbol | `s23`, 29 times, implied word length 10.55 (English about 4.7) |
| Frequency-order decode | gibberish, starts with " likhirakmwthvjujgs" |
| Score of that decode | -1.69 |
| Final decoded text | not shown |
| Character accuracy | not shown |
| Best score of the search | not shown |

- The score breakdown is: word 0, bigram 13, trigram 0, length 10.46, frequency -27.60, segmentation 2.45.
- The notebook states the 29 and 10.55 numbers and not the conclusion. The most frequent cluster is probably not the space key.
- The hill-climb cell ends with a `KeyboardInterrupt`. The restart cell and the final decode cell have no saved output.
- The accuracy branch cannot run because 306 differs from 304.

> [!note] Not shown
> `audio.ipynb` has no saved output for the final decoded text, the character accuracy and the best score of the search.

> [!bug] Known defect
> The stroke count (306) differs from the text length (304). The accuracy branch in cells 37 and 38 cannot run.

### `sidechannel.ipynb`

- The detection cell fails. The energy curve after baseline subtraction has min, max, mean, median and std all 0. The normalization divides by zero. The cell then stops with an `IndexError` (index 0 out of bounds for an empty axis).
- The notebook does not show why the curve is zero.
- Features, UMAP, clustering, space key and plot: not shown. They depend on the failed cell.
- Accuracy: not shown.

> [!bug] Known defect
> The detection cell in `sidechannel.ipynb` fails with an `IndexError`. The baseline subtraction leaves an all-zero energy curve.

> [!note] Not shown
> `sidechannel.ipynb` has no saved output for the number of detected strokes, features, UMAP, clustering, space key, plot and accuracy.

## Design decisions

- No labels in training. Ground truth only checks results. Decoding uses English statistics only.
- Fixed cluster count. 27 in `audio.ipynb` equals 26 letters plus space. 29 in `sidechannel.ipynb`, and the paper uses 25.
- Cluster, then decode. Each cluster is an abstract symbol. A substitution-cipher search maps symbols to letters.
- Combined language score of words, n-grams, word length, word frequency and independent segmentation. The segmentation check does not depend on the clustering.
- Seeded hill climb with letter swaps and random restarts. This reduces the risk of local maxima.
- Energy-based detection in `sidechannel.ipynb`. The comment says the Otsu threshold needs no manual tuning per recording.
- Fixed segment length: 8192 samples around the peak in `sidechannel.ipynb`, 90 ms after the onset in `audio.ipynb`.
- Random states are fixed (42) for K-means, UMAP and the search.
- The space key in `sidechannel.ipynb` uses one manual click and a distance rule. It has no automatic search.
- Old code stays in the notebook, commented out, under "Old Code".

## Setup and run

The project needs Python 3 and Jupyter. No requirements file exists. The notebooks do not record package versions.

1. Open a terminal in the `side-channel` folder.
2. Create and activate a virtual environment.
3. Install: `librosa`, `matplotlib`, `numpy`, `scipy`, `scikit-learn`, `scikit-image`, `noisereduce`, `umap-learn`, `wordfreq`, `symspellpy`, `ipywidgets`, `ipympl`, `jupyter`.
4. Start Jupyter and open `audio.ipynb` or `sidechannel.ipynb`.
5. Run the cells from top to bottom.

- Input paths use Windows separators: `inputs\audio\audio_3.wav` and `inputs\text\text_3.txt`. On other systems, use `/`.
- To use another recording, change `AUDIO_FILE` and `TEXT_FILE`. The text file must hold the ground truth on its second line.
- The space-key cell needs `ipympl` for `%matplotlib widget`.

> [!success] Lessons learned
> - Keystroke detection decides the result. Compare the stroke count with the text length first. In `audio.ipynb` the count was 306 against 304, and this blocks the accuracy check.
> - Weak features give impure clusters (purity 0.12 to 0.50). Clustering quality limits all later steps.
> - Check the space cluster. The implied word length showed that the most frequent cluster is unlikely to be the space key.
> - Baseline subtraction in `sidechannel.ipynb` can remove all energy. Print the curve statistics before you normalize.
> - Long search cells need a stop rule. The hill-climb cell needed a manual interrupt.
> - Save the outputs of the final cells. The notebooks show no final text and no accuracy.

## Concepts

- [[Acoustic Keystroke Side Channel]]
- [[MFCC]]
- [[K-means Clustering]]
- [[UMAP]]
