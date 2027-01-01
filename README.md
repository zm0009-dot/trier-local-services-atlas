# Trier Local Services Atlas

Interactive map showing how well pharmacies, doctors' practices and supermarkets can be reached in the districts of Trier, Germany. Available in English and German.

![Map of Trier: share of each district's area within 500 m of a pharmacy](preview.png)

## View the map

1. Download [`index.html`](https://github.com/zm0009-dot/trier-local-services-atlas/releases/latest/download/index.html).
2. Open the downloaded file in your browser by double-clicking it.

No installation or internet connection is needed. The file contains all data and does not load anything from external servers.

## Question

What share of each district's area lies within 500 metres of the nearest pharmacy, doctor's practice or supermarket?

## Method

1. **Data collection:** District boundaries and facility locations are retrieved from OpenStreetMap with R via the Overpass API.
2. **Spatial analysis:** PostGIS creates a 500-metre buffer around each location, merges the buffers within each category and intersects them with the district areas.
3. **Visualisation:** The results are exported as GeoJSON and embedded in a single HTML file with an interactive choropleth map.

## Tools

- **Data processing:** R (`httr`, `jsonlite`, `dplyr`, `DBI`, `RPostgres`)
- **Spatial database:** PostgreSQL with PostGIS
- **Map:** HTML, CSS, JavaScript and SVG, without external libraries
- **Development environment:** Nix with the R package `rix`

## Limitations

- Distances are measured as a straight line. Actual walking distances may be longer.
- Coverage refers to area, not population. Districts with large forests or fields therefore tend to score lower.
- Facilities may be missing or outdated in OpenStreetMap.

## Data and licence

Data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Retrieved in December 2026. The names of doctors' practices have been removed.
