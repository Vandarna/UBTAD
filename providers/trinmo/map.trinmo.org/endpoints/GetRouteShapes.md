# GetRouteShapes

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: maps each shape ID from [GetShapes](GetShapes.md) to the route it belongs to.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/route-shapes` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `city` | string | Yes | `varna` |
| `date` | `YYYY-MM-DD` | Yes as sent by clients | The service date |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?date=2026-12-09&city=varna`, about 4 KB. Four of 175 entries:

```json
{
  "TASRUD_466": "BUS_10",
  "TASRUD_465": "BUS_10",
  "TASRUD_195": "BUS_13",
  "TASRUD_396": "BUS_17"
}
```

### Fields that matter

- Keys: shape IDs, the same as in [GetShapes](GetShapes.md).
- Values: route IDs in the form `BUS_{line}`. One line usually has several shapes, one per direction or variant.

## Notes

- Fetch it together with [GetShapes](GetShapes.md) and cache both for the day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
