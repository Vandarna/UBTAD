# routing.livetransport.eu

- Provider: [LiveTransport](../)
- Status: Legacy. The website no longer calls this host.

## What this host does

Runs LiveTransport's older journey planner. The website's current code plans trips through [`api.livetransport.eu/{city}/plan`](../api.livetransport.eu/endpoints/GetPlan.md) instead, which returns the same itinerary layout. This host still answered on 2026-12-09.

Base URL: `https://routing.livetransport.eu/{city}/`

## Auth

None.

## Rate limits and quirks

- Rate limit: `RateLimit-Limit: 60`, which reads as 60 requests a minute. That's a third of the limit on `api.livetransport.eu`.
- CORS: `Access-Control-Allow-Origin` is only `https://livetransport.eu`. Call it from a server.
- The root path `/` returns 404 with a 9-byte plain text body. Some health checks treat that as "reachable".
- Served through Cloudflare. Two longer trip requests on 2026-12-09 returned Cloudflare's HTTP 520 error page, while a short trip worked.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetPlan](endpoints/GetPlan.md) | GET | `/{city}/plan` | None | Legacy |

## Changelog

- 2026-12-09: folder created. Only a walking result was captured.
