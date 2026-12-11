# GetSiriVehicleMonitoring

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: returns live vehicles on a line (SIRI).
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/onebusaway-api-webapp/siri/vehicle-monitoring.json` |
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
| `key` | string | Yes | `<oba-key>` |
| `OperatorRef` | string | Yes | `SLIVEN` |
| `LineRef` | string | Yes | Route ID without `SLIVEN_` |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?key=<oba-key>&OperatorRef=SLIVEN&LineRef=2004` (line 114), in the evening:

```json
{
  "Siri": {
    "ServiceDelivery": {
      "ResponseTimestamp": "2026-12-11T20:34:40.842+02:00",
      "VehicleMonitoringDelivery": [
        {
          "VehicleActivity": [],
          "ResponseTimestamp": "2026-12-11T20:34:40.842+02:00",
          "ValidUntil": "2026-12-11T20:35:40.842+02:00"
        }
      ],
      "SituationExchangeDelivery": []
    }
  }
}
```

### Fields that matter

- Same fields as BusVarna's [GetSiriVehicleMonitoring](../../../busvarna/busvarna.com/endpoints/siri/GetSiriVehicleMonitoring.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
