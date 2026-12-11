# GetLines

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: lists every line.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-its/scheme/lines` |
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

One of 14 lines:

```json
{
  "id": 1,
  "kind": "BUS",
  "number": "1",
  "name": "Линия 1",
  "nightly": false,
  "routeIds": [
    97,
    98
  ],
  "type": "URBAN",
  "carrier": "\"Градски транспорт Добрич\" ЕООД"
}
```

### Fields that matter

- Same fields as Stara Zagora's [GetLines](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/GetLines.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
