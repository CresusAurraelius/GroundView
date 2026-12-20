# Ground View

[Open Ground View](https://cresusaurraelius.github.io/GroundView/)

Explore trail and canyon conditions from ground-level photos, satellite imagery and weather. Paste a latitude and longitude, choose a radius and observation dates, then select **Find photos**. Use **Search here** to move the search to the map center.

## Satellite imagery and weather

The two dated map layers work without a subscription or API key. Both open at Ghost Ranch with a 30-day search by default.

- [Daily](https://cresusaurraelius.github.io/GroundView/#daily) uses [NASA GIBS](https://www.earthdata.nasa.gov/data/tools/gibs) mosaics for regional context at roughly 250–375 m. Auto checks NOAA-21, NOAA-20 and Aqua for a nonblank image at your search point. If the end date is unavailable it can check the previous day within your range. The date picker shows the displayed UTC day. A cloudy pass still counts as an image.
- [Sentinel-2](https://cresusaurraelius.github.io/GroundView/#sentinel-2) uses [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/sentinel-2-l2a) for up to 80 recent Copernicus Level-2A scenes over the search point. Choose by acquisition time and whole-scene cloud percentage. True color has 10 m pixels. The nominal revisit interval is about five days. Clouds and processing delays can make the most recent usable scene older. **Search 60 days** extends short satellite searches back from the end date without changing photo filters.
- Turn on **Snow colors** to display infrared composites. Snow often appears cyan, and clouds can look similar. The Sentinel-2 composite uses B12, B8A and B03 at 20 m. Toggle **Pins & area** off to inspect terrain. A gap in the dated imagery leaves the background visible. **Aerial** is an undated reference map.
- Open the **Freeze & thaw** panel for [Open-Meteo](https://open-meteo.com/) model estimates for the previous seven days and a forecast for today and the next three days. This panel always uses current local dates at the search point, independent of the imagery dates. Orange marks days spanning freezing. Snowfall is in inches per day and precipitation is liquid equivalent.

## Ground reports

- **Mapped photos** combines public iNaturalist and GLOBE observations. Elevation estimates come from Open-Meteo. The map uses Leaflet, USGS and Esri.
- **Web & social** uses Photon and OpenStreetMap place names to build searches. Paste public links or copied results for review.
- **AllTrails** includes a dated Ghost Ranch directory and targeted web searches for other areas. Open a trail’s photo gallery and choose **Latest** when available.

Photo dates, locations and terrain can be uncertain. Even a clear pass can miss snow, ice or mud in shadow or under trees. Check local reports, weather and access before making travel decisions.

## Privacy and keys

The browser requests data from the providers directly. Coordinates, dates and map areas can be visible to those providers. Use a nearby landmark for sensitive locations. The app clears imported results and notes when the page reloads.

The optional Serper search sends a visitor-supplied key directly to Serper and can use paid credits. Never commit a key to this public repository.

## Hosting

This is a static site. Open `index.html` in a modern browser with an internet connection to test it locally. No build step is required.

GitHub Pages publishes the root of the `gh-pages` branch. After committing and testing changes on `main`, run `git push origin main:gh-pages` to publish that version. Check [Actions](https://github.com/CresusAurraelius/GroundView/actions) for the deployment status.

Leaflet 1.9.4 is bundled with its BSD license in index.html. Photos belong to their respective contributors and remain subject to each source’s terms and licenses.
