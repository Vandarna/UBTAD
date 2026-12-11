# GetDestStations

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: lists the stops you can reach directly from a stop, so the board can show only lines going there.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/GetDestStations` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `stationId` | integer | Yes | The departure stop |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?stationId=49`. Two of 18 destinations:

```json
[
  { "id": 118, "text": "БИТОЛЯ /за квартали/" },
  { "id": 2, "text": "Бл. 22" }
]
```

### Fields that matter

- `id`: pass it as `destStationId` to [FindStationDevices](FindStationDevices.md) or the [WebSocket](WebSocket.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
