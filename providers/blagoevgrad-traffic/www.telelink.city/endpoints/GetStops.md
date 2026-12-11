# GetStops

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: lists every stop with its code, coordinates, and the route patterns serving it.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/stops` |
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

One of 171 stops, with two of its 12 patterns kept:

```json
{
  "id": 1,
  "name": "Базата / Bazata",
  "wheelchairBoarding": 0,
  "code": "S01",
  "description": "Автобусна база",
  "latitude": 42.0000458,
  "longitude": 23.1059955,
  "patterns": [
    {
      "index": 1,
      "routeId": 1,
      "fromStopId": 1,
      "toStopId": 21,
      "direction": 0
    },
    {
      "index": 1,
      "routeId": 4,
      "fromStopId": 1,
      "toStopId": 92,
      "direction": 0
    }
  ]
}
```

### Fields that matter

- Same fields as the BurgasBus page [GetStops](../../../burgasbus/www.telelink.city/endpoints/GetStops.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
