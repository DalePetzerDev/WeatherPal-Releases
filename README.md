# Weather Pal — Releases

Installable APKs for **Weather Pal**, a fast, friendly weather app for **Android 16+** that averages four independent forecasts and lets you shape the home screen, add widgets and control every notification.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/WeatherPal-Releases/releases/latest](https://github.com/DalePetzerDev/WeatherPal-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/WeatherPal-Releases/releases](https://github.com/DalePetzerDev/WeatherPal-Releases/releases)

## Current build — v2.0.7

| | |
| --- | --- |
| File | `WeatherPal-2.0.7.apk` |
| Size | 3.29 MB (3,450,655 bytes) |
| SHA-256 | `B836CE292F2A8EF0EF75F949A90C6F24F986A43C106A1D8AF2C44B5C9768F5FF` |
| Package | `com.weatherpal.app` |
| Version | 2.0.7 (versionCode 9) |
| Android | 16+ (minSdk 36, targetSdk 36) |
| Build type | Release-signed, R8-optimized |
| Signing certificate SHA-256 | `ee4f394c15b8bad0b48629777740641e9becd2e123f916a52087cbb535d0f31d` |

### Install

**On a phone**

1. Open the [latest release page](https://github.com/DalePetzerDev/WeatherPal-Releases/releases/latest) on an Android 16+ device.
2. Download `WeatherPal-2.0.7.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open the app.

**With adb**

```powershell
adb install -r WeatherPal-2.0.7.apk
```

Verify the download:

```powershell
Get-FileHash .\WeatherPal-2.0.7.apk -Algorithm SHA256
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

## What's in v2.0.7

- **Current 4×1 widget: Rain now shows today's chance of rain (%)** — the four-source consensus daily precipitation probability for today (for example `Rain 20%`), replacing the current millimetre amount on the 4×1 card.
- **Update notifications arrive while the app is closed** — an hourly WorkManager check (`UpdateCheckWorker`) and the 30-minute widget refresh both check GitHub for a newer release and post the single "Weather Pal vX.Y.Z is available" notification. Still one notification per release version (same saved dedupe as the in-app prompt); the in-app prompt still appears every time you open the app.
- **Alert schedules re-sync on every app start** and use WorkManager `UPDATE` so opening the app never resets pending weather/daily alerts.
- **Current 4×1 widget redesigned for big, readable text** — a rounded pill card with place, time and date (plus a refresh button) across the top, and five large readings in one row: **Temp, Feels like, Rain (mm), Clouds (%) and Humidity (%)**. Values are 21sp with clear labels and small icons; a slim variant without icons is used automatically on unusually short 4×1 slots. `Rain` is today's chance of rain (%). Tap anywhere to open Weather Pal; tap the arrow to refresh in the background.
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
- **Four-source consensus** — Open-Meteo, MET Norway, DWD Bright Sky and World Weather Online via wttr.in, with outlier-aware averaging and a transparent Sources tab.
- **Full alert controls** — rain thresholds, severe weather, daily outlook time, check frequency, quiet hours, live preview and test alert.

## Permissions

- **Notifications** — requested when you enable weather alerts, send a test alert, or when the first available update is found (so the one-time update alert can be posted).
- **Location** — requested only when you tap **Use my current location**.
- **Install unknown apps** — requested only when you choose **Update now**.
- **Internet** — forecasts, place search and update checks.

## Good to know

- The **Current 4×1** widget is designed for a 5-column launcher grid and requests a 50dp minimum height; it switches between an icon variant and a slimmer variant based on the height your launcher reports.
- Already have the older Next hours widget? It keeps its slot and switches to the clean compact layout; resize it taller (4 × 4 or more) or remove and re-add it for the full dashboard.
- Widget rendering depends on your launcher's cell heights; the widget picks its layout from its actual footprint and adapts on resize.
- Weather notifications are local alerts generated by Android WorkManager; delivery can be delayed by Doze or battery saver. There is no remote push server.
- Severe-weather alerts are heuristic signals from averaged forecasts, **not official weather warnings**. Follow your local meteorological service for safety decisions.
- English-only UI. The default place on first launch is Cape Town, South Africa.

## Release history

| Version | Date | Notes |
| --- | --- | --- |
| v2.0.7 | 2026-12-18 | Current 4×1 Rain reading now shows today's chance of rain (%) |
| v2.0.6 | 2026-12-18 | Background update checks (hourly worker + widget refresh) so update notifications arrive without opening the app; alert schedules re-synced on app start |
| v2.0.5 | 2026-12-18 | Current 4×1 widget redesigned: pill card with place, time, date, refresh button and five big readings (temp, feels like, rain, clouds, humidity) |
| v2.0.4 | 2026-12-18 | New Current 4×1 widget with temperature, condition, high/low and all six current stats |
| v2.0.3 | 2026-12-18 | Today & next hours widget redesigned (current stats + 3-hourly timeline; 4×4 dashboard, 4×2 compact, 2×4 tall, 5×1 strip); one update push notification per new version |
| v2.0.2 | 2026-12-18 | Responsive Next hours footprints (4×2, 2×4, 5×1); automatic update prompt on every app open |
| v2.0.1 | 2026-12-18 | Update-channel validation release |
| v2.0.0 | 2026-12-18 | Weather Pal launch |
