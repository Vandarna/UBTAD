# transport.obshtinaruse.bg

- Provider: [Ruse municipal transport site](../)
- Status: Documented

## What this host does

Serves the site's pages and one JSON endpoint, which the map uses to find nearby stops.

Base URL: `https://transport.obshtinaruse.bg/`

## Auth

- Pages: None.
- `POST /Map/GetNearbyBusStops`: Cookie / session. It needs the ASP.NET anti-forgery token from the `/Map` page and the cookie set with it.

## Rate limits and quirks

- IIS 10 with ASP.NET. No rate-limit headers.
- The map sends coordinates with a comma as the decimal separator (`43,8356`).
- Timetables are HTML, not JSON.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [PostNearbyBusStops](endpoints/PostNearbyBusStops.md) | POST | `/Map/GetNearbyBusStops` | Session token | Documented |
| [GetLineSchedule](endpoints/GetLineSchedule.md) | GET | `/Schedule/DisplaySchedulesForRouteLine?lineName={line}` | None | Documented |
| [GetRouteScheduleAtStop](endpoints/GetRouteScheduleAtStop.md) | GET | `/Schedule/ShowAllSchedulesForRoute?routeId={id}&busStopId={id}` | None | Documented |

`/Schedule/DisplayAllRoutes` lists every line with a link to its schedule page.

## Changelog

- 2026-12-11: folder created. Each endpoint was called once.
