# GTFS Realtime trip updates

- Provider: `sofia-traffic-gtfs`
- Host: `gtfs.sofiatraffic.bg`
- What it does: returns predicted arrival and departure times at upcoming stops for every active trip in Sofia.
- Status: Documented

| | |
|---|---|
| URL | `https://gtfs.sofiatraffic.bg/api/v1/trip-updates` |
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

About 714 KB with 1,109 entities. Decoded, the first entity with two of its stop time updates:

```
entity {
  id: "TM24-TM873-4-18-3955285581"
  trip_update {
    trip {
      trip_id: "TM24-TM873-4-18-3955285581"
      schedule_relationship: SCHEDULED
      route_id: "TM24"
    }
    stop_time_update {
      arrival   { time: 1796841600 uncertainty: 0 }
      departure { time: 1796841600 uncertainty: 0 }
      stop_id: "TM0910"
      schedule_relationship: SCHEDULED
    }
    stop_time_update {
      arrival   { time: 1796841720 uncertainty: 0 }
      departure { time: 1796841720 uncertainty: 0 }
      stop_id: "TM0342"
      schedule_relationship: SCHEDULED
    }
  }
}
```

### Fields that matter

- `stop_time_update[].arrival.time`, `departure.time`: predicted Unix seconds. The entities we looked at gave absolute times, not `delay`.
- `stop_time_update[].stop_id`: matches `stops.txt` in the [static feed](GetStaticGtfs.md).
- `trip.trip_id`, `trip.route_id`: match `trips.txt` and `routes.txt`.

## Notes

- To build a departure board for one stop, scan every entity for that `stop_id`. The feed has no per-stop filter.
- This is the largest realtime feed. Download it once per refresh and share it between users instead of fetching it per request.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
