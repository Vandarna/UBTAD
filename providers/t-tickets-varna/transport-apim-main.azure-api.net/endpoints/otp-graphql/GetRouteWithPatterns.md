# GetRouteWithPatterns

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns one line with each of its directions (OpenTripPlanner calls them patterns), the stops in order, and the line's shape.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/otp/gtfs/v1` |
| Method | `POST` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

`Content-Type: application/json`. See the [GraphQL README](README.md#headers).

### Query parameters

None.

### Body

```json
{
  "query": "query GetRouteWithPatterns($routeId: String!) { route(id: $routeId) { gtfsId shortName longName mode type color textColor agency { name } patterns { code name headsign directionId patternGeometry { points } stops { gtfsId code name lat lon } } } }",
  "variables": { "routeId": "VARNA_TRANSIT:27" },
  "operationName": "GetRouteWithPatterns"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `routeId` | `String!` | Yes | The `gtfsId` from [GetRoutes](GetRoutes.md) |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An unknown `routeId` returns `"route": null`. |

### Example

Two stops kept out of 30 in the first pattern. The second pattern is cut down to its ID:

```json
{
  "data": {
    "route": {
      "gtfsId": "VARNA_TRANSIT:27",
      "shortName": "88",
      "longName": "Аспарухово - Владиславово / Asparuhovo -Vladislavovo",
      "mode": "TROLLEYBUS",
      "type": 11,
      "color": "D45500",
      "textColor": null,
      "agency": { "name": "ОП ТАСРУД Варна" },
      "patterns": [
        {
          "code": "VARNA_TRANSIT:27::01",
          "name": "88 Аспарухово - Бл. 407 / Asparuhovo -Vladislavovo bl. 407",
          "headsign": "Аспарухово - Бл. 407 / Asparuhovo -Vladislavovo bl. 407",
          "directionId": -1,
          "patternGeometry": { "points": "_{pfGm|giD@@\\P\\X\\X^X..." },
          "stops": [
            {
              "gtfsId": "VARNA_TRANSIT:1875",
              "code": "880952",
              "name": "ОБРЪЩАЧ ТРОЛЕИ АСПАРУХОВО / OBRASHTACH TROLEI ASPARUHOVO",
              "lat": 43.1814954,
              "lon": 27.8983781
            },
            {
              "gtfsId": "VARNA_TRANSIT:1258",
              "code": "880102",
              "name": "ЦЕНТЪР АСПАРУХОВО / ЗА ВАРНА / TSENTAR ASPARUHOVO",
              "lat": 43.1806435,
              "lon": 27.897259
            }
          ]
        },
        {
          "code": "VARNA_TRANSIT:27::02"
        }
      ]
    }
  }
}
```

### Fields that matter

- `patterns[].code`: `ROUTE::NN`, one for each direction or variant.
- `patterns[].stops`: the stops in order. Pass a stop's `gtfsId` to [GetStopTimes](GetStopTimes.md).
- `patternGeometry.points`: an encoded polyline you can draw on a map.
- `directionId`: `-1` on every pattern we saw, so the feed doesn't set GTFS `direction_id`. Tell directions apart by `code` or `headsign`.

## Notes

- One line is about 14 KB uncompressed, and the server gzips it.
- Route data rarely changes. Cache each route for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
