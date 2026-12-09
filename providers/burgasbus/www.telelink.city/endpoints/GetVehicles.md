# GetVehicles

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: returns every vehicle in service with position, delay, next stop, and expected arrival there.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/vehicles` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required. The BurgasBus website sends `Accept: application/json, text/plain, */*`.

### Query parameters

None. The tenant ID goes in the path.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

About 3.4 KB gzipped. One of 31 vehicles:

```json
[
  {
    "routeId": 35,
    "patternIndex": 1,
    "tripId": "3.2594",
    "vehicleId": "60",
    "label": "1625",
    "headsign": "Горно Езерово / Gorno Ezerovo",
    "delaySeconds": 184,
    "nextStopArrival": "2026-12-09T19:09:04Z",
    "latitude": 42.4908485,
    "longitude": 27.45718,
    "heading": 255.10000610351562,
    "speed": 11.213889122009277,
    "lastUpdated": "2026-12-09T19:08:13Z",
    "stopId": 161,
    "stopStatus": "IN_TRANSIT_TO"
  }
]
```

### Fields that matter

- `routeId` plus `patternIndex`: the route and direction, from [GetRoutes](GetRoutes.md).
- `stopId`: the next stop or current stop, depending on `stopStatus`.
- `stopStatus`: `IN_TRANSIT_TO`, `INCOMING_AT`, or `STOPPED_AT`, as in GTFS Realtime.
- `delaySeconds`: seconds late. Negative would mean early.
- `nextStopArrival`, `lastUpdated`: UTC timestamps.
- `label`: the vehicle's fleet number or registration plate. Both formats appear (`1625`, `A4156HX`). `vehicleId` is an internal ID.
- `speed`: units unconfirmed. Values around 10 suggest meters per second.

## Notes

- For one line only, use [GetRouteVehicles](GetRouteVehicles.md).
- The BurgasBus website requests this every 12 seconds. Don't poll faster.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
