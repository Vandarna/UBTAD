# GetBundle

- Provider: `transinfo-stara-zagora`
- Host: `transinfo.starazagora.bg`
- What it does: serves the website's whole app as one JavaScript file, including its API configuration.
- Status: Documented

| | |
|---|---|
| URL | `https://transinfo.starazagora.bg/bundle-4323368.js` (the number changes per build) |
| Method | `GET` |
| Auth | None |
| CORS | Not needed for a `<script>` tag |
| Content-Type | `application/javascript` |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The file, about 224 KB compressed |

### Example

The configuration object inside the bundle:

```js
{
  localStorageDomain: "eu.eurogps.transinfo",
  restBaseUrl: "{REST-URL}",
  version: "0.7.6.951",
  rest: {
    url: {
      auth: "https://gtsz.asti.eurogps.eu:8443/rest-auth/",
      avl: "https://gtsz.asti.eurogps.eu:8443/rest-avl/",
      its: "https://gtsz.asti.eurogps.eu:8443/rest-its/"
    }
  },
  datetime: { locale: "bg", timetableTimeFormat: "H:mm", stopLineRemainingTimeShownCnt: 3 }
}
```

`datetime` is shortened.

### Fields that matter

- `rest.url`: the three API bases on [`gtsz.asti.eurogps.eu`](../../gtsz.asti.eurogps.eu/).
- The guest sign-in path, `guests?aid=3153`, is a constant elsewhere in the bundle.
- `stopLineRemainingTimeShownCnt: 3`: the website shows up to three upcoming arrivals per line at a stop.

## Notes

- The bundle includes EuroGPS's shared client library, with many operator-only endpoints (driver messages, duties, LCD messages, user management). The public website calls only the ones on the API host's page.
- `restBaseUrl` is an unfilled placeholder. The code that uses it isn't active on this site.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
