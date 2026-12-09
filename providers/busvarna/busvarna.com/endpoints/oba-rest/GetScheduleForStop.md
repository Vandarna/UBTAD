# GetScheduleForStop

- Provider: `busvarna`
- Host: `busvarna.com`
- What it does: returns the full day's timetable at one stop, by route and direction.
- Status: Documented

| | |
|---|---|
| URL | `https://busvarna.com/onebusaway-api-webapp/api/where/schedule-for-stop/{stopId}.json` |
| Method | `GET` |
| Auth | API key (`key`) |
| CORS | Blocked, proxy required |
| Content-Type | `application/json;charset=UTF-8` |

## Request

### Headers

None are required.

### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `key` | string | Yes | `<oba-key>`. See [README](README.md). |


### Body

None.

## Response

### Status codes

| Code | Meaning |
|---|---|
| 200 | OK. An empty body means the key is missing. |

### Example

`schedule-for-stop/TASRUD_1142.json`. Shortened to one time. The `references` block is left out of the example. See the [envelope](README.md#response-envelope).

```json
{
  "code": 200,
  "data": {
    "entry": {
      "date": 1796846064162,
      "stopId": "TASRUD_1142",
      "stopRouteSchedules": [
        {
          "routeId": "TASRUD_60",
          "stopRouteDirectionSchedules": [
            {
              "scheduleFrequencies": [],
              "scheduleStopTimes": [
                {
                  "arrivalEnabled": true,
                  "arrivalTime": 1796793780000,
                  "departureEnabled": true,
                  "departureTime": 1796793780000,
                  "serviceId": "TASRUD_20261209",
                  "stopHeadsign": "",
                  "tripId": "TASRUD_4210_149799_4_2"
                }
              ],
              "tripHeadsign": "ЖП Гара - Спортист- Бизнес парк / Railway Station - Sportist- Bussines Park"
            }
          ]
        }
      ]
    }
  },
  "text": "OK",
  "version": 2
}
```

### Fields that matter

- `stopRouteSchedules`: one entry per route at the stop (four here).
- `scheduleStopTimes[].arrivalTime`, `departureTime`: Unix milliseconds for that day.
- `serviceId`: the service day, `TASRUD_YYYYMMDD`.

## Notes

- Defaults to today. Standard OneBusAway accepts `date=YYYY-MM-DD`. We didn't test it here.
- The website's HTML version is `/where/schedule?id={stopId}`.
- Timetables only change with a new feed. Cache it for the day.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
