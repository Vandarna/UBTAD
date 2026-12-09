# GetGeocode

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: searches stops and places by name for the trip planner.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/geocode` |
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
| `query` | string | Yes | What the user typed |
| `coords` | `lat,lon` | No | The map center, to rank nearby results first |
| `lang` | `bg` or `en` | No |  |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/varna/geocode?query=gara&coords=43.2047,27.9105&lang=bg`. Two of 20 results:

```json
[
  {
    "type": "STOP",
    "name": "Гара Тополи /за Казашко/",
    "category": "stop",
    "stopId": "972",
    "city": "varna",
    "code": "880146",
    "location": "Варна",
    "lat": 43.20032,
    "lon": 27.81292
  },
  {
    "type": "STOP",
    "name": "Гара Тополи",
    "category": "stop",
    "stopId": "1089",
    "city": "varna",
    "code": "880646",
    "location": "Варна",
    "lat": 43.20065,
    "lon": 27.81267
  }
]
```

### Fields that matter

- `type`: `STOP` for stops. Other types are places.
- `stopId`, `city`, `code`: for stops. Use `stop:{city}:{stopId}` as the planner's `from` or `to`.

## Notes

- The website also matches stop codes itself before calling this.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
