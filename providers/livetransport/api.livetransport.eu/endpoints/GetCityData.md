# GetCityData

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns every route and stop for one city in a single snapshot.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/data` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None. The city slug goes in the path, for example `/varna/data`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`/varna/data`, about 45 KB. One of 33 routes and one of 1,295 stops:

```json
{
  "routes": [
    ["10-3", "varna", "default", 3, "#1a17aa", "10", { "bg": "Обръщач 1 — Хаджи Димитър /пристигащи/", "en": "Obrashtach 1 — Hadzhi Dimitar" }]
  ],
  "stops": [
    ["1001", "varna", [3, 11], { "bg": "Армейска /за квартали/", "en": "Armeyska" }, "880238", [43.24113, 27.86617], 294, ["22-3", "118-3", "20-3", "209-3", "82-11", "83-11", "122-3", "148-3", "88-11"]]
  ]
}
```

The dashes in the route names above are the operator's own text.

### Fields that matter

Route row, by position:

| Index | Example | Meaning |
|---|---|---|
| 0 | `"10-3"` | Route ID: line number, a hyphen, and the route type |
| 1 | `"varna"` | City |
| 2 | `"default"` | Agency ID, from `agencies` in [GetRegions](GetRegions.md) |
| 3 | `3` | GTFS route type: `3` bus, `11` trolleybus. Varna also had type `4` (ferry). |
| 4 | `"#1a17aa"` | Color |
| 5 | `"10"` | Line number shown to riders |
| 6 | `{bg, en}` | Route name |

Stop row, by position:

| Index | Example | Meaning |
|---|---|---|
| 0 | `"1001"` | Stop ID. Use it with [GetVirtualBoard](GetVirtualBoard.md) and [GetTimetable](GetTimetable.md). |
| 1 | `"varna"` | City. Railway stops in the snapshot have `"bdz"`. |
| 2 | `[3, 11]` | Route types that serve the stop |
| 3 | `{bg, en}` | Stop name |
| 4 | `"880238"` | Public stop code. In Varna these use the same six-digit `88xxxx` format as the Ttickets Varna API. |
| 5 | `[lat, lon]` | Coordinates |
| 6 | `294` | Bearing in degrees (named `bearing` in the website's code) |
| 7 | `[...]` | Route IDs that serve the stop |

## Notes

- `Cache-Control: public, max-age=120, must-revalidate` with an ETag. The snapshot rarely changes in a day, so cache it for an hour or more.
- Use one request per city, not one per stop.
- Live vehicles aren't in this snapshot. They come over the [WebSocket](WebSocket.md).
- The field names above come from the website's `js/api.js`.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
