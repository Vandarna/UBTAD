# GetLines

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: lists every line with its number, vehicle type, and routes.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-its/scheme/lines` |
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

Two of 33 lines:

```json
[
  {
    "id": 1,
    "kind": "BUS",
    "number": "13",
    "name": "Линия 13",
    "nightly": false,
    "routeIds": [
      4471,
      4875,
      4876
    ],
    "type": "URBAN",
    "carrier": "Тролейбусни и Автобусни Превози ЕООД"
  },
  {
    "id": 2,
    "kind": "BUS",
    "number": "12",
    "name": "Линия 12",
    "nightly": false,
    "routeIds": [
      4585,
      4587
    ],
    "type": "URBAN",
    "carrier": "Тролейбусни и Автобусни Превози ЕООД"
  }
]
```

### Fields that matter

- `number`: the line number shown to riders.
- `kind`: `BUS` or `TROLLEY`.
- `type`: `URBAN` or `SUBURBAN`.
- `nightly`: `false` on all 33 lines.
- `routeIds`: the line's routes (directions and variants), from [GetRoutes](GetRoutes.md).
- `carrier`: the operator's name.

## Notes

- Static data. Cache it for a day.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
