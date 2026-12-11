# GetRoutesForAgency

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: lists every route (REST).
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/onebusaway-api-webapp/api/where/routes-for-agency/SLIVEN.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required (another origin got 403) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>` |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

One of 28 routes:

```json
{
  "agencyId": "SLIVEN",
  "color": "192C93",
  "description": "Пътнически превози ЕООД - Сливен",
  "id": "SLIVEN_2004",
  "longName": "",
  "shortName": "114",
  "textColor": "",
  "type": 3,
  "url": ""
}
```

### Fields that matter

- Same fields as BusVarna's [GetRoutesForAgency](../../../busvarna/busvarna.com/endpoints/oba-rest/GetRoutesForAgency.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
