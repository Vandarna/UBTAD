# GetStopsForLocation

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the stops within a radius of a point.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/stops-for-location.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`. See [README](README.md). |
| `lat` | number | Yes | Latitude of the center |
| `lon` | number | Yes | Longitude of the center |
| `radius` | number | No | Meters. We used `300`. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty body means the key is missing. |

### Example

`stops-for-location.json?lat=43.2056&lon=27.9124&radius=300`. One of nine stops. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "limitExceeded": false,
    "list": [
      {
        "code": "880106",
        "direction": "NE",
        "id": "TASRUD_1016",
        "lat": 43.205924105,
        "locationType": 0,
        "lon": 27.909506677,
        "name": "ЦЕНТРАЛНА ПОЩА  / TSENTRALNA POSHTA",
        "routeIds": ["TASRUD_2", "..."],
        "wheelchairBoarding": "UNKNOWN"
      }
    ],
    "outOfRange": false
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `list`: stops with the same fields as [GetStop](GetStop.md). Nine came back for 300 m around the city center.
- `limitExceeded`: `true` if the server cut the list short.
- `outOfRange`: `true` if the point is outside the service area.

## Notes

- Standard OneBusAway also accepts `latSpan` and `lonSpan` instead of `radius`. We didn't test that.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
