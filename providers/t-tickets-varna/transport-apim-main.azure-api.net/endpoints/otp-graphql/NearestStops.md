# NearestStops

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the stops closest to a point, with each stop's distance in meters.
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
  "query": "query NearestStops($lat: Float!, $lon: Float!, $radius: Int, $first: Int) { nearest(lat: $lat, lon: $lon, filterByPlaceTypes: [STOP], maxDistance: $radius, first: $first) { edges { node { distance place { ... on Stop { gtfsId code name lat lon } } } } } }",
  "variables": { "lat": 43.2047, "lon": 27.9105, "radius": 500, "first": 5 },
  "operationName": "NearestStops"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `lat` | `Float!` | Yes | |
| `lon` | `Float!` | Yes | |
| `radius` | `Int` | No | Search radius in meters. The query passes it as `maxDistance`. |
| `first` | `Int` | No | The maximum number of stops to return |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

Two of five stops:

```json
{
  "data": {
    "nearest": {
      "edges": [
        {
          "node": {
            "distance": 46,
            "place": {
              "gtfsId": "VARNA_TRANSIT:1149",
              "code": "880324",
              "name": "КОЗИРКАТА / KOZIRKATA",
              "lat": 43.20461,
              "lon": 27.9099426
            }
          }
        },
        {
          "node": {
            "distance": 137,
            "place": {
              "gtfsId": "VARNA_TRANSIT:1132",
              "code": "880762",
              "name": "КАТЕДРАЛАТА / ЗА ЖПГ, КК / KATEDRALATA",
              "lat": 43.2057095,
              "lon": 27.91045
            }
          }
        }
      ]
    }
  }
}
```

### Fields that matter

- `node.distance`: distance in meters. The nearest stop comes first.
- `node.place`: the same stop fields as in [GetStop](GetStop.md).

## Notes

- The result is a Relay-style connection (`edges` and `node`). The website doesn't request `pageInfo`.
- To show departures near the user, pass each `gtfsId` to [GetStopTimes](GetStopTimes.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
