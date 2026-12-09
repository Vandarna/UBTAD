# GetVehiclesForAgency

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns every vehicle the agency has in service, with position and trip status.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/vehicles-for-agency/{agencyId}.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`. See [README](README.md). |


### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty body means the key is missing. |

### Example

`vehicles-for-agency/TASRUD.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "limitExceeded": false,
    "list": [
      {
        "vehicleId": "TASRUD_318",
        "tripId": "TASRUD_4210_182025_1_16",
        "lastUpdateTime": 1796846055000,
        "lastLocationUpdateTime": 1796846055000,
        "location": { "lat": 43.24959182739258, "lon": 27.840911865234375 },
        "phase": "in_progress",
        "status": "SCHEDULED",
        "tripStatus": {
          "activeTripId": "TASRUD_4210_182025_1_16",
          "closestStop": "TASRUD_909",
          "nextStop": "TASRUD_1278",
          "nextStopTimeOffset": 118,
          "orientation": 263.7458503329182,
          "position": { "lat": 43.248700250779656, "lon": 27.840789342297416 },
          "predicted": true,
          "scheduleDeviation": 111,
          "distanceAlongTrip": 1613.519845820294,
          "totalDistanceAlongTrip": 12619.718269835193,
          "vehicleId": "TASRUD_318"
        }
      }
    ],
    "outOfRange": false
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `location`: the last GPS fix. `tripStatus.position`: where OneBusAway places the vehicle on its route.
- `tripStatus.scheduleDeviation`: seconds late. Negative is early.
- `tripStatus.nextStop`, `nextStopTimeOffset`: next stop and seconds until it.
- `tripId`: the trip's route and headsign are in `references.trips`.

## Notes

- 156 vehicles came back on 2026-12-09, about 21 KB. One is shown, shortened.
- This is the cheapest way to draw every bus on a map. Refresh every 15 to 30 seconds.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
