# Website HTML page

- Provider: `t-tickets-varna`
- Host: `tticketsvarna.bg`
- What it does: returns the HTML page that starts the Ttickets Varna web app, whatever path you request.
- Status: Documented

| | |
|---|---|
| URL | `https://tticketsvarna.bg/{any-path}`, for example `/` or `/tickets/purchase` |
| Method | `GET` |
| Auth | None |
| CORS | Not relevant (page navigation) |
| Content-Type | `text/html` |

## Request

### Headers

None are required. A browser sends these, among others:

| Header | Value | Required | Notes |
|---|---|---|---|
| `User-Agent` | any browser user agent | No | |
| `If-None-Match` | `"<etag>"` | No | Returns 304 when the page hasn't changed |
| `Cookie` | `g_state=<google-sign-in-state>` | No | Set by the Google sign-in script. The server ignores it. |

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The HTML page. Paths that don't exist also return 200. |
| 304 | Not modified, when `If-None-Match` matches |

### Response headers

```
Content-Type: text/html
Cache-Control: public, must-revalidate, max-age=30
ETag: "<deploy-etag>"
Last-Modified: <deploy date>
Strict-Transport-Security: max-age=10886400; includeSubDomains; preload
Referrer-Policy: same-origin
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
X-DNS-Prefetch-Control: off
```

### Example

About 1 KB, or about 600 bytes gzipped. Font links removed:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/favicon.png" />
    <title>TTickets Varna</title>
    <script type="module" crossorigin src="/assets/index-B4WdKjM8.js"></script>
    <link rel="modulepreload" crossorigin href="/assets/vendor-gH-7aFTg.js">
    <link rel="modulepreload" crossorigin href="/assets/mui-DDKILv67.js">
    <link rel="modulepreload" crossorigin href="/assets/redux-BPtbZR1O.js">
    <link rel="stylesheet" crossorigin href="/assets/index-BR0nIImR.css">
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

### Fields that matter

- The `/assets/index-*.js` filename. That file is the main bundle and contains the API base URL, every request path, and the GraphQL queries.

## Notes

- The hashed filenames above were current on 2026-12-09 and change with each deploy.
- The HTML contains no data. To get data, call the API on [`transport-apim-main.azure-api.net`](../../transport-apim-main.azure-api.net/) instead of scraping the page.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
