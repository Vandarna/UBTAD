# routing.openstreetmap.de

- Provider: [OSRM public routing servers](../)
- Status: Documented

## What this host does

FOSSGIS's public OSRM servers. Each profile has its own path prefix: `routed-car`, `routed-bike`, and `routed-foot`. We documented bike and foot.

Base URL: `https://routing.openstreetmap.de/`

## Auth

None.

## Rate limits and quirks

- We saw no rate-limit headers. It's a free demo service, so keep traffic light.
- CORS: `Access-Control-Allow-Origin: *`, with `GET` allowed. Browsers can call it directly.
- The path repeats the profile: `/routed-foot/route/v1/foot/...` and `/routed-bike/route/v1/bicycle/...`.
- Coordinates in the path are `lon,lat`, joined by `;`.
- From this machine, `curl` couldn't complete a TLS handshake with this host or with `router.project-osrm.org`, while a browser could. That's likely a local proxy problem, not the server.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetRouteFoot](endpoints/GetRouteFoot.md) | GET | `/routed-foot/route/v1/foot/{coordinates}` | None | Documented |
| [GetRouteBike](endpoints/GetRouteBike.md) | GET | `/routed-bike/route/v1/bicycle/{coordinates}` | None | Documented |

## Changelog

- 2026-12-09: folder created.
