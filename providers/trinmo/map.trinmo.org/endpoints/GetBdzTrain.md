# GetBdzTrain

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns one train's full timetable for today, with its live position, delay at each stop, and locomotive.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/trains/{number}` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None. The train number goes in the path, for example `/trains/463`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`/trains/463`, about 11 KB. The `live` object has the same layout as one train in [GetBdzVehicles](GetBdzVehicles.md) and is cut here. The `locomotive` object is left out. One of 20 stops is shown:

```json
{
  "number": "463",
  "date": "20261209",
  "live": { "vehicleId": "BDZ-463", "delayMin": 0, "nextStopId": "260018" },
  "category": { "id": "MBV", "shortName": "МБВ", "longName": "Международен бърз влак", "color": "b00020" },
  "trip": {
    "tripId": "463-MBV-20261130",
    "serviceId": "463-MBV-20261130-20261210",
    "shapeId": "shape_db9de5a9f4053cc1",
    "origin": "Русе",
    "destination": "София",
    "departure": "14:25",
    "arrival": "20:41",
    "stopCount": 20,
    "runsToday": true,
    "durationMin": 376,
    "distanceKm": 396.7,
    "days": { "mon": false, "tue": false, "wed": true, "thu": true, "fri": false, "sat": false, "sun": false },
    "dateCount": 2
  },
  "wagonCount": 3,
  "delayMin": 0,
  "cancelled": false,
  "stops": [
    {
      "order": 1,
      "stopId": "420257",
      "name": "Иваново",
      "lat": 43.68418824,
      "lon": 25.95554869,
      "arrivalSec": 53280,
      "departureSec": 53340,
      "arrival": "14:48",
      "departure": "14:49",
      "stationId": 248,
      "stationKind": "ГАРА",
      "distanceKm": 21.4,
      "passed": true,
      "current": false,
      "actual": true,
      "skipped": false,
      "delayMin": 0,
      "estimatedArrival": null,
      "estimatedDeparture": null
    }
  ],
  "updates": { "entries": [], "notices": [] }
}
```

### Fields that matter

- `stops[]`: every stop in order, with scheduled times and `distanceKm` from the origin.
- `stops[].passed`, `current`: where the train is now. `actual: true` seems to mean the time came from a real observation rather than the timetable. Unconfirmed.
- `stops[].stationId`: a small internal number, different from `stopId`. Use `stopId` to match other endpoints.
- `trip.dateCount`: how many dates this timetable runs in the current period.
- `updates`: BDZ notices about this train. Empty in our sample.

## Notes

- `live` is the same object as in [GetBdzVehicles](GetBdzVehicles.md). If you already have the vehicles list, you only need this call for the stop list.
- `Cache-Control: no-store`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
