# GetBdzTrips

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns the BDZ timetable as one row per train, with origin, destination, times, and the days it runs.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/trips` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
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

About 250 KB. One of 665 trains:

```json
[
  {
    "number": "201",
    "categoryId": "EV",
    "categoryName": "ЕВ",
    "categoryLongName": "Експресен влак",
    "operator": "BDZ",
    "color": "7b1fa2",
    "origin": "София",
    "destination": "Варна",
    "departure": "06:45",
    "arrival": "13:30",
    "stopCount": 9,
    "runsToday": false,
    "days": { "mon": true, "tue": true, "wed": true, "thu": true, "fri": true, "sat": true, "sun": true }
  }
]
```

### Fields that matter

- `number`: the train number, for [GetBdzTrain](GetBdzTrain.md).
- `departure`, `arrival`: local times at origin and destination.
- `days`: weekdays it normally runs. `runsToday` can still be `false` on a marked weekday, as here, so check it.
- `categoryId`: `EV` express, `BV` fast, `PV` passenger, `KPV` suburban, `MBV` international fast.

## Notes

- Useful for adding origin and destination to live trains from other sources, matched by train number.
- `Cache-Control: public, max-age=300, stale-while-revalidate=3600`, with an ETag. The timetable rarely changes in a day, so cache it for a few hours.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
