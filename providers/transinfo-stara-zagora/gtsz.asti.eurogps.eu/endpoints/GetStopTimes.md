# GetStopTimes

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: returns today's scheduled times for one route at one stop.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-its/scheme/stop-times` |
| Method | `GET` |
| Auth | Cookie / session (`eurogps.eu.sid` header) |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `eurogps.eu.sid` | `<session-id>` | Yes | From [PostGuestSession](PostGuestSession.md) |

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `rid` | number | Yes | Route ID, from [GetRoutes](GetRoutes.md) |
| `sid` | number | Yes | Stop ID, from [GetStops](GetStops.md) |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 400 | Missing session header: `"Missing or empty session ID"` |
| 401 | Invalid or expired session: `"Invalid session ID: ..."` |

### Example

`?rid=4472&sid=862`. The first five of 25 times:

```json
[
  24960,
  26760,
  28560,
  30360,
  32160
]
```

### Fields that matter

- Each number is seconds after midnight. `24960` is 06:56.
- The website uses this for the timetable view from a stop, a line, or a favorite.

## Notes

- `sid` here is the stop ID, not the session ID. The session still goes in the header.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
