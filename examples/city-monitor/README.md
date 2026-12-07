# Example: City Monitor (Bangkok)

A curated module set for a single-city situational awareness view. Drop the `registry.ts` into your fork to expose this module set in the ModuleSelector.

## What it does

A 1-screen dashboard for a city operations center. Shows:

- **Live air quality** for the city (PM2.5 / PM10 / NO₂ from Open-Meteo + OpenAQ)
- **Weather now** (temperature, humidity, precipitation from TMD / Open-Meteo)
- **Public transit status** (BTS / MRT / buses from `src/modules/thailand/`)
- **Traffic camera snapshots** (Longdo + Highway Cams)
- **Recent news** about the city (Google Trends + GDELT-news)
- **Fire / haze hotspots** within AOI (NASA FIRMS)

The default AOI is **Bangkok** (13.7563° N, 100.5018° E), 50 km buffer. Adjust the AOI in your deployment config to retarget the entire dashboard at any city.

## Files

| File | Where it goes in your fork | What it changes |
|---|---|---|
| `registry.ts` | `src/modules/registry.ts` | Replaces the default module list with a city-focused subset |

The default `src/app/page.tsx` already wires the `ModuleRail` + `ModuleSelector` UI; you do **not** need to replace it. After copying `registry.ts`, open the dashboard, click **Enable Modules**, and pick from the curated set.

## How to use

```bash
# In a fresh clone of the toolkit
cp examples/city-monitor/registry.ts  src/modules/registry.ts
npm install
npm run dev
# Open http://localhost:3000 → click "Enable Modules" → pick what you want
```

With **zero env keys set**, every selected module renders mock data. Add keys to `.env` to flip any module from `mock` → `live`.

## Retarget to another city

The registry is city-agnostic; the active AOI is set in your deployment (env var, query param, or your own page-level state). For non-Thailand cities, also adjust the `thailand/` modules — they're Thailand-specific by design. Replace them with your local transit / traffic / open-data equivalents.

## Modules in this set

- `nasa-firms` (fire hotspots within AOI)
- `open-meteo-aqi` (air quality)
- `openaq` (ground station AQI)
- `tmd-weather` (Thai Met Dept)
- `meteosource-thai` (hyperlocal Thai weather) — needs key
- `bts-mrt` (Bangkok rail)
- `srt-trains` (State Railway)
- `longdo-traffic` (Bangkok traffic)
- `highway-cameras` (motorway CCTV)
- `gtfs-buses` (bus routes)
- `pksb` (Phuket Smart Bus — useful for coastal haze correlation)
- `google-trends` (trending searches)
- `news-api` (city-tagged news) — needs key
- `gdelt-news` (free news fallback)
- `thailand-admin` (district metadata)

15 modules — small enough to render fast, large enough to be useful.

## What's *not* in this example

- Country / region scale — see `examples/disaster-watch/` and `examples/southeast-asia/`
- Maritime / coastal surveillance — see the per-port extensions
- Custom basemaps — the default basemap catalog handles 12 providers out of the box
