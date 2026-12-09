# GetRoutes

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: lists every bus and trolleybus line in Varna with its colors and operator.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/otp/gtfs/v1` |
| Method | `POST` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

`Content-Type: application/json`. See the [GraphQL README](README.md#headers).

### Query parameters

None.

### Body

```json
{
  "query": "query GetRoutes($transportModes: [Mode]) { routes(transportModes: $transportModes) { gtfsId shortName longName mode type color textColor agency { name } } }",
  "variables": {},
  "operationName": "GetRoutes"
}
```

| Variable | Type | Required | Notes |
|---|---|---|---|
| `transportModes` | `[Mode]` | No | For example `["BUS"]` or `["TROLLEYBUS"]`. Leave it out to get every mode. |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. Check for `errors`. |

### Example

Two of 32 routes:

```json
{
  "data": {
    "routes": [
      {
        "gtfsId": "VARNA_TRANSIT:27",
        "shortName": "88",
        "longName": "Аспарухово - Владиславово / Asparuhovo -Vladislavovo",
        "mode": "TROLLEYBUS",
        "type": 11,
        "color": "D45500",
        "textColor": null,
        "agency": { "name": "ОП ТАСРУД Варна" }
      },
      {
        "gtfsId": "VARNA_TRANSIT:28",
        "shortName": "55",
        "longName": "ЖП Гара - Корабостроител / Railway Station - Korabostroitel",
        "mode": "BUS",
        "type": 3,
        "color": "EB8500",
        "textColor": null,
        "agency": { "name": "ОП ТАСРУД Варна" }
      }
    ]
  }
}
```

### Fields that matter

- `gtfsId`: pass it as `routeId` to [GetRouteWithPatterns](GetRouteWithPatterns.md).
- `shortName`: the line number shown on the vehicle. The format varies: `31A`, `14 A`, and `46 А` (the last one ends in a Cyrillic letter).
- `type`: the GTFS route type. `3` is bus and `11` is trolleybus.
- `color`: a hex color without `#`. `textColor` is usually `null`, so assume white.

## Notes

- Route data rarely changes. Cache it for a day.
- The routes come back in no particular order. Sort them yourself.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
