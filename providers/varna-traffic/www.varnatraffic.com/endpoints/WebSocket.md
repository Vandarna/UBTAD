# WebSocket

- Provider: `varna-traffic`
- Host: `www.varnatraffic.com`
- What it does: pushes a stop's live arrival board every few seconds, instead of the website polling for it.
- Status: Documented

| | |
|---|---|
| URL | `wss://www.varnatraffic.com/api/WS` |
| Method | WebSocket |
| Auth | None |
| CORS | Not applicable. A Node.js client with no browser `Origin` could connect. |
| Content-Type | Text frames: `OK`, `ERROR`, or JSON |

## Request

### Headers

None are required.

### Query parameters

None.

### Body

After connecting, send one JSON command as a text frame:

```json
{ "command": "FindStationDevices", "params": { "stationId": "49", "destStationId": null, "poolingInterval": 2 } }
```

| Field | Notes |
|---|---|
| `command` | `FindStationDevices` is the only data command the website sends |
| `params.stationId` | Stop ID, from [GetStations](GetStations.md), as a string |
| `params.destStationId` | Optional. Only lines going to this stop, from [GetDestStations](GetDestStations.md). |
| `params.poolingInterval` | The website sends `2` (the server's spelling) |

To switch stops, send a new command on the same connection. To keep the connection alive, the website sends `{"command":"IsAlive"}` every 60 seconds.

## Response

### Status codes

The connection opened in about 240 ms.

### Example

The first frame was the text `OK`. About 50 ms later the first board arrived, then a new one about every 4 seconds. Each board has the same layout as [FindStationDevices](FindStationDevices.md):

```json
{
  "generatedAt": "2026-12-11T19:59:01.0051074Z",
  "liveData": [
    {
      "device": "908_2",
      "line": 13,
      "carrierName": "Градски транспорт EАД",
      "arriveTime": "22:03",
      "scheduledAt": "2026-12-11T20:03:01.0000000Z",
      "position": { "lat": 43.2006836, "lon": 27.9066 },
      "lastComm": 180
    }
  ],
  "schedule": [],
  "commLostDevs": {}
}
```

Most fields are left out. The full vehicle entry is on [FindStationDevices](FindStationDevices.md).

### Fields that matter

- `OK` and `ERROR` frames: acknowledgements. Skip them before parsing JSON.
- `generatedAt`: when the server built the board, in UTC.
- Everything else: see [FindStationDevices](FindStationDevices.md).

## Notes

- This is how the website gets live buses when the browser supports WebSockets. It falls back to polling [FindStationDevices](FindStationDevices.md) otherwise.
- The website reconnects if no frame arrives for 3 minutes, waiting at least 15 seconds between attempts.
- One connection covers one stop at a time. Close it when nobody is watching that stop.

## Observed

- First documented: 2026-12-11 (found in `io_poller.js`, `poller.js`, and `websocket.js`, served through `/Ajax/ComboService`)
- Last verified: 2026-12-11
