# GetStops

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: lists every stop in the city with its code, coordinates, and the route patterns that serve it.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/stops` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required. The BurgasBus website sends `Origin: https://transport.burgasbus.info` and `Referer: https://transport.burgasbus.info/`.

### Query parameters

None. The tenant ID goes in the path. Burgas: `949021bc-c2c0-43ad-a146-20e19bbc3649`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

About 20 KB gzipped. One of 310 stops, with two of its five patterns:

```json
[
  {
    "id": 1,
    "name": "Изгрев, бл. 3 / Izgrev, bl. 3",
    "wheelchairBoarding": 0,
    "code": "С12Б",
    "latitude": 42.5252688,
    "longitude": 27.4541933,
    "patterns": [
      { "index": 1, "routeId": 23, "fromStopId": 131, "toStopId": 135, "direction": 0 },
      { "index": 1, "routeId": 33, "fromStopId": 168, "toStopId": 300, "direction": 0 }
    ]
  }
]
```

### Fields that matter

- `id`: the stop ID that `stopId` in [GetVehicles](GetVehicles.md) and `stops` in [GetRoutes](GetRoutes.md) refer to.
- `code`: the code shown at the stop. It mixes Cyrillic letters and digits (`С12Б`).
- `patterns[]`: which route patterns stop here. `routeId` plus `index` identifies a pattern in [GetRoutes](GetRoutes.md).
- `wheelchairBoarding`: GTFS-style value. `0` means no information.
- `description`: present on some stops.

## Notes

- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
