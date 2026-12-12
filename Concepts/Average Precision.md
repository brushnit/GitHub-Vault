---
type: concept
aliases:
  - AP
  - mAP
tags:
  - concept
  - evaluation
---

# Average Precision

> [!note] General background
> This definition is general background. It is not taken from the project source.

Average precision (AP) summarizes the precision and recall curve of a detector for one class. Predictions are sorted by score and matched to truth boxes at an IoU threshold. Mean average precision (mAP) is the mean of AP over classes. The name mAP50 means IoU 0.5. The name mAP50-95 means the mean over IoU 0.5 to 0.95.

## Used in

- [[cvmm]]: own all-point AP at IoU 0.5 on reviewed complete test tiles. Greedy matching by score. 200 bootstrap resamples (seed 0) give 95% intervals. Precision and recall use threshold 0.5.
- [[cv-model-maker]]: own mAP50 at parent-class level on hand-labeled holdout tiles. It is recorded after each fine-tune. Predictions run at confidence 0.05.
- [[refinedet]]: Ultralytics validation. The best run has the best mAP50-95.
- [[airplane-model]]: does not report AP. It sweeps confidence 0.05 to 0.50 on tuning chips. The best F1 at IoU 0.3 picks the confidence.
