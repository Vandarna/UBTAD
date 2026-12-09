# Account, tickets, and payments

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: the signed-in part of the Ttickets Varna website: sign-in, profile, favorites, buying and activating tickets, and card payments.
- Status: Documented from code

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/` |
| Auth | Bearer token |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json` |

## How we documented these

Every page in this folder comes from the website's main JavaScript bundle (`/assets/index-B4WdKjM8.js` on 2026-12-09). We didn't sign in, register, buy, or pay. We called one `GET` per service signed out, to confirm the paths exist and need a token:

| Path | Signed-out result |
|---|---|
| `GET /user-service/api/b2cauth/status` | 401, empty body |
| `GET /user-service/api/user/profile` | 401, empty body |
| `GET /user-service/api/favorites/locations` | 401, empty body |
| `GET /ticketing-service/api/account/tickets/my` | 401, empty body |
| `GET /ticketing-service/api/document-types` | 401, empty body |

We didn't call the payment service at all.

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Authorization` | `Bearer <access-token>` | Yes, except sign-in calls | From [B2cAuth](B2cAuth.md) |
| `Content-Type` | `application/json` | For bodies | |
| `Accept-Language` | `bg-BG` or `en-US` | No | |
| `X-Client-Id` | `web-portal` | No | Sent on every call |
| `X-Session-Id` | `<random-uuid-v4>` | No | Sent on every call |

### Tokens

Sign-in returns `token` (the access token), `refreshToken`, `expiresAt`, and `userId`. The website stores them in `localStorage` (`b2c_auth_token`, `b2c_refresh_token`, `b2c_token_expires_at`, `b2c_user_id`) and renews the access token with `POST /user-service/api/b2cauth/refresh`.

## Response

All services use the standard wrapper:

```json
{ "data": {}, "success": true, "error": null, "message": null, "timestamp": "...", "isFailure": false }
```

On failure, the website reads `message`, `errorMessage`, `code`, and `details`. One code it checks for ends in `_ACCOUNT_DEACTIVATED`.

## Pages

| Page | Contents |
|---|---|
| [B2cAuth](B2cAuth.md) | Register, sign in (email, Google, Apple, Facebook), refresh, verify, passwords, email and name changes, delete account, session status |
| [UserProfile](UserProfile.md) | Profile, avatar, password recovery |
| [Favorites](Favorites.md) | Saved places, trips, and routes |
| [Tickets](Tickets.md) | Ticket orders, issued tickets, activation, document types |
| [Payments](Payments.md) | Card payment start and status, saved cards |

## Notes

- Never put real tokens, emails, ticket or order numbers, or card details in these pages.
- Don't script purchases or payments. These endpoints move real money.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: 2026-12-09 (signed-out 401 checks only)
