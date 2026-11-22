# Sat Track

Track satellites in the sky from where you are standing. A single-page web app, no build step.

- **Sky map:** satellites above your horizon right now. Amber = sunlit (visible if your sky is dark), grey = in Earth's shadow, violet = geostationary (TV, radio, telecom; too faint for the naked eye).
- **Passes:** upcoming passes for the next 12–48 hours, flagged visible when the satellite is sunlit and the sun is at least 6° below your horizon.
- **Camera view:** point your phone at the sky and satellites are labeled where they are. Uses the camera, compass and device orientation. On a computer, drag to look around.
- **Setup:** your location (GPS, city list or coordinates) and satellite groups from [CelesTrak](https://celestrak.org/NORAD/elements/): stations, brightest, Starlink, GPS, weather, geostationary, military (public catalog only).

Classified satellites are not in official catalogs, so they are not shown.

## Run it

Open `index.html` over HTTPS (for example GitHub Pages). Location, camera and compass need a secure page. Orbits are computed with [satellite.js](https://github.com/shashwatak/satellite-js) 5.0.0, loaded from jsDelivr. Orbit data is cached in the browser for 2 hours.
