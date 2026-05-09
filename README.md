# Music Sphere — Standalone HTML

A single-file, zero-build-step companion to the live version at
**https://kierz.io/music-sphere/** — a cyberpunk 3D visualisation of 60
electronic music artists on a Fibonacci sphere with neon bloom and vignette
postprocessing.

## Usage

Open `index.html` directly in any modern browser that supports ES modules and
importmaps (Chrome 89+, Firefox 108+, Safari 16.4+).

Or serve it locally:

```bash
python3 -m http.server 8765
# then open http://localhost:8765/
```

## Features

- **60 electronic music artists** — positioned on a mathematically precise
  Fibonacci sphere
- **Bloom + Vignette postprocessing** — via `postprocessing` 6.36 matching the
  live React version on kierz.io
- **Animation modes** — Expand / Collapse, Pulse, Spiral, Wave (colour cycling)
- **Mouse interaction** — drag to rotate, scroll to zoom
- **Atmosphere effects** — toggleable starfield (300 stars) and laser beams
- **Neon palette** — cyberpunk cyan (#00d4ff) and hot pink (#ff006b)
- **Auto-rotation** when the mouse is idle

## Tech

- Three.js r160 (ESM via jsDelivr CDN)
- postprocessing 6.36 (ESM via jsDelivr CDN)
- No build step, no npm, no bundler — just one HTML file

## Credits

Built for **[kierz.io](https://kierz.io)** by Kieran Hartley. The live production
version uses React 19 + Astro 5 with the same postprocessing chain.
