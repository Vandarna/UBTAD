# PostNearbyBusStops

- Provider: `transport-ruse`
- Host: `transport.obshtinaruse.bg`
- What it does: returns the stops near a point, with every route serving each stop and that route's stop sequence.
- Status: Documented

| | |
|---|---|
| URL | `https://transport.obshtinaruse.bg/Map/GetNearbyBusStops` |
| Method | `POST` |
| Auth | Cookie / session (anti-forgery token plus its cookie) |
| CORS | Not tested. The site calls it from its own pages. |
| Content-Type | Request `application/x-www-form-urlencoded; charset=utf-8`, response `application/json; charset=utf-8` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Cookie` | the anti-forgery cookie from `GET /Map` | Yes | |
| `Content-Type` | `application/x-www-form-urlencoded; charset=utf-8` | Yes | |

### Query parameters

None.

### Body

Form fields, as jQuery sends them:

| Field | Value | Notes |
|---|---|---|
| `__RequestVerificationToken` | `<token>` | From the hidden input of the same name on `/Map` |
| `coordinates[Latitude]` | `43,8356` | Comma as the decimal separator |
| `coordinates[Longitude]` | `25,9657` | |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

Near the city center (43.8356, 25.9657). One of two stops, one of its three routes, and two of that route's stop entries:

```json
[
  {
    "busStop": {
      "BusStopID": 159,
      "BusStopLat": "43.83379383",
      "BusStopLong": "25.9618745",
      "BusStopNumber": 175,
      "BusStopName": "Верила - юг",
      "BusStopRadius": 1,
      "BusStopStatus": 1,
      "BusStopAudioID": 159,
      "BusStopAudioName": "174-verila"
    },
    "Routes": [
      {
        "RouteID": 342,
        "RouteStatus": 1,
        "LineName": "А3: Чародейка-юг - Метро от 16.09.2024 г. до 31.12.2026 г.",
        "ShortLineName": "3",
        "VehicleType": 2,
        "NodeSequence": [
          { "RouteID": 342, "BusStopID": 75, "TimeOffset": 4, "SequenceNumber": 2 },
          { "RouteID": 342, "BusStopID": 159, "TimeOffset": 2, "SequenceNumber": 4 }
        ]
      }
    ]
  }
]
```

### Fields that matter

- `busStop.BusStopID`: the stop ID for [GetRouteScheduleAtStop](GetRouteScheduleAtStop.md). `BusStopNumber` is the public stop number.
- `BusStopLat`, `BusStopLong`: strings with a dot, unlike the request.
- `Routes[].RouteID`: the route ID for [GetRouteScheduleAtStop](GetRouteScheduleAtStop.md).
- `Routes[].LineName`: the line code, its name, and its validity period in one string. The website takes the text between the first character and the colon as the line number. `ShortLineName` already has it.
- `NodeSequence[]`: the route's stops. They aren't sorted. Sort by `SequenceNumber`. `TimeOffset` is probably minutes from the previous stop.
- `VehicleType`: a number. Its meaning isn't documented.

## Notes

- About 11 KB for two stops, because each route carries its full stop list.
- The token comes with the `/Map` page. Load the page once, keep the cookie, and reuse both.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
