# GetArrivalsAndDeparturesForStop

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the vehicles due at one stop, with scheduled times, live predictions, and each vehicle's position.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/arrivals-and-departures-for-stop/{stopId}.json` |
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

`arrivals-and-departures-for-stop/TASRUD_1142.json`. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "arrivalsAndDepartures": [
        {
          "routeId": "TASRUD_24",
          "routeShortName": "82",
          "routeLongName": "ЖП Гара - Владиславово / Railway Station - Vladislavovo",
          "tripId": "TASRUD_4210_163233_3_16",
          "tripHeadsign": "ЖП Гара - Бл. 407 / Railway Station - Vladislavovo bl. 407",
          "stopId": "TASRUD_1142",
          "stopSequence": 10,
          "totalStopsInTrip": 24,
          "serviceDate": 1796767200000,
          "scheduledArrivalTime": 1796846460000,
          "predictedArrivalTime": 1796845958000,
          "scheduledDepartureTime": 1796846460000,
          "predictedDepartureTime": 1796845958000,
          "predicted": true,
          "distanceFromStop": -518.5820667509979,
          "numberOfStopsAway": -2,
          "lastUpdateTime": 1796846035000,
          "vehicleId": "TASRUD_302",
          "status": "default",
          "tripStatus": {
            "position": { "lat": 43.2279787256498, "lon": 27.877907920147724 },
            "orientation": 172.65256245336158,
            "scheduleDeviation": -502,
            "nextStop": "TASRUD_1004",
            "closestStop": "TASRUD_966",
            "phase": "in_progress",
            "predicted": true,
            "vehicleId": "TASRUD_302"
          }
        }
      ],
      "nearbyStopIds": ["TASRUD_1217"],
      "situationIds": [],
      "stopId": "TASRUD_1142"
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `scheduledArrivalTime`, `predictedArrivalTime`: Unix milliseconds. `predicted: true` means the prediction comes from a tracked vehicle.
- `numberOfStopsAway`, `distanceFromStop`: negative values mean the vehicle has already passed the stop. The example bus had passed two stops earlier.
- `tripStatus.scheduleDeviation`: seconds off schedule. Negative is early.
- `tripStatus.position`, `orientation`: where the vehicle is and which way it's heading.
- `nearbyStopIds`: stops close by, such as the one across the road.

## Notes

- Two arrivals came back; one is shown with some fields left out.
- OneBusAway includes vehicles that left a few minutes ago. Standard servers accept `minutesBefore` and `minutesAfter` to change the window. We didn't test them here.
- Unlike SIRI stop monitoring, this also lists scheduled trips with no live data (`predicted: false`).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
