# Reach Observatory — essential services by car, Italian municipalities

Live: https://agapitosantangelo.github.io/reach/

Pick a municipality and drag a travel-time threshold: the hospitals (DEA I/II), upper-secondary
schools and Silver/Gold/Platinum railway stations within reach light up with their road routes,
and the panel counts them. The idle map shows the minutes by car to the nearest service of each
type for all 7,896 municipalities (ISTAT 2025). A chronotrains-style view of the three essential
services behind the Italian inner-areas policy (SNAI).

Single-file MapLibre GL app. `data/` holds only what the map shows: `meta.json` (per
municipality: name, province, region, town-hall coordinates, minutes to the nearest service,
SNAI hub and class), `points.json` (service points with **type and class only**, no names),
`comuni.geojson` (simplified boundaries) and `c/<istat>.json` (per municipality: up to eight
services per type within 120 minutes with minutes, km and a simplified polyline). Routes are
free-flow car times computed with OSRM on OpenStreetMap data; the reference values in the panel
come from the THEMIA WP2 research with Nicola Caravaggio (TomTom with traffic, October 2025).
The build pipeline is not published.

Licences: routes and times derived from © OpenStreetMap contributors (ODbL); hospitals: Ministero
della Salute (IODL 2.0); schools: MIM (CC BY); stations: RFI; SNAI classes: Dipartimento per le
Politiche di Coesione; ISTAT boundaries CC BY 4.0; basemap © OpenFreeMap / OpenMapTiles. Code: MIT.
