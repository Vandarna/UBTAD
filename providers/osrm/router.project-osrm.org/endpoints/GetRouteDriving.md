# GetRouteDriving

- Provider: `osrm`
- Host: `router.project-osrm.org`
- What it does: returns the fastest driving route between two or more points.
- Status: Documented

| | |
|---|---|
| URL | `https://router.project-osrm.org/route/v1/driving/{lon,lat;lon,lat}` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (`Access-Control-Allow-Origin: *`) |
| Content-Type | `application/json; charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `overview` | `full`, `simplified`, or `false` | No | Whether to include route geometry. We used `false`. |
| `geometries` | `polyline`, `polyline6`, or `geojson` | No | Geometry format when `overview` isn't `false` |
| `steps` | boolean | No | Turn-by-turn steps |

These are standard OSRM options. We tested only `overview=false`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | `"code": "Ok"` |

### Example

`/route/v1/driving/27.9105,43.2047;27.9147,43.2141?overview=false` (Varna center). The `hint` strings are shortened:

```json
{
  "code": "Ok",
  "routes": [
    {
      "legs": [{ "steps": [], "weight": 149.3, "summary": "", "duration": 149.3, "distance": 1415.9 }],
      "weight_name": "routability",
      "weight": 149.3,
      "duration": 149.3,
      "distance": 1415.9
    }
  ],
  "waypoints": [
    { "hint": "ndMsj____38B...", "location": [27.910486, 43.204759], "name": "бул. Христо Ботев", "distance": 6.652681004 },
    { "hint": "KBqPgf___38F...", "location": [27.914737, 43.214127], "name": "бул. Цар Освободител", "distance": 4.246607215 }
  ]
}
```

### Fields that matter

- `routes[0].duration`: seconds. `distance`: meters.
- `waypoints[].location`: where each point snapped to the road, as `[lon, lat]`. `distance` is how far it moved, in meters.
- `waypoints[].name`: the street name, in Bulgarian for Bulgarian streets.

## Notes

- Use your own OSRM server for anything more than light use.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
