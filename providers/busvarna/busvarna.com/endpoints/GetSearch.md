# GetSearch

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: searches for a line or a stop. A line number returns the route, a stop code returns the stop, and a word returns stop name suggestions.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/search` |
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
| `q` | string | Yes | A line number (`7`), a stop code (`880054`), or part of a stop name (`гара`) |
| `callback` | string | No | JSONP function name |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?q=7`, about 8.7 KB. Shapes and the stop list shortened:

```json
{
  "searchResults": {
    "empty": false,
    "hint": "tryAsRoute",
    "isGeocode": false,
    "matches": [
      {
        "color": "E53494",
        "description": "„Градски транспорт” ЕАД - гр. Варна",
        "directions": [
          {
            "destination": "Елпром - ЖП Гара / Elprom - Railway Station",
            "directionId": "0",
            "hasUpcomingScheduledService": true,
            "polylines": ["mxxfGmxbiDGn@Gn@In@Gn@In@In@Gl@In@In@Gn@In@Il@]E?o@Dq@Fo@Hm@..."],
            "stops": null
          }
        ],
        "id": "TASRUD_60",
        "longName": "ЖП Гара - Елпром / Railway Station - Elprom",
        "shortName": "7",
        "stopIdsForRoute": ["TASRUD_1019"]
      }
    ],
    "queryLat": null,
    "queryLon": null,
    "resultType": "RouteResult",
    "routeFilter": [],
    "suggestions": []
  }
}
```

With `?q=880054`, `resultType` is `StopResult`, `hint` is `tryAsStop`, and the match has the same layout as `stop` in [GetStopForId](GetStopForId.md). With `?q=гара`, `hint` is `tryAsStopName`, `matches` is empty, and `suggestions` held 9 stops.

### Fields that matter

- `resultType`: `RouteResult` or `StopResult`.
- `hint`: how the server read the query: `tryAsRoute`, `tryAsStop`, or `tryAsStopName`.
- `matches[]`: exact hits. `suggestions[]`: close matches when there was no exact hit.
- `matches[].id`: route or stop ID for the other endpoints.
- `matches[].directions[].polylines`: route shapes as encoded polylines (precision 5), one or more per direction.

## Notes

- A stop search returns every route at the stop with full shapes, so responses can be large (27 KB for one stop).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
