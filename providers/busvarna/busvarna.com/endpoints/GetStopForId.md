# GetStopForId

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns one stop's details, the lines that serve it, and live arrivals as a SIRI stop monitoring response.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/stop-for-id` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `text/html;charset=utf-8`, but the body is JSON |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest` and `Referer: https://busvarna.com/`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `stopId` | string | Yes | For example `TASRUD_1142`, from [GetStopsWithinBounds](GetStopsWithinBounds.md) |
| `_` | number | No | jQuery cache buster. Ignored. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?stopId=TASRUD_1142`. One of 5 arrivals and one of 4 routes:

```json
{
  "siri": {
    "Siri": {
      "ServiceDelivery": {
        "ResponseTimestamp": "2026-12-09T21:08:53.666+02:00",
        "StopMonitoringDelivery": [
          {
            "MonitoredStopVisit": [
              {
                "MonitoredVehicleJourney": {
                  "LineRef": "TASRUD_7",
                  "DirectionRef": null,
                  "FramedVehicleJourneyRef": {
                    "DataFrameRef": "2026-12-09",
                    "DatedVehicleJourneyRef": "TASRUD_4210_169652_3_14"
                  },
                  "JourneyPatternRef": "TASRUD_843",
                  "VehicleMode": ["bus"],
                  "PublishedLineName": "14",
                  "OperatorRef": "TASRUD",
                  "OriginRef": "TASRUD_1068",
                  "DestinationRef": "TASRUD_1923",
                  "DestinationName": "Почивка - Владиславово / Pochivka - Vladislavovo",
                  "SituationRef": [],
                  "Monitored": true,
                  "VehicleLocation": { "Longitude": 27.904125, "Latitude": 43.216266 },
                  "Bearing": 145.15678,
                  "ProgressRate": "normalProgress",
                  "BlockRef": "TASRUD_7_3@20261209",
                  "VehicleRef": "TASRUD_EA0887AA",
                  "MonitoredCall": {
                    "AimedArrivalTime": "2026-12-09T21:22:00.000+02:00",
                    "ExpectedArrivalTime": "2026-12-09T21:16:28.000+02:00",
                    "ExpectedDepartureTime": "2026-12-09T21:16:28.000+02:00",
                    "Extensions": {
                      "Distances": {
                        "PresentableDistance": "на 2.1  км разстояние",
                        "DistanceFromCall": 2100.33,
                        "StopsFromCall": 4,
                        "CallDistanceAlongRoute": 8754.93
                      },
                      "Deviation": "-6"
                    },
                    "StopPointRef": "TASRUD_1142",
                    "VisitNumber": 1,
                    "StopPointName": "ГЕОРГИ ПЕТЛЕШЕВ / ЗА КВАРТАЛИ / GEORGI PETLESHEV"
                  },
                  "OnwardCalls": {}
                },
                "RecordedAtTime": "2026-12-09T21:08:25.000+02:00"
              }
            ],
            "ResponseTimestamp": "2026-12-09T21:08:53.666+02:00",
            "ValidUntil": "2026-12-09T21:09:53.666+02:00"
          }
        ],
        "SituationExchangeDelivery": []
      }
    }
  },
  "stop": {
    "routesAvailable": [
      {
        "directions": [
          {
            "directionId": "1",
            "destination": "ЖП Гара - Елпром / Railway Station - Elprom",
            "polylines": null,
            "stops": null,
            "hasUpcomingScheduledService": true
          }
        ],
        "description": "„Градски транспорт” ЕАД - гр. Варна",
        "shortName": "7",
        "longName": "ЖП Гара - Елпром / Railway Station - Elprom",
        "color": "E53494",
        "id": "TASRUD_60"
      }
    ],
    "stopIdsForRoute": [],
    "stopDirection": "W",
    "code": "880054",
    "longitude": 27.88425,
    "latitude": 43.22735,
    "name": "ГЕОРГИ ПЕТЛЕШЕВ / ЗА КВАРТАЛИ / GEORGI PETLESHEV",
    "id": "TASRUD_1142"
  }
}
```

### Fields that matter

- `MonitoredVehicleJourney.PublishedLineName`: the line number riders see. `LineRef` is an internal route ID, and the two differ: `TASRUD_7` is line 14 here.
- `MonitoredCall.AimedArrivalTime`, `ExpectedArrivalTime`: scheduled and live arrival, in local time with an offset.
- `MonitoredCall.Extensions.Deviation`: minutes off schedule as a string. `"-6"` matched an arrival about 6 minutes before the aimed time.
- `Extensions.Distances`: meters from the stop (`DistanceFromCall`), stops away (`StopsFromCall`), and a ready-made Bulgarian label (`PresentableDistance`).
- `VehicleLocation`, `Bearing`: the vehicle's position and heading.
- `stop.code`: the six-digit public stop code.
- `stop.routesAvailable`: every line at the stop, with color and destination.
- `ValidUntil`: one minute after the response. Don't refresh before then.

## Notes

- The server labels the body `text/html`. Parse it as JSON anyway.
- The `siri` part is the same as [GetSiriStopMonitoring](siri/GetSiriStopMonitoring.md), which needs a key. This endpoint doesn't.
- This is the live part of BusVarna. Refresh a stop at most once a minute, matching `ValidUntil`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
