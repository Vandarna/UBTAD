# GetRoutesForAgency

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns every route the agency runs, with line number, name, color, and type.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/routes-for-agency/{agencyId}.json` |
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

`routes-for-agency/TASRUD.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "limitExceeded": false,
    "list": [
      {
        "agencyId": "TASRUD",
        "color": "1A17AA",
        "description": "„Градски транспорт” ЕАД - гр. Варна",
        "id": "TASRUD_53",
        "longName": "ЖП Гара - Х. Димитър / Railway Station - H. Dimitar",
        "shortName": "10",
        "textColor": "",
        "type": 3,
        "url": ""
      }
    ]
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `id`: the internal route ID. Drop `TASRUD_` to get SIRI's `LineRef`.
- `shortName`: the line number riders see. It differs from the number in `id`.
- `type`: GTFS route type. Varna had `3` (bus) and `11` (trolleybus).
- `color`: hex without `#`. `textColor` was empty.

## Notes

- 41 routes on 2026-12-09; one is shown.
- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
