# routing.livetransport.eu

- Provider: [LiveTransport](../)
- Status: Partial

## What this host does

Runs LiveTransport's journey planner for each city.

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
| [GetPlan](endpoints/GetPlan.md) | GET | `/{city}/plan` | None | Partial |

## Changelog

- 2026-12-09: folder created. Only a walking result was captured.
