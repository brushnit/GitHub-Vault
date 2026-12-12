---
type: concept
aliases:
  - SpatioTemporal Asset Catalog
tags:
  - concept
  - geospatial
---

# STAC

> [!note] General background
> This definition is general background. It is not taken from the project source.

STAC (SpatioTemporal Asset Catalog) is a JSON specification to describe geospatial assets. A catalog links collections. A collection links items. An item describes one scene with its properties, its geometry and its assets, such as an image file.

## Used in

- [[cvmm]]: filters STAC items with rule operators (`<`, `<=`, `>`, `>=`, `==`, `!=`, `in`). Preset catalogs are Vantor and Maxar open data. The default asset is `visual`. A scan stores up to 200 items. The add job takes the first 3 passing items.
- [[cv-model-maker]]: `pipeline.py` does the STAC search. The cloud filter uses `eo:cloud_cover` and `tile:clouds_percent`.
- [[refinedet]]: reads the Vantor and Maxar catalogs with asset `visual`. An item needs the asset, a geometry and a cloud value at or below `target.max_cloud` (40). `walk_near` skips child collections whose extent misses the area of interest union.
- [[airplane-model]]: predicts on a STAC collection with a WKT area of interest. It skips items with `eo:cloud_cover` above `max_cloud` (40).
- [[oslabel]]: each label writes a STAC Item with the Label extension (label type vector, task detection). It links `source` to the image and `derived_from` to the scene item. It uses pystac.
