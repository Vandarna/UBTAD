# GetPlannerSettings

- Provider: `burgasbus`
- Host: `transport.burgasbus.info`
- What it does: returns the planner's configuration: the Telelink API base URL, the Burgas tenant ID, map bounds, and sign-in settings.
- Status: Documented

| | |
|---|---|
| URL | `https://transport.burgasbus.info/wp-content/plugins/planner/data/settings.json` |
| Method | `GET` |
| Auth | None |
| CORS | Same site. The website loads it from its own origin. |
| Content-Type | `application/json` |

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

### Example

About 2.8 KB. Keys are replaced with placeholders, and the `show`, `hide`, `informationPage`, `wallet`, and `firebase` blocks are left out:

```json
{
  "app": {
    "apiUrl": "https://www.telelink.city/api/v1",
    "tenantId": "949021bc-c2c0-43ad-a146-20e19bbc3649",
    "locale": "bg",
    "timezone": "Europe/Sofia",
    "services": ["BUS", "LEG_SWITCH"]
  },
  "map": {
    "apiKey": "<geocoding-key>",
    "defaultZoom": 13,
    "defaultCenter": [42.502285, 27.467328],
    "cityBoundsSW": [42.436362, 27.36785],
    "cityBoundsNE": [42.588459, 27.541228],
    "geocodeUrl": "https://api.geocode.earth/v1",
    "reverseGeocodeUrl": "https://nominatim.openstreetmap.org"
  },
  "auth": {
    "cityHostName": "https://www.telelink.city/auth/v1",
    "cityTenantId": "949021bc-c2c0-43ad-a146-20e19bbc3649",
    "cityAppId": "<client-id>",
    "scope": "openid profile offline_access public-website order_get order_post payment_get payment_post account_get account_post",
    "culture": "bg-BG"
  },
  "redir": {
    "login": "https://transport.burgasbus.info/app/login",
    "ios": "https://apps.apple.com/us/app/burgas/id1527094752",
    "android": "https://play.google.com/store/apps/details?id=com.modeshift.burgas"
  }
}
```

### Fields that matter

- `app.apiUrl` plus `app.tenantId`: together they make the base of every Telelink call, `https://www.telelink.city/api/v1/{tenantId}/`. See [www.telelink.city](../../www.telelink.city/).
- `map.cityBoundsSW`, `map.cityBoundsNE`: the Burgas service area as `[lat, lon]`.
- `auth`: an OpenID Connect setup on `www.telelink.city/auth/v1`. Ticket purchase, payments, and accounts need a signed-in user with these scopes.
- `map.apiKey`: a geocoding key for `api.geocode.earth`. It belongs to the operator. Don't reuse it.

## Notes

- Read the tenant ID from this file instead of hardcoding it, in case it changes.
- `Last-Modified` was 2026-06-18, so the file changes rarely.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
