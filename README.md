# Southern Skies Weather

Mobile-first weather dashboard/PWA. Default location: Lake City, Florida.

## Included
- Current conditions, 24-hour hourly forecast, 10-day outlook, temperature trend and NWS alerts.
- Interactive RainViewer historical radar (available past frames, approximately two hours) with play/pause and a time slider.
- Future precipitation outlook by hour using Open-Meteo forecast data. This is a point forecast, **not future radar imagery**.
- Street, Esri satellite imagery, Esri topographic and CARTO dark basemaps.
- U.S. Drought Monitor local classification lookup and optional map overlay.
- Hunting and fishing weather outlooks using wind, pressure changes, temperature changes, precipitation, sunrise/sunset and moonrise/moonset/phase.
- Suggested dawn/dusk and lunar-transition activity windows.
- Irrigation estimate comparing recent rainfall with reference evapotranspiration (ET₀), with sandy/loam/clay and lawn/ornamental/garden settings.
- City/ZIP search, phone geolocation and PWA installation support.

## Data sources
- Forecast and astronomical data: [Open-Meteo](https://open-meteo.com/)
- Official alerts: [National Weather Service](https://www.weather.gov/)
- Historical radar: [RainViewer](https://www.rainviewer.com/)
- Map layers: [OpenStreetMap](https://www.openstreetmap.org/), [CARTO](https://carto.com/), and [Esri](https://www.esri.com/)
- Drought classification: [U.S. Drought Monitor](https://droughtmonitor.unl.edu/) via ArcGIS services

## Important limitations
- RainViewer's current public API provides past radar frames; future nowcast and satellite imagery are no longer included. The app therefore shows future precipitation as hourly forecast values rather than pretending it is radar.
- Hunting/fishing scores and activity windows are heuristic planning aids, not catch or wildlife predictions. They are not species-specific and do not replace local regulations, safety guidance or field conditions.
- Irrigation guidance is a weather water-balance estimate. ET₀ is reference-grass evapotranspiration, not a direct soil-moisture measurement; actual water needs depend on plant species, rooting depth, soil, shade, irrigation efficiency and local restrictions. Check soil moisture before watering.
- The U.S. Drought Monitor is a broad-area weekly classification, not a daily yard-level soil-moisture sensor.
- This prototype is not an emergency alerting service.

## Test and publish
Serve this folder over HTTP (service workers and geolocation require HTTPS or localhost), for example:

```bash
python -m http.server 8000
```

To publish, upload the contents of this folder to your Netlify site. For Android installation, open the published HTTPS URL in Chrome and choose **Add to Home screen** or **Install app**.


Tide forecasts: NOAA CO-OPS predictions for Steinhatchee River entrance (8727695) and Suwannee, Salt Creek (8727577). NOAA subordinate stations provide high/low predictions; the 24-hour curve between extrema is a visual interpolation. Tide predictions are astronomical and not navigation guidance.
