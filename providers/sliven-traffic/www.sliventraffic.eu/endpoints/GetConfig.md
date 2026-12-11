# GetConfig

- Provider: `sliven-traffic`
- Host: `www.sliventraffic.eu`
- What it does: returns the website's settings as JavaScript, including the OneBusAway key and agency ID.
- Status: Documented

| | |
|---|---|
| URL | `https://www.sliventraffic.eu/api/config` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required (another origin got 403) |
| Content-Type | `text/javascript;charset=utf-8` |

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
| 200 | OK |

### Example

Settings lines, key replaced:

```js
OBA.Config.staleTimeout=120;
OBA.Config.googleAnalyticsSiteId="";
OBA.Config.bingMapsKey="";
OBA.Config.obaApiKey="<oba-key>";
OBA.Config.mapBounds={ swLat: 42.521215, swLon: 26.148688, neLat: 42.702844, neLon: 26.428771000000005 };
OBA.Config.mapCenterLat=42.6858;
OBA.Config.mapCenterLon=26.3292;
OBA.Config.mapZoom=14;
OBA.Config.shortCode='';
OBA.Config.stopTerm='Код на спирка';
OBA.Config.txtPrefix='';
OBA.Config.signDefaultAgencyId='SLIVEN';
```

### Fields that matter

- Same fields as BusVarna's [GetConfig](../../../busvarna/busvarna.com/endpoints/GetConfig.md).

## Notes

- Agency ID `SLIVEN`; IDs look like `SLIVEN_100` (stop) and `SLIVEN_2004` (route).

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
