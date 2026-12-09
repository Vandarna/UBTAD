# Static assets

- Provider: `t-tickets-varna`
- Host: `tticketsvarna.bg`
- What it does: serves the website's JavaScript and CSS bundles and its images.
- Status: Documented

| | |
|---|---|
| URL | `https://tticketsvarna.bg/assets/{name}-{hash}.{js,css,png}`, `/brand-logo.png`, `/favicon.png` |
| Method | `GET` |
| Auth | None |
| CORS | Same site only. We saw no `Access-Control-Allow-Origin` header, so fetch from a server if you need these. |
| Content-Type | `text/javascript`, `text/css`, `image/png` |

## Request

### Headers

None are required.

| Header | Value | Required | Notes |
|---|---|---|---|
| `If-None-Match` | `"<etag>"` | No | Returns 304 when the file hasn't changed |
| `If-Modified-Since` | HTTP date | No | Same |

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The file |
| 304 | Not modified |

### Files on 2026-12-09

| Path | Contents |
|---|---|
| `/assets/index-B4WdKjM8.js` | Main app bundle, about 1.3 MB (365 KB compressed). Every API call, the routes, and the GraphQL queries are here. |
| `/assets/vendor-gH-7aFTg.js` | Third-party libraries, about 12 KB. No API calls. |
| `/assets/mui-DDKILv67.js` | Material UI, about 355 KB. No API calls. |
| `/assets/redux-BPtbZR1O.js` | Redux store, about 34 KB. No API calls. |
| `/assets/index-BR0nIImR.css` | Styles |
| `/assets/buying-tickets-banner-CL0pw9RH.png` | Banner image |
| `/brand-logo.png`, `/favicon.png` | Logo and icon |

### Fields that matter

The main bundle shows how the API works:

- API base: `https://transport-apim-main.azure-api.net/`
- GraphQL endpoint: `https://transport-apim-main.azure-api.net/otp/gtfs/v1`
- Every REST call sends `X-Client-Id: web-portal`, `X-Session-Id` (an ID the browser generates), `Accept-Language`, and `Authorization: Bearer <token>` once the user logs in.
- The app uses seven GraphQL operations: `GetRoutes`, `GetRouteWithPatterns`, `GetStop`, `GetStopTimes`, `GetStopsByBbox`, `NearestStops`, and `PlanTrip`.

## Notes

- Caching is the same as the HTML page: `public, must-revalidate, max-age=30`, with one ETag for the deploy.
- The bundle also contains the operator's Google Maps browser key. It's restricted to their site. Don't copy or reuse it.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
