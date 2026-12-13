# Chennai Weather — 30-Day View

A responsive, single-page weather dashboard for Chennai, Tamil Nadu, India.

## Features
- Current weather: temperature, condition, feels-like temperature, humidity and wind speed.
- Daily forecast cards with high/low temperatures and precipitation probability.
- 30-day date planner.
- Temperature trend chart for the available forecast period.
- Refresh button and automatic fetch on page load.
- Celsius, km/h and Asia/Kolkata timezone.
- Responsive desktop and mobile layout.

## Forecast limitation (important)
This project uses the Open-Meteo Forecast API. Its standard forecast endpoint supports up to 16 forecast days. The application displays those live forecast days and labels the remaining dates (days 17–30) as unavailable for daily forecasts. It deliberately does not fabricate weather values for those dates. The forecast range may vary if the provider returns fewer days.

## Project structure
There are no subdirectories. Keep both files in the repository root:

- `index.html` — complete application (HTML, CSS and JavaScript)
- `README.md` — this guide

## Run locally
Open `index.html` in a modern browser with an internet connection.

## Deploy with GitHub and Vercel
1. Create a new GitHub repository.
2. Extract this ZIP file.
3. Upload `index.html` and `README.md` directly into the repository root (not inside another folder).
4. In Vercel, select **Add New → Project** and import the GitHub repository.
5. Select **Other** as the Framework Preset.
6. Leave Build Command and Install Command blank. Leave Output Directory blank (or use `.` if Vercel requires a value).
7. Deploy.

No API key, build step, package installation, environment variables or server-side code is required for this public non-commercial Open-Meteo endpoint.

## Data source
Open-Meteo: https://open-meteo.com/
Forecast API documentation: https://open-meteo.com/en/docs

Please check official IMD weather warnings and advisories for severe weather and cyclone alerts. This dashboard is an informational planning aid, not an emergency warning service.
