# carlosmartinez93.github.io

My data portfolio: three case studies on public data, from raw source to recommendation.

**Live:** https://carlosmartinez93.github.io

| Case | Data | Repository |
|---|---|---|
| Fuel prices in Brazil | ANP weekly survey | [fuel-weather-ELT](https://github.com/carlosMartinez93/Fuel_Weather_ELT) |
| Electricity cost in Brazil | ONS open data | [ons-energy-pipeline](https://github.com/carlosMartinez93/ons-energy-pipeline) |
| New York yellow taxis | NYC TLC trip records | [nyc-taxi-analytics](https://github.com/carlosMartinez93/nyc-taxi-analytics) |

The site is a single `index.html` with no build step. Fuel prices load from the JSON published by the Fuel_Weather_ELT pipeline. If that request fails, the page shows a saved copy from the week of Dec 14, 2026.
