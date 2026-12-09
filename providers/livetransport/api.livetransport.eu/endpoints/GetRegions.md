# GetRegions

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: lists every country and city LiveTransport covers, with each city's agencies and which features it supports.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/regions` |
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

`/regions`. One of 14 regions, with one of its 16 cities:

```json
{
  "id": "bulgaria",
  "flag": "🇧🇬",
  "name": {
    "bg": "България",
    "en": "Bulgaria"
  },
  "cities": [
    {
      "id": "plovdiv",
      "name": {
        "bg": "Пловдив",
        "en": "Plovdiv"
      },
      "location": [
        42.14213,
        24.7523
      ],
      "timezone": "Europe/Sofia",
      "agencies": {
        "default": {
          "id": "default",
          "name": {
            "bg": "Община Пловдив",
            "en": "Plovdiv Municipality"
          }
        }
      },
      "dispatches": true,
      "analytics": true,
      "vehicleInfo": true,
      "tripPlanner": true,
      "showInList": true
    }
  ]
}
```

### Fields that matter

- `cities[].id`: the city slug used in every other path (`/{city}/...`).
- `cities[].timezone`: times on the website are shown in this zone.
- `cities[].dispatches`, `analytics`, `vehicleInfo`, `tripPlanner`: which optional endpoints work for the city. Calls for a disabled feature aren't made by the website.
- `cities[].agencies`: operators in the city. Route arrays refer to these by ID.
- `flag`, `name`: display values. Names are `{bg, en}` objects or plain strings.

## Notes

- Not tied to a city, so the path has no `{city}` part.
- The website requests this on every page load. It changes rarely, so cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
