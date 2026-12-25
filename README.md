# Sky Journal

A small weather app that describes the sky instead of just labeling it.

Pulls live data from [Open-Meteo](https://open-meteo.com/) (no API key required),
draws a simple illustrated scene of current conditions (sun, moon, clouds, rain,
snow, storm), and pairs it with a short, varying line of mood-copy instead of a
generic "Rainy, 18°C."

<img width="550" height="883" alt="image" src="https://github.com/user-attachments/assets/55b627e1-bbc0-4738-aded-23273c3f9385" />


## Run it

Just open `index.html` in a browser. No build step, no dependencies, no server.

## How it works

- **Location**: uses the browser's geolocation API, falling back to a default city
  if permission is denied.
- **Weather**: fetched from Open-Meteo's `/v1/forecast` endpoint (current + 6-day daily).
- **Search**: Open-Meteo's geocoding API powers the place lookup with live suggestions.
- **Scene**: a small inline SVG generator maps the WMO weather code to a hand-drawn
  scene — sun/moon position, cloud cover, rain or snow, even a lightning bolt for storms.
- **Mood line**: each condition has a handful of short phrases; one is picked based
  on the current temperature and wind, so the same city can feel a little different
  from one visit to the next.

## Stack

Plain HTML/CSS/JS. No frameworks, no build tools — one file.
