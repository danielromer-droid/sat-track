# Sat Track

Track real satellites orbiting Earth in 3D and in the sky above you. A single-page web app, no build step.

- **3D Globe:** interactive full-screen Earth with real-time day/night solar terminator, NASA Blue Marble & Black Marble city lights, and satellites moving smoothly at real speed across true altitudes (LEO, MEO, GEO, and HEO). Click any satellite to see its 3D orbital path, ground visibility footprint, identification (NORAD & COSPAR IDs), mission/work, country of origin, launch details, live altitude, and real orbital speed. Includes time-warp controls (`1× Live` up to `300×`), search, mission layer toggles, and camera follow mode.
- **Sky map:** satellites above your horizon right now. Gold = sunlit (visible if your sky is dark), slate = in Earth's shadow, rose = geostationary (TV, radio, telecom; too faint for the naked eye).
- **Passes:** upcoming passes for the next 12–48 hours, flagged visible when the satellite is sunlit and the sun is at least 6° below your horizon.
- **Camera view:** point your phone at the sky and satellites are labeled where they are. Uses the camera, compass and device orientation. On a computer, drag to look around.
- **Setup:** your location (GPS, city list or coordinates) and satellite groups from [CelesTrak](https://celestrak.org/NORAD/elements/): stations, brightest, weather, GPS, Galileo, geostationary, Starlink, military (public catalog only).

Classified satellites are not in official catalogs, so they are not shown.

## Run it

Open `index.html` over HTTPS (for example GitHub Pages). Location, camera and compass need a secure page. Orbits are computed with [satellite.js](https://github.com/shashwatak/satellite-js) 5.0.0 and rendered with Three.js 0.169.0, both loaded from jsDelivr. Orbit data is cached in the browser for 2 hours, and on-demand SATCAT metadata is cached locally for 30 days.
