# BDZ live map (TrueNorth)

- Status: Documented

## What it is

A live map of BDZ (Bulgarian State Railways) passenger trains, hosted on a TrueNorth domain. Its API serves a station list, live train positions, and the current disruption notices. The responses name their own sources: BDZ's live train radar and live updates page, OpenStreetMap, and Trinmo.

## Hosts

| Host | Role | Status |
|---|---|---|
| [`bdz-map-live.truenorth.bg`](bdz-map-live.truenorth.bg/) | Map site and JSON API | Documented |

## Apps

- Web: `https://bdz-map-live.truenorth.bg/`

## License

Proprietary. Station coordinates partly come from OpenStreetMap (ODbL), as the stops response says.
