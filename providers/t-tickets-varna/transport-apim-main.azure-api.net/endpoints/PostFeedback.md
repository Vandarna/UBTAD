# Feedback

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: sends a feedback message from the website's feedback form.
- Status: Documented from code. Not called, because every call creates a real message for the operator.

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/administration-service/api/feedback` |
| Method | `POST` |
| Auth | None in the code. The website's request client adds a Bearer token when the user is signed in. |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Content-Type` | `application/json` | Yes | |
| `Authorization` | `Bearer <access-token>` | Unknown | Sent when signed in |

Plus the client headers from [GetTicketTariffs](GetTicketTariffs.md#headers).

### Query parameters

None.

### Body

```json
{
  "category": "APP",
  "message": "<text, 1 to 2000 characters>",
  "rating": 4
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `category` | string | Yes | `ROUTES`, `TICKETS`, `APP`, or `OTHER` |
| `message` | string | Yes | Trimmed. The form rejects empty text and anything over 2000 characters. |
| `rating` | integer | No | Left out when the user picks no rating. |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success. Not observed. |

### Example

Not observed. The website checks for `success: true`, so the response uses the standard wrapper:

```json
{ "data": null, "success": true, "error": null, "message": null, "timestamp": "...", "isFailure": false }
```

### Fields that matter

- `success`: the only field the website reads.

## Notes

- Don't send test messages. They reach the operator's staff.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: not called
