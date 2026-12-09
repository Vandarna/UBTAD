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

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`stationId=49`. One of 7 live vehicles and two of 10 schedule lines:

```json
{
  "liveData": [
    {
      "device": "892_2",
      "line": 10,
      "currentLines": [10],
      "allLines": [10],
      "virtual": false,
      "arriveTime": "20:33",
      "arriveIn": "-",
      "direction": 1,
      "distanceLeft": "-",
      "state": 0,
      "busState": 1,
      "deviceKind": 0,
      "position": { "lat": 43.2006, "lon": 27.9064789 },
      "extrasFlags": 7,
      "lastComm": 180
    }
  ],
  "schedule": [
    { "line": 9, "data": [{ "text": "21:15" }] },
    { "line": 10, "data": [{ "text": "20:33", "device": "892_2" }, { "text": "21:03" }] }
  ],
  "commLostDevs": { "892_2": 30, "902_2": 7 }
}
```

### Fields that matter

- `liveData[].device`: the vehicle ID. Pass it as `deviceId` to [GetDeviceStateAndStations](GetDeviceStateAndStations.md).
- `liveData[].line`: the line number.
- `liveData[].arriveTime`: expected arrival as local `HH:MM`. `arriveIn` and `distanceLeft` were `"-"` for every vehicle in our sample.
- `liveData[].position`: the vehicle's last known position.
- `liveData[].lastComm`: we think this is seconds since the vehicle last reported. Unconfirmed.
- `schedule[]`: timetable times per line. An entry with a `device` is matched to a live vehicle.
- `commLostDevs`: vehicles that stopped reporting, keyed by device ID. The meaning of the number is unknown.
- `state`, `busState`, `deviceKind`, `extrasFlags`, `direction`: numeric codes we haven't decoded.

## Notes

- Responses send `Cache-Control: no-cache`. Poll a stop at most every 20 to 30 seconds, and only while someone is looking at it.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
