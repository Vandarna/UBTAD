# GetStopsWithinBounds

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: returns the stops in a map rectangle.
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/api/stops-within-bounds` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required (another origin got 403) |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `bounds` | `minLat,minLon,maxLat,maxLon` | Yes |  |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?bounds=42.675,26.31,42.69,26.33`. One of 25 stops:

```json
{
  "stops": [
    {
      "id": "SLIVEN_100",
      "latitude": 42.684297,
      "longitude": 26.322637,
      "name": "Двата аслана",
      "stopDirection": "NE"
    }
  ]
}
```

### Fields that matter

- Same fields as BusVarna's [GetStopsWithinBounds](../../../busvarna/busvarna.com/endpoints/GetStopsWithinBounds.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
