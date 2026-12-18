# Surf dashboard

A single-page surf report for breaks from the Gaviota coast to Rincon: El Capitan, Sands (Devereux), Campus Point, Leadbetter, Hammond's and Rincon.

It loads live data in the browser each time it opens:

- Swell, wind, water temperature, sunrise and sunset from [Open-Meteo](https://open-meteo.com/) (marine and forecast APIs, no key).
- Tide predictions and harbor water temperature from NOAA CO-OPS station 9411340, Santa Barbara.

Ratings are a simple estimate: swell size adjusted for each break's exposure and the swell period, scaled by wind (offshore vs onshore for the break's facing) and the break's preferred tide. Breaks, coordinates and preferences are in the `BREAKS` array near the top of the script in `index.html`.

Served with GitHub Pages from the `main` branch.
