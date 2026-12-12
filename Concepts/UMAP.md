---
type: concept
aliases:
  - Uniform Manifold Approximation and Projection
tags:
  - concept
  - dimension-reduction
---
# UMAP

> [!note] General background
> This definition is general background. It is not taken from the project source.

UMAP means Uniform Manifold Approximation and Projection. It reduces high-dimensional data to a few dimensions. It keeps points that are close in the original space close in the new space. People use it for clustering input and for 2-D plots.

## Used in

- [[side-channel]]: `sidechannel.ipynb` reduces the 902-value standardized features to 5 components. It uses the `umap` library with a fixed random state of 42.
- [[side-channel]]: agglomerative clustering (29 clusters) runs on the 5-D embedding. Space-key detection also uses it: strokes within distance `TAU_SPACE` (1.0) of a hand-picked seed (`SEED_INDEX`) are marked as space.
- [[side-channel]]: the UMAP stage has no saved output, because the detection cell before it fails.
