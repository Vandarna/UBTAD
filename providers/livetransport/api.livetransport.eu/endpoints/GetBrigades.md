# GetBrigades

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns a route's duties (brigades) for a day, and the trips one duty runs with the vehicles that ran them.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/brigades/{routeId}` |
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
| `date` | `YYYYMMDD` | Yes as sent by the website |  |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/brigades/13-3?date=20261209`. Two of 6 duties, two trips each:

```json
[
  {
    "brigade": "1",
    "trips": [
      [
        1796785200000,
        1796786340000
      ],
      [
        1796786400000,
        1796787540000
      ]
    ]
  },
  {
    "brigade": "2",
    "trips": [
      [
        1796785200000,
        1796786340000
      ],
      [
        1796787000000,
        1796788140000
      ]
    ]
  }
]
```

### Fields that matter

- `brigade`: the duty number. It's the same as the trip array's `brigade` slot.
- `trips[]`: `[startMs, endMs]` for each trip on the duty.
- `/{city}/brigade/{routeId}/{brigade}?date=YYYYMMDD` lists one duty's trips with what actually ran: each item is `{trip, executions}`, and `executions[]` is `{vehicle, start, end}` with `start` and `end` as `[timeMs, delayMs]` or `null`. `/varna/brigade/148-3/5?date=20261209` returned 16 trips.

## Notes

- A brigade is a vehicle's working day on a route. The website calls them duties.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
