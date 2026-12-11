# www.varnatraffic.com

- Provider: [VarnaTraffic](../)
- Status: Documented

## What this host does

Serves the VarnaTraffic website and the JSON endpoints its pages call: stops, live arrivals, a vehicle's position and next stops, the trip planner, and HTML timetable pages.

Base URL: `https://www.varnatraffic.com/`

## Auth

None. A plain `GET` with no extra headers returned data on 2026-12-09. The website itself sends `X-Requested-With: XMLHttpRequest`, and some clients add a `Referer` of `https://www.varnatraffic.com/`. Neither was required.

## Rate limits and quirks

- We saw no rate-limit headers. The server is IIS (`Server: Microsoft-IIS/10.0`).
- CORS: responses carry no `Access-Control-Allow-Origin` header, so browsers on other sites are blocked. Call it from a server.
- `GetStations` is cached for a year (`private, max-age=31536000`) with an ETag. The live endpoints send `Cache-Control: no-cache`.
- Times are local strings like `"20:33"`, not timestamps.
- Stop names are uppercase Bulgarian and often include a direction in slashes, such as `/за Варна/`.
- Stop IDs in this API (for example `49`, `952`) are not the same as the six-digit `88xxxx` stop codes used by the Ttickets Varna API.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStations](endpoints/GetStations.md) | GET | `/Ajax/GetStations` | None | Documented |
| [FindStationDevices](endpoints/FindStationDevices.md) | GET | `/Ajax/FindStationDevices` | None | Documented |
| [GetDeviceStateAndStations](endpoints/GetDeviceStateAndStations.md) | GET | `/Ajax/GetDeviceStateAndStations` | None | Documented |
| [CalcRoute](endpoints/CalcRoute.md) | GET | `/Ajax/CalcRoute` | None | Documented |
| [FindNearestStations](endpoints/FindNearestStations.md) | GET | `/Ajax/FindNearestStations` | None | Documented |
| [FindStation](endpoints/FindStation.md) | GET | `/Ajax/FindStation` | None | Documented |
| [GetDestStations](endpoints/GetDestStations.md) | GET | `/Ajax/GetDestStations` | None | Documented |
| [WebSocket](endpoints/WebSocket.md) | WebSocket | `wss://www.varnatraffic.com/api/WS` | None | Documented |
| [GetLineTimetablePage](endpoints/GetLineTimetablePage.md) | GET | `/bg-BG/Line/Index/{line}` | None | Partial |

## Changelog

- 2026-12-09: folder created. Every endpoint was requested once on this date.
- 2026-12-11: added the live WebSocket and three search endpoints, found in the scripts served through `/Ajax/ComboService`. `FindStationDevices` updated with new fields.
