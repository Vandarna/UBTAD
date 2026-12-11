# FindNearestStations

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: returns the stops within a range of a point, with their distance.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/FindNearestStations` |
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
| `lat`, `lon` | number | Yes | The user's position |
| `range` | number | Yes | Meters. The website sends `2000`. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?lat=43.2047&lon=27.9105&range=500`. Two of five stops:

```json
[
  { "id": 691, "distance": 46, "text": "КАТЕДРАЛАТА /площад/", "position": { "lat": 43.2047958, "lon": 27.9099483 } },
  { "id": 324, "distance": 46, "text": "КОЗИРКАТА", "position": { "lat": 43.20461, "lon": 27.9099426 } }
]
```

### Fields that matter

- `distance`: meters, nearest first.
- `id`, `text`, `position`: as in [GetStations](GetStations.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
