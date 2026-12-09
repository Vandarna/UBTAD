# GTFS Realtime vehicle positions

- Provider: `sofia-traffic-gtfs`
- Host: `gtfs.sofiatraffic.bg`
- What it does: returns the current position of every vehicle in service in Sofia.
- Status: Documented

| | |
|---|---|
| URL | `https://gtfs.sofiatraffic.bg/api/v1/vehicle-positions` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (`Access-Control-Allow-Origin: *`) |
| Content-Type | `application/octet-stream` (GTFS Realtime protobuf) |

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
| 200 | The feed |

### Example

About 65 KB with 559 entities. Decoded with `gtfs-realtime.proto`, one entity:

```
header {
  gtfs_realtime_version: "2.0"
  incrementality: FULL_DATASET
  timestamp: 1796840725
}
entity {
  id: "A54-A1732-4-19-33850999111"
  vehicle {
    trip {
      trip_id: "A54-A1732-4-19-33850999111"
      schedule_relationship: SCHEDULED
      route_id: "A54"
    }
    position {
      latitude: 42.717693
      longitude: 23.278585
      speed: 0
    }
    current_status: IN_TRANSIT_TO
    timestamp: 1796840722
    congestion_level: RUNNING_SMOOTHLY
    stop_id: "A2090"
    vehicle { id: "A2830" }
    occupancy_status: MANY_SEATS_AVAILABLE
  }
}
```

### Fields that matter

- `trip.trip_id`, `trip.route_id`: match `trips.txt` and `routes.txt` in the [static feed](GetStaticGtfs.md).
- `stop_id`: the stop the vehicle is heading to or standing at, depending on `current_status`.
- `vehicle.id`: the vehicle's ID.
- `timestamp`: Unix seconds of the position fix.
- `occupancy_status`, `congestion_level`: present on the entity we decoded. We haven't checked how often they change.

## Notes

- The feed holds every vehicle. Refresh it no more than every 10 to 15 seconds.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
