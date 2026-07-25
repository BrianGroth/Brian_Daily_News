# Brian Daily
https://briangroth.github.io/Brian_Daily_News/

A daily summary about topics that Brian Groth is interested in, presented as a mobile-first static newspaper for London events, AI and technology news.

Open `index.html` directly, or serve the folder with any static web server.

The issue archive is held in the `issues` object near the bottom of `index.html`. On the next update:

1. Move `yesterday` into `day-before`.
2. Move `today` into `yesterday`.
3. Replace `today` with the new five-story briefing.

The date navigation, responsive layout and accessible tab behaviour require no build step. `about.html` explains the project, while `resources.html` maintains the growing directory of sources used by published briefings.

`poi/` contains the integrated Nearby POI mobile web app. It defaults to the reader's current location, supports map panning and tap-to-inspect markers, and progressively combines OpenStreetMap, Wikipedia, Wikidata and Historic England results. It remains a standalone static PWA within the Brian Daily site. Whenever a cached POI shell file changes, bump `VERSION` in `poi/sw.js` so returning users receive the update.

See `DAILY_UPDATE_PROMPT.md` for the recurring-task rules covering the personal five-part issue structure, adjacent-day deduplication, London-only AI selection and source-directory maintenance.
