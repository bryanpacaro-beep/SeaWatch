# SeaWatch — NLP Lab 1 report draft

Copy this content into the provided Word/Google Docs report template. The project is locally verified, but the live deployment, public repository, screenshots saved into the report, and shareable report link are still pending.

## App and question

**App name:** SeaWatch  
**Who is it for?** Fisherfolk, small-boat operators, and coastal trip planners.  
**Places covered:** Davao City, Cebu City, Manila Bay, and Puerto Princesa, Philippines.  
**Question:** How are local weather and sea conditions likely to change over the next 24–72 hours at a coastal location?

## APIs

**API 1 — Open-Meteo Forecast API**  
Endpoint: `https://api.open-meteo.com/v1/forecast`  
Example: <https://api.open-meteo.com/v1/forecast?latitude=7.0731&longitude=125.6128&hourly=temperature_2m%2Cwind_speed_10m%2Cprecipitation&timezone=Asia%2FManila>  
Arrays used: `hourly.time`, `hourly.temperature_2m`, `hourly.wind_speed_10m`, `hourly.precipitation`.

**API 2 — Open-Meteo Marine API**  
Endpoint: `https://marine-api.open-meteo.com/v1/marine`  
Example: <https://marine-api.open-meteo.com/v1/marine?latitude=7.0731&longitude=125.6128&hourly=wave_height%2Cwave_period%2Cwave_direction&timezone=Asia%2FManila>  
Arrays used: `hourly.time`, `hourly.wave_height`, `hourly.wave_period`, `hourly.wave_direction`.

Both URLs were opened in a browser and returned the requested hourly arrays and units. Neither API requires a key, and no API key is present in the front end.

## Chart plan

| Chart | Fields and units | Chart type and visual channels | Reason |
| --- | --- | --- | --- |
| Air temperature | `temperature_2m` (°C) | Line; hourly time on x, temperature on y | Temperature is continuous, so a line communicates how it changes over time. |
| Wind speed | `wind_speed_10m` (km/h) | Line; hourly time on x, wind speed on y | A continuous line makes the hourly changes in wind strength easy to compare. |
| Precipitation | `precipitation` (mm) | Bars; hourly time on x, precipitation on y | Hourly totals are discrete intervals; bar height makes wet hours visible. |
| Wave conditions | `wave_height` (m) and `wave_period` (s) | Two lines; hourly time on x; height and period on separate labeled y axes | Both measures vary continuously. Separate axes retain their different units and a legend distinguishes the series. |

Each chart has its own title, local-time x-axis labels, and labeled y-axis with units. The two-series wave chart has a Chart.js legend.

## Data transformation and interactivity

- The selected place provides latitude and longitude; `URLSearchParams` builds both request URLs.
- Weather and marine requests run concurrently with `Promise.all`. Non-success HTTP responses, missing arrays, and mismatched array lengths are rejected and shown as one visible error message.
- Marine observations are aligned to weather timestamps in `Asia/Manila`. Missing matching hours appear as gaps rather than misleading pairings.
- The 24/48/72-hour selector starts at the first forecast hour at or after the current Manila hour and filters each series to the selected horizon.
- Changing the place requests fresh data. Changing either selector destroys and recreates the four Chart.js instances before redrawing.

## Checks and findings

- Opened both API example URLs in a browser and confirmed the requested hourly arrays and units were present.
- Loaded the dashboard with live Davao forecasts; all four charts rendered and the current-condition cards populated.
- Changed the location to Cebu City and the forecast horizon to 72 hours; all four charts redrew with 72 hourly values. Instrumentation confirmed charts were destroyed before recreation.
- Simulated a failed marine request; the dashboard displayed one clear error and then recovered when reloaded.
- Checked the mobile layout at 390 px: all four charts remained visible and the document had no horizontal overflow.
- Browser page-error checks during normal loading and selector changes found no JavaScript errors.
- Installed Git for Windows for the current Windows user and initialized the local project repository on `main`.
- Example Davao reading at 15:00 Asia/Manila on 2 December 2026: 26.9 °C, 14.2 km/h wind, 0.9 mm precipitation, and 0.12 m waves with a 4.7 s period from 124° (SE). These are forecast values observed during testing, not an advisory.

## Screenshots to add to the report template

1. **Desktop:** capture the loaded dashboard showing both current-condition cards and the four charts.
2. **Mobile:** capture the dashboard at phone width, with the location and forecast selectors visible.

## Submission links

- **Live Vercel app:** pending deployment.
- **Public GitHub repository:** pending publication.
- **Filled report link (anyone with the link can view):** pending; paste this draft into the provided template and share it.
- **2–3 minute video demo:** pending recording.

## Limitations

The app and local Git repository are verified but have not been published. No GitHub remote/repository or Vercel destination/account was provided. The public links and report screenshots must be added after publication.
