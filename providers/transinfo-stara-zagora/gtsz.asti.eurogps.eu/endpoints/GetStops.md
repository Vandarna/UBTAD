# GetStops

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: lists every stop with its number, name, and coordinates.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-its/scheme/stops` |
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

About 75 KB. Two of 510 stops (the first entries are EuroGPS test displays):

```json
[
  {
    "id": 862,
    "areaId": 1,
    "number": "2-1",
    "name": "EVN",
    "translations": {},
    "lat": 42.42498016357422,
    "lon": 25.62108039855957,
    "note": "Тестовo табло на EuroGPS."
  },
  {
    "id": 863,
    "areaId": 1,
    "number": "2-2",
    "name": "EVN",
    "translations": {},
    "lat": 42.4249267578125,
    "lon": 25.621246337890625,
    "note": "RO_OS - Passive Cooling"
  }
]
```

### Fields that matter

- `id`: the stop ID the other endpoints use.
- `number`: the stop code shown to riders, such as `2-1`.
- `lat`, `lon`: coordinates.
- `note`: free text. Set on 37 stops, often internal notes.
- `translations`: empty on every stop.
- `areaId`: `1` on the stops we saw.

## Notes

- The website's code sends `?id={stopId}` to get one stop, but the server ignored it and returned all 510.
- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
