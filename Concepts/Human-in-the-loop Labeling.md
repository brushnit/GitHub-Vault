---
type: concept
aliases:
  - Human in the loop
  - Review-based labeling
tags:
  - concept
  - machine-learning
---

# Human-in-the-loop Labeling

> [!note] General background
> This definition is general background. It is not taken from the project source.

In human-in-the-loop labeling, a person checks or creates labels inside the training loop. The model proposes labels, the person corrects them, and the model trains again. This reduces the manual effort compared with drawing every box by hand.

## Used in

- [[cvmm]]: the reviewer accepts or rejects boxes, can change the class with keys 1 to 9, and answers "Are all objects marked?". The reviewer never draws a box in the normal path. The page counts actions and active milliseconds in `review_events`.
- [[cv-model-maker]]: the loop is pseudo-label, review, fine-tune and holdout scoring. Reviewers may add subclasses. `fine_tune` needs 5 reviewed tiles (`MIN_REVIEWED`).
- [[refinedet]]: the review web app asks yes or no questions. A detection tile asks whether each box is right. An empty tile asks whether an object is present. The reviews are the labels.
- [[oslabel]]: manual labeling. The user draws labeled boxes on open satellite scenes. Each label writes a chip with STAC metadata.
- [[open-annotate]]: plan only. It plans a Flask and Leaflet tool with a rectangle drawing tool.
