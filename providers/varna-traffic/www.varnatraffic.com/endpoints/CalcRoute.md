# CalcRoute

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: plans a trip by bus or trolleybus between two points in Varna.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/CalcRoute` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `startLat`, `startLon` | number | Yes | Start point |
| `endLat`, `endLon` | number | Yes | End point |
| `walkSpeed` | number | Sent by clients | We used `5`. Probably km/h. |
| `transferBuffer` | number | Sent by clients | We used `2`. Probably minutes to allow for a transfer. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. When no transit trip is found, the route is a single walking leg and `transfersCount` is `-1`. |

### Example

From Asparuhovo (43.1815, 27.8984) to Vladislavovo (43.2517, 27.8511). The stop list on the bus leg is cut to two:

```json
{
  "routeSummary": { "transfersCount": 0, "totalТravellingTime": 45, "fare": "1.00" },
  "route": [
    { "id": -1, "name": "&nbsp;", "link": "javascript:;", "time": "20:29", "distance": 1, "travellingTime": 0, "transportType": "walking" },
    {
      "id": 952,
      "line": 88,
      "currentLines": [88],
      "nextLines": null,
      "name": "Обръщач тролеи Аспарухово",
      "link": "/Station/Index/952",
      "time": "20:30",
      "stops": [
        { "id": 102, "name": "ЦЕНТЪР/Аспарухово/ /за Варна/", "time": "20:30" },
        { "id": 313, "name": "НАРОДНИ БУДИТЕЛИ /за Варна/", "time": "20:31" }
      ],
      "distance": "14.7",
      "travellingTime": 45,
      "transportType": "trolley",
      "fare": "1.00"
    },
    { "id": 233, "name": "Бл 407 /Вл-вово/", "link": "/Station/Index/233", "time": "21:15", "distance": 51, "travellingTime": 1, "transportType": "walking" },
    { "id": -2, "name": "&nbsp;", "link": "javascript:;", "time": "21:15" }
  ],
  "points": [
    { "points": [{ "lat": 43.1815, "lon": 27.8984 }, { "lat": 43.1815, "lon": 27.8984165 }], "type": 0 },
    { "points": [{ "lat": 43.1815, "lon": 27.8984165 }, { "lat": 43.1810951, "lon": 27.8981857 }], "type": 1 },
    { "points": [{ "lat": 43.2514, "lon": 27.8506165 }, { "lat": 43.2517, "lon": 27.8511 }], "type": 0 }
  ]
}
```

The transit leg listed 29 stops and its `points` array had 249 points. Two of each are shown.

### Fields that matter

- `route[]`: the legs in order. `id: -1` is the start, `id: -2` is the end, and other IDs are stops from [GetStations](GetStations.md).
- `route[].line`: the line number for a transit leg.
- `route[].transportType`: `walking` or the vehicle type. Our trolleybus leg said `trolley`.
- `route[].distance`: a number of meters on walking legs, but a string on the transit leg (`"14.7"`, which looks like kilometers).
- `routeSummary.totalТravellingTime`: total minutes. The key contains a Cyrillic `Т`, not a Latin `T`, so a lookup on `totalTravellingTime` will miss it.
- `routeSummary.fare`: the fare as a string. The response doesn't name the currency.
- `points[]`: drawing geometry. `type: 0` is walking and `type: 1` is a transit leg.
- `name`: some legs contain HTML entities such as `&nbsp;`.

## Notes

- A short trip (about 1 km) returned a walking route with `transfersCount: -1` and `totalТravellingTime: 0`.
- Cache results by origin, destination, and minute. Don't plan on every keystroke.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
