# GetBdzVehicles

- Provider: `trinmo`
- Host: `map.trinmo.org`
- What it does: returns every live BDZ train with position, delay, progress along its route, and details of the locomotive.
- Status: Documented

| | |
|---|---|
| URL | `https://map.trinmo.org/api/bdz/vehicles` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

About 166 KB. One of 82 trains. The `locomotive` object is cut to a few fields, and its `photo` block (image URL and photographer) is left out:

```json
{
  "vehicles": [
    {
      "vehicleId": "BDZ-463",
      "tripId": "463-MBV-20261130",
      "routeId": "TRAIN_463",
      "refId": "MBV",
      "routeShortName": "463",
      "routeColor": "b00020",
      "lineType": "TRAIN",
      "vehicleType": "TRAIN",
      "inventoryNumber": "80040",
      "lat": 42.81832504272461,
      "lon": 23.35761833190918,
      "bearing": 239.08119201660156,
      "speed": null,
      "delayMin": 0,
      "punctuality": "on_time",
      "nextStopId": "260018",
      "nextStop": "София - Север",
      "currentStatus": "IN_TRANSIT_TO",
      "headsign": "София",
      "timestamp": 1796840719,
      "realtime": true,
      "rail": {
        "number": "463",
        "categoryId": "MBV",
        "categoryLongName": "Международен бърз влак",
        "operator": "BDZ",
        "status": "Движи се по график",
        "delayMin": 0,
        "busReplacement": false,
        "wagonCount": 3,
        "locomotive": {
          "number": "80040",
          "model": "Локомотиви серия 80.000 (Сименс Смартрон)",
          "vehicleUrl": "https://trinmo.org/rail-transport/fleet-list/vehicle/275"
        },
        "origin": "Русе",
        "originTime": "14:25",
        "destination": "София",
        "destinationTime": "20:41",
        "currentStation": "Мездра",
        "currentStationId": "270009",
        "nextStation": "София - Север",
        "nextStationId": "260018",
        "nextStationExpected": "20:36",
        "cancelled": false,
        "stopIndex": 17,
        "stopCount": 20,
        "progress": 0.9666335980692211,
        "shapeId": "shape_db9de5a9f4053cc1"
      }
    }
  ],
  "at": 1796840719942,
  "stale": false
}
```

### Fields that matter

- `routeShortName`, `rail.number`: the train number. Pass it to [GetBdzTrain](GetBdzTrain.md).
- `delayMin`, `punctuality`: delay in minutes, and a label such as `on_time` or `late`.
- `nextStopId`, `rail.currentStationId`: BDZ station IDs from [GetBdzStops](GetBdzStops.md).
- `rail.progress`: share of the route completed, from 0 to 1.
- `rail.shapeId`: pass the train number to [GetBdzShapes](GetBdzShapes.md) to get this shape.
- `rail.busReplacement`, `rail.cancelled`: service changes.
- `rail.status` is BDZ's own text and doesn't always agree with `delayMin`. One train had `delayMin: 8` and the status "Закъснение 1 мин." (1 minute late).
- `stale`: `true` when the upstream data is old.

## Notes

- `Cache-Control: no-store`. Refreshing every 15 to 30 seconds is enough for a map.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
