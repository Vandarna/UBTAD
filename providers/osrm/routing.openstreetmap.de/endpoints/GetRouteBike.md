# GetRouteBike

- Provider: `osrm`
- Host: `routing.openstreetmap.de`
- What it does: returns a cycling route between two or more points.
- Status: Documented

| | |
|---|---|
| URL | `https://routing.openstreetmap.de/routed-bike/route/v1/bicycle/{lon,lat;lon,lat}` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (`Access-Control-Allow-Origin: *`) |
| Content-Type | `application/json; charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

The standard OSRM options, the same as [GetRouteDriving](../../router.project-osrm.org/endpoints/GetRouteDriving.md#query-parameters). We tested only `overview=false`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | `"code": "Ok"` |

### Example

Same Varna points as the driving example. Shortened to the route summary and waypoint names:

```json
{
  "code": "Ok",
  "routes": [
    { "weight_name": "duration", "duration": 456.8, "distance": 1434.8 }
  ],
  "waypoints": [
    { "name": "" },
    { "name": "бул. Цар Освободител" }
  ]
}
```

### Fields that matter

- `routes[0].duration`: seconds of cycling. `distance`: meters.
- `weight_name`: `duration` on this profile, `routability` on foot and car.

## Notes

- The response has the same layout as [GetRouteDriving](../../router.project-osrm.org/endpoints/GetRouteDriving.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
