# TransInfo Stara Zagora (EuroGPS)

- Status: Documented

## What it is

TransInfo is Stara Zagora's public transport website at `transinfo.starazagora.bg`. EuroGPS built it, and it runs on EuroGPS's ITS backend. It shows stops on a map, lines and routes, timetables, and live minutes-until-arrival at each stop.

The website is a single JavaScript bundle (version `0.7.6.951`, last changed 2023-08-31). It signs in as a guest, then reads everything from one API host on port 8443.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`transinfo.starazagora.bg`](transinfo.starazagora.bg/) | Website and its bundle | Documented |
| [`gtsz.asti.eurogps.eu`](gtsz.asti.eurogps.eu/) | EuroGPS API: guest session, stops, routes, lines, live arrivals, timetables | Documented |

## Apps

- Web: `https://transinfo.starazagora.bg/`

## License

Not stated. Proprietary EuroGPS system run for the city's carrier, Тролейбусни и Автобусни Превози ЕООД.
