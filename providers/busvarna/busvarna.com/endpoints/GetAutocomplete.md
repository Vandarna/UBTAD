# GetAutocomplete

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: suggests line numbers that start with what the user has typed.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/autocomplete` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `term` | string | Yes | What the user has typed so far |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. No match returns `[]`. |

### Example

`?term=7`:

```json
["7", "700"]
```

### Fields that matter

- A plain array of strings. Pass the chosen one to [GetSearch](GetSearch.md) as `q`.

## Notes

- It only completes line numbers. Stop names and stop codes in Cyrillic or Latin (`ЖП ГАРА`, `муз`, `MUZ`, `Muzeya`, `8800`) all returned `[]`. Use [GetSearch](GetSearch.md) for stops.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
