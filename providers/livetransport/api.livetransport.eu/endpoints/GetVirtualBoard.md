# GetVirtualBoard

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: returns the next departures from one stop, with live delays.
- Status: Documented

| | |
|---|---|
| URL | `https://api.livetransport.eu/{city}/virtual-board/{stopId}` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer | No | How many departures to return. The website asks for 20 at first. |
| `routes` | comma list | No | Only these route IDs, for example `118-3` |
| `time` | Unix ms | No | Show departures from this time instead of now |

The city and stop ID go in the path. The stop ID comes from [GetCityData](GetCityData.md).

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`/varna/virtual-board/1000?limit=5`. One of five departures:

```json
{
  "departures": [
    [
      [
        "118-3_1068_1926_20261209_1954",
        "varna",
        ["118-3", "varna", "default", 3, "#f02c40", "118", { "bg": "Обръщач 118 газстанция /за Почивка/ — Почивка /обръщач/", "en": "Obrashtach 118 — Pochivka" }],
        { "bg": "Тополи", "en": "Topoli" },
        "",
        "3"
      ],
      [1796841000000, -111000, 1, null],
      "3/0911",
      null
    ]
  ],
  "hasMore": true,
  "alerts": []
}
```

### Fields that matter

Each departure is an array of four parts:

| Part | Contents |
|---|---|
| `[0]` trip | `[id, city, route, headsign, shortName, brigade]`. `route` has the same layout as in [GetCityData](GetCityData.md). `shortName` was empty in Varna. `brigade` (`"3"`) is the duty number, see [GetBrigades](GetBrigades.md). |
| `[1]` timing | `[scheduledMs, delayMs, status, platform]`. The expected time is `scheduledMs + delayMs`. A negative delay means early. `status`: `0` scheduled (no vehicle yet), `1` the vehicle is on this trip, `2` it's still on its previous trip, `3` cancelled. |
| `[2]` vehicle | Vehicle ID, such as `"3/0911"`, or `null` when no vehicle is assigned yet |
| `[3]` occupancy | `null` in every row we saw. A fifth slot, `driverChange`, can also appear. |

- `hasMore`: `true` when there are more departures beyond `limit`.
- `alerts`: notices for the stop. It was empty in our sample.

## Notes

- Live data with no cache headers. Poll at most every 20 to 30 seconds per stop, and stay under the 180 requests a minute limit across all stops.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
