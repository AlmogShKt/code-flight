# Flight Polygon Calculator — Implementation Plan

## Problem
Build a **single-file, client-side browser app** that lets a user upload an Excel file of authority area polygons, enter a 5-point flight polygon, and instantly see which areas the flight polygon intersects, is contained by, or touches — with an SVG visualization.

## Constraints
- **Single `index.html` file** — everything inline (HTML + CSS + JS)
- **No build step, no backend, no pre-installation** — runs on any modern browser as-is
- Libraries loaded via CDN: **SheetJS (xlsx)** for Excel parsing, **Turf.js** for geometry

## Data Format (from Excel)
| Column | Meaning |
|--------|---------|
| N | Northing coordinate |
| E | Easting coordinate |
| Area Name | Present only on the first row of each area block |

Rows without an Area Name belong to the previous area. Each area is a polygon of N/E points.

---

## Architecture

```
index.html (single file)
├── <style>        — all CSS inline
├── <body>         — 4 UI sections
│   ├── Section 1: Upload area file
│   ├── Section 2: Enter flight polygon (table + paste)
│   ├── Section 3: Results list (grouped by relation)
│   └── Section 4: SVG Visualizer
├── <script src="cdn/sheetjs">
├── <script src="cdn/turf">
└── <script>       — all app JS inline
    ├── parser.js logic     — Excel → AreaPolygon[]
    ├── input.js logic      — flight polygon form handling
    ├── geometry.js logic   — Turf.js comparisons
    ├── renderer.js logic   — SVG drawing
    └── app.js logic        — orchestration & validation
```

---

## Domain Model

```
AreaPolygon { name, points[{n, e}] }
FlightPolygon { points[{n, e}] }
MatchResult { areaName, relation: contains|within|intersects|touches|disjoint }
```

---

## Implementation Todos

### Phase 1 — MVP (current scope)

#### 1. `html-scaffold` — HTML/CSS page scaffold
Create the single `index.html` with:
- CDN script tags for SheetJS + Turf.js
- 4-section layout: Upload, Flight Input, Results, Visualizer
- Clean responsive CSS (inline `<style>`)
- Basic dark/light neutral theme

#### 2. `excel-parser` — Excel parsing logic
Implement the parser that:
- Reads uploaded `.xlsx` via SheetJS
- Detects column mapping (N, E, Area Name — or unnamed 3rd col)
- Groups rows into `AreaPolygon[]` using the "new name = new area" rule
- Auto-closes polygons (appends first point if last ≠ first)
- Validates: ≥3 unique points, no missing N/E, no duplicate areas
- Shows count: "X areas loaded" + any warnings

#### 3. `flight-input` — Flight polygon input form
Build input UI that supports:
- Manual table: 5 rows with N and E fields
- Paste mode: textarea accepting `N, E` per line
- "Close polygon" button (auto-appends first point)
- "Clear" button
- Validation: at least 3 unique points, numeric values

#### 4. `geometry-engine` — Geometry comparison engine
Using Turf.js:
- Convert all AreaPolygons + FlightPolygon to Turf polygon format (using E as lng, N as lat for Turf — flat plane assumption)
- For each area, compute relation to flight polygon:
  - `booleanContains(area, flight)` → "contains" (safe)
  - `booleanWithin(area, flight)` → "within" (flight covers area)
  - `booleanIntersects(area, flight)` → "intersects" (partial overlap)
  - `booleanOverlap` / edge check → "touches" (boundary only)
  - else → "disjoint" (no match)
- Return `MatchResult[]` sorted by severity

#### 5. `results-display` — Results list UI
Display results grouped by category:
- **Safe candidates** — area fully contains flight polygon
- **Needs coordination** — intersects / overlaps
- **Border-only contact** — touches edge only
- Show area name + relation type per match
- "No matches found" state

#### 6. `svg-renderer` — SVG polygon visualizer
Draw all polygons on an inline `<svg>`:
- Compute bounding box of all polygons for zoom-to-fit
- Transform E→X, N→Y (invert Y for screen coords)
- Draw authority areas in light gray with thin borders
- Highlight matched areas: green (contains), orange (intersects), yellow (touches)
- Draw flight polygon in blue with dashed border
- Hover tooltip showing area name
- Point number labels on flight polygon (1–5)

#### 7. `integration-validation` — Wire everything together & validate
- Connect upload → parse → display count
- Connect flight input → validate → run geometry → show results + draw SVG
- "Calculate" button triggers the full pipeline
- Edge case testing: empty file, bad coords, single-point areas, self-intersecting polygons
- Validation messages throughout ("No area file loaded", "Flight polygon must contain at least 3 unique points", etc.)

### Phase 2 — Enhancements (future)
- Paste coordinates from text
- Export result as text/JSON
- Click area to highlight in SVG
- Polygon stats (area size, bounding box, intersection count)

### Phase 3 — Advanced (future)
- Multiple flight polygons
- Import flight polygon from CSV/JSON
- Map projection support
- Geographic basemap overlay

---

## Key Decisions
- **Coordinate system**: All input in UTM WGS84 (N/E), auto-converted to Geographic (lat/lon) for Turf.js
- **UTM engine**: Pure JS Transverse Mercator implementation, embedded inline (no external dependency)
- **Turf.js**: Works with real lat/lon — `[p.e, p.n]` = `[lon, lat]` = correct GeoJSON format
- **Single file**: All CSS/JS inline in `index.html`, libraries embedded inline
