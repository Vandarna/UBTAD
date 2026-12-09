# GetDispatches

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns what actually ran: which vehicle did which trip on which duty, with delays at each stop.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/dispatches` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required. Only `https://livetransport.eu` is allowed. |
| Content-Type | `application/json;charset=utf-8` |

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
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/dispatches`, shortened. It lists 35 routes and 175 vehicles:

```json
{
  "routes": [
    [
      "17-3",
      "varna"
    ],
    [
      "22-3",
      "varna"
    ]
  ],
  "vehicles": [
    "3/0210",
    "3/0213"
  ]
}
```

### Fields that matter

- `/dispatches`: the routes and vehicles that have records.
- `/dispatches/route/{routeId}`: `{brigades, dates}` with records. `/dispatches/vehicle/{vehicleId}`: `{dates}`.
- `/dispatches/executions?date=YYYYMMDD&route={routeId}` or `&vehicle={vehicleId}`: one array per trip run, `[trip, route, brigade, vehicle, headsign, first, last, end, stops, driverChange]`. Route `148-3` had 139 on 2026-12-09.
- `/dispatches/execution?vehicle={vehicleId}&date=YYYYMMDD&trip={tripId}`: one run in detail: `route`, `brigade`, `headsign`, `previous` (the vehicle's trip before), and `stops[]` as `[stop, name, code, arrival, departure, delay, arrivalDelay, occupancy, driverChange]`.
- Example execution stop: `["1068", {"bg": "Почивка /заминаващи/", "en": "Pochivka"}, "880524", 1796850000000, 1796850000000, 88000, 88000, null]`.

## Notes

- Only cities with `dispatches: true` in [GetRegions](GetRegions.md) have these.
- History goes back about two months (69 dates for route `148-3`).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
