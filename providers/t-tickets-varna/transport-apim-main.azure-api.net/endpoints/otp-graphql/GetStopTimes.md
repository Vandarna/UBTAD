# GetStopTimes

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the next departures from a stop, with scheduled times, live times, and delays.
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
  "query": "query GetStopTimes($stopId: String!, $numberOfDepartures: Int) { stop(id: $stopId) { gtfsId code name stoptimesWithoutPatterns(numberOfDepartures: $numberOfDepartures) { scheduledArrival realtimeArrival arrivalDelay scheduledDeparture realtimeDeparture departureDelay realtime realtimeState serviceDay headsign trip { gtfsId route { gtfsId shortName longName color textColor mode } } } } }",
  "variables": { "stopId": "VARNA_TRANSIT:1875", "numberOfDepartures": 5 },
  "operationName": "GetStopTimes"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `stopId` | `String!` | Yes | The stop's `gtfsId` |
| `numberOfDepartures` | `Int` | No | If you leave it out, OpenTripPlanner uses its default |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An unknown stop returns `"stop": null`. |

### Example

One of five departures:

```json
{
  "data": {
    "stop": {
      "gtfsId": "VARNA_TRANSIT:1875",
      "code": "880952",
      "name": "ОБРЪЩАЧ ТРОЛЕИ АСПАРУХОВО / OBRASHTACH TROLEI ASPARUHOVO",
      "stoptimesWithoutPatterns": [
        {
          "scheduledArrival": 65640,
          "realtimeArrival": 66311,
          "arrivalDelay": 671,
          "scheduledDeparture": 65640,
          "realtimeDeparture": 66311,
          "departureDelay": 671,
          "realtime": true,
          "realtimeState": "UPDATED",
          "serviceDay": 1796767200,
          "headsign": "Бл. 407 - Аспарухово / Vladislavovo bl. 407 - Asparuhovo",
          "trip": {
            "gtfsId": "VARNA_TRANSIT:4210_160978_6_11",
            "route": {
              "gtfsId": "VARNA_TRANSIT:27",
              "shortName": "88",
              "longName": "Аспарухово - Владиславово / Asparuhovo -Vladislavovo",
              "color": "D45500",
              "textColor": null,
              "mode": "TROLLEYBUS"
            }
          }
        }
      ]
    }
  }
}
```

### Fields that matter

- Departure time: add `realtimeDeparture` to `serviceDay` to get a Unix timestamp in seconds. `serviceDay` is local midnight in Sofia time.
- `arrivalDelay`, `departureDelay`: how many seconds late the vehicle is. Negative means early.
- `realtime`: `true` when live vehicle data exists for the trip. `realtimeState` uses OpenTripPlanner's standard values; we've seen `UPDATED`.
- `trip.gtfsId`: the trip ID. `trip.route` matches the routes from [GetRoutes](GetRoutes.md).

## Notes

- These times change every few seconds. Poll a stop at most once every 20 to 30 seconds, and only while someone is looking at it.
- Departures aren't always sorted by time. In our sample, 65700 came before 65640. Sort them yourself.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
