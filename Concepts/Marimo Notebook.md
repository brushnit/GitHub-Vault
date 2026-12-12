---
type: concept
aliases: []
tags:
  - concept
  - python
---

# Marimo Notebook

> [!note] General background
> This definition is general background. It is not taken from the project source.

marimo is a reactive Python notebook. A cell reruns when a value it uses changes. A notebook is a plain Python file. It can run in edit mode or as an app.

## Used in

- [[fiduciary]]: the notebook `fiduciary.py` holds the charts, the transaction table and the labeling panel. A marimo state value reruns the cell after a label save. The first cell sets the `paths` list and `tz`. Run it with `marimo edit fiduciary.py` (edit mode) or `marimo run fiduciary.py` (app mode) from inside the `fiduciary` folder.
