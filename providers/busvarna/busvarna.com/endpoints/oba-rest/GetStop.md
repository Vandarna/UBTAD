# GetStop

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns one stop with its code, position, and the routes that serve it.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/stop/{stopId}.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`. See [README](README.md). |


### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty body means the key is missing. |

### Example

`stop/TASRUD_1142.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "code": "880054",
      "direction": "W",
      "id": "TASRUD_1142",
      "lat": 43.22735,
      "locationType": 0,
      "lon": 27.88425,
      "name": "ГЕОРГИ ПЕТЛЕШЕВ / ЗА КВАРТАЛИ / GEORGI PETLESHEV",
      "routeIds": ["TASRUD_60", "..."],
      "wheelchairBoarding": "UNKNOWN"
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `code`: the six-digit code shown at the stop.
- `direction`: compass direction vehicles face.
- `routeIds`: routes serving the stop (four here). Their details are in `references.routes`.
- `wheelchairBoarding`: `UNKNOWN` on every stop we saw.

## Notes

- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
