# Static GTFS feed

- Provider: `sofia-traffic-gtfs`
- Host: `gtfs.sofiatraffic.bg`
- What it does: downloads the complete Sofia public transport timetable as a GTFS zip.
- Status: Documented

| | |
|---|---|
| URL | `https://gtfs.sofiatraffic.bg/api/v1/static` |
| Method | `GET` |
| Auth | None |
| CORS | Browser OK (`Access-Control-Allow-Origin: *`) |
| Content-Type | `application/zip` (sent as `gtfs-static.zip`) |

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
| 200 | The zip file |

### Example

On 2026-12-09 the zip was about 19.6 MB and held these files (sizes uncompressed):

| File | Size | Notes |
|---|---|---|
| `agency.txt` | 219 B | One agency, `A`: Център за градска мобилност, timezone `Europe/Sofia` |
| `stops.txt` | 422 KB | |
| `routes.txt` | 26 KB | |
| `trips.txt` | 3.0 MB | |
| `stop_times.txt` | 43 MB | |
| `shapes.txt` | 41 MB | |
| `calendar_dates.txt` | 12 MB | No `calendar.txt`. Service days are listed date by date. |
| `transfers.txt` | 3.2 MB | |
| `pathways.txt`, `levels.txt` | small | Station layouts |
| `fare_attributes.txt` | 125 B | |
| `translations.txt` | 193 KB | English names |
| `feed_info.txt` | 302 B | Version `1.2`, valid 2026-12-09 to 2027-12-09 |

First rows of `stops.txt` and `routes.txt`:

```
stop_id,stop_code,stop_name,stop_desc,stop_lat,stop_lon,location_type,parent_station,stop_timezone,level_id
A0328,0328,БУЛ. К. ВЕЛИЧКОВ,,42.70669174194336,23.29991912841797,0,,,

route_id,agency_id,route_short_name,route_long_name,route_desc,route_type,route_url,route_color,route_text_color,route_sort_order,continuous_pickup,continuous_drop_off
A87,A,305,ЦЕНТРАЛНА ГАРА - КУЛИНАРЕН К-Т ПЕЙФИЛ - ЦЕНТРАЛНА ГАРА,,3,,BE1E2D,FFFFFF,,,
```

### Fields that matter

- `stop_id` (for example `A0328`): the ID the realtime feeds use. `stop_code` (`0328`) is the number shown at the stop.
- `route_id` and `trip_id`: what the realtime feeds point to.
- `translations.txt`: English stop and route names. The main files are in Bulgarian.
- IDs start with a letter prefix such as `A` or `TM`. We haven't confirmed what each prefix means.

## Notes

- The feed is large. Download it at most once a day and keep a copy. `feed_info.txt` gives the validity dates and version.
- Unzipped, `stop_times.txt` and `shapes.txt` are about 84 MB together. Load them only if you need them.

## Observed

- First documented: 2026-12-09
- Last verified: 2026-12-09
