# GetRoutes

- Provider: `bus-plovdiv-truenorth`
- Host: `www.bus.plovdiv.truenorth.bg`
- What it does: lists every line and direction with its stops in order and the start and end time of each trip.
- Status: Documented

| | |
|---|---|
| URL | `https://www.bus.plovdiv.truenorth.bg/routes_weekday.json` or `/routes_weekend.json` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

None are required.

### Query parameters

None. Pick the file by day: weekend on Saturday and Sunday, weekday otherwise.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The file |

### Example

`routes_weekday.json`, about 157 KB. One of 70 route directions, with three of each list kept:

```json
[
  {
    "line": "1",
    "direction": "АПК Карловско шосе",
    "startStopId": "1000",
    "endStopId": "55",
    "stopIds": ["1000", "417", "29"],
    "departures": ["05:30", "05:58", "06:12"],
    "arrivals": ["06:37", "07:05", "07:19"],
    "routeId": "1-АПК Карловско шосе-1000-55-0"
  }
]
```

This direction had 29 stops and 67 trips.

### Fields that matter

- `line`: the line number. The weekday file had 29 lines in 70 directions, the weekend file 29 lines in 60.
- `stopIds`: stops in order, from [GetStops](GetStops.md).
- `departures[i]`, `arrivals[i]`: trip `i`'s start time at `startStopId` and end time at `endStopId`, local `HH:MM`. Times at the stops in between aren't in the file.
- `routeId`: `{line}-{direction}-{startStopId}-{endStopId}-{n}`. It matches `routeId` in [GetLineRoutes](GetLineRoutes.md).

## Notes

- The weekend file is about 92 KB.
- Static files, last modified in June 2025.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
