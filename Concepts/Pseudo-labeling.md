---
type: concept
aliases:
  - Pseudo labels
tags:
  - concept
  - machine-learning
---

# Pseudo-labeling

> [!note] General background
> This definition is general background. It is not taken from the project source.

Pseudo-labeling uses a trained model to predict labels for unlabeled data. The predicted labels then serve as training targets, often after a check. In object detection, the predicted boxes are the candidate labels.

## Used in

- [[cv-model-maker]]: the `pseudo_label` step runs the current model on cached tiles. Tile state moves from `new` to `pseudo`, and a new model re-labels `pseudo` tiles. Reviewers accept or reject the boxes, then `fine_tune` runs.
- [[cvmm]]: the `candidates` job scores unlabeled tiles with the general or the new model. A box with a score at or above `auto_accept` gets status `auto`. Other boxes stay `pending` until review.
- [[refinedet]]: `predict` makes candidate boxes on new scenes. The review web app collects the right or wrong answers. The next training run uses them.
