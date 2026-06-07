# TerraScope

Interactive browser-based elevation explorer built with [MapLibre GL JS](https://maplibre.org/) and [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) — no API key, no build step, no install.

Pan and zoom anywhere on Earth and TerraScope decodes the elevation of the current view and paints a color-coded terrain gradient on top of the map. Adjust the min/max range to isolate the elevations you care about — everything outside the range is greyed out.

## Features

- **Global elevation, no API key.** Reads AWS Terrain Tiles (Terrarium encoding) directly from public S3 — nothing to sign up for.
- **Live color gradient.** A custom canvas layer decodes elevation per-pixel and renders a perceptually-ordered terrain ramp (deep blue → teal → green → yellow → orange → white peaks).
- **Adjustable range filter.** Min/max elevation sliders grey out everything outside your chosen band, so you can highlight, say, the 2,000–3,000 m zone.
- **Auto-fit to view.** Snap the slider bounds to the elevations actually present in the current viewport.
- **Meters or feet.** Toggle units on the fly.
- **Point inspector.** Click the map to read the exact elevation, raw RGB tile bytes, tile coordinates, and a link to the source tile PNG — handy for debugging.

## Usage

It's a single static file. Either:

- **Open it directly** — double-click `index.html`, or
- **Serve it locally** (recommended, avoids any cross-origin quirks):

  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

No dependencies to install — MapLibre is loaded from a CDN at runtime.

## How it works

Elevation comes from AWS Terrain Tiles in the **Terrarium** PNG encoding, where each pixel packs height into its RGB channels:

```
elevation_m = (R * 256 + G + B / 256) - 32768
```

For the current view, TerraScope fetches the relevant terrarium tiles, decodes each pixel to meters on a `<canvas>`, maps the value through the color ramp (or greys it out if it falls outside the selected range), and overlays the result on the MapLibre base map.

## Data & attribution

- Base map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Elevation: [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)
- Map rendering: [MapLibre GL JS](https://maplibre.org/)

## License

MIT
