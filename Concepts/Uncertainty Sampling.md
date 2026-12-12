---
type: concept
aliases:
  - Active learning query strategy
tags:
  - concept
  - machine-learning
---

# Uncertainty Sampling

> [!note] General background
> This definition is general background. It is not taken from the project source.

Uncertainty sampling is a query strategy of active learning. The system asks a human to label the samples where the model is least sure. A prediction score near the decision boundary means high uncertainty.

## Used in

- [[cvmm]]: ranks pending tiles by `MIN(ABS(2 * score - 1))` per tile. The lowest value comes first. With probability `random_share` (0.15) the queue returns a random pool tile. Tiles that overlap a test tile are blocked.
- [[refinedet]]: `uncertainty = min |conf - display_conf|` per tile. Every `review.random_every` place (10) is an empty tile. Default `review_conf` is 0.1 and `random_share` is 0.1.
- [[cv-model-maker]]: does not use it. It draws random pseudo-labeled tiles for review.
