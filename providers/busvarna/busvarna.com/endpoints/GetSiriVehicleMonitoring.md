# GetSiriVehicleMonitoring

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: the standard OneBusAway SIRI vehicle monitoring call, which should return live vehicles for one line.
- Status: Partial. Every request on 2026-12-09 returned an empty body.

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/siri/vehicle-monitoring` |
| Method | `GET` |
| Auth | API key (`key` query parameter) |
| CORS | Blocked, proxy required |
| Content-Type | Not sent (empty response) |

## Request

### Headers

The website sends `X-Requested-With: XMLHttpRequest` and `Referer: https://busvarna.com/`.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | OneBusAway API key. The website's JavaScript has a fixed public value, written here as `<oba-key>`. |
| `OperatorRef` | string | Yes | `TASRUD` |
| `LineRef` | string | Yes | The capture used `7`. It's unclear whether that means route `TASRUD_7` (shown to riders as line 14 in [GetStopForId](GetStopForId.md)) or line 7 (`TASRUD_60`). |
| `type` | string | No | `json` |
| `callback` | string | No | JSONP function name |
| `_` | number | No | jQuery cache buster |

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 302 | `/vehicle-monitoring.json?...` redirects to `//onebusaway-api-webapp/siri/vehicle-monitoring?...&type=json`, with a double slash |
| 200 | Empty body, in every case we tried |

### Example

None. We tried with and without the key, with and without a JSONP callback, with curl, and from the website's own page in a browser. Every request got 200 with an empty body.

### Fields that matter

None confirmed. A working OneBusAway server returns a SIRI `VehicleMonitoringDelivery` with the same `MonitoredVehicleJourney` objects as [GetStopForId](GetStopForId.md).

## Notes

- Unknown: whether the endpoint is broken, needs the other `LineRef` numbering, or only answers while the line has vehicles running. Our tests ran around 21:10 local time.
- Until this works, [GetStopForId](GetStopForId.md) is the only source of live positions. It covers vehicles approaching one stop.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
