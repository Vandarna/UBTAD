# www.sliventraffic.eu

- Provider: [Sliven Traffic (OneBusAway)](../)
- Status: Documented

## What this host does

The same three API layers as [busvarna.com](../../busvarna/busvarna.com/README.md): the website's `/api/` endpoints, SIRI, and the OneBusAway REST API. Every endpoint on BusVarna's pages exists here with agency `SLIVEN`. The pages below are the ones we called for Sliven.

Base URL: `https://www.sliventraffic.eu/`

## Auth

- `/api/`: None.
- SIRI and REST: `key` query parameter, published in [GetConfig](endpoints/GetConfig.md) and written here as `<oba-key>`.

## Rate limits and quirks

- Same as BusVarna: JSONP via `callback`, `.json` SIRI URLs redirect with a double slash, IDs carry the `SLIVEN_` prefix.
- `/api/search?q=1` was read as a stop code and returned stop `SLIVEN_1`.
- Line numbers include suffixes (`9-Миролио`, `6-Ст.село`) for variants.
- SIRI vehicle monitoring returned an empty `VehicleActivity` list, not an empty body, for a line with no tracked vehicles.

## Endpoints

| Page | Path | Status |
|---|---|---|
| [GetConfig](endpoints/GetConfig.md) | `/api/config` | Documented |
| [GetStopsWithinBounds](endpoints/GetStopsWithinBounds.md) | `/api/stops-within-bounds` | Documented |
| [GetSiriStopMonitoring](endpoints/GetSiriStopMonitoring.md) | `/onebusaway-api-webapp/siri/stop-monitoring.json` | Documented |
| [GetSiriVehicleMonitoring](endpoints/GetSiriVehicleMonitoring.md) | `/onebusaway-api-webapp/siri/vehicle-monitoring.json` | Documented |
| [GetRoutesForAgency](endpoints/GetRoutesForAgency.md) | `/onebusaway-api-webapp/api/where/routes-for-agency/SLIVEN.json` | Documented |
| [GetVehiclesForAgency](endpoints/GetVehiclesForAgency.md) | `/onebusaway-api-webapp/api/where/vehicles-for-agency/SLIVEN.json` | Documented |

Also tested and working, with the same layouts as BusVarna: `/api/search`, `/api/stop-for-id`, `/api/where/agencies-with-coverage.json`, and `/api/where/arrivals-and-departures-for-stop/{stopId}.json`.

## Changelog

- 2026-12-11: folder created.
