# tticketsvarna.bg

- Provider: [T-Tickets Varna](../)
- Status: Documented

## What this host does

Serves the Ttickets Varna website. It returns the same small HTML page for every path and loads the app from content-hashed JavaScript files. It has no data endpoints. All data comes from [`transport-apim-main.azure-api.net`](../transport-apim-main.azure-api.net/).

Base URL: `https://tticketsvarna.bg/`

<details><summary>Server IP</summary>

`52.252.23.178` (Azure)

</details>

## Auth

None. The Google sign-in script sets a `g_state` cookie in the browser, but no page or file needs it.

## Rate limits and quirks

- We saw no rate-limit headers.
- Every path returns 200 with the same HTML, including paths that don't exist, because the app handles routing in the browser. A 200 doesn't mean a page exists.
- The HTML and the assets share one cache policy, `public, must-revalidate, max-age=30`, and one ETag for the whole deploy. Requests with `If-None-Match` get 304 when nothing changed.
- Asset filenames contain a content hash, such as `index-B4WdKjM8.js`, and change on every deploy. Read the current names from the HTML.
- Security headers: HSTS with preload, `Referrer-Policy: same-origin`, `X-Content-Type-Options: nosniff`.

## Endpoints

| Page | Method | Path | Auth | Status |
|---|---|---|---|---|
| [GetSpaShell](endpoints/GetSpaShell.md) | GET | `/`, `/tickets/purchase`, any path | None | Documented |
| [GetStaticAssets](endpoints/GetStaticAssets.md) | GET | `/assets/*`, `/brand-logo.png`, `/favicon.png` | None | Documented |

## Changelog

- 2026-12-09: documented from a browser capture of `/tickets/purchase` and a direct re-check the same day.
