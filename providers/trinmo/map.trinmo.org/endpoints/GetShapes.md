# GetShapes

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns the drawn path of every bus and trolleybus route variant in a city for a given date.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/shapes` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `city` | string | Yes | Tested with `varna`. [GetRouteShapes](GetRouteShapes.md) returned data for 11 more cities, so these likely work here too. |
| `date` | `YYYY-MM-DD` | Yes as sent by clients | The service date |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?date=2026-12-09&city=varna`, about 2.5 MB. One of 175 shapes, three of its 295 points:

```json
{
  "TASRUD_466": [
    [27.90658, 43.2003],
    [27.90666, 43.20047],
    [27.90672, 43.20065]
  ]
}
```

### Fields that matter

- Keys: shape IDs such as `TASRUD_466`. [GetRouteShapes](GetRouteShapes.md) maps each one to a route.
- Values: `[lon, lat]` pairs in path order. Longitude comes first.

## Notes

- It's 2.5 MB, so download it once per day and keep a copy. The server allows 5 minutes of caching.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
