# GTFS Realtime service alerts

- Provider: `sofia-traffic-gtfs`
- Host: `gtfs.sofiatraffic.bg`
- What it does: returns current service notices for Sofia public transport, such as moved stops, detours, and disruptions.
- Status: Documented

| | |
|---|---|
| URL | `https://gtfs.sofiatraffic.bg/api/v1/alerts` |
| Method | `GET` (`HEAD` returns 405) |
| Auth | None |
| CORS | Browser OK (`Access-Control-Allow-Origin: *`) |
| Content-Type | `application/octet-stream` (GTFS Realtime protobuf) |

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
| 200 | The feed |
| 405 | Request used `HEAD` |

### Example

About 183 KB with 21 alerts. Decoded, the first alert with its English description shortened:

```
entity {
  id: "e4648102-1e9f-4be5-94c4-97563152385f"
  alert {
    active_period { start: 1796688000 end: 1804578000 }
    informed_entity { route_id: "A1" }
    cause: MAINTENANCE
    effect: STOP_MOVED
    url {
      translation { text: "https://sofiatraffic.bg/bg" language: "bg" }
      translation { text: "https://sofiatraffic.bg/en" language: "en" }
    }
    header_text {
      translation { text: "" language: "bg" }
      translation { text: "" language: "en" }
    }
    description_text {
      translation { text: "<p><span>Oт 04:30 ч. на 08.12.2026 г. ...</span></p>" language: "bg" }
      translation { text: "<p><span>From <strong>04:30 on December 8, 2026 until and including June 7, 2027</strong>, stop No. 0440 ... will be temporarily relocated 110 metres forward ...</span></p>" language: "en" }
    }
  }
}
```

### Fields that matter

- `active_period`: Unix seconds. Alerts can run for months.
- `informed_entity`: the routes or stops the alert applies to.
- `description_text`: HTML, in Bulgarian and English. Sanitize it before you show it.
- `header_text`: was empty in the alert we decoded, so don't rely on it for a title.

## Notes

- Alerts change slowly. Refresh every minute or two.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
