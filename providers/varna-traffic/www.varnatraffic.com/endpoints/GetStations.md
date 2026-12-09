# GetStations

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: lists every stop in the VarnaTraffic network with its coordinates.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/GetStations` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest`.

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

Two of 623 stops:

```json
[
  {
    "id": 37,
    "text": "с. ИГНАТИЕВО",
    "position": { "lat": 43.2478, "lon": 27.7668667 }
  },
  {
    "id": 655,
    "text": "РАЗКЛОН КАМЕНАР /за Варна/",
    "position": { "lat": 43.2498, "lon": 27.8919659 }
  }
]
```

### Fields that matter

- `id`: the stop ID. Pass it as `stationId` to [FindStationDevices](FindStationDevices.md).
- `text`: the stop name. A suffix in slashes gives the direction.
- `position.lat`, `position.lon`: coordinates.

## Notes

- About 65 KB. The server allows caching for a year and sends an ETag, so revalidate with `If-None-Match` instead of downloading it again.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
