# Transport zone setting

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the rectangle that covers Varna's public transport area. The map and trip planner stay inside it.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/settings/public/transport-zone` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

The same optional headers as [GetTicketTariffs](GetTicketTariffs.md#headers): `X-Client-Id: web-portal`, `X-Session-Id: <random-uuid-v4>`, and `Accept-Language`.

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

```json
{
  "data": {
    "id": 1,
    "key": "TransportZone",
    "value": "{\"topLeft\":{\"lat\":43.32,\"lng\":27.7},\"bottomRight\":{\"lat\":43.1,\"lng\":28.1}}",
    "description": "Geographic coordinates defining the public transport zone boundaries (top-left and bottom-right corners)",
    "createdAt": "2026-03-18T15:47:13.928Z",
    "createdBy": null,
    "modifiedAt": "2026-12-03T10:11:26.273Z",
    "modifiedBy": "<admin-user-uuid>"
  },
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T16:12:06.1611193Z",
  "isFailure": false
}
```

### Fields that matter

- `value`: a JSON string inside the JSON, so you have to parse it a second time. It uses `lng`, not `lon`.
- Parsed, the zone runs from top left (lat 43.32, lng 27.7) to bottom right (lat 43.1, lng 28.1). To get every stop in the zone, pass those values to [GetStopsByBbox](otp-graphql/GetStopsByBbox.md) as `maxLat`, `minLon`, `minLat`, and `maxLon`.
- `modifiedBy`: an internal admin user ID. We replaced it with a placeholder.

## Notes

- This is one key in a general `settings/public/{key}` family. The other key we've seen is [`ticket-activation`](GetTicketActivation.md). We don't know whether there are more.
- The value rarely changes. Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
