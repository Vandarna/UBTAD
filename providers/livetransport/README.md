# LiveTransport

- Status: Documented

## What it is

livetransport.eu is a live public transport site. It started with Bulgarian cities and now lists 14 countries and regions, including Romania, in its city list. For each city it offers a stop and route snapshot, live vehicles, departure boards, timetables, and a trip planner. Some cities also get dispatch records (which vehicle ran which trip) and punctuality statistics. The snapshots can include rail and ferry entries.

Bulgarian city slugs on 2026-12-11: `sofia`, `plovdiv`, `varna`, `burgas`, `stara-zagora`, `pleven`, `sliven`, `dobrich`, `blagoevgrad`, `haskovo`, `yambol`, `asenovgrad`, `kazanlak`, and `samokov`, plus `bdz` (national rail) and a hidden test city, `asng-test`. Yambol has no dispatches or statistics. Ruse and Shumen aren't covered: `/ruse/data` and `/shumen/data` return 404. The full list, including other countries, is in [GetRegions](api.livetransport.eu/endpoints/GetRegions.md). We tested the endpoints with `varna`, and the WebSocket with `varna` and `sofia`.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`api.livetransport.eu`](api.livetransport.eu/) | The whole API: cities, routes, stops, live departures, trips, timetables, vehicles, dispatches, statistics, trip planner, WebSocket | Documented |
| [`routing.livetransport.eu`](routing.livetransport.eu/) | Older journey planner, no longer used by the website | Legacy |

## Apps

- Web: `https://livetransport.eu/`

## License

Proprietary. The operator owns the API. Credit them as "Data: livetransport.eu" if you show their data.
