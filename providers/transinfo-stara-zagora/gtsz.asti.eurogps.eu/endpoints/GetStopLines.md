# GetStopLines

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: returns live arrivals: for each stop and route, the seconds until the next vehicles arrive.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-its/scheme/stop-lines` |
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

None.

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

`/stop-lines/862`, one stop. Two of its eight routes:

```json
[
  {
    "stopId": 862,
    "lineId": 5,
    "routeId": 4472,
    "remainingTime": [
      2262
    ]
  },
  {
    "stopId": 862,
    "lineId": 27,
    "routeId": 4507,
    "remainingTime": []
  }
]
```

### Fields that matter

- `remainingTime`: up to three numbers, the seconds until each of the next arrivals. Empty when nothing is due. Across the whole city, 607 of 2297 stop-route pairs had times when we checked.
- `/stop-lines`: every stop at once, about 145 KB.
- `/stop-lines/{stopId}`: one stop. The website reloads a single stop this way.
- `/simple-stop-lines`: the same pairs without `remainingTime`, about 99 KB. Useful to know which lines serve which stop.

## Notes

- This is the live data. Fetch one stop while it's on screen rather than the whole city.
- The numbers counted down between two requests a few seconds apart, which is why we read them as seconds.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
