# GetPlan

- Provider: `burgasbus`
- Host: `www.telelink.city`
- What it does: plans trips by bus and on foot between two points, with live delays on each bus leg.
- Status: Documented. Only the parameters the BurgasBus website sends are known.

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/{tenantId}/transport/planner/plan` |
| Method | `POST` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json` (request and response) |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Content-Type` | `application/json` | Yes | |
| `Accept` | `application/json, text/plain, */*` | No | What the website sends |

### Query parameters

None. The tenant ID goes in the path. Burgas: `949021bc-c2c0-43ad-a146-20e19bbc3649`.

### Body

```json
{
  "fromPlace": { "lat": 42.4960, "lon": 27.4720 },
  "toPlace": { "lat": 42.4580, "lon": 27.4120 },
  "maxWalkDistance": 1200,
  "walkingSpeed": 1
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `fromPlace`, `toPlace` | `{lat, lon}` | Yes | Start and end points |
| `maxWalkDistance` | number | Sent by the website | Meters. The website sends `1200`. |
| `walkingSpeed` | number | Sent by the website | The website sends `1`. Probably meters per second. Unconfirmed. |

The website's request had no date or time, and the plan started from the current time. We don't know the field names for planning a later trip.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

About 19 KB compressed. The response is Brotli-encoded (`Content-Encoding: br`) when the client accepts it. Shortened to one of six itineraries, two of its three legs, and two walking steps:

```json
{
  "plan": {
    "date": 1796852128,
    "itineraries": [
      {
        "duration": 1586,
        "startTime": 1796845130,
        "endTime": 1796846716,
        "walkTime": 716,
        "transitTime": 870,
        "waitingTime": 0,
        "walkDistance": 679.98,
        "walkLimitExceeded": false,
        "transfers": 0,
        "legs": [
          {
            "mode": "WALK",
            "route": "",
            "routeType": 99999,
            "startTime": 1796845130,
            "endTime": 1796845434,
            "realTime": false,
            "from": { "name": "Origin", "lat": 42.496, "lon": 27.472, "vertexType": "NORMAL" },
            "to": { "name": "Опера / Opera", "stopId": 149, "stopCode": "8Б", "lat": 42.494629, "lon": 27.470089, "vertexType": "TRANSIT" },
            "duration": 304,
            "transitLeg": false,
            "legGeometry": { "points": "m_kbG_ttfDlA_AbAfCFPHNv@pBBPDZThBHp@XI@B", "length": 12 },
            "steps": [
              { "distance": 50.41, "relativeDirection": "DEPART", "streetName": "Алеко Константинов", "absoluteDirection": "SOUTHEAST" },
              { "distance": 84.92, "relativeDirection": "RIGHT", "streetName": "Sv. Sv. Kiril i Metodiy", "absoluteDirection": "SOUTHWEST" }
            ]
          },
          {
            "mode": "BUS",
            "route": "Б2",
            "tripId": "3.12940",
            "routeId": 19,
            "routeType": 3,
            "startTime": 1796845434,
            "endTime": 1796846304,
            "departureDelay": 24,
            "arrivalDelay": 24,
            "realTime": true,
            "from": { "name": "Опера / Opera", "stopId": 149, "stopIndex": 9, "stopCode": "8Б" },
            "to": { "name": "Резвая / Rezvaya", "stopId": 139, "stopIndex": 14, "stopCode": "3Б" },
            "intermediateStops": [
              { "name": "Терминал Юг / Terminal Yug", "stopId": 147, "stopCode": "7Б", "lat": 42.4907167, "lon": 27.47432 }
            ],
            "duration": 870,
            "transitLeg": true,
            "legGeometry": { "points": "mvjbGcgtfD@AlM{F`DmAXSXUDgHxA[^aDU@???cEaCKVlVp@vGr@pEl@xEt@...", "length": 116 },
            "steps": []
          }
        ]
      }
    ]
  }
}
```

### Fields that matter

- `startTime`, `endTime`, and the `arrival` and `departure` fields: Unix seconds. Most OpenTripPlanner servers use milliseconds, so check before you convert.
- `duration`, `walkTime`, `transitTime`, `waitingTime`: seconds. `walkDistance`: meters.
- `legs[].mode`: `WALK` or `BUS`. Walking legs have `routeType: 99999` and an empty `route`.
- `legs[].route`: the line number riders see, such as `Б2` or `9`. `routeId` matches `id` in [GetRoutes](GetRoutes.md).
- `legs[].departureDelay`, `arrivalDelay`: seconds late. `realTime: true` means the delay is live.
- `from.stopId`, `to.stopId`: match `id` in [GetStops](GetStops.md). `stopCode` is the code shown at the stop.
- `legGeometry.points`: an encoded polyline with precision 5. `length` is the number of points.
- `steps[]`: turn-by-turn walking directions with street names.
- `plan.date`: a Unix timestamp about two hours after the first departure. Its meaning is unknown.

## Notes

- The response follows the OpenTripPlanner 1.x REST plan format, apart from the time units.
- Planning is expensive. Wait until the user has picked both points, and cache results by origin, destination, and minute.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
