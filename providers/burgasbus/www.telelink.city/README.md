# www.telelink.city

- Provider: [BurgasBus (Telelink)](../)
- Status: Documented

## What this host does

The Telelink City API: stops, routes, stop departure boards, live vehicles, and the trip planner. Every path starts with the city's tenant ID. For Burgas that's `949021bc-c2c0-43ad-a146-20e19bbc3649`, from [GetPlannerSettings](../transport.burgasbus.info/endpoints/GetPlannerSettings.md).

Base URL: `https://www.telelink.city/api/v1/{tenantId}/`

## Auth

- Stops, routes, departure boards, vehicles, and the planner: None. No headers, cookies, or tokens were needed on 2026-12-09.
- Ticket purchase, payments, and accounts: Bearer token from the OpenID Connect server at `https://www.telelink.city/auth/v1`. Not documented.

## Rate limits and quirks

- We saw no rate-limit or cache headers.
- CORS: the server copies the request's `Origin` into `Access-Control-Allow-Origin`, with `Access-Control-Allow-Credentials: true`. It did that for `https://example.com` too, so browsers on any site can call it.
- The server is `Microsoft-HTTPAPI/2.0` on Azure Service Fabric (`X-ServiceFabricRequestId` header) with Application Insights (`Request-Context`).
- IDs for stops, routes, and vehicles are plain integers or short strings, local to the tenant.
- Names are bilingual in one string: `"Изгрев, бл. 3 / Izgrev, bl. 3"`.
- Route geometry uses Google encoded polylines with precision 5.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetStops](endpoints/GetStops.md) | GET | `/api/v1/{tenantId}/transport/planner/stops` | None | Documented |
| [GetRoutes](endpoints/GetRoutes.md) | GET | `/api/v1/{tenantId}/transport/planner/routes` | None | Documented |
| [GetVehicles](endpoints/GetVehicles.md) | GET | `/api/v1/{tenantId}/transport/planner/vehicles` | None | Documented |
| [GetStopTimes](endpoints/GetStopTimes.md) | GET | `/api/v1/{tenantId}/transport/planner/stops/{stopId}/times` | None | Documented |
| [GetRouteVehicles](endpoints/GetRouteVehicles.md) | GET | `/api/v1/{tenantId}/transport/planner/vehicles/route/{routeId}` | None | Documented |
| [GetPlan](endpoints/GetPlan.md) | POST | `/api/v1/{tenantId}/transport/planner/plan` | None | Documented |

## Known but not documented

- `/auth/v1`: sign-in for tickets and accounts.

## Changelog

- 2026-12-09: folder created from a browser capture of the BurgasBus website and a direct re-check.
