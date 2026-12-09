# OneBusAway SIRI

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: live arrivals at a stop and live vehicle positions on a line, in the SIRI JSON format that OneBusAway produces.
- Status: Documented

| | |
|---|---|
| Base URL | `https://busvarna.com/onebusaway-api-webapp/siri/` |
| Method | `GET` |
| Auth | API key (`key` query parameter) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

Shared by both endpoints:

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`, from [GetConfig](../GetConfig.md) |
| `OperatorRef` | string | Yes | `TASRUD` |
| `callback` | string | No | JSONP function name |
| `type` | string | No | `json`. The redirect adds it for you. |

IDs in SIRI parameters go without the `TASRUD_` prefix: `LineRef=60` for route `TASRUD_60`, `MonitoringRef=1142` for stop `TASRUD_1142`, and `VehicleRef=B8678HX` for vehicle `TASRUD_B8678HX`. IDs in the response keep the prefix.

### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 302 | Every `.json` URL redirects to the same path without `.json`, with a double slash and `&type=json` added, for example `https://busvarna.com//onebusaway-api-webapp/siri/vehicle-monitoring?...&type=json`. Follow the redirect. |
| 200 | SIRI JSON |
| 200, empty body | The key is missing, a required reference is missing, or nothing matched (for example a line with no tracked vehicles) |

### Fields that matter

Both endpoints return `Siri.ServiceDelivery` with:

- `ResponseTimestamp`, `ValidUntil`: local time with offset. `ValidUntil` is one minute later. Don't refresh before it.
- `SituationExchangeDelivery`: service alerts. Empty in our samples.
- `MonitoredVehicleJourney`: the same object in both endpoints. Main fields:
  - `PublishedLineName`: the line number riders see. `LineRef` is the internal route ID.
  - `DestinationName`: bilingual headsign.
  - `VehicleLocation`, `Bearing`: position and heading.
  - `VehicleRef`: usually the registration plate, with prefix.
  - `MonitoredCall`: the next stop (vehicle monitoring) or the requested stop (stop monitoring), with `AimedArrivalTime` (scheduled) and `ExpectedArrivalTime` (live).
  - `MonitoredCall.Extensions.Distances`: meters away (`DistanceFromCall`), stops away (`StopsFromCall`), and a ready-made Bulgarian label (`PresentableDistance`).
  - `MonitoredCall.Extensions.Deviation`: minutes off schedule, as a string.

## Endpoints

| Page | Path | What it returns |
|---|---|---|
| [GetSiriStopMonitoring](GetSiriStopMonitoring.md) | `stop-monitoring.json` | Vehicles approaching one stop |
| [GetSiriVehicleMonitoring](GetSiriVehicleMonitoring.md) | `vehicle-monitoring.json` | Vehicles on one line, or one vehicle with its next stops |

## Notes

- [GetStopForId](../GetStopForId.md) wraps the same stop monitoring data with stop details, and needs no key.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
