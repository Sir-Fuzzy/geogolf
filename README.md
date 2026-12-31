# GeoGolf

A lightweight, single-file map-guessing game with golf scoring (lower is better), powered by [MapLibre GL JS](https://maplibre.org/), [OpenFreeMap](https://openfreemap.org/), [Esri World Imagery](https://www.esri.com/), [world-atlas](https://github.com/topojson/world-atlas), [us-atlas](https://github.com/topojson/us-atlas), and [Natural Earth](https://www.naturalearthdata.com/) populated places.

## Features
- **Modes**: World + US States (~2% US states, 50 states, no DC), World Countries Only, US States Only, and per-continent modes (Africa, Asia, Europe, North America, South America, Oceania).
- **Difficulties**: Easy (large city), Medium (4–12 mi outside a populated area), and Hard (uniformly anywhere on land).
- **Golf scoring**: First 15 mi of panning free (`+1 pt` per 15 mi after), escalating zoom-out costs (with country/state labels hidden during active play), `+2 pts` per Normal ↔ Satellite switch, `+1 pt` correct narrowing guess, `+3 pts` wrong guess, `+0 pts` exact match, and `max(60, score + 15)` Give Up floor.
- **Shared-Seed Challenges**: Generate or join deterministic 3, 5, 9, or 18-hole codes (or `#challenge=<CODE>` links) and copy your spoiler-free total score.
- **Reference Atlas & World Passport**: Outlines-and-names-only reference map with confirmed/ruled-out highlighting, guess history, persistent per-mode/difficulty stats, and a stampable World Passport.
- **Theme & Extras**: Light/Dark toggle (click the green dot by **GeoGolf**), Google-Maps-style POIs, flags & Wikipedia links on reveal, Street View links in Easy mode, pan trails, golf flag win pin, caddie quips, and hidden Easter eggs.

## Hosting on GitHub Pages
This is a zero-build static site — `index.html` is completely self-contained and loads map tiles and boundary datasets from public CORS-enabled CDNs. Enable **Settings → Pages → Deploy from a branch → `main` / `(root)`** to publish it directly.
