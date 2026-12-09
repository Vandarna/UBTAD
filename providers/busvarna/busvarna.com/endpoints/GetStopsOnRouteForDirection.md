# GetStopsOnRouteForDirection

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the stops of one route in one direction, in order.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/stops-on-route-for-direction` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `routeId` | string | Yes | With prefix, for example `TASRUD_60` |
| `directionId` | string | Yes | `0` or `1`, from `directions[].directionId` in [GetSearch](GetSearch.md) |
| `callback` | string | No | JSONP function name |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?routeId=TASRUD_60&directionId=1`. One of 46 stops:

```json
{
  "stops": [
    {
      "id": "TASRUD_1862",
      "latitude": 43.200518794,
      "longitude": 27.906698351,
      "name": "ОБРЪЩАЧ  1 / OBRASHTACH  1",
      "stopDirection": "N"
    }
  ]
}
```

### Fields that matter

- Same stop fields as [GetStopsWithinBounds](GetStopsWithinBounds.md).

## Notes

- The website calls this when someone expands a direction in a route search result.
- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
