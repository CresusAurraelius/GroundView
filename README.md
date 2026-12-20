# Ground View

[Open Ground View](https://cresusaurraelius.github.io/GroundView/)

Explore trail and canyon conditions from ground-level photos. Paste a latitude and longitude, choose a radius and observation dates, then select **Find photos**. Use the map to move the search, inspect nearby photos, or switch between topo and satellite views.

- **Mapped photos** combines public iNaturalist and GLOBE observations. Elevation estimates come from Open-Meteo. The map uses Leaflet, USGS and Esri.
- **Web & social** uses Photon and OpenStreetMap place names to build searches. Paste public links or copied results for review.
- **AllTrails** includes a dated Ghost Ranch directory and targeted web searches for other areas. Open a trail’s photo gallery and choose **Latest** when available.

Photo dates, locations and terrain can be uncertain. The map imagery and trail descriptions may be old. Check local reports, weather and access before making travel decisions.

## Privacy and keys

The browser requests data from the providers directly. Coordinates, dates and map areas can be visible to those providers. Use a nearby landmark for sensitive locations. The app clears imported results and notes when the page reloads.

The optional Serper search sends a visitor-supplied key directly to Serper and can use paid credits. Never commit a key to this public repository.

## Hosting

This is a static site. Open `index.html` in a modern browser with an internet connection to test it locally. No build step is required.

GitHub Pages publishes the root of the `gh-pages` branch. After committing and testing changes on `main`, run `git push origin main:gh-pages` to publish that version. Check [Actions](https://github.com/CresusAurraelius/GroundView/actions) for the deployment status.

Leaflet 1.9.4 is bundled with its BSD license in index.html. Photos belong to their respective contributors and remain subject to each source’s terms and licenses.
