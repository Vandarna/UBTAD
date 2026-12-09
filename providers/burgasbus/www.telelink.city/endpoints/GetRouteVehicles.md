# GetRouteVehicles

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: returns the live vehicles on one route, with a few more fields than [GetVehicles](GetVehicles.md).
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/vehicles/route/{routeId}` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None. The tenant ID and the route ID go in the path. The route ID is `id` from [GetRoutes](GetRoutes.md).

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An unknown route or a route with no vehicles returns `[]`. |

### Example

`/vehicles/route/23`. One of two vehicles:

```json
[
  {
    "routeId": 23,
    "patternIndex": 1,
    "patternHash": "172f8f1f283cda2422a8e930f57161aa8f821af459b129248ac6c0e1df343c0a",
    "direction": 0,
    "tripId": "3.5666",
    "vehicleId": "134",
    "label": "A4156HX",
    "headsign": "Терминал Славейков / Terminal Slaveykov",
    "latitude": 42.4908295,
    "longitude": 27.4696693,
    "heading": 72.5999984741211,
    "speed": 9.516666412353516,
    "lastUpdated": "2026-12-09T19:41:00Z",
    "delaySeconds": -344,
    "currentStopId": 338,
    "stopStatus": "IN_TRANSIT_TO",
    "previousStopIndex": 12,
    "atStop": false,
    "nextStopArrival": "2026-12-09T19:43:16Z"
  }
]
```

### Fields that matter

The fields match [GetVehicles](GetVehicles.md), with these differences:

- `currentStopId` replaces `stopId`.
- `patternHash` and `direction` (`0` or `1`) are added. `patternHash` matches the pattern in [GetRoutes](GetRoutes.md).
- `previousStopIndex`: the position of the last stop passed in the pattern's `stops` list.
- `atStop`: `true` while the vehicle is standing at `currentStopId`.
- `label`: the vehicle's fleet number or registration plate. Both formats appear (`6930`, `A4156HX`).

## Notes

- The BurgasBus website calls this when someone opens a line. Use it instead of filtering [GetVehicles](GetVehicles.md) when you only need one line.
- Refresh no faster than every 12 seconds, as the website does for all vehicles.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
