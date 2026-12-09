# GetTrains

- Provider: `bdzmap`
- Host: `www.bdzmap.com`
- What it does: returns every tracked passenger train with GPS position, bearing, delay, and predicted times at upcoming stops.
- Status: Documented

| | |
|---|---|
| URL | `https://www.bdzmap.com/api/trains` |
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

One of 59 trains. `infoWindow` (HTML) is shortened:

```json
{
  "trains": [
    {
      "train": 2615,
      "lat": 43.10622024536133,
      "lng": 27.59861183166504,
      "category_id": 3,
      "catStr": "BV",
      "station": "Синдел",
      "stationId": "290205",
      "next_station": "Белослав",
      "delay": 5,
      "date": "2026-12-09 18:20:44",
      "bearing": 33.63884353637695,
      "order": 22,
      "origin": "София - Север",
      "destination": "Варна",
      "infoWindow": "<div class=\"infowindow\" ...",
      "scrollbarItem": null,
      "LocNumber": null,
      "WagCount": null,
      "sourceType": "live_gps",
      "isLiveGps": true,
      "operator": "БДЖ – Пътнически превози",
      "operatorId": "bdz",
      "currentStatus": "IN_TRANSIT_TO",
      "gpsTimestamp": 1796840444,
      "delayTrend": "stable",
      "delayDelta": 0,
      "stopUpdates": [
        { "stopId": "270223", "stopSequence": 22, "delayMinutes": 5, "arrivalTime": "2026-12-09T14:06:00.000Z", "departureTime": "2026-12-09T14:06:00.000Z" }
      ],
      "lastUpdate": 1796840445158
    }
  ],
  "count": 59,
  "timestamp": 1796840737936,
  "snapshotFetchedAt": 1796840445158,
  "nextUpdateAt": 1796840745158,
  "source": "cached"
}
```

That train listed 10 stop updates; one is shown.

### Fields that matter

- `train`: the train number, as a number.
- `stationId`: BDZ's six-digit station ID. It matches `id` in [GetStationsEnriched](GetStationsEnriched.md).
- `delay`: minutes late. `delayTrend` and `delayDelta` show the change since the last update.
- `bearing`: direction of travel in degrees.
- `operatorId`: `bdz` or a private operator such as `ivkoni`.
- `stopUpdates[]`: predicted times per stop in UTC, with per-stop delay.
- `nextUpdateAt`: Unix milliseconds of the next server refresh. Don't poll before it.

## Notes

- `Cache-Control: public, max-age=30, s-maxage=45, stale-while-revalidate=60`. The server refreshes about every 5 minutes (`snapshotFetchedAt` to `nextUpdateAt`), so polling more often than every 30 seconds gains nothing.
- `date` has no time zone, but it's UTC. It matched `gpsTimestamp` exactly in our sample.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
