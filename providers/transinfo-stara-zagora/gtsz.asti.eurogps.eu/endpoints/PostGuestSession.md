# PostGuestSession

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: starts an anonymous guest session and returns its ID, which every other call needs.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-auth/guests?aid=3153` |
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
| `aid` | number | Yes | `3153`, the website's fixed application ID for Stara Zagora |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

The body is a JSON string, about 50 bytes. Replaced here:

```json
"<session-id>"
```

### Fields that matter

- The whole body is the session ID. Send it as `eurogps.eu.sid` on every other call.
- The response also carries CORS headers for the requesting origin.

## Notes

- The website starts one guest session per visit and keeps the ID in memory only.
- How long a session lasts isn't known. If calls start returning 401, start a new one.
- The same library has a full sign-in, `POST /rest-auth/sessions` with `account`, `username`, and `password`. That's for operator staff, not riders.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
