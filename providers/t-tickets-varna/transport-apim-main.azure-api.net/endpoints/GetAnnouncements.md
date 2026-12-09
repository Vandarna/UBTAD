# Announcements

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the news and service notices the website shows in its banner.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/announcement/web` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Accept-Language` | `bg-BG` or `en-US` | No | Picks the language. The website always sends it. |

Plus the optional client headers from [GetTicketTariffs](GetTicketTariffs.md#headers).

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

With `Accept-Language: bg-BG`, one announcement:

```json
{
  "data": [
    {
      "id": "2c5d1d7c-d777-435a-8fd3-e908324774d6",
      "title": "Ново мобилно приложение в AppStore & Google Play",
      "message": "Новото мобилно приложение Ttickets Varna за проследяване пристигането на автобуси и тролейбуси, планиране на пътуване и покупка на електронен билет е налично в AppStore & Google Play!",
      "type": "NEWS",
      "priority": "NORMAL",
      "link": null,
      "validFrom": "2026-06-24T21:00:00Z",
      "validTo": "2026-12-31T21:59:00Z",
      "targetAudience": "ALL"
    }
  ],
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T21:32:20.8936633Z",
  "isFailure": false
}
```

### Fields that matter

- `type`: `INFO`, `WARNING`, `DELAY`, or `NEWS` (values from the website's code; `NEWS` observed).
- `priority`: `HIGH` or `NORMAL`. The website pins `HIGH` items and lets users dismiss them.
- `validFrom`, `validTo`: UTC. The server already filters to current items.
- `link`: optional URL for more detail.

## Notes

- Cache for a few minutes.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
