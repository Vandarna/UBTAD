# GetBdzShapes

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns the track geometry and stop list for one or more trains.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/shapes` |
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
| `trains` | comma list | Yes | Train numbers, for example `463,102` |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?trains=463,102`, about 84 KB. Points and stops shortened:

```json
{
  "shapes": {
    "shape_db9de5a9f4053cc1": [[25.95592342, 43.83295591], [25.944611060946393, 43.82682568111039]],
    "shape_35f847d90c70ee42": [[24.74143576, 42.1341839], [24.69592258849676, 42.12583925503561]]
  },
  "shapeRoutes": {
    "shape_db9de5a9f4053cc1": "TRAIN_463",
    "shape_35f847d90c70ee42": "TRAIN_102"
  },
  "routeStops": {
    "TRAIN_463": ["490003", "420257"],
    "TRAIN_102": ["180000", "160432"]
  }
}
```

The shape for train 463 had 1,762 points, and for 102 it had 390. Train 463 has 20 stops and 102 has 6.

### Fields that matter

- `shapes`: `[lon, lat]` pairs, longitude first.
- `shapeRoutes`: maps each shape to `TRAIN_{number}`.
- `routeStops`: BDZ station IDs in order, for [GetBdzStops](GetBdzStops.md).

## Notes

- `Cache-Control: public, max-age=600`. Shapes rarely change, so cache them per train for a day.
- Ask for several trains in one request instead of one request per train.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
