# Weather Forecasting Dashboard — Power BI

A single-page interactive dashboard built in Power BI that pulls live weather data from the [WeatherAPI.com](https://www.weatherapi.com/) API and visualizes current conditions, a 7-day forecast, and rain probability for Indian cities.

> **Note on this document:** this project was built ~10 months before this README was written and the original design notes weren't kept. The sections below describe what the dashboard actually shows and a reasonable reconstruction of how it was likely built. Anything I couldn't verify from the dashboard itself is flagged — fill those in from memory before publishing, or cut them if you can't recall.

## What it does

- Shows current weather for a selected city (default: Kolhapur) — temperature, condition, humidity, wind speed, visibility, precipitation, UV index, and pressure.
- Quick-switch cards to compare current temperature across cities (Kolhapur, Mumbai, Pune).
- 7-day forecast strip (day name + temperature).
- A forecast trend chart and a "Chance of Rain" bar chart by day.
- Sunrise time card.

## Data source

- **API:** [WeatherAPI.com](https://www.weatherapi.com/) — free tier REST API.
- **Auth:** API key passed as a query parameter on each request.
- **Endpoints likely used:** `current.json` (current conditions) and `forecast.json` (multi-day forecast, which also returns astronomy data like sunrise).

⚠️ **Fill in / verify:** confirm which exact endpoints you called, and how many forecast days you requested (`days=` parameter).

## How it was built (Power BI side)

1. **Get Data → Web** in Power BI Desktop, pointing to the WeatherAPI endpoint URL with the API key embedded in the query string.
2. Power Query (M) parses the returned JSON into tables — one for current conditions, one for the forecast day list.
3. JSON records were expanded into columns (temp_c, condition.text, humidity, wind_kph, etc.) using Power Query's "Expand Record/List" steps.
4. Visuals built on top: cards (current stats), a clustered/line chart (forecast trend), a bar chart (chance of rain), and slicer-style buttons for city switching.
5. Custom theme applied (dark background, orange accent) via Power BI's theme JSON or manual formatting per visual.

⚠️ **Fill in / verify:** whether the API key was hardcoded in the M query, stored as a Power BI parameter, or hidden another way. If it was hardcoded, don't screenshot/share the Power Query editor before publishing this repo.

## Known limitations

Being direct about this since it'll show immediately if you demo it:

- All 7 forecast day-cards show an identical **21.5°C**, and the trend chart plots a single flat point — this indicates the forecast loop/expansion wasn't correctly iterating over each day, so it's repeating one record instead of pulling day-by-day values.
- The "Chance of Rain" chart only has a bar for **Monday** — same underlying issue, the multi-day forecast data isn't being fully unpacked.
- No refresh schedule / gateway is documented — unclear if this was ever set up for scheduled refresh, or was a one-time manual pull.

If you plan to reuse or reference this project in an interview, be ready to explain this bug rather than let it surface as a surprise — "the forecast expansion had a bug I didn't get back to" is a fine, honest answer; claiming the dashboard was fully working is not, since the screenshot contradicts it.

## Tech stack

- Power BI Desktop
- Power Query (M) for API ingestion and JSON transformation
- WeatherAPI.com (REST/JSON)

## Setup (to reproduce)

1. Sign up at [weatherapi.com](https://www.weatherapi.com/) and get a free API key.
2. In Power BI Desktop: Home → Get Data → Web → paste the endpoint URL with your key.
3. Expand the returned JSON into tables via Power Query.
4. Build cards/charts against the expanded fields.
5. Fix the per-day expansion bug noted above before reusing this as a portfolio piece.

## Screenshot

See attached dashboard screenshot (Kolhapur weather view, dark theme).

![Weather Forecasting Dashboard](./ss.png)
