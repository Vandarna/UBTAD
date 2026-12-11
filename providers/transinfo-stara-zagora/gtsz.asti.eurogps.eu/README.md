# gtsz.asti.eurogps.eu

- Provider: [TransInfo Stara Zagora (EuroGPS)](../)
- Status: Documented

## What this host does

EuroGPS's API for Stara Zagora, on port 8443. It has three services:

| Base | Service | Used by the website for |
|---|---|---|
| `https://gtsz.asti.eurogps.eu:8443/rest-auth/` | Sessions | The guest session |
| `https://gtsz.asti.eurogps.eu:8443/rest-its/` | Transit data | Stops, routes, lines, live arrivals, timetables |
| `https://gtsz.asti.eurogps.eu:8443/rest-avl/` | Vehicle location and settings | Interface translations |

## Auth

Cookie / session, but in a header. First `POST /rest-auth/guests?aid=3153` returns a session ID as a JSON string. Every other call sends it as:

```
eurogps.eu.sid: <session-id>
```

- Without the header: 400, `"Missing or empty session ID"`.
- With an invalid one: 401, `"Invalid session ID: ..."`.

## Rate limits and quirks

- The server is WildFly 9 (Java). No rate-limit headers.
- CORS: the server copies the request's `Origin` into `Access-Control-Allow-Origin`, with credentials allowed. The preflight allows the `eurogps.eu.sid` header and `GET, POST, DELETE, PUT`. Browsers on any site can call it.
- Port 8443 only. Some networks block non-standard ports. One preflight from our machine timed out after 21 seconds while other calls worked.
- IDs are integers. Times are seconds: seconds after midnight in timetables, seconds remaining in live arrivals.
- The stop list includes EuroGPS test entries at the start (note `"Тестовo табло на EuroGPS."`, a test display).

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [PostGuestSession](endpoints/PostGuestSession.md) | POST | `/rest-auth/guests?aid=3153` | None | Documented |
| [GetStops](endpoints/GetStops.md) | GET | `/rest-its/scheme/stops` | Session | Documented |
| [GetLines](endpoints/GetLines.md) | GET | `/rest-its/scheme/lines` | Session | Documented |
| [GetRoutes](endpoints/GetRoutes.md) | GET | `/rest-its/scheme/routes` | Session | Documented |
| [GetStopLines](endpoints/GetStopLines.md) | GET | `/rest-its/scheme/stop-lines`, `/stop-lines/{stopId}`, `/simple-stop-lines` | Session | Documented |
| [GetStopTimes](endpoints/GetStopTimes.md) | GET | `/rest-its/scheme/stop-times` | Session | Documented |
| [PostTranslations](endpoints/PostTranslations.md) | POST | `/rest-avl/global/strings` | Session | Documented |

## Changelog

- 2026-12-11: folder created. Every endpoint the website calls was tested once with a guest session.
