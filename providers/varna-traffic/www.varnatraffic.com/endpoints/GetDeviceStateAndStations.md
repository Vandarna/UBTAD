# GetDeviceStateAndStations

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: returns one vehicle's position, the path it has driven, and its upcoming stops with expected times.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/GetDeviceStateAndStations` |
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
| `deviceId` | string | Yes | A vehicle ID such as `892_2`, from `liveData[].device` in [FindStationDevices](FindStationDevices.md) |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`deviceId=892_2`. Shortened as noted:

```json
{
  "trail": [
    { "lat": 43.2006, "lon": 27.9064789 },
    { "lat": 43.2004, "lon": 27.9067 }
  ],
  "device": {
    "state": 1,
    "position": { "lat": 43.2006, "lon": 27.9064789 },
    "direction": 1,
    "deviceKind": 0,
    "commLost": true,
    "commLostTimeout": 30
  },
  "trailStations": ["38", "1"],
  "nextStations": [
    { "id": 38, "name": "ОБРЪЩАЧ - 1", "arriveTime": "20:30", "arriveIn": "-30:39", "inRange": true },
    { "id": 1, "name": "ЖП гара", "arriveTime": "20:30", "arriveIn": "3:32" }
  ],
  "lines": [{ "line": 10, "isCurrent": true }]
}
```

`trail` had 123 points, and `trailStations` and `nextStations` had 10 entries each.

### Fields that matter

- `trail`: the vehicle's recent positions. The first point matched `device.position`, so the newest point seems to come first.
- `device.commLost`: `true` when the vehicle has stopped reporting.
- `nextStations[].id`: stop IDs from [GetStations](GetStations.md). `trailStations` holds the same IDs as strings.
- `nextStations[].arriveIn`: time left as `M:SS`. A negative value appeared for a stop the vehicle was already at.
- `lines[].isCurrent`: the line the vehicle is running now.

## Notes

- Live data. Poll only while a user is following the vehicle.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
