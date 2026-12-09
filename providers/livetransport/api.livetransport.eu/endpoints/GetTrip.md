# GetTrip

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns one trip's stops with scheduled and live times, the vehicle running it, and its shape.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/trip/{tripId}` |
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
| `trip` | string | No | The trip the website already shows. Sent on refreshes. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/trip/148-3_1068_1923_20261209_2300`. Two of 30 stops and two of the itinerary stops kept:

```json
{
  "stops": [
    [
      [
        1796850000000,
        88000
      ],
      [
        1796850000000,
        88000
      ]
    ],
    [
      [
        1796850060000,
        49000
      ],
      [
        1796850060000,
        49000
      ]
    ]
  ],
  "vehicle": [
    "3/2682",
    4
  ],
  "nextStop": 23,
  "alerts": [],
  "trip": [
    "148-3_1068_1923_20261209_2300",
    "varna"
  ],
  "itinerary": [
    [
      [
        [
          "1068",
          "varna"
        ],
        0
      ],
      [
        [
          "963",
          "varna"
        ],
        0
      ]
    ],
    "acxfGohsiDGUHYNO^FFrADv@Dn@Dp@Bn@Dn@Bp@@n@?p@Ap@An@?p@Ap@?n@..."
  ]
}
```

### Fields that matter

- `stops[]`: one entry per stop, `[arrival, departure, platform, track, alerts, occupancy, driverChange]`. `arrival` and `departure` are `[scheduledMs, delayMs, status]`.
- `vehicle`: `[vehicleId, progress, occupancy]`, or `null` when no vehicle is on the trip.
- `nextStop`: index into `stops` of the vehicle's next stop.
- `trip`: `[id, city, route, headsign, shortName, brigade, firstStop, lastStop, distance, start, end]`.
- `itinerary`: `[stops, shape]`. Each stop is `[stopArray, type, platform, headsign]`. `type` is `0` regular, `1` request stop, `2` no pickup, `4` no drop-off.
- Trip IDs end in `_YYYYMMDD_HHMM`, the service date and start time.

## Notes

- `/{city}/vehicle/{vehicleId}/trip` returns the same object for the trip a vehicle is running. The vehicle ID is URL-encoded, so `3/2682` becomes `3%2F2682`.
- Status values in time arrays: `0` scheduled, `1` on this trip, `2` on the previous trip, `3` cancelled.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
