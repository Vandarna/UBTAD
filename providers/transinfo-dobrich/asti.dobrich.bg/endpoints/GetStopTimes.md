# GetStopTimes

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: returns today's scheduled times for one route at one stop.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-its/scheme/stop-times` |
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
| `rid` | number | Yes | Route ID |
| `sid` | number | Yes | Stop ID |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

First five of 31 times (seconds after midnight):

```json
[
  25680,
  27480,
  28980,
  30780,
  32280
]
```

### Fields that matter

- Same fields as Stara Zagora's [GetStopTimes](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/GetStopTimes.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
