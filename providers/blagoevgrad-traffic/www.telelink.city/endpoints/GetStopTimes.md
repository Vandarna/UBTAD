# GetStopTimes

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: returns the next departures from one stop, grouped by route and direction.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/stops/{stopId}/times` |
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

`/stops/1/times`. One of 10 groups:

```json
[
  {
    "route": {
      "routeId": 1,
      "index": 1
    },
    "times": [
      {
        "stopId": 1,
        "scheduledArrival": "2026-12-11T19:00:00Z",
        "scheduledDeparture": "2026-12-11T19:00:00Z",
        "arrivalDelay": 0,
        "departureDelay": 0,
        "realtime": false,
        "tripId": "5.3829",
        "headsign": "Рилци",
        "wheelchairAccessible": 2,
        "bikesAllowed": 2
      }
    ]
  }
]
```

### Fields that matter

- Same fields as the BurgasBus page [GetStopTimes](../../../burgasbus/www.telelink.city/endpoints/GetStopTimes.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
