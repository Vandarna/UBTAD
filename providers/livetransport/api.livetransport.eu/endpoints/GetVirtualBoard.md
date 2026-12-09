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
| `limit` | integer | No | How many departures to return. We used `5`. |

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
| `[0]` trip | `[tripId, city, routeRow, destination {bg, en}, "", "3"]`. `routeRow` has the same layout as a route in [GetCityData](GetCityData.md). We don't know what the empty string and the last value (`"3"`) mean. |
| `[1]` timing | `[scheduledMs, delayMs, realtimeFlag, null]`. The expected time is `scheduledMs + delayMs`. A negative delay means early. The third slot was `1` in all five rows. We assume it marks live data. |
| `[2]` vehicle | Vehicle ID, such as `"3/0911"` |
| `[3]` | `null` in every row we saw |

- `hasMore`: `true` when there are more departures beyond `limit`.
- `alerts`: notices for the stop. It was empty in our sample.

## Notes

- Live data with no cache headers. Poll at most every 20 to 30 seconds per stop, and stay under the 180 requests a minute limit across all stops.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
