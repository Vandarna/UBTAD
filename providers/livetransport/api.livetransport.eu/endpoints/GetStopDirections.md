# GetStopDirections

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns, for each route at a stop, the directions (headsigns) it runs in from there.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/stop/{stopId}/directions` |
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

`/varna/stop/1000/directions`:

```json
{
  "148-3": [
    {
      "key": "12clvzs",
      "headsign": {
        "bg": "Бл. 407",
        "en": "Vladislavovo bl. 407"
      }
    }
  ],
  "20-3": [
    {
      "key": "12clvzs",
      "headsign": {
        "bg": "Бл. 407",
        "en": "Vladislavovo bl. 407"
      }
    }
  ],
  "22-3": [
    {
      "key": "12clvzs",
      "headsign": {
        "bg": "Бл. 407",
        "en": "Vladislavovo bl. 407"
      }
    }
  ],
  "209-3": [
    {
      "key": "12clvzs",
      "headsign": {
        "bg": "бл. 407",
        "en": "Vladislavovo bl. 407"
      }
    }
  ],
  "118-3": [
    {
      "key": "1crnz2a",
      "headsign": {
        "bg": "Владиславово",
        "en": "Vladislavovo"
      }
    }
  ],
  "122-3": [
    {
      "key": "12clvzs",
      "headsign": {
        "bg": "Бл. 407",
        "en": "Vladislavovo bl. 407"
      }
    }
  ]
}
```

### Fields that matter

- Keys: route IDs, as in [GetCityData](GetCityData.md).
- `key`: a short direction key. Stops served in the same direction by several routes share it.
- `headsign`: the destination as `{bg, en}`.

## Notes

- The website uses this to let users pick which routes and directions to show on a saved stop.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
