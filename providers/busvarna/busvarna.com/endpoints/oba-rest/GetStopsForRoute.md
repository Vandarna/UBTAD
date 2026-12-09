# GetStopsForRoute

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns a route's stops, grouped by direction, with the route's shapes.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/stops-for-route/{routeId}.json` |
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


### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty body means the key is missing. |

### Example

`stops-for-route/TASRUD_60.json`. Arrays shortened. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "polylines": [
        { "length": 563, "levels": "", "points": "mxxfGmxbiDGn@Gn@In@Gn@In@In@Gl@In@In@Gn@In@Il@]E?o@Dq@Fo@Hm@..." }
      ],
      "routeId": "TASRUD_60",
      "stopGroupings": [
        {
          "ordered": true,
          "type": "direction",
          "stopGroups": [
            {
              "id": "0",
              "name": { "name": "Елпром - ЖП Гара / Elprom - Railway Station", "names": ["Елпром - ЖП Гара / Elprom - Railway Station"], "type": "destination" },
              "polylines": [{ "length": 563, "levels": "", "points": "..." }],
              "stopIds": ["TASRUD_1159", "..."],
              "subGroups": []
            }
          ]
        }
      ],
      "stopIds": ["TASRUD_1019", "..."]
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `stopGroupings[0].stopGroups`: one group per direction (two for this route). `id` is the direction ID, and `stopIds` are that direction's stops in order (34 in the first).
- `polylines`: shapes as encoded polylines with precision 5. 14 for the whole route, 6 for the first direction.
- `stopIds` at the top level: every stop on the route, both directions (79), in no particular order.
- Full stop objects are in `references.stops`.

## Notes

- About 15 KB for one route. Static data, so cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
