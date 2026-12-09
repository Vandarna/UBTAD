# router.project-osrm.org

- Provider: [OSRM public routing servers](../)
- Status: Documented

## What this host does

The OSRM project's public demo server. It answers the standard OSRM HTTP API. The demo is generally described as car-only. We tested only the `driving` profile.

Base URL: `https://router.project-osrm.org/`

## Auth

None.

## Rate limits and quirks

- We saw no rate-limit headers. It's a shared demo server, so keep traffic light.
- CORS: `Access-Control-Allow-Origin: *`, so browsers can call it directly.
- Coordinates in the path are `lon,lat`, longitude first, joined by `;`.
- For walking and cycling, use [routing.openstreetmap.de](../routing.openstreetmap.de/), which runs separate profiles.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetRouteDriving](endpoints/GetRouteDriving.md) | GET | `/route/v1/driving/{coordinates}` | None | Documented |

## Changelog

- 2026-12-09: folder created.
