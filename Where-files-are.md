# Where files are

The client is plain ES modules served straight from the repo. There is no build step and no bundler, so each file you edit is the file the browser loads. The server serves the repo at `/dashboard/`, and the libraries under `/node_modules/`.

For how the client, server, logger and node find each other, see [Moving Server, Broker, Client, Logger, Node independently](https://github.com/mitra42/frugal-iot/wiki/Moving-Server,-Broker,-Client,-Logger,-Node-independently-%E2%80%90-how-they-find-each-other) on the main wiki.

## Modules

`core.js` imports none of the other modules, so it can be loaded on its own. It creates display elements by tag name (`el('mqtt-bar', …)`), never by importing their classes.

| File | Imports | Holds |
|---|---|---|
| `core.js` | none | MQTT plumbing, the `MqttTopic*` data tree, i18n and `el()`, `server_config`, `mqtt-client`, `mqtt-wrapper` |
| `widgets.js` | core | `mqtt-bar`, `mqtt-text`, `mqtt-toggle`, `mqtt-gauge`, `mqtt-slider`, `mqtt-color`, `mqtt-choosetopic` (all shadow DOM) |
| `graph.js` | core, widgets | `mqtt-graph`, `mqtt-graphdataset`. Pulls in Chart.js |
| `cards.js` | core, map | The card UI: `mqtt-devicecard`, `mqtt-devicegrid`, `mqtt-projectback`, `mqtt-dashboard` |
| `dashboard.js` | core, widgets, graph, admin, flash, cards | Entry point for `index.html`, the card UI |
| `admin.js` | core | `mqtt-admin`, one admin section per card on a project's back |
| `login.js` | core | `mqtt-login`: sign in, register, forgot and reset password |
| `map.js` | core | `mqtt-map`, a project's devices as pins. Loads Leaflet on first open |
| `flash.js` | core | `mqtt-flash`, which flashes and configures a board over USB. Pulls in esptool-js |
| `nodeconfig.js` | none | The serial config protocol used by `flash.js`. No DOM |
| `graphpage.js` | core, graph | `fi-graph-page`, one chart built entirely from its URL (used by the server's MCP `graph_link`) |

## Pages

Each page loads only the modules it needs. No file loads everything.

| Page | Loads | What it is |
|---|---|---|
| `index.html` | `dashboard.js` | The main card UI |
| `login.html` | `login.js` | The login page. Imports only `core.js` |
| `graph.html` | `graphpage.js` | One graph from `/api/data`, with no MQTT |
| `index-embedded.html` | `core.js`, `widgets.js`, `graph.js` | Widgets embedded in another page, with no wrapper |
| `dashboard_example.html` | `core.js`, `widgets.js`, `graph.js` | A custom dashboard: a thin HTML page that imports selectively |

## Other directories

| Path | Holds |
|---|---|
| `frugaliot.css` | The one stylesheet, loaded onto the page and also into every shadow root |
| `languages/` | One YAML file per language. `en.yaml` lists every key and is never fetched |
| `images/` | Icons and battery images. Resolved against the module (`import.meta.url`), not the page |
| `base/` | Bootloader, partitions and `boards.json`, used by `flash.js` |
| `scripts/` | Developer scripts, e.g. regenerating the battery icons |
| `test/` | `node --test` suites, the mock scenarios (`mock.js`), and card snapshots |
| `docs/` | Design documents, see below |

## Things that live elsewhere

| What | Where |
|---|---|
| Schema: modules, topics, devices | `frugal-iot-server/config.d/schema/`. Edit it there, never a copy |
| `/config.json`, login, OTA files | Served by [frugal-iot-server](https://github.com/mitra42/frugal-iot-server) |
| Historical data for graphs | [frugal-iot-logger](https://github.com/mitra42/frugal-iot-logger), served by the server at `/data` |
| Node firmware | [frugal-iot](https://github.com/mitra42/frugal-iot) |

## Design documents

These are in the repo's [`docs/`](https://github.com/mitra42/frugal-iot-client/tree/main/docs) directory. Comments in the code cite them by bare filename, e.g. `see CARDS_UX.md 4.7`.

| Document | Covers |
|---|---|
| [CARDS_UX.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/CARDS_UX.md) | The card UI design. Decisions are numbered (D-n), deferred work L-n. This is the place to argue with a choice |
| [CARDS_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/CARDS_PLAN.md) | How the card UI was built, and bugs found along the way |
| [HEADLESS_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/HEADLESS_PLAN.md) | Separating the data tree from the elements |
| [FLASH_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/FLASH_PLAN.md) | Flashing over Web Serial |
| [CONFIG_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/CONFIG_PLAN.md) | Configuring a node over USB |
| [LANGUAGES_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/LANGUAGES_PLAN.md) | Per-language files, and how a page picks one |
| [MAPPING_PLAN.md](https://github.com/mitra42/frugal-iot-client/blob/main/docs/MAPPING_PLAN.md) | Device locations and the map |

The repo's [CLAUDE.md](https://github.com/mitra42/frugal-iot-client/blob/main/CLAUDE.md) is the most detailed and most up-to-date reference, for people as well as for AI tools. It covers code style, naming, events and known traps.
