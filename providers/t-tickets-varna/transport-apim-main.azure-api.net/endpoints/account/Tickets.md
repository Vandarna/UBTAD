# Tickets

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: creates ticket orders, lists the user's tickets, and activates them.
- Status: Documented from code. Only `GET account/tickets/my` and `GET document-types` were called (signed out, 401).

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/ticketing-service/api/` |
| Auth | Bearer token |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

See [account/README.md](README.md#headers).

### Endpoints

| Method | Path | Body or parameters |
|---|---|---|
| `POST` | `ticket-orders` | The order (see below) |
| `GET` | `ticket-orders/{orderId}` | None |
| `POST` | `account/tickets/issue` | The ticket to issue to the account |
| `GET` | `tickets/{ticketId}` | None |
| `GET` | `account/tickets/my` | Query: `onlyActive` (`true`/`false`), `view`, `page`, `pageSize` |
| `POST` | `account/tickets/{ticketId}/activate` | None |
| `POST` | `account/tickets/refresh-statuses` | `{ "ticketIds": ["<ticket-id>"] }` |
| `GET` | `document-types` | None |

### Order body

The website builds a ticket order from a tariff in [GetTicketTariffs](../GetTicketTariffs.md):

```json
{
  "ticketTypeId": 1,
  "ticketZoneId": 1,
  "price": 0.51,
  "validityInMinutes": 60,
  "validityInDays": 0,
  "externalTicketTariffId": 94,
  "externalTicketTariffCode": 95,
  "externalTicketTariffName": "Билет Ttickets 60 мин."
}
```

| Field | Comes from the tariff's |
|---|---|
| `ticketTypeId` | `type` |
| `ticketZoneId` | `zoneCount` |
| `price`, `validityInMinutes`, `validityInDays` | same names |
| `externalTicketTariffId`, `externalTicketTariffCode`, `externalTicketTariffName` | `id`, `code`, `name` |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success |
| 401 | Missing or expired token (seen signed out) |

### Example

Not observed. From the code:

- `POST ticket-orders` returns the order with its `id`. The website passes that ID to [Payments](Payments.md) as `correlationId`.
- An order waiting for payment has `status` `AwaitingPayment`. The website reuses such an order instead of creating a new one.
- `GET account/tickets/my` returns a page object with `items`. The website asks for up to 100 active tickets at once.

## Notes

- Purchase flow: create an order, start a payment for it, send the user to the payment gateway, then poll the payment and the order until the ticket is issued.
- Activation applies when [GetTicketActivation](../GetTicketActivation.md) says `manual`.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: 2026-12-09 (signed-out 401 only)
