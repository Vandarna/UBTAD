# GetRoutes

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: lists every route with its stops in order.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-its/scheme/routes` |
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

One of 28 routes, first four stops kept:

```json
{
  "id": 129,
  "lineId": 12,
  "direction": "Център-Липите",
  "name": "Център-Липите",
  "begin": 1735682400,
  "end": 0,
  "length": 8500,
  "stopIds": [
    41582,
    41652,
    41821,
    41667
  ],
  "stopOffsets": [
    0,
    180,
    240,
    300
  ]
}
```

### Fields that matter

- Same fields as Stara Zagora's [GetRoutes](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/GetRoutes.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
