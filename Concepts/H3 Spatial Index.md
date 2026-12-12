---
type: concept
aliases: []
tags:
  - concept
  - geospatial
---
# H3 Spatial Index

> [!note] General background
> The definition below is general background. It is not taken from the project source.

H3 is a hierarchical hexagonal grid index for the Earth. Each cell has an ID. A resolution value sets the cell size. Neighbor queries, such as a k-ring, return the cells around a given cell.

## Used in

- [[anomaly-detection]]: the H3 design documents use H3 as the spatial backbone, not as the model. The area of interest, the H3 resolution and the global cell list are fixed once. A persisted index maps each H3 cell ID to a column. The model input is a tensor (time, H3 cell, feature). The per-event design queries sources by cell with a `grid_disk` k-ring and a time window. The model output includes the H3 resolution.
- [[h3_ml]]: the notebook calls `h3.geo_to_cells(h3_poly, 8)`, so the resolution is 8. It uses the version 4 API (`LatLngPoly`, `geo_to_cells`) and builds a tensor of shape (36, n_cells, 3).
