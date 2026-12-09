# GetStops

- Provider: `bdz-map-live-truenorth`
- Host: `bdz-map-live.truenorth.bg`
- What it does: returns every railway station and halt on the map, matched across BDZ, BDZ radar, OpenStreetMap, and Trinmo IDs.
- Status: Documented

| | |
|---|---|
| URL | `https://bdz-map-live.truenorth.bg/api/stops` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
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

About 63 KB. One of 693 stops, and one of three sources:

```json
{
  "generatedAt": "2026-08-31T12:25:40.785Z",
  "sources": [
    { "name": "OpenStreetMap", "url": "https://www.openstreetmap.org/copyright", "license": "ODbL" }
  ],
  "count": 693,
  "matchedToBdz": 693,
  "stops": [
    {
      "id": "164152",
      "bdzId": "164152",
      "radarId": "5216415",
      "uicRef": "5216415",
      "name": "Аврамово",
      "osmName": "Аврамово",
      "slug": "avramovo",
      "type": "station",
      "lat": 42.03676,
      "lon": 23.82028,
      "matchedBy": "trinmo_id",
      "osm": { "type": "node", "id": "2825071652" },
      "coordinatesSource": "Trinmo",
      "trinmo": {
        "verified": true,
        "kind": "ГАРА",
        "stationType": "Посредна",
        "routeCategories": ["PV", "BV"]
      }
    }
  ],
  "verifiedWithTrinmo": 660
}
```

### Fields that matter

- `id`, `bdzId`: BDZ's six-digit station ID. Trinmo and BDZmap use the same IDs.
- `radarId`: the seven-digit ID used by BDZ's radar and by [GetVehicles](GetVehicles.md) (`currentStationId`, `nextStationId`).
- `type`: `station` or `halt`.
- `trinmo.routeCategories`: train categories that stop there, such as `PV` (passenger) and `BV` (fast).
- `generatedAt`: when the file was built. It's a static snapshot, last rebuilt on 2026-08-31.

## Notes

- `Cache-Control: public, max-age=3600, stale-while-revalidate=86400`. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
