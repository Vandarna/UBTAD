# Notifications

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: registers a browser for push notifications about alerts, lines, and vehicles.
- Status: Documented (`PUT` from code)

| | |
|---|---|
| URL | `https://api.livetransport.eu/notifications/key` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required. Only `https://livetransport.eu` is allowed. |
| Content-Type | `application/json;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Unknown city or ID. The website treats 404 as "nothing here". |

### Example

`/notifications/key`, with the key replaced:

```json
{
  "key": "<vapid-public-key>"
}
```

### Fields that matter

- `key`: the server's public Web Push (VAPID) key. Browsers need it to subscribe.
- `PUT /notifications` (from the website's code, not called): body `{subscription, language, cities}`, where `subscription` is the browser's push subscription and `cities` maps a city ID to `{alerts, agencies, lines, vehicles}` to follow.

## Notes

- Not tied to a city.
- We didn't call `PUT /notifications`. It registers a real push subscription.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
