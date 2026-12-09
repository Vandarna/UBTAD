# GetStopTimes

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: returns the next departures from one stop, grouped by route and direction, with live delays.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/stops/{stopId}/times` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None. The tenant ID and the stop ID go in the path. The stop ID is `id` from [GetStops](GetStops.md).

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown stop ID (empty body) |

### Example

`/stops/277/times`. Two of the three route groups:

```json
[
  {
    "route": { "routeId": 25, "index": 11 },
    "times": [
      {
        "stopId": 277,
        "scheduledArrival": "2026-12-09T20:39:01Z",
        "scheduledDeparture": "2026-12-09T20:39:31Z",
        "arrivalDelay": 1,
        "departureDelay": 1,
        "realtime": true,
        "tripId": "3.12403",
        "headsign": "Захари Стоянов / Zahari Stoyanov",
        "wheelchairAccessible": 0,
        "bikesAllowed": 0
      },
      {
        "stopId": 277,
        "scheduledArrival": "2026-12-10T12:24:00Z",
        "scheduledDeparture": "2026-12-10T12:24:30Z",
        "arrivalDelay": 0,
        "departureDelay": 0,
        "realtime": false,
        "tripId": "3.12402",
        "headsign": "Захари Стоянов / Zahari Stoyanov",
        "wheelchairAccessible": 0,
        "bikesAllowed": 0
      }
    ]
  },
  {
    "route": { "routeId": 6, "index": 12 },
    "times": [
      {
        "stopId": 277,
        "scheduledArrival": "2026-12-09T20:01:37Z",
        "scheduledDeparture": "2026-12-09T20:02:07Z",
        "arrivalDelay": -23,
        "departureDelay": -23,
        "realtime": true,
        "tripId": "3.2858",
        "headsign": "Автогара Запад / Bus Station Zapad",
        "wheelchairAccessible": 1,
        "bikesAllowed": 2
      }
    ]
  }
]
```

### Fields that matter

- `route.routeId` plus `route.index`: the route and pattern (direction) from [GetRoutes](GetRoutes.md).
- `times[]`: the next two departures for that pattern in every group we saw. When the day's service has ended, the next one can be tomorrow.
- `scheduledArrival`, `scheduledDeparture`: UTC timestamps from the timetable. These are scheduled times. Add `arrivalDelay` or `departureDelay` (seconds) to get the expected time.
- `realtime`: `true` when the delay comes from a tracked vehicle. When it's `false`, the delay is `0` and the time is just the timetable.
- `wheelchairAccessible`, `bikesAllowed`: GTFS-style values (`0` unknown, `1` yes, `2` no) for the trip.

## Notes

- About 0.7 KB compressed for a stop with three patterns.
- Refresh while a stop board is open, at most every 15 to 30 seconds.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
