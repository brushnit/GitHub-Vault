---
type: concept
aliases:
  - KMeans
tags:
  - concept
  - clustering
---
# K-means Clustering

> [!note] General background
> This definition is general background. It is not taken from the project source.

K-means groups data points into a fixed number of clusters. It places one center per cluster. It assigns each point to the nearest center and moves each center to the mean of its points. It repeats these steps until the centers stop changing.

## Used in

- [[side-channel]]: `audio.ipynb` clusters the standardized 42-value stroke features with `KMeans`. It uses 27 clusters (26 letters plus space), `random_state=42` and `n_init=10`.
- [[side-channel]]: the clusters become abstract symbols `s0` to `s26`. A hill-climb search maps the symbols to letters.
- [[side-channel]]: the saved purity per true character is 0.12 to 0.50 in the visible values. The most frequent symbol, `s23`, appears 29 times and implies a word length of 10.55.
