# GetSiriStopMonitoring

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: returns vehicles approaching a stop (SIRI).
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/onebusaway-api-webapp/siri/stop-monitoring.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required (another origin got 403) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>` from [GetConfig](GetConfig.md) |
| `OperatorRef` | string | Yes | `SLIVEN` |
| `MonitoringRef` | string | Yes | Stop ID without `SLIVEN_` |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?key=<oba-key>&OperatorRef=SLIVEN&MonitoringRef=100`. Part of the first visit:

```json
{
  "LineRef": "SLIVEN_2007",
  "PublishedLineName": "9-Миролио",
  "DestinationName": "9 ДКЦ2 - нов цех Миролио",
  "Monitored": false,
  "VehicleLocation": {
    "Longitude": 26.31225,
    "Latitude": 42.67901
  },
  "VehicleRef": "SLIVEN_1007283467",
  "MonitoredCall": {
    "AimedArrivalTime": "2026-12-11T21:12:00.000+02:00",
    "ExpectedArrivalTime": "2026-12-11T21:12:00.000+02:00",
    "StopPointRef": "SLIVEN_100",
    "StopPointName": "Двата аслана"
  }
}
```

### Fields that matter

- Same fields as BusVarna's [GetSiriStopMonitoring](../../../busvarna/busvarna.com/endpoints/siri/GetSiriStopMonitoring.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
