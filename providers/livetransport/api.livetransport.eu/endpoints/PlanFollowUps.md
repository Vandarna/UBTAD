# PlanFollowUps

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: refines a planned itinerary: other departures for one ride, switching to one of them, and refreshing live times.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/leg-departures` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required. Only `https://livetransport.eu` is allowed. |
| Content-Type | `application/json;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `id` | string | Yes | The itinerary `id` from [GetPlan](GetPlan.md) |
| `leg` | number | Yes | Which ride, counting transit legs from `0` |
| `trip` | string | For `select-departure` | The trip to switch to |
| `lang` | `bg` or `en` | No |  |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/leg-departures?id=...&leg=0&lang=en`. Two of three departures:

```json
[
  {
    "trip": "18-3_1862_1927_20261210_0515",
    "route": [
      "18-3",
      "varna"
    ],
    "headsign": "Kazashko",
    "departure": 1796872800000,
    "scheduledDeparture": 1796872800000,
    "arrival": 1796873340000,
    "scheduledArrival": 1796873340000,
    "stops": 5,
    "realtime": false,
    "selected": true,
    "missed": false
  },
  {
    "trip": "41-3_1862_1923_20261210_0520",
    "route": [
      "41-3",
      "varna"
    ],
    "headsign": "Vladislavovo bl. 407",
    "departure": 1796873040000,
    "scheduledDeparture": 1796873040000,
    "arrival": 1796873760000,
    "scheduledArrival": 1796873760000,
    "stops": 6,
    "realtime": false,
    "selected": false,
    "missed": false
  }
]
```

### Fields that matter

- `/leg-departures`: other trips that could make this ride. `selected` marks the one in the itinerary, `missed` one you can no longer catch.
- `/select-departure?id=...&leg=0&trip={tripId}`: returns the whole itinerary rebuilt around that trip, with a new `id`.
- `/refresh-itinerary?id=...`: returns the itinerary with current live times. The website uses it for shared links and while an itinerary is open.

## Notes

- All three returned 200 on 2026-12-09.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
