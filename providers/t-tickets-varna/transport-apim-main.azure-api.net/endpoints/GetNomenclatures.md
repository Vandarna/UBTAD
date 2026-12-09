# Nomenclatures

- Provider: `t-tickets-varna`
- Host: `transport-apim-main.azure-api.net`
- What it does: returns the lookup lists the ticketing system uses, such as ticket types, passenger groups, currencies, and travel lines.
- Status: Documented

| | |
|---|---|
| URL | `https://transport-apim-main.azure-api.net/nomenclature-service/api/nomenclatures/...` |
| Method | `GET` |
| Auth | None (client headers sent, not enforced) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

The optional client headers from [GetTicketTariffs](GetTicketTariffs.md#headers).

### Query parameters

Three forms, all with `lang` set to `bg` or `en`:

| Path | Returns |
|---|---|
| `/nomenclatures/all?lang=bg` | Every list, keyed by type |
| `/nomenclatures/{type}?lang=bg` | One list |
| `/nomenclatures/multiple?types={type},{type}&lang=bg` | Several lists, keyed by type |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`/nomenclatures/multiple?types=ticket-type,currency&lang=en`:

```json
{
  "data": {
    "ticket-type": [
      { "id": 1, "code": "NML", "name": "Normal" },
      { "id": 2, "code": "PEN", "name": "Penalty" }
    ],
    "currency": [
      { "id": 1, "code": "BGN", "name": "Bulgarian Lev" },
      { "id": 2, "code": "EUR", "name": "Euro" }
    ]
  },
  "success": true,
  "error": null,
  "message": null,
  "timestamp": "2026-12-09T21:33:25Z",
  "isFailure": false
}
```

`currency` had five entries; two are shown.

### Fields that matter

Every entry has `id`, `code`, and `name` in the requested language. The types `all` returned on 2026-12-09, with entry counts:

| Type | Entries | Type | Entries |
|---|---|---|---|
| `ticket-type` | 2 | `fulfillment-type` | 5 |
| `passenger-group` | 15 | `fulfillment-media-type` | 7 |
| `subscription-type` | 2 | `fulfillment-document-type` | 6 |
| `country` | 8 | `travel-line` | 37 |
| `currency` | 5 | `duration-pass-type` | 4 |
| `carrier` | 3 | `prepaid-account-type` | 1 |
| `service-brand` | 8 | `required-document-type` | 13 |
| `service-class` | 4 | `required-document-type-rule` | 5 |
| `transport-mode` | 6 | `transport-card-status` | 3 |
| `stop-place` | 6 | `travel-zone` | 1 |
| `fare-type` | 3 | `identification-type` | 4 |

- `ticket-type`: `NML` (normal) and `PEN` (penalty fare). Matches `typeTxt` in [GetTicketTariffs](GetTicketTariffs.md).
- `passenger-group`: concession groups such as `PUPIL`, `PENSIONER`, and `PWD` (people with disabilities).

## Notes

- The website caches each list for 2 hours. The lists rarely change.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
