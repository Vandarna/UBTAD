# GetRouteFoot

- Provider: `osrm`
- Host: `routing.openstreetmap.de`
- What it does: returns a walking route between two or more points.
- Status: Documented

| | |
|---|---|
| URL | `https://routing.openstreetmap.de/routed-foot/route/v1/foot/{lon,lat;lon,lat}` |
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
    { "weight_name": "routability", "duration": 1180.6, "distance": 1465.7 }
  ],
  "waypoints": [
    { "name": "" },
    { "name": "бул. Цар Освободител" }
  ]
}
```

### Fields that matter

- `routes[0].duration`: seconds of walking. 1,465.7 m took 1,180.6 s here, about 4.5 km/h.
- `routes[0].distance`: meters.
- `waypoints[].name`: can be empty when the snapped point isn't on a named street.

## Notes

- The response has the same layout as [GetRouteDriving](../../router.project-osrm.org/endpoints/GetRouteDriving.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
