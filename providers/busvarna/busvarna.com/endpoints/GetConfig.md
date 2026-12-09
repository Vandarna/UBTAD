# GetConfig

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns a JavaScript snippet that sets the website's runtime settings: the OneBusAway API key, the SIRI URLs, map bounds, and the agency ID.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/api/config` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `text/javascript;charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `v` | number | No | Cache buster. The website sends the current time in milliseconds. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

JavaScript, not JSON. The settings part, with the key replaced:

```js
OBA.Config.staleTimeout=120;
OBA.Config.obaApiKey="<oba-key>";
OBA.Config.mapBounds={ swLat: 43.126787842, swLon: 27.776317599, neLat: 43.307697437, neLon: 28.05188736 };
OBA.Config.mapCenterLat=43.205612;
OBA.Config.mapCenterLon=27.912392;
OBA.Config.mapZoom=14;
OBA.Config.stopTerm='Код на спирка';
OBA.Config.signDefaultAgencyId='TASRUD';
OBA.Config.siriSMUrl = "/onebusaway-api-webapp/siri" + "/stop-monitoring.json?key=" + OBA.Config.obaApiKey;
OBA.Config.siriVMUrl = "/onebusaway-api-webapp/siri" + "/vehicle-monitoring.json?key=" + OBA.Config.obaApiKey;
OBA.Config.apiBaseUrl = "/onebusaway-api-webapp";
OBA.Config.timeApiUrl = "/onebusaway-api-webapp" + "/api/where/current-time.json?key=" + OBA.Config.obaApiKey;
```

### Fields that matter

- `obaApiKey`: the key the SIRI and REST endpoints need. It's public, but it's the operator's, so treat it as theirs.
- `siriSMUrl`, `siriVMUrl`, `timeApiUrl`: the full SIRI and REST paths. See [siri/README.md](siri/README.md) and [oba-rest/README.md](oba-rest/README.md).
- `signDefaultAgencyId`: `TASRUD`, the prefix on every ID.
- `mapBounds`: the service area.
- `staleTimeout`: seconds after which the website treats live data as stale.

## Notes

- The website's `/js/oba/Config.js` (cached for 4 hours) lists the `/api/` paths: `api/autocomplete`, `api/search`, `api/config`, `api/stops-within-bounds`, `api/stops-on-route-for-direction`, `api/stop-for-id`. It also says the website refreshes every 15 seconds.
- Read the key from this endpoint rather than hardcoding it, in case it changes.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
