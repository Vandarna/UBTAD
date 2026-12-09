# GetRouteIdsForAgency

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the ID of every route the agency runs.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/route-ids-for-agency/{agencyId}.json` |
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

`route-ids-for-agency/TASRUD.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "limitExceeded": false,
    "list": ["TASRUD_53", "TASRUD_54", "TASRUD_76", "TASRUD_95"]
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `list`: route IDs with prefix. 41 on 2026-12-09; four are shown.

## Notes

- For names and colors as well, use [GetRoutesForAgency](GetRoutesForAgency.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
