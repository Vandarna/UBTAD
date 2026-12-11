# PostTranslations

- Provider: `transinfo-dobrich`
- Host: `asti.dobrich.bg`
- What it does: returns interface text.
- Status: Documented

| | |
|---|---|
| URL | `https://asti.dobrich.bg:8443/rest-avl/global/strings` |
| Method | `POST` |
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

```json
{
  "locales": [
    "bg"
  ],
  "keys": [
    "wst.common.menu"
  ]
}
```

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

With `{"locales":["bg"],"keys":["wst.common.menu"]}`:

```json
{
  "bg": {
    "wst.common.menu": "Меню"
  }
}
```

### Fields that matter

- Same fields as Stara Zagora's [PostTranslations](../../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/endpoints/PostTranslations.md).

## Notes

- Dobrich runs its own EuroGPS server on `asti.dobrich.bg:8443`, with guest application ID `7768`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
