# GetRoute

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns one route.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/route/{routeId}.json` |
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

`route/TASRUD_60.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "agencyId": "TASRUD",
      "color": "E53494",
      "description": "„Градски транспорт” ЕАД - гр. Варна",
      "id": "TASRUD_60",
      "longName": "ЖП Гара - Елпром / Railway Station - Elprom",
      "shortName": "7",
      "textColor": "",
      "type": 3,
      "url": ""
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- Same fields as one item in [GetRoutesForAgency](GetRoutesForAgency.md).

## Notes

- For the route's stops and shape, use [GetStopsForRoute](GetStopsForRoute.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
