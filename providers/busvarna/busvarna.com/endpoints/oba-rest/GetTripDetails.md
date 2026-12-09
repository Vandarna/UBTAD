# GetTripDetails

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns one trip's full stop list with times, and its live status.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/trip-details/{tripId}.json` |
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

`trip-details/TASRUD_4210_149799_2_10.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "tripId": "TASRUD_4210_149799_2_10",
      "serviceDate": 1796767200000,
      "frequency": null,
      "situationIds": [],
      "schedule": {
        "frequency": null,
        "nextTripId": "",
        "previousTripId": "TASRUD_4210_149799_2_9",
        "stopTimes": [
          { "arrivalTime": 77400, "departureTime": 77400, "distanceAlongTrip": 0.1382362440168997, "historicalOccupancy": "", "stopHeadsign": "", "stopId": "TASRUD_988" }
        ],
        "timeZone": "Europe/Sofia"
      },
      "status": {
        "activeTripId": "TASRUD_4210_149799_2_10",
        "nextStop": "TASRUD_1216",
        "nextStopTimeOffset": 67,
        "position": { "lat": 43.21416923955427, "lon": 27.926045600692163 },
        "predicted": true,
        "scheduleDeviation": -89,
        "distanceAlongTrip": 8035.816385901737,
        "totalDistanceAlongTrip": 11218.36396099389,
        "vehicleId": "TASRUD_B8678HX"
      }
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `schedule.stopTimes[].arrivalTime`: seconds after midnight on `serviceDate`, not Unix time. `77400` is 21:30.
- `schedule.previousTripId`, `nextTripId`: the vehicle's trips before and after this one.
- `status`: the same live object as `tripStatus` in [GetVehiclesForAgency](GetVehiclesForAgency.md).

## Notes

- The trip ID comes from SIRI (`DatedVehicleJourneyRef`) or from the REST arrivals and vehicles endpoints.
- 24 stop times came back; one is shown.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
