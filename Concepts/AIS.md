---
type: concept
aliases:
  - Automatic Identification System
tags:
  - concept
  - maritime
---
# AIS

> [!note] General background
> This definition is general background. It is not taken from the project source.

The Automatic Identification System (AIS) is a radio broadcast system for ships. A ship sends messages with its identity (MMSI number) and its position. Services collect these messages and offer them as a stream. Position reports can help to find or check ships in satellite images.

## Used in

- [[ship-detections]]: a logger reads an AIS websocket stream. The subscribe message holds `APIKey`, `BoundingBoxes` and optional `FiltersShipMMSI`. The `config.yml` sets `BoundingBoxes: [[[-11, 178], [30, 74]]]` and an empty MMSI filter. With only an MMSI filter, the script sets the boxes to `MAX_EXTENT`. The script prints `PositionReport` messages and appends every message to `data/ais_stream_<date>.ndjson`. The key comes from `AIS_STREAM_KEY` in `.env`.
