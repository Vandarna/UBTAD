# GetVehicles

- Provider: `bdz-map-live-truenorth`
- Host: `bdz-map-live.truenorth.bg`
- What it does: returns the live position, delay, and next station of every BDZ train currently tracked.
- Status: Documented

| | |
|---|---|
| URL | `https://bdz-map-live.truenorth.bg/api/vehicles` |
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

One of 70 trains:

```json
{
  "source": "БДЖ Радар",
  "sourceUpdatedAt": "2026-12-09 20:24:09",
  "fetchedAt": "2026-12-09T18:25:19.000Z",
  "stale": false,
  "fallback": false,
  "rolloverProtected": false,
  "vehicles": [
    {
      "trainNumber": "10123",
      "lat": 42.664602,
      "lon": 23.41268,
      "delayMin": 0,
      "categoryId": 5,
      "categorySource": "timetable",
      "category": "PV",
      "categoryName": "Пътнически влак",
      "color": "#347a52",
      "currentStationId": "5216005",
      "currentStationName": "Искър",
      "nextStationId": "5216005",
      "nextStationName": "Искър",
      "locomotive": "30009",
      "wagonCount": 3,
      "plannedAt": "2026-12-09 20:24",
      "currentDepartureAt": "2026-12-09 20:24",
      "nextPlannedAt": null,
      "observedAt": "2026-12-09 20:24:09"
    }
  ]
}
```

### Fields that matter

- `trainNumber`: the public train number.
- `delayMin`: delay in minutes.
- `category`: train type code (`PV` passenger, `KPV` suburban, `BV` fast, and so on). `categorySource` says whether it came from the timetable or the radar.
- `currentStationId`, `nextStationId`: radar IDs. Match them to `radarId` in [GetStops](GetStops.md).
- `stale`, `fallback`: `true` when the upstream radar failed and the data is old.
- Times without a zone (`sourceUpdatedAt`, `plannedAt`, `observedAt`) are local Sofia time. `fetchedAt` is UTC.

## Notes

- `Cache-Control: public, max-age=10, stale-while-revalidate=30`. Refreshing every 15 to 30 seconds is enough.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
