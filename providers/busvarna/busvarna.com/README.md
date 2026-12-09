# busvarna.com

- Provider: [BusVarna](../)
- Status: Partial

## What this host does

Serves the busVarna website, two JSON endpoints its map calls under `/api/`, and a OneBusAway API under `/onebusaway-api-webapp/`.

Base URL: `https://busvarna.com/`

## Auth

- `/api/` endpoints: None. They worked without the `JSESSIONID` cookie the site sets.
- OneBusAway endpoints: an API key in the `key` query parameter. The website's JavaScript sends a fixed public value, written here as `<oba-key>`.

## Rate limits and quirks

- Served through Cloudflare. We saw no rate-limit or cache headers.
- CORS: a request with `Origin: https://example.com` got 403 with an empty body. Browsers on other sites are blocked, so call it from a server.
- Cloudflare sometimes blocks scripts. A plain request to the home page got 403 once and 200 later the same day.
- The site sets a `JSESSIONID` cookie (Java servlet session). The API didn't need it.
- The map uses JSONP: add `callback=<name>` and the response is wrapped as `<name>({...})`. Leave `callback` out to get plain JSON.
- jQuery adds a cache-busting `_=<timestamp>` parameter. The server ignores it.
- IDs carry the feed prefix: stops `TASRUD_1142`, routes `TASRUD_60`, trips `TASRUD_4210_169652_3_14`. Trinmo's Varna shape IDs use the same prefix.
- Stop codes are the same six-digit `88xxxx` format the other Varna providers use.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStopsWithinBounds](endpoints/GetStopsWithinBounds.md) | GET | `/api/stops-within-bounds` | None | Documented |
| [GetStopForId](endpoints/GetStopForId.md) | GET | `/api/stop-for-id` | None | Documented |
| [GetSiriVehicleMonitoring](endpoints/GetSiriVehicleMonitoring.md) | GET | `/onebusaway-api-webapp/siri/vehicle-monitoring` | API key | Partial |

## Changelog

- 2026-12-09: folder created from a browser capture and a direct re-check. `api.busvarna.com` from older configs doesn't resolve.
