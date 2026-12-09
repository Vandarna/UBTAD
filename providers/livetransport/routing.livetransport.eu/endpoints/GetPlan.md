# GetPlan

- Provider: `livetransport`
- Host: `routing.livetransport.eu`
- What it does: plans trips between two points in a city by walking and public transport.
- Status: Legacy. The website now uses [GetPlan on api.livetransport.eu](../../api.livetransport.eu/endpoints/GetPlan.md), which documents transit legs. This older planner returned only walking results in our tests.

| | |
|---|---|
| URL | `https://routing.livetransport.eu/{city}/plan` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `from` | `lat,lon` | Yes | For example `43.2047,27.9105` |
| `to` | `lat,lon` | Yes | |
| `lang` | string | No | `bg` was used |
| `modes` | comma list | No | GTFS route types to allow. We used `3,0,1,11` (bus, tram, metro, trolleybus). |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 520 | Cloudflare error page (HTML). Two longer trips in Varna returned this on 2026-12-09. |

### Example

`/varna/plan?from=43.2047,27.9105&to=43.2141,27.9147&lang=bg&modes=3,0,1,11`. The shape string is shortened:

```json
[
  {
    "id": "",
    "startTime": 1796840760000,
    "endTime": 1796842074000,
    "duration": 1320000,
    "transfers": 0,
    "legs": [
      {
        "mode": "walk",
        "startTime": 1796840760000,
        "endTime": 1796842074000,
        "duration": 1320000,
        "distance": 1550,
        "shape": "yc_lqAuuoft@G[UsEOcDrAcAuAwIaCoAuBcEwSc`ANI??..."
      }
    ]
  }
]
```

### Fields that matter

- The response is an array of itineraries.
- `startTime`, `endTime`, `duration`: milliseconds (Unix milliseconds for the times).
- `legs[].distance`: meters.
- `legs[].shape`: a Google encoded polyline with precision 6, not the usual 5. Decoded at precision 6, our sample starts at 43.204685, 27.910507 and ends at 43.214127, 27.914737.

## Notes

- Unknown: what caused the 520 errors. A short trip through a proxy also returned 200 later the same day.
- New code should use the planner on `api.livetransport.eu`. Its itineraries have the same top-level fields (`id`, `startTime`, `endTime`, `duration`, `transfers`, `legs`).
- Planning is expensive and the limit is 60 a minute. Don't plan on every keystroke, and cache results.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
