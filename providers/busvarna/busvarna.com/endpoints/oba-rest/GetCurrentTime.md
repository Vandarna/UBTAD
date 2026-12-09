# GetCurrentTime

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the server's current time.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/current-time.json` |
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

`current-time.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "currentTime": 1796846042470,
  "data": {
    "entry": { "readableTime": "2026-12-09T21:54:02+02:00", "time": 1796846042469 }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `entry.time`: Unix milliseconds.
- `entry.readableTime`: ISO 8601 with the local offset.

## Notes

- The website's config lists this URL as `timeApiUrl`.
- Useful as a cheap check that your key works.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
