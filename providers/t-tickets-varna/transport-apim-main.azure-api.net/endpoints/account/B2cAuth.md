# B2C auth

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: registers accounts, signs users in, renews tokens, and changes account details.
- Status: Documented from code. Only `/status` was called (signed out, 401).

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/user-service/api/b2cauth/` |
| Auth | None for sign-in calls. Bearer token for the rest. |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

See [account/README.md](README.md#headers). Sign-in calls send the client headers but no `Authorization`.

### Endpoints

| Method | Path | Auth | Body |
|---|---|---|---|
| `POST` | `register` | None | The registration form, including `email`. Other field names aren't spelled out in the code. |
| `POST` | `login` | None | The sign-in form (email and password). Field names aren't spelled out in the code. |
| `POST` | `google` | None | `{ "idToken": "<google-id-token>" }` |
| `POST` | `apple` | None | `{ "identityToken": "<apple-token>", "email": "...", "fullName": "..." }` |
| `POST` | `facebook` | None | `{ "accessToken": "<facebook-token>" }` |
| `POST` | `verify-email` | None | The verification form (the code from the email, for a pending user) |
| `POST` | `resend-verification` | None | The pending user's details |
| `POST` | `refresh` | None | `{ "refreshToken": "<refresh-token>" }` |
| `POST` | `forgot-password` | None | The email address |
| `POST` | `reset-password` | None | The reset code and new password |
| `POST` | `migration-set-password` | None | For accounts moved from an older system that have no password yet |
| `PUT` | `change-password` | Bearer | Current and new password |
| `PUT` | `change-email` | Bearer | New email |
| `PUT` | `change-name` | Bearer | New name |
| `DELETE` | `account` | Bearer | None. Deletes the account. |
| `GET` | `status` | Bearer | None. The website calls this on a timer while signed in. |

### Query parameters

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success |
| 401 | Missing or expired token (seen on `GET status` signed out) |

### Example

Not observed. From the code, a successful sign-in, verification, or refresh returns:

```json
{
  "data": {
    "token": "<access-token>",
    "refreshToken": "<refresh-token>",
    "expiresAt": "<expiry>",
    "userId": "<user-id>",
    "sessionId": "<session-id>"
  },
  "success": true
}
```

### Fields that matter

- `data.needsVerification` with `data.userId`: the account exists but the email isn't verified yet. Call `verify-email` next.
- `data.needsPasswordSetup`: a migrated account with no password. Call `migration-set-password` next.
- `forgot-password` and `migration-set-password` report success whether or not the email exists.

## Notes

- Don't automate sign-ups or sign-ins against the live service.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: 2026-12-09 (`GET status` signed out returned 401)
