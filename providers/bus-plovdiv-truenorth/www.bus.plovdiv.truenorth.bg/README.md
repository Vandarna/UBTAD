# www.bus.plovdiv.truenorth.bg

- Provider: [Plovdiv bus timetable (TrueNorth)](../)
- Status: Documented

## What this host does

Serves the website (`/` and `/index.js`) and its data: one stop list and, for weekdays and weekends separately, a timetable file and a route shape file.

Base URL: `https://www.bus.plovdiv.truenorth.bg/`

## Auth

None.

## Rate limits and quirks

- Plain Apache with static files. We saw no rate-limit headers.
- CORS: no `Access-Control-Allow-Origin` header, so browsers on other sites are blocked. Download the files from a server.
- Every file has an `ETag` and `Last-Modified`, so conditional requests work.
- The data files were last modified in June 2025 (stops 2025-06-26, weekday routes 2025-06-22, weekday shapes 2025-06-23). The website's script was updated in September 2026. The timetables may be out of date.
- The website loads the weekend files on Saturday and Sunday and the weekday files otherwise (`isWeekend = day is 0 or 6`). Public holidays aren't handled.
- Coordinates are `[lat, lon]`.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStops](endpoints/GetStops.md) | GET | `/stops.json` | None | Documented |
| [GetRoutes](endpoints/GetRoutes.md) | GET | `/routes_weekday.json`, `/routes_weekend.json` | None | Documented |
| [GetLineRoutes](endpoints/GetLineRoutes.md) | GET | `/line_routes_weekday.json`, `/line_routes_weekend.json` | None | Documented |

## Changelog

- 2026-12-09: folder created. All five data files and `index.js` were downloaded once. `index.js` loads only these files plus the two third-party services.
