# FindStationDevices

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: returns the live arrival board for one stop: vehicles on their way, the timetable for each line, and how long since each vehicle last reported.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/FindStationDevices` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required. The website sends `X-Requested-With: XMLHttpRequest`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `stationId` | integer | Yes | The `id` from [GetStations](GetStations.md) |
| `destStationId` | integer | No | Only lines going to this stop, from [GetDestStations](GetDestStations.md) |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`stationId=49` on 2026-12-11. One of four live vehicles and one schedule line, with long IDs shortened:

```json
{
  "generatedAt": "2026-12-11T19:59:01.0051074Z",
  "liveData": [
    {
      "device": "908_2",
      "serverId": 2,
      "sourceId": "vt-source-v1-6d0057...",
      "carrierName": "Градски транспорт EАД",
      "tripId": "vt-trip-v1-6612cb...",
      "line": 13,
      "currentLines": [13],
      "currentRoutes": [
        {
          "routeId": "vt-route-v1-400ece...",
          "sourceId": "vt-source-v1-6d0057...",
          "line": 13,
          "routeShortName": "13",
          "carrierName": "Градски транспорт EАД",
          "catalogVersion": "vt-catalog-v1-8b9678...",
          "evidence": ["materialized_observed"]
        }
      ],
      "allLines": [13],
      "virtual": false,
      "arriveTime": "22:03",
      "scheduledAt": "2026-12-11T20:03:01.0000000Z",
      "arriveIn": "-",
      "direction": 1,
      "distanceLeft": "-",
      "state": 0,
      "busState": 0,
      "deviceKind": 0,
      "position": { "lat": 43.2006836, "lon": 27.9066 },
      "extrasFlags": 7,
      "lastComm": 180
    }
  ],
  "schedule": [
    {
      "line": 10,
      "data": [
        { "text": "22:03", "scheduledAt": "2026-12-11T20:03:01.0000000Z", "routeShortName": "10", "carrierName": "Градски транспорт EАД", "device": "898_2" }
      ]
    }
  ],
  "commLostDevs": {}
}
```

### Fields that matter

- `generatedAt`: when the server built the board, in UTC.
- `liveData[].device`: the vehicle ID. Pass it as `deviceId` to [GetDeviceStateAndStations](GetDeviceStateAndStations.md).
- `liveData[].line`: the line number. `currentRoutes[].routeShortName` gives it as text.
- `liveData[].arriveTime`: expected arrival as local `HH:MM`. `scheduledAt` is the timetable time in UTC.
- `liveData[].position`: the vehicle's last known position.
- `liveData[].carrierName`: the operator.
- `tripId`, `routeId`, `sourceId`, `catalogVersion`: long hashed IDs (`vt-trip-v1-...`). Schedule entries carry them too, plus `serverId`.
- `currentRoutes[].evidence`: how the route was matched to the vehicle. `materialized_observed` was the only value seen.
- `liveData[].lastComm`: we think this is seconds since the vehicle last reported. Unconfirmed.
- `schedule[]`: timetable times per line. An entry with a `device` is matched to a live vehicle.
- `commLostDevs`: vehicles that stopped reporting, keyed by device ID.
- `arriveIn` and `distanceLeft` were `"-"`. `state`, `busState`, `deviceKind`, `extrasFlags`, `direction` are numeric codes we haven't decoded.

## Notes

- The [WebSocket](WebSocket.md) pushes this same board about every 4 seconds. Use it instead of polling.
- If you poll, `Cache-Control: no-cache` is set. Poll at most every 20 to 30 seconds, and only while someone is looking at the stop.
- Between 2026-12-09 and 2026-12-11 VarnaTraffic added `generatedAt`, `scheduledAt`, `carrierName`, `tripId`, `currentRoutes`, and the hashed IDs. The older fields didn't change.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-11
