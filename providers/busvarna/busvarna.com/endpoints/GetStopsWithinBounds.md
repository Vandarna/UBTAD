# GetStopsWithinBounds

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the stops inside a map rectangle.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/stops-within-bounds` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required (another origin got 403) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest` and `Referer: https://busvarna.com/`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `bounds` | `minLat,minLon,maxLat,maxLon` | Yes | Comma-separated, for example `43.20,27.90,43.21,27.92` |
| `callback` | string | No | JSONP function name. The website sends one. Leave it out for plain JSON. |
| `_` | number | No | jQuery cache buster. Ignored. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 403 | The request carried an `Origin` from another site |

### Example

`?bounds=43.20,27.90,43.21,27.92`. Two of 30 stops:

```json
{
  "stops": [
    {
      "id": "TASRUD_1016",
      "latitude": 43.205924105,
      "longitude": 27.909506677,
      "name": "ЦЕНТРАЛНА ПОЩА  / TSENTRALNA POSHTA",
      "stopDirection": "NE"
    },
    {
      "id": "TASRUD_1037",
      "latitude": 43.207132071,
      "longitude": 27.916516407,
      "name": "МУЗЕЯ / ЗА ЦЕНТЪР / MUZEYA",
      "stopDirection": "W"
    }
  ]
}
```

With `callback=cb1` the same JSON comes back as `cb1({...})`.

### Fields that matter

- `id`: pass it as `stopId` to [GetStopForId](GetStopForId.md).
- `stopDirection`: the compass direction vehicles face at the stop.

## Notes

- Request only the visible part of the map. Stops rarely change, so cache them.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
