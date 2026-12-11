# GetRouteVehicles

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: returns the live vehicles on one route.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/vehicles/route/{routeId}` |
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

`/vehicles/route/1`:

```json
[
  {
    "routeId": 1,
    "patternIndex": 2,
    "patternHash": "6a4f36b8a115d7b2db69a4da3f77c68939a1651b78e713a6f4e73f80ad6d78d6",
    "direction": 0,
    "tripId": "5.3827",
    "vehicleId": "36",
    "label": "E7465HK",
    "headsign": "Рилци",
    "latitude": 42.0410995,
    "longitude": 23.0697098,
    "heading": 82.0999984741211,
    "speed": 4.475000381469727,
    "lastUpdated": "2026-12-11T18:32:43Z",
    "delaySeconds": 241,
    "currentStopId": 20,
    "stopStatus": "STOPPED_AT",
    "previousStopIndex": 22,
    "atStop": true,
    "nextStopArrival": "2026-12-11T18:33:01Z"
  }
]
```

### Fields that matter

- Same fields as the BurgasBus page [GetRouteVehicles](../../../burgasbus/www.telelink.city/endpoints/GetRouteVehicles.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
