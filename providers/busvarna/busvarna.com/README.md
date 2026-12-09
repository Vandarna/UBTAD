# busvarna.com

- Provider: [BusVarna](../)
- Status: Documented

## What this host does

Serves the busVarna website and three APIs: the website's own `/api/` endpoints, OneBusAway SIRI under `/onebusaway-api-webapp/siri/`, and the OneBusAway REST API under `/onebusaway-api-webapp/api/where/`.

Base URL: `https://busvarna.com/`

## Auth

- `/api/` endpoints: None. They work without the `JSESSIONID` cookie the site sets.
- SIRI and REST endpoints: API key in the `key` query parameter. The website publishes a fixed key in [GetConfig](endpoints/GetConfig.md), written here as `<oba-key>`. Without a key, these endpoints return 200 with an empty body.

## Rate limits and quirks

- Served through Cloudflare. We saw no rate-limit headers.
- CORS: every endpoint we tried returned 403 when the request carried an `Origin` from another site. Browsers on other sites are blocked, so call it from a server.
- Cloudflare sometimes blocks scripted requests. A plain request to the home page got 403 once and 200 later the same day.
- JSONP: most endpoints accept `callback=<name>` and wrap the response as `<name>({...})`. Leave it out for plain JSON.
- jQuery adds a cache-busting `_=<timestamp>` parameter. The server ignores it.
- `.json` SIRI URLs redirect (302) to a path with a double slash and `&type=json`. Follow redirects.
- IDs carry the agency prefix `TASRUD_`. Some parameters want the ID without it (SIRI `LineRef`, `MonitoringRef`, `VehicleRef`).
- The public line number (`shortName`, `PublishedLineName`) is different from the internal route ID: route `TASRUD_60` is line 7, and `TASRUD_7` is line 14.
- Stop codes are the six-digit `88xxxx` numbers shown at stops, the same as other Varna providers.
- Vehicle IDs are usually registration plates (`TASRUD_B8678HX`). Some are fleet numbers (`TASRUD_302`).

## Endpoints

### Website API (`/api/`)

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetConfig](endpoints/GetConfig.md) | GET | `/api/config` | None | Documented |
| [GetSearch](endpoints/GetSearch.md) | GET | `/api/search` | None | Documented |
| [GetAutocomplete](endpoints/GetAutocomplete.md) | GET | `/api/autocomplete` | None | Documented |
| [GetStopsWithinBounds](endpoints/GetStopsWithinBounds.md) | GET | `/api/stops-within-bounds` | None | Documented |
| [GetStopsOnRouteForDirection](endpoints/GetStopsOnRouteForDirection.md) | GET | `/api/stops-on-route-for-direction` | None | Documented |
| [GetStopForId](endpoints/GetStopForId.md) | GET | `/api/stop-for-id` | None | Documented |

### SIRI (`/onebusaway-api-webapp/siri/`)

Shared details are in [siri/README.md](endpoints/siri/README.md).

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetSiriStopMonitoring](endpoints/siri/GetSiriStopMonitoring.md) | GET | `/siri/stop-monitoring.json` | API key | Documented |
| [GetSiriVehicleMonitoring](endpoints/siri/GetSiriVehicleMonitoring.md) | GET | `/siri/vehicle-monitoring.json` | API key | Documented |

### OneBusAway REST (`/onebusaway-api-webapp/api/where/`)

Shared details are in [oba-rest/README.md](endpoints/oba-rest/README.md).

| Page | Path | What it returns |
|---|---|---|
| [GetCurrentTime](endpoints/oba-rest/GetCurrentTime.md) | `current-time.json` | Server time |
| [GetAgenciesWithCoverage](endpoints/oba-rest/GetAgenciesWithCoverage.md) | `agencies-with-coverage.json` | The agency and its area |
| [GetRouteIdsForAgency](endpoints/oba-rest/GetRouteIdsForAgency.md) | `route-ids-for-agency/{agencyId}.json` | Every route ID |
| [GetRoutesForAgency](endpoints/oba-rest/GetRoutesForAgency.md) | `routes-for-agency/{agencyId}.json` | Every route |
| [GetRoute](endpoints/oba-rest/GetRoute.md) | `route/{routeId}.json` | One route |
| [GetStop](endpoints/oba-rest/GetStop.md) | `stop/{stopId}.json` | One stop |
| [GetStopsForLocation](endpoints/oba-rest/GetStopsForLocation.md) | `stops-for-location.json` | Stops near a point |
| [GetStopsForRoute](endpoints/oba-rest/GetStopsForRoute.md) | `stops-for-route/{routeId}.json` | A route's stops and shapes by direction |
| [GetArrivalsAndDeparturesForStop](endpoints/oba-rest/GetArrivalsAndDeparturesForStop.md) | `arrivals-and-departures-for-stop/{stopId}.json` | Live and scheduled arrivals |
| [GetScheduleForStop](endpoints/oba-rest/GetScheduleForStop.md) | `schedule-for-stop/{stopId}.json` | A stop's full timetable for one day |
| [GetVehiclesForAgency](endpoints/oba-rest/GetVehiclesForAgency.md) | `vehicles-for-agency/{agencyId}.json` | Every vehicle in service |
| [GetTripDetails](endpoints/oba-rest/GetTripDetails.md) | `trip-details/{tripId}.json` | One trip's stops and live status |

## HTML pages

These aren't APIs, but they're useful to link to:

| Path | Contents |
|---|---|
| `/routes/index` | List of all lines |
| `/where/schedule?id={stopId}` | A stop's timetable with a calendar |
| `/m/?q={stop code or line}` | Text-only mobile page with live arrivals |
| `/wiki/Developers/Index` | Linked from the site, but returned HTTP 500 |

## Changelog

- 2026-12-09: folder created from a browser capture. The same day, every endpoint referenced by the site's `Config.js`, `api/config`, `RouteMap.js`, `Popups.js`, and `Sidebar.js` was tested, plus the standard OneBusAway REST endpoints. All returned data.
