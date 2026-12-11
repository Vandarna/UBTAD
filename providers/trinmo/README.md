# Trinmo

- Status: Documented

## What it is

Trinmo (`trinmo.org`) is a Bulgarian transport enthusiast site with fleet lists, photo galleries, and a live map. Its map API on `map.trinmo.org` serves two kinds of data:

- Bus and trolleybus route shapes for 12 Bulgarian cities: `varna`, `stara-zagora`, `pleven`, `sliven`, `dobrich`, `blagoevgrad`, `asenovgrad`, `kazanlak`, `samokov`, `burgas`, `yambol`, and `haskovo`. Varna's shape IDs are prefixed `TASRUD_` (the operator ТАСРУД). Ruse and Shumen return `{"error":"No data"}` with 404.
- BDZ railway data: stations, live trains, the timetable, station boards, single-train details, and track shapes.

Other projects use Trinmo as a source. The TrueNorth BDZ map credits it for station coordinates.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`map.trinmo.org`](map.trinmo.org/) | Map site and JSON API | Documented |

## Apps

- Web: `https://map.trinmo.org/` and `https://trinmo.org/`

## License

Proprietary. Vehicle records link to photos on `trinmo.org` that have named photographers, so credit Trinmo and the photographer if you show those photos.
