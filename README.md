# Peak Forecast

**[Open the live forecast →](https://kazkiguchi.github.io/peak-forecast/)**

Mountain weather for Colorado: 21 ski areas, all 58 14ers and 65 popular 13ers. Each spot is forecast at three elevations (summit, mid-mountain and base or trailhead), because the top of a mountain and its parking lot rarely share the same weather.

![Summit Window for Quandary Peak: a Marginal verdict for wind chill, an hour-by-hour table, a suggested start time and the avalanche danger](images/summit-window.webp)

## What it answers

**Should I hike today, and when do I start?** *Summit Window* gives any 14er or 13er a go or no-go verdict, a trailhead start time and a turnaround time. It weighs thunderstorm timing, summit wind and wind chill, new snow, daylight and CAIC avalanche danger.

**Where is the snow?** *Ski Season* ranks all 21 resorts by forecast snow, next to the snowpack measured at nearby SNOTEL stations. It also charts the season so far against last season and the 30-year median.

![Ski Season: resorts ranked by forecast snow, with measured depth and snowpack](images/ski-season.webp)

**What will it be like up there?** *Forecast* shows snow, temperature, wind and humidity by elevation, with a text summary or picture to send to friends.

![Forecast for Breckenridge at three elevations, with a map of nearby peaks and snow stations](images/forecast.webp)

## How it works

- **Six models, one number.** Each forecast is the median of NOAA HRRR, the NWS National Blend, GFS, ECMWF IFS, DWD ICON and CMC GEM, through [Open-Meteo](https://open-meteo.com). The spread between models is shown as the range, so you can see when they disagree.
- **The official forecast beside it.** Gridded forecast, text and active alerts from the [National Weather Service](https://api.weather.gov).
- **Measured snow, not only modeled.** Snow depth and water content from the nearest USDA SNOTEL stations, compared with the 1991–2020 median.
- **Checked elevations.** Summit coordinates were checked against the USGS 3DEP 10 m elevation model.
- **One file.** Everything runs in the browser from `index.html`, with no server and no API keys.

To run it yourself, download the repository and run `python3 -m http.server`, then open http://localhost:8000.

## Safety

Forecasts are guidance, not guarantees. Before you travel in the backcountry, check [CAIC](https://avalanche.state.co.us).

Made by [Kazuya Kiguchi](https://kazkiguchi.com).
