# www.telelink.city (Blagoevgrad)

- Provider: [Blagoevgrad Traffic (Telelink)](../)
- Status: Documented

## What this host does

The Telelink City API, the same one BurgasBus uses, with Blagoevgrad's tenant ID in every path.

Base URL: `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/`

## Auth

None for the endpoints below.

## Rate limits and quirks

- Everything in the BurgasBus [host README](../../burgasbus/www.telelink.city/README.md) applies: no rate-limit headers, CORS reflects the request's `Origin`, polylines with precision 5, planner times in Unix seconds.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStops](endpoints/GetStops.md) | GET | `/transport/planner/stops` | None | Documented |
| [GetRoutes](endpoints/GetRoutes.md) | GET | `/transport/planner/routes` | None | Documented |
| [GetVehicles](endpoints/GetVehicles.md) | GET | `/transport/planner/vehicles` | None | Documented |
| [GetStopTimes](endpoints/GetStopTimes.md) | GET | `/transport/planner/stops/{stopId}/times` | None | Documented |
| [GetRouteVehicles](endpoints/GetRouteVehicles.md) | GET | `/transport/planner/vehicles/route/{routeId}` | None | Documented |
| [GetPlan](endpoints/GetPlan.md) | POST | `/transport/planner/plan` | None | Documented |

## Changelog

- 2026-12-11: folder created. Each endpoint was called once.
