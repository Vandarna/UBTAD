# GetDisruptions

- Provider: `bdz-map-live-truenorth`
- Host: `bdz-map-live.truenorth.bg`
- What it does: returns BDZ's current live updates (delays, stops, cancellations) and general notices, taken from bdz.bg.
- Status: Documented

| | |
|---|---|
| URL | `https://bdz-map-live.truenorth.bg/api/disruptions` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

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
| 200 | OK |

### Example

One of 72 updates:

```json
{
  "fetchedAt": "2026-12-09T18:25:37.000Z",
  "sourceUrl": "https://www.bdz.bg/bg/c/live-updates",
  "stale": false,
  "notices": [],
  "updates": [
    {
      "id": "8612-1796839920000-0",
      "publishedAt": "2026-12-09T18:12:00.000Z",
      "publishedLabel": "Днес, 20:12",
      "trainNumber": "8612",
      "title": "Престой на БВ 8612 (Бургас 15:30 - София 22:38)",
      "message": "Бърз влак №8612 (Бургас 15:30 - София 22:38) престоява в гара Пловдив поради повреда на локомотива.",
      "url": "https://www.bdz.bg/bg/live-updates/09-12-2026/8612",
      "kind": "service"
    }
  ]
}
```

### Fields that matter

- `updates[].trainNumber`: matches `trainNumber` in [GetVehicles](GetVehicles.md).
- `updates[].kind`: our sample had 64 `delay`, 6 `cancellation`, and 2 `service` updates. There may be other values.
- `updates[].url`: the original notice on bdz.bg.
- `notices`: general notices not tied to a train. Empty in our sample.

## Notes

- Text is Bulgarian, copied from bdz.bg.
- `Cache-Control: no-store`, plus the host-wide `max-age=300`. Refreshing every few minutes is enough.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
