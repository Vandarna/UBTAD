# GetSiriVehicleMonitoring

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the live vehicles on one line, or one vehicle with its next few stops.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/siri/vehicle-monitoring.json` |
| Method | `GET` (redirects, see [siri/README.md](README.md#status-codes)) |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

The website uses two forms.

All vehicles on a line (map refresh):

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>` |
| `OperatorRef` | string | Yes | `TASRUD` |
| `LineRef` | string | Yes | Route ID without prefix. `60` for `TASRUD_60` (line 7). |
| `callback` | string | No | JSONP function name |

One vehicle (clicking a bus on the map):

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>` |
| `OperatorRef` | string | Yes | `TASRUD` |
| `VehicleRef` | string | Yes | Vehicle ID without prefix, for example `B8678HX` |
| `TripId` | string | Sent by the website | Trip ID with prefix |
| `MaximumNumberOfCallsOnwards` | number | No | The website sends `3` |
| `VehicleMonitoringDetailLevel` | string | No | `calls` adds `OnwardCalls` |

### Body

None.

## Response

### Status codes

See [siri/README.md](README.md#status-codes). Without `LineRef` or `VehicleRef`, or for a line with no tracked vehicles, the body is empty.

### Example

`?key=<oba-key>&OperatorRef=TASRUD&LineRef=60`. One of two vehicles:

```json
{
  "Siri": {
    "ServiceDelivery": {
      "ResponseTimestamp": "2026-12-09T21:54:01.602+02:00",
      "VehicleMonitoringDelivery": [
        {
          "VehicleActivity": [
            {
              "MonitoredVehicleJourney": {
                "LineRef": "TASRUD_60",
                "DirectionRef": null,
                "FramedVehicleJourneyRef": { "DataFrameRef": "2026-12-09", "DatedVehicleJourneyRef": "TASRUD_4210_149799_2_10" },
                "JourneyPatternRef": "TASRUD_714",
                "VehicleMode": ["bus"],
                "PublishedLineName": "7",
                "OperatorRef": "TASRUD",
                "DestinationName": "Елпром - ЖП Гара / Elprom - Railway Station",
                "Monitored": true,
                "VehicleLocation": { "Longitude": 27.927119, "Latitude": 43.214824 },
                "Bearing": 209.50719,
                "ProgressRate": "normalProgress",
                "BlockRef": "TASRUD_60_2@20261209",
                "VehicleRef": "TASRUD_B8678HX",
                "MonitoredCall": {
                  "AimedArrivalTime": "2026-12-09T21:57:00.000+02:00",
                  "ExpectedArrivalTime": "2026-12-09T21:55:36.000+02:00",
                  "Extensions": {
                    "Distances": { "PresentableDistance": "на < 1 спирка разстояние", "DistanceFromCall": 385.13, "StopsFromCall": 0, "CallDistanceAlongRoute": 8307.44 },
                    "Deviation": "-1"
                  },
                  "StopPointRef": "TASRUD_1216",
                  "StopPointName": "ЧАТАЛДЖА / ЗА ЦЕНТЪР / CHATALDZHA"
                },
                "OnwardCalls": {}
              },
              "RecordedAtTime": "2026-12-09T21:53:36.000+02:00"
            }
          ],
          "ResponseTimestamp": "2026-12-09T21:54:01.602+02:00",
          "ValidUntil": "2026-12-09T21:55:01.602+02:00"
        }
      ],
      "SituationExchangeDelivery": []
    }
  }
}
```

With the one-vehicle form and `VehicleMonitoringDetailLevel=calls`, `OnwardCalls.OnwardCall` lists the next stops (three were returned), each with `AimedArrivalTime`, `ExpectedArrivalTime`, `StopPointRef`, `StopPointName`, and `ArrivalPlatformName`, which held the six-digit stop code (`880552`).

### Fields that matter

See [siri/README.md](README.md#fields-that-matter). `MonitoredCall` is the vehicle's next stop.

## Notes

- `LineRef` must be the internal route number, not the line number riders see. Get it from `id` in [GetRoutesForAgency](../oba-rest/GetRoutesForAgency.md) and drop the `TASRUD_` prefix.
- An earlier test with `LineRef=7` (route `TASRUD_7`, line 14) returned an empty body, probably because no vehicle on that line was tracked at that moment.
- For every vehicle at once, use [GetVehiclesForAgency](../oba-rest/GetVehiclesForAgency.md).
- The website refreshes each visible line every 15 seconds. `ValidUntil` suggests once a minute is enough.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
