# GetAnalytics

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns punctuality statistics for a city or a route: totals, per day, per hour, and per line.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/analytics` |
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
| `days` | number | No | Look back this many days. The website uses `30`. |
| `date` | `YYYYMMDD` | No | One day instead of a range |
| `from, to` | `YYYYMMDD` | No | A date range |
| `route` | string | No | One route ID |
| `hours` | `H-H` | No | Hours of the day, for example `6-9` |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/analytics?days=30`, shortened:

```json
{
  "dates": [
    "20261002",
    "20261003"
  ],
  "from": "20261109",
  "to": "20261208",
  "total": [
    65693,
    1562784,
    99000,
    0,
    420000,
    [
      280386,
      917422,
      265957,
      61831,
      32119,
      5069
    ],
    55000,
    178000,
    []
  ],
  "days": [
    [
      "20261109",
      [
        2300,
        56658,
        146000,
        60000,
        540000,
        [
          7958,
          32240,
          11591,
          3016,
          1715,
          138
        ],
        51000,
        259000,
        []
      ]
    ]
  ],
  "hours": [
    [
      0,
      [
        16,
        28,
        105000,
        60000,
        180000,
        [
          0,
          26,
          2,
          0,
          0,
          0
        ],
        152000,
        69000,
        []
      ]
    ]
  ],
  "lines": [
    [
      "12-3",
      [
        3633,
        84367,
        102000,
        0,
        360000,
        [
          8570,
          57041,
          15742,
          2194,
          707,
          113
        ],
        79000,
        175000,
        []
      ]
    ]
  ]
}
```

### Fields that matter

- Statistics arrays: `[trips, recorded, average, median, percentile90, groups, departed, arrived, occupancy]` (names from the website's code). `average`, `median`, and `percentile90` are delays in milliseconds.
- `groups`: six counts that split the recorded stops into delay bands. The band edges aren't in the response.
- `previous`: the same totals for the period before, for comparison.
- `dates`: days with data. `lines`: per-route statistics. `routes`: route arrays for the IDs used.

## Notes

- Only cities with `analytics: true` in [GetRegions](GetRegions.md) have this.
- The website caches results for 10 minutes.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
