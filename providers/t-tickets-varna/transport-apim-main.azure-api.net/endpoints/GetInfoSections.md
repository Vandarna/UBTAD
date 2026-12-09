# Info sections

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the site's About and FAQ pages as HTML fragments in the requested language.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/info-sections/public` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

The same optional headers as [GetTicketTariffs](GetTicketTariffs.md#headers).

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `lang` | string | The website always sends it | `en` or `bg`. The Bulgarian response is longer: about 11 KB against 7 KB. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

HTML content shortened:

```json
{
  "data": [
    {
      "id": "ed90dad2-fe68-467b-a0c3-b438acdaad7e",
      "title": "Welcome to Ttickets Varna",
      "content": "<p><span style=\"color: rgb(95, 99, 104);\">Getting around the beautiful city of Varna has never been easier. ...</span></p>",
      "priority": 0,
      "sortOrder": 0
    },
    {
      "id": "f9bb2722-8263-443a-b7a0-992c21eb1160",
      "title": "help-faq",
      "content": "<h3>How does the e-ticket work? ...</h3> ...",
      "priority": 0,
      "sortOrder": 0
    }
  ],
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T16:12:07.11236Z",
  "isFailure": false
}
```

### Fields that matter

- `id`: the section's UUID. Images inside sections load from `/administration-service/api/info-sections/images/...`, which we haven't documented yet.
- `title`: either a heading to display or a key the website uses to decide where the section goes, such as `help-faq`.
- `content`: raw HTML with inline styles. Sanitize it before you render it.

## Notes

- The website requests this every time someone opens the About or Help page. It appeared three times in one capture.
- The content rarely changes. Cache it for a few hours.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
