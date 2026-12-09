# transport.plovdiv.bg

- Provider: [Plovdiv city transport virtual board (EuroGPS)](../)
- Status: Partial

## What this host does

Runs a ZK framework web app. The server renders the page with the stop list inside it, then the browser and server exchange widget updates over `POST /zkau`.

Base URL: `http://transport.plovdiv.bg/`

## Auth

Cookie / session. Every visit gets a `JSESSIONID` cookie, and the server also puts the session in the URL (`/desktop;jsessionid=...`). ZK requests need that session plus the page's desktop ID.

## Rate limits and quirks

- HTTP only. From our machine, HTTPS failed with a certificate name mismatch.
- `/` redirects (302) to `desktop;jsessionid=<session>`.
- The ZK scripts are under `/zkau/web/_zv2012050214/` and `/zkau/web/e300c908/`. The app's own scripts (`/js/map.js`, `/js/resize-lists.js`, `/js/json2.js`) were last modified on 2014-10-03.
- The map uses Google Maps.
- This isn't a REST API. Responses to `/zkau` are ZK commands that add, remove, or change widgets. Widget IDs (`sZ9P...`) and the desktop ID (`z_...`) change every visit, so a client has to read them from the page first.
- The page and the ZK responses are UTF-8.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetDesktopPage](endpoints/GetDesktopPage.md) | GET | `/desktop` | Session cookie | Documented |
| [ZkAuVirtualBoard](endpoints/ZkAuVirtualBoard.md) | POST | `/zkau` | Session cookie | Partial |

## Changelog

- 2026-12-09: folder created. Fetched the page and its scripts, and sent three ZK requests that pick a stop. The arrivals list didn't fill in; see [ZkAuVirtualBoard](endpoints/ZkAuVirtualBoard.md).
