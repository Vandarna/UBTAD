# GetStopLines

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: returns live arrivals as seconds remaining, per stop and route.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-its/scheme/stop-lines` |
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

### Example

`/stop-lines/41528`, one stop. 151 of 650 stop-route pairs city-wide had times when we checked:

```json
[
  {
    "stopId": 41528,
    "lineId": 4,
    "routeId": 102,
    "remainingTime": []
  },
  {
    "stopId": 41528,
    "lineId": 3,
    "routeId": 105,
    "remainingTime": []
  }
]
```

### Fields that matter

- Same fields as Stara Zagora's [GetStopLines](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/GetStopLines.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
