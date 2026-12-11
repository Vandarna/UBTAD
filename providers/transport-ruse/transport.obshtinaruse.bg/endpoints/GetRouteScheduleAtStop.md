# GetRouteScheduleAtStop

- Provider: `transport-ruse`
- Host: `transport.obshtinaruse.bg`
- What it does: returns an HTML fragment with a route's departure times at one stop, for the map's pop-up.
- Status: Documented

| | |
|---|---|
| URL | `https://transport.obshtinaruse.bg/Schedule/ShowAllSchedulesForRoute?routeId={routeId}&busStopId={stopId}` |
| Method | `GET` |
| Auth | None |
| CORS | Not tested |
| Content-Type | `text/html; charset=utf-8` |

## Request

### Headers

None are required. The site sends it as an AJAX request.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `routeId` | number | Yes | `RouteID` from [PostNearbyBusStops](PostNearbyBusStops.md) |
| `busStopId` | number | Yes | `BusStopID` from [PostNearbyBusStops](PostNearbyBusStops.md) |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | An HTML fragment |

### Example

`?routeId=342&busStopId=159` at about 20:40 local time returned a fragment of about 0.9 KB whose text was:

```
Разписание × 06:59
```

### Fields that matter

- The times in the fragment. Late in the evening only one time came back. It may list only the remaining departures for the day, or the first departure of the next day. We couldn't tell from one call.

## Notes

- Scraping HTML. Expect it to break if the site is redesigned.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
