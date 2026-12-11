# GetStops

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: lists every stop with number, name, and coordinates.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-its/scheme/stops` |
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

One of 382 stops:

```json
{
  "id": 41528,
  "areaId": 1,
  "number": "1",
  "name": "25-та ЦДГ",
  "translations": {},
  "lat": 43.55976867675781,
  "lon": 27.84368896484375,
  "note": ""
}
```

### Fields that matter

- Same fields as Stara Zagora's [GetStops](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/GetStops.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
