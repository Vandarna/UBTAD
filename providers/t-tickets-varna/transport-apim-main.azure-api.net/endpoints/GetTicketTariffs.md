# Ticket tariffs

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: lists the tickets the Varna portal currently sells, with price and validity.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/pricing-service/api/ticket/tariffs` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required. Only `https://tticketsvarna.bg` is allowed. |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

The website sends these. None are required.

| Header | Value | Required | Notes |
|---|---|---|---|
| `X-Client-Id` | `web-portal` | No | Identifies the website as the client |
| `X-Session-Id` | `<random-uuid-v4>` | No | The browser generates one per session |
| `Accept-Language` | `en-US` or `bg-BG` | No | |
| `Accept` | `application/json, text/plain, */*` | No | |
| `Origin` | `https://tticketsvarna.bg` | No | Matters only for browser CORS |

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `channel` | string | The website always sends it | We've only seen `online`. Other values are unknown. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

We haven't seen any error responses.

### Example

First item in full, second item shortened, third item removed:

```json
{
  "data": [
    {
      "id": 96,
      "code": 97,
      "name": "Билет Ttickets 24 ч.",
      "picture": "",
      "type": 1,
      "typeTxt": "NML",
      "productCategory": 1,
      "ticketType": 1,
      "price": 2.05,
      "currency": "EUR",
      "validityInMinutes": 1440,
      "validityInDays": 0,
      "isCalendarDayTicket": false,
      "sellingDays": 0,
      "passengerCount": 1,
      "zoneCount": 1,
      "design": null,
      "reason": null,
      "startActivationDate": "2026-05-06T00:00:00",
      "endActivationDate": null,
      "description": "Билет Ttickets 24 ч.",
      "productCode": "TTICKETS-DAY-24H"
    },
    {
      "id": 94,
      "code": 95,
      "name": "Билет Ttickets 60 мин.",
      "price": 0.51,
      "currency": "EUR",
      "validityInMinutes": 60,
      "productCode": "TTICKETS-60MIN"
    }
  ],
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T16:12:05.6581144Z",
  "isFailure": false
}
```

Products on sale on 2026-12-09:

| `productCode` | Name | Price (EUR) | Valid for |
|---|---|---|---|
| `TTICKETS-60MIN` | Билет Ttickets 60 мин. | 0.51 | 60 minutes |
| `TTICKETS-90MIN` | Билет Ttickets 90 мин. | 0.77 | 90 minutes |
| `TTICKETS-DAY-24H` | Билет Ttickets 24 ч. | 2.05 | 24 hours |

### Fields that matter

- `productCode`: a readable product key that should stay stable. Use it instead of the numbers.
- `id` and `code`: two different internal numbers. In all three items `code` is `id + 1`, but don't rely on that.
- `validityInMinutes`, `validityInDays`, `isCalendarDayTicket`: how long a ticket lasts once it's activated.
- `typeTxt`: `NML` (normal fare) on every item we saw. Reduced fares may use other values.
- `startActivationDate`, `endActivationDate`: the dates the product is on sale.
- `price` and `currency`: prices are in euros.

## Notes

- The website called this endpoint twice while loading `/tickets/purchase` once.
- Prices rarely change, so caching for a few hours is fine.
- [GetTicketActivation](GetTicketActivation.md) says whether a bought ticket activates automatically or the rider has to activate it.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
