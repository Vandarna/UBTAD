# Line timetable page

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: returns the HTML timetable page for one line.
- Status: Partial. We haven't documented the table layout.

| | |
|---|---|
| URL | `https://www.varnatraffic.com/bg-BG/Line/Index/{line}` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `text/html; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

None. The line number goes in the path, for example `/bg-BG/Line/Index/13`.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

For line 13 the page was about 24 KB, titled `Разписание - №13 - Варна Трафик`, and contained two `<table>` elements.

### Fields that matter

- The timetable is in the HTML tables. Parsing them means scraping the page, which can break whenever the site's layout changes.

## Notes

- Useful for building offline Varna timetables. Prefer the JSON endpoints for anything live.
- `Cache-Control: private`. Timetables change rarely, so fetch them once and keep a copy.
- Unknown: whether `/en-US/Line/Index/{line}` serves an English version, and how the line ID relates to the route numbers in [FindStationDevices](FindStationDevices.md).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
