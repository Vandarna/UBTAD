# PlanTrip

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: plans public transport trips between two points for a given date and time.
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

The query the website sends, with whitespace compressed:

```graphql
query PlanTrip($from: InputCoordinates!, $to: InputCoordinates!, $date: String, $time: String,
               $transportModes: [TransportMode], $numItineraries: Int) {
  plan(from: $from, to: $to, date: $date, time: $time,
       transportModes: $transportModes, numItineraries: $numItineraries) {
    itineraries {
      startTime endTime duration walkTime waitingTime walkDistance numberOfTransfers
      legs {
        mode startTime endTime
        from { name lat lon stop { gtfsId code } }
        to   { name lat lon stop { gtfsId code } }
        route { gtfsId shortName longName color textColor }
        legGeometry { points }
        distance duration
      }
    }
    routingErrors { code description }
  }
}
```

The JSON body around it:

```json
{
  "query": "query PlanTrip(...) { ... }",
  "variables": {
    "from": { "lat": 43.2047, "lon": 27.9105 },
    "to":   { "lat": 43.2141, "lon": 27.9147 },
    "date": "2026-12-10",
    "time": "09:00:00",
    "numItineraries": 2
  },
  "operationName": "PlanTrip"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `from`, `to` | `InputCoordinates!` | Yes | `{ "lat": ..., "lon": ... }` |
| `date` | `String` | No | `YYYY-MM-DD` in local time. Defaults to today. |
| `time` | `String` | No | `HH:MM:SS` in local time. Defaults to now. |
| `transportModes` | `[TransportMode]` | No | For example `[{ "mode": "BUS" }, { "mode": "WALK" }]` |
| `numItineraries` | `Int` | No | How many trip options to return |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. When no trip is found, `itineraries` is empty and `routingErrors` explains why. |

### Example

The second of two itineraries, with its last walking leg removed:

```json
{
  "data": {
    "plan": {
      "itineraries": [
        {
          "startTime": 1796886092000,
          "endTime": 1796886749000,
          "duration": 657,
          "walkTime": 357,
          "waitingTime": 0,
          "walkDistance": 402.34,
          "numberOfTransfers": 0,
          "legs": [
            {
              "mode": "WALK",
              "startTime": 1796886092000,
              "endTime": 1796886360000,
              "from": { "name": "Origin", "lat": 43.2047, "lon": 27.9105, "stop": null },
              "to": {
                "name": "ЦЕНТРАЛНА  ПОЩА / АПТ. САНИТА / TSENTRALNA POSHTA (SANITA)",
                "lat": 43.2069442,
                "lon": 27.910418,
                "stop": { "gtfsId": "VARNA_TRANSIT:1346", "code": "880095" }
              },
              "route": null,
              "legGeometry": { "points": "clufGugjiDAUOgAcATOBqALcAHiBPMBSHQ?KHa@T??" },
              "distance": 289.35,
              "duration": 268.0
            },
            {
              "mode": "BUS",
              "startTime": 1796886360000,
              "endTime": 1796886660000,
              "from": {
                "name": "ЦЕНТРАЛНА  ПОЩА / АПТ. САНИТА / TSENTRALNA POSHTA (SANITA)",
                "stop": { "gtfsId": "VARNA_TRANSIT:1346", "code": "880095" }
              },
              "to": {
                "name": "БИТОЛЯ /ЗА КВАРТАЛИ / BITOLYA",
                "stop": { "gtfsId": "VARNA_TRANSIT:1173", "code": "880118" }
              },
              "route": {
                "gtfsId": "VARNA_TRANSIT:54",
                "shortName": "13",
                "longName": "ЖП Гара - кв.Левски / Railway Station - Levski Qr",
                "color": "2825BD",
                "textColor": null
              },
              "legGeometry": { "points": "ezufGifjiDSHa@R_@Pa@JQ_@..." },
              "distance": 1176.88,
              "duration": 300.0
            }
          ]
        }
      ],
      "routingErrors": []
    }
  }
}
```

### Fields that matter

- `startTime`, `endTime`: Unix timestamps in milliseconds.
- `duration`, `walkTime`, `waitingTime`: seconds. `walkDistance` and `distance`: meters.
- `legs[].mode`: `WALK`, `BUS`, or `TROLLEYBUS`.
- `legs[].route`: `null` on walking legs.
- `from.name`, `to.name`: `"Origin"` and `"Destination"` when the point is a raw coordinate rather than a stop.
- `routingErrors[].code`: OpenTripPlanner's standard codes, such as `NO_TRANSIT_CONNECTION` and `OUTSIDE_BOUNDS`.

## Notes

- For short trips the first option can be walking only. Our first result was a 19-minute walk.
- Trip planning costs the server the most of any call. Don't plan on every keystroke. Wait until the user stops typing, and cache results by origin, destination, and minute.
- We expect points outside the [transport zone](../GetTransportZone.md) to return no trips. We haven't tested this.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
