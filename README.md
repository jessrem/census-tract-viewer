https://jessrem.github.io/housing-research-monitor/

# census-tract-viewer
Google Satellite and Street map viewer for Census Tracts by GeoID


# Census Tract Map & Street View

A tiny static web tool: type an 11-digit Census tract GEOID and see its boundary on a
map (street or satellite), with one-click links into Google Maps / Street View.

**No API key and no build step.** It's three files:

- `index.html` — the app
- `tract_coords.js` — every 2024 Census tract's internal-point coordinate (baked in, ~3 MB)
- `README.md` — this file

Boundaries are fetched live from the U.S. Census TIGERweb service; basemap tiles come from
Esri; Street View opens in Google Maps in a new tab. All over HTTPS, all keyless.
