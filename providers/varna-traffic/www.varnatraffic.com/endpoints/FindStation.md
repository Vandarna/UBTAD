# FindStation

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: searches stops by name for the website's search box.
- Status: Documented

| | |
|---|---|
| URL | `https://www.varnatraffic.com/Ajax/FindStation` |
| Method | `GET` |
| Auth | None |
| CORS | Blocked, proxy required |
| Content-Type | `application/json; charset=utf-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `query` | string | Yes | Part of a stop name. The website searches from the first character. |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK |

### Example

`?query=ЖП`. Two of 12 stops:

```json
[
  { "id": 1, "text": "ЖП гара /заминаващи/", "position": { "lat": 43.19865, "lon": 27.9111671 } },
  { "id": 948, "text": "ЖП Гара обръщач тролеи", "position": { "lat": 43.198616, "lon": 27.9143829 } }
]
```

### Fields that matter

- Same fields as [GetStations](GetStations.md).
- The website ignores a result with `id: -1`.

## Observed

- First documented: 2026-12-11
- Last verified: 2026-12-11
