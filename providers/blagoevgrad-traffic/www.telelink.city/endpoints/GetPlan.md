# GetPlan

- Provider: `blagoevgrad-traffic`
- Host: `www.telelink.city`
- What it does: plans trips by bus and on foot between two points.
- Status: Documented

| | |
|---|---|
| URL | `https://www.telelink.city/api/v1/d2835d46-0fbd-4d65-aa94-a17a6304b460/transport/planner/plan` |
| Method | `POST` |
| Auth | None |
| CORS | Browser OK (the server reflects the request's `Origin`) |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

```json
{
  "fromPlace": {
    "lat": 42.0209,
    "lon": 23.0943
  },
  "toPlace": {
    "lat": 42.0108,
    "lon": 23.1085
  },
  "maxWalkDistance": 1200,
  "walkingSpeed": 1
}
```

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

From (42.0209, 23.0943) to (42.0108, 23.1085). One of 3 itineraries, with steps, shapes and stop lists left out:

```json
{
  "duration": 2128,
  "startTime": 1797014622,
  "endTime": 1797016750,
  "walkTime": 1558,
  "transitTime": 570,
  "waitingTime": 0,
  "walkDistance": 1493.3200000000002,
  "walkLimitExceeded": true,
  "elevationLost": 0.0,
  "elevationGained": 0.0,
  "transfers": 0,
  "legs": [
    {
      "mode": "WALK",
      "route": "",
      "routeType": 99999,
      "startTime": 1797014622,
      "endTime": 1797014971,
      "departureDelay": 0,
      "arrivalDelay": 0,
      "realTime": false,
      "pathway": false,
      "isNonExactFrequency": false,
      "interlineWithPreviousLeg": false,
      "from": {
        "name": "Origin",
        "arrival": 1797014622,
        "departure": 1797014622,
        "lat": 42.0209,
        "lon": 23.0943,
        "vertexType": "NORMAL"
      },
      "to": {
        "name": "Калисто / Kalisto",
        "arrival": 1797014971,
        "departure": 1797014971,
        "stopId": 27,
        "lat": 42.0206269,
        "lon": 23.0905126,
        "stopCode": "S24",
        "vertexType": "TRANSIT",
        "wheelchairBoarding": 0
      },
      "rentedBike": false,
      "duration": 349,
      "transitLeg": false,
      "wheelchairAccessible": 0,
      "bikesAllowed": 0
    },
    {
      "mode": "BUS",
      "route": "1",
      "tripId": "5.3828",
      "routeId": 1,
      "routeType": 3,
      "startTime": 1797014971,
      "endTime": 1797015541,
      "departureDelay": 241,
      "arrivalDelay": 241,
      "realTime": true,
      "pathway": false,
      "isNonExactFrequency": false,
      "interlineWithPreviousLeg": false,
      "from": {
        "name": "Калисто / Kalisto",
        "arrival": 1797014971,
        "departure": 1797014971,
        "stopId": 27,
        "stopIndex": 11,
        "lat": 42.0206269,
        "lon": 23.0905126,
        "stopCode": "S24",
        "vertexType": "TRANSIT",
        "wheelchairBoarding": 0
      },
      "to": {
        "name": "ЗМК / ZMK",
        "arrival": 1797015541,
        "departure": 1797015541,
        "stopId": 34,
        "stopIndex": 18,
        "lat": 42.0053582,
        "lon": 23.1020232,
        "stopCode": "S31",
        "vertexType": "TRANSIT",
        "wheelchairBoarding": 0
      },
      "rentedBike": false,
      "duration": 570,
      "transitLeg": true,
      "wheelchairAccessible": 2,
      "bikesAllowed": 2
    },
    {
      "mode": "WALK",
      "route": "",
      "routeType": 99999,
      "startTime": 1797015541,
      "endTime": 1797016750,
      "departureDelay": 0,
      "arrivalDelay": 0,
      "realTime": false,
      "pathway": false,
      "isNonExactFrequency": false,
      "interlineWithPreviousLeg": false,
      "from": {
        "name": "ЗМК / ZMK",
        "arrival": 1797015541,
        "departure": 1797015541,
        "stopId": 34,
        "lat": 42.0053582,
        "lon": 23.1020232,
        "stopCode": "S31",
        "vertexType": "TRANSIT",
        "wheelchairBoarding": 0
      },
      "to": {
        "name": "Destination",
        "arrival": 1797016750,
        "departure": 1797016750,
        "lat": 42.0108,
        "lon": 23.1085,
        "vertexType": "NORMAL"
      },
      "rentedBike": false,
      "duration": 1209,
      "transitLeg": false,
      "wheelchairAccessible": 0,
      "bikesAllowed": 0
    }
  ],
  "tooSloped": false
}
```

### Fields that matter

- Same fields as the BurgasBus page [GetPlan](../../../burgasbus/www.telelink.city/endpoints/GetPlan.md). Only the tenant ID differs.

## Notes

- Tenant ID for Blagoevgrad: `d2835d46-0fbd-4d65-aa94-a17a6304b460`, from [GetPlannerSettings](../../blgtraffic.bg/endpoints/GetPlannerSettings.md).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
