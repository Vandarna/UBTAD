# GetRoute

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns one route with a stop diagram per direction, the route's shapes, and its alerts.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/route/{routeId}` |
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

`/varna/route/13-3`. One direction and one stop row kept; the route had 2 directions with 19 and 23 rows:

```json
{
  "route": [
    "13-3",
    "varna",
    "default",
    3,
    "#2825bd",
    "13",
    {
      "bg": "Бл. 22 /за център/ — Обръщач 1",
      "en": "Bl. 22 — Obrashtach 1"
    }
  ],
  "graph": [
    {
      "headsign": {
        "bg": "ЖП Гара",
        "en": "Railway Station"
      },
      "rows": [
        {
          "stop": [
            "1447",
            "varna",
            [
              3
            ],
            {
              "bg": "Бл. 22 /за център/",
              "en": "Bl. 22"
            },
            "880502",
            [
              43.22668,
              27.92113
            ],
            193
          ],
          "branch": false,
          "trunkCol": 0,
          "lanes": [
            {
              "bottom": true,
              "dot": true,
              "terminus": true
            }
          ],
          "collapse": 0
        }
      ]
    }
  ],
  "shapes": [
    [
      "otyfGejliD`@Jb@J`@Jb@J`@J`@Hb@Jb@J`@Db@Bb@Bb@?b@?b@Ab@Av@IBE..."
    ]
  ],
  "alerts": []
}
```

### Fields that matter

- `route`: a route array, same layout as in [GetCityData](GetCityData.md).
- `graph[].rows[]`: stops in order for one direction. `stop` is a full stop array. `branch`, `trunkCol`, `lanes`, and `collapse` describe how the website draws branches and short-turn variants.
- `shapes`: encoded polylines (precision 6), one list per direction.
- `alerts`: service alerts for this route. The same list is available alone from `/{city}/route/{routeId}/alerts`.

## Notes

- `/varna/route/13-3/alerts` returned `[]` on 2026-12-09.
- Static apart from alerts. The website caches each route.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
