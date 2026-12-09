# OpenTripPlanner GraphQL

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: the OpenTripPlanner GTFS GraphQL API for Varna. It returns routes, stops, live departures, and trip plans.
- Status: Documented for the operations the website uses

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/otp/gtfs/v1` |
| Method | `POST`. `GET` returns 405. |
| Auth | None |
| CORS | Blocked, proxy required. Preflight only allows `https://tticketsvarna.bg`. |
| Content-Type | `application/json` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Content-Type` | `application/json` | Yes | |
| `Accept` | `application/graphql-response+json, application/json` | No | What the website sends |
| `Accept-Encoding` | `gzip` | No | Large responses come back gzipped, so make sure your client decompresses them |
| `Origin` | `https://tticketsvarna.bg` | No | Matters only for browser CORS |

The website doesn't send `X-Client-Id` or `X-Session-Id` to this endpoint.

### Query parameters

None.

### Body

Standard GraphQL over HTTP:

```json
{
  "query": "query GetStop($stopId: String!) { stop(id: $stopId) { gtfsId code name lat lon } }",
  "variables": { "stopId": "VARNA_TRANSIT:1875" },
  "operationName": "GetStop"
}
```

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Success, and also GraphQL errors. Always check for an `errors` array. |
| 405 | The request used `GET` |

### Example error

```json
{
  "errors": [
    {
      "message": "Validation error (FieldUndefined@[nope]) : Field 'nope' in type 'QueryType' is undefined",
      "locations": [{ "line": 1, "column": 3 }],
      "extensions": { "classification": "ValidationError" }
    }
  ]
}
```

### Fields that matter

IDs are `FEED:ID` strings, and the feed is `VARNA_TRANSIT`:

| Kind | Example |
|---|---|
| Route | `VARNA_TRANSIT:27` |
| Stop | `VARNA_TRANSIT:1875`. The six-digit code printed at the stop is a separate field, for example `880952`. |
| Trip | `VARNA_TRANSIT:4210_160978_5_12` |
| Pattern | `VARNA_TRANSIT:27::01` |

- Shapes (`patternGeometry.points`, `legGeometry.points`) are Google encoded polylines with precision 5.
- Stop times are seconds after the midnight given in `serviceDay`, which is a Unix timestamp in seconds. Trip plan `startTime` and `endTime` are Unix timestamps in milliseconds.
- Stop and route names hold Bulgarian and Latin text in one string: `"ОБРЪЩАЧ ТРОЛЕИ АСПАРУХОВО / OBRASHTACH TROLEI ASPARUHOVO"`.

## Notes

- Responses carry `X-Cache: MISS`, so a cache sits in front of OpenTripPlanner.
- This looks like the standard OpenTripPlanner 2 schema, so other standard queries probably work. We've only documented the seven the website uses. Stick to those to keep the load down.

## Operations

| Page | Operation |
|---|---|
| [GetRoutes](GetRoutes.md) | `GetRoutes` |
| [GetRouteWithPatterns](GetRouteWithPatterns.md) | `GetRouteWithPatterns` |
| [GetStop](GetStop.md) | `GetStop` |
| [GetStopTimes](GetStopTimes.md) | `GetStopTimes` |
| [GetStopsByBbox](GetStopsByBbox.md) | `GetStopsByBbox` |
| [NearestStops](NearestStops.md) | `NearestStops` |
| [PlanTrip](PlanTrip.md) | `PlanTrip` |

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
