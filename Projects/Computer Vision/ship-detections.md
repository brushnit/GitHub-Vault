---
type: project
group: Computer Vision
status: stub
stack:
  - Python
  - websockets
  - pyyaml
  - python-dotenv
aliases:
  - AIS data logger
tags:
  - project/computer-vision
  - tech/websockets
source: CV_README
---
# ship-detections

> [!abstract] Summary
> ship-detections has no detector. The folder holds an [[AIS]] data logger. It reads a websocket stream and writes messages to daily NDJSON files. It has 3 commits (Feb 2026) and no license is stated.

## Lineage and related

- [[Computer Vision Hub]]: the group of eight sibling projects that share one problem.
- [[umbra]]: the other independent sandbox. Neither sandbox depends on a sibling.

> [!bug] Known defect
> Two request functions are placeholders. The two `*_placeholder` functions write a JSON note and call no service. The folder has no `pyproject.toml`. The script needs `websockets`, `pyyaml` and `python-dotenv`.

## Purpose

The logger collects ship position messages from an AIS stream.

## Data flow

```mermaid
flowchart LR
    CFG[config.yml] ==> SUB[subscribe message]
    ENV[AIS_STREAM_KEY in .env] ==> SUB
    SUB ==> WS[websocket stream]
    WS ==> PR[print PositionReport]
    WS ==> ND[(data/ais_stream_date.ndjson)]
```

## Key modules

`ship-detections/config.yml`

```yaml
BoundingBoxes: [[[-11, 178], [30, 74]]]
FiltersShipMMSI: []
```

`ship-detections/scripts/load_ais_data.py`

```python
    subscribe_message = {"APIKey": api_key}

    if not bounding_boxes and not filters_mmsi:
        raise SystemExit("config.yml must define either 'BoundingBoxes' or 'FiltersShipMMSI'")

    if not bounding_boxes and filters_mmsi:
        subscribe_message["BoundingBoxes"] = MAX_EXTENT
    else:
        subscribe_message["BoundingBoxes"] = bounding_boxes

    if filters_mmsi:
        subscribe_message["FiltersShipMMSI"] = filters_mmsi

    async with websockets.connect(ws_url) as websocket:
        await websocket.send(json.dumps(subscribe_message))
```

`ship-detections/scripts/load_ais_data.py`

```python
    filename = f"ais_stream_{datetime.now(timezone.utc).date().isoformat()}.ndjson"
    path = DATA_DIR / filename
    with open(path, "a", encoding="utf-8") as fh:
        fh.write(json.dumps(message, default=str) + "\n")
```

The write runs in a worker thread through `asyncio.to_thread`.

## Setup and run

```
cd ship-detections
# set AIS_STREAM_KEY=<API_KEY> in .env
python scripts/load_ais_data.py
```

> [!note] Not shown
> The folder has no detector, no model and no results.

> [!success] Lessons learned
> - Plans and READMEs drift from code. Read the code and the config together.

## Concepts

- [[AIS]]
