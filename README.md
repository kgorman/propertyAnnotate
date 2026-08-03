# propertyAnnotate

A single-page web app for marking up any property from an address. Type an address, it flies to the property on satellite imagery, fades the imagery so your markups pop, and lets you draw balloons, boxes, areas, lines, arrows, pins, and text notes in color-coded categories (Lighting, Lawn, Project, HOA, Note). Built to communicate anything about a property to a contractor, an HOA, a family member, whoever.

## Use it

Open `index.html` in a browser. No build step, no server required.

- **Locate** — enter an address to jump to the property at max zoom.
- **Fade** — desaturate the satellite imagery so annotations stand out.
- **Draw** — Balloon (circle), Box, Area, Line, Arrow, Pin, Text.
- **Color** — pick a category before drawing to color-code it.
- **Arrange** — Move, Select & Resize, Rotate, Delete; Done exits any tool.
- **Save / Print** — export a clean, shareable image (UI hidden).

## How it's built

- Plain HTML/CSS/JS, no framework.
- [Leaflet](https://leafletjs.com/) for the map, [Leaflet-Geoman](https://geoman.io/) for drawing/editing, [leaflet-polylinedecorator](https://github.com/bbecquet/Leaflet.PolylineDecorator) for arrowheads (all via CDN).
- **Esri World Imagery** satellite tiles and **Esri** geocoding — free, no API key. Requires internet at runtime.
- To use Google imagery instead, swap the tile layer and geocoder for the Google Maps APIs (needs a paid Maps API key).
