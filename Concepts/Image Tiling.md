---
type: concept
aliases:
  - Tiling
  - Sliding window tiling
tags:
  - concept
  - computer-vision
---

# Image Tiling

> [!note] General background
> This definition is general background. It is not taken from the project source.

Image tiling cuts a large scene into fixed-size windows so a detector can process it. Adjacent tiles often overlap, so an object at a tile edge appears whole in one tile. Boxes from overlapping tiles need merging, for example with non-maximum suppression (NMS).

## Used in

- [[cvmm]]: `axis_starts` spreads origins evenly. Defaults: size 640, overlap 64. The UI allows size 128 to 2048. Tiles with a valid fraction below 0.5 never enter the pool.
- [[cv-model-maker]]: `tile_starts` steps by `size - overlap` and anchors the last tile to the scene edge. Defaults: 640 and 64. The window is `round(tile / scale)` pixels, resized to the tile.
- [[refinedet]]: the review grid has no overlap. Prediction reads blocks of 8 x 8 tiles with a margin of one tile. Seed images use overlap 64.
- [[airplane-model]]: the step is `tile - overlap`. Prediction uses 640 and 160. Edge tiles pad with gray 114. `batched_nms` at IoU 0.5 merges the boxes of overlapping tiles.
- [[oslabel]]: no tiling. A label writes one chip around the box.
