# transinfo.starazagora.bg

- Provider: [TransInfo Stara Zagora (EuroGPS)](../)
- Status: Documented

## What this host does

Serves the website: a small HTML page titled "Trans Info" and one JavaScript bundle. It has no data endpoints. Data comes from [`gtsz.asti.eurogps.eu`](../gtsz.asti.eurogps.eu/).

Base URL: `https://transinfo.starazagora.bg/`

## Auth

None.

## Rate limits and quirks

- Apache 2.4.7 on Ubuntu. No rate-limit headers.
- The page loads Google Maps with the site's own browser key. The key isn't reproduced here.
- The bundle file name includes a number (`bundle-4323368.js`) that will change when the site is rebuilt. Read it from the HTML.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetBundle](endpoints/GetBundle.md) | GET | `/bundle-{n}.js` | None | Documented |

## Changelog

- 2026-12-11: folder created from the bundle URL you sent and one fetch of the home page.
