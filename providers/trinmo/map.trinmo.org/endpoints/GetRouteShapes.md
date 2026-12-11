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
| `city` | string | Yes | One of `varna`, `stara-zagora`, `pleven`, `sliven`, `dobrich`, `blagoevgrad`, `asenovgrad`, `kazanlak`, `samokov`, `burgas`, `yambol`, and `haskovo` |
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

- Shape counts by city on 2026-12-11: Stara Zagora 184, Varna 175, Sliven 76, Burgas 73, Kazanlak 72, Pleven 41 (including `TROLLEY_` routes), Dobrich 28, Blagoevgrad 26, Haskovo 20, Samokov 18, Asenovgrad 13, Yambol 12.
- Fetch it together with [GetShapes](GetShapes.md) and cache both for the day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-11 (route-shapes coverage per city)
