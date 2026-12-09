# BusVarna

- Status: Documented

## What it is

busVarna (`busvarna.com`) is Varna's live bus map and stop board. It runs OneBusAway, the open source transit information system, in its "enterprise" web app form. That gives it three API layers on one host:

- The website's own JSON endpoints under `/api/`: search, stops in an area, stops on a route, and a stop popup with live arrivals.
- SIRI endpoints under `/onebusaway-api-webapp/siri/`: live stop monitoring and vehicle monitoring.
- The standard OneBusAway REST API under `/onebusaway-api-webapp/api/where/`: agencies, routes, stops, arrivals, schedules, vehicles, and trips.

Data comes from Varna's city transport operator. The agency ID is `TASRUD` (ОП ТАСРУД Варна), and every ID carries that prefix: stops `TASRUD_1142`, routes `TASRUD_60`, trips `TASRUD_4210_149799_2_10`.

Older app configs list an API at `api.busvarna.com` with `/stations` and `/live/` paths and a Bearer token. That hostname didn't resolve on 2026-12-09. The real API is on `busvarna.com` itself.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`busvarna.com`](busvarna.com/) | Website, its JSON API, SIRI, and the OneBusAway REST API | Documented |

## Apps

- Web: `https://busvarna.com/`
- Text-only mobile version: `https://busvarna.com/m/`

## License

Proprietary data from the operator. The OneBusAway software is Apache 2.0, but that license doesn't cover the data.
