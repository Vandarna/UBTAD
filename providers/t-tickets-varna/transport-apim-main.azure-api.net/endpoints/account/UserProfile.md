# User profile

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: reads and updates the signed-in user's profile and avatar, and handles password recovery.
- Status: Documented from code. Only `GET user/profile` was called (signed out, 401).

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/user-service/api/` |
| Auth | Bearer token (except the two `auth/` calls, which the website sends signed out) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json`, or `multipart/form-data` for the avatar |

## Request

### Headers

See [account/README.md](README.md#headers).

### Endpoints

| Method | Path | Body |
|---|---|---|
| `GET` | `user/profile` | None |
| `PUT` | `user/profile` | The updated profile fields |
| `POST` | `user/change-password` | Current and new password |
| `POST` | `user/avatar` | Form data with one file field, `avatar` |
| `POST` | `auth/password-recovery` | The email address |
| `POST` | `auth/reset-password` | The recovery code and new password |

### Query parameters

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success |
| 401 | Missing or expired token (seen on `GET user/profile` signed out) |

### Example

Not observed. The website reads the profile from `data` (or the body itself), including `firstName`, `lastName`, `email`, and `avatarUrl`. `POST user/avatar` returns the new `avatarUrl`.

## Notes

- These overlap with `change-password` in [B2cAuth](B2cAuth.md). The website has both code paths.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: 2026-12-09 (signed-out 401 only)
