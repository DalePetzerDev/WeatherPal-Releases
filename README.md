# SkyMosaic — Releases

Installable APKs for **SkyMosaic**, a weather app for **Android 16+** that averages independent forecasts from four providers and gives you full control over weather notifications.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/SkyMosaic-Releases/releases/latest](https://github.com/DalePetzerDev/SkyMosaic-Releases/releases/latest)
- **v1.0.0 (pre-release):** [releases/tag/v1.0.0](https://github.com/DalePetzerDev/SkyMosaic-Releases/releases/tag/v1.0.0)

## Current build — v1.0.0 (pre-release, debug-signed)

| | |
| --- | --- |
| File | `SkyMosaic-1.0.0-debug.apk` |
| Size | 65.0 MB (68,162,704 bytes) |
| SHA-256 | `527FE873B4EBC51337E23A10C32492D726A3757D6CFCAD64768B6F97DCA1E49E` |
| Package | `com.skymosaic.weather` |
| Version | 1.0.0 (versionCode 1) |
| Android | 16+ (minSdk 36, targetSdk 36) |
| Build type | Debug-signed — first installable build, not production-hardened |

### Install

**On a phone**

1. Open the [v1.0.0 release page](https://github.com/DalePetzerDev/SkyMosaic-Releases/releases/tag/v1.0.0) on an Android 16+ device.
2. Download `SkyMosaic-1.0.0-debug.apk`.
3. Allow installation from that source when Android asks, then open the app.

**With adb**

```powershell
adb install -r SkyMosaic-1.0.0-debug.apk
```

After installing, optionally check the download:

```powershell
Get-FileHash .\SkyMosaic-1.0.0-debug.apk -Algorithm SHA256
```

The hash should match the SHA-256 above.

### What is in this build

- **Four independent forecast sources** — Open-Meteo, MET Norway, DWD Bright Sky, and World Weather Online via wttr.in. No API keys or accounts.
- **Robust averaging** — each metric is averaged independently; with three or more readings, far-off outliers are flagged and excluded so one bad source does not drag the result. All source readings and outliers stay visible on the **Sources** tab.
- **Current location or selected location** — GPS "Use my current location", city search, saved places with temperature previews, and a removable/undoable place list.
- **Weather-first UI** — dynamic day/night hero, 24-hour temperature and rain curve, 7-day blended outlook, quick stats, pull-to-refresh, and an offline snapshot fallback.
- **User-controlled alerts** — master switch, monitored place, rain probability thresholds (50/60/70%), severe-weather rules, daily outlook time, check frequency, quiet hours, a live preview of what would trigger, and a test notification.
- **24 passing JVM unit tests** covering the averaging math, outlier handling, provider parsers and alert rules.

### Permissions the app may ask for

- **Notifications** — only when you turn on weather notifications or send a test alert.
- **Location** — only when you tap **Use my current location**. Notifications use the saved monitored place and do not need background location.
- **Internet** — to fetch forecasts and look up place names.

### Good to know

- This is a **pre-release, debug-signed build**, not a Play Store production release. It is larger than a release build (about 65 MB) and has not been hardened/minified.
- Weather notifications are **generated on-device with Android WorkManager**. Delivery can be delayed by Doze or battery saver. There is no remote push server.
- Severe-weather alerts are heuristic signals from the averaged forecast, **not official weather warnings**. Always follow your local meteorological service for safety decisions.
- English-only UI; the app uses a single light brand theme with a day/night-adaptive hero.
- The default place on first launch is Cape Town, South Africa; search or use current location to change it.

### Release history

| Version | Date | Status | Notes |
| --- | --- | --- | --- |
| v1.0.0 | 2026-12-18 | Pre-release | First installable debug build |
