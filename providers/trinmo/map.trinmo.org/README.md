# map.trinmo.org

- Provider: [Trinmo](../)
- Status: Documented

## What this host does

Serves Trinmo's map API: city bus shapes under `/api/`, and BDZ rail data under `/api/bdz/`.

Base URL: `https://map.trinmo.org/api/`

## Auth

None.

## Rate limits and quirks

- We saw no rate-limit headers. The server is Apache with PHP on Windows.
- CORS: no `Access-Control-Allow-Origin` header, so browsers on other sites are blocked. Call it from a server.
- Static data (`stops`, `shapes`) is cacheable for 5 minutes with `stale-while-revalidate=3600`. Live data (`vehicles`, boards) sends `no-store`. All responses carry ETags.
- Shape coordinates are `[lon, lat]`, while other endpoints give `lat` and `lon` fields.
- Station IDs are BDZ's six-digit IDs, the same ones BDZmap and TrueNorth (`bdzId`) use.
- Dates in query strings use two formats: `YYYY-MM-DD` for bus shapes and `YYYYMMDD` for station boards.

## Endpoints

### City bus and trolleybus shapes

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetShapes](endpoints/GetShapes.md) | GET | `/api/shapes` | None | Documented |
| [GetRouteShapes](endpoints/GetRouteShapes.md) | GET | `/api/route-shapes` | None | Documented |

### BDZ rail

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetBdzStops](endpoints/GetBdzStops.md) | GET | `/api/bdz/stops` | None | Documented |
| [GetBdzVehicles](endpoints/GetBdzVehicles.md) | GET | `/api/bdz/vehicles` | None | Documented |
| [GetBdzTrips](endpoints/GetBdzTrips.md) | GET | `/api/bdz/trips` | None | Documented |
| [GetBdzStopBoard](endpoints/GetBdzStopBoard.md) | GET | `/api/bdz/stops/{stopId}/board` | None | Documented |
| [GetBdzTrain](endpoints/GetBdzTrain.md) | GET | `/api/bdz/trains/{number}` | None | Documented |
| [GetBdzShapes](endpoints/GetBdzShapes.md) | GET | `/api/bdz/shapes` | None | Documented |

## Changelog

- 2026-12-09: folder created. Each endpoint was requested once.
