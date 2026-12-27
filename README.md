# Weather Pal — Releases

Installable APKs for **Weather Pal**, a fast, friendly weather app for **Android 16+** that averages up to eight independent forecasts (with per-source switches) and lets you shape the home screen, add widgets and control every notification.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/WeatherPal-Releases/releases/latest](https://github.com/DalePetzerDev/WeatherPal-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/WeatherPal-Releases/releases](https://github.com/DalePetzerDev/WeatherPal-Releases/releases)

## Current build — v2.2.2

| | |
| --- | --- |
| File | `WeatherPal-2.2.2.apk` |
| Size | 3.38 MB (3,548,960 bytes) |
| SHA-256 | `780D8248FB77338AC3ED63D8F1EC4D5A8970A6011A35A68CCDAD486F6543DF4C` |
| Package | `com.weatherpal.app` |
| Version | 2.2.2 (versionCode 13) |
| Android | 16+ (minSdk 36, targetSdk 36) |
| Build type | Release-signed, R8-optimized |
| Signing certificate SHA-256 | `ee4f394c15b8bad0b48629777740641e9becd2e123f916a52087cbb535d0f31d` |

### Install

**On a phone**

1. Open the [latest release page](https://github.com/DalePetzerDev/WeatherPal-Releases/releases/latest) on an Android 16+ device.
2. Download `WeatherPal-2.2.2.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open the app.

**With adb**

```powershell
adb install -r WeatherPal-2.2.2.apk
```

Verify the download:

```powershell
Get-FileHash .\WeatherPal-2.2.2.apk -Algorithm SHA256
```

The hash should match the SHA-256 above.

## In-app updates + update notification

Weather Pal checks this repository for a newer release **in the background (hourly, plus with every 30-minute widget refresh while a widget is placed)** and **every time you open the app**. It shows an update prompt automatically and posts **one push notification** for that release version — even if you haven't opened the app since the release went live.

- **Update now** downloads the APK inside the app, verifies it (SHA-256 when GitHub provides a digest, plus package name, signing key and a higher version code), then hands it to Android's installer. The APK installs **in place**, keeping your places, home layout, alert settings and widgets.
- **Later** hides the prompt and clears the update alert for the current session; the next time you open the app it asks again (without sending a second notification for the same version).
- **One alert per release version:** the **App updates** notification appears once for a new version and is never repeated when reopening for the same version. A later release notifies once again. Tapping the notification opens the app and the update prompt.
- The first update asks you to allow **Install unknown apps** for Weather Pal once; Weather Pal opens that setting for you. Android's installer always shows the final confirmation.
- If notifications aren't allowed when the first update is found, Weather Pal asks once for notification permission while the prompt is showing. If allowed, the single alert posts immediately; declined means no update alert, but the in-app prompt still works.
- The **Check for an update now** button under **Customize → App updates** is only an optional fallback.

## What's in v2.2.2

- **Per-day fishing info moved below the weather on Day detail** — when you open a day, the **Tides & fishing** card now appears *after* all the weather information (summary, temperature/rain/wind timelines, sun & daylight and the hour-by-hour list), just before the footer. All per-day fishing/tide content is unchanged; only its position moved so the weather forecast comes first.
- **Everything from v2.2.1:**

- **Per-day fishing & tide info on Day detail** — tap any day in the 7-day outlook and its Day detail screen includes a **Tides & fishing** card for that exact date:
  - that day's moon phase/illumination, moonrise/moonset, moon overhead/underfoot and all major/minor/dawn/dusk windows with time ranges;
  - that day's fishing outlook score (Excellent / Good / Fair / Poor) with contributing factors;
  - that day's daytime wind (average, gusts, direction), midday pressure + trend, rain chance/expected mm and cloud cover;
  - that day's tides (full-day tide curve plus that date's high/low times and heights) and daily sea conditions (wave avg/max + period/direction, swell, wind waves, sea-surface temperature, current) for coastal places.
- **7-day fishing outlook strip** in the Home “Tides & fishing” card — each day's label and score; tap a day to jump to its Day detail fishing report.
- **Day detail sunrise/sunset now matches the selected day** instead of always using today's times.
**Everything from v2.2.0:**

- **New “Tides & fishing” Home section** (visible by default; reorder or hide it in Customize):
  - **Solunar fishing times worldwide:** moon phase and illumination, next moonrise/moonset, moon overhead/underfoot, major (±1 h) and minor (±30 min) feeding windows, plus dawn/dusk bite windows; a **Best fishing times** list for the next 48 hours with the active/next window highlighted and a solunar day rating.
  - **Tides (coastal places):** next high and low tide with times and heights, rising/falling state, a 24-hour tide curve and the next four tides, from the Open-Meteo Marine API (nearest sea grid point, global).
  - **Sea conditions:** wave height/period/direction, swell, wind waves, sea-surface temperature and ocean current.
  - **Fishing conditions & outlook:** wind, gusts, pressure and 6-hour pressure trend, rain chance, cloud cover and a transparent heuristic fishing score (Excellent / Good / Fair / Poor) with contributing factors listed. Works everywhere via solunar + weather; tides/sea data appear automatically only where the marine model has nearby coastal data.
  - Tides and sea values are approximate model estimates relative to mean sea level — **not for navigation**; solunar windows are traditional guides, not guarantees.
**Everything from v2.1.0:**

- **Suburb-level places, anywhere in the world** — search and reverse geocoding now use Photon (OpenStreetMap), so suburbs, neighbourhoods and localities like **Cambridge, East London** or **Cosy Corner** are found and named correctly, with results biased toward your active area. City-only matching is gone; Open-Meteo geocoding remains as a fallback.
- **Automatic hourly current-location tracking** — the **Use my current location** place follows your exact coordinates. An hourly background worker checks your position: moving more than 250 m moves the forecast coordinates; moving more than 750 m (for example from Cambridge to Cosy Corner) re-looks-up the place name and fetches weather for the new spot. Widgets, alerts and daily outlook also resolve the current location before fetching.
- **Eight forecast sources with switches** — the Sources tab has a **Weather sources** card where each provider can be turned on or off. New sources: **ECMWF IFS**, **NOAA GFS**, **US National Weather Service** (US only; shows "Not available here" elsewhere) and **7Timer!** — joining Open-Meteo, MET Norway, DWD Bright Sky and World Weather Online. The consensus is rebuilt from the enabled sources only.
- **Current 4×1 widget: Rain shows today's chance of rain (%)** — the consensus daily precipitation probability for today (for example `Rain 20%`), replacing the current millimetre amount on the 4×1 card.
- **Update notifications arrive while the app is closed** — an hourly WorkManager check (`UpdateCheckWorker`) and the 30-minute widget refresh both check GitHub for a newer release and post the single "Weather Pal vX.Y.Z is available" notification. Still one notification per release version (same saved dedupe as the in-app prompt); the in-app prompt still appears every time you open the app.
- **Alert schedules re-sync on every app start** and use WorkManager `UPDATE` so opening the app never resets pending weather/daily alerts.
- **Current 4×1 widget redesigned for big, readable text** — a rounded pill card with place, time and date (plus a refresh button) across the top, and five large readings in one row: **Temp, Feels like, Rain (chance of rain today, %), Clouds (%) and Humidity (%)**. Values are 21sp with clear labels and small icons; a slim variant without icons is used automatically on unusually short 4×1 slots. `Rain` is today's chance of rain (%). Tap anywhere to open Weather Pal; tap the arrow to refresh in the background.
- **Current 4×2 widget** — larger card with condition, high/low, source agreement and update time.
- **Today & next hours widget — four responsive layouts:**
  - **4 × 4+ dashboard:** current temp, condition and high/low, **six current stats** (feels like, rain chance, wind, humidity, UV index, pressure) and the **next 24 hours in 3-hour clock steps** with temperature, rain chance and wind per slot. Tap any slot for full hour details.
  - **4 × 2 compact:** clean current summary plus four 3-hour steps, designed to fit short top-of-home slots without clipping.
  - **2 × 4 tall:** current summary plus four stacked 3-hour rows with wind.
  - **5 × 1 strip:** five 3-hour cells across, sized for a row of five app icons on a 5-column launcher grid.
- **One update push notification per release version**, alongside the automatic in-app prompt on every open.
- **Current conditions and 7-day outlook widgets** — follow the active place, refresh in the background every 30 minutes, and deep-link into day detail.
- **Hour & day detail screens** — full metrics, temperature/rain/wind timelines, daylight position and a tappable hour list.
- **Customizable Home** — reorder sections by holding the drag handle or using the arrows, show or hide any section, reset to defaults.
- **Eight-source consensus** — Open-Meteo (best match), ECMWF IFS, NOAA GFS, MET Norway, DWD Bright Sky, World Weather Online via wttr.in, US National Weather Service (US only) and 7Timer, with outlier-aware averaging, per-source switches and a transparent Sources tab.
- **Full alert controls** — rain thresholds, severe weather, daily outlook time, check frequency, quiet hours, live preview and test alert.

## Permissions

- **Notifications** — requested when you enable weather alerts, send a test alert, or when the first available update is found (so the one-time update alert can be posted).
- **Location** — requested only when you tap **Use my current location**; once granted, the current-location place checks your position in the background every hour (WorkManager, best effort) and updates when you move to a new area.
- **Install unknown apps** — requested only when you choose **Update now**.
- **Internet** — forecasts, place search and update checks.

## Good to know

- The **Current 4×1** widget is designed for a 5-column launcher grid and requests a 50dp minimum height; it switches between an icon variant and a slimmer variant based on the height your launcher reports.
- Current-location tracking runs hourly through Android WorkManager and may be deferred by Doze or aggressive battery savers. Set Weather Pal to **Unrestricted** battery usage if updates arrive late. Coordinates follow you within 250 m; the suburb/place name changes after about 750 m.
- The US National Weather Service source only covers the United States; elsewhere it is shown as **Not available here** and is excluded from the agreement score.
- Geocoding uses Photon (OpenStreetMap data © OpenStreetMap contributors, ODbL) with Open-Meteo and BigDataCloud as fallbacks.
- **Tides & fishing:** solunar windows (moon phase, moonrise/set, overhead/underfoot, dawn/dusk) are calculated from the device clock and your place's coordinates. Tides, waves, sea temperature and currents come from the Open-Meteo Marine API (Météo-France/Copernicus Marine and wave models). They are approximate estimates relative to mean sea level and are **not for navigation or marine safety**; always check official marine forecasts and warnings. The fishing score is a transparent heuristic, not a guarantee.
- Tides and sea conditions only appear when the place is near coastal waters covered by the marine model (within ~80 km of the returned sea grid point with non-empty values); inland places still get solunar times and weather-based fishing conditions.
- Day detail fishing info is available for each of the seven forecast days; per-day solunar times are anchored to that day's local midnight-to-midnight window, and per-day tide/marine averages use the Open-Meteo Marine hourly values that fall on that local day.
- Already have the older Next hours widget? It keeps its slot and switches to the clean compact layout; resize it taller (4 × 4 or more) or remove and re-add it for the full dashboard.
- Widget rendering depends on your launcher's cell heights; the widget picks its layout from its actual footprint and adapts on resize.
- Weather notifications are local alerts generated by Android WorkManager; delivery can be delayed by Doze or battery saver. There is no remote push server.
- Severe-weather alerts are heuristic signals from averaged forecasts, **not official weather warnings**. Follow your local meteorological service for safety decisions.
- English-only UI. The default place on first launch is Cape Town, South Africa.

## Release history

| Version | Date | Notes |
| --- | --- | --- |
| v2.2.2 | 2026-12-27 | Day detail: per-day Tides & fishing card moved below the weather info (after hourly list) instead of at the top |
| v2.2.1 | 2026-12-27 | Per-day Tides & fishing card on Day detail (that day's solunar windows, outlook, wind/pressure/rain, tide curve & tides, sea averages), 7-day fishing outlook strip on Home, day-specific sunrise/sunset |
| v2.2.0 | 2026-12-25 | New "Tides & fishing" Home section: solunar feeding times (moon phase, moonrise/set, major/minor windows, dawn/dusk), coastal tides with next high/low and 24h curve, waves/swell/sea temperature/current and a heuristic fishing outlook |
| v2.1.0 | 2026-12-25 | Suburb-level search & reverse geocoding (Photon/OSM); automatic hourly current-location tracking with relabelling when you move suburbs; eight weather sources with per-source on/off switches (added ECMWF IFS, NOAA GFS, NWS, 7Timer) |
| v2.0.7 | 2026-12-18 | Current 4×1 Rain reading now shows today's chance of rain (%) |
| v2.0.6 | 2026-12-18 | Background update checks (hourly worker + widget refresh) so update notifications arrive without opening the app; alert schedules re-synced on app start |
| v2.0.5 | 2026-12-18 | Current 4×1 widget redesigned: pill card with place, time, date, refresh button and five big readings (temp, feels like, rain, clouds, humidity) |
| v2.0.4 | 2026-12-18 | New Current 4×1 widget with temperature, condition, high/low and all six current stats |
| v2.0.3 | 2026-12-18 | Today & next hours widget redesigned (current stats + 3-hourly timeline; 4×4 dashboard, 4×2 compact, 2×4 tall, 5×1 strip); one update push notification per new version |
| v2.0.2 | 2026-12-18 | Responsive Next hours footprints (4×2, 2×4, 5×1); automatic update prompt on every app open |
| v2.0.1 | 2026-12-18 | Update-channel validation release |
| v2.0.0 | 2026-12-18 | Weather Pal launch |
