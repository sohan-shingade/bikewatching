# Bikewatching -- Boston & Cambridge Bike Traffic Visualization

[![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![D3.js](https://img.shields.io/badge/D3.js-v7-F9A03C?logo=d3.js&logoColor=white)](https://d3js.org/)
[![Mapbox GL](https://img.shields.io/badge/Mapbox%20GL-v2.15-4264FB?logo=mapbox&logoColor=white)](https://docs.mapbox.com/mapbox-gl-js/)

An interactive geospatial visualization of Bluebikes bike-share traffic across Boston and Cambridge. Station circles encode total trip volume (radius) and departure-vs-arrival balance (color), with a time-of-day slider that reveals how traffic patterns shift throughout the day.

**Live demo:** [sohan-shingade.github.io/bikewatching](https://sohan-shingade.github.io/bikewatching/)

```
  Bluebikes Trip Data (March 2024)          Mapbox Base Map
  +---------------------------------+       +---------------------------+
  | started_at, ended_at            |       | Streets layer (v12)       |
  | start_station_id                |------>| Boston bike lanes (GeoJSON)|
  | end_station_id                  |       | Cambridge bike lanes      |
  +---------------------------------+       +---------------------------+
            |                                          |
            v                                          v
  +-------------------+                    +-------------------------+
  | D3 Aggregation    |                    | SVG Overlay             |
  | - departures/min  |------------------->| - Circles per station   |
  | - arrivals/min    |                    | - Radius = total trips  |
  | - per-station     |                    | - Color = dep/arr ratio |
  +-------------------+                    +-------------------------+
            ^
            |
  +-------------------+
  | Time Slider       |
  | -1 = all day      |
  | 0..1440 = minute  |
  | +/- 60 min window |
  +-------------------+
```

---

## Features

- **Interactive Mapbox map** -- pan, zoom, and explore stations across the Boston/Cambridge metro area
- **Proportional station circles** -- radius scales with total trip volume using a square-root scale for perceptual accuracy
- **Departure/arrival color encoding** -- steelblue indicates more departures, darkorange indicates more arrivals, blended via CSS `color-mix()` in OKLCH color space
- **Time-of-day filtering** -- a slider (0:00 to 23:59) filters trips within a +/- 60 minute window, revealing commute patterns, midday lulls, and evening flows
- **Bike lane overlays** -- Boston (2022) and Cambridge bike facility GeoJSON layers rendered on the map
- **Smooth transitions** -- circle radii animate on filter changes with 300ms CSS transitions
- **Hover tooltips** -- each station shows its name plus trip counts on hover

---

## How It Works

The visualization loads two data sources at runtime:

1. **Station metadata** -- Bluebikes station locations (lat/lon, name, ID) from the DSC 106 course data server
2. **Trip records** -- All Bluebikes trips from March 2024, parsed with departure and arrival timestamps

Trips are indexed into minute-resolution buckets (1,440 per day). When the time slider moves, the app filters trips within a 2-hour window around the selected minute, recomputes per-station departure and arrival counts, and updates circle sizes and colors accordingly.

The departure ratio (`departures / totalTraffic`) is quantized into three bins (0, 0.5, 1) and mapped to a CSS custom property `--departure-ratio`, which drives the `color-mix()` blend between departure blue and arrival orange.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Map rendering | Mapbox GL JS v2.15 |
| Data binding and DOM | D3.js v7 (rollups, scales, selections) |
| Color blending | CSS `color-mix()` in OKLCH via custom properties |
| Layout | Vanilla HTML + CSS (flexbox, viewport units) |
| Hosting | GitHub Pages (static, no build step) |

---

## Repository Structure

```
bikewatching/
  index.html        # Entry point -- map container, slider, legend
  map.js            # Core logic -- data loading, D3 bindng, Mapbox layers
  map.css           # Map and circle styling, legend, slider controls
  global.css        # Page-level typography and layout
  assets/
    favicon.svg     # Site icon
```

---

## Getting Started

No build tools required. The app runs as a static site with ES module imports from CDN.

```bash
# Clone the repo
git clone https://github.com/sohan-shingade/bikewatching.git
cd bikewatching

# Serve locally (any static server works)
python3 -m http.server 8000

# Open in browser
open http://localhost:8000
```

The Mapbox token is embedded for this project. For forked usage, replace `mapboxgl.accessToken` in `map.js` with your own token from [mapbox.com](https://account.mapbox.com/).

---

## Data Sources

| Dataset | Source | Coverage |
|---------|--------|----------|
| Bluebikes stations | [DSC 106 Lab Data](https://dsc106.com/labs/lab07/data/bluebikes-stations.json) | All Boston/Cambridge stations |
| Bluebikes trips | [DSC 106 Lab Data](https://dsc106.com/labs/lab07/data/bluebikes-traffic-2024-03.csv) | March 2024 |
| Boston bike lanes | [Boston Open Data](https://bostonopendata-boston.opendata.arcgis.com/) | 2022 network |
| Cambridge bike facilities | [Cambridge GIS](https://github.com/cambridgegis/cambridgegis_data) | Current network |

---

<p align="center">
  Built with D3.js and Mapbox GL JS for geospatial data visualization
</p>
