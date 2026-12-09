# GetStop

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns one stop's name, public code, and coordinates.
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
  "query": "query GetStop($stopId: String!) { stop(id: $stopId) { gtfsId code name lat lon } }",
  "variables": { "stopId": "VARNA_TRANSIT:1875" },
  "operationName": "GetStop"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `stopId` | `String!` | Yes | A `FEED:ID` string such as `VARNA_TRANSIT:1875`. The public stop code won't work here. |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An unknown stop returns `"stop": null`. |

### Example

```json
{
  "data": {
    "stop": {
      "gtfsId": "VARNA_TRANSIT:1875",
      "code": "880952",
      "name": "ОБРЪЩАЧ ТРОЛЕИ АСПАРУХОВО / OBRASHTACH TROLEI ASPARUHOVO",
      "lat": 43.1814954,
      "lon": 27.8983781
    }
  }
}
```

### Fields that matter

- `gtfsId`: the internal ID that every other operation uses.
- `code`: the six-digit stop code (`88xxxx`) printed at the physical stop.

## Notes

- Stop data rarely changes. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
