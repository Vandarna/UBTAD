# GetStationsEnriched

- Provider: `bdzmap`
- Host: `www.bdzmap.com`
- What it does: returns every railway station with coordinates, an importance rating, and station details such as location and ticket office services.
- Status: Documented

| | |
|---|---|
| URL | `https://www.bdzmap.com/data/stations-enriched.json` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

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

One of 701 stations. The `services` list (ticket office types, phone numbers, and opening hours) is left out:

```json
{
  "success": true,
  "stations": [
    {
      "id": "160002",
      "name": "София",
      "slug": "sofia",
      "lat": 42.71222,
      "lng": 23.321226,
      "type": "0",
      "importance": "major",
      "details": {
        "location": "Централна жп гара; бул. \"Мария Луиза\" № 102",
        "category": "international",
        "services": []
      },
      "detailSlug": "sofia-international"
    }
  ],
  "count": 701
}
```

### Fields that matter

- `id`: BDZ's six-digit station ID.
- `importance`: `major` (40 stations), `regional` (306), or `local` (355). Useful for deciding which stations to show at each map zoom level.
- `details`: present on 67 of 701 stations.
- `type`: a numeric string, `"0"` to `"3"`. Its meaning is unknown.

## Notes

- A static file. `Cache-Control: public, max-age=3600, s-maxage=86400`. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
