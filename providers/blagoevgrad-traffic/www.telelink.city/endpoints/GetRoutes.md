# GetRoutes

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: lists every line with colors and each direction's stops and shape.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/routes` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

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

### Example

One of 7 routes, one pattern, three stops kept:

```json
{
  "id": 1,
  "shortName": "1",
  "longName": "Линия 1",
  "type": 3,
  "color": "1273de",
  "textColor": "ffffff",
  "patterns": [
    {
      "index": 1,
      "routeId": 1,
      "fromStopId": 1,
      "toStopId": 21,
      "stops": [
        1,
        2,
        3
      ],
      "geometry": "m`j_Gc}_lCnBjF^`ANp@HbCExF?JG@ABCDoCLA?aRh@A?gA?cA...",
      "direction": 0,
      "patternHash": "2ec507317434ed97c03c9028f480a2ad5beac8b56bdbfc0218a513733fd5d695"
    }
  ],
  "inbound": "",
  "outbound": ""
}
```

### Fields that matter

- Same fields as the BurgasBus page [GetRoutes](../../../burgasbus/www.telelink.city/endpoints/GetRoutes.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
