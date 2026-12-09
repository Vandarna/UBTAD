# Sofia Traffic GTFS

- Status: Documented

## What it is

Official open data for Sofia public transport: a GTFS timetable feed and three GTFS Realtime feeds. The publisher is the Sofia Urban Mobility Center (Център за градска мобилност), which runs `sofiatraffic.bg`. The feed's own `agency.txt` and `feed_info.txt` name it as publisher.

"Sofia Urban Mobility" and "Sofia Traffic GTFS" are the same source. Some app configs list a separate `api.sofiatraffic.bg` host with `/v1/stations` and `/v1/live/` paths. On 2026-12-09 that hostname didn't resolve in DNS, so we treat it as nonexistent and don't document it.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`gtfs.sofiatraffic.bg`](gtfs.sofiatraffic.bg/) | GTFS static zip and GTFS Realtime feeds | Documented |

## Apps

- Web: `https://www.sofiatraffic.bg/`

## License

Open data under CC BY 4.0. Anything you build on it has to credit the Sofia Urban Mobility Center as the source. Check the publisher's open data page for the exact wording it asks for.
