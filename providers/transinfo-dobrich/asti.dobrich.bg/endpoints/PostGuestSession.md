# PostGuestSession

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: starts a guest session and returns its ID.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-auth/guests?aid=7768` |
| Method | `POST` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `aid` | number | Yes | `7768` for Dobrich |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

The body is a JSON string. Replaced here:

```json
"<session-id>"
```

### Fields that matter

- Same fields as Stara Zagora's [PostGuestSession](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/PostGuestSession.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
