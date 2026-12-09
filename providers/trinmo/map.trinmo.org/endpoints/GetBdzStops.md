# GetBdzStops

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns every BDZ station and halt with coordinates, type, and the train categories that serve it.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/stops` |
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

About 245 KB. One of 669 stops:

```json
[
  {
    "id": "000000",
    "stop_id": "000000",
    "stop_code": "000000",
    "stop_name": "- (Крепост)",
    "name": "- (Крепост)",
    "stop_lat": 42.02098,
    "stop_lon": 25.617113,
    "lat": 42.02098,
    "lon": 25.617113,
    "city": null,
    "index_number": null,
    "index_letter": null,
    "type": null,
    "_routeIds": ["PV"],
    "nameLatin": null,
    "kind": "СПИРКА",
    "stationType": "Спирка",
    "uic": "000000"
  }
]
```

### Fields that matter

- `id`: BDZ's six-digit station ID, used by [GetBdzStopBoard](GetBdzStopBoard.md).
- `kind`: `ГАРА` (station) or `СПИРКА` (halt).
- `_routeIds`: train categories that stop there, such as `PV` (passenger) or `MBV` (international fast).
- Each value appears twice under GTFS-style names (`stop_name`, `stop_lat`) and short names (`name`, `lat`).
- Some records have placeholder names starting with `- (` and the ID `000000`. Filter those out.

## Notes

- `Cache-Control: public, max-age=300, stale-while-revalidate=3600`. The list rarely changes, so cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
