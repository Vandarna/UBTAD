# bdz-map-live.truenorth.bg

- Provider: [BDZ live map (TrueNorth)](../)
- Status: Documented

## What this host does

Serves three JSON endpoints for its live train map: stations, train positions, and disruptions.

Base URL: `https://bdz-map-live.truenorth.bg/api/`

## Auth

None.

## Rate limits and quirks

- We saw no rate-limit headers. The server is Apache.
- CORS: no `Access-Control-Allow-Origin` header, so browsers on other sites are blocked. Call it from a server.
- Every response carries two `Cache-Control` headers: one specific to the endpoint, plus a second `max-age=300`. Clients may handle the pair differently.
- Stations carry several IDs (`bdzId`, `radarId`, `uicRef`). The vehicle feed uses the seven-digit radar IDs, while Trinmo and BDZmap use the six-digit BDZ IDs. All 70 trains in our sample had a station ID that matched a `radarId` in the stops list.
- Text is in Bulgarian.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStops](endpoints/GetStops.md) | GET | `/api/stops` | None | Documented |
| [GetVehicles](endpoints/GetVehicles.md) | GET | `/api/vehicles` | None | Documented |
| [GetDisruptions](endpoints/GetDisruptions.md) | GET | `/api/disruptions` | None | Documented |

## Changelog

- 2026-12-09: folder created. Each endpoint was requested once.
