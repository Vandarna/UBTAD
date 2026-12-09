# GetStopsByBbox

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns every stop inside a latitude and longitude rectangle. The website uses it for the map.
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
  "query": "query GetStopsByBbox($minLat: Float!, $minLon: Float!, $maxLat: Float!, $maxLon: Float!) { stopsByBbox(minLat: $minLat, minLon: $minLon, maxLat: $maxLat, maxLon: $maxLon) { gtfsId code name lat lon } }",
  "variables": { "minLat": 43.2, "minLon": 27.9, "maxLat": 43.21, "maxLon": 27.92 },
  "operationName": "GetStopsByBbox"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `minLat` | `Float!` | Yes | South edge |
| `minLon` | `Float!` | Yes | West edge |
| `maxLat` | `Float!` | Yes | North edge |
| `maxLon` | `Float!` | Yes | East edge |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty area returns `[]`. |

### Example

One of 30 stops in the rectangle above, which is about 1.1 km by 1.6 km:

```json
{
  "data": {
    "stopsByBbox": [
      {
        "gtfsId": "VARNA_TRANSIT:1186",
        "code": "880191",
        "name": "МАТРОСКИ КЛУБ / MATROSKI KLUB",
        "lat": 43.2048,
        "lon": 27.9089
      }
    ]
  }
}
```

### Fields that matter

- Each stop has the same fields as in [GetStop](GetStop.md).

## Notes

- [GetTransportZone](../GetTransportZone.md) gives the whole service area. Don't request the whole area every time the map moves. Request the visible part, or fetch every stop once and cache the list.
- Stop data rarely changes.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
