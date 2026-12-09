# GetStops

- Provider: `bus-plovdiv-truenorth`
- Host: `www.bus.plovdiv.truenorth.bg`
- What it does: lists every Plovdiv bus stop with coordinates and a bilingual name.
- Status: Documented

| | |
|---|---|
| URL | `https://www.bus.plovdiv.truenorth.bg/stops.json` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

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
| 200 | The file |

### Example

About 75 KB. Two of 511 stops:

```json
[
  { "stopId": "1", "coords": [42.182483, 24.73844], "name": "ТЕЦ Север / TEC Sever" },
  { "stopId": "2", "coords": [42.178447, 24.740562], "name": "Петрол / Petrol" }
]
```

### Fields that matter

- `stopId`: a string. Numbers ran from `1` to `1038`. These match `stopIds` in [GetRoutes](GetRoutes.md).
- `coords`: `[lat, lon]`.
- `name`: Bulgarian and Latin in one string.

## Notes

- Static file, last modified 2025-06-26. Cache it and revalidate with the `ETag`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
