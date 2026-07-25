# Nearby Explorer

**Live: <https://briangroth.github.io/POI/>**

What is historically interesting within walking distance of where you are standing right now — blue plaques, listed buildings, monuments and the stories attached to them.

Built for walking around London. Standing on Broadwick Street in Soho it will tell you that the Broad Street cholera pump is 35 m south, that Charles Bridgeman the landscape gardener lived at the house in front of you between 1723 and 1738, and that the pub on the corner is Grade II listed — with a map, centred on you, showing exactly where each one is.

<img src="icons/icon-192.png" width="72" alt="">

## Running it

Any static file server will do — but it must be `http://localhost` or `https://`, because geolocation and service workers are unavailable on `file://`.

```bash
npm run serve
```

Then open <http://localhost:8080>. On a phone, use **Add to Home Screen** to install it.

## Tests

```bash
npm test
```

19 tests, no dependencies, covering the pure logic: geodesics, distance formatting, cache tiling, OSM tag mapping and cross-source merging. Network layers and the map are exercised manually in-browser against live APIs — see [PRD.md](PRD.md#9-testing).

## Deploying

Push to GitHub and enable Pages. There is no build step — no bundler, no framework, no dependencies, just native ES modules served as static files.

⚠️ **Bump `VERSION` in [sw.js](sw.js) whenever you change the HTML, CSS or JS.** The app shell is served cache-first, so without a version bump anyone who has already opened the app keeps the old files and your change reaches nobody.

## Data sources

| Source | Provides | Licence |
|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org) via [Overpass](https://overpass-api.de) | Plaques, monuments, museums, parks — with inscriptions | ODbL |
| [Wikipedia GeoSearch](https://www.mediawiki.org/wiki/Extension:GeoData) | Historical events and places with no map object | CC BY-SA |
| [Wikidata](https://www.wikidata.org) | Descriptions, portraits, article links | CC0 |
| [Historic England](https://opendata-historicengland.hub.arcgis.com/) | Every listed building in England | OGL v3 |

All four are free, keyless and queried directly from the browser. There is no backend, no account, no analytics and no tracking; your location is sent only to those four APIs and never stored anywhere but your own device.

The map itself uses [OpenStreetMap tiles](https://www.openstreetmap.org/copyright) rendered by [Leaflet](https://leafletjs.com) (vendored, not CDN-loaded, so it still works offline from the service worker cache).

## Documentation

[PRD.md](PRD.md) covers the product goals, architecture, data-source rationale and the full v1 → v3 change history.
