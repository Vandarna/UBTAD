# gtfs.sofiatraffic.bg

- Provider: [Sofia Traffic GTFS](../)
- Status: Documented

## What this host does

Publishes Sofia's public transport data in the standard GTFS formats: one static zip with the full timetable, and three GTFS Realtime protobuf feeds.

Base URL: `https://gtfs.sofiatraffic.bg/api/v1/`

## Auth

None.

## Rate limits and quirks

- Served through Cloudflare. We saw no rate-limit headers and no cache headers (`cf-cache-status: DYNAMIC`).
- CORS: `Access-Control-Allow-Origin: *`, so browsers can call it directly.
- The realtime feeds are binary GTFS Realtime 2.0 protobuf (`application/octet-stream`). Decode them with the official `gtfs-realtime.proto` schema from the GTFS project, or any GTFS Realtime library.
- Text in alerts comes in Bulgarian and English. Alert descriptions contain HTML.
- A `HEAD` request to `/alerts` answers 405 rather than 200.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStaticGtfs](endpoints/GetStaticGtfs.md) | GET | `/api/v1/static` | None | Documented |
| [GetVehiclePositions](endpoints/GetVehiclePositions.md) | GET | `/api/v1/vehicle-positions` | None | Documented |
| [GetTripUpdates](endpoints/GetTripUpdates.md) | GET | `/api/v1/trip-updates` | None | Documented |
| [GetAlerts](endpoints/GetAlerts.md) | GET | `/api/v1/alerts` | None | Documented |

## Changelog

- 2026-12-09: folder created. Each feed was downloaded once and decoded.
