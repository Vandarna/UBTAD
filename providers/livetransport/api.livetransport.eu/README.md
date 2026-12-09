# api.livetransport.eu

- Provider: [LiveTransport](../)
- Status: Documented

## What this host does

The whole LiveTransport API: the list of cities, each city's routes and stops, live departure boards, trips, timetables, duties, alerts, vehicle details, what actually ran (dispatches), punctuality statistics, the trip planner, push notifications, and a WebSocket with live vehicle positions.

Base URL: `https://api.livetransport.eu/{city}/`, except `/regions` and `/notifications`, which have no city.

## Auth

None. Requests worked with and without `Referer` and `Origin` headers.

## Rate limits and quirks

- Rate limit: `RateLimit-Limit: 180` and `RateLimit-Reset: 60`, so 180 requests a minute per client. `RateLimit-Remaining` counts down.
- CORS: `Access-Control-Allow-Origin` is only `https://livetransport.eu`, so browsers on other sites are blocked. Call it from a server.
- Served through Cloudflare.
- Most responses are positional arrays, not objects. The website's `js/api.js` names every slot, and the pages here use those names.
- Names come as `{bg, en}` objects or plain strings.
- Times are Unix milliseconds. Timetables use seconds after the day's `start`.
- Dates in paths and parameters are `YYYYMMDD`.
- The website writes path names in camelCase and converts them, so `virtualBoard` becomes `virtual-board` and `specialVehicles` becomes `special-vehicles`.
- Vehicle IDs contain `/` (`3/2682`). URL-encode them in paths.
- Some features are per city. [GetRegions](endpoints/GetRegions.md) says which (`dispatches`, `analytics`, `vehicleInfo`, `tripPlanner`).
- A city's snapshot can include stops outside the city, such as railway stations (city `bdz`).

## Endpoints

### City data and live departures

| Page | Path | What it returns |
|---|---|---|
| [GetRegions](endpoints/GetRegions.md) | `/regions` | Every country and city, with features |
| [GetCityData](endpoints/GetCityData.md) | `/{city}/data` | Every route and stop |
| [GetVirtualBoard](endpoints/GetVirtualBoard.md) | `/{city}/virtual-board/{stopId}` | Next departures from a stop |
| [GetStopDirections](endpoints/GetStopDirections.md) | `/{city}/stop/{stopId}/directions` | Directions each route runs from a stop |
| [GetRoute](endpoints/GetRoute.md) | `/{city}/route/{routeId}`, `/alerts` | A route's stop diagram, shapes, and alerts |
| [GetTrip](endpoints/GetTrip.md) | `/{city}/trip/{tripId}`, `/{city}/vehicle/{id}/trip` | One trip's stops, times, and vehicle |
| [GetTimetable](endpoints/GetTimetable.md) | `/{city}/timetable/{stop\|route}/{id}` | A day's timetable |
| [GetBrigades](endpoints/GetBrigades.md) | `/{city}/brigades/{routeId}`, `/{city}/brigade/{routeId}/{brigade}` | Duties and their trips |
| [GetAlerts](endpoints/GetAlerts.md) | `/{city}/alerts`, `/alerts/count` | Service alerts |
| [WebSocket](endpoints/WebSocket.md) | `wss://api.livetransport.eu/{city}` | Live vehicle positions |

### Vehicles, dispatches, and statistics

| Page | Path | What it returns |
|---|---|---|
| [GetVehicleInfo](endpoints/GetVehicleInfo.md) | `/{city}/vehicles/models`, `/vehicles/offline`, `/special-vehicles`, `/vehicle/{id}/info`, `/vehicle/{id}/image` | Vehicle models, details, and photos |
| [GetDispatches](endpoints/GetDispatches.md) | `/{city}/dispatches/...` | Which vehicle ran which trip, with delays |
| [GetAnalytics](endpoints/GetAnalytics.md) | `/{city}/analytics` | Punctuality statistics |

### Trip planner

| Page | Path | What it returns |
|---|---|---|
| [GetPlan](endpoints/GetPlan.md) | `/{city}/plan` | Itineraries between two places |
| [PlanFollowUps](endpoints/PlanFollowUps.md) | `/{city}/leg-departures`, `/select-departure`, `/refresh-itinerary` | Other departures, switching, live refresh |
| [GetGeocode](endpoints/GetGeocode.md) | `/{city}/geocode` | Place and stop search |

### Notifications

| Page | Path | What it returns |
|---|---|---|
| [Notifications](endpoints/Notifications.md) | `/notifications/key`, `PUT /notifications` | Web Push setup |

## Changelog

- 2026-12-09: folder created, verified for `varna`.
- 2026-12-09: rebuilt from the website's 35 script files. Every `GET` the website makes was tested once (34 calls, all 200). The WebSocket was opened twice. `PUT /notifications` wasn't called.
