# SeaWatch

SeaWatch is a responsive, keyless marine-conditions dashboard for fisherfolk, small-boat operators, and coastal trip planners in the Philippines.

## Question

How are local weather and sea conditions likely to change over the next 24–72 hours at a coastal location?

SeaWatch brings air temperature, wind, precipitation, wave height, wave period, and wave direction together. It is a forecast viewer, not a safety advisory.

## Locations

- Davao City
- Cebu City
- Manila Bay
- Puerto Princesa

## Data sources

Both APIs are free, browser-ready, and require no API key.

**Weather — Open-Meteo Forecast API**

- Endpoint: `https://api.open-meteo.com/v1/forecast`
- Example request: <https://api.open-meteo.com/v1/forecast?latitude=7.0731&longitude=125.6128&hourly=temperature_2m%2Cwind_speed_10m%2Cprecipitation&timezone=Asia%2FManila>
- Hourly arrays charted: `hourly.time`, `hourly.temperature_2m`, `hourly.wind_speed_10m`, `hourly.precipitation`
- Units returned: °C, km/h, mm

**Marine — Open-Meteo Marine API**

- Endpoint: `https://marine-api.open-meteo.com/v1/marine`
- Example request: <https://marine-api.open-meteo.com/v1/marine?latitude=7.0731&longitude=125.6128&hourly=wave_height%2Cwave_period%2Cwave_direction&timezone=Asia%2FManila>
- Hourly arrays charted: `hourly.time`, `hourly.wave_height`, `hourly.wave_period`, `hourly.wave_direction`
- Units returned: m, s, °

The example requests above were opened in a browser and returned the requested hourly arrays.

## Chart plan

| Chart | API data | Mark and attribute | Why |
| --- | --- | --- | --- |
| Air temperature | Weather `temperature_2m` | Line; time on x, temperature on y (°C) | Continuous measurements over time make a line useful for seeing warm and cool trends. |
| Wind speed | Weather `wind_speed_10m` | Line; time on x, wind speed on y (km/h) | A continuous time series makes changes in wind strength easy to compare by hour. |
| Precipitation | Weather `precipitation` | Bars; time on x, precipitation on y (mm) | Discrete hourly totals suit bars and make wet hours stand out. |
| Wave conditions | Marine `wave_height` and `wave_period` | Two lines; time on x, height (m) and period (s) on separate labeled y axes | Both continuous measures can be compared over time; separate axes preserve their different units and a legend identifies each series. |

Every chart includes its own title, readable local-time tick labels, labeled axes, and units. The two-series wave chart includes a legend.

## Data transformation and interactions

1. The location selector supplies latitude and longitude to `URLSearchParams`, which builds the weather and marine request URLs.
2. Both requests run together with `Promise.all`. Each response is checked for an HTTP error, the expected hourly arrays, and matching time/value-array lengths. A failed request produces one visible error message.
3. Weather and marine series are matched by their `Asia/Manila` hourly timestamps. Wave values without a matching timestamp are represented as gaps, not paired with the wrong hour.
4. The forecast selector filters the returned hourly series to the next 24, 48, or 72 hours, starting at the first forecast hour at or after the current Manila hour. The current-condition cards use that same hour.
5. Charts are destroyed before they are recreated with the selected location or forecast range. This prevents duplicate Chart.js instances when controls change.

## Run locally

Open `index.html` in a modern browser with an internet connection. The page loads Chart.js from jsDelivr and requests forecast data directly from Open-Meteo; no build step or API key is needed.

In VS Code, press **Ctrl+Shift+`** to open the workspace's **GitHub PowerShell** terminal at the project folder. Git for Windows is installed for the current Windows user, and the workspace profile adds its command path when the terminal starts. The local Git repository is initialized on `main`; add your GitHub remote and authenticate before publishing.

If an already-open PowerShell terminal still says `git` is not recognized, refresh that session's PATH with:

```powershell
$env:Path += ";$env:LOCALAPPDATA\Programs\Git\cmd"
```

Then verify with `git --version`. The repository is already initialized, so `git status` is the next check.

## Deployment and report

This project is a static site and can be deployed on Vercel by importing its public GitHub repository. Add the published Vercel URL here after deployment:

- Live app: **not deployed yet**
- Public GitHub repository: **not published yet** (local Git repository initialized on `main`)
- Filled report link (anyone with the link can view): **not shared yet**
- Video demo: **not recorded yet**

Use the [NLP Lab 1 report template](https://medina-comsci.netlify.app/templates/NLP_Lab1_Report_Template.docx) to submit the chart plan, checks, screenshots of the live dashboard, and your findings. A copy-ready [report draft](./REPORT_DRAFT.md) is included. Replace the status lines above with shareable links after publishing.
