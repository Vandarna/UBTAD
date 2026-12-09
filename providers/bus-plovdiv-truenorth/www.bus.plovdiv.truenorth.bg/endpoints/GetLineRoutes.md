# GetLineRoutes

- Provider: `bus-plovdiv-truenorth`
- Host: `www.bus.plovdiv.truenorth.bg`
- What it does: gives the drawn path of every line and direction.
- Status: Documented

| | |
|---|---|
| URL | `https://www.bus.plovdiv.truenorth.bg/line_routes_weekday.json` or `/line_routes_weekend.json` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

None are required.

### Query parameters

None. Use the same day rule as [GetRoutes](GetRoutes.md).

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The file |

### Example

`line_routes_weekday.json`, about 517 KB. One of 70 entries, two of its 177 points:

```json
[
  {
    "line": "1",
    "direction": "АПК Карловско шосе",
    "routeId": "1-АПК Карловско шосе-1000-55-0",
    "coordinates": [[42.100448, 24.702505], [42.100515, 24.702543]]
  }
]
```

### Fields that matter

- `routeId`: matches `routeId` in [GetRoutes](GetRoutes.md).
- `coordinates`: the path as `[lat, lon]` pairs, plain, not an encoded polyline.

## Notes

- The weekend file is about 440 KB.
- The largest file on the site. Download it once and keep a copy.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
