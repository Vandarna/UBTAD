# GetVehicles

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: returns every vehicle in service with position, delay, and next stop.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/vehicles` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

One of 5 vehicles:

```json
{
  "routeId": 1,
  "patternIndex": 2,
  "tripId": "5.3827",
  "vehicleId": "36",
  "label": "E7465HK",
  "headsign": "Рилци",
  "delaySeconds": 241,
  "nextStopArrival": "2026-12-11T18:33:01Z",
  "latitude": 42.0410995,
  "longitude": 23.0697098,
  "heading": 82.0999984741211,
  "speed": 4.475000381469727,
  "lastUpdated": "2026-12-11T18:32:43Z",
  "stopId": 20,
  "stopStatus": "STOPPED_AT"
}
```

### Fields that matter

- Same fields as the BurgasBus page [GetVehicles](../../../burgasbus/www.telelink.city/endpoints/GetVehicles.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
