# Brickhaven

A brick city to explore in the browser: fly over the skyline, walk the streets and take a guided tour. This repository holds the finished static build.

Play at https://brandonbarker.me/brick-nyc/.

## Run locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. The game needs WebGL 2.

## Hosting

Serve the repository root as it is, with no build step. Serve `.wasm` as `application/wasm` and `.bin` as raw bytes without a `Content-Encoding` header.

## Map data

Map data [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). The map data files in `assets/city`, `assets/reach`, `assets/roofs`, `assets/picks`, `assets/prebuilt` and `assets/ext.bin`, and the map data embedded in the game code, are a derived database under the same license.
