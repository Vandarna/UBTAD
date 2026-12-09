# Ticket activation setting

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: says whether riders activate purchased tickets themselves or tickets activate automatically.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/settings/public/ticket-activation` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

The same optional headers as [GetTicketTariffs](GetTicketTariffs.md#headers).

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
    "id": 2,
    "key": "TicketActivation",
    "value": "manual",
    "description": "Ticket activation mode: manual or automatic",
    "createdAt": "2026-03-18T15:47:13.928Z",
    "createdBy": null,
    "modifiedAt": "2026-05-05T10:11:49.295Z",
    "modifiedBy": "<admin-user-uuid>"
  },
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T16:12:06.6065425Z",
  "isFailure": false
}
```

### Fields that matter

- `value`: `manual` on 2026-12-09. The description says the other option is `automatic`.

## Notes

- Part of the same `settings/public/{key}` family as [GetTransportZone](GetTransportZone.md).
- Cache it for a day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
