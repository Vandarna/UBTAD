# Payments

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: starts a card payment for a ticket order, reports its status, and manages saved cards.
- Status: Documented from code. Not called.

| | |
|---|---|
| Base URL | `https://transport-apim-main.azure-api.net/payment-service/api/payments/` |
| Auth | Bearer token |
| CORS | Blocked, proxy required |
| Content-Type | `application/json` |

## Request

### Headers

See [account/README.md](README.md#headers).

### Endpoints

| Method | Path | Body or parameters |
|---|---|---|
| `GET` | `start` | Query parameters, see below |
| `GET` | `{paymentId}/status` | None |
| `GET` | `saved-cards` | None |
| `DELETE` | `saved-cards/{cardId}` | None |
| `PUT` | `saved-cards/{cardId}/default` | `{}` |

### Query parameters for `start`

| Name | Type | Required | Notes |
|---|---|---|---|
| `amount` | number | Yes | The order price |
| `correlationId` | string | Yes | The ticket order ID from [Tickets](Tickets.md) |
| `platform` | number | Yes | The website's value for "web" |
| `cardholderName` | string | No | |
| `email` | string | No | |
| `saveCard` | `true` | No | Sent only when saving a new card |
| `savedCardId` | number | No | Pay with a saved card |

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | Expected on success |

### Example

Not observed. From the code, `start` must return `paymentGatewayUrl` and `formFields`. The website posts those form fields to the gateway URL, which takes the user to the bank's card page. On failure, the website maps numeric reasons to messages such as timeout, insufficient funds, invalid card, and expired card.

## Notes

- Don't call these. They start real card payments.
- The website keeps the order ID and chosen card in `sessionStorage` (`payment_context`) for 30 minutes while the user is at the gateway.

## Observed

- First documented: 2026-12-09 (from the website's JavaScript)
- Last verified: not called
