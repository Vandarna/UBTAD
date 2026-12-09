# GetRoutes

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: lists every line with its colors, and each direction (pattern) with its stops in order and its shape.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/routes` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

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

About 32 KB gzipped. One of 27 routes, with its stop lists and shapes shortened:

```json
[
  {
    "id": 2,
    "shortName": "3",
    "longName": "Линия 3",
    "type": 3,
    "color": "cb5359",
    "textColor": "ffffff",
    "patterns": [
      {
        "index": 1,
        "routeId": 2,
        "fromStopId": 195,
        "toStopId": 4,
        "stops": [195, 333],
        "geometry": "gklbGcbrfDd@Kd@bAr@~AX`@PVr@SvBe@P?b@GROZa@H]?]CaAa@uD?...",
        "direction": 0,
        "patternHash": "d6cbde2b8673f2199e6a72b7140a710835521316d796e7d6369230f1b79d7aa8"
      },
      {
        "index": 11,
        "routeId": 2,
        "fromStopId": 4,
        "toStopId": 196,
        "stops": [4, 3],
        "geometry": "i`ecGmmcfD?B`Ak@jAg@pBa@DuENwGHyI?cB?A?Mp@wAhBuDGe@o@qEg@gD...",
        "direction": 1,
        "patternHash": "106fcb4a5dd96f0c4f2ef06ae0aeb745c774ad041d1def48fd522000065953d8"
      }
    ]
  }
]
```

The first pattern has 24 stops and the second has 20.

### Fields that matter

- `id`: the route ID used by `routeId` in [GetStops](GetStops.md) and [GetVehicles](GetVehicles.md).
- `shortName`: the line number shown to riders.
- `type`: GTFS route type. Burgas had `3` (bus) and `11` (trolleybus).
- `patterns[].index`: the pattern number within the route. [GetVehicles](GetVehicles.md) gives it as `patternIndex`.
- `patterns[].stops`: stop IDs in order.
- `patterns[].geometry`: an encoded polyline with precision 5.
- `patterns[].patternHash`: changes when the pattern changes. Use it to tell when to refresh cached shapes.

## Notes

- 27 routes with 51 patterns in total on 2026-12-09.
- Static data. Cache it for a day, keyed by `patternHash`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
