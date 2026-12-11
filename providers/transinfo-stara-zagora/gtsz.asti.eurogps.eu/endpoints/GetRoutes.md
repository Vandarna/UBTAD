# GetRoutes

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: lists every route (a direction or variant of a line) with its stops in order and the scheduled time to reach each.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-its/scheme/routes` |
| Method | `GET` |
| Auth | Cookie / session (`eurogps.eu.sid` header) |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `eurogps.eu.sid` | `<session-id>` | Yes | From [PostGuestSession](PostGuestSession.md) |

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 400 | Missing session header: `"Missing or empty session ID"` |
| 401 | Invalid or expired session: `"Invalid session ID: ..."` |

### Example

One of 101 routes:

```json
[
  {
    "id": 4626,
    "lineId": 6,
    "direction": "кв.Самара 3",
    "name": "Тракийски университет - кв.Самара 3",
    "begin": 1719954026,
    "end": 0,
    "length": 8813,
    "stopIds": [
      1984,
      1975,
      872,
      1295,
      916,
      933,
      941,
      932,
      943,
      1261,
      1256,
      883,
      880,
      1258,
      924,
      887,
      4214
    ],
    "stopOffsets": [
      0,
      60,
      144,
      305,
      377,
      457,
      545,
      618,
      709,
      837,
      946,
      1031,
      1200,
      1323,
      1383,
      1445,
      1680
    ]
  }
]
```

### Fields that matter

- `lineId`: the line, from [GetLines](GetLines.md).
- `direction`: the destination. `name`: start and end.
- `stopIds`: stops in order.
- `stopOffsets`: one per stop, probably seconds from the first stop.
- `length`: probably meters.
- `begin`: Unix seconds when the route took effect. `end` is `0` when it has no end date.

## Notes

- No shapes. The website draws lines between the stops.
- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
