# GetVehicleInfo

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns vehicle details: models, vehicles not in service, special vehicles, and one vehicle's info and photo.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/vehicles/models` |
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

`/varna/vehicles/models`, three of 944 entries:

```json
{
  "2/01 101": "Alstom Coradia Stream",
  "2/01 601": "Alstom Coradia Stream",
  "2/06 012": "Electroputere 060-DA"
}
```

### Fields that matter

- `/vehicles/models`: keys are `{type}/{label}` (GTFS route type, then the fleet number), values are model names (string or `{bg, en}`). The Varna list includes BDZ rail vehicles.
- `/vehicles/offline`: vehicles currently not in service, as vehicle arrays (see [WebSocket](WebSocket.md)). Varna had 131. First: `["11/300", 11, null, null, null, null, null, 0, [43.2304115, 27.8956127], null, 0, 1796851204000]`.
- `/special-vehicles`: groups of special vehicles the website highlights. `[]` in Varna.
- `/vehicle/{vehicleId}/info`: `{"model": "Golden Dragon XML6185CE", "productionYear": "2022", "operator": {"bg": "Градски транспорт ЕАД", "en": "Gradski transport EAD"}, "depot": {"bg": "Градски транспорт", "en": "Gradski transport"}}` for vehicle `3/2682`.
- `/vehicle/{vehicleId}/image`: a JPEG photo of the vehicle (about 320 KB for `3/2682`).
- Vehicle IDs contain `/`, so URL-encode them in paths: `3%2F2682`.

## Notes

- `vehicleInfo` in [GetRegions](GetRegions.md) says whether a city has `/info` and `/image`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
