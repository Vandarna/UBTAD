# GetAlerts

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns a city's service alerts, or just how many there are.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/alerts` |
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

`/varna/alerts` returned `[]` and `/varna/alerts/count` returned:

```json
{
  "active": 0,
  "total": 0
}
```

### Fields that matter

- Each alert is an array: `[id, cause, effect, severity, periods, entities, header, description, images, url, updated]` (from the website's code).
- `cause`, `effect`: GTFS Realtime alert codes (for example `9` maintenance, `9` stop moved).
- `severity`: `1` unknown, `2` info, `3` warning, `4` severe.
- `entities[]`: `[route, stop, trip, type, agency, direction]`, the things the alert applies to.
- `/alerts/count`: `total` and `active` (currently in effect).

## Notes

- Varna had no alerts on 2026-12-09, so the alert layout comes from the website's code, not an example.
- The website loads the count first and the list only when the user opens alerts.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
