# GetTimetable

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns a full day's timetable for one stop or one route.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/timetable/{stop|route}/{id}` |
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
| `date` | `YYYYMMDD` | No | Defaults to today in the city's timezone |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/timetable/stop/1000`. Two of 302 departures kept:

```json
{
  "stop": [
    "1000",
    "varna",
    [
      3
    ]
  ],
  "date": "20261209",
  "dates": [
    "20261209",
    "20261210",
    "20261211"
  ],
  "start": 1796767200000,
  "headsigns": [
    {
      "bg": "ЖП Гара",
      "en": "Railway Station"
    },
    {
      "bg": "Бл. 407",
      "en": "Vladislavovo bl. 407"
    }
  ],
  "routes": [
    {
      "route": [
        "22-3",
        "varna",
        "default"
      ],
      "directions": [
        {
          "headsign": 0,
          "variants": []
        },
        {
          "headsign": 1,
          "variants": [],
          "key": "12clvzs"
        }
      ]
    }
  ],
  "departures": [
    [
      2516,
      0,
      1
    ],
    [
      2530,
      2,
      1
    ]
  ],
  "current": "20261209",
  "cancelled": [],
  "alerts": []
}
```

### Fields that matter

- `start`: local midnight of `date`, in Unix milliseconds. Times in the response are seconds after it.
- Stop timetable `departures[]`: `[trip, route, direction, variants, time, platform]`. `route` indexes `routes`, `direction` indexes that route's `directions`, and `time` is seconds after `start`.
- Route timetable (`/timetable/route/{routeId}`): `directions[]` with `stops` (each `[stopArray, isBranch]`) and `trips[]` as `[trip, variants, times]`, where `times` has one entry per stop (seconds after `start`, or `null` where the trip doesn't stop).
- Route timetable example: the first trip of route 13 direction 0 was `[2481, [], [18000, 18060, 18180, 18300, 18360, 18480, 18540, 18720, 18900, null, null, null, null, null, null, null, 18960, 19080, 19140]]`.
- `headsigns`: shared list. Directions refer to it by index.
- `dates`: the dates you can request.
- `cancelled`, `skipped`: trips that won't run, or stops they'll miss.

## Notes

- The website caches each timetable for a minute.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
