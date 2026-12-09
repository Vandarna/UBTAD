# api.livetransport.eu

- Provider: [LiveTransport](../)
- Status: Documented

## What this host does

Serves each city's stop and route snapshot and the live departure board for each stop. The city is the first part of the path, as a lowercase slug with hyphens (`varna`, `stara-zagora`).

Base URL: `https://api.livetransport.eu/{city}/`

## Auth

None. Requests worked with and without `Referer` and `Origin` headers. Some clients send `Referer: https://livetransport.eu/` and `Origin: https://livetransport.eu`.

## Rate limits and quirks

- Rate limit: `RateLimit-Limit: 180` and `RateLimit-Reset: 60`, which reads as 180 requests a minute per client. `RateLimit-Remaining` counts down.
- CORS: `Access-Control-Allow-Origin` is only `https://livetransport.eu`, so browsers on other sites are blocked. Call it from a server.
- Served through Cloudflare.
- Responses are mostly positional arrays, not objects. The field order is documented on each page. An older object format (`lines[]`, `stops[]`) exists, and some clients still parse it.
- Names come as `{ "bg": ..., "en": ... }` objects.
- Timestamps are Unix milliseconds.
- A city's snapshot can include stops outside the city, such as railway stations (city `bdz`). Filter by coordinates or city.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetCityData](endpoints/GetCityData.md) | GET | `/{city}/data` | None | Documented |
| [GetVirtualBoard](endpoints/GetVirtualBoard.md) | GET | `/{city}/virtual-board/{stopId}` | None | Documented |

## Known but not documented

- `wss://api.livetransport.eu`: a WebSocket, probably for live vehicle positions. We haven't connected to it.

## Changelog

- 2026-12-09: folder created. Verified for the `varna` city only.
