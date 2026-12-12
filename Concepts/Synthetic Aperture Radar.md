---
type: concept
aliases:
  - SAR
tags:
  - concept
  - remote-sensing
---
# Synthetic Aperture Radar

> [!note] General background
> This definition is general background. It is not taken from the project source.

Synthetic aperture radar (SAR) is an active imaging method. The sensor sends radar pulses and records the echo. It builds an image from the amplitude of the returned signal. SAR works at night and through cloud. Typical image effects are speckle and layover.

## Used in

- [[umbra]]: sandbox for Umbra SAR open data. It uses the GEC product only (geocoded, north-up amplitude GeoTIFF). A notebook searches with `product_types=["GEC"]`, saves a quicklook in dB with colormap `magma` and `max_size=512`. The plan converts amplitude to dB and lists constraints: label noise, layover, class imbalance, boundary pixels, and resolution from 16 cm to 1 m. The README lists ideas such as speckle filtering and change detection.
- [[oslabel]]: reads Umbra, Capella and ICEYE scenes. Umbra GEC has a rotated grid, so a chip covers more ground than the box. ICEYE has ground control points and no CRS, so the code uses `from_gcps`. A one-band raster gets a 2nd to 98th percentile stretch of a preview (maximum size 1024).
- [[open-annotate]]: the plan lists SAR as a later source, after Vantor and Maxar.
