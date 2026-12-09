# WebSocket

- Provider: `livetransport`
- Host: `api.livetransport.eu`
- What it does: streams live vehicle positions for one city.
- Status: Documented. Layout from the website's code; our two connections got empty vehicle lists.

| | |
|---|---|
| URL | `wss://api.livetransport.eu/{city}` |
| Method | WebSocket |
| Auth | None |
| CORS | Not applicable. Browsers send their own `Origin`; we don't know whether the server checks it. |
| Content-Type | Binary frames, gzip-compressed JSON |

## Request

### Headers

None are required. A plain Node.js WebSocket client, not a browser, could connect.

### Query parameters

None. The city slug is the path.

### Body

None. The client sends nothing after connecting.

## Response

### Status codes

The connection opened in about 140 ms for `varna` and `sofia`.

### Example

First message from `wss://api.livetransport.eu/varna` at about 23:40 local time, after gunzip:

```json
{"timestamp": 1796852271349, "version": 4, "vehicles": [[], [], [], [], [], [], [], [], "", [], [], []]}
```

No second message arrived within 30 to 45 seconds. Sofia's first message was the same shape, also empty.

### Fields that matter

From the website's code (`js/api.js`):

- `timestamp`: server time in Unix milliseconds. The website uses it to correct its own clock.
- `version`: API version. The website expects `4` and asks the user to update if it's higher.
- `routes`, `stops`: present when route or stop data changed.
- `vehicles`: columns, not rows. Each of the 12 entries is one field for every vehicle: `[id, type, label, route, brigade, destination, direction, delay, location, bearing, speed, lastUpdated]`. `location` is a single encoded polyline holding every vehicle's position in order. Decode it and zip it with the other columns to get one row per vehicle.
- The row layout matches [`/vehicles/offline`](GetVehicleInfo.md).

## Notes

- Unknown: why both connections got no vehicles. It may have been the late hour, or the server may only send data to browsers. Try again during the day from a browser.
- The website closes the socket when the tab is hidden and reconnects with backoff (2 s doubling to 20 s, up to 10 tries).

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
