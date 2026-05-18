# Lagos Sensor Coverage Map — Handoff

**Project path:** `/home/user/workspace/lagos-sensor-map`

## Files

| File         | Role                                                          |
|--------------|---------------------------------------------------------------|
| `index.html` | Full document shell, header, KPI bar, map container, panels, CDN includes (Leaflet 1.9.4, Satoshi via Fontshare). |
| `styles.css` | Nexus-aligned design tokens, responsive layout, panel styling, Leaflet control overrides. |
| `app.js`     | Embedded dataset (4 + 15 + 12 + 3), Leaflet init, 2 km coverage rings, connection lines, marker rendering with tooltips, structured site-detail panel. |

## Data preserved exactly

- **4 existing Loatsad sensors** (purple `#534AB7`)
- **15 new sensors to install** (green `#1D9E75`)
- **12 covered/dropped sites** — 7 covered, 5 dropped (`s: "dropped"` flag in source preserved)
- **3 unpowered outliers** (red `#A32D2D`)

All coordinates, site codes, addresses, coverage assignments, and distances are copied verbatim from `lagos_19_sensors_combined_coverage.html`. No labels altered.

## Design decisions

- **Palette:** Nexus warm-neutral surfaces (`#F7F6F2` / `#FBFBF9`) keep the map the visual focus; the five sensor-category colors were kept identical to the source so the legend reads the same.
- **Typography:** Satoshi (Fontshare) — distinctive, readable at small sizes, good tabular numerics for KPI values.
- **KPI bar:** Replaces the original cramped corner stats block with five separated KPI cards (Existing / New / Total / OAAN covered / Outliers). The "Total sensors = 19" card is inverted (dark) for emphasis.
- **Legend panel:** Top-left, glassmorphic surface, counts shown right-aligned, includes coverage-radius and connection-line entries.
- **Site-details panel:** Top-right (bottom on mobile). Replaces the original single-line text dump with a structured layout — site name, color-coded status tag, address / covers / covered-by / distance in a definition list, plus optional note for outliers.
- **Tile layer:** CARTO Voyager Light (`light_all`) — same as source, reliable public tiles, attribution displayed.
- **Coverage rings:** 2 km radius, dashed, light fill, non-interactive (don't intercept clicks).
- **Connection lines:** Light dashed `#888780` linking each covered/outlier site to the sensor that owns it (`covered.by` / `outliers.by` resolved against the sensor list).
- **Markers:** Circle markers with a white stroke so they stand out against the rings; tooltips on hover show the site code.
- **Responsive:** KPI bar wraps; map shell grows to `70vh` on tablets; legend hidden below 480 px to reserve room for the bottom-docked info panel.

## Display fixes vs. source

- Source had `crossorigin` integrity attributes on the Leaflet CDN that didn't match the hosted asset — removed (kept the same 1.9.4 CDN URLs).
- Markers were given a 2 px white stroke (source used colored stroke matching the fill) — improves contrast against coverage rings.
- Added `bindTooltip` so the site code shows on hover, in addition to the click-to-detail interaction.

## Follow-up conventions

- Static, self-contained — no build step. Open `index.html` directly or serve any static host.
- External deps: Leaflet 1.9.4 (cdnjs), Satoshi (api.fontshare.com), CARTO basemap tiles.
- To deploy: `deploy_website(project_path="/home/user/workspace/lagos-sensor-map")`.
- To add sensors: append to the relevant array in `app.js` — `loatsad`, `newS`, `covered`, or `outliers`. Coordinates use lat/lon, distances in meters. The KPI numbers in `index.html` are hardcoded; update them if counts change.
- The `covered.by` and `outliers.by` strings must `startsWith()` a known sensor `n` for the connection line to draw. Loatsad references in source data include the suffix "(Loatsad)" — connection-line resolution accepts this because of `startsWith`.

## QA performed

Playwright screenshots at 1366×820 (desktop) and 390×844 (mobile). All 34 interactive map elements load; tile fetch succeeds; no console errors; marker click renders structured site details with tag, address, distance.
