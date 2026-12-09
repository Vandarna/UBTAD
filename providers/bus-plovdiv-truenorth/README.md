# Plovdiv bus timetable (TrueNorth)

- Status: Documented

## What it is

A "virtual board" website for Plovdiv's city buses, titled "Градски транспорт Пловдив - виртуално табло" and hosted on a TrueNorth domain. It shows stops on a map, the lines and directions serving each stop, and scheduled departures. All of its data comes from three static JSON files. Weekday and weekend timetables are separate files.

It has no live data. There are no vehicle positions or delays, only timetables.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`www.bus.plovdiv.truenorth.bg`](www.bus.plovdiv.truenorth.bg/) | Website and its JSON data files | Documented |

The website also calls two third-party services with keys embedded in its script: OpenRouteService (walking directions) and MapTiler (map style and reverse geocoding). Those aren't documented here, and the keys aren't reproduced.

## Apps

- Web: `https://www.bus.plovdiv.truenorth.bg/`

## License

Not stated. The timetables are presumably Plovdiv's public schedules.
