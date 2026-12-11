# GetLineSchedule

- Provider: `transport-ruse`
- Host: `transport.obshtinaruse.bg`
- What it does: returns the HTML timetable page for one line, with weekday and weekend departures for each direction.
- Status: Documented

| | |
|---|---|
| URL | `https://transport.obshtinaruse.bg/Schedule/DisplaySchedulesForRouteLine?lineName={line}` |
| Method | `GET` |
| Auth | None |
| CORS | Not tested |
| Content-Type | `text/html; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `lineName` | string | Yes | The line number, for example `2`. `/Schedule/DisplayAllRoutes` links to every line. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | The page |

### Example

`?lineName=2`, about 28 KB, with two tables. The text of the first direction, shortened:

```
2 : КАТ - Бор от 15.09.2025 г. до 31.12.2026 г.
Pазписание делнично ( валидно от 1 януари до 31 декември )
05:45 06:20 06:55 07:10 07:30 08:05 ... 22:45 23:00
Събота и неделя ( валидно от 1 януари до 31 декември )
05:45 06:20 06:55 07:30 08:05 ... 22:30 23:00
2 : Млекозавод - Мототехника от 15.09.2025 ...
```

### Fields that matter

- One block per direction: a heading with the line, both ends, and the validity period, then departure times for weekdays and for weekends.
- The times appear to be departures from the first stop.

## Notes

- Scraping HTML. Expect it to break if the site is redesigned.
- Line pages on 2026-12-11 covered lines 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 15, 16, 18, 19, 20, 21, 23, 24, 27, 28, 29, 30, 33, and 50.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
