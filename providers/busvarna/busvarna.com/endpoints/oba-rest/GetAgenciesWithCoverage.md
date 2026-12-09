# GetAgenciesWithCoverage

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the agencies this server covers and the area each one serves.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/agencies-with-coverage.json` |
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

`agencies-with-coverage.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "limitExceeded": false,
    "list": [
      { "agencyId": "TASRUD", "lat": 43.2172426395, "latSpan": 0.1809095950000028, "lon": 27.9141024795, "lonSpan": 0.27556976099999986 }
    ]
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `list[].agencyId`: `TASRUD`, the only agency on this server.
- `lat`, `lon`: center of the service area. `latSpan`, `lonSpan`: its height and width in degrees.

## Notes

- The agency's name, phone, fare page, and timezone are in `references.agencies`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
