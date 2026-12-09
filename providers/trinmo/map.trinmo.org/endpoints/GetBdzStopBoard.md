# GetBdzStopBoard

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns every train calling at one station on one date, with scheduled times and live estimates.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/stops/{stopId}/board` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `date` | `YYYYMMDD` | No | Defaults to today, we assume. Note there are no dashes. |

`stopId` goes in the path. It's the BDZ ID from [GetBdzStops](GetBdzStops.md), for example `160002` for Sofia central.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`/stops/160002/board?date=20261209`, about 50 KB. One of 133 departures:

```json
{
  "date": "20261209",
  "nowSec": 73568,
  "stop": {
    "stopId": "160002",
    "stop_code": "160002",
    "name": "София",
    "lat": 42.71222049,
    "lon": 23.32122604,
    "uic": "160002",
    "plc": "16000",
    "kind": "ГАРА",
    "stationType": "Участъкова",
    "nameLatin": null,
    "division": "СФ"
  },
  "departures": [
    {
      "number": "30111",
      "categoryId": "PV",
      "categoryName": "ПВ",
      "operator": "BDZ",
      "color": "3b7e3b",
      "origin": "София",
      "destination": "Карлово",
      "terminus": false,
      "originating": true,
      "arrivalSec": 18900,
      "departureSec": 18900,
      "arrival": "05:15",
      "departure": "05:15",
      "estimatedArrival": null,
      "estimatedDeparture": null,
      "delayMin": null,
      "skipped": false,
      "cancelled": false,
      "live": false
    }
  ]
}
```

### Fields that matter

- `departures[]`: the whole day, including trains that have already left. Compare `departureSec` with `nowSec` (seconds since local midnight) to hide past ones.
- `terminus`, `originating`: whether the train ends or starts at this station.
- `estimatedArrival`, `estimatedDeparture`, `delayMin`: filled only when `live` is `true`.

## Notes

- `Cache-Control: no-store`. Refresh while the board is open, no more than every 30 seconds.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
