# Favorites

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: stores the signed-in user's saved places, trips, and routes.
- Status: Documented from code. Only `GET locations` was called (signed out, 401).

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/user-service/api/favorites/` |
| Auth | Bearer token |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

See [account/README.md](README.md#headers).

### Endpoints

| Method | Path | Body |
|---|---|---|
| `GET` | `locations` | None. Returns an array. |
| `POST` | `locations` | The place to save |
| `DELETE` | `locations/{id}` | None |
| `GET` | `trips` | None. Returns an array. |
| `POST` | `trips` | The trip to save |
| `DELETE` | `trips/{id}` | None |
| `GET` | `routes` | None. Returns an array. |
| `POST` | `routes` | The route to save |
| `DELETE` | `routes/{id}` | None |

IDs in `DELETE` paths are URL-encoded.

### Query parameters

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success |
| 401 | Missing or expired token (seen on `GET locations` signed out) |

### Example

Not observed. The `GET` calls return plain arrays. The website treats anything else as an empty list.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: 2026-12-09 (signed-out 401 only)
