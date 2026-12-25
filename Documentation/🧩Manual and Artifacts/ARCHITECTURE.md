# Architecture — INSTRUMENT.Counter

← [Manual and Artifacts](INDEX.md)

6 models, 0 command tables, ports 15600 to 15605.

```
INSTRUMENT.Counter/
  thing.json          roles on the bench (authored)
  gui/                Counter.json
  <Model>/            <Model>.gui and <Model>.api.json
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 53131A, 53132A, 53181A, 53210A, 53220A, 53230A.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from `_komand/baselines/Counter.json`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
