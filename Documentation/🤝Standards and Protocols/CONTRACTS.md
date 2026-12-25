# Contracts: INSTRUMENT.Counter

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Counter` |
| `folder` | `INSTRUMENT.Counter` |
| `roles` | inputs, metering |
| `about` | Frequency, period and interval counters. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `6_Counter`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 6 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

No model here has a table. The specification comes from `_komand/baselines/Counter.json` (`_komand/generate_device_apis.py:266`).
KOMAND reads only `.komand` tables (`AUDIO.komand/src/repository.rs:121`). It can borrow a command of the same name from another table (`AUDIO.komand/src/repository.rs:359`).
So a baseline command does not reach KOMAND unless some table declares that name. Raw SCPI through `/api/instrument/send` does not need a table.
The SDK pages show the KOMAND route for every model. Read them with this limit in mind.

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 53131A | 15600 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |
| 53132A | 15601 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |
| 53181A | 15602 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |
| 53210A | 15603 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |
| 53220A | 15604 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |
| 53230A | 15605 | `Counter_Baseline` | 10 | 9 | 10 | 3 | 5 |

The port is `15000 + 6 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Counter`: the whole command surface.
- `GET /api/instrument/Counter/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Counter/<Model>` and `/run/apk/instruments/Counter.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Counter/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Counter/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Counter.json`.

- `Counter.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- Commands that the panel files name: none.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Counter`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 6. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

No folder here has any other file.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Counter.json` (235 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :22, `_SmartLight` :150, `_TextInput` :37.
- Placeholders: `${model}` :15.

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 0 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
