# www.bdzmap.com

- Provider: [BDZmap](../)
- Status: Documented

## What this host does

Serves the BDZmap site, a live trains endpoint, and a static station file.

Base URL: `https://www.bdzmap.com/`

## Auth

None.

## Rate limits and quirks

- Served through Cloudflare. We saw no rate-limit headers.
- CORS: no `Access-Control-Allow-Origin` header, so browsers on other sites are blocked. Call it from a server.
- Coordinates use `lng`, not `lon`.
- Station IDs are BDZ's six-digit IDs, the same ones Trinmo and TrueNorth (`bdzId`) use.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetTrains](endpoints/GetTrains.md) | GET | `/api/trains` | None | Documented |
| [GetStationsEnriched](endpoints/GetStationsEnriched.md) | GET | `/data/stations-enriched.json` | None | Documented |

## Changelog

- 2026-12-09: folder created. Each endpoint was requested once.
