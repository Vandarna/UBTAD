# GetPlannerSettings

- Provider: `blagoevgrad-traffic`
- Host: `blgtraffic.bg`
- What it does: returns the planner's configuration, including the Telelink API base URL and Blagoevgrad's tenant ID.
- Status: Documented

| | |
|---|---|
| URL | `https://blgtraffic.bg/wp-content/plugins/planner/data/settings.json` |
| Method | `GET` |
| Auth | None |
| CORS | Same site |
| Content-Type | `application/json` |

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

Shortened to the fields that differ from Burgas:

```json
{
  "app": {
    "apiUrl": "https://www.telelink.city/api/v1",
    "tenantId": "d2835d46-0fbd-4d65-aa94-a17a6304b460",
    "services": ["BUS", "LEG_SWITCH"]
  },
  "map": {
    "apiKey": "<geocoding-key>",
    "defaultCenter": [42.021092, 23.095867]
  }
}
```

### Fields that matter

- Same layout as BurgasBus's [GetPlannerSettings](../../../burgasbus/transport.burgasbus.info/endpoints/GetPlannerSettings.md).
- `app.tenantId`: goes in every Telelink path for Blagoevgrad.

## Notes

- The website is the same WordPress theme (`TelelinkTransport`) and planner plugin as BurgasBus.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
