# asti.dobrich.bg

- Provider: [TransInfo Dobrich (EuroGPS)](../)
- Status: Documented

## What this host does

Dobrich's EuroGPS API on port 8443, with the same three services as Stara Zagora's `gtsz.asti.eurogps.eu`: `rest-auth`, `rest-its`, and `rest-avl`.

Base URL: `https://asti.dobrich.bg:8443/`

## Auth

Start a guest session with `POST /rest-auth/guests?aid=7768`, then send `eurogps.eu.sid: <session-id>` on every call. Without it the API answers 400 (`"Missing or empty session ID"`).

## Rate limits and quirks

- Same behavior as [Stara Zagora's API](../../transinfo-stara-zagora/gtsz.asti.eurogps.eu/README.md): CORS reflects the request's `Origin`, times in seconds, port 8443 only.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [PostGuestSession](endpoints/PostGuestSession.md) | POST | `/rest-auth/guests` | None | Documented |
| [GetStops](endpoints/GetStops.md) | GET | `/rest-its/scheme/stops` | Session | Documented |
| [GetLines](endpoints/GetLines.md) | GET | `/rest-its/scheme/lines` | Session | Documented |
| [GetRoutes](endpoints/GetRoutes.md) | GET | `/rest-its/scheme/routes` | Session | Documented |
| [GetStopLines](endpoints/GetStopLines.md) | GET | `/rest-its/scheme/stop-lines` | Session | Documented |
| [GetStopTimes](endpoints/GetStopTimes.md) | GET | `/rest-its/scheme/stop-times` | Session | Documented |
| [PostTranslations](endpoints/PostTranslations.md) | POST | `/rest-avl/global/strings` | Session | Documented |

## Changelog

- 2026-12-11: folder created. Every endpoint the website uses was called once with a guest session.
