# GetPlan

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: plans trips between two places by walking and public transport.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/plan` |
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
| `from` | `lat,lon` or a reference | Yes | A reference is `stop:{city}:{stopId}` or `vehicle:{vehicleId}` |
| `to` | `lat,lon` or a reference | Yes |  |
| `lang` | `bg` or `en` | No | Names in the response |
| `time` | Unix ms | No | Leave out to plan from now |
| `arriveBy` | `true` or `false` | No | With `time` |
| `modes` | comma list | No | GTFS route types to allow |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/plan?from=43.2047,27.9105&to=43.2251,27.8853&lang=bg`. One of 6 itineraries, with two stops kept on the transit leg:

```json
{
  "id": "W1s0My4yMDQ3LDI3LjkxMDVdLFs0My4yMjUxLDI3Ljg4NTNdLFtbInZhcm5hIiwiMTgtM18xODYyXzE5MjdfMjAyNjEyMTBfMDUxNSIsMyw4XV1d",
  "startTime": 1796872560000,
  "endTime": 1796873880000,
  "duration": 1320000,
  "transfers": 0,
  "legs": [
    {
      "mode": "walk",
      "startTime": 1796872560000,
      "endTime": 1796872800000,
      "duration": 240000,
      "distance": 280,
      "shape": "wd_lqAguoft@|Ai@o@qE??gShG??kBl@??uDV??uNjJiE|BP~NLjJD`Dv@vB??iAnD??K`@_Oz^??eAf@??yBsGyGyRdCoB"
    },
    {
      "mode": "transit",
      "startTime": 1796872800000,
      "endTime": 1796873340000,
      "scheduledStartTime": 1796872800000,
      "scheduledEndTime": 1796873340000,
      "duration": 540000,
      "realtime": false,
      "route": [
        "18-3",
        "varna",
        "default"
      ],
      "headsign": "с. Казашко",
      "stops": [
        {
          "id": "1016",
          "city": "varna",
          "name": "Централна Поща",
          "location": [
            43.20592,
            27.90951
          ],
          "arrival": 1796872800000,
          "departure": 1796872800000,
          "scheduledArrival": 1796872800000,
          "scheduledDeparture": 1796872800000
        },
        {
          "id": "1303",
          "city": "varna",
          "name": "Тракия /за квартали/",
          "location": [
            43.21174,
            27.90704
          ],
          "arrival": 1796872980000,
          "departure": 1796872980000,
          "scheduledArrival": 1796872980000,
          "scheduledDeparture": 1796872980000
        }
      ],
      "shape": "otalqAutmft@[aAsDcLgEcLsDcLsDcLgE{JsI~CsIrD_IfEsIfE_IrDsIrD_..."
    }
  ]
}
```

### Fields that matter

- `id`: base64 of a JSON array with the two places and each ride as `[city, tripId, fromStopIndex, toStopIndex]`. Pass it to the follow-up calls in [PlanFollowUps](PlanFollowUps.md).
- Times are Unix milliseconds. `duration` is milliseconds. `distance` is meters.
- `legs[].mode`: `walk` or `transit`. Transit legs have `route`, `headsign`, `stops`, and `realtime`.
- `shape`: encoded polyline with precision 6.

## Notes

- This is the planner the website uses now. The older one on [routing.livetransport.eu](../../routing.livetransport.eu/) still answers.
- Only cities with `tripPlanner: true` in [GetRegions](GetRegions.md) have this.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
