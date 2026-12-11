# PostTranslations

- Provider: `transinfo-stara-zagora`
- Host: `gtsz.asti.eurogps.eu`
- What it does: returns the website's interface text for the requested languages and keys.
- Status: Documented

| | |
|---|---|
| URL | `https://gtsz.asti.eurogps.eu:8443/rest-avl/global/strings` |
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
    "bg",
    "en"
  ],
  "keys": [
    "wst.common.menu",
    "wst.common.help"
  ]
}
```

Both fields must be arrays. Strings return 400 with a Java parser error.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 400 | A field wasn't an array (HTML error page) |
| 401 | Invalid session |

### Example

With the body above:

```json
{
  "bg": {
    "wst.common.help": "Помощ",
    "wst.common.menu": "Меню"
  },
  "en": {
    "wst.common.help": "Help",
    "wst.common.menu": "Menu"
  }
}
```

### Fields that matter

- Keys starting with `wst.` are the website's interface labels.
- Languages in the bundle: Bulgarian, English, and Macedonian.

## Notes

- Not transit data, but the website calls it on load.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
