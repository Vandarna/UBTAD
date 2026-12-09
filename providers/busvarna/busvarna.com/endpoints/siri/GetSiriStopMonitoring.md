# GetSiriStopMonitoring

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the vehicles approaching one stop, with scheduled and expected arrival times.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/siri/stop-monitoring.json` |
| Method | `GET` (redirects, see [siri/README.md](README.md#status-codes)) |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>` |
| `OperatorRef` | string | Yes | `TASRUD` |
| `MonitoringRef` | string | Yes | Stop ID without prefix, for example `1142` for `TASRUD_1142` |
| `callback` | string | No | JSONP function name |

### Body

None.

## Response

### Status codes

See [siri/README.md](README.md#status-codes).

### Example

`?key=<oba-key>&OperatorRef=TASRUD&MonitoringRef=1142`. One of three visits:

```json
{
  "Siri": {
    "ServiceDelivery": {
      "ResponseTimestamp": "2026-12-09T21:54:01.228+02:00",
      "StopMonitoringDelivery": [
        {
          "MonitoredStopVisit": [
            {
              "MonitoredVehicleJourney": {
                "LineRef": "TASRUD_7",
                "DirectionRef": null,
                "FramedVehicleJourneyRef": { "DataFrameRef": "2026-12-09", "DatedVehicleJourneyRef": "TASRUD_4210_169652_5_13" },
                "JourneyPatternRef": "TASRUD_843",
                "VehicleMode": ["bus"],
                "PublishedLineName": "14",
                "OperatorRef": "TASRUD",
                "OriginRef": "TASRUD_1068",
                "DestinationRef": "TASRUD_1923",
                "DestinationName": "Почивка - Владиславово / Pochivka - Vladislavovo",
                "Monitored": true,
                "VehicleLocation": { "Longitude": 27.897354, "Latitude": 43.221259 },
                "Bearing": 140.76268,
                "ProgressRate": "normalProgress",
                "BlockRef": "TASRUD_7_5@20261209",
                "VehicleRef": "TASRUD_B8683HX",
                "MonitoredCall": {
                  "AimedArrivalTime": "2026-12-09T22:02:00.000+02:00",
                  "ExpectedArrivalTime": "2026-12-09T21:57:59.000+02:00",
                  "ExpectedDepartureTime": "2026-12-09T21:57:59.000+02:00",
                  "Extensions": {
                    "Distances": {
                      "PresentableDistance": "на 1.3  км разстояние",
                      "DistanceFromCall": 1299.45,
                      "StopsFromCall": 2,
                      "CallDistanceAlongRoute": 8754.93
                    },
                    "Deviation": "-4"
                  },
                  "StopPointRef": "TASRUD_1142",
                  "VisitNumber": 1,
                  "StopPointName": "ГЕОРГИ ПЕТЛЕШЕВ / ЗА КВАРТАЛИ / GEORGI PETLESHEV"
                },
                "OnwardCalls": {}
              },
              "RecordedAtTime": "2026-12-09T21:53:34.000+02:00"
            }
          ],
          "ResponseTimestamp": "2026-12-09T21:54:01.228+02:00",
          "ValidUntil": "2026-12-09T21:55:01.228+02:00"
        }
      ],
      "SituationExchangeDelivery": []
    }
  }
}
```

### Fields that matter

See [siri/README.md](README.md#fields-that-matter). `RecordedAtTime` is when the vehicle last reported.

## Notes

- Every visit in our sample was a tracked vehicle (`Monitored: true`). For a list that also covers scheduled-only departures, use [GetArrivalsAndDeparturesForStop](../oba-rest/GetArrivalsAndDeparturesForStop.md).
- Refresh at most once a minute, matching `ValidUntil`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
