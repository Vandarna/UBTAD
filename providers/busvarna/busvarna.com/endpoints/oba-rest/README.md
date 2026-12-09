# OneBusAway REST API

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: the standard OneBusAway REST API for Varna: agencies, routes, stops, live arrivals, timetables, vehicles, and trips.
- Status: Documented for the 12 endpoints below

| | |
|---|---|
| Base URL | `https://busvarna.com/onebusaway-api-webapp/api/where/` |
| Method | `GET` |
| Auth | API key (`key` query parameter) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`, from [GetConfig](../GetConfig.md). Without it, the response is 200 with an empty body. |

IDs in paths keep their prefix: `TASRUD` for the agency, `TASRUD_60` for a route, `TASRUD_1142` for a stop. Paths end in `.json`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. The real status is also in the body's `code` field. |
| 200, empty body | Missing key |

### Response envelope

Every response has the same wrapper:

```json
{
  "code": 200,
  "currentTime": 1796846062163,
  "data": {
    "entry": {},
    "references": {
      "agencies": [],
      "routes": [],
      "situations": [],
      "stops": [],
      "trips": []
    }
  },
  "text": "OK",
  "version": 2
}
```

- `data.entry` holds a single result. List endpoints use `data.list` and `data.limitExceeded` instead.
- `data.references`: full objects for every agency, route, stop, and trip the result mentions by ID. Look IDs up here instead of making another call.
- Timestamps (`currentTime`, `serviceDate`, predicted and scheduled times) are Unix milliseconds. `serviceDate` is local midnight.
- The agency reference was the same in every response: `ОП ТАСРУД Варна`, timezone `Europe/Sofia`, website `https://tasrud-varna.com`.

## Endpoints

| Page | Path |
|---|---|
| [GetCurrentTime](GetCurrentTime.md) | `current-time.json` |
| [GetAgenciesWithCoverage](GetAgenciesWithCoverage.md) | `agencies-with-coverage.json` |
| [GetRouteIdsForAgency](GetRouteIdsForAgency.md) | `route-ids-for-agency/{agencyId}.json` |
| [GetRoutesForAgency](GetRoutesForAgency.md) | `routes-for-agency/{agencyId}.json` |
| [GetRoute](GetRoute.md) | `route/{routeId}.json` |
| [GetStop](GetStop.md) | `stop/{stopId}.json` |
| [GetStopsForLocation](GetStopsForLocation.md) | `stops-for-location.json` |
| [GetStopsForRoute](GetStopsForRoute.md) | `stops-for-route/{routeId}.json` |
| [GetArrivalsAndDeparturesForStop](GetArrivalsAndDeparturesForStop.md) | `arrivals-and-departures-for-stop/{stopId}.json` |
| [GetScheduleForStop](GetScheduleForStop.md) | `schedule-for-stop/{stopId}.json` |
| [GetVehiclesForAgency](GetVehiclesForAgency.md) | `vehicles-for-agency/{agencyId}.json` |
| [GetTripDetails](GetTripDetails.md) | `trip-details/{tripId}.json` |

## Notes

- The website itself only calls `current-time.json`. The others are standard OneBusAway endpoints that we found working on this server.
- OneBusAway has more REST endpoints than these. We documented only the ones we tested.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
