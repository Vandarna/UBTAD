# GetVehiclesForAgency

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: lists every vehicle the server knows about (REST).
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/onebusaway-api-webapp/api/where/vehicles-for-agency/SLIVEN.json` |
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

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

One of 35 vehicles:

```json
{
  "lastLocationUpdateTime": 1797013495000,
  "lastUpdateTime": 1797013495000,
  "location": {
    "lat": 42.69371032714844,
    "lon": 26.345930099487305
  },
  "phase": "in_progress",
  "status": "SCHEDULED",
  "tripId": "",
  "tripStatus": null,
  "vehicleId": "SLIVEN_4323"
}
```

### Fields that matter

- Same fields as BusVarna's [GetVehiclesForAgency](../../../busvarna/busvarna.com/endpoints/oba-rest/GetVehiclesForAgency.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
